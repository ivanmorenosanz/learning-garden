---
type: course
domain: AI
level: intermediate
status: consolidated
sources:
  - "https://github.com/rohitg00/ai-engineering-from-scratch"
  - "phases/05-nlp-foundations-to-advanced/01-text-processing/code/main.py"
  - "phases/05-nlp-foundations-to-advanced/02-bag-of-words-tfidf/code/main.py"
  - "phases/05-nlp-foundations-to-advanced/03-word-embeddings-word2vec/code/main.py"
  - "phases/05-nlp-foundations-to-advanced/04-glove-fasttext-subword/code/main.py"
  - "phases/05-nlp-foundations-to-advanced/08-cnns-rnns-for-text/code/main.py"
  - "phases/05-nlp-foundations-to-advanced/09-sequence-to-sequence/code/main.py"
  - "phases/05-nlp-foundations-to-advanced/10-attention-mechanism/code/main.py"
  - "phases/05-nlp-foundations-to-advanced/14-information-retrieval-search/code/main.py"
  - "phases/05-nlp-foundations-to-advanced/19-subword-tokenization/code/main.py"
  - "phases/05-nlp-foundations-to-advanced/20-structured-outputs-constrained-decoding/code/main.py"
  - "phases/05-nlp-foundations-to-advanced/22-embedding-models-deep-dive/code/main.py"
  - "phases/05-nlp-foundations-to-advanced/23-chunking-strategies-rag/code/main.py"
  - "Sennrich, Haddow & Birch (2015), Neural Machine Translation of Rare Words with Subword Units, arXiv:1508.07909"
  - "Robertson & Zaragoza (2009), The Probabilistic Relevance Framework: BM25 and Beyond"
  - "Raschka (2024), Build a Large Language Model (From Scratch), Manning Publications"
related:
  - "[[AI/00_MOCs/MOC_AI|AI Engineering MOC]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Tokenization_And_Embeddings|Tokenization and embeddings]]"
  - "[[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Hybrid_Retrieval_BM25_RRF_And_Reranking|Hybrid retrieval, BM25, RRF, and reranking]]"
  - "[[AI/01_Courses/AI_From_Scratch/00_Study_Plan|00_Study_Plan]]"
  - "[[AI/01_Courses/Build_LLM_From_Scratch/01_Data_And_Attention/01_Understanding_LLMs_And_Text_Data_BPE|Build LLM: understanding LLMs and text data with BPE]]"
  - "[[AI/01_Courses/Build_LLM_From_Scratch/01_Data_And_Attention/02_Coding_Attention_Mechanisms|Build LLM: coding attention mechanisms]]"
  - "[[AI/01_Courses/Understanding_Deep_Learning/02_Generalization_And_Modern_Architectures/03_Transformers_And_Self_Attention|UDL: transformers and self-attention]]"
tags:
  - ai
  - ai-engineering
  - ai-from-scratch
  - course
  - nlp
  - tokenization
  - word-embeddings
  - sequence-models
  - attention
  - information-retrieval
created: 2026-12-22
updated: 2026-12-24
---

# 03 — NLP, tokenization, and pre-transformer models

> Up: [[AI/01_Courses/AI_From_Scratch/INDEX|AI Engineering from Scratch MOC]] · Theme: [[AI/01_Courses/AI_From_Scratch/INDEX#Theme 2 — Deep learning, vision, NLP, and speech|Theme 2 — Deep learning, vision, NLP, and speech]] · Prev: [[AI/01_Courses/AI_From_Scratch/02_Neural_Networks_And_Modalities/02_Computer_Vision_And_Audio_Foundations|02 — Computer vision and audio foundations]] · Next: [[AI/01_Courses/AI_From_Scratch/03_Transformers_Generative_And_RL/01_Transformers_Attention_And_Scaling|01 — Transformers, attention, and scaling]]

> [!abstract] Abstract
> Language processing before transformers is a progression of increasingly contextual representations: sparse count vectors, TF-IDF weighting, static distributional embeddings, recurrent hidden states, fixed-context sequence-to-sequence models, and soft attention over encoder states [1][2]. This chapter implements each representation from scratch, covering tokenization and lemmatization, skip-gram with negative sampling, GloVe-style co-occurrence, byte pair encoding [3], finite-state-machine constrained decoding, embedding models with Matryoshka truncation, chunking strategies, BM25 retrieval, and reciprocal rank fusion [4][5]. It closes with a retrieval experiment comparing dense, lexical, and fused rankings so the representation trade-offs become measurable rather than qualitative. Every component survives inside modern LLM pipelines, where subword tokenization, attention, and hybrid retrieval remain load-bearing.

**In one sentence:** Before transformers, language models learned to turn text into vectors: counts, static embeddings, recurrent hidden states, and attention-weighted context, and every one of those building blocks still sits inside modern LLM pipelines.

**If you remember only one thing:** The representation determines what the model can see: bag-of-words sees term frequencies, static embeddings see distributional similarity, recurrent models see order, and attention sees every position at once.

> [!info] New to NLP representations?
> Think of describing a book to a friend through five different lenses: a word cloud counts which words appear (bag-of-words), a frequency-adjusted index highlights words that are distinctive rather than common (TF-IDF), a map of who usually appears near whom captures themes (static embeddings), reading the pages strictly in order follows the plot (recurrence), and a sticky-note system that points to whichever earlier page is relevant right now is attention.

```mermaid
flowchart LR
  TXT["Raw text"] --> TOK["Normalize, tokenize, stem or lemmatize"]
  TOK --> BOW["Bag-of-words and TF-IDF"]
  TOK --> SUB["Static embeddings and subwords (Word2Vec, FastText, BPE)"]
  SUB --> RNN["Recurrent encoder-decoder"]
  RNN --> ATT["Attention over encoder states"]
  TOK --> RET["Chunking + BM25 + dense embeddings"]
  RET --> RRF["Reciprocal rank fusion"]
```

*Figure 1: The pre-transformer NLP progression in this chapter, from raw text through sparse and dense representations, recurrent sequence-to-sequence models, attention, and the retrieval pipeline that powers RAG [1][2].*

## Prerequisites

- [[AI/01_Courses/AI_From_Scratch/02_Neural_Networks_And_Modalities/01_Deep_Learning_Core_And_Autograd|01 — Deep learning core and autograd]] for training loops, losses, and backpropagation.
- [[AI/01_Courses/AI_From_Scratch/02_Neural_Networks_And_Modalities/02_Computer_Vision_And_Audio_Foundations|02 — Computer vision and audio foundations]] for sequence framing and representation intuition.
- [[AI/01_Courses/AI_From_Scratch/01_Foundations/03_Classical_ML_And_Evaluation|03 — Classical ML and evaluation]] for precision, recall, and ranking metrics.
- Helpful background: [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Chunking_And_Contextual_Retrieval|RAG — document parsing, chunking, and contextual retrieval]] and [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Embeddings_And_Vector_Search|RAG — vector embeddings and similarity search]].

