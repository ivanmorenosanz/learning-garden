---
type: concept
domain: AI
level: advanced
status: consolidated
sources:
  - "Olsson et al. (2022) — In-context Learning and Induction Heads"
  - "Elhage et al. (2022) — Toy Models of Superposition"
  - "Cunningham et al. (2023) — Sparse Autoencoders Find Highly Interpretable Features in Language Models"
related:
  - "[[AI/02_Atomic_Concepts/01_Foundations/Transformers_Attention_And_KV_Cache|Transformers, Attention, and KV Cache]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Tokenization_And_Embeddings|Tokenization and Embeddings]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Deep_Learning_And_Autograd|Deep Learning and Autograd]]"
  - "[[AI/02_Atomic_Concepts/05_Production_And_Governance/AI_Alignment_Safety_And_Governance|AI Alignment, Safety, and Governance]]"
tags:
  - ai
  - interpretability
  - mechanistic-interpretability
  - superposition
  - sparse-autoencoders
  - representation-engineering
created: 2026-12-24
updated: 2026-12-24
---

# Mechanistic Interpretability and Representation Engineering

> Up: [[AI/00_MOCs/MOC_AI|AI Engineering MOC]] · Group: 01 — Foundations and core models

> [!abstract] Abstract
> Mechanistic interpretability reverse-engineers a trained Transformer into understandable components and circuits: the residual stream acts as a shared communication bus, attention heads read and write linear subspaces, and composed heads form circuits such as the induction heads that implement in-context copying [1]. Because networks store more features than they have dimensions, features overlap in superposition and individual neurons become polysemantic [2]. Sparse autoencoders decompose activations into a large dictionary of sparse, largely monosemantic features by dictionary learning [3], while causal interventions such as activation patching, path patching, and causal scrubbing test whether a hypothesized circuit actually carries the computation. Representation engineering extends these tools to safety: linear probes and steering vectors detect or shift concepts such as refusal, deception, or sentiment at inference time, with careful attention to dose, layer, and side effects.

**In one sentence:** Mechanistic interpretability explains a language model by treating the residual stream as a communication channel, identifying circuits such as induction heads, decomposing superposed features with sparse autoencoders, and testing explanations causally through patching and steering interventions.

**If you remember only one thing:** A convincing interpretation is not a pretty feature visualization; it is a causal claim that survives ablation, patching, and dose-response checks without breaking unrelated behavior.

## 1. Intuition and formal definitions

Think of a Transformer as a team of editors annotating a shared document (the residual stream). Each layer reads from the document, computes something, and adds a marginal update back to the same document; the final unembedding reads the top of the page to produce logits. Because every layer reads and writes the same fixed-width vector, the residual stream is both a **communication channel** and a **limited bandwidth bottleneck**. Most of the interesting interpretability questions follow from that picture: which directions carry which features, which heads read which earlier directions and write which later ones, and how much information is compressed into a single vector.

```mermaid
flowchart LR
  E["Token + position embeddings"] --> R1["Residual stream: block 1"]
  R1 --> H1["Attention heads read subspaces, write updates"]
  H1 --> R2["Residual stream: block 2"]
  R2 --> MLP["MLPs read and write features"]
  MLP --> RL["Final residual stream"]
  RL --> U["Unembedding to logits"]
  R2 -. "logit lens probe" .-> U
  R1 --> CIRC["Circuit: previous-token head + induction head"]
  CIRC --> COPY["In-context copying behavior"]
```
*Figure 1: The residual stream as a shared bus, with circuits and probes reading from it.*

### 1.1 The residual stream as a communication channel

