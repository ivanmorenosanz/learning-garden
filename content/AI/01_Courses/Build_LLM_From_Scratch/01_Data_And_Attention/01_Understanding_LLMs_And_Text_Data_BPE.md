---
type: course
domain: AI
level: intermediate
status: consolidated
sources:
  - "Sebastian Raschka (2024), Build a Large Language Model (From Scratch), Manning Publications, ISBN 978-1-63343-716-6 — Chapters 1–2"
  - "Sennrich, Haddow & Birch (2015), Neural Machine Translation of Rare Words with Subword Units, arXiv:1508.07909"
  - "Su et al. (2021), RoFormer: Enhanced Transformer with Rotary Position Embedding, arXiv:2104.09864"
  - "Devlin, Chang, Lee et al. (2018), BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding, arXiv:1810.04805"
related:
  - "[[AI/01_Courses/Build_LLM_From_Scratch/Build_LLM_From_Scratch|Build a Large Language Model (From Scratch)]]"
  - "[[AI/01_Courses/Build_LLM_From_Scratch/00_Study_Plan|00 — Study plan]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Tokenization_And_Embeddings|Tokenization and Embeddings]]"
tags:
  - ai
  - llm
  - tokenization
  - bpe
  - embeddings
  - pytorch
  - course
created: 2026-12-24
updated: 2026-12-24
---

# 01 — Understanding LLMs and text data with BPE

> Up: [[AI/01_Courses/Build_LLM_From_Scratch/Build_LLM_From_Scratch|Build a Large Language Model (From Scratch)]] · Theme: Data and Attention · Prev: [[AI/01_Courses/Build_LLM_From_Scratch/00_Study_Plan|00 — Study plan]] · Next: [[AI/01_Courses/Build_LLM_From_Scratch/01_Data_And_Attention/02_Coding_Attention_Mechanisms|02 — Coding attention mechanisms]]

> [!abstract] Abstract
> Large language models cannot consume raw characters; they require integer token identifiers that are embedded into continuous vectors. This chapter reconstructs the data-preparation pipeline of a decoder-only GPT model: pretraining on unlabeled text by next-token prediction followed by task-specific finetuning [1], word- and regex-based tokenization, and byte pair encoding (BPE) as a frequency-driven subword scheme that eliminates out-of-vocabulary failures [2]. It then shows how `tiktoken` encodes text into GPT-2 token IDs, how a sliding-window `GPTDatasetV1` and PyTorch `DataLoader` produce shifted input-target batches, and how learned token embeddings plus absolute positional embeddings assemble the `[batch, tokens, d_model]` tensor fed to attention, contrasted with rotary position embeddings (RoPE) [3].

**In one sentence:** An LLM turns text into numbers by splitting it into BPE subword tokens, mapping them to embedding vectors, and adding position information so that a position-agnostic attention layer can read ordered sequences.

**If you remember only one thing:** Tokenization is the model's vocabulary interface and embeddings are a differentiable lookup table; a token ID alone carries no position, so positional embeddings must be added before attention.

> [!info] New to tokenization and embeddings?
> Imagine a library that has no text index—only a fixed catalogue of numbered drawers. A tokenizer is the librarian who breaks your sentence into the exact drawer labels that exist (whole words if they fit, otherwise word fragments and single letters). Embeddings are the contents of each drawer: a fixed-length list of numbers describing that fragment. Because the drawers are identical for every copy of a word, you must also stick a sticky note with the word's position onto each item; otherwise the same sentence in a different order would look identical to the model.

```mermaid
flowchart LR
    RAW["Raw text: The Verdict story"] --> TOK["BPE tokenizer: subword tokens"]
    TOK --> IDS["Token IDs in vocabulary of 50,257"]
    IDS --> WIN["Sliding window: X and shifted Y"]
    WIN --> TE["Token embedding lookup: E[X]"]
    WIN --> PE["Positional embedding lookup: P[0..T-1]"]
    TE --> ADD["Elementwise sum: [batch, tokens, d_model]"]
    PE --> ADD
    ADD --> ATT["Self-attention layers"]
```

*Figure 1: The Chapter 2 data pipeline. Raw text is segmented by the BPE tokenizer into token IDs, packed into overlapping sliding-window input-target pairs, and converted into the model input by summing token embeddings and learned absolute positional embeddings [1].*

## 1. LLMs, transformers, and the two training stages