## Theory anchors

Deep theory and math live in the canonical atomic concepts and textbook courses; this chapter keeps the repository-specific walkthrough, code paths, and commands.

- [[AI/02_Atomic_Concepts/01_Foundations/Tokenization_And_Embeddings|Tokenization and embeddings]]
- [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Embeddings_And_Vector_Search|Embeddings and vector search]]
- [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Chunking_And_Contextual_Retrieval|Chunking and contextual retrieval]]
- [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Hybrid_Retrieval_BM25_RRF_And_Reranking|Hybrid retrieval, BM25, RRF, and reranking]]
- [[AI/01_Courses/Build_LLM_From_Scratch/01_Data_And_Attention/01_Understanding_LLMs_And_Text_Data_BPE|Build LLM: understanding LLMs and text data with BPE]]
- [[AI/01_Courses/Build_LLM_From_Scratch/01_Data_And_Attention/02_Coding_Attention_Mechanisms|Build LLM: coding attention mechanisms]]

## 1. Text processing and bag-of-words representations

Language is raw text, and models need numbers. The first pipeline is always normalization: tokenize into words or punctuation, optionally stem or lemmatize, and build a vocabulary. Tokenization decides what counts as a unit. Stemming crudely chops endings; lemmatization uses part-of-speech context to map to a dictionary form. Summarizing a document as counts of vocabulary items gives a bag-of-words vector: simple, interpretable, and order-blind.

`phases/05-nlp-foundations-to-advanced/01-text-processing/code/main.py` shows the preprocessing steps with `tokenize` using `WORD_RE`, `stem_step_1a`, `LEMMA_TABLE`, `lemmatize(word, pos)`, `preprocess(text, pos_tagger=None)`, and `demo_pos_tagger`. The demo shows a concrete difference: stemming "better" does not produce "good", while `lemmatize` with the `ADJ` tag maps `"better"` to `"good"`. That matters when downstream features should treat inflected forms as one concept.

`phases/05-nlp-foundations-to-advanced/02-bag-of-words-tfidf/code/main.py` implements count vectors and TF-IDF: `tokenize`, `build_vocab`, `bag_of_words`, `document_frequency`, `inverse_document_frequency(df, n_docs)`, `tfidf`, `l2_normalize`, and `cosine_similarity`. The IDF formula is:

$$\mathrm{tfidf}(t, d) = \frac{\mathrm{tf}(t, d)}{|d|} \cdot \left(\log\frac{N+1}{\mathrm{df}(t)+1} + 1\right) \tag{1}$$

- $t$ — a vocabulary term;
- $d$ — a document of length $|d|$ tokens;
- $\mathrm{tf}(t,d)$ — count of term $t$ in document $d$;
- $N$ — number of documents;
- $\mathrm{df}(t)$ — number of documents containing $t$;
- the $+1$ smoothing keeps the weight finite and positive when a term is rare or unseen.

The formula dampens common terms and boosts rare terms. Term frequency is normalized by document length so long documents do not dominate, and `l2_normalize` makes cosine similarity stable across lengths.