In a pre-LayerNorm Transformer, layer $\ell$ updates the residual stream in two sub-steps: $x'_{\ell} = x_{\ell-1} + \text{Attn}_{\ell}(\text{LN}(x_{\ell-1}))$ and $x_{\ell} = x'_{\ell} + \text{MLP}_{\ell}(\text{LN}(x'_{\ell}))$. Unrolling the recursion gives:

$$
x_L = x_0 + \sum_{\ell=1}^{L}\left( a_{\ell} + m_{\ell} \right),
$$

where $x_0 = E_{\text{tok}} + E_{\text{pos}}$ is the embedding, $a_\ell$ is the attention output, and $m_\ell$ is the MLP output at layer $\ell$. Each term is a vector in the same space $\mathbb{R}^{d}$; attention and MLP matrices can be interpreted as projections onto read directions and write directions. A linear path from token embedding $W_E$ through an attention head's output-value circuit $W_{OV}$ and unembedding $W_U$ has an effective **virtual weight** $W_U W_{OV} W_E^{\top}$ that describes which source tokens contribute to which logit directions. The stream has only $d$ dimensions per token, so the number of independent features that can be represented is bounded by the geometry of near-orthogonal directions in $\mathbb{R}^{d}$.

### 1.2 Logit lens and tuned lens

The **logit lens** applies the model's unembedding matrix $W_U$ directly to an intermediate residual stream $x_\ell$ after an optional layer-norm and softmax:

$$
p_\ell = \text{softmax}\left( W_U\, \text{LN}(x_\ell) \right).
$$

Comparing $p_\ell$ across layers shows how the model's prediction sharpens: early layers encode broad topical guesses, middle layers enrich factual associations, and late layers commit to specific tokens. The **tuned lens** improves on this by training a small affine probe $A_\ell x_\ell + b_\ell$ per layer to predict the final logits from intermediate states, correcting for the fact that early residual states are not in a basis the unembedding directly expects. Both methods are read-only diagnostics: they suggest which layers matter but do not prove that the information read by the lens is used by downstream computation.

### 1.3 Induction heads and in-context learning circuits

**Induction heads** implement pattern completion of the form `[A][B] ... [A] -> [B]` by combining two operations [1]. A **previous-token head** at an earlier layer attends to position $i-1$ and writes information about token $A$ into the residual stream at position $i$; an **induction head** at a later layer attends from the current query position to any earlier position whose stored token matches the token after the current query, then copies the following token. In attention notation, the first head attends to the previous token using a positional shift, and the second head forms an identity-match circuit $W_{QK}$ that compares the current token's key with the earlier token's key and uses $W_{OV}$ to copy the value.

The empirical signature is a sharp phase change during training: around the time the previous-token head and induction head form, the model's loss on repeated subsequences drops abruptly, and ablating the induction heads destroys most of that gain and much of the model's few-shot in-context learning [1]. This supports the hypothesis that in-context learning in Transformers relies heavily on copying and pattern-matching circuit mechanisms rather than only on abstract task inference.

> [!question]- Think first: An induction head must look up the token that followed an earlier occurrence of the current token. Why does it require a previous-token head (or equivalent) at an earlier layer rather than reading token identity alone?
> **Solution:** A normal attention head at position $i$ has access to token content at position $i$, and can attend to earlier positions $j$ where the same token $A$ occurs, but to predict $B$ it needs to know the token at position $j+1$. The previous-token head writes information about the token at position $j$ into the residual stream at position $j+1$, so a later induction head can attend to positions containing token $A$ and read the stored "token that was at $j$" at the next position, effectively retrieving the follower $B$.

### 1.4 Superposition and polysemanticity

A network with $d$ dimensions would need $d$ orthogonal directions to encode $d$ features without interference, but real models exhibit many more features than dimensions and individual neurons respond to unrelated concepts. **Toy Models of Superposition** shows that when features are sparse, a network can store $m > d$ features in $d$ dimensions in a weighted sum $x = \sum_i f_i a_i$ using near-orthogonal but non-orthogonal directions, accepting small interference because each feature activates rarely [2]. For feature $i$ with importance $I_i$ and activation density $p_i$, the reconstruction objective trades off reconstruction error against interference:

$$
\mathcal{L} = \sum_{i} I_i\, p_i \left(1 - \lVert a_i \rVert^2\right)^2 + \sum_{i \neq j} I_i I_j\, p_i p_j \left(a_i \cdot a_j\right)^2.
$$

| Symbol | Meaning |
| --- | --- |
| $d$ | Dimension of the representation space |
| $m$ | Number of features the model stores |
| $a_i \in \mathbb{R}^{d}$ | Direction representing feature $i$ |
| $I_i$ | Importance of feature $i$ in the loss |
| $p_i$ | Sparsity (probability that feature $i$ is active) |
| First term | Encourages unit-norm feature directions so active features are represented faithfully |
| Second term | Penalizes pairwise interference when features co-occur |

For low sparsity, the optimal solution assigns orthogonal directions to the most important features and drops or shrinks the rest; as sparsity increases, the phase diagram shows geometric structures such as antipodal pairs, triangles, and higher-dimensional polytopes emerging as the best packing of overlapping features [2]. The key insight is that **polysemantic neurons are a consequence of compression, not a bug**: a neuron may participate in several feature directions because the model packs more concepts than it has dimensions.

### 1.5 Sparse autoencoders and dictionary learning

A sparse autoencoder (SAE) tries to undo superposition by decomposing an activation vector $x \in \mathbb{R}^{d}$ into a sparse combination of many dictionary directions [3]:

$$
f(x) = \operatorname{ReLU}\left( W_{\text{enc}} (x - b_{\text{dec}}) + b_{\text{enc}} \right), \qquad \hat{x} = W_{\text{dec}} f(x) + b_{\text{dec}},
$$

$$
\mathcal{L}_{\text{SAE}} = \lVert x - \hat{x} \rVert_2^2 + \lambda \lVert f(x) \rVert_1.
$$

| Symbol | Meaning |
| --- | --- |
| $x \in \mathbb{R}^{d}$ | Activation from a specific layer and hook point |
| $W_{\text{enc}} \in \mathbb{R}^{D \times d}$ | Encoder with dictionary width $D \gg d$ |
| $W_{\text{dec}} \in \mathbb{R}^{d \times D}$ | Decoder columns as feature dictionary vectors |
| $f(x) \in \mathbb{R}^{D}$ | Sparse feature activations |
| $\lambda$ | L1 sparsity penalty coefficient |
| $b_{\text{dec}}, b_{\text{enc}}$ | Decoder and encoder biases |

The expansion factor $D/d$ is typically 8x to 64x. Cunningham et al. train SAEs on residual stream and MLP activations of language models and find that many learned features are interpretable in linguistic terms (such as syntactic roles, code constructs, and sentiment) and that sparse features support steering when added back to activations [3]. Practical pitfalls include **dead features** (units that never activate because of ReLU and L1 pressure), **feature absorption** where a more specific feature is folded into a general one, and trade-offs between reconstruction fidelity and sparsity: high $\lambda$ gives cleaner but less complete features, while low $\lambda$ leaves features entangled.

> [!question]- Think first: Why must an SAE dictionary width $D$ be much larger than the residual dimension $d$ if the goal is monosemantic features?
> **Solution:** Superposition packs $m \gg d$ underlying features into a $d$-dimensional space; if the SAE dictionary were only $d$ wide it could at best learn an orthogonal rotation of the original entangled basis and would still mix superposed features. Expanding to $D \gg d$ gives the encoder enough directions to assign separate, near-orthogonal dictionary atoms to features that overlap in the original basis, with L1 sparsity selecting only the few active per input.

### 1.6 Causal methods: activation patching, path patching, and causal scrubbing

Observational tools such as logit lens and probes are correlational. Causal interpretation asks what happens to the model's output when an internal state is replaced by a clean or corrupted version. In **activation patching (interchange intervention)**, one runs a clean prompt and a corrupted prompt that differ in one key fact, caches the clean activation at a component for the clean run, substitutes it into the corrupted run at the same position, and measures how much of the output metric is restored. **Path patching** restricts the intervention to specific attention-head-to-head edges rather than whole components. **Causal scrubbing** formalizes the test: a hypothesized circuit is accepted only if replacing activations across all computationally equivalent nodes in the hypothesis with resampled activations from the same equivalence class preserves model performance; if performance drops significantly, the hypothesis is missing behavior. A strong interpretability claim therefore requires both **sufficiency** (the proposed circuit reproduces the behavior) and **necessity** (ablating it removes the behavior).

### 1.7 Steering vectors and safety applications

A linear probe trains a classifier $w^{\top} x + b$ to predict a concept from activations. A **steering vector** instead adds a direction $v$ to intermediate activations during generation:

$$
x'_{\ell} = x_{\ell} + \alpha v_{\ell},
$$

where $v_\ell$ can be a difference-in-means vector between positive and negative concept examples, a probe direction, or a contrastive pair direction. Common safety uses include adding a vector that increases refusal behavior to reduce jailbreak compliance, subtracting a refusal direction to study helpfulness trade-offs, and steering sentiment, honesty, or formality in representation engineering. The effect is highly nonlinear in $\alpha$: small doses alter tone, moderate doses shift behavior on targeted evaluations, and large doses degrade coherence or produce side effects on unrelated tasks. Steering vectors should be validated with dose-response curves, layer scans, held-out behavior probes, and capability benchmarks to catch collateral damage.

> [!question]- Think first: Why can a single linear direction encode a concept like refusal if refusal behavior involves many layers and components?
> **Solution:** Linear directions are useful because many concept features are approximately linearly represented in activation space and the residual stream composes linearly; a steering direction is not the entire circuit but a bias on the shared bus that shifts the read/write interactions across downstream components. Non-linearity appears in the behavioral response, which is why dose matters, but the underlying feature direction can still be approximately linear.

## 2. Internal mechanics (deep dive)

```mermaid
flowchart LR
  ACT["Layer activation vector x in R^d"] --> ENC["Encoder: linear down-projection to width D"]
  ENC --> SPARSE["Sparse activation f with ReLU or TopK"]
  SPARSE --> DEC["Decoder: linear up-projection back to R^d"]
  DEC --> REC["Reconstruction x_hat"]
  ACT --> LOSS["Loss: reconstruction MSE plus sparsity penalty"]
  REC --> LOSS
  SPARSE --> FEAT["Feature dictionary: interpretable directions"]
  FEAT --> STEER["Steering or ablation experiments"]
  FEAT --> MON["Safety monitoring probes"]
```
*Figure 2: Sparse autoencoder reconstruction path and downstream feature uses.*

### 2.1 Toy superposition and dictionary recovery in NumPy

```python
import numpy as np

rng = np.random.default_rng(0)

def make_sparse_data(n_samples=4096, n_features=32, dim=8, density=0.08):
    """Features live in a random dictionary; most are zero per example."""
    D = rng.normal(size=(dim, n_features))
    D /= np.linalg.norm(D, axis=0, keepdims=True)
    codes = (rng.random((n_samples, n_features)) < density) * rng.uniform(
        0.5, 2.0, size=(n_samples, n_features))
    x = codes @ D.T
    return x, D, codes

def train_sae(x, dict_width=64, steps=600, lr=0.05, lam=0.05):
    """Minimal tied-free L1 SAE with Adam-free plain gradient descent."""
    n, d = x.shape
    W_dec = rng.normal(scale=0.1, size=(d, dict_width))
    W_enc = rng.normal(scale=0.1, size=(dict_width, d))
    b_enc = np.zeros(dict_width)
    for step in range(steps):
        pre = x @ W_enc.T + b_enc
        f = np.maximum(pre, 0)
        x_hat = f @ W_dec.T
        err = x_hat - x
        # Gradients of mean_i(||x - x_hat||^2 + lam * ||f||_1).
        grad_dec = 2 * err.T @ f / n
        grad_pre = (2 * (err @ W_dec) + lam) * (pre > 0) / n
        grad_enc = grad_pre.T @ x
        W_dec -= lr * grad_dec
        W_enc -= lr * grad_enc
        b_enc -= lr * grad_pre.sum(axis=0)
    return W_enc, W_dec, b_enc

x, D_true, codes = make_sparse_data()
W_enc, W_dec, b_enc = train_sae(x, dict_width=64, steps=400)
features = np.maximum(x @ W_enc.T + b_enc, 0)
x_hat = features @ W_dec.T
mse = ((x - x_hat) ** 2).mean()
l0 = (features > 1e-6).sum(axis=1).mean()
print(f"reconstruction MSE={mse:.4f}, mean active features={l0:.2f}")
```

The experiment encodes 32 sparse features in 8 dimensions, so features cannot be orthogonal; the SAE expands to 64 dictionary directions and pays a small reconstruction error $\text{MSE}$ for a sparse code with only a few active units per example. Increasing `lam` makes codes sparser and features more monosemantic but raises MSE; decreasing `lam` lowers MSE but reintroduces mixed features.

### 2.2 Activation patching and logit lens pseudocode

```python
def logit_lens_probe(residual, ln, W_unembed):
    """Return top-1 token distribution from an intermediate residual vector."""
    normed = ln(residual)
    logits = W_unembed @ normed
    return logits

def activation_patch(clean_cache, corrupt_cache, metric_fn,
                     layer_to_patch, position):
    """Metric: fraction of logit difference recovered after patching one site."""
    patched = {k: v.copy() for k, v in corrupt_cache.items()}
    patched[layer_to_patch][:, position] = clean_cache[layer_to_patch][:, position]
    return metric_fn(clean_cache), metric_fn(corrupt_cache), metric_fn(patched)
```

Patching one component at one position yields a local necessity score for that component's contribution to the clean-corrupt difference. Repeating this across layers produces a heat map of the important path; patching pairs of components tests redundancy and composition.

### 2.3 Comparison of interpretability methods

*Table 1: Interpretability and representation-engineering methods compared.*

| Method | Question answered | Causal? | Resolution | Main limitation |
| --- | --- | --- | --- | --- |
| Logit lens / tuned lens | How does the prediction evolve by layer? | No | Layer-level | Read-only; ignores paths not aligned with unembedding |
| Linear probe | Is concept linearly decodable from activations? | No | Layer × concept | Proves correlation, not that the model uses the concept |
| Activation patching | Does a component carry the clean-corrupt difference? | Yes (local) | Layer × head × position | Sensitive to corruption distribution and metric choice |
| Path patching | Which edges between heads matter? | Yes | Edge-level | Expensive combinatorial search |
| Causal scrubbing | Is the hypothesized circuit sufficient? | Yes | Circuit-level | Requires a formal hypothesis and resampling design |
| Sparse autoencoder | What sparse features compose an activation? | Semi (decomposition) | Feature dictionary | Dead features, absorption, reconstruction-sparsity trade-off |
| Steering vector | Can adding a direction change behavior? | Yes (intervention) | Direction × layer × dose | Side effects and dose-dependent incoherence |

*Table 2: Common mechanistic phenomena and their signatures.*

| Phenomenon | Signature | Example artifact | Verification |
| --- | --- | --- | --- |
| Induction head | Copy task loss drop after training phase change | Repeated random token sequences | Ablate the head and measure in-context loss |
| Previous-token head | Attention attends to position $i-1$ | Attention pattern on distant tokens | Patch or ablate positional shift |
| Superposition | Polysemantic neurons, non-orthogonal features | Feature density above dimension | Toy model or SAE reconstruction |
| Feature absorption | Specific feature folded into general SAE feature | Missing rare features in dictionary | Hierarchical feature checks |
| Refusal direction | Single direction separates harmful/compliant prompts | Difference-in-means probe accuracy | Ablate and measure refusal rate plus capability |

## 3. Cross-domain links

The mathematical structure of attention and the residual stream is developed in [[AI/02_Atomic_Concepts/01_Foundations/Transformers_Attention_And_KV_Cache|Transformers, Attention, and KV Cache]], while the embedding geometry that determines feature directions is covered in [[AI/02_Atomic_Concepts/01_Foundations/Tokenization_And_Embeddings|Tokenization and Embeddings]]. The backpropagation and activation-caching mechanics used by patching are in [[AI/02_Atomic_Concepts/01_Foundations/Deep_Learning_And_Autograd|Deep Learning and Autograd]]. Safety alignment goals and evaluation of steering-based mitigations connect to [[AI/02_Atomic_Concepts/05_Production_And_Governance/AI_Alignment_Safety_And_Governance|AI Alignment, Safety, and Governance]] and to adversarial testing in [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Red_Teaming_And_Security_Evals|Red Teaming and Security Evals]]. For activation-based evaluation of hallucinations, see [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/RAG_Evaluation_And_Metrics|RAG Evaluation and Metrics]].

