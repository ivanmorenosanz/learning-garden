---
type: course
domain: AI
level: intermediate
status: consolidated
sources:
  - "Sebastian Raschka (2024), Build a Large Language Model (From Scratch), Manning, ISBN 978-1-63343-716-6 — Chapter 5 and Appendix D"
  - "Loshchilov & Hutter (2017) — Decoupled Weight Decay Regularization"
  - "Holtzman et al. (2019) — The Curious Case of Neural Text Degeneration"
  - "Hoffmann et al. (2022) — Training Compute-Optimal Large Language Models"
  - "Kaplan et al. (2020) — Scaling Laws for Neural Language Models"
  - "Kingma & Ba (2014) — Adam: A Method for Stochastic Optimization"
  - "Shannon (1951) — Prediction and Entropy of Printed English"
related:
  - "[[AI/01_Courses/Build_LLM_From_Scratch/Build_LLM_From_Scratch|Build a Large Language Model (From Scratch)]]"
  - "[[AI/01_Courses/Build_LLM_From_Scratch/00_Study_Plan|00_Study_Plan]]"
  - "[[AI/01_Courses/Build_LLM_From_Scratch/02_GPT_Pretraining_And_Finetuning/01_Implementing_GPT_From_Scratch|01 — Implementing GPT from scratch]]"
  - "[[AI/01_Courses/Build_LLM_From_Scratch/02_GPT_Pretraining_And_Finetuning/03_Classification_Instruction_Finetuning_And_LoRA|03 — Classification, instruction fine-tuning, and LoRA]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Deep_Learning_And_Autograd|Deep Learning and Autograd]]"
tags:
  - ai
  - llm
  - pretraining
  - cross-entropy
  - perplexity
  - adamw
  - decoding
  - sampling
  - gpt2
  - build-llm-from-scratch
created: 2026-12-24
updated: 2026-12-24
---

# 02 — Pretraining, decoding, and weight loading

> Up: [[AI/01_Courses/Build_LLM_From_Scratch/Build_LLM_From_Scratch|Build a Large Language Model (From Scratch)]] · Theme: [[AI/01_Courses/Build_LLM_From_Scratch/Build_LLM_From_Scratch|Theme 2 — GPT pretraining and finetuning]] · Prev: [[AI/01_Courses/Build_LLM_From_Scratch/02_GPT_Pretraining_And_Finetuning/01_Implementing_GPT_From_Scratch|01 — Implementing GPT from scratch]] · Next: [[AI/01_Courses/Build_LLM_From_Scratch/02_GPT_Pretraining_And_Finetuning/03_Classification_Instruction_Finetuning_And_LoRA|03 — Classification, instruction fine-tuning, and LoRA]]

> [!abstract] Abstract
> Pretraining a decoder-only language model minimizes the average negative log-likelihood of the next token under the shifted-window targets, a cross-entropy loss whose exponent, perplexity, expresses uncertainty as an effective vocabulary size [1][7]. Raschka's Chapter 5 trains the GPT-2-small architecture with AdamW decoupled weight decay [2], monitors training and validation loss to expose overfitting on the tiny "The Verdict" corpus, and applies Appendix D's linear learning-rate warmup, cosine decay, and gradient-norm clipping to stabilize updates [1]. Decoding is then reframed as sampling from a tempered distribution, with top-k truncation and nucleus (top-p) sampling [3] controlling the diversity–coherence trade-off. The chapter concludes by loading OpenAI's pretrained GPT-2 checkpoints through a transpose-and-rename weight mapping, and contextualizes the 5,145-token toy run against the compute-optimal scaling laws of Kaplan et al. [5] and Hoffmann et al. [4].

**In one sentence:** Pretraining minimizes next-token cross-entropy with AdamW and optional warmup/cosine/clipping schedules; decoding converts logits into text with temperature, top-k, or top-p sampling; and loading pretrained GPT-2 weights replaces a laptop-scale training run with an already-trained model.

**If you remember only one thing:** Cross-entropy and perplexity measure exactly one objective—probability assigned to the correct next token—and every decoding knob changes only how you sample from the trained distribution, not the model itself.

> [!info] New to language-model training?
> Imagine a student reading a novel with a sheet of paper covering every word after the next one. At each word, the student guesses the hidden word and receives a penalty equal to minus the logarithm of the probability they assigned to the actual word. A brilliant guess with probability 0.9 pays almost nothing; a guess with probability 0.001 pays about 6.9 units. Training is simply lowering that average penalty over millions of guesses, and perplexity is the penalty converted back into "how many equally likely words was I confused between?"

The pretraining flow has four distinct pieces—loss, optimizer, schedule, and decoding—that are easy to conflate. Figure 1 separates them so each can be debugged independently.

```mermaid
flowchart TB
    A["Unlabeled text corpus"] --> B["Tokenize and chunk into<br/>input x and shifted target y"]
    B --> C["Forward pass: GPTModel(x) -> logits"]
    C --> D["Cross-entropy loss<br/>flatten batch and token dims"]
    D --> E["Backward pass: gradients"]
    E --> F["Optional gradient clipping<br/>max L2 norm"]
    F --> G["AdamW step with<br/>warmup and cosine LR"]
    G --> H{"Epoch / eval interval<br/>reached?"}
    H -- "No: next batch" --> C
    H -- "Yes" --> I["Evaluate train and validation loss<br/>generate a sample"]
    I --> B
    G --> J["Save state_dict checkpoint"]
    J --> K["Load into GPTModel<br/>or fine-tune downstream"]
```

*Figure 1: End-to-end pretraining loop of Chapter 5 and Appendix D. Unlabeled text yields shifted next-token targets; loss gradients update parameters through AdamW, optional clipping, and a warmup/cosine learning-rate schedule; checkpoints feed downstream fine-tuning [1].*

## 1. Next-token cross-entropy and perplexity

Language modeling on unlabeled text requires no human labels: the target at position $t$ is the input token at position $t+1$ [1]. For a batch of token sequences, the model outputs logits $\mathbf{Z}\in\mathbb{R}^{B\times T\times V}$, and the loss compares the logits at every position with the shifted target IDs. Raschka computes it manually first—softmax, gather the target probabilities, take logarithms, average, negate—and then shows that `torch.nn.functional.cross_entropy` performs the identical computation numerically stably [1].

