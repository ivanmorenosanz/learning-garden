---
type: course
domain: AI
level: intermediate
status: consolidated
sources:
  - "Sebastian Raschka (2024), Build a Large Language Model (From Scratch), Manning, ISBN 978-1-63343-716-6 — Chapters 6–7, Appendix A and Appendix E concepts"
  - "Hu et al. (2021) — LoRA: Low-Rank Adaptation of Large Language Models"
  - "Dettmers et al. (2023) — QLoRA: Efficient Finetuning of Quantized LLMs"
  - "Ouyang et al. (2022) — Training language models to follow instructions with human feedback"
  - "Rafailov et al. (2023) — Direct Preference Optimization: Your Language Model is Secretly a Reward Model"
  - "Schulman et al. (2017) — Proximal Policy Optimization Algorithms"
  - "Touvron et al. (2023) — LLaMA: Open and Efficient Foundation Language Models"
  - "DeepSeek-AI et al. (2025) — DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning"
related:
  - "[[AI/01_Courses/Build_LLM_From_Scratch/Build_LLM_From_Scratch|Build a Large Language Model (From Scratch)]]"
  - "[[AI/01_Courses/Build_LLM_From_Scratch/00_Study_Plan|00_Study_Plan]]"
  - "[[AI/01_Courses/Build_LLM_From_Scratch/02_GPT_Pretraining_And_Finetuning/02_Pretraining_Decoding_And_Weight_Loading|02 — Pretraining, decoding, and weight loading]]"
  - "[[AI/01_Courses/Build_Reasoning_Model_From_Scratch/Build_Reasoning_Model_From_Scratch|Build a Reasoning Model (From Scratch) (Stage 3B)]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Deep_Learning_And_Autograd|Deep Learning and Autograd]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Mathematics_For_AI|Mathematics for AI]]"
tags:
  - ai
  - llm
  - fine-tuning
  - classification
  - instruction-tuning
  - lora
  - qlora
  - rlhf
  - dpo
  - build-llm-from-scratch
created: 2026-12-24
updated: 2026-12-24
---

# 03 — Classification, instruction fine-tuning, and LoRA

> Up: [[AI/01_Courses/Build_LLM_From_Scratch/Build_LLM_From_Scratch|Build a Large Language Model (From Scratch)]] · Theme: [[AI/01_Courses/Build_LLM_From_Scratch/Build_LLM_From_Scratch|Theme 2 — GPT pretraining and finetuning]] · Prev: [[AI/01_Courses/Build_LLM_From_Scratch/02_GPT_Pretraining_And_Finetuning/02_Pretraining_Decoding_And_Weight_Loading|02 — Pretraining, decoding, and weight loading]] · Next: [[AI/01_Courses/Build_LLM_From_Scratch/03_PEFT_And_Modern_LLM_Architectures/01_Instruction_Finetuning_Templates_And_Judge_Eval|01 — Instruction finetuning templates and judge evaluation]]

> [!abstract] Abstract
> A pretrained GPT represents general next-token statistics, and Raschka's Chapters 6–7 adapt it to two downstream objectives: supervised classification replaces the vocabulary head with a task-specific classifier over one sequence representation, whereas instruction fine-tuning keeps the causal language-modeling head and trains on prompt–response pairs with loss masked on prompt tokens (`ignore_index=-100`) [1]. The chapter builds the supporting PyTorch data pipeline—`Dataset`, `DataLoader`, padding/collation, and DistributedDataParallel gradient averaging—from Appendix A [1]. Because full fine-tuning becomes prohibitive as model size grows, low-rank adaptation (LoRA) injects trainable factors $\frac{\alpha}{r}BA$ beside frozen weights with far fewer parameters [2], and QLoRA further quantizes frozen base weights to 4-bit NF4 while keeping adapters in higher precision [3]. The note closes the post-training pipeline with preference alignment—InstructGPT's reward-model PPO loop [4][6] and Direct Preference Optimization's closed-form reward substitution [5]—and hands off to Stage 3B's reinforcement learning for reasoning [8].

**In one sentence:** Fine-tuning turns a pretrained GPT into a task model either by swapping its head for classification or by training its language-modeling loss only on instruction responses, while LoRA, QLoRA, and preference-alignment methods make that adaptation cheap or align it with human preferences.

**If you remember only one thing:** The loss mask decides what the model learns: classification scores one label per sequence, instruction fine-tuning scores only response tokens, and LoRA/QLoRA change how many parameters receive gradients—not the objective itself.

> [!info] New to fine-tuning?
> A pretrained model is like a graduate who has read an enormous library but has never been given a specific job description. Classification fine-tuning hands them a multiple-choice form with a fixed set of answers; instruction fine-tuning trains them on worked examples of "question followed by a good answer" while grading only the answer, not the question; preference alignment then gives feedback on which of two answers a human prefers. LoRA is like asking the graduate to learn a small set of index cards clipped onto their existing notes instead of rewriting the entire library.

Figure 1 maps the adaptation choices covered in this note. Every downstream method starts from the same pretrained backbone and differs in what is trained, what the loss scores, and how parameters are updated.

```mermaid
flowchart TB
    P["Pretrained GPT backbone<br/>loaded from OpenAI or trained in Ch. 5"] --> C["Classification fine-tuning<br/>replace out_head with Linear(d, num_classes)<br/>cross-entropy on sequence label"]
    P --> I["Instruction fine-tuning<br/>keep causal LM head<br/>prompt-response pairs, mask prompt loss"]
    I --> L["Parameter-efficient adaptation<br/>LoRA frozen W0 + low-rank BA<br/>QLoRA 4-bit frozen base + adapters"]
    I --> A["Preference alignment<br/>RLHF: SFT -> reward model -> PPO<br/>DPO: direct preference loss"]
    C --> D["Deploy classifier"]
    L --> D2["Deploy or merge adapters"]
    A --> R["Reasoning RL (Stage 3B):<br/>verifiable rewards, GRPO/RLVR"]
```