A large language model (LLM) is a deep neural network trained on massive text corpora to model the conditional probability of the next token given a sequence of preceding tokens. The word "large" refers jointly to parameter count—tens to hundreds of billions of learned weights—and to the size and diversity of the pretraining corpus [1]. Contemporary frontier models such as GPT-3 and its successors are built on the transformer architecture introduced by Vaswani et al. [4], which replaces recurrence with self-attention so that every position can access every other position in the sequence.

> [!note] Formal definition
> **Autoregressive language model.** A model $p_\theta$ that factorizes the probability of a token sequence $x_1, \dots, x_T$ as
> $$p_\theta(x_1, \dots, x_T) = \prod_{t=1}^{T} p_\theta(x_t \mid x_1, \dots, x_{t-1}).$$
> Here $x_t \in \{1, \dots, V\}$ is the integer token ID at position $t$, $V$ is the vocabulary size, $\theta$ are the trainable parameters, and each factor is a categorical distribution over the vocabulary produced by a softmax over the model's logits.

**Pretraining** is the first, expensive stage: the model minimizes next-token cross-entropy on huge unlabeled corpora, creating a *base* or *foundation* model that can complete text and generalize zero-shot or few-shot to unseen tasks [1][5]. **Finetuning** is the second stage: the same architecture is trained on a smaller labeled dataset, either classification pairs (text → class label) for classification finetuning or instruction-answer pairs for instruction finetuning. The architecture does not change in principle between the stages; only the data, the loss, and sometimes the output head change.

The original transformer is an encoder-decoder stack designed for translation: the encoder maps source text into contextual vectors and the decoder generates target tokens [4]. GPT models keep only the decoder, process tokens unidirectionally from left to right, and are therefore decoder-only autoregressive transformers [1]. BERT-style models keep only the encoder and are trained with masked-token prediction for bidirectional understanding and classification [6].

| Stage | Data | Objective | Output model | Typical cost |
| --- | --- | --- | --- | --- |
| Pretraining | Large unlabeled raw text | Next-token cross-entropy | Base / foundation model | Very high (GPU-months) |
| Classification finetuning | Labeled text → class | Task classification loss | Task-specific classifier | Low |
| Instruction finetuning | Instruction → response pairs | Response-token cross-entropy | Instruction-following assistant | Moderate to low |
| Parameter-efficient finetuning (LoRA) | Same as above | Same loss, few trainable weights | Lightweight adapter | Very low |

*Table 1: The four training regimes built on the decoder-only GPT backbone. Stage 1 is the only one that requires raw internet-scale text; later stages adapt an existing foundation model [1].*

> [!question]- Think first: Why can pretraining use raw text with no human labels?
> **Solution:** The label for position $t$ is the token that actually appears at position $t+1$ in the corpus. Shifting the same token stream by one position produces both inputs and targets, so labeling is automatic (self-supervised) and every token in the corpus yields a training signal.

## 2. From raw text to tokens

Raw text is categorical data and cannot be fed directly into gradient-based numerical layers. The first step is **tokenization**: splitting a text string into a sequence of discrete units called *tokens*, each of which is assigned a unique integer **token ID** through a vocabulary built from the training corpus [1]. A basic word-level tokenizer uses regular expressions to split on whitespace and punctuation while preserving capitalization, because case distinguishes proper nouns and sentence structure.

Consider the sentence `"Hello, world. Is this-- a test?"`. A regex split on whitespace, punctuation, and double dashes yields ten tokens: `['Hello', ',', 'world', '.', 'Is', 'this', '--', 'a', 'test', '?']`. After sorting the unique tokens from an entire corpus, each token receives an index; on Edith Wharton's short story *The Verdict* (20,479 characters), the simple word-level scheme yields 4,649 tokens and a vocabulary of 1,159 unique entries [1].

The tokenizer must support both directions: `encode(text) -> ids` and `decode(ids) -> text`. `decode` joins token strings with spaces and then removes spaces before punctuation so that the reconstructed text reads naturally. However, a word-level vocabulary fails on any word not seen during vocabulary construction: encoding `"Hello, do you like tea?"` raises `KeyError: 'Hello'` if `"Hello"` never occurred in the training story.

| Scheme | Unit | OOV handling | Vocabulary size | Trade-off |
| --- | --- | --- | --- | --- |
| Word-level | Whole words + punctuation | Fails (`KeyError`) or `<\|unk\|>` | Large, grows with corpus | Simple but brittle and huge embeddings |
| Character-level | Single characters | None | Tiny | Long sequences, weak token semantics |
| Subword BPE | Frequent character merges | Splits into known subwords/chars | Fixed (e.g., 50,257) | Balanced sequence length and coverage |