> [!note] Formal definition — Next-token cross-entropy and perplexity
> For logits $\mathbf{z}_{b,t}\in\mathbb{R}^{V}$ and target token $y_{b,t}\in\{0,\dots,V-1\}$:
>
> $$\mathcal{L} = -\frac{1}{BT}\sum_{b=1}^{B}\sum_{t=1}^{T}\log\frac{\exp(z_{b,t,y_{b,t}})}{\sum_{v=1}^{V}\exp(z_{b,t,v})}, \qquad \mathrm{PPL} = \exp(\mathcal{L}).$$
>
> - $B$: batch size; $T$: sequence length; $V$: vocabulary size (50,257 for GPT-2).
> - $z_{b,t,v}$: unnormalized logit for vocabulary entry $v$ at position $t$; $y_{b,t}$: correct next token.
> - $\mathcal{L}$: average negative log-likelihood in nats per token; lower is better, perfect prediction gives 0.
> - $\mathrm{PPL}$: geometric mean of inverse target probabilities; interpretable as the effective number of equally likely tokens the model is uncertain among [1][7].

The book's six-token worked example fixes the arithmetic: the two input rows are `[16833, 3626, 6100]` ("every effort moves") and `[40, 1107, 588]` ("I really like"), with shifted targets `[3626, 6100, 345]` and `[588, 428, 11311]`; these yield target probabilities $[7.4541\times10^{-5}, 3.1061\times10^{-5}, 1.1563\times10^{-5}]$ and $[3.9836\times10^{-5}, 1.6783\times10^{-5}, 4.7559\times10^{-6}]$. Their negative logarithms average to $\mathcal{L} = 10.7722$, and $\exp(10.7722) = 47{,}678.86$ suggests the untrained model is uncertain among roughly 47,679 tokens [1]. For reference, a uniform distribution over 50,257 tokens has loss $\ln(50{,}257) = 10.8249$ and perplexity 50,257; the randomly initialized model is barely better than uniform, as expected.

```python
import torch
import torch.nn.functional as F

def calc_loss_batch(input_batch, target_batch, model, device):
    input_batch = input_batch.to(device)
    target_batch = target_batch.to(device)
    logits = model(input_batch)
    return F.cross_entropy(logits.flatten(0, 1), target_batch.flatten())

@torch.no_grad()
def calc_loss_loader(data_loader, model, device, num_batches=None):
    total_loss = 0.0
    if len(data_loader) == 0:
        return float("nan")
    num_batches = len(data_loader) if num_batches is None else min(num_batches, len(data_loader))
    for i, (input_batch, target_batch) in enumerate(data_loader):
        if i >= num_batches:
            break
        total_loss += calc_loss_batch(input_batch, target_batch, model, device).item()
    return total_loss / num_batches
```

Two implementation details matter for correctness. First, `logits.flatten(0, 1)` collapses batch and token dimensions into $BT$ rows while `target_batch.flatten()` collapses them into $BT$ labels, matching `cross_entropy`'s `(N, C)` and `(N,)` signature [1]. Second, computing softmax explicitly before `cross_entropy` is numerically inferior: `cross_entropy` fuses log-softmax and negative log-likelihood using the log-sum-exp trick, avoiding underflow when logits are large. On "The Verdict" (20,479 characters, 5,145 GPT-2 tokens), the untrained model's training loss is 10.9876 and validation loss is 10.9811 before any updates [1].

*Table 1: Loss metrics for next-token language modeling.*

| Metric | Definition | Ideal value | Per-token interpretation |
|---|---|---|---|
| Cross-entropy loss | $-\frac{1}{N}\sum_i \log p_\theta(y_i\mid x_i)$ | 0 (perfect), $\ln V$ (uniform) | Average surprise in nats per token [1] |
| Perplexity | $\exp(\mathcal{L})$ | 1 (perfect), $V$ (uniform) | Effective branching factor / vocabulary uncertainty [1][7] |
| Bits per token | $\mathcal{L}/\ln 2$ | 0 | Average surprise in bits; used in compression analyses |
| Token-level accuracy | Fraction of argmax matches | 1.0 | Ignores probability calibration; can be high while perplexity is poor |

> [!question]- Think first: A model reports cross-entropy loss $2.0$ nats on held-out text. What is its perplexity, and does $\exp(\mathcal{L})$ depend on the vocabulary size or on the tokenizer used to produce the evaluation tokens?
> **Solution:** $\exp(2.0) \approx 7.39$, meaning the model is roughly as uncertain as a uniform choice among 7.4 next tokens. Perplexity depends on the tokenizer because different tokenizations change the sequence length and the set of prediction events—a character-level model and a BPE model have different perplexities on the same raw text and are not directly comparable. The formula itself uses the model's vocabulary $V$ through the softmax denominator [1][7].

## 2. AdamW and the training loop

The optimizer in Chapter 5 is AdamW [1][2], the decoupled weight-decay variant of Adam [6]. Standard Adam maintains first- and second-moment estimates of the gradient and scales each parameter's step by an adaptive preconditioner; AdamW applies weight decay directly to the parameters rather than adding the L2 penalty to the gradient before preconditioning, which gives consistent shrinkage across parameters with different gradient histories [2].

> [!note] Formal definition — AdamW update
> With learning rate $\eta_t$, decay $\lambda$, moment estimates $\mathbf{m}_t, \mathbf{v}_t$, bias corrections $\hat{\mathbf{m}}_t = \mathbf{m}_t/(1-\beta_1^t)$, $\hat{\mathbf{v}}_t = \mathbf{v}_t/(1-\beta_2^t)$:
>
> $$\boldsymbol{\theta}_{t} = \boldsymbol{\theta}_{t-1} - \eta_t\left(\frac{\hat{\mathbf{m}}_t}{\sqrt{\hat{\mathbf{v}}_t}+\varepsilon} + \lambda\,\boldsymbol{\theta}_{t-1}\right).$$
>
> - $\boldsymbol{\theta}_t$: model parameters after step $t$; $\mathbf{g}_t$: gradient of the loss at step $t$.
> - $\mathbf{m}_t = \beta_1\mathbf{m}_{t-1} + (1-\beta_1)\mathbf{g}_t$: exponential moving average of gradients (default $\beta_1=0.9$).
> - $\mathbf{v}_t = \beta_2\mathbf{v}_{t-1} + (1-\beta_2)\mathbf{g}_t^{\odot 2}$: exponential moving average of squared gradients (default $\beta_2=0.999$).
> - $\lambda \boldsymbol{\theta}_{t-1}$: decoupled weight decay applied outside the adaptive preconditioner; $\varepsilon$ avoids division by zero [2][6].