*Figure 1: Adaptation routes from a pretrained GPT backbone. Classification swaps the head for a label space; instruction fine-tuning keeps the causal head and masks prompt tokens; LoRA/QLoRA reduce trainable parameters; preference alignment and reasoning RL optimize beyond likelihood [1][2][3][4][5].*

## 1. PyTorch data foundations: `Dataset`, `DataLoader`, and DDP

Before adapting the model, Appendix A establishes the PyTorch primitives used by both fine-tuning chapters [1]. A `torch.utils.data.Dataset` is any object implementing `__len__` and `__getitem__`, returning one encoded example on demand; a `DataLoader` wraps it to handle shuffling, mini-batching, automatic collation, and optional pinned host memory or multiprocessing. In language-modeling fine-tuning, the dataset stores tokenized sequences and the collate function pads each batch to a common length; the padding token must be excluded from the loss (or assigned a dedicated pad ID) so shorter examples do not train the model to predict padding [1].

```python
import torch
from torch.utils.data import Dataset, DataLoader

class ListDataset(Dataset):
    def __init__(self, texts, labels, tokenizer, max_length=128, pad_id=50256):
        self.examples = []
        for text, label in zip(texts, labels):
            ids = tokenizer.encode(text)[:max_length]
            ids += [pad_id] * (max_length - len(ids))
            self.examples.append((torch.tensor(ids, dtype=torch.long), torch.tensor(label)))

    def __len__(self):
        return len(self.examples)

    def __getitem__(self, idx):
        return self.examples[idx]

loader = DataLoader(ListDataset(["good movie", "bad movie"], [1, 0], tokenizer),
                    batch_size=2, shuffle=True, drop_last=True, pin_memory=True)
```

For multi-GPU training, Appendix A introduces **DistributedDataParallel (DDP)**: each GPU runs its own Python process with a full model copy, a `DistributedSampler` partitions the dataset into non-overlapping shards, each process computes forward and backward passes on its mini-batch, and the gradients are averaged (all-reduced) across processes before every replica applies the identical optimizer step [1]. DDP therefore keeps replicas synchronized without centralizing activations; only rank 0 should print or save checkpoints to avoid duplicate output and file races. Distributed training can be combined with ZeRO-stage memory sharding or tensor/pipeline parallelism when a model does not fit on one device [7].

```python
from torch.nn.parallel import DistributedDataParallel as DDP
from torch.utils.data.distributed import DistributedSampler

def prepare_ddp_loader(dataset, rank, world_size, batch_size=8):
    sampler = DistributedSampler(dataset, num_replicas=world_size, rank=rank, shuffle=True)
    loader = DataLoader(dataset, batch_size=batch_size, sampler=sampler,
                        drop_last=True, pin_memory=True)
    return loader, sampler

# inside a spawned per-GPU process:
# model = DDP(model.to(rank), device_ids=[rank])
# loader, sampler = prepare_ddp_loader(train_ds, rank, world_size)
# for epoch in range(epochs):
#     sampler.set_epoch(epoch)  # different shuffle across epochs
#     for x, y in loader:
#         ...  # loss.backward(); optimizer.step()
# if rank == 0: torch.save(model.module.state_dict(), "model.pth")
```

> [!warning] Production / technical rigor note
> DDP averages gradients across $W$ workers, so with per-GPU batch size $b$ the effective global batch is $W \times b$. If you keep the local learning rate unchanged while scaling up the world size, the update magnitude and convergence behavior change; modern practice either scales the learning rate with global batch or uses gradient accumulation to hold the global batch fixed. Also call `sampler.set_epoch(epoch)` each epoch so shuffles differ, and remember that `DistributedSampler` with `drop_last=False` duplicates samples to equalize shard lengths.

## 2. Classification fine-tuning

Raschka's classification task classifies SMS-style text as spoof or not-spoof (the book's spam dataset) with a binary label per message [1]. The adaptation is structurally simple: keep every pretrained transformer block and normalization layer, replace `out_head = nn.Linear(768, 50257, bias=False)` with `nn.Linear(768, num_classes)`, and read the hidden state of one token position after the final LayerNorm as the sequence representation. With the last token convention, the classifier head for two classes has only $768 \times 2 + 2 = 1{,}538$ parameters—tiny compared with the 163M backbone—so almost all learning capacity is already in the pretrained features [1].

> [!note] Formal definition — Classification adaptation
> For a padded input sequence $\mathbf{X}$ with non-padding length $T_b$, the GPT backbone produces $\mathbf{H}\in\mathbb{R}^{B\times T_{\max}\times d}$. Taking the final hidden vector $\mathbf{h}_b\in\mathbb{R}^{d}$ at the last non-padding position (or the last position for fixed-length batches):
>
> $$\mathbf{o}_b = \mathbf{W}_c \mathbf{h}_b + \mathbf{b}_c, \qquad \mathcal{L} = -\frac{1}{B}\sum_{b=1}^{B}\log\mathrm{softmax}(\mathbf{o}_b)_{y_b}.$$
>
> - $\mathbf{W}_c\in\mathbb{R}^{K\times d}$, $\mathbf{b}_c\in\mathbb{R}^{K}$: classification head parameters; $K$: number of classes.
> - $y_b\in\{0,\dots,K-1\}$: ground-truth class label; $\mathbf{o}_b$: class logits.
> - The causal language-modeling head is discarded; the pretrained output projection weights are not used in classification [1].

```python
class SpamClassifier(nn.Module):
    def __init__(self, pretrained_gpt, num_classes=2):
        super().__init__()
        self.backbone = pretrained_gpt
        self.backbone.out_head = nn.Linear(
            pretrained_gpt.out_head.in_features, num_classes
        )

    def forward(self, input_ids):
        hidden = self.backbone.trf_blocks(
            self.backbone.drop_emb(
                self.backbone.tok_emb(input_ids)
                + self.backbone.pos_emb(torch.arange(input_ids.shape[1], device=input_ids.device))
            )
        )
        hidden = self.backbone.final_norm(hidden)
        logits = self.backbone.out_head(hidden[:, -1, :])  # last-token representation
        return logits
```