## 4. Traps and troubleshooting

| Symptom | Likely cause | Diagnostic | Fix |
| --- | --- | --- | --- |
| SAE has many dead features | ReLU units die under L1 or high learning rate | Track activation frequency per feature | Use top-k or JumpReLU-style SAEs, lower $\lambda$, resample dead units |
| Patching shows everything matters | Redundant computation or weak corruption | Check clean-corrupt metric gap and multiple sites | Use targeted counterfactual prompts, patch groups of heads, report normalized scores |
| Probe says concept is present but model ignores it | Probe trained on correlated nuisance features | Control dataset and test causal intervention | Train on minimal pairs and validate with ablation or steering |
| Steering at high dose breaks capability | Direction not orthogonal to general computation | Measure perplexity and benchmarks across doses | Use lower dose, project out nuisance directions, evaluate layer-wise |
| Logit lens looks nonsensical early in training | Early residuals not in unembedding basis | Compare with tuned lens | Use tuned lens or interpret only late layers |
| Induction circuit absent in tiny model | Too few layers or heads for two-stage circuit | Sweep depth and heads | Use at least two layers with heads capable of composition |

## 5. Expert judgment

Use **mechanistic tools** when you need to debug a specific failure (a hallucinated binding, a spurious shortcut, a jailbreak mechanism) or when building safety monitors that must localize a behavior to a component. Prefer **activation patching and causal scrubbing** for causal claims; use **probes and logit lens** only for hypothesis generation. Use **SAEs** when you need an unsupervised feature dictionary across many behaviors, but budget for evaluation: reconstruction loss, sparsity, dead features, and human or automated interpretability labels are all required before trusting feature labels. Use **steering vectors** for rapid behavioral experiments and monitoring prototypes, not as production safety controls without multi-layer, multi-seed robustness checks and capability regression tests. Always report the corruption distribution, metric, layer, and intervention implementation, because mechanistic results are highly sensitive to experimental design.