The trade-offs are sharp. Bag-of-words cannot tell "dog bites man" from "man bites dog", and TF-IDF cannot generalize to synonyms it never saw in the vocabulary.

| Representation | Captures | Loses | Typical use |
| --- | --- | --- | --- |
| Bag-of-words | Term presence and counts | Word order, synonyms | Fast baselines, spam filters |
| TF-IDF | Term importance across documents | Order, semantics | Search ranking, classification |
| Static embeddings | Distributional similarity | Context-dependent meaning | Similarity, clustering |
| Recurrent states | Order and context | Long-range fidelity | Sequence labeling, translation |
| Attention | Direct token-to-token links | Quadratic cost | Transformers, modern NLP |

*Table 1: Comparative summary of pre-transformer text representations, what each captures and discards, and the typical task where it remains useful [1].*

**Bad:** remove stop words and lowercase blindly when the task depends on negation or casing; "not good" collapses into "good".

**Good:** choose preprocessing per task, keep a validation slice, and compare TF-IDF against an embedding baseline before adding complexity.

> [!question]- Think first: Why does `tfidf` normalize term frequency by document length before multiplying by IDF?
> **Solution:** Longer documents naturally contain more term occurrences, so raw counts would make long documents seem more relevant. Length normalization turns the term value into a rate, and IDF then downweights terms that appear across many documents.

## 2. Static embeddings: Word2Vec, GloVe, FastText, and subwords

Static embeddings map each word to a dense vector learned from distribution: words that appear in similar contexts receive similar vectors. Word2Vec's skip-gram model predicts context words from a center word. Training with negative sampling replaces a full softmax over the vocabulary with a binary task: the true context word is a positive example, and a handful of randomly sampled words are negatives. This makes training cost proportional to the negative sample count, not vocabulary size.

`phases/05-nlp-foundations-to-advanced/03-word-embeddings-word2vec/code/main.py` implements skip-gram with negative sampling: `tokenize`, `build_vocab`, `skipgram_pairs(docs, window=2)`, `init_embeddings(vocab_size, dim, seed)`, `sigmoid`, `train_pair(W, W_prime, c_idx, ctx_idx, neg_indices, lr)`, `train(docs, dim=16, window=2, k_neg=5, epochs=200, lr=0.05, seed=0)`, and `nearest`. `train_pair` computes `pos_err = sigmoid(v_c @ u_pos) - 1.0` and negative errors `sigmoid(u_negs @ v_c)`, then updates the center and context vectors. `nearest` uses L2-normalized vectors so the dot product is cosine similarity.

GloVe approaches the same goal from co-occurrence counts: factorize a global word-word co-occurrence matrix so that dot products approximate log co-occurrence ratios. FastText goes further by representing a word as the sum of its character n-grams, which gives vectors for unseen words and handles morphology better. `phases/05-nlp-foundations-to-advanced/04-glove-fasttext-subword/code/main.py` demonstrates the subword and BPE mechanics with `char_ngrams(word, n_min=3, n_max=6)`, `learn_bpe(corpus, k_merges)`, and `apply_bpe(word, merges)`.

**Limitation:** static embeddings assign one vector per word type, so "bank" in "river bank" and "bank account" gets the same representation. Contextual representations, first from recurrent models and then from transformers, solve this by computing vectors from the surrounding sequence.

**Bad:** assume Word2Vec vectors are meaningful axis-aligned features; the dimensions are distributed, and cosine similarity is the intended comparison.

**Good:** L2-normalize embeddings and compare vectors with cosine similarity; if morphology or unseen words matter, add character n-grams as FastText does.

> [!warning] Technical rigor note — embedding neighborhoods reflect corpus bias
> A nearest-neighbor list can look convincing while still reflecting frequency and corpus bias. Words with similar surface contexts cluster even when they are conceptually unrelated, and dominant senses can push rare senses out of the neighborhood. Always inspect the retrieval corpus and evaluation examples, not just one famous analogy. Static embeddings also conflate polysemy by construction; contextual encoders such as BERT and attention-based models are the principled fix when word sense matters [6].

## 3. Recurrent networks, sequence-to-sequence, and attention

Recurrent networks process tokens one at a time while carrying a hidden state. That gives them order sensitivity, but the state must compress everything seen so far. Through many steps, repeated multiplication by the recurrent weight either decays signals toward zero or explodes them. `phases/05-nlp-foundations-to-advanced/08-cnns-rnns-for-text/code/main.py` makes the vanishing problem tangible with `vanishing_gradient_sim(seq_len, recurrent_weight=0.9)`, and also shows a convolutional alternative with `conv1d_over_embeddings(embeddings, filter_matrix, bias=0.0)` and `max_pool(values)`. Convolutions see fixed local windows in parallel; recurrence sees unbounded history serially; each trades parallelism for range.

The sequence-to-sequence architecture couples an encoder that compresses the input into one context vector with a decoder that generates the output token by token. That fixed-size bottleneck fails as sequences grow. `phases/05-nlp-foundations-to-advanced/09-sequence-to-sequence/code/main.py` simulates this directly with `simulate_copy_accuracy(seq_len, context_dim=8, epochs=200, n_train=300, seed=0)`. Its encoder decays a fixed context vector at rate `0.85` per step, and the copy accuracy drops as `seq_len` grows because early tokens are forgotten.