Padding creates a subtle trap. If every example is padded to the same fixed length, taking hidden state at index `-1` reads a padding token whenever the real message is shorter than the maximum; the causal mask means that padding position has still attended to the real tokens, but its representation is driven by a padding embedding rather than a content token. The robust fix is to pad to the longest sequence in the *batch* and index each sequence's last real token via a stored length, or to pool the last non-padding token [1]. For a batch of fixed-length 120-token messages with no padding, `hidden[:, -1, :]` is correct and simple. During fine-tuning, one may freeze the backbone and train only the head (a linear probe), unfreeze the last transformer block plus final LayerNorm, or unfreeze all parameters; Raschka fine-tunes all parameters with the same cross-entropy + AdamW loop used for pretraining, just evaluating classification accuracy on a validation/test split instead of perplexity [1].

```python
def compute_accuracy(model, loader, device):
    model.eval()
    correct = total = 0
    with torch.no_grad():
        for input_ids, labels in loader:
            input_ids, labels = input_ids.to(device), labels.to(device)
            preds = model(input_ids).argmax(dim=-1)
            correct += (preds == labels).sum().item()
            total += labels.numel()
    return correct / total
```

*Table 1: Fine-tuning strategies for adapting a pretrained backbone.*

| Strategy | Trainable parameters | Head | Typical data need | Risk |
|---|---|---|---|---|
| Linear probe (frozen backbone) | $K d + K$ | Classification / regression | Very small | Underfits tasks unlike pretraining |
| Full fine-tuning | All 163M+ | Task head or LM head | Medium | Overfitting small data; catastrophic forgetting |
| Last-block fine-tuning | Final block + LN + head | Task head | Small–medium | Good capacity/cost balance |
| LoRA on attention/FFN | $\sim 1.3\text{M}$ (0.8%) for GPT-2-small [2] | Task head or LM head | Small–medium | LoRA rank/alpha sensitivity |
| QLoRA | LoRA adapters on 4-bit base [3] | Task head or LM head | Small–medium | Quantization error; kernel support constraints |

> [!question]- Think first: You have 1,000 labeled examples and a pretrained GPT-2. Why might freezing most of the backbone and training only the classification head outperform full fine-tuning on this dataset, and when would you instead unfreeze the last block?
> **Solution:** With only 1,000 labels, full fine-tuning has enough capacity to memorize the training split and can damage pretrained features (catastrophic forgetting), raising validation variance. A linear probe regularizes strongly by restricting optimization to a tiny head, so it often generalizes better. If the task vocabulary or domain is far from pretraining data, a frozen head may underfit; unfreezing the last transformer block plus final norm gives some task-specific feature adaptation while keeping most parameters fixed [1].

## 3. Instruction fine-tuning and prompt-loss masking

Instruction fine-tuning differs from classification in both output structure and loss. The model must generate a variable-length natural-language response given an instruction, so the vocabulary-sized causal language-modeling head stays intact and the objective remains next-token cross-entropy—but only response tokens should contribute to the loss [1]. Raschka formats each example with the Alpaca-style prompt template (instruction, optional input, response) and constructs a token-level label vector that equals the input IDs for response tokens and `-100` for prompt tokens; PyTorch's `cross_entropy` ignores targets equal to `-100` by default (`ignore_index=-100`) [1].

> [!note] Formal definition — Masked instruction loss
> For a formatted example split into prompt token IDs $\mathbf{p}$ (length $P$) and response token IDs $\mathbf{r}$ (length $R$), the full input is $\mathbf{x} = [\mathbf{p}; \mathbf{r}]$ and the label vector is $\mathbf{y} = [-100,\dots,-100; r_1,\dots,r_R]$ aligned with next-token prediction:
>
> $$\mathcal{L}_{\text{SFT}} = -\frac{1}{\sum_{t=1}^{T} m_t}\sum_{t=1}^{T} m_t \log p_\theta(x_t \mid x_{<t}), \qquad m_t = \mathbb{1}[y_t \ne -100].$$
>
> - $\mathbf{p}$: prompt/instruction tokens whose predictions are suppressed by the mask.
> - $\mathbf{r}$: response tokens (usually terminated by an end-of-text token) that supply gradient signal.
> - $m_t$: binary loss mask; $1$ on response tokens, $0$ on prompt and padding tokens.
> - $T = P + R$; the denominator counts only supervised response tokens, so the loss scale does not depend on prompt length [1].

```python
def format_input(entry):
    instruction_text = (
        "Below is an instruction that describes a task. "
        "Write a response that appropriately completes the request."
        f"\n\n### Instruction:\n{entry['instruction']}"
    )
    input_text = f"\n\n### Input:\n{entry['input']}" if entry.get("input") else ""
    return instruction_text + input_text

def encode_instruction_example(entry, tokenizer, max_len=1024):
    prompt = format_input(entry)
    response = f"\n\n### Response:\n{entry['output']}" + tokenizer.eos_token
    prompt_ids = tokenizer.encode(prompt)
    input_ids = tokenizer.encode(prompt + response)[:max_len]
    labels = list(input_ids)
    prompt_len = min(len(prompt_ids), len(labels))
    labels[:prompt_len] = [-100] * prompt_len
    return torch.tensor(input_ids), torch.tensor(labels)

def collate_instruction(batch, pad_id=50256):
    inputs = torch.nn.utils.rnn.pad_sequence(
        [x for x, _ in batch], batch_first=True, padding_value=pad_id
    )
    labels = torch.nn.utils.rnn.pad_sequence(
        [y for _, y in batch], batch_first=True, padding_value=-100
    )
    return inputs, labels

def instruction_loss(logits, labels):
    # logits: [B, T, V]; labels: [B, T] with -100 on prompt/pad positions
    return torch.nn.functional.cross_entropy(
        logits[:, :-1, :].reshape(-1, logits.size(-1)),
        labels[:, 1:].reshape(-1),
        ignore_index=-100,
    )
```