## 6. Active recall

### Question 1 — Residual stream capacity

Explain why a model with 4,096-dimensional residual streams can represent far more than 4,096 concepts, and what cost it pays for doing so.

> [!success]- Show solution
> **Answer:** Sparsity allows the model to store more features than dimensions by assigning features non-orthogonal directions and activating them rarely; because only a small subset is active at once, expected interference stays low. The cost is cross-talk: when two overlapping features co-occur, their projections contaminate each other, producing polysemantic neurons and imperfect reconstruction that downstream layers must tolerate.

### Question 2 — Induction head ablation

You ablate the induction heads in a 12-layer model and observe loss on random repeated sequences increases sharply while loss on natural text barely changes. What does this imply about the role of induction heads?

> [!success]- Show solution
> **Answer:** Induction heads are specialized for copying repeated subsequences and are essential for the artificial repeated-token task, but natural text relies on many other circuits and statistical patterns, so average natural-text loss is less sensitive. This illustrates that mechanism necessity is task-specific; evaluating only generic perplexity hides specialized circuits.

### Question 3 — SAE sparsity trade-off

An SAE has reconstruction loss 0.03 and mean active features 2.1; after increasing $\lambda$ by 5x, reconstruction loss rises to 0.18 and active features drop to 0.4. What happened, and which state is more useful for interpretation?