Attention removes the bottleneck by letting the decoder look at every encoder hidden state and assign a weight to each [2]. The output context is a weighted sum of encoder states. There are two classic scoring functions:

- **Luong dot attention** scores `dot(decoder_state, encoder_state)`, then softmaxes the scores and takes the weighted sum.
- **Bahdanau additive attention** projects both states, sums them, applies `tanh`, and scores with a learned vector: `v_a^T tanh(W_a s + U_a h)`.

`phases/05-nlp-foundations-to-advanced/10-attention-mechanism/code/main.py` implements both: `softmax(scores)`, `dot(a, b)`, `dot_attention(decoder_state, encoder_states)`, `matvec(M, v)`, `tanh_vec(v)`, and `additive_attention(decoder_state, encoder_states, W_a, U_a, v_a)`. Each returns the context vector and the attention weights, so you can print which encoder positions the decoder focused on. The repo's demo labels positions `"cat"`, `"sat"`, `"mat"` and shows how the weight distribution shifts when the decoder state moves closer to a different token.

### Sequence-to-sequence with attention

```mermaid
flowchart LR
    TOK["Source tokens"] --> ENC["Encoder hidden states h1..hn"]
    TS["Decoder state s_t"] --> SCORE["Score each h_i (dot or additive)"]
    ENC --> SCORE
    SCORE --> SM["Softmax weights alpha_i"]
    SM --> CTX["Context vector = sum alpha_i * h_i"]
    ENC --> CTX
    CTX --> DEC["Decoder step and next token"]
    TS --> DEC
```

*Figure 2: The additive/dot attention mechanism in `10-attention-mechanism/code/main.py`, which replaces a fixed context vector with a learned weighted sum over all encoder hidden states [2].*

**Bad:** compress a 500-token paragraph into a single fixed vector and expect the decoder to reproduce every entity.

**Good:** keep all encoder states and let attention choose which positions to read at each decoder step.

> [!question]- Think first: Why is attention more parallelizable than recurrence during training?
> **Solution:** A recurrent layer must compute state `t` after state `t-1`, so it is inherently sequential. Attention computes scores between all positions from independent projections in one matrix operation, so training can process the whole sequence simultaneously. That parallelism is what enables transformers to scale.

## 4. Subword tokenization and constrained decoding

Word-level vocabularies fail on unseen words and rare morphology; character-level vocabularies produce long sequences and lose word-level meaning. Subword tokenization sits between them. Byte Pair Encoding starts with characters (plus an end-of-word marker such as `</w>`) and repeatedly merges the most frequent adjacent pair into a new token. Frequent words become single tokens, rare words break into meaningful pieces, and every string remains representable [3].

`phases/05-nlp-foundations-to-advanced/19-subword-tokenization/code/main.py` implements the full loop with `word_counts`, `init_vocab`, `pair_counts`, `merge_pair(vocab, pair)`, `train_bpe(text, num_merges)`, and `encode_bpe(word, merges)`. `train_bpe` counts pairs weighted by word frequency, records the best pair as a merge rule, rewrites the vocabulary, and repeats. `encode_bpe` applies the learned merges in order to a new word. The end-of-word marker is important: it distinguishes `"low"` at the end of a word from `"low"` as a prefix in `"lower"`.

The same tokenization discipline matters at generation time. Structured outputs require the model to emit valid strings. Instead of hoping an unconstrained sampler produces a valid format, you can mask the logits at each step so only symbols that keep the string valid receive probability. `phases/05-nlp-foundations-to-advanced/20-structured-outputs-constrained-decoding/code/main.py` demonstrates this with a finite-state machine: `class PhoneFSM` defines `valid_next`, `transition`, and `is_accept`; `mask_logits(logits, valid_indices)` sets invalid token logits to `-inf`; `softmax` ignores `-inf`; `generate_constrained` samples only valid transitions; `generate_unconstrained` samples from all tokens for comparison. The phone-number pattern `^\d{3}-\d{3}-\d{4}$` becomes a 13-state automaton.

**Bad:** ask a language model to produce JSON or a phone number and run regex validation after generation, retrying on failure.

**Good:** precompute the set of valid next tokens from an FSM or grammar and mask logits before sampling, so every sample is valid by construction.

> [!example] End-of-word markers in BPE
> Without `</w>`, the merge table cannot tell whether a pair occurs at the end of a word or in the middle. Keeping a distinct boundary symbol lets the tokenizer learn morphology and sentence-level tokens separately, and it keeps detokenization unambiguous.

The same boundary information carries over into generation-time constraints, where the valid next symbol depends on the current state.

> [!question]- Think first: Why does BPE reduce unknown-word problems compared with a fixed word vocabulary?
> **Solution:** BPE builds vocabulary from merged character pairs, so any unseen word can be decomposed into known subword units instead of falling back to a single unknown token. The cost is longer sequences for rare words, which is a controlled trade-off rather than a hard failure.