*Table 2: Comparison of tokenization granularities. BPE is the standard compromise used by GPT-2, GPT-3, and most open-weight LLMs [1][2].*

Special tokens extend the vocabulary with control markers. Simple tokenizers add `<|unk|>` to replace unseen words and `<|endoftext|>` to separate unrelated documents, but replacing rare words with `<|unk|>` discards all information about them. Byte pair encoding instead decomposes any unseen string into smaller known subwords or individual bytes/characters, so no token is ever truly out of vocabulary [1][2].

### 2.1 Byte pair encoding in one paragraph

Byte pair encoding (BPE), originally a data compression algorithm, was adapted by Sennrich et al. for open-vocabulary neural machine translation [2]. It begins with every individual character (or byte) in the vocabulary, counts adjacent symbol pairs across the corpus, and repeatedly merges the most frequent pair into a new subword symbol until a target vocabulary size or merge count is reached. For example, frequent co-occurrence of `d` and `e` produces the subword `de`, which can later merge with adjacent symbols into `de`+`f` = `def`, and so on.

> [!note] Formal definition
> **BPE merge rule.** Given a corpus segmented into symbol sequences and a vocabulary $V_k$ of size $k$, the next merge is
> $$(a, b)^* = \arg\max_{(a,b)} \sum_{s \in \text{corpus}} \operatorname{count}_{s}(a, b),$$
> where $\operatorname{count}_s(a,b)$ is the number of adjacent occurrences of symbols $a$ and $b$ in sentence $s$. The pair $(a,b)^*$ is replaced everywhere by a new symbol $ab$ and added to $V_{k+1}$. Encoding new text applies the learned merges in the same order.

```mermaid
flowchart LR
    C["Base symbols: d, e, f, i, n"] --> M1["Merge most frequent pair: d + e -> de"]
    M1 --> M2["Next merge: de + f -> def"]
    M2 --> M3["Continue until target vocabulary size"]
    M3 --> ENC["Encode new text by replaying merges in order"]
```

*Figure 2: Byte pair encoding learns a merge table from corpus frequencies starting from characters or bytes. Any unseen word is segmented into the longest available merged subwords or falls back to individual symbols [2].*

### 2.2 Using `tiktoken` for GPT-2 BPE

The `tiktoken` library provides the trained BPE tokenizer used by GPT-2 and GPT-3. Its GPT-2 encoding has a vocabulary of 50,257 tokens, with the end-of-text token `<|endoftext|>` assigned ID 50,256. The tokenizer handles arbitrary strings by emitting subword or byte-level pieces; unknown words never require an `<|unk|>` token [1].

```python
import tiktoken

tokenizer = tiktoken.get_encoding("gpt2")
text = "Hello, do you like tea? <|endoftext|> In the sunlit terraces of the palace."

ids = tokenizer.encode(text, allowed_special={"<|endoftext|>"})
print(ids[:12])
print(tokenizer.decode(ids))
print("vocab size:", tokenizer.n_vocab)  # 50257

# Unknown words are decomposed into known subword/byte tokens
unknown = "someunknownPlace"
pieces = tokenizer.encode(unknown)
print(pieces, [tokenizer.decode([i]) for i in pieces])
assert tokenizer.decode(pieces) == unknown
```

> [!warning] Production / technical rigor note
> Passing `allowed_special={"<|endoftext|>"}` lets `tiktoken` emit the end-of-text token as a single ID 50,256 instead of encoding the literal characters. Ordinary unknown words are handled automatically by the BPE merge table; the special-token set must be requested explicitly because otherwise `tiktoken` treats those characters as ordinary text.

The vocabulary closure of BPE raises an immediate design question about out-of-vocabulary handling.

> [!question]- Think first: A BPE tokenizer never emits `<|unk|>`. What property of its vocabulary makes that possible?
> **Solution:** The base vocabulary contains all individual bytes/characters, and merges only add larger symbols. Any string can therefore be segmented by falling back to its byte/character pieces, so every input is representable.

## 3. Sliding-window next-token datasets

Token IDs are still a single long sequence; training requires many fixed-length `(input, target)` examples. The sliding-window strategy extracts a chunk of `max_length` token IDs as input $X$ and the same chunk shifted right by one as target $Y$. Advancing the window start by a `stride` controls overlap: `stride = 1` produces the densest overlap, while `stride = max_length` makes windows non-overlapping.