A worked masking example clarifies the off-by-one shift. Suppose the prompt encodes to 4 tokens $[10, 20, 30, 40]$ and the response to 3 tokens $[50, 60, 2]$ (where 2 is the end-of-text token). The concatenated input sequence has length 7: $[10, 20, 30, 40, 50, 60, 2]$, and the aligned label vector is $[-100, -100, -100, -100, 50, 60, 2]$. For next-token prediction, the logits at position $t$ predict the token at $t+1$, so `logits[:, :-1]` is matched against shifted labels `labels[:, 1:]` $= [-100, -100, -100, 50, 60, 2]$. Three entries carry gradient: position 3 predicts the first response token $50$ from the last prompt token $40$, position 4 predicts $60$ from $50$, and position 5 predicts EOS $2$ from $60$. The key invariant is that every label `-100` contributes zero loss and is excluded from the denominator, so the model is never rewarded for reproducing the instruction [1].

**Bad:** training on prompt+response with standard next-token loss over every position. The model wastes capacity memorizing prompt phrasing and can learn to continue instructions rather than answer them, and loss magnitude varies with prompt length.

**Good:** construct labels from the full sequence and set prompt positions (and padding) to `-100`; optionally include the last prompt token's transition to the first response token so the model learns when to start answering, and terminate responses with an EOS token so the model learns to stop [1].

*Table 2: Classification fine-tuning versus instruction fine-tuning.*

| Dimension | Classification fine-tuning (Ch. 6) [1] | Instruction fine-tuning (Ch. 7) [1] |
|---|---|---|
| Output head | New `Linear(d, K)` classifier | Original vocabulary projection retained |
| Loss | Cross-entropy over one label per sequence | Causal next-token cross-entropy masked to response tokens |
| Input format | Raw text plus label | Prompt–response template (Alpaca style) |
| Output at inference | Class logits / label | Generated token sequence |
| Primary metric | Accuracy / F1 / precision–recall | Perplexity on responses, human/LLM judge, task metrics |
| Padding handling | Take last non-pad token representation | Mask padding labels with `-100` |

> [!question]- Think first: If you forget to mask prompt tokens with `-100`, the model still learns something useful—what exactly goes wrong in the learned behavior and in the reported loss?
> **Solution:** The model is trained to predict instruction tokens too, so it learns the distribution of prompts (which is not the target task) and its gradient is dominated by prompt tokens whenever prompts are long. At inference, it may continue generating instruction-like text instead of switching to a response. The reported loss is also inflated or deflated depending on average prompt length and mixes two objectives, making cross-run comparisons misleading. Masking focuses all gradient on the conditional response distribution $\log p(y\mid x)$ [1].

## 4. Parameter-efficient fine-tuning: LoRA and QLoRA

Full fine-tuning updates every weight and therefore stores gradients and optimizer states for the whole model: for a 163M-parameter GPT-2-small in mixed precision with Adam, weights (~2 bytes) plus gradients (~2 bytes) plus master weights and two moments (~12 bytes) total roughly 16 bytes per parameter, about 2.6 GB before activations. **LoRA** (Low-Rank Adaptation) [2] freezes the pretrained weight matrix $W_0\in\mathbb{R}^{d_{\text{out}}\times d_{\text{in}}}$ and adds a low-rank update $\Delta W = \frac{\alpha}{r} B A$, where $A\in\mathbb{R}^{r\times d_{\text{in}}}$ and $B\in\mathbb{R}^{d_{\text{out}}\times r}$ with rank $r \ll \min(d_{\text{in}}, d_{\text{out}})$ [2]. Only $A$ and $B$ receive gradients; $A$ is initialized with small random Gaussian values and $B$ with zeros so $\Delta W = 0$ at the start of training, preserving the pretrained function exactly [2]. After training, the update can be merged into the base weight, $W = W_0 + \frac{\alpha}{r}BA$, making inference cost identical to the original model [2].

> [!note] Formal definition — LoRA forward and parameter budget
> For a frozen base weight $W_0\in\mathbb{R}^{d_{\text{out}}\times d_{\text{in}}}$ and rank $r$:
>
> $$\mathbf{h} = W_0\mathbf{x} + \frac{\alpha}{r}B A\mathbf{x}, \qquad \#\text{trainable} = r\,(d_{\text{in}}+d_{\text{out}}), \qquad \#\text{full} = d_{\text{in}}d_{\text{out}}.$$
>
> - $\mathbf{x}\in\mathbb{R}^{d_{\text{in}}}$: layer input; $\mathbf{h}\in\mathbb{R}^{d_{\text{out}}}$: layer output.
> - $A\in\mathbb{R}^{r\times d_{\text{in}}}$, $B\in\mathbb{R}^{d_{\text{out}}\times r}$: trainable low-rank factors; $B$ initialized to zero [2].
> - $\alpha$: scaling hyperparameter; $\alpha/r$ rescales the update so changing $r$ does not force re-tuning the learning rate [2].
> - Savings factor: $\frac{r(d_{\text{in}}+d_{\text{out}})}{d_{\text{in}}d_{\text{out}}} \approx \frac{2r}{d}$ when $d_{\text{in}} \approx d_{\text{out}} = d$.