## 5. Embedding models, chunking, and retrieval

Modern embedding models extend static vectors to whole passages or queries. A dense embedding maps text to a fixed-length vector, and similarity search ranks by cosine or dot product. Matryoshka representations train the vector so that any prefix of its dimensions is still a useful embedding, which lets you trade storage for quality at query time by truncating [7]. Sparse embeddings, such as learned term weights, are complementary: they reward exact term matches that dense models sometimes smear out.

`phases/05-nlp-foundations-to-advanced/22-embedding-models-deep-dive/code/main.py` illustrates these ideas with small, inspectable implementations: `tokenize`, `hash_token(token, dim, seed=0)`, `hash_embed(text, dim=256)`, `cosine`, `truncate_matryoshka(vec, new_dim)`, `rank(corpus_embs, query_emb)`, `sparse_embed`, `sparse_score(q_sparse, d_sparse)`, and `rrf_fuse(rankings, k=60)`. `truncate_matryoshka` slices to `new_dim` and renormalizes, so you can quantify how much retrieval quality survives truncation. `rrf_fuse` combines multiple rankers by summing `1 / (k + rank + 1)` [5].

Chunking is not a preprocessing detail; it determines what can be retrieved. Chunks that are too large dilute the signal; chunks that are too small lose context.

`phases/05-nlp-foundations-to-advanced/23-chunking-strategies-rag/code/main.py` implements a family of strategies: `chunk_fixed(text, size, overlap=0)`, `chunk_recursive(text, size, seps=("\n\n", "\n", ". ", " "))`, `chunk_sentence(text, sentences_per_chunk=3)`, `chunk_semantic(text, threshold=0.3, min_chars=40)`, and `chunk_parent_child(text, parent_size=800, child_size=200)`. `chunk_recursive` tries paragraph, line, sentence, then word separators, merging parts until the size budget is reached. `chunk_semantic` uses sentence embeddings and splits when adjacent cosine similarity drops below a threshold.

`chunk_parent_child` indexes small child chunks for matching but retrieves the parent for context. `retrieve_recall(chunks, query, gold_substrings, top_k=3)` measures whether the gold answer appears in the top results.

Lexical search still matters. BM25 scores documents for a query using term frequency saturation and length normalization [4]:

$$\mathrm{score}(q, d) = \sum_{t \in q} \mathrm{idf}(t)\,\frac{f(t,d)\,(k_1+1)}{f(t,d) + k_1\left(1-b+b\,\frac{|d|}{\mathrm{avgdl}}\right)} \tag{2}$$

- $q$ — query terms;
- $d$ — candidate document;
- $f(t,d)$ — term frequency of $t$ in $d$;
- $\mathrm{idf}(t)$ — inverse document frequency weight;
- $|d|$ and $\mathrm{avgdl}$ — document length and average document length;
- $k_1$ — term-frequency saturation constant (`1.5` in the repo);
- $b$ — length-normalization strength (`0.75` in the repo).

`phases/05-nlp-foundations-to-advanced/14-information-retrieval-search/code/main.py` defines `class BM25(corpus, k1=1.5, b=0.75)` with `idf(term)`, `score(query, doc_idx)`, and `rank(query, top_k=10)`, plus `reciprocal_rank_fusion(rankings, k=60)` and `fake_dense_rank(query, corpus, top_k=5)`. Hybrid retrieval fuses BM25 and dense rankings with reciprocal rank fusion, which is the same idea as the `rrf_fuse` helper in the embedding lesson.

### Retrieval pipeline from text to ranked chunks

```mermaid
flowchart TD
    DOC["Documents"] --> CHUNK["Chunker (fixed, recursive, semantic, parent-child)"]
    CHUNK --> DENSE["Dense embeddings (hash_embed or trained encoder)"]
    CHUNK --> SPARSE["Sparse or BM25 index"]
    Q["Query"] --> QD["Query embedding"]
    Q --> QS["Query terms"]
    QD --> DS["Dense ranking"]
    QS --> SS["BM25 ranking"]
    DENSE --> DS
    SPARSE --> SS
    DS --> RRF["Reciprocal rank fusion (k=60)"]
    SS --> RRF
    RRF --> TOP["Top-k chunks for the generator"]
```

*Figure 3: The hybrid retrieval pipeline in Phase 05, from chunking through dense and BM25 rankings to reciprocal rank fusion and top-k context selection [4][5].*

| Component | Function in repo | Trade-off |
| --- | --- | --- |
| Fixed chunking | `chunk_fixed` | Simple and deterministic, may cut sentences |
| Recursive chunking | `chunk_recursive` | Respects structure, separator order matters |
| Semantic chunking | `chunk_semantic` | Coherent topics, needs embeddings and tuning |
| Parent-child | `chunk_parent_child` | Good retrieval precision and context, more storage |
| BM25 | `BM25.score` | Strong exact-term recall, no synonym understanding |
| Dense retrieval | `hash_embed` demo | Handles paraphrase, weaker on rare identifiers |
| Fusion | `reciprocal_rank_fusion` | Robust across rankers, needs per-ranker tuning |