Raschka trains the 124M model on the 5,145-token story for 10 epochs with `torch.optim.AdamW(model.parameters(), lr=0.0004, weight_decay=0.1)`, batch size 2, sequence length 256, and nine training batches per epoch [1]. The training loop itself is the standard PyTorch skeleton wrapped in monitoring: for each batch, zero gradients, compute the loss, call `backward()`, and `step()`, while periodically switching to evaluation mode to measure training/validation loss and sample text from a fixed prompt. `evaluate_model` must call `model.eval()` and wrap computation in `torch.no_grad()`; `generate_and_print_sample` restores `model.train()` afterward so dropout remains active in the next training batch [1].

```python
import math

def evaluate_model(model, train_loader, val_loader, device, eval_iter):
    model.eval()
    with torch.no_grad():
        train_loss = calc_loss_loader(train_loader, model, device, num_batches=eval_iter)
        val_loss = calc_loss_loader(val_loader, model, device, num_batches=eval_iter)
    model.train()
    return train_loss, val_loss

def train_model_simple(model, train_loader, val_loader, optimizer, device,
                       num_epochs, eval_freq, eval_iter, start_context,
                       tokenizer, generate_fn):
    train_losses, val_losses, tokens_seen = [], [], []
    tokens_seen_count, global_step = 0, -1
    for epoch in range(num_epochs):
        model.train()
        for input_batch, target_batch in train_loader:
            optimizer.zero_grad()
            loss = calc_loss_batch(input_batch, target_batch, model, device)
            loss.backward()
            optimizer.step()
            tokens_seen_count += input_batch.numel()
            global_step += 1
            if global_step % eval_freq == 0:
                train_loss, val_loss = evaluate_model(
                    model, train_loader, val_loader, device, eval_iter
                )
                train_losses.append(train_loss)
                val_losses.append(val_loss)
                tokens_seen.append(tokens_seen_count)
                print(f"Ep {epoch+1} (Step {global_step:06d}): "
                      f"Train loss {train_loss:.3f}, Val loss {val_loss:.3f}")
        model.eval()
        with torch.no_grad():
            sample = generate_fn(model, start_context, tokenizer, device)
        print(sample.replace("\n", " "))
        model.train()
    return train_losses, val_losses, tokens_seen

optimizer = torch.optim.AdamW(model.parameters(), lr=0.0004, weight_decay=0.1)
```

**Bad:** computing validation loss with the model still in `train()` mode and gradients enabled. Dropout randomly zeroes hidden units, making validation loss noisy and optimistically/pessimistically biased, while autograd retains computation graphs and wastes memory.

**Good:** call `model.eval()` and wrap validation in `torch.no_grad()`, then restore `model.train()` before the next training batch, exactly as `evaluate_model` does [1].

The book's observed trajectory is diagnostic rather than a success story. Training loss falls from 9.781 at step 0 to 0.391 by epoch 10, while validation loss bottoms near 6.39 and slightly rises to 6.452; generated text moves from commas to memorized snippets of "The Verdict" [1]. The model has overfit the tiny training set, which is expected when repeating a 5,145-token corpus for multiple epochs. Real LLM pretraining normally streams a huge corpus for at most a small number of epochs; validation loss divergence is the signal to stop, add data, or regularize. Checkpointing is part of the loop: `torch.save(model.state_dict(), "model.pth")` saves parameters, and saving both `model_state_dict` and `optimizer_state_dict` preserves AdamW's moments so resumed training does not restart the optimizer's state [1]. After loading weights for inference, always call `model.eval()` to disable dropout [1].

*Table 2: Comparing the basic training loop with Appendix D's stabilized loop.*

| Feature | `train_model_simple` (Ch. 5) [1] | `train_model` with bells and whistles (App. D) [1] |
|---|---|---|
| Learning rate | Constant `lr=4e-4` | Linear warmup to peak, then cosine decay to `min_lr` |
| Gradient clipping | None | `clip_grad_norm_(max_norm=1.0)` after warmup |
| Extra tracking | Train/val loss, tokens seen | Also records per-step learning rates |
| Typical use | Short toy runs, clarity | Larger models where early steps can destabilize |

> [!question]- Think first: Why does AdamW's weight decay need to be decoupled from the adaptive gradient step, and what happens to a parameter with a tiny historical gradient under coupled L2?
> **Solution:** In coupled L2 (`Adam(weight_decay=...)`), the weight-decay gradient is added to $\mathbf{g}_t$ before dividing by $\sqrt{\hat{\mathbf{v}}_t}$, so a parameter with a small gradient history has a small denominator and receives a disproportionately large effective decay relative to its actual signal. AdamW applies $\eta_t \lambda \boldsymbol{\theta}_{t-1}$ directly, making the shrinkage uniform across parameter scales and independent of gradient variance [2].

## 3. Appendix D: warmup, cosine decay, and gradient clipping

Appendix D adds three stabilization techniques to the same training loop [1]. **Linear learning-rate warmup** starts from a very small `initial_lr` and increases it to `peak_lr` over `warmup_steps`, reducing the risk of large, destabilizing early updates. **Cosine decay** then decreases the learning rate along a half-cosine curve from `peak_lr` to `min_lr` as training progresses, decelerating parameter updates near the end to avoid overshooting minima. **Gradient clipping** caps the global L2 norm of all parameter gradients at `max_norm`, rescaling every gradient tensor by the same factor when the norm exceeds the threshold [1].

> [!note] Formal definition — Warmup, cosine decay, and gradient clipping
> For step $t$, total training steps $T_{\text{tot}}$, warmup steps $T_w$, initial/peak/minimum learning rates $\eta_{\text{init}}, \eta_{\text{peak}}, \eta_{\min}$:
>
> $$\eta_t = \begin{cases} \eta_{\text{init}} + t\cdot\dfrac{\eta_{\text{peak}}-\eta_{\text{init}}}{T_w}, & t < T_w,\\[6pt] \eta_{\min} + (\eta_{\text{peak}}-\eta_{\min})\cdot\tfrac{1}{2}\!\left(1+\cos\!\left(\pi\,\dfrac{t-T_w}{T_{\text{tot}}-T_w}\right)\right), & t \ge T_w.\end{cases}$$
>
> $$\text{If } \|\mathbf{G}\|_2 > c:\quad \mathbf{G}' = \mathbf{G}\cdot\frac{c}{\|\mathbf{G}\|_2}, \qquad \|\mathbf{G}\|_2 = \sqrt{\sum_i G_i^2}.$$
>
> - $t$: global optimizer step index; $T_w$: number of warmup steps; $c$: `max_norm`, typically $1.0$ [1].
> - $\mathbf{G}$: concatenation of all parameter gradients; $\mathbf{G}'$: clipped gradients with L2 norm at most $c$.
> - During warmup, clipping is typically skipped until the learning rate has reached its peak [1].