```python
import math

class LoRALinear(nn.Module):
    def __init__(self, base: nn.Linear, r=8, alpha=16):
        super().__init__()
        self.base = base
        for p in self.base.parameters():
            p.requires_grad = False
        self.r = r
        self.scale = alpha / r
        self.A = nn.Parameter(torch.empty(r, base.in_features))
        self.B = nn.Parameter(torch.zeros(base.out_features, r))
        nn.init.kaiming_uniform_(self.A, a=math.sqrt(5))

    def forward(self, x):
        return self.base(x) + self.scale * (x @ self.A.T @ self.B.T)

    @torch.no_grad()
    def merge(self):
        self.base.weight.add_(self.scale * (self.B @ self.A))
        self.A.requires_grad_(False)
        self.B.requires_grad_(False)

    def state_dict(self, *args, **kwargs):
        # Save only adapters: base weights are shared/frozen
        full = super().state_dict(*args, **kwargs)
        return {k: v for k, v in full.items() if k in ("A", "B")}
```

The parameter arithmetic shows why LoRA is practical. For a single $768\times768$ attention projection with $r=8$, the factors contain $8\times768 + 768\times8 = 12{,}288$ parameters versus $768^2 = 589{,}824$, a 2.08% ratio. For GPT-2-small with LoRA applied to all four attention projections (`W_query`, `W_key`, `W_value`, `out_proj`) in 12 blocks, adapters total $12 \times 4 \times 12{,}288 = 589{,}824$ parameters; also adapting the two feed-forward projections adds $12 \times (30{,}720 + 30{,}720) = 737{,}280$, for $1{,}327{,}104$ trainable parameters—about 0.81% of the 163,009,536-parameter backbone. With $\alpha=16$ and $r=8$, the update is scaled by $\alpha/r = 2$.

```mermaid
flowchart LR
    X["Input x: d_in"] --> W0["Frozen base linear W0<br/>no gradients"]
    X --> A["Down-projection A<br/>r x d_in, Gaussian init"]
    A --> B["Up-projection B<br/>d_out x r, zero init"]
    B --> S["Scale alpha / r"]
    W0 --> ADD["Add"]
    S --> ADD
    ADD --> H["Output h: d_out"]
```

*Figure 2: LoRA low-rank branch injected beside a frozen pretrained linear layer. Only $A$ and $B$ are trained; the branch can later be merged into $W_0$ so inference uses a single dense matrix [2].*

**QLoRA** addresses memory when the frozen base itself is large [3]. It introduced three techniques: (1) **4-bit NormalFloat (NF4)** quantization of frozen base weights, an information-theoretically optimal quantile quantization for approximately normal weights; (2) **double quantization**, which quantizes the quantization constants themselves to save additional bits per parameter; and (3) **paged optimizers**, which offload optimizer states to CPU memory when GPU memory spikes [3]. Gradients flow through the frozen 4-bit weights to the LoRA adapters, which stay in BF16; the result is that a 163M-parameter base stored at 4 bits occupies about $0.5 \times 163\text{M} \approx 81.5$ MB instead of 621.8 MB in FP32, while the ~1.33M LoRA adapters plus their Adam states add roughly 16 MB—making even large models trainable on consumer hardware at the cost of quantization error and specialized kernels [3]. QLoRA is the same LoRA objective with a quantized frozen base, not a different loss. Together LoRA and QLoRA became standard adaptation tools across open-weight LLM ecosystems such as LLaMA [2][3][9].

*Table 3: Parameter and memory budget for GPT-2-small adaptation strategies.*

| Method | Trainable parameters | Approx. training-state memory (weights + grads + Adam moments) | Inference cost |
|---|---|---|---|
| Full fine-tune FP32 | 163,009,536 | ~2.6 GB + activations | Baseline |
| LoRA (attention + FFN, $r=8$) | 1,327,104 (0.81%) | ~16 MB adapters + frozen base | Mergeable: baseline |
| LoRA (attention only, $r=8$) | 589,824 (0.36%) | ~7 MB adapters + frozen base | Mergeable: baseline |
| QLoRA (4-bit base + LoRA) | 1,327,104 (0.81%) | ~81.5 MB 4-bit base + ~16 MB adapters + quantization constants | Dequantize or merge (merge in higher precision) |

> [!warning] Production / technical rigor note
> LoRA hyperparameters interact: the original paper finds $r$ as low as 1–4 sufficient on many tasks when adapters are applied broadly, and α/r acts as a fixed step-size multiplier; increasing α without adjusting learning rate can destabilize training [2]. Initializing $B$ to zero is critical—random initialization of both factors can destroy the pretrained mapping before training begins. When merging adapters into 4-bit quantized weights, merge in floating point first and then quantize if needed; merging directly in NF4 accumulates rounding error. Finally, adapters saved with `state_dict` filtering must be loaded after reconstructing the same base-layer placement and rank, because adapter keys and shapes depend on the injection pattern.

Choosing where to inject adapters—attention only versus attention plus feed-forward—is a deployment decision as much as an accuracy decision: broader placement improves adaptation per rank but increases adapter storage when many task-specific adapters are served side by side.

> [!question]- Think first: Why does LoRA initialize $B$ to zero rather than both $A$ and $B$ to zero, and what would happen to gradients if both were zero?
> **Solution:** With $B=0$ and $A$ random, the update $\frac{\alpha}{r}BA$ is zero initially, so the model starts exactly at the pretrained function, yet the gradient with respect to $B$ is proportional to $A\mathbf{x}$ and is non-zero, allowing learning to start immediately. If both $A$ and $B$ were zero, both factors would have zero gradient (the product rule gives $\partial\mathcal{L}/\partial A \propto B = 0$ and $\partial\mathcal{L}/\partial B \propto A = 0$), so the adapter would never move—a dead saddle point [2].

## 5. Preference alignment: from InstructGPT to DPO

Supervised instruction tuning teaches the model to imitate demonstration responses, but it does not directly optimize what humans prefer when multiple responses are plausible [4]. InstructGPT [4] introduced the three-stage pipeline now called **RLHF** (reinforcement learning from human feedback): (1) supervised fine-tuning on human-written demonstrations; (2) train a reward model to predict human preference from ranked pairs of responses; and (3) optimize the policy with Proximal Policy Optimization (PPO) [6] against the reward model while penalizing divergence from the SFT policy with a KL term so the model does not exploit reward-model errors [4]. The empirical headline was that a 1.3B-parameter InstructGPT model produced outputs preferred by human raters over the 175B GPT-3 model, showing how much alignment matters relative to raw scale [4].