*Table 2: Comparative summary of the retrieval components implemented in Phase 05, with each component's main trade-off.*

**Bad:** embed whole 20-page documents as single chunks and retrieve top one; the matching sentence is drowned out by surrounding text.

**Good:** chunk on structure, index both lexical and dense signals, and fuse rankings before passing context to a model.

> [!tip] Expert corner
> Reciprocal rank fusion needs no score calibration because it only uses rank positions. That is why it works when BM25 scores and cosine similarities live on completely different scales. The constant `k=60` damps the influence of top ranks; smaller `k` makes the top rank dominate more aggressively.

Fusion is a general pattern for combining retrievers, and the same rank-based logic appears in `rrf_fuse` in the embedding lesson and in `reciprocal_rank_fusion` in the BM25 lesson.

> [!question]- Think first: When would BM25 beat a dense embedding model, and why fuse them?
> **Solution:** BM25 excels on exact rare terms such as error codes, product IDs, or proper names that an embedding model may blur into a general topic. Dense retrieval handles paraphrase and semantics. Fusing both rankings keeps exact-match precision while preserving semantic recall.

## 6. Repo runbook: run and modify the NLP labs

Run each lesson from the repository root. The early text lessons are pure Python; Word2Vec and later lessons use NumPy, and some neural lessons use PyTorch.

```bash
# Text processing and classical representations
python3 phases/05-nlp-foundations-to-advanced/01-text-processing/code/main.py
python3 phases/05-nlp-foundations-to-advanced/02-bag-of-words-tfidf/code/main.py

# Static embeddings and subwords
python3 phases/05-nlp-foundations-to-advanced/03-word-embeddings-word2vec/code/main.py
python3 phases/05-nlp-foundations-to-advanced/04-glove-fasttext-subword/code/main.py

# Recurrence, seq2seq, and attention
python3 phases/05-nlp-foundations-to-advanced/08-cnns-rnns-for-text/code/main.py
python3 phases/05-nlp-foundations-to-advanced/09-sequence-to-sequence/code/main.py
python3 phases/05-nlp-foundations-to-advanced/10-attention-mechanism/code/main.py

# Retrieval, tokenization, constrained decoding, embeddings, chunking
python3 phases/05-nlp-foundations-to-advanced/14-information-retrieval-search/code/main.py
python3 phases/05-nlp-foundations-to-advanced/19-subword-tokenization/code/main.py
python3 phases/05-nlp-foundations-to-advanced/20-structured-outputs-constrained-decoding/code/main.py
python3 phases/05-nlp-foundations-to-advanced/22-embedding-models-deep-dive/code/main.py
python3 phases/05-nlp-foundations-to-advanced/23-chunking-strategies-rag/code/main.py
```

To modify behavior with a clear signal: change `window` or `k_neg` in `train` inside `03-word-embeddings-word2vec/code/main.py` and inspect `nearest` results; raise `num_merges` in `train_bpe` inside `19-subword-tokenization/code/main.py` and watch vocabulary growth slow; change `threshold` or `min_chars` in `chunk_semantic` inside `23-chunking-strategies-rag/code/main.py` and compare chunk count and `retrieve_recall`; change `k1` and `b` in `BM25` inside `14-information-retrieval-search/code/main.py` and observe how ranking shifts.

| File | What it demonstrates | Primary symbols |
| --- | --- | --- |
| `phases/05-nlp-foundations-to-advanced/01-text-processing/code/main.py` | Tokenization, stemming, lemmatization | `tokenize`, `stem_step_1a`, `lemmatize`, `preprocess` |
| `phases/05-nlp-foundations-to-advanced/02-bag-of-words-tfidf/code/main.py` | Sparse count and TF-IDF vectors | `bag_of_words`, `tfidf`, `cosine_similarity` |
| `phases/05-nlp-foundations-to-advanced/03-word-embeddings-word2vec/code/main.py` | Skip-gram with negative sampling | `skipgram_pairs`, `train_pair`, `nearest` |
| `phases/05-nlp-foundations-to-advanced/09-sequence-to-sequence/code/main.py` | Fixed-context bottleneck | `simulate_copy_accuracy` |
| `phases/05-nlp-foundations-to-advanced/10-attention-mechanism/code/main.py` | Dot and additive attention | `dot_attention`, `additive_attention` |
| `phases/05-nlp-foundations-to-advanced/19-subword-tokenization/code/main.py` | BPE training and encoding | `train_bpe`, `encode_bpe` |
| `phases/05-nlp-foundations-to-advanced/20-structured-outputs-constrained-decoding/code/main.py` | Grammar-constrained sampling | `PhoneFSM`, `mask_logits`, `generate_constrained` |
| `phases/05-nlp-foundations-to-advanced/14-information-retrieval-search/code/main.py` | Lexical ranking and fusion | `BM25`, `reciprocal_rank_fusion` |
| `phases/05-nlp-foundations-to-advanced/23-chunking-strategies-rag/code/main.py` | Chunking and recall | `chunk_recursive`, `chunk_parent_child`, `retrieve_recall` |