A worked numeric example makes both schedules concrete. With `initial_lr = 0.0001`, `peak_lr = 0.01`, and `warmup_steps = 20`, the increment is $(0.01-0.0001)/20 = 0.000495$ per step; at step 0 the rate is $0.0001$, and at step 19 it is $0.009505$, reaching $0.01$ at the first post-warmup step [1]. With `min_lr = 0.1 * initial_lr = 1e-5`, the cosine branch decays from $0.01$ toward $10^{-5}$ over the remaining steps. For clipping, suppose the flattened gradient vector has L2 norm 5 and `max_norm = 1.0`; the scaling factor is $1/5$, so every gradient component is multiplied by $0.2$ and the new norm is exactly 1. Raschka's illustration shows the largest gradient magnitude dropping from $0.0373$ before clipping to $0.0166$ after clipping with `max_norm=1.0` [1].

```python
def get_lr(step, total_steps, warmup_steps, initial_lr, peak_lr, min_lr):
    if step < warmup_steps:
        return initial_lr + step * (peak_lr - initial_lr) / warmup_steps
    progress = (step - warmup_steps) / max(1, total_steps - warmup_steps)
    return min_lr + (peak_lr - min_lr) * 0.5 * (1.0 + math.cos(math.pi * progress))

def train_step_with_schedule(model, input_batch, target_batch, optimizer,
                             device, step, total_steps, warmup_steps,
                             initial_lr, peak_lr, min_lr, max_norm=1.0):
    optimizer.zero_grad()
    for group in optimizer.param_groups:
        group["lr"] = get_lr(step, total_steps, warmup_steps, initial_lr, peak_lr, min_lr)
    loss = calc_loss_batch(input_batch, target_batch, model, device)
    loss.backward()
    if step >= warmup_steps:
        torch.nn.utils.clip_grad_norm_(model.parameters(), max_norm=max_norm)
    optimizer.step()
    return loss.item()
```

```mermaid
flowchart LR
    A["Step 0<br/>lr = initial_lr"] --> B["Linear warmup<br/>0..warmup_steps<br/>lr rises to peak_lr"]
    B --> C["Cosine decay<br/>remaining steps<br/>lr follows half-cosine to min_lr"]
    C --> D["End of training<br/>lr near min_lr"]
    E["Gradient clipping<br/>enabled after warmup<br/>global L2 norm <= 1.0"] -.-> B
    E -.-> C
```

*Figure 2: Learning-rate phase structure from Appendix D. Linear warmup protects early updates; cosine decay slows late updates; global gradient-norm clipping activates after warmup [1].*

> [!warning] Production / technical rigor note
> Warmup and clipping interact with optimizer step counting and gradient accumulation. In the book's `train_model`, `global_step` increments once per batch and the schedule uses `len(train_loader) * num_epochs` as the horizon; if you use gradient accumulation or resumable training, the step counter, total horizon, and LR schedule must all be derived from the same unit of update, or the cosine decay reaches its minimum at the wrong time. Also note that clipping before the first optimizer step does not change the gradient direction—only its norm—so it cannot fix a wrong loss or sign error.

## 4. Decoding strategies: temperature, top-k, and nucleus sampling

Greedy argmax produces the single highest-probability token at every step and therefore yields identical text on repeated runs with the same prompt [1]. To trade determinism for diversity, `generate` replaces argmax with sampling from a modified distribution. **Temperature scaling** divides the logits by $T > 0$ before softmax: $T < 1$ sharpens the distribution toward the mode (approaching greedy as $T \to 0$), $T = 1$ leaves the model distribution unchanged, and $T > 1$ flattens it toward uniformity [1]. **Top-k sampling** retains only the $k$ largest logits per step, sets all other logits to $-\infty$, and renormalizes via softmax, so the cumulative probability mass is concentrated on $k$ candidates [1]. **Nucleus (top-p) sampling**, introduced by Holtzman et al. [3], sorts the probabilities, accumulates them from the top, and keeps the smallest set whose cumulative mass reaches $p$ (for example $p = 0.9$); this adapts the candidate count per token better than a fixed $k$ when the model is very confident or very uncertain [3].

> [!note] Formal definition — Tempered truncated sampling
> Given logits $\mathbf{z}\in\mathbb{R}^{V}$, temperature $T>0$, top-$k$ set $\mathcal{K}_k$ of the $k$ largest coordinates, and nucleus set $\mathcal{N}_p = \min\{S \subseteq \{1,\dots,V\} : \sum_{v\in S} p_v \ge p\}$:
>
> $$\tilde{\mathbf{z}}_v = \begin{cases} z_v / T, & v \in \mathcal{S},\\ -\infty, & v \notin \mathcal{S},\end{cases} \qquad \mathbf{p} = \mathrm{softmax}(\tilde{\mathbf{z}}), \qquad \tilde{x}_{t+1} \sim \mathrm{Categorical}(\mathbf{p}),$$
>
> where $\mathcal{S} = \mathcal{K}_k \cap \mathcal{N}_p$ when both filters are enabled, and $p_v$ is the original softmax probability used to build the nucleus before temperature scaling [1][3].
>
> - $T$: temperature; $T=1$ preserves the trained distribution; $T \to 0$ recovers greedy argmax.
> - $k$: number of retained top logits (`top_k=None` disables the filter); $p$: cumulative probability threshold (`top_p=None` disables the nucleus filter).
> - Setting $T=0$ is handled by a special branch that takes argmax directly, avoiding division by zero [1].