**Direct Preference Optimization (DPO)** [5] simplifies the pipeline by observing that the RLHF objective with a KL penalty has a closed-form optimal policy whose reward can be written as $r(x,y) = \beta \log\frac{\pi_\theta(y\mid x)}{\pi_{\text{ref}}(y\mid x)} + \text{const}$. Substituting that reward into the Bradley–Terry preference model yields a direct classification loss over preferred ($y_w$) and dispreferred ($y_l$) response pairs, eliminating the separate reward model and the online RL sampling loop [5].

> [!note] Formal definition — Direct Preference Optimization loss
> For prompt $x$, chosen response $y_w$, rejected response $y_l$, policy $\pi_\theta$, reference policy $\pi_{\text{ref}}$ (usually the SFT model), and temperature $\beta>0$:
>
> $$\mathcal{L}_{\text{DPO}} = -\mathbb{E}_{(x,y_w,y_l)}\!\left[\log\sigma\!\left(\beta\left(\log\frac{\pi_\theta(y_w\mid x)}{\pi_{\text{ref}}(y_w\mid x)} - \log\frac{\pi_\theta(y_l\mid x)}{\pi_{\text{ref}}(y_l\mid x)}\right)\right)\right].$$
>
> - $y_w$: preferred ("winner") response; $y_l$: dispreferred ("loser") response; $\sigma$: logistic sigmoid [5].
> - $\pi_{\text{ref}}$: frozen reference policy; the log-ratio prevents unbounded drift from the SFT model.
> - $\beta$: controls how strongly the policy is pulled toward preference distinctions versus staying close to the reference (commonly around $0.1$).
> - The inner difference is the implicit reward margin in log-probability space; minimizing the loss increases the margin toward the preferred response [5].

```python
def sequence_logprob(logits, labels, ignore_index=-100):
    # logits: [B, T, V]; labels: [B, T]
    log_probs = torch.log_softmax(logits[:, :-1, :], dim=-1)
    target = labels[:, 1:].clamp(min=0).unsqueeze(-1)
    token_lp = log_probs.gather(-1, target).squeeze(-1)
    mask = (labels[:, 1:] != ignore_index).float()
    return (token_lp * mask).sum(dim=-1)

def dpo_loss(policy_logits_w, policy_logits_l,
             ref_logits_w, ref_logits_l,
             labels_w, labels_l, beta=0.1):
    pi_w = sequence_logprob(policy_logits_w, labels_w)
    pi_l = sequence_logprob(policy_logits_l, labels_l)
    ref_w = sequence_logprob(ref_logits_w, labels_w)
    ref_l = sequence_logprob(ref_logits_l, labels_l)
    margin = beta * ((pi_w - ref_w) - (pi_l - ref_l))
    return -torch.nn.functional.logsigmoid(margin).mean()
```

*Table 4: Alignment methods and their training requirements.*

| Method | Extra model | Data | Objective | Main failure mode |
|---|---|---|---|---|
| Supervised instruction tuning (SFT) | None | Prompt + demonstration response | Masked next-token cross-entropy | Imitates style but not necessarily preferences |
| RLHF with PPO [4][6] | Reward model + value network | Demonstrations + human preference pairs | Maximize reward minus KL to reference | Reward hacking; unstable RL tuning; many models in memory |
| DPO [5] | None (reference policy only) | Preference pairs $(x, y_w, y_l)$ | Closed-form logistic loss on log-ratio margin | Off-policy preference data; sensitivity to β and data quality |
| Reasoning RL (RLVR, Stage 3B) [8] | Optional verifier/reward | Problems with programmatic answer checks | Reinforcement learning on verifiable reward | Sparse reward, length hacking, verifier coverage |

> [!question]- Think first: Why does the DPO loss contain $\pi_{\text{ref}}$ in both numerator and denominator, and what would happen if you dropped the reference policy ratio and simply maximized $\log\pi_\theta(y_w\mid x) - \log\pi_\theta(y_l\mid x)$?
> **Solution:** The reference ratio anchors the policy near the SFT model and prevents the optimization from collapsing or exploiting degenerate continuations; it is the implicit KL regularizer derived from the RLHF objective [5]. Dropping it leaves an unbounded preference gradient that can push probabilities of preferred sequences to 1 and rejected ones to 0 regardless of plausibility, causing over-optimization and loss of general language ability. The ratio measures *relative change* from the trusted reference, not raw preference alone.

## Key takeaways

- A pretrained GPT is adapted by changing its head and loss, not its transformer blocks: classification swaps `out_head` for $K$ class logits, while instruction fine-tuning keeps the vocabulary head and masks prompt tokens with `ignore_index=-100` [1].
- `Dataset` defines per-example access and `DataLoader` handles batching, shuffling, padding, and pinning; DDP replicates the model per GPU, shards data via `DistributedSampler`, and all-reduces gradients so replicas stay identical [1].
- Classification fine-tuning scores one label per sequence and needs a careful choice of last non-padding token representation; its 1,538-parameter head shows how little new capacity is required [1].
- Instruction fine-tuning uses the Alpaca-style prompt template and computes loss only over response tokens, so the denominator and gradient depend solely on supervised response positions [1].
- LoRA freezes $W_0$ and learns $\frac{\alpha}{r}BA$ with $B$ initialized to zero; at $r=8$ across GPT-2-small attention and FFN it trains ~1.33M parameters (0.81%) and can be merged for zero inference overhead [2].
- QLoRA keeps LoRA's objective but stores the frozen base in 4-bit NF4 with double quantization and paged optimizers, trading quantization error for large memory reductions [3].
- Preference alignment moves beyond imitation: InstructGPT's SFT → reward model → PPO pipeline [4][6] optimizes human preferences, while DPO [5] reaches the same objective with a closed-form loss over preferred/rejected pairs and no reward model.
- Stage 3B extends this post-training stack to reasoning models trained with reinforcement learning on verifiable rewards [8].