Let the token stream be $u_0, u_1, \dots, u_{N-1}$. For window index $i$ with window length $L$ and stride $S$,

$$X^{(i)} = (u_{iS}, \dots, u_{iS+L-1}), \qquad Y^{(i)} = (u_{iS+1}, \dots, u_{iS+L}).$$

Here $L$ is the context length (number of tokens the model sees), $S$ is the stride, and the target at each position is the next token in the stream. The PyTorch `Dataset` wraps this arithmetic and a `DataLoader` stacks rows into batches of shape `[batch_size, max_length]`.

```python
import torch
from torch.utils.data import Dataset, DataLoader
import tiktoken

class GPTDatasetV1(Dataset):
    def __init__(self, txt, tokenizer, max_length, stride):
        self.input_ids, self.target_ids = [], []
        token_ids = tokenizer.encode(txt)
        for i in range(0, len(token_ids) - max_length, stride):
            self.input_ids.append(torch.tensor(token_ids[i:i + max_length]))
            self.target_ids.append(torch.tensor(token_ids[i + 1:i + max_length + 1]))

    def __len__(self):
        return len(self.input_ids)

    def __getitem__(self, idx):
        return self.input_ids[idx], self.target_ids[idx]

def create_dataloader_v1(txt, batch_size=4, max_length=256,
                         stride=128, shuffle=True, drop_last=True):
    tokenizer = tiktoken.get_encoding("gpt2")
    dataset = GPTDatasetV1(txt, tokenizer, max_length, stride)
    return DataLoader(dataset, batch_size=batch_size, shuffle=shuffle,
                      drop_last=drop_last)

# Example with a short text file
with open("the-verdict.txt", "r", encoding="utf-8") as f:
    raw_text = f.read()

loader = create_dataloader_v1(raw_text, batch_size=1, max_length=4, stride=1, shuffle=False)
inputs, targets = next(iter(loader))
print(inputs.shape, targets.shape)          # torch.Size([1, 4]) torch.Size([1, 4])
assert torch.equal(inputs[0, 1:], targets[0, :-1])
```

> [!warning] Production / technical rigor note
> Two book simplifications matter in real pipelines. First, the loop `range(0, len(token_ids) - max_length, stride)` drops the final partial window; at inference you must handle sequences shorter than the context length and truncate or chunk sequences longer than it. Second, `drop_last=True` discards the final partial batch to keep every batch the same shape—acceptable for pretraining, but for small evaluation or finetuning sets you usually set `drop_last=False` and pad.

## 4. Token embeddings and positional embeddings

An **embedding** is a learned mapping from discrete token IDs to dense continuous vectors. In PyTorch, `nn.Embedding(vocab_size, output_dim)` stores a weight matrix $E \in \mathbb{R}^{V \times d}$ and performs a differentiable lookup: the embedding of token ID $v$ is row $E_v$. It is mathematically equivalent to one-hot multiplying by $E^\top$, but costs $O(d)$ instead of $O(V d)$ per token [1].

For a batch of token IDs $X \in \{1,\dots,V\}^{B \times T}$, the token embedding tensor is

$$H_{\text{tok}}[b, t, :] = E[X[b, t], :] \in \mathbb{R}^{d}.$$

Because self-attention alone is permutation-equivariant—it has no inherent notion of order—the model must add position information. GPT models use learned **absolute positional embeddings**: a second embedding table $P \in \mathbb{R}^{T_{\max} \times d}$ indexed by positions $0, 1, \dots, T_{\max}-1$, added elementwise to the token embeddings:

$$H_{\text{in}}[b, t, :] = E[X[b, t], :] + P[t, :].$$

Here $B$ is batch size, $T$ is the number of tokens per sample, $d$ is the embedding dimension, and $T_{\max}$ is the maximum supported context length. The resulting tensor has shape `[B, T, d]` and is the direct input to the first transformer block.

```python
torch.manual_seed(123)
vocab_size, output_dim = 50257, 256
token_embedding_layer = torch.nn.Embedding(vocab_size, output_dim)

max_length = 4
loader = create_dataloader_v1(raw_text, batch_size=8, max_length=max_length,
                              stride=max_length, shuffle=False)
inputs, targets = next(iter(loader))

token_embeddings = token_embedding_layer(inputs)          # [8, 4, 256]
pos_embedding_layer = torch.nn.Embedding(max_length, output_dim)
pos_embeddings = pos_embedding_layer(torch.arange(max_length))  # [4, 256]
input_embeddings = token_embeddings + pos_embeddings       # [8, 4, 256]
print(input_embeddings.shape)
```