The book's 9-token toy vocabulary (`closer, every, effort, forward, inches, moves, pizza, toward, you`) with logits $[4.51, 0.89, -1.90, 6.75, 1.63, -1.62, -1.89, 6.28, 1.79]$ gives greedy token `forward` (logit 6.75 at index 3) [1]. Plain multinomial sampling at $T=1$ chooses `forward` 582 times, `toward` 343 times, `closer` 73 times, and `inches` 2 times out of 1,000 draws; with top-$k=3$ the only candidates are `forward` (0.5775), `toward` (roughly 0.36), and `closer` (0.0615) after masking [1]. Raising temperature to 5 makes nonsensical continuations such as "every effort moves you pizza" appear roughly 4% of the time, while lowering it to 0.1 makes `forward` nearly certain [1]. Prefix temperature scaling with top-p gives the most practical control: high $p$ allows broad vocabulary exploration, while a lower $p$ truncates the long tail *per token* according to the shape of the distribution [3].

```python
@torch.no_grad()
def generate(model, idx, max_new_tokens, context_size, temperature=1.0,
             top_k=None, top_p=None):
    for _ in range(max_new_tokens):
        idx_cond = idx[:, -context_size:]
        logits = model(idx_cond)[:, -1, :]

        if top_k is not None:
            k = min(top_k, logits.size(-1))
            top_logits, _ = torch.topk(logits, k)
            logits = torch.where(
                logits < top_logits[:, -1:],
                torch.full_like(logits, float("-inf")),
                logits,
            )

        if top_p is not None:
            sorted_logits, sorted_idx = torch.sort(logits, descending=True, dim=-1)
            sorted_probs = torch.softmax(sorted_logits, dim=-1)
            cumulative = torch.cumsum(sorted_probs, dim=-1)
            remove = cumulative - sorted_probs >= top_p
            sorted_logits = sorted_logits.masked_fill(remove, float("-inf"))
            logits = torch.empty_like(logits).scatter_(1, sorted_idx, sorted_logits)

        if temperature > 0.0:
            probs = torch.softmax(logits / temperature, dim=-1)
            idx_next = torch.multinomial(probs, num_samples=1)
        else:
            idx_next = torch.argmax(logits, dim=-1, keepdim=True)
        idx = torch.cat((idx, idx_next), dim=1)
    return idx
```

*Table 3: Decoding strategy trade-offs and recommended uses.*

| Strategy | Parameters | Determinism | Failure mode when pushed | Typical use |
|---|---|---|---|---|
| Greedy argmax | none | Always identical | Repetitive, flat, memorized text | Deterministic tests, structured outputs |
| Temperature only | $T>0$ | Stochastic unless $T=0$ | $T$ high: incoherent tails; $T$ low: repetition | Creativity slider, with truncation |
| Top-k | $k$ | Stochastic with multinomial | Fixed $k$ too small: bland; too large: noise | Classic local generation, simple baselines |
| Nucleus / top-p [3] | $p \in (0,1]$ | Stochastic with multinomial | $p$ near 1: long-tail nonsense | General chat and open-ended generation |

> [!question]- Think first: Why can top-p with $p=0.9$ be more robust than top-k with $k=10$ when the model has one dominant token with probability 0.95?
> **Solution:** With top-p, the first token's probability already exceeds 0.9, so the nucleus collapses to that single token and generation avoids dragging in nine low-probability alternatives. Fixed top-k=10 keeps nine extra candidates regardless of mass, renormalizing their tiny probabilities upward and introducing random noise when the model was nearly certain. Conversely, when the distribution is flat over many plausible words, top-p widens automatically to include enough probability mass [3].

Practical serving stacks usually expose temperature together with top-p (or top-k) and disable truncation for tasks that need faithful copying, such as summarization, while enabling sharper truncation for open-ended dialogue [3]. To make `generate` behave exactly like deterministic greedy decoding, set `temperature=0.0` so the function takes the `argmax` branch directly; top-k and top-p can then be left `None`, since the cleanest deterministic setting disables both filters [1].

## 5. Loading pretrained OpenAI GPT-2 weights

Training on 5,145 tokens produces coherent local syntax but cannot teach broad language competence. OpenAI released GPT-2 checkpoints publicly, and Raschka's `download_and_load_gpt2(model_size="124M")` downloads seven files (checkpoint metadata, `encoder.json`, `hparams.json`, TensorFlow checkpoint data/index/meta, and `vocab.bpe`) and returns two dictionaries: `settings` (architecture hyperparameters) and `params` (nested weight tensors saved in TensorFlow's layout) [1]. To load them into the PyTorch `GPTModel`, three mismatches must be reconciled: the context length (1,024 vs the 256 used for laptop pretraining), the QKV bias flag (OpenAI uses bias vectors, so `qkv_bias=True`), and linear-weight orientation (TensorFlow stores matrices transposed relative to `nn.Linear`, so most weights are assigned `.T`) [1].