*Table 3: Phase 05 lesson files, the mechanism each demonstrates, and its primary symbols.*

## Build and experiment task

Goal: build a small end-to-end retrieval experiment over the repo's chunking and ranking code, and measure the effect of one design choice.

1. Run `python3 phases/05-nlp-foundations-to-advanced/02-bag-of-words-tfidf/code/main.py` and note the cosine similarity order of the sample documents.
2. Read `phases/05-nlp-foundations-to-advanced/23-chunking-strategies-rag/code/main.py` and reuse `chunk_recursive`, `chunk_parent_child`, `hash_embed`, `cosine`, and `retrieve_recall` in a temporary script on a longer multi-paragraph document you write yourself.
3. Also copy `BM25` and `reciprocal_rank_fusion` from `phases/05-nlp-foundations-to-advanced/14-information-retrieval-search/code/main.py`.
4. For five test queries with known gold substrings, measure `retrieve_recall` for three configurations: dense only, BM25 only, and reciprocal rank fusion of the two rankings.
5. Then repeat with `chunk_fixed` versus `chunk_recursive` at the same approximate chunk size, and record which strategy returns the gold answer more often.
6. Finally, run `python3 phases/05-nlp-foundations-to-advanced/19-subword-tokenization/code/main.py` and then increase `num_merges` in a copy of `train_bpe`; record how vocabulary size and token length change.

**Verification criteria:** your temporary experiment runs without errors, you report recall@3 for dense, BM25, and fused retrieval on the same query set, and you can explain one query where fusion beat both individual rankers and one where chunking choice changed the result.

## Key takeaways

- Tokenization and normalization define the vocabulary; stemming and lemmatization reduce morphology, and bag-of-words loses word order by design.
- TF-IDF downweights common terms and normalizes document length; it is a strong sparse baseline for search and classification.
- Word2Vec skip-gram with negative sampling learns dense vectors from local context, and cosine similarity is the natural comparison.
- Recurrent models encode order but suffer from vanishing or exploding gradients; fixed-context seq2seq fails as sequence length grows.
- Attention lets the decoder weight every encoder state, removing the fixed-vector bottleneck and enabling parallel computation.
- BPE builds a subword vocabulary by merging frequent adjacent symbols and keeps unseen words representable.
- Constrained decoding masks invalid token logits with an FSM or grammar, making structured outputs valid by construction.
- Chunking, dense embeddings, sparse or BM25 retrieval, and reciprocal rank fusion form the retrieval pipeline that powers RAG systems.

## Chapter exam

Pass bar: score at least 6 of 8 before moving on, and mark any misses against [[AI/01_Courses/AI_From_Scratch/00_Study_Plan|00_Study_Plan]]. Answer each question before opening the solution.

### Question 1

Why does `preprocess` in `phases/05-nlp-foundations-to-advanced/01-text-processing/code/main.py` produce different outputs for `"better"` under stemming and lemmatization?

> [!success]- Show solution
> **Answer:** `stem_step_1a` only applies simple suffix rules and leaves `"better"` unchanged, while `lemmatize("better", "ADJ")` looks up `("better", "ADJ")` in `LEMMA_TABLE` and returns `"good"`. Lemmatization uses part-of-speech and a dictionary form; stemming is a cheaper morphological heuristic.
>
> **Why:** Choosing between them is a trade-off between linguistic accuracy and simplicity, and it changes which words share a feature.

### Question 2

In `tfidf`, why does the formula use `log((n_docs + 1) / (df + 1)) + 1` instead of plain `log(n_docs / df)`?

> [!success]- Show solution
> **Answer:** The `+1` terms avoid division by zero when a term appears in zero documents and make the IDF strictly positive for all terms, including the most common one. This keeps term weights usable and prevents total suppression of frequent terms.
>
> **Why:** Smoothing formulas protect against edge cases and produce well-behaved weights without special-case branches.

### Question 3

Explain how negative sampling in `train_pair` changes the cost of training Word2Vec compared with a full softmax over the vocabulary.

> [!success]- Show solution
> **Answer:** A full softmax requires a dot product and normalization over every vocabulary word for every training pair. Negative sampling instead computes the dot product for the positive context and `k_neg` random negatives, turning the task into `k_neg + 1` binary sigmoid classifications. Cost scales with `k_neg`, not the vocabulary size.
>
> **Why:** Vocabulary sizes are large, so replacing dense normalization with sampled negatives makes skip-gram training practical.

### Question 4

Why does the simulated encoder in `phases/05-nlp-foundations-to-advanced/09-sequence-to-sequence/code/main.py` lose accuracy as `seq_len` increases, and how does attention fix that failure mode?

> [!success]- Show solution
> **Answer:** The encoder compresses the whole sequence into one fixed-size context vector and decays state at rate `0.85` per token, so early tokens fade. Attention keeps all encoder hidden states and lets the decoder weight each position at each step, so long-distance information does not need to survive in a single vector.
>
> **Why:** A fixed-capacity bottleneck cannot preserve arbitrarily long inputs; attention turns compression into selective retrieval.

### Question 5