Modern LLMs often replace learned absolute embeddings with **rotary position embeddings (RoPE)** [3], which rotate query and key vectors by an angle proportional to position so that attention dot products depend on relative distance. Other variants use relative position biases or learned schemes conditioned on relative offsets. For the book's GPT implementation, learned absolute embeddings are sufficient and simplest to inspect.

| Property | Learned absolute (GPT-2) | Rotary (RoPE) [3] |
| --- | --- | --- |
| Where applied | Added once to token embeddings | Applied to queries and keys inside each attention layer |
| Parameters | $T_{\max} \times d$ learned | None (fixed rotation frequencies) |
| Length extrapolation | Limited to trained $T_{\max}$ | Better relative-distance generalization |
| Implementation in this course | `nn.Embedding(context_length, d)` | Mentioned as modern evolution |

*Table 3: Absolute versus rotary positional encoding. Both break the permutation symmetry of attention, but RoPE encodes relative offsets through rotation rather than additive position vectors [1][3].*

> [!question]- Think first: If you removed the positional embedding layer, what would the model fail to distinguish?
> **Solution:** Any permutation of the same tokens would produce the same multiset of outputs up to permutation, because self-attention without position dependence and the point-wise feed-forward network treat positions identically. The model could not distinguish `"dog bites man"` from `"man bites dog"`.

## Key takeaways

- An LLM is an autoregressive decoder-only transformer trained in two stages: pretraining on unlabeled text by next-token prediction, then finetuning on labeled tasks or instruction pairs [1][4].
- Tokenization converts raw text into integer token IDs through a fixed vocabulary; `encode` and `decode` are inverses for representable strings.
- Byte pair encoding starts from characters/bytes and merges frequent adjacent pairs, so any unseen word decomposes into known subwords without an `<|unk|>` token [2].
- `tiktoken.get_encoding("gpt2")` provides the 50,257-token GPT-2 BPE vocabulary, with `<|endoftext|>` at ID 50,256.
- `GPTDatasetV1` and `DataLoader` build sliding-window `(input, target)` batches where the target is the input shifted one position; `stride` controls overlap.
- `nn.Embedding` is a differentiable row lookup equivalent to one-hot matrix multiplication.
- Self-attention is position-agnostic, so GPT adds learned absolute positional embeddings; modern models like RoFormer use rotary embeddings for relative positions [3].

## Chapter exam

Pass bar: complete every question with notes and AI closed, scoring at least 5/7 with all tensor shapes correct. Track your attempt in [[AI/01_Courses/Build_LLM_From_Scratch/00_Study_Plan|00 — Study Plan]].

### Question 1

A corpus contains the token sequence `[10, 11, 12, 13, 14, 15]`. Using `max_length=3` and `stride=2`, list every input chunk and its corresponding target chunk produced by `GPTDatasetV1`.

> [!success]- Show solution
> **Answer:** Windows start at indices 0 and 2: $X^{(0)}=[10,11,12]$, $Y^{(0)}=[11,12,13]$; $X^{(1)}=[12,13,14]$, $Y^{(1)}=[13,14,15]$.
>
> **Why:** The loop stops at `len(token_ids) - max_length = 3` exclusive with stride 2, using `i=0` and `i=2`. Each target is the input slice shifted by exactly one position.

### Question 2

Explain why a word-level tokenizer trained only on *The Verdict* raises `KeyError` on `"Hello"`, while the GPT-2 BPE tokenizer encodes it without error. Give the exact vocabulary property responsible.

> [!success]- Show solution
> **Answer:** `"Hello"` never appears in the training vocabulary, so the lookup fails. GPT-2 BPE contains all byte/character base units and learned merge rules, so `"Hello"` is segmented into existing subword or byte tokens with no out-of-vocabulary token.
>
> **Why:** BPE's base vocabulary is closed under arbitrary text; word-level vocabularies are not.

### Question 3

You have `vocab_size=50257`, `output_dim=256`, batch size 8, and sequence length 4. State the shape after (a) token embedding lookup, (b) positional embedding lookup, and (c) adding them. What is the total parameter count of the token embedding table alone?

> [!success]- Show solution
> **Answer:** (a) `[8, 4, 256]`; (b) `[4, 256]`, broadcast over batch; (c) `[8, 4, 256]`. Token embedding table parameters: $50257 \times 256 = 12{,}865{,}792$.
>
> **Why:** `nn.Embedding(V, d)` stores one $d$-vector per vocabulary entry; PyTorch broadcasts the `[4, 256]` positional tensor across the leading batch dimension during addition.