```python
import numpy as np

def assign(left, right):
    if left.shape != right.shape:
        raise ValueError(f"Shape mismatch. Left: {left.shape}, Right: {right.shape}")
    return torch.nn.Parameter(torch.tensor(right))

def load_weights_into_gpt(gpt, params):
    gpt.pos_emb.weight = assign(gpt.pos_emb.weight, params["wpe"])
    gpt.tok_emb.weight = assign(gpt.tok_emb.weight, params["wte"])
    for b in range(len(params["blocks"])):
        q_w, k_w, v_w = np.split(params["blocks"][b]["attn"]["c_attn"]["w"], 3, axis=-1)
        gpt.trf_blocks[b].att.W_query.weight = assign(
            gpt.trf_blocks[b].att.W_query.weight, q_w.T)
        gpt.trf_blocks[b].att.W_key.weight = assign(
            gpt.trf_blocks[b].att.W_key.weight, k_w.T)
        gpt.trf_blocks[b].att.W_value.weight = assign(
            gpt.trf_blocks[b].att.W_value.weight, v_w.T)

        q_b, k_b, v_b = np.split(params["blocks"][b]["attn"]["c_attn"]["b"], 3, axis=-1)
        gpt.trf_blocks[b].att.W_query.bias = assign(
            gpt.trf_blocks[b].att.W_query.bias, q_b)
        gpt.trf_blocks[b].att.W_key.bias = assign(
            gpt.trf_blocks[b].att.W_key.bias, k_b)
        gpt.trf_blocks[b].att.W_value.bias = assign(
            gpt.trf_blocks[b].att.W_value.bias, v_b)

        gpt.trf_blocks[b].att.out_proj.weight = assign(
            gpt.trf_blocks[b].att.out_proj.weight,
            params["blocks"][b]["attn"]["c_proj"]["w"].T)
        gpt.trf_blocks[b].att.out_proj.bias = assign(
            gpt.trf_blocks[b].att.out_proj.bias,
            params["blocks"][b]["attn"]["c_proj"]["b"])
        gpt.trf_blocks[b].ff.layers[0].weight = assign(
            gpt.trf_blocks[b].ff.layers[0].weight,
            params["blocks"][b]["mlp"]["c_fc"]["w"].T)
        gpt.trf_blocks[b].ff.layers[0].bias = assign(
            gpt.trf_blocks[b].ff.layers[0].bias,
            params["blocks"][b]["mlp"]["c_fc"]["b"])
        gpt.trf_blocks[b].ff.layers[2].weight = assign(
            gpt.trf_blocks[b].ff.layers[2].weight,
            params["blocks"][b]["mlp"]["c_proj"]["w"].T)
        gpt.trf_blocks[b].ff.layers[2].bias = assign(
            gpt.trf_blocks[b].ff.layers[2].bias,
            params["blocks"][b]["mlp"]["c_proj"]["b"])
        gpt.trf_blocks[b].norm1.scale = assign(
            gpt.trf_blocks[b].norm1.scale, params["blocks"][b]["ln_1"]["g"])
        gpt.trf_blocks[b].norm1.shift = assign(
            gpt.trf_blocks[b].norm1.shift, params["blocks"][b]["ln_1"]["b"])
        gpt.trf_blocks[b].norm2.scale = assign(
            gpt.trf_blocks[b].norm2.scale, params["blocks"][b]["ln_2"]["g"])
        gpt.trf_blocks[b].norm2.shift = assign(
            gpt.trf_blocks[b].norm2.shift, params["blocks"][b]["ln_2"]["b"])
    gpt.final_norm.scale = assign(gpt.final_norm.scale, params["g"])
    gpt.final_norm.shift = assign(gpt.final_norm.shift, params["b"])
    gpt.out_head.weight = assign(gpt.out_head.weight, params["wte"])
```

The final line implements weight tying for inference: `out_head.weight` is assigned the same `wte` tensor as the token embedding, matching GPT-2's 124M tied-parameter design [1]. Because the loaded configuration uses `qkv_bias=True`, the untied model now has 163,037,184 parameters and the tied model 124,439,808—the extra 27,648 parameters are the 36 QKV bias vectors across 12 blocks. After loading, the model should generate fluent text such as "Every effort moves you toward finding an ideal new way to practice..." when prompted; incoherent output almost always means a shape mapping or transpose bug, which `assign` catches as a shape mismatch rather than silent corruption [1].

*Table 4: Name mapping between OpenAI GPT-2 TensorFlow parameters and the PyTorch `GPTModel` [1].*

| OpenAI parameter key | `GPTModel` target | Orientation / notes |
|---|---|---|
| `wte` | `tok_emb.weight` and `out_head.weight` | Weight tying shared by both |
| `wpe` | `pos_emb.weight` | Learned absolute positions, 1024 rows |
| `blocks[b].attn.c_attn.w` | `W_query`, `W_key`, `W_value` weights | Split last axis in 3, then transpose |
| `blocks[b].attn.c_attn.b` | `W_query`, `W_key`, `W_value` biases | Split in 3; requires `qkv_bias=True` |
| `blocks[b].attn.c_proj.w` | `att.out_proj.weight` | Transpose |
| `blocks[b].mlp.c_fc`, `c_proj` | `ff.layers[0]`, `ff.layers[2]` | Transpose weights; copy biases |
| `ln_1`, `ln_2`, final `g`, `b` | `norm1`, `norm2`, `final_norm` scale/shift | Direct copy |

> [!warning] Production / technical rigor note
> The OpenAI GPT-2 checkpoints use **weight tying**, **QKV biases**, **bias terms in feed-forward projections**, and **biased LayerNorm variance** (`unbiased=False`). Any one mismatch degrades generation without necessarily raising a shape error—most visibly a wrong weight transpose or a missing QKV bias. Also note that `torch.load` defaults changed in recent PyTorch versions (`weights_only=True` for safety); when loading plain state dictionaries of tensors this is fine, but for checkpoints containing arbitrary objects pass `weights_only=False` only for trusted files.

## 6. Scaling laws and the real cost of pretraining

Chapter 5's 5,145-token story is an educational instrument, not a realistic pretraining corpus. Kaplan et al. measured power-law scaling of language-model loss with model size $N$, dataset size $D$, and compute $C$, finding smooth predictable gains across many orders of magnitude [5]. Hoffmann et al. later revisited the allocation and showed that for a fixed compute budget, most frontier models of the Kaplan era were too large and trained on too few tokens; their compute-optimal "Chinchilla" allocation trains roughly **20 tokens per parameter** [4]. Dense transformer training takes approximately $C \approx 6ND$ floating-point operations for a full forward-plus-backward pass over $D$ tokens.

> [!note] Formal definition — Compute-optimal scaling estimate
> For a dense transformer with $N$ non-embedding/total parameters trained on $D$ tokens:
>
> $$C \approx 6ND, \qquad D_{\text{opt}} \approx 20N, \qquad C_{\text{opt}} \approx 120N^{2}.$$
>
> - $N$: parameter count; $D$: training tokens; $C$: total training FLOPs (about 6 FLOPs per parameter per token, combining forward and backward passes).
> - $D_{\text{opt}} \approx 20N$: Chinchilla-style compute-optimal data budget [4]; Kaplan et al. recommended a different (larger-model, fewer-token) allocation before this correction [5].
> - $C_{\text{opt}} \approx 6N(20N) = 120N^2$: compute needed at that allocation.

For GPT-2-small with $N \approx 124\text{M}$ tied parameters, the 20-tokens-per-parameter rule estimates $D_{\text{opt}} \approx 2.48 \times 10^9$ tokens and $C_{\text{opt}} \approx 1.85 \times 10^{18}$ FLOPs. A 7-billion-parameter model implies $D_{\text{opt}} \approx 140$ billion tokens and $C_{\text{opt}} \approx 5.9 \times 10^{21}$ FLOPs; Raschka's comparison notes that Llama-2 7B was trained on roughly 2 trillion tokens for about 184,320 A100 GPU-hours, illustrating that modern production runs often exceed the strict compute-optimal point in favor of more data and stronger inference-time quality [1][4][5]. Relative to these numbers, "The Verdict" at 5,145 tokens is roughly six orders of magnitude below GPT-2-small's compute-optimal token budget—hence the value of loading OpenAI's weights for the fine-tuning chapters.