In `phases/05-nlp-foundations-to-advanced/19-subword-tokenization/code/main.py`, why does `init_vocab` append `"</w>"` to every word, and what breaks if it is removed?

> [!success]- Show solution
> **Answer:** `"</w>"` marks the end of a word so merges and encodings distinguish word-final substrings from the same characters appearing mid-word. Without it, `encode_bpe` cannot tell where a token ends, so the same character pair at a word boundary and in the middle would share merge rules, producing ambiguous tokens and worse morphology.
>
> **Why:** Boundary markers carry structural information that the merge algorithm otherwise cannot observe.

### Question 6

Why does `mask_logits` in `phases/05-nlp-foundations-to-advanced/20-structured-outputs-constrained-decoding/code/main.py` set invalid entries to `-inf` rather than `0`?

> [!success]- Show solution
> **Answer:** `softmax` exponentiates logits, so setting invalid logits to `0` would leave them on the same scale as valid logits and give them nonzero probability. Setting them to `-inf` makes `exp(-inf)` equal zero, so invalid tokens receive zero probability and only valid transitions are sampled.
>
> **Why:** The masking happens in logit space before normalization; `-inf` is the additive identity for forbidden outcomes.

### Question 7

When would a hybrid retriever using `BM25` and dense rankings beat either alone, and why does `reciprocal_rank_fusion` work without calibrating scores?

> [!success]- Show solution
> **Answer:** BM25 wins on exact rare terms such as identifiers and error codes, while dense retrieval wins on paraphrase and semantic similarity. Fusing both covers both query types. RRF uses only each document's rank position (`1 / (k + rank + 1)`), so it never compares BM25 scores to cosine similarities on incompatible scales.
>
> **Why:** Rank fusion is robust to arbitrary per-ranker score distributions and requires no score normalization.

### Question 8

You truncate a Matryoshka embedding with `truncate_matryoshka(vec, new_dim)` in `phases/05-nlp-foundations-to-advanced/22-embedding-models-deep-dive/code/main.py`. Why does the function renormalize after slicing, and what should you check before using a smaller dimension in production?

> [!success]- Show solution
> **Answer:** Slicing drops vector components, which changes the vector's norm and therefore changes dot-product and cosine scales. Renormalizing restores unit length so similarity comparisons remain consistent. Before production, evaluate retrieval quality (recall and ranking metrics) at the smaller dimension on a representative query set, because Matryoshka training makes truncation usable but not lossless.
>
> **Why:** Dimension reduction trades storage and latency for accuracy; only an evaluation on real queries tells you whether that trade-off is acceptable.

## References

[1] Prince, S. J. D. (2023/2026). *Understanding Deep Learning.* MIT Press, ISBN 978-0-262-04864-4. — Textbook companion for sequence representations, attention, and the transformer transition that follows this chapter.

[2] Vaswani, A., Shazeer, N., Parmar, N., et al. (2017). *Attention Is All You Need.* arXiv:1706.03762. https://arxiv.org/abs/1706.03762 — Introduces the scaled dot-product attention mechanism that the Bahdanau/Luong pre-transformer attention in this chapter anticipates.

[3] Sennrich, R., Haddow, B., & Birch, A. (2015). *Neural Machine Translation of Rare Words with Subword Units.* arXiv:1508.07909. https://arxiv.org/abs/1508.07909 — Introduces byte pair encoding for subword tokenization, implemented in `19-subword-tokenization`.

[4] Robertson, S., & Zaragoza, H. (2009). *The Probabilistic Relevance Framework: BM25 and Beyond.* Foundations and Trends in Information Retrieval, 3(4), 333–389. — Definitive reference for BM25 term saturation and length normalization implemented in `14-information-retrieval-search`.

[5] Cormack, G. V., Clarke, C. L. A., & Buettcher, S. (2009). *Reciprocal Rank Fusion outperforms Condorcet and individual Rank Learning Methods.* SIGIR 2009, 758–759. — Introduces reciprocal rank fusion, implemented as `reciprocal_rank_fusion` and `rrf_fuse`.

[6] Devlin, J., Chang, M.-W., Lee, K., & Toutanova, K. (2018). *BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding.* arXiv:1810.04805. https://arxiv.org/abs/1810.04805 — Contextual representation model that resolves the static-embedding polysemy limitation.

[7] Kusupati, A., Bhatt, G., Rege, A., et al. (2022). *Matryoshka Representation Learning.* arXiv:2205.13147. https://arxiv.org/abs/2205.13147 — Introduces nested-dimension embeddings implemented in `truncate_matryoshka`.

[8] Raschka, S. (2024). *Build a Large Language Model (From Scratch).* Manning Publications, ISBN 978-1-63343-716-6. — Code-first companion for BPE tokenization and attention mechanisms carried into the transformer chapters.

---

**Next chapter:** [[AI/01_Courses/AI_From_Scratch/03_Transformers_Generative_And_RL/01_Transformers_Attention_And_Scaling|01 — Transformers, attention, and scaling]] turns the attention idea into the full parallel transformer architecture and its scaling laws.