### Question 4

What happens mathematically if `GPTDatasetV1` builds the target chunk as `token_ids[i:i + max_length]` instead of `token_ids[i + 1:i + max_length + 1]`?

> [!success]- Show solution
> **Answer:** The target equals the input, so the model learns the identity mapping rather than next-token prediction, and the cross-entropy loss is minimized by copying each token to itself.
>
> **Why:** Next-token supervision requires the one-position shift; without it there is no prediction task and no useful language model.

### Question 5

Compare learned absolute positional embeddings with RoPE on (a) parameter count and (b) length extrapolation. State where each is injected.

> [!success]- Show solution
> **Answer:** Absolute embeddings add a learned $T_{\max}\times d$ table to token embeddings once at the input and have limited extrapolation beyond $T_{\max}$. RoPE uses no learned parameters, rotates queries and keys inside every attention layer by position-dependent angles, and encodes relative distance, giving better extrapolation.
>
> **Why:** Additive absolute vectors bind position to content before attention; rotation makes attention dot products depend on the relative angle between positions [3].

### Question 6

A colleague writes a regex tokenizer and complains that `re.split(r'(\s)', text)` leaves punctuation attached to words. Give the corrected pattern and explain how capitalization affects the vocabulary.

> [!success]- Show solution
> **Answer:** Use a pattern that splits on whitespace and punctuation, e.g. `r'([,.:;?_!"()\']|--|\s)'`, then strip empty items. Preserving case keeps `"Hello"` and `"hello"` as distinct tokens, which helps the model distinguish proper nouns and sentence structure but enlarges the vocabulary.
>
> **Why:** Splitting only on whitespace treats `"world."` as one token; adding punctuation classes separates them. Lowercasing would shrink vocabulary at the cost of losing case information [1].

### Question 7

Why does `tiktoken.get_encoding("gpt2").n_vocab` equal 50,257 and what role does token ID 50,256 play in training documents?

> [!success]- Show solution
> **Answer:** 50,256 base/merged tokens plus one special end-of-text token yield 50,257 entries. ID 50,256 marks document boundaries so concatenated training documents can be separated, and in some setups acts as padding or sequence-end marker.
>
> **Why:** BPE merges fill the base vocabulary up to 50,256; the end-of-text control token is appended as the highest index [1].

## References

[1] Sebastian Raschka (2024). *Build a Large Language Model (From Scratch)*. Manning Publications. ISBN 978-1-63343-716-6. https://www.manning.com/books/build-a-large-language-model-from-scratch — primary textbook; Chapters 1–2 define LLM stages, decoder-only GPT, tokenizer classes, `tiktoken`, `GPTDatasetV1`, and embedding layers.

[2] Rico Sennrich, Barry Haddow, Alexandra Birch (2015). *Neural Machine Translation of Rare Words with Subword Units*. arXiv:1508.07909. https://arxiv.org/abs/1508.07909 — introduces byte pair encoding as a subword tokenization algorithm that handles rare and unknown words.

[3] Jianlin Su, Yu Lu, Shengfeng Pan et al. (2021). *RoFormer: Enhanced Transformer with Rotary Position Embedding*. arXiv:2104.09864. https://arxiv.org/abs/2104.09864 — defines RoPE, which rotates query and key representations to encode relative position without learned position tables.

[4] Ashish Vaswani, Noam Shazeer, Niki Parmar et al. (2017). *Attention Is All You Need*. arXiv:1706.03762. https://arxiv.org/abs/1706.03762 — introduces the transformer architecture and self-attention.

[5] Tom B. Brown, Benjamin Mann, Nick Ryder et al. (2020). *Language Models are Few-Shot Learners*. arXiv:2005.14165. https://arxiv.org/abs/2005.14165 — documents GPT-3, its two-stage pretraining corpus, and zero-/few-shot behavior.

[6] Jacob Devlin, Ming-Wei Chang, Kenton Lee et al. (2018). *BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding*. arXiv:1810.04805. https://arxiv.org/abs/1810.04805 — contrasts encoder-only masked language modeling with decoder-only next-token prediction.

**Next chapter:** [[AI/01_Courses/Build_LLM_From_Scratch/01_Data_And_Attention/02_Coding_Attention_Mechanisms|02 — Coding attention mechanisms]] takes the embedded input tensor and builds self-attention from dot products to a causal multi-head module.