*Table 5: Scale comparison between the book's toy pretraining and compute-optimal estimates.*

| Setting | Parameters $N$ | Tokens $D$ | Tokens/param $D/N$ | $C \approx 6ND$ (FLOPs) |
|---|---|---|---|---|
| "The Verdict" toy run [1] | 124M tied | 5,145 | $4.1\times10^{-5}$ | $3.8\times10^{12}$ |
| GPT-2-small at Chinchilla ratio [4] | 124M | 2.48B | 20 | $1.85\times10^{18}$ |
| 7B model at Chinchilla ratio [4] | 7B | 140B | 20 | $5.88\times10^{21}$ |
| Llama-2 7B reported run [1] | 7B | 2T | ~286 | $8.4\times10^{22}$ (184,320 A100-hours) |

> [!question]- Think first: You have a fixed compute budget and a 1B-parameter model trained on only 25B tokens. According to Chinchilla scaling, should you grow the model to 2B parameters with the same budget, or train a smaller model longer? Justify quantitatively.
> **Solution:** At 1B parameters, Chinchilla's 20 tokens/parameter target is 20B tokens; 25B is already slightly beyond the compute-optimal point for that model size. Spending the same compute on a 2B-parameter model would require roughly 40B tokens and far more FLOPs per token, so the budget would allow far fewer tokens per parameter—making under-training worse. The better move is a roughly compute-matched allocation near 20 tokens/param (or a slightly smaller model with more data), not blindly doubling parameters [4].

## Key takeaways

- Next-token cross-entropy is the average negative log-probability of the correct shifted target; perplexity $\exp(\mathcal{L})$ converts it into an effective vocabulary uncertainty [1][7].
- The untrained GPT-2-small starts near $\ln(50257) \approx 10.82$ loss / 50,257 perplexity; on "The Verdict", training loss drops to ~0.39 while validation loss stalls near 6.4 because the 5,145-token corpus is tiny [1].
- AdamW applies weight decay directly to parameters outside Adam's adaptive preconditioner, giving cleaner regularization than coupled L2 [2][6].
- Appendix D's linear warmup stabilizes early updates, cosine decay slows late training, and global L2 gradient clipping (`max_norm=1.0`) bounds update magnitude after warmup [1].
- Temperature scales logits before softmax, top-k keeps $k$ logits, and nucleus (top-p) sampling keeps the smallest token set crossing cumulative probability $p$; combining low temperature with truncation gives the practical control knob [1][3].
- Loading OpenAI GPT-2 weights requires updating context length to 1,024, enabling `qkv_bias`, transposing linear weights, and tying `out_head.weight` to `wte`, yielding 124,439,808 tied parameters [1].
- Compute-optimal scaling (Chinchilla) suggests roughly 20 tokens per parameter and $C \approx 6ND$, showing that realistic pretraining is orders of magnitude larger than the book's laptop run [4][5].

## Chapter exam

Pass bar: solve all questions from memory and check calculations by hand; this exam aligns with the solo pass standard in [[AI/01_Courses/Build_LLM_From_Scratch/00_Study_Plan|00_Study_Plan]].

### Question 1

A batch has two sequences of length 4 and vocabulary size 100. The model assigns probability 0.8 to each of the 8 correct next tokens. Compute the cross-entropy loss and perplexity.

> [!success]- Show solution
> **Answer:** $\mathcal{L} = -\frac{1}{8}\sum_{i=1}^{8}\ln(0.8) = -\ln(0.8) \approx 0.2231$ nats; perplexity $= \exp(0.2231) = 1/0.8 = 1.25$.
>
> **Why:** Every token has identical probability 0.8, so the average of identical log terms equals one log term. Perplexity is simply the reciprocal of the geometric mean target probability.

### Question 2

Given logits $[2.0, 0.0, -1.0]$ and target class index 2, compute the step-by-step softmax probabilities, the negative log-likelihood, and explain why `F.cross_entropy(logits, target)` is numerically preferred over manual softmax then `log`.

> [!success]- Show solution
> **Answer:** $\exp(\mathbf{z}) = [7.389, 1.0, 0.368]$; sum $= 8.757$; probabilities $[0.8438, 0.1142, 0.0420]$. Target probability is 0.0420, so loss $= -\ln(0.0420) = 3.170$ nats. `cross_entropy` computes log-sum-exp directly, $ \log\sum_v e^{z_v} - z_y$, avoiding overflow in $e^{z_v}$ for large logits and avoiding underflow when taking `log` of tiny softmax values.
>
> **Why:** Numerically, $e^{z}$ can overflow and softmax probabilities can underflow to zero, making `log(0)` infinite; the fused log-softmax formulation is stable across the full logit range.

### Question 3

Explain the difference between Adam with `weight_decay=0.1` and AdamW with `weight_decay=0.1`. Under what parameter condition will the effective shrinkage differ most?

> [!success]- Show solution
> **Answer:** In Adam with weight decay, the decay term $\lambda\theta$ is added to the gradient and then divided by the adaptive denominator $\sqrt{\hat{v}_t}+\varepsilon$; parameters with small squared-gradient history get a larger effective decay. AdamW applies $\eta\lambda\theta$ directly to the weight update, independent of $\hat{v}_t$. The difference is largest for parameters whose gradient magnitudes vary widely or stay very small (for example embeddings of rare tokens or unused biases).
>
> **Why:** Decoupled decay yields uniform proportional shrinkage; coupled L2 under Adam is distorted by the per-parameter preconditioner [2][6].

### Question 4

A training run has total steps 1,000 and warmup steps 100, with `initial_lr=1e-5`, `peak_lr=5e-4`, `min_lr=1e-5`. Compute the learning rate at steps 0, 50, 100, and 1,000 using the Appendix D schedule.