> [!success]- Show solution
> **Answer:** Stronger L1 sparsity penalties push the encoder to activate almost no features, leaving most of the input unmodeled; the high reconstruction loss means many features are simply dropped, and some units may be dead. The first SAE retains more information and its 2.1 active features per token are still sparse enough to inspect, so it is generally more useful unless evaluation shows the higher-$\lambda$ features are far cleaner and still cover the target layer's variance.

### Question 4 — Patching metric choice

Why can two teams reach opposite conclusions about whether a component is important for a factual recall task when both use activation patching?

> [!success]- Show solution
> **Answer:** They may use different corruption/counterfactual prompts, different metric functions (logit difference, probability of the correct token, top-1 match), and different target positions or layer blocks. Patching a component that carries correlated facts can score high or low depending on what the corruption changes and what metric is measured, so results must state the clean-corrupt pair, metric, and normalization, and be replicated across prompts.

### Question 5 — Steering safety claim

A team claims a steering vector removes unsafe outputs with no capability cost after testing on 20 prompts at one layer and one dose. What four checks are missing?

> [!success]- Show solution
> **Answer:** Missing checks: (1) dose-response across multiple layers and scales to see where incoherence or side effects begin; (2) a broad held-out safety evaluation covering different harm categories and adversarial prompts, not 20 examples; (3) capability benchmarks and general language quality checks to detect collateral damage; and (4) robustness across seeds and model variants, including checking whether the direction is stable or just fitting a spurious probe artifact.

## References

[1] Catherine Olsson, Nelson Elhage, Neel Nanda et al. (2022). *In-context Learning and Induction Heads.* arXiv:2209.11895. https://arxiv.org/abs/2209.11895 — Discovery of induction heads, their two-stage circuit, and their phase change and causal role in in-context learning.

[2] Nelson Elhage, Tristan Hume, Catherine Olsson et al. (2022). *Toy Models of Superposition.* arXiv:2209.10652. https://arxiv.org/abs/2209.10652 — Geometry and phase changes of feature superposition in small ReLU models.

[3] Hoagy Cunningham, Aidan Ewart, Logan Riggs et al. (2023). *Sparse Autoencoders Find Highly Interpretable Features in Language Models.* arXiv:2309.08600. https://arxiv.org/abs/2309.08600 — Sparse dictionary decompositions of language-model activations and interpretability/steering evaluations.