## Chapter exam

Pass bar: answer every question from memory, including hand calculations for parameter counts and loss masking; this exam aligns with the solo pass standard in [[AI/01_Courses/Build_LLM_From_Scratch/00_Study_Plan|00_Study_Plan]].

### Question 1

A classification fine-tune replaces GPT-2-small's output head with a 5-class classifier. Compute the number of parameters in the new head and the fraction of total parameters that remain in the pretrained backbone (assume untied 163,009,536 backbone parameters before replacement).

> [!success]- Show solution
> **Answer:** New head has shape $5 \times 768$ weights plus 5 biases: $3{,}840 + 5 = 3{,}845$ parameters. The backbone before the old head had $163{,}009{,}536 - 38{,}597{,}376 = 124{,}412{,}160$ parameters. Total adapted model $= 124{,}412{,}160 + 3{,}845 = 124{,}416{,}005$, and the pretrained backbone is $124{,}412{,}160 / 124{,}416{,}005 \approx 99.997\%$ of the adapted model.
>
> **Why:** Replacing the 50,257-way vocabulary head with a $K$-way head discards 38.6M parameters and adds only $K(d+1)$; nearly all capacity and all inductive bias remain in the pretrained blocks.

### Question 2

You fine-tune a classifier on variable-length spam messages padded to the maximum dataset length with token ID 50256. Your implementation takes `hidden[:, -1, :]` for every example. What subtle bug occurs for short messages, and how do you fix it cleanly?

> [!success]- Show solution
> **Answer:** For a message shorter than the maximum length, the sequence ends with many padding tokens; the final position represents a padding token rather than the message content. Because causal attention lets that position attend to real tokens, it is not completely meaningless, but its representation is anchored on the padding embedding and depends on the arbitrary pad count, hurting and destabilizing accuracy. Fix by storing each example's real length and indexing the last real token per row (advanced indexing), or pad each batch only to that batch's longest sequence and gather the last non-pad index, or use mean pooling over non-pad positions.
>
> **Why:** Classification should read a representation of content, not padding; padding length is an artifact of batching, so the classifier must be invariant to it [1].

### Question 3

An instruction example has prompt tokens $[5, 9, 12]$ and response tokens $[7, 8, 3]$ (EOS). Write the full input ID sequence, the label sequence, and explain which token transitions contribute to the cross-entropy loss when using `logits[:, :-1]` against `labels[:, 1:]`.

> [!success]- Show solution
> **Answer:** Input sequence: $[5, 9, 12, 7, 8, 3]$ (length 6). Labels aligned with inputs: $[-100, -100, -100, 7, 8, 3]$; shifted labels for positions predicting the next token are $[-100, -100, 7, 8, 3]$ matched against logits at positions 0–4. Loss is computed on the three entries where the shifted label is not `-100`: position 2 predicts token 7 (first response token, from last prompt token), position 3 predicts 8, and position 4 predicts EOS 3. Positions 0 and 1 are masked.
>
> **Why:** The causal LM predicts token $t+1$ from logits at position $t$; masking the first prompt-length labels (and aligning the shift) restricts gradient to response generation, including the transition from prompt to first response token and the response-termination transition [1].

### Question 4

For a frozen $1024\times1024$ linear layer, compare full fine-tuning against LoRA with $r=4$, $r=16$, and $r=64$ in terms of trainable parameters and percentage of the full matrix. If $\alpha = 2r$, what is the scale factor in each case?

> [!success]- Show solution
> **Answer:** Full matrix $= 1024^2 = 1{,}048{,}576$. LoRA count $= r(1024+1024) = 2048r$: for $r=4$, $8{,}192$ (0.781%); $r=16$, $32{,}768$ (3.125%); $r=64$, $131{,}072$ (12.5%). With $\alpha=2r$, the scale $\alpha/r = 2$ is the same for all ranks—this is the reason practitioners tie α to r.
>
> **Why:** Low-rank factors store $r$ rows/columns instead of the full bidirection matrix; the ratio is $2r/d$, linear in rank, while tying α to r holds the update scale constant across rank choices [2].

### Question 5

Why does applying LoRA only to `out_proj` (rather than to all linear layers) save far fewer parameters but potentially capture less task adaptation? Are there cases where targeting only query/value projections is preferred?

> [!success]- Show solution
> **Answer:** The parameter saving per adapted matrix is the same (for $r=8$, 12,288 vs 589,824), so adapting one matrix instead of all attention/FFN matrices reduces trainable parameters proportionally (e.g., 147,456 vs 1.33M), but leaves most projections unable to specialize. Attention projections Q/K/V encode what tokens attend to; applying LoRA broadly across attention and FFN generally gives better task adaptation per rank [2]. Targeting only Q/V (or attention only) can be preferred when memory or adapter storage is extremely tight, when the task is close to pretraining, or when serving many task-specific adapters and adapter size matters.
>
> **Why:** Each adapted matrix adds an independent low-rank correction; breadth across layers typically matters more than rank within a single matrix for downstream quality [2].

### Question 6

Explain how DPO derives its loss from the RLHF objective. In your answer, state where the reward model disappeared and what role the reference policy plays.

> [!success]- Show solution
> **Answer:** The KL-regularized RLHF objective $\max_\pi \mathbb{E}_{y\sim\pi}[r(x,y)] - \beta\,\mathrm{KL}(\pi\|\pi_{\text{ref}})$ has an optimal policy satisfying $\pi^*(y\mid x) \propto \pi_{\text{ref}}(y\mid x)\exp(r(x,y)/\beta)$, which can be inverted to express the reward as $r(x,y) = \beta\log\frac{\pi^*(y\mid x)}{\pi_{\text{ref}}(y\mid x)} + \beta\log Z(x)$. Substituting this reward into the Bradley–Terry preference probability $\sigma(r(x,y_w)-r(x,y_l))$ cancels the prompt-dependent partition term $Z(x)$ and yields the DPO loss directly in terms of policy and reference log-probabilities. The separate reward model disappears because the policy itself parameterizes the implicit reward; $\pi_{\text{ref}}$ anchors the ratio and supplies the KL regularization [5].
>
> **Why:** The algebraic reparameterization turns a bilevel RL problem into a supervised binary classification over preference pairs while preserving the same optimum as the KL-constrained RLHF objective.