> [!success]- Show solution
> **Answer:** Step 0: $10^{-5}$. Step 50: $10^{-5} + 50(5\times10^{-4}-10^{-5})/100 = 10^{-5} + 50(4.9\times10^{-6}) = 2.55\times10^{-4}$. Step 100: post-warmup cosine with progress 0 gives $\eta_{\min} + (\eta_{\max}-\eta_{\min})(1+1)/2 = 5\times10^{-4}$ (peak). Step 1,000: progress $= (1000-100)/(1000-100)=1$, so $\cos(\pi)=-1$ and $\eta = \eta_{\min} = 10^{-5}$.
>
> **Why:** The warmup branch is a linear ramp that reaches peak at the boundary; the cosine branch starts at $\cos(0)=1$ (peak) and ends at $\cos(\pi)=-1$ (minimum).

### Question 5

You are given logits over four tokens: $[3.0, 2.0, 1.0, 0.0]$. Apply temperature $T=0.5$ and top-p with $p=0.9$. Show the surviving tokens and their final probabilities.

> [!success]- Show solution
> **Answer:** First compute the top-p nucleus before temperature: original probabilities are $\mathrm{softmax}([3,2,1,0]) \approx [0.644, 0.237, 0.087, 0.032]$, cumulative $[0.644, 0.881, 0.968, 1.000]$. The smallest set reaching 0.9 is the first three tokens (0.968), so the fourth logit is masked. With $T=0.5$, scaled logits are $[6,4,2,-\infty]$; softmax gives $[0.8668, 0.1173, 0.0159, 0]$, summing to 1.
>
> **Why:** The nucleus is chosen from the unscaled probability distribution; temperature reshapes the retained logits afterward, and masking with $-\infty$ assigns exactly zero probability to excluded tokens.

### Question 6

You load OpenAI's GPT-2 124M weights into `GPTModel` but forget to set `qkv_bias=True`. What error, if any, appears at weight-loading time, and what happens if you accidentally omit the `.T` transpose on `c_proj` weights?

> [!success]- Show solution
> **Answer:** The bias assignment targets `gpt.trf_blocks[b].att.W_query.bias`, which is `None` when `qkv_bias=False`; `assign(left=None, right=q_b)` fails when checking `left.shape`, raising an `AttributeError`/`ValueError` rather than silently loading. Omitting `.T` on a square `c_proj` weight has the right shape, so `assign` does not complain, but the model multiplies activations by the transpose of the trained matrix and produces degraded or nonsensical text; transpose errors are caught best by comparing generated samples or output logits against a reference implementation.
>
> **Why:** Shape checks catch rectangular mismatches and `None` targets, but square matrices hide orientation bugs; random-looking fluent failures are the hallmark of silent transpose mistakes [1].

### Question 7

A team trains a 350M-parameter model on 5B tokens unintentionally. Use the Chinchilla 20-tokens-per-parameter rule and $C \approx 6ND$ to determine whether the run is undertrained, over-trained, or compute-optimal, and recompute the recommended token budget and FLOPs.

> [!success]- Show solution
> **Answer:** Recommended $D_{\text{opt}} \approx 20 \times 0.35\text{B} = 7\text{B}$ tokens; 5B tokens is only ~14.3 tokens/parameter, so the model is undertrained relative to compute-optimal. Compute at 5B tokens: $6 \times 3.5\times10^{8} \times 5\times10^{9} = 1.05\times10^{19}$ FLOPs. To reach 7B tokens requires $6 \times 3.5\times10^{8} \times 7\times10^{9} = 1.47\times10^{19}$ FLOPs, or one could instead use a smaller model at the same compute budget.
>
> **Why:** Under Chinchilla allocation, extra compute is better spent reaching ~20 tokens/parameter (or balancing model size and data) than under-training a large model; the exact coefficient depends on architecture and tokenizer [4].

## References

[1] Sebastian Raschka (2024). *Build a Large Language Model (From Scratch).* Manning Publications, ISBN 978-1-63343-716-6. Chapter 5 and Appendix D — evaluation loss, perplexity, training loop, AdamW, saving/loading, decoding strategies, OpenAI GPT-2 weight loading, learning-rate warmup, cosine decay, and gradient clipping.

[2] Ilya Loshchilov and Frank Hutter (2017). *Decoupled Weight Decay Regularization.* arXiv:1711.05101. https://arxiv.org/abs/1711.05101 — introduces AdamW and separates weight decay from adaptive gradient updates.

[3] Ari Holtzman, Jan Buys, Li Du, Maxwell Forbes, and Yejin Choi (2019). *The Curious Case of Neural Text Degeneration.* arXiv:1904.09751. https://arxiv.org/abs/1904.09751 — analyzes likelihood maximization failure modes and introduces nucleus (top-p) sampling.

[4] Jordan Hoffmann, Sebastian Borgeaud, Arthur Mensch, Elena Buchatskaya, Trevor Cai, Eliza Rutherford, Diego de Las Casas, Lisa Anne Hendricks, Johannes Welbl, Aidan Clark, Tom Hennigan, Eric Noland, Katie Millican, George van den Driessche, Bogdan Damoc, Aurelia Guy, Simon Osindero, Karen Simonyan, Erich Elsen, Jack W. Rae, Oriol Vinyals, and Laurent Sifre (2022). *Training Compute-Optimal Large Language Models.* arXiv:2203.15556. https://arxiv.org/abs/2203.15556 — Chinchilla scaling analysis showing models should be trained with roughly 20 tokens per parameter for fixed compute.

[5] Jared Kaplan, Sam McCandlish, Tom Henighan, Tom B. Brown, Benjamin Chess, Rewon Child, Scott Gray, Alec Radford, Jeffrey Wu, and Dario Amodei (2020). *Scaling Laws for Neural Language Models.* arXiv:2001.08361. https://arxiv.org/abs/2001.08361 — empirical power-law scaling of language-model loss with parameters, data, and compute.

[6] Diederik P. Kingma and Jimmy Ba (2014). *Adam: A Method for Stochastic Optimization.* arXiv:1412.6980. https://arxiv.org/abs/1412.6980 — introduces Adam's adaptive moment estimates that AdamW modifies with decoupled decay.

[7] Claude E. Shannon (1951). *Prediction and Entropy of Printed English.* Bell System Technical Journal, 30(1), 50–64. DOI: 10.1002/j.1538-7305.1951.tb01366.x — foundational entropy and perplexity framing for stochastic prediction of text.

**Next chapter:** [[AI/01_Courses/Build_LLM_From_Scratch/02_GPT_Pretraining_And_Finetuning/03_Classification_Instruction_Finetuning_And_LoRA|03 — Classification, instruction fine-tuning, and LoRA]]