### Question 7

A team wants to fine-tune a 70B-parameter model on four 80 GB GPUs. List three concrete memory-saving levers from this chapter and estimate why full fine-tuning with Adam exceeds the hardware even before activations.

> [!success]- Show solution
> **Answer:** Full fine-tuning in mixed precision with Adam needs roughly 16 bytes per parameter (2-byte weight + 2-byte gradient + 4-byte FP32 master weight + 8 bytes for two Adam moments), so 70B parameters require about $70\times10^9 \times 16 \approx 1.12$ TB of optimizer/parameter state alone—far beyond $4\times80 = 320$ GB, before activations, so full fine-tuning at this scale typically requires sharded optimizers (ZeRO) across far more devices. Levers: (1) LoRA freezes the base and trains small low-rank adapters (~0.5–1% of parameters), eliminating gradients and optimizer states for the base; (2) QLoRA quantizes frozen base weights to 4-bit NF4 (~0.5 bytes/param) with double quantization and paged optimizers, cutting base storage dramatically; (3) activation checkpointing, gradient accumulation, and DDP/ZeRO-style sharding reduce activation and state duplication across devices [1][2][3][7].
>
> **Why:** Memory is dominated by per-parameter training state for full fine-tuning; parameter-efficient methods keep the base frozen and low-precision, moving optimizer state to a tiny adapter, while sharding distributes whatever remains across GPUs.

## References

[1] Sebastian Raschka (2024). *Build a Large Language Model (From Scratch).* Manning Publications, ISBN 978-1-63343-716-6. Chapters 6–7 and Appendix A — classification fine-tuning, instruction fine-tuning with prompt masking, PyTorch `Dataset`/`DataLoader`/DDP foundations, and parameter-efficient adaptation context.

[2] Edward J. Hu, Yelong Shen, Phillip Wallis, Zeyuan Allen-Zhu, Yuanzhi Li, Shean Wang, Lu Wang, and Weizhu Chen (2021). *LoRA: Low-Rank Adaptation of Large Language Models.* arXiv:2106.09685. https://arxiv.org/abs/2106.09685 — freezes pretrained weights and injects trainable low-rank decomposition matrices into transformer layers.

[3] Tim Dettmers, Artidoro Pagnoni, Ari Holtzman, and Luke Zettlemoyer (2023). *QLoRA: Efficient Finetuning of Quantized LLMs.* arXiv:2305.14314. https://arxiv.org/abs/2305.14314 — 4-bit NormalFloat quantization, double quantization, and paged optimizers for memory-efficient LoRA fine-tuning.

[4] Long Ouyang, Jeff Wu, Xu Jiang, Diogo Almeida, Carroll L. Wainwright, Pamela Mishkin, Chong Zhang, Sandhini Agarwal, Katarina Slama, Alex Ray, John Schulman, Jacob Hilton, Fraser Kelton, Luke Miller, Maddie Simens, Amanda Askell, Peter Welinder, Paul Christiano, Jan Leike, and Ryan Lowe (2022). *Training language models to follow instructions with human feedback.* arXiv:2203.02155. https://arxiv.org/abs/2203.02155 — InstructGPT pipeline of supervised fine-tuning, reward modeling from human comparisons, and PPO optimization.

[5] Rafael Rafailov, Archit Sharma, Eric Mitchell, Stefano Ermon, Christopher D. Manning, and Chelsea Finn (2023). *Direct Preference Optimization: Your Language Model is Secretly a Reward Model.* arXiv:2305.18290. https://arxiv.org/abs/2305.18290 — derives a closed-form preference loss that eliminates the explicit reward model and RL loop.

[6] John Schulman, Filip Wolski, Prafulla Dhariwal, Alec Radford, and Oleg Klimov (2017). *Proximal Policy Optimization Algorithms.* arXiv:1707.06347. https://arxiv.org/abs/1707.06347 — trust-region-style clipped policy-gradient optimization used in RLHF.

[7] Samyam Rajbhandari, Jeff Rasley, Olatunji Ruwase, and Yuxiong He (2019). *ZeRO: Memory Optimizations Toward Training Trillion Parameter Models.* arXiv:1910.02054. https://arxiv.org/abs/1910.02054 — partitions optimizer states, gradients, and parameters across devices for large-model training.

[8] DeepSeek-AI, Daya Guo, Dejian Yang, Haowei Zhang, Junxiao Song, et al. (2025). *DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning.* arXiv:2501.12948. https://arxiv.org/abs/2501.12948 — large-scale reinforcement learning with verifiable rewards for reasoning models.

[9] Hugo Touvron, Thibaut Lavril, Gautier Izacard, Xavier Martinet, Marie-Anne Lachaux, Timothée Lacroix, Baptiste Rozière, Naman Goyal, Eric Hambro, Faisal Azhar, Aurelien Rodriguez, Armand Joulin, Edouard Grave, and Guillaume Lample (2023). *LLaMA: Open and Efficient Foundation Language Models.* arXiv:2302.13971. https://arxiv.org/abs/2302.13971 — open LLM architecture and adaptation ecosystem associated with efficient fine-tuning.

**Next chapter:** Continue to [[AI/01_Courses/Build_LLM_From_Scratch/03_PEFT_And_Modern_LLM_Architectures/01_Instruction_Finetuning_Templates_And_Judge_Eval|01 — Instruction finetuning templates and judge evaluation]].
