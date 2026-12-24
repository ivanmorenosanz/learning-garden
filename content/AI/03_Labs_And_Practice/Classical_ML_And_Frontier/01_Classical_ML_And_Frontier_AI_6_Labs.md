---
type: lab
domain: AI
level: advanced
status: consolidated
sources:
  - "Chen & Guestrin (2016), XGBoost: A Scalable Tree Boosting System, arXiv:1603.02754"
  - "Lundberg & Lee (2017), A Unified Approach to Interpreting Model Predictions, arXiv:1705.07874"
  - "Fedus, Zoph & Shazeer (2021), Switch Transformers, arXiv:2101.03961"
  - "DeepSeek-AI (2024), DeepSeek-V3 Technical Report, arXiv:2412.19437"
  - "Lin et al. (2023), AWQ: Activation-aware Weight Quantization, arXiv:2306.00978"
  - "Xiao et al. (2022), SmoothQuant, arXiv:2211.10438"
  - "Rajbhandari et al. (2019), ZeRO: Memory Optimizations Toward Training Trillion Parameter Models, arXiv:1910.02054"
  - "Zhao et al. (2023), PyTorch FSDP, arXiv:2304.11277"
  - "Elhage et al. (2022), Toy Models of Superposition, arXiv:2209.10652"
  - "Cunningham et al. (2023), Sparse Autoencoders Find Highly Interpretable Features in Language Models, arXiv:2309.08600"
  - "Liu et al. (2025), Understanding R1-Zero-Like Training: A Critical Perspective, arXiv:2503.20783"
  - "Yu et al. (2025), DAPO: An Open-Source LLM Reinforcement Learning System at Scale, arXiv:2503.14476"
related:
  - "[[AI/00_MOCs/MOC_AI|AI Engineering MOC]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Classical_ML_And_Evaluation|Classical ML and evaluation]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Reasoning_Models_RLVR_GRPO_And_Test_Time_Compute|Reasoning models, RLVR, GRPO, and test-time compute]]"
  - "[[AI/01_Courses/AI_From_Scratch/01_Foundations/03_Classical_ML_And_Evaluation|Classical ML and evaluation chapter]]"
  - "[[AI/01_Courses/Build_Reasoning_Model_From_Scratch/00_Study_Plan|Build a Reasoning Model study plan]]"
  - "[[AI/03_Labs_And_Practice/Troubleshooting/AI_Triage_Runbook|AI Triage Runbook]]"
tags:
  - ai
  - classical-ml
  - frontier-ai
  - moe
  - quantization
  - distributed-training
  - mechanistic-interpretability
  - rlvr
  - numpy
  - labs
  - hands-on
created: 2026-12-24
updated: 2026-12-24
---

# 01 — Classical ML and frontier AI: 6 hands-on labs

> Up: [[AI/00_MOCs/MOC_AI|AI Engineering MOC]] · Practice hub: [[AI/03_Labs_And_Practice/Troubleshooting/AI_Triage_Runbook|AI Triage Runbook]] · Companion: [[AI/02_Atomic_Concepts/01_Foundations/Classical_ML_And_Evaluation|Classical ML and evaluation]] · Next: [[AI/03_Labs_And_Practice/Cheat_Sheets/LLM_Reasoning_And_Systems_Perf_Cheat_Sheet|LLM Reasoning and Systems Performance Cheat Sheet]]

> [!abstract] Abstract
> This lab pack turns six mechanisms that span classical machine learning and frontier AI systems into self-contained, deterministic NumPy programs. Each lab builds the mechanism from first principles—a leakage-free pipeline with PR versus ROC analysis and gradient-boosted stumps with exact Shapley attributions, sparse mixture-of-experts top-k routing with auxiliary and bias-based load balancing, group-wise INT4 and activation-aware quantization with SQNR measurement, a 5D parallelism memory and communication calculator, a toy model of superposition and L1 sparse autoencoder dictionary recovery, and a GRPO versus Dr. GRPO versus DAPO advantage and loss ablation—and ends with explicit numerical assertions. The scripts require only Python 3.10+ and NumPy, run on CPU in seconds, and raise `AssertionError` if a theoretical prediction fails. Completing all six produces a reusable numerical toolkit for diagnosing leakage, imbalance, routing collapse, quantization error, distributed bottlenecks, superposition interference, and reasoning-RL objective biases.

**In one sentence:** Six executable NumPy labs verify the evaluation, routing, quantization, parallelism, interpretability, and RLVR equations that define modern ML systems.

**If you remember only one thing:** Every mechanism in this pack has a measurable invariant—leakage-free fold statistics, PR versus ROC gap under imbalance, SHAP efficiency, load-balance ratio, SQNR gain, ring-collective scaling, dictionary alignment cosine, and clip-region gradient masks—and the scripts assert each invariant numerically.

## Lab map

```mermaid
flowchart LR
    A["Lab 1: leakage-free pipeline, PR vs ROC, GBDT + SHAP"] --> B["Lab 2: sparse MoE top-k routing and load balancing"]
    B --> C["Lab 3: INT4 group-wise, AWQ, and SmoothQuant"]
    C --> D["Lab 4: 5D parallelism memory and communication calculator"]
    D --> E["Lab 5: superposition TMS and SAE dictionary recovery"]
    E --> F["Lab 6: GRPO vs Dr. GRPO vs DAPO ablation"]
```

*Figure 1: Dependency flow of the six classical-ML and frontier-AI labs, from evaluation leakage and imbalance through expert routing, quantization, distributed training, mechanistic interpretability, and reasoning RL objectives.*

## Prerequisites and setup

You need Python 3.10 or newer and NumPy 1.26 or newer; no GPU, PyTorch, or external datasets are required. Save each script to a file such as `lab1_classical.py` and run it with `python3 lab1_classical.py`; every script finishes in seconds on CPU and exits with code 0 only after all assertions pass.

| Lab | Core mechanism implemented from scratch | Dependencies | Runtime | Estimated time |
|---|---|---|---|---|
| Lab 1 | Leakage-free scaling pipeline, ROC-AUC vs average precision under 2% positives, gradient-boosted stumps, exact SHAP | NumPy | under 1 s | 30 min |
| Lab 2 | Sparse MoE top-k router, Switch auxiliary loss, DeepSeek-V3 bias-based balancing | NumPy | under 1 s | 25 min |
| Lab 3 | Per-tensor vs group-wise INT4 quantization, AWQ scaling, SmoothQuant, SQNR | NumPy | under 1 s | 30 min |
| Lab 4 | 5D memory model (DP/ZeRO/TP/PP/CP/EP) and collective communication volumes | NumPy | under 1 s | 35 min |
| Lab 5 | Toy model of superposition (5 features in 2D) and L1 sparse autoencoder dictionary recovery | NumPy | about 2 s | 40 min |
| Lab 6 | GRPO, Dr. GRPO, and DAPO advantages, clipping, loss normalization, KL, dynamic sampling | NumPy | under 1 s | 35 min |

> [!tip] How to run each lab
> Each lab is independent and self-contained. Copy one code block into a fresh file, run it, and compare the printed values with the expected output paragraph directly below the block. The collapsed solution callouts are challenge extensions; attempt them before opening the solution.

## Lab 1 (Classical ML; XGBoost; SHAP): Leakage-free pipeline, PR versus ROC under 2% imbalance, and gradient-boosted stumps with SHAP

**Prerequisites:** Python 3.10+ with NumPy; [[AI/02_Atomic_Concepts/01_Foundations/Classical_ML_And_Evaluation|Classical ML and evaluation]] sections on honest splits, threshold metrics, gradient boosting, and Shapley attribution; [[AI/01_Courses/AI_From_Scratch/01_Foundations/03_Classical_ML_And_Evaluation|Classical ML and evaluation chapter]].

Leakage occurs whenever validation statistics influence training-time preprocessing or model selection. This lab constructs a synthetic binary problem with a 2% positive rate, fits a scaler only on the training split, and compares a logistic model's ROC-AUC against average precision (the area under the precision-recall curve) to expose how ROC looks optimistic when negatives dominate. It then fits 40 gradient-boosted decision stumps on logistic loss using the second-order Newton gain [1], and computes exact Shapley feature attributions for the boosted ensemble by marginalizing missing features over a background sample [2]. The Shapley implementation enumerates feature coalitions and verifies the efficiency axiom: the base value plus the sum of a row's attributions equals that row's model output.

```python
import itertools
import numpy as np

rng = np.random.default_rng(7)
n, p = 2400, 6
X = rng.standard_normal((n, p))
# latent risk score: two informative features plus one weak signal, four noise columns
z = 1.8 * X[:, 0] + 1.4 * X[:, 1] - 0.7 * X[:, 2] + 1.2 * rng.standard_normal(n)
# Top 2% risk are positives: tiny minority class
thresh = np.quantile(z, 0.98)
y = (z >= thresh).astype(float)
pos_rate = y.mean()
assert 0.015 < pos_rate < 0.025, pos_rate

# ---------------- Leakage-free split + scaling pipeline ----------------
class StandardPipeline:
    """Fit scaler and model only on training rows; transform validation blindly."""
    def fit(self, X_tr):
        self.mean_ = X_tr.mean(axis=0)
        self.std_ = X_tr.std(axis=0) + 1e-8
        return self
    def transform(self, X_any):
        return (X_any - self.mean_) / self.std_

idx = rng.permutation(n)
n_tr = int(0.7 * n)
tr, va = idx[:n_tr], idx[n_tr:]
Xtr_raw, Xva_raw = X[tr], X[va]
ytr, yva = y[tr], y[va]

# An implementation that fits on the full matrix leaks validation statistics into training.
leaky_mean = X.mean(axis=0)
pipe = StandardPipeline().fit(Xtr_raw)
assert not np.allclose(pipe.mean_, leaky_mean, atol=1e-4)
assert np.allclose(pipe.transform(Xtr_raw).mean(axis=0), 0.0, atol=1e-8)
Xtr, Xva = pipe.transform(Xtr_raw), pipe.transform(Xva_raw)

def fit_logreg(X, y, lr=0.2, steps=600, l2=1e-3):
    w = np.zeros(X.shape[1])
    b = 0.0
    for _ in range(steps):
        s = X @ w + b
        prob = 1.0 / (1.0 + np.exp(-np.clip(s, -40, 40)))
        err = prob - y
        w -= lr * (X.T @ err / len(y) + l2 * w)
        b -= lr * err.mean()
    return w, b

w, b = fit_logreg(Xtr, ytr)
score_va = Xva @ w + b

# ---------------- ROC vs PR under 2% imbalance ----------------
def roc_auc(y_true, score):
    order = np.argsort(score)
    ranks = np.empty_like(order, dtype=float)
    ranks[order] = np.arange(1, len(score) + 1)
    n_pos = y_true.sum()
    n_neg = len(y_true) - n_pos
    return (ranks[y_true == 1].sum() - n_pos * (n_pos + 1) / 2) / (n_pos * n_neg)

def pr_auc(y_true, score):
    """Average precision: sum (R_n - R_{n-1}) * P_n over score-ranked list."""
    order = np.argsort(-score)
    yt = y_true[order]
    tp = np.cumsum(yt)
    fp = np.cumsum(1 - yt)
    precision = tp / np.maximum(tp + fp, 1)
    recall = tp / yt.sum()
    ap = np.sum(np.diff(np.concatenate([[0.0], recall])) * precision)
    return float(ap), precision, recall

roc = roc_auc(yva, score_va)
ap, prec, rec = pr_auc(yva, score_va)
# Under severe class imbalance ROC stays flattering while AP exposes the low base rate.
assert roc > 0.85, roc
assert ap < roc - 0.2, (ap, roc)
assert 0.015 < pos_rate < 0.025

# ---------------- Gradient-boosted decision stumps from scratch ----------------
def best_stump(X, grad, hess, min_leaf=20):
    """Find (feature, threshold) maximizing second-order gain for squared-error leaf."""
    n_rows, n_feat = X.shape
    G_tot, H_tot = grad.sum(), hess.sum()
    best = (None, None, -np.inf, 0.0)
    for j in range(n_feat):
        col = X[:, j]
        qs = np.quantile(col, np.linspace(0.05, 0.95, 19))
        for t in np.unique(qs):
            left = col <= t
            n_l = left.sum()
            if n_l < min_leaf or (n_rows - n_l) < min_leaf:
                continue
            G_l, H_l = grad[left].sum(), hess[left].sum()
            G_r, H_r = G_tot - G_l, H_tot - H_l
            gain = 0.5 * (G_l**2 / (H_l + 1.0) + G_r**2 / (H_r + 1.0)
                          - G_tot**2 / (H_tot + 1.0))
            if gain > best[2]:
                leaf_l = -G_l / (H_l + 1.0)
                leaf_r = -G_r / (H_r + 1.0)
                best = (j, float(t), float(gain), (float(leaf_l), float(leaf_r)))
    return best

def gbdt_predict(stumps, X):
    out = np.zeros(len(X))
    for st in stumps:
        j, t, vl, vr = st
        out += np.where(X[:, j] <= t, vl, vr)
    return out

def fit_gbdt(X, y, rounds=40, lr=0.25):
    base = np.log(y.mean() / (1 - y.mean()))
    raw = np.full(len(y), base)
    stumps = []
    for _ in range(rounds):
        prob = 1.0 / (1.0 + np.exp(-raw))
        grad = prob - y          # first derivative of logloss
        hess = prob * (1 - prob) # second derivative
        j, t, gain, leaves = best_stump(X, grad, hess)
        if j is None:
            break
        st = (j, t, leaves[0] * lr, leaves[1] * lr)
        stumps.append(st)
        raw += gbdt_predict([st], X)
    return base, stumps

base, stumps = fit_gbdt(Xtr, ytr)
score_gb = base + gbdt_predict(stumps, Xva)
p_gb = 1.0 / (1.0 + np.exp(-score_gb))
ll_gb = -np.mean(yva * np.log(p_gb + 1e-12) + (1 - yva) * np.log(1 - p_gb + 1e-12))
p0 = np.full_like(yva, ytr.mean())
ll_base = -np.mean(yva * np.log(p0) + (1 - yva) * np.log(1 - p0))
assert ll_gb < ll_base * 0.75, (ll_gb, ll_base)

# ---------------- Exact SHAP attribution for the boosted stumps ----------------
shap_feats = 4
Xs = Xva[:12, :shap_feats]
bg = Xtr[:64, :shap_feats]

def predict_logit(rows):
    return base + gbdt_predict(stumps, np.pad(rows[:, :shap_feats],
                             ((0, 0), (0, p - shap_feats))))

def subset_value(x, mask):
    """Marginalize missing features over background; returns mean log-odds."""
    if mask.all():
        return float(predict_logit(x[None, :])[0])
    bgs = bg.copy()
    keep = np.where(mask)[0]
    bgs[:, keep] = x[keep]
    return float(predict_logit(bgs).mean())

from math import factorial
def exact_shap(x):
    phi = np.zeros(shap_feats)
    for i in range(shap_feats):
        others = [j for j in range(shap_feats) if j != i]
        for r in range(shap_feats):
            weight = factorial(r) * factorial(shap_feats - r - 1) / factorial(shap_feats)
            for sub in itertools.combinations(others, r):
                mask = np.zeros(shap_feats, dtype=bool)
                mask[list(sub)] = True
                with_i = mask.copy(); with_i[i] = True
                phi[i] += weight * (subset_value(x, with_i) - subset_value(x, mask))
    return phi

phis = np.array([exact_shap(x) for x in Xs])
base_value = subset_value(Xs[0], np.zeros(shap_feats, dtype=bool))
preds = predict_logit(Xs)
# Efficiency axiom: base value + sum of Shapley values equals the model output.
eff_err = np.max(np.abs(base_value + phis.sum(axis=1) - preds))
assert eff_err < 1e-9, eff_err
mean_abs = np.abs(phis).mean(axis=0)
# The two strongest latent drivers should dominate the attribution magnitudes.
assert set(np.argsort(mean_abs)[-2:]) == {0, 1}, mean_abs
print(f"positive rate: {pos_rate:.3f}")
print(f"validation ROC-AUC: {roc:.4f} | AP (PR-AUC): {ap:.4f}")
print(f"GB logloss: {ll_gb:.4f} vs constant baseline {ll_base:.4f}")
print("mean |SHAP| per feature:", np.round(mean_abs, 4))
print("SHAP efficiency max error:", f"{eff_err:.2e}")
print("LAB1 OK exit 0")
```

Expected verification output: the positive rate is `0.020`, validation ROC-AUC is `0.9725`, average precision is `0.4078`, the boosted ensemble's log-loss is `0.0515` versus `0.0854` for the constant-rate baseline, mean absolute SHAP values are largest for features 0 and 1, and the SHAP efficiency error is at most `4.44e-16`. The ROC-AUC and AP differ by more than 0.2 because precision must divide true positives by a much larger pool of false positives when the base rate is 2%.

> [!question]- Think first: Why does ROC-AUC stay high under 2% class imbalance while average precision drops sharply?
> **Solution:** ROC-AUC compares true-positive rate against false-positive rate, and the false-positive rate divides false positives by the huge negative pool, so false positives barely move the curve even when precision is low. Average precision averages precision across recall levels, and precision divides true positives by true plus false positives relative to a tiny positive class, so modest false-positive counts collapse precision and produce a much lower AP. ROC answers whether ranking separates positives from negatives; AP answers whether the positive predictions can be trusted at a usable operating threshold.

Before reading the solution, attempt the challenge below.

> [!success]- Show solution: Challenge — construct and then remove a target-leakage feature from the pipeline
> **Answer:** Before splitting, create `leak = 5.0 * y + rng.normal(0, 0.2, n)` and append it as a seventh feature. Refit the logistic model and gradient boosting on the scaled training split: both validation AP and ROC-AUC jump above `0.95` because the leak column encodes the label. Then remove the leak column and recompute: validation AP returns to about `0.41` and ROC-AUC to about `0.97`. Also verify that fitting `StandardPipeline` on all rows yields a mean vector different from the train-only mean; moving the fit inside the training fold keeps validation statistics out of preprocessing.
>
> **Why:** Target leakage gives the model a feature whose distribution is generated by the label, so validation metrics measure the leak rather than generalization. Keeping preprocessing fit strictly on training rows and auditing every new feature for label-derived construction are the two defenses this lab asserts.

## Lab 2 (Switch Transformers; Mixtral; DeepSeek-V3): Sparse MoE top-k routing, auxiliary loss, and bias-based load balancing

**Prerequisites:** Python 3.10+ with NumPy; sparse mixture-of-experts notes on routing, capacity, and load balancing; softmax and top-k indexing.

Sparse MoE layers replace a dense feed-forward block with E experts and route each token to the top-k experts selected by router logits [4][5]. Gating weights normalize the selected router probabilities so each token's expert outputs sum with weights totaling one, and non-selected experts must not influence that token. The Switch Transformer auxiliary loss is

$$
L_{\mathrm{aux}} = \alpha\, E \sum_{i=1}^{E} f_i P_i
$$

where $f_i$ is the fraction of token-expert assignments sent to expert $i$ and $P_i$ is the mean router probability for expert $i$; it equals 1 at uniform routing and grows when routing collapses. DeepSeek-V3 instead adds a per-expert selection bias to the affinity score used only for choosing experts, updates that bias by a fixed step according to each expert's load, and leaves gating weights based on unbiased affinities so the main language-modeling loss stays free of an auxiliary balancing gradient [6].

```python
import numpy as np

rng = np.random.default_rng(11)
T, d, E, k = 160, 8, 8, 2

# ---------- Sparse MoE top-k router ----------
W_router = rng.standard_normal((d, E)) * 0.6
X = rng.standard_normal((T, d))
# skew token distribution toward experts 0 and 1
cluster_centers = rng.standard_normal((2, d))
skew_idx = np.where(rng.random(T) < 0.75, 0, 1)
X_skew = X + 1.8 * cluster_centers[skew_idx]
W_router_skew = rng.standard_normal((d, E)) * 0.6
W_router_skew[:, 0] += 1.0
W_router_skew[:, 1] += 0.9

def softmax(z):
    z = z - z.max(axis=-1, keepdims=True)
    e = np.exp(z)
    return e / e.sum(axis=-1, keepdims=True)

def topk_route(X_in, W_r, bias=None, kk=k):
    logits = X_in @ W_r
    scores = logits if bias is None else logits + bias[None, :]
    idx = np.argsort(-scores, axis=1, stable=True)[:, :kk]
    probs = softmax(logits)
    gates = np.take_along_axis(probs, idx, axis=1)
    gates = gates / gates.sum(axis=1, keepdims=True)
    return idx, gates, probs

# Expert MLPs: each expert is a linear map d -> d
W_experts = rng.standard_normal((E, d, d)) * 0.25
idx, gates, probs = topk_route(X, W_router)
out = np.zeros((T, d))
for slot in range(k):
    for t in range(T):
        e = idx[t, slot]
        out[t] += gates[t, slot] * (X[t] @ W_experts[e])
assert out.shape == (T, d) and np.isfinite(out).all()

# Only the selected top-k experts influence a token output.
def token_output(x_one, idx_row, gate_row, experts):
    o = np.zeros_like(x_one)
    for slot in range(k):
        e = idx_row[slot]
        o += gate_row[slot] * (x_one @ experts[e])
    return o

t0 = 0
unused = next(e for e in range(E) if e not in idx[t0])
W_alt = W_experts.copy()
W_alt[unused] = rng.standard_normal((d, d))
assert np.allclose(token_output(X[t0], idx[t0], gates[t0], W_experts),
                   token_output(X[t0], idx[t0], gates[t0], W_alt), atol=1e-12)
assert np.allclose(out[t0], token_output(X[t0], idx[t0], gates[t0], W_experts), atol=1e-12)
assert np.allclose(gates.sum(axis=1), 1.0, atol=1e-12)

# ---------- Switch-style auxiliary load-balancing loss ----------
def aux_loss(idx, probs, E, k):
    counts = np.bincount(idx.ravel(), minlength=E).astype(float)
    f = counts / counts.sum()          # fraction of token-expert assignments
    P = probs.mean(axis=0)             # mean router probability mass
    return float(E * np.sum(f * P)), f, P

L_aux_uniform, f_u, P_u = aux_loss(np.tile(np.arange(E), T * k // E).reshape(T, k),
                                   np.full((T, E), 1.0 / E), E, k)
assert abs(L_aux_uniform - 1.0) < 1e-12, L_aux_uniform
idx_s, _, probs_s = topk_route(X_skew, W_router_skew)
L_aux_skew, f_s, P_s = aux_loss(idx_s, probs_s, E, k)
assert L_aux_skew > 1.05, L_aux_skew

# ---------- Auxiliary-loss-free bias-based balancing (DeepSeek-V3 style) ----------
gamma = 0.05
bias = np.zeros(E)
batches = []
for _ in range(80):
    c = rng.integers(0, 2, size=T)
    batches.append(X + 1.8 * cluster_centers[c])

def load_stats(idx_b):
    counts = np.bincount(idx_b.ravel(), minlength=E).astype(float)
    return counts, counts.max() / max(counts.min(), 1.0)

for step, Xb in enumerate(batches):
    idx_b, gates_b, probs_b = topk_route(Xb, W_router_skew, bias=bias)
    counts, ratio = load_stats(idx_b)
    # update bias using routing load only (outside the gradient loss)
    target = T * k / E
    bias -= gamma * np.sign(counts - target)
    if step in (0, len(batches) - 1):
        # gate weights do not include bias; they are normalized unbiased affinities
        logits_b = Xb @ W_router_skew
        assert np.allclose(gates_b.sum(axis=1), 1.0, atol=1e-12)
        assert np.allclose(gates_b, np.take_along_axis(softmax(logits_b), idx_b, axis=1) /
                           np.take_along_axis(softmax(logits_b), idx_b, axis=1).sum(axis=1, keepdims=True))

first_ratio = load_stats(np.bincount(idx_s.ravel(), minlength=E))[1]
# Evaluate final routing load with the learned bias over the same skew distribution
final_counts = np.zeros(E)
for Xb in batches[-10:]:
    idx_b, _, _ = topk_route(Xb, W_router_skew, bias=bias)
    final_counts += np.bincount(idx_b.ravel(), minlength=E)
ratio_final = final_counts.max() / max(final_counts.min(), 1.0)
assert ratio_final < first_ratio, (ratio_final, first_ratio)
init_counts = np.bincount(idx_s.ravel(), minlength=E)
assert bias[np.argmax(init_counts)] < 0  # initially overloaded expert gets negative bias
assert bias[np.argmin(init_counts)] > 0  # initially starved expert gets positive bias
print("initial top-k expert counts:", np.bincount(idx_s.ravel(), minlength=E))
print(f"initial max/min load ratio: {first_ratio:.2f}")
print("final load counts (last 10 batches):", final_counts.astype(int))
print(f"final max/min load ratio: {ratio_final:.2f}")
print("learned routing bias:", np.round(bias, 3))
print(f"aux loss uniform={L_aux_uniform:.3f} vs skewed={L_aux_skew:.3f}")
print("LAB2 OK exit 0")
```

Expected verification output: initially the skewed tokens overload experts 5 and 0 and starve experts 1 and 7, with an initial max-over-min load ratio of `2.00`; after 80 bias updates the final load counts are `[398 379 400 407 401 481 363 371]`, the max-over-min ratio falls to `1.33`, and the learned routing bias is negative for the initially overloaded expert 5 (`-4.00`) and positive for the starved expert 1 (`3.90`). The uniform auxiliary loss is `1.000` while the skewed batch gives `2.905`, confirming that the auxiliary loss penalizes collapse.

> [!question]- Think first: Why does DeepSeek-V3 apply the balancing bias only to expert selection rather than to the gating weights or the gradient loss?
> **Solution:** The selection bias is updated by an explicit control rule outside backpropagation, so it steers which experts receive tokens without adding an auxiliary loss term that competes with the language-modeling objective. Gating weights still come from the model's learned unbiased affinities normalized over the selected experts, so gradients continue to train the router's preference quality. Separating dispatch control from the gradient objective removes the balancing-loss hyperparameter trade-off and prevents the router from learning distorted affinity scores purely to satisfy a load term.

Before reading the solution, attempt the challenge below.

> [!success]- Show solution: Challenge — add capacity factor with token dropping and compare drop rates
> **Answer:** Set `capacity = ceil(capacity_factor * T * k / E)` with `capacity_factor = 1.25`. For each expert, keep only the first `capacity` token assignments in token order and drop the rest; compute `drop_rate = dropped_assignments / (T * k)`. On the initial skewed routing, the overloaded experts exceed capacity and the drop rate is substantial (experts with 88 and 147 assignments versus a capacity of 50 for T=160, k=2, E=8). After learning the selection bias, the balanced counts near 400 per expert over ten batches reduce the per-batch max/min ratio to about 1.33 and lower the drop rate because fewer assignments overflow capacity. Assert `drop_rate_balanced < drop_rate_initial` and that routing weights still sum to one for every kept token.
>
> **Why:** Capacity limits bound compute per expert but drop tokens when routing collapses; bias-based balancing reduces both overflow and wasted capacity without changing the gating objective. This mirrors production MoE serving where capacity factor trades token drop rate against memory and compute reservation.

## Lab 3 (AWQ; SmoothQuant; GPTQ; QLoRA): INT4 group-wise quantization, activation-aware scaling, and SQNR measurement

**Prerequisites:** Python 3.10+ with NumPy; quantization notes on symmetric integer grids, group size, scale and zero-point, outlier channels, and signal-to-quantization-noise ratio; [[AI/03_Labs_And_Practice/Cheat_Sheets/LLM_Reasoning_And_Systems_Perf_Cheat_Sheet|LLM Reasoning and Systems Performance Cheat Sheet]].

Post-training quantization maps floating-point weights or activations onto a low-bit integer grid and reconstructs them with per-tensor or per-group scales [9][10]. Symmetric INT4 uses the integer range from -7 to 7, so each group's scale equals its maximum absolute value divided by 7; one outlier channel under per-tensor scaling forces tiny weights onto zero, while smaller groups isolate outliers and raise SQNR. AWQ protects salient input channels by multiplying their weight columns by an activation-derived scale before quantization and folding the inverse scale back into dequantized weights [7]. SmoothQuant migrates activation outliers into weights using a per-channel factor raised to an exponent between zero and one, making both activations and weights easier to quantize to INT8 while preserving the exact pre-quantization matrix product [8]. SQNR is

$$
\mathrm{SQNR} = 10 \log_{10} \frac{\sum y^2}{\sum (y - \hat{y})^2}
$$

measured in decibels against the exact output.

```python
import numpy as np

rng = np.random.default_rng(3)
out_dim, in_dim = 64, 128
W = rng.standard_normal((out_dim, in_dim)) * 0.1
W[:, [3, 17, 40, 90]] *= 8.0            # weight outlier columns
X = rng.standard_normal((96, in_dim))
X[:, [5, 33, 77, 120]] *= 12.0          # activation outlier channels (calibration + test)
X_cal = X[:32]
X_val = X[32:]

def sqnr_db(ref, approx):
    err = ref - approx
    return float(10.0 * np.log10(np.sum(ref**2) / max(np.sum(err**2), 1e-30)))

# ---------- 1. Per-tensor vs group-wise symmetric INT4 weight quantization ----------
def quantize_symmetric(W_in, bits=4, group_size=None, axis=1):
    qmax = 2 ** (bits - 1) - 1  # symmetric INT4 uses [-7, 7]
    if group_size is None:
        scale = np.max(np.abs(W_in)) / qmax
        codes = np.clip(np.round(W_in / scale), -qmax, qmax)
        return codes * scale, codes.astype(np.int8), scale
    # Validate shape and group along input (column) dimension
    assert W_in.shape[1] % group_size == 0
    Wg = W_in.reshape(W_in.shape[0], -1, group_size)
    scale = np.max(np.abs(Wg), axis=-1, keepdims=True) / qmax
    scale = np.where(scale == 0, 1e-12, scale)
    codes = np.clip(np.round(Wg / scale), -qmax, qmax)
    deq = (codes * scale).reshape(W_in.shape)
    return deq, codes.reshape(W_in.shape).astype(np.int8), scale.squeeze(-1)

W_tensor, Q_t, s_t = quantize_symmetric(W, bits=4, group_size=None)
W_group, Q_g, s_g = quantize_symmetric(W, bits=4, group_size=32)
# Every code lies in [-7, 7] and group dequantization respects per-group grid.
assert Q_t.min() >= -7 and Q_t.max() <= 7
assert Q_g.min() >= -7 and Q_g.max() <= 7
err_bound = np.max(np.abs(W - W_group)) <= np.max(s_g) * 0.5 + 1e-12
assert err_bound

Y = X_val @ W.T
y_tensor = X_val @ W_tensor.T
y_group = X_val @ W_group.T
sq_tensor = sqnr_db(Y, y_tensor)
sq_group = sqnr_db(Y, y_group)
assert sq_group > sq_tensor + 3.0, (sq_tensor, sq_group)

# ---------- 2. Activation-aware scaling (AWQ-style) ----------
def awq_scale(X_c, alpha=0.5, clip=(0.5, 2.0)):
    sal = np.mean(np.abs(X_c), axis=0)
    ratio = sal / np.exp(np.mean(np.log(sal + 1e-12)))
    return np.clip(ratio ** alpha, clip[0], clip[1])

s = awq_scale(X_cal, alpha=0.5)
W_scaled = W * s[None, :]                     # protect salient input channels before quantization
W_awq_scaled, Q_awq, _ = quantize_symmetric(W_scaled, bits=4, group_size=32)
W_awq = W_awq_scaled / s[None, :]             # fold scaling back into dequantized weights
y_awq = X_val @ W_awq.T
sq_awq = sqnr_db(Y, y_awq)
assert np.all(s >= 0.5) and np.all(s <= 2.0)
assert 1.0 < s[5] and 1.0 < s[33]  # high-activation channels get protected (s > 1)
assert sq_awq > sq_group + 0.5, (sq_group, sq_awq)

# ---------- 3. SmoothQuant: migrate activation outliers into weights ----------
def quantize_act(X_in, bits=8):
    qmax = 2 ** (bits - 1) - 1
    scale = np.max(np.abs(X_in)) / qmax  # per-tensor
    return np.clip(np.round(X_in / scale), -qmax, qmax) * scale

def smooth_scale(X_c, W_in, alpha=0.5):
    act_max = np.max(np.abs(X_c), axis=0) + 1e-8
    w_max = np.max(np.abs(W_in), axis=0) + 1e-8
    s_j = (act_max ** alpha) / (w_max ** (1.0 - alpha))
    s_j = s_j / np.exp(np.mean(np.log(s_j)))  # normalize geometric mean to 1
    return s_j

# Naive INT8 W8A8 per-tensor quantization
Xq_naive = quantize_act(X_val, bits=8)
Wq_naive = quantize_act(W, bits=8)
y_naive = Xq_naive @ Wq_naive.T
sq_w8a8 = sqnr_db(Y, y_naive)

alpha = 0.5
s_sq = smooth_scale(X_cal, W, alpha=alpha)
X_s = X_val / s_sq[None, :]
W_s = W * s_sq[None, :]
Xq_s = quantize_act(X_s, bits=8)
Wq_s = quantize_act(W_s, bits=8)
y_smooth = (Xq_s * s_sq[None, :]) @ (Wq_s / s_sq[None, :]).T  # inverse mapping preserves scale
sq_smooth = sqnr_db(Y, y_smooth)

def outlier_ratio(M):
    a = np.abs(M)
    return float(a.max() / (np.median(a) + 1e-12))

assert outlier_ratio(X_s) < outlier_ratio(X_val) * 0.5
assert sq_smooth > sq_w8a8 + 1.0, (sq_w8a8, sq_smooth)
assert np.allclose(X_s * s_sq[None, :], X_val, atol=1e-9)  # exact mathematical equivalence pre-quantization
assert np.allclose((X_val / s_sq[None, :]) @ (W * s_sq[None, :]).T, Y, atol=1e-9)

print(f"weight SQNR INT4 per-tensor: {sq_tensor:.2f} dB | group-32: {sq_group:.2f} dB")
print(f"output SQNR group INT4: {sq_group:.2f} dB | AWQ-scaled: {sq_awq:.2f} dB")
print(f"activation outlier ratio: {outlier_ratio(X_val):.1f} -> {outlier_ratio(X_s):.1f} after SmoothQuant")
print(f"output SQNR W8A8 naive: {sq_w8a8:.2f} dB | SmoothQuant: {sq_smooth:.2f} dB")
print("LAB3 OK exit 0")
```

Expected verification output: weight SQNR for symmetric INT4 rises from `2.56 dB` with per-tensor scaling to `11.49 dB` with group size 32, output SQNR improves from `11.49 dB` to `15.70 dB` with AWQ-style scaling, the activation outlier ratio drops from `56.5` to `15.4` after SmoothQuant, and W8A8 output SQNR rises from `22.96 dB` to `36.63 dB`. Every INT4 code stays within -7 to 7, and every group reconstruction error stays within half a group scale.

> [!question]- Think first: Why does group-wise scaling improve SQNR when a single input channel has an 8x weight outlier?
> **Solution:** A per-tensor scale is determined by the largest magnitude in the whole matrix, so the quantization step is coarse for the many small weights and rounds them heavily. With group size 32, only the group containing the outlier inherits the large step; the other groups get scales matched to their own magnitudes and retain much finer resolution. The trade-off is metadata and kernel overhead: each group stores its own scale (and possibly zero point), and smaller groups increase memory traffic and dequantization cost.

Before reading the solution, attempt the challenge below.

> [!success]- Show solution: Challenge — sweep group size and SmoothQuant migration exponent
> **Answer:** Run the INT4 quantizer with group sizes `[16, 32, 64, 128]` and record weight and output SQNR; SQNR decreases monotonically as group size grows because each scale covers a wider dynamic range. Sweep SmoothQuant's migration exponent over `[0.0, 0.25, 0.5, 0.75, 1.0]`: at zero the activation outliers are untouched and activation quantization loses precision; at one the weights absorb the full activation dynamic range and weight quantization degrades; an intermediate value around `0.5` balances the two ranges and gives the highest W8A8 output SQNR. Report a table of exponent versus activation outlier ratio and output SQNR, and assert that the best intermediate exponent beats both endpoints.
>
> **Why:** Group size and migration exponent both trade resolution against overhead or dynamic-range imbalance. Small groups improve accuracy but add scale metadata and slower kernels, while SmoothQuant's exponent equalizes the difficulty of quantizing activations and weights instead of optimizing only one tensor.

## Lab 4 (ZeRO; FSDP; Megatron-LM; Ring Attention): 5D distributed parallelism memory and communication-volume calculator

**Prerequisites:** Python 3.10+ with NumPy; distributed-training notes on data parallelism, ZeRO stages, FSDP, tensor parallelism, pipeline parallelism, context parallelism, expert parallelism, ring collectives, and the 1F1B pipeline schedule; [[AI/01_Courses/AI_Systems_Performance_Engineering/00_Study_Plan|AI Systems Performance Engineering study plan]].

A 5D parallel configuration combines data parallelism with ZeRO sharding, tensor parallelism, pipeline parallelism, context parallelism, and expert parallelism [11][12][13][14][15]. This lab models mixed-precision Adam training at 16 bytes per parameter (two-byte parameter, two-byte gradient, four-byte master weight, and two four-byte Adam moments), shards optimizer, gradient, and parameter state according to the ZeRO stage, splits dense parameters across tensor and pipeline ranks, shards only expert parameters across expert-parallel ranks, and divides sequence activation memory by context parallelism. It also computes per-rank communication volumes: ring all-reduce costs a fraction `2(N-1)/N` of the payload, Megatron-style tensor parallelism performs two forward and two backward all-reduces per layer, the synchronous 1F1B pipeline bubble fraction is

$$
\mathrm{bubble}(p, m) = \frac{p - 1}{m + p - 1}
$$

where $p$ is the number of pipeline stages and $m$ is the number of microbatches, ring context parallelism exchanges K/V blocks in $CP - 1$ steps while splitting quadratic attention work by $CP^2$, and expert parallelism pays dispatch plus combine all-to-all volume proportional to top-k and $(EP - 1)/EP$.

```python
import numpy as np

GiB = 1024 ** 3

# ---------- 1. 5D parallel memory model ----------
# Mixed-precision Adam state per parameter: bf16 param (2) + bf16 grad (2)
# + fp32 master (4) + Adam m (4) + Adam v (4) = 16 bytes.
STATE_BYTES = 16.0

def sharded_state_bytes(P_total, zero_stage=3, dp=1, tp=1, pp=1,
                        expert_params=0, ep=1):
    """Return per-GPU parameter/optimizer state bytes for a 5D configuration."""
    dense = P_total - expert_params
    # EP shards only MoE expert parameters; dense parameters are replicated across EP ranks.
    effective_params = dense + expert_params / ep
    # TP and PP shard the model parameters; DP shards optimizer states per ZeRO stage.
    if zero_stage == 0:      # vanilla DP: everything replicated on each DP rank
        dp_shard = 1.0
    elif zero_stage == 1:    # optimizer states sharded (8 of 16 bytes)
        dp_shard = None
    elif zero_stage == 2:    # optimizer + gradient states sharded (12 of 16 bytes)
        dp_shard = None
    else:                    # ZeRO-3 / FSDP: params + grads + optimizer all sharded (16 bytes)
        dp_shard = float(dp)
    if dp_shard is None:
        if zero_stage == 1:
            replicated_bytes = 8.0 * effective_params   # params 2 + grads 2 + master 4
            sharded_bytes = 8.0 * effective_params / dp  # Adam m + v
        else:
            replicated_bytes = 4.0 * effective_params   # params 2 + grads 2
            sharded_bytes = 12.0 * effective_params / dp  # master + Adam m + v
        return (replicated_bytes + sharded_bytes) / (tp * pp)
    return STATE_BYTES * effective_params / (tp * pp * dp_shard)

def activation_bytes(batch, seq, hidden, layers, pp=1, cp=1, bytes_per_elem=2.0, factor=2.0):
    """Coarse activation memory: factor captures saved attention/MLP intermediates."""
    local_tokens = seq / cp            # context parallelism splits sequence
    layers_per_stage = layers / pp     # pipeline parallelism splits layers
    return factor * batch * local_tokens * hidden * layers_per_stage * bytes_per_elem

def total_memory_gib(P_total, dp=1, tp=1, pp=1, cp=1, ep=1, zero_stage=3,
                     batch=1, seq=4096, hidden=8192, layers=80,
                     expert_params=0, factor=2.0):
    state = sharded_state_bytes(P_total, zero_stage, dp, tp, pp,
                                expert_params, ep)
    act = activation_bytes(batch, seq, hidden, layers, pp, cp, factor=factor)
    return (state + act) / GiB, state / GiB, act / GiB

P = 70e9
base, st0, _ = total_memory_gib(P, dp=1, tp=1, pp=1, cp=1, zero_stage=0)
dp_only, _, _ = total_memory_gib(P, dp=8, tp=1, pp=1, cp=1, zero_stage=0)
z1, _, _ = total_memory_gib(P, dp=8, tp=1, pp=1, cp=1, zero_stage=1)
z2, _, _ = total_memory_gib(P, dp=8, tp=1, pp=1, cp=1, zero_stage=2)
z3, _, _ = total_memory_gib(P, dp=8, tp=1, pp=1, cp=1, zero_stage=3)
assert abs(dp_only - base) < 1e-9              # vanilla DP does not reduce model-state memory
assert z3 < z2 < z1 < dp_only
# ZeRO-3 state bytes should be exactly 1/8 of replicated state bytes for DP=8.
assert abs(sharded_state_bytes(P, 3, dp=8) * 8 - sharded_state_bytes(P, 3, dp=1)) < 1e-3
# Check the 16 bytes/param identity at zero_stage=0.
assert abs(sharded_state_bytes(P, 0) - STATE_BYTES * P) < 1e-3

# Expert parallelism shards only expert parameters.
dense, experts, ep8 = 40e9, 30e9, 8
mem_ep1 = sharded_state_bytes(P, 3, dp=1, ep=1, expert_params=experts)
mem_ep8 = sharded_state_bytes(P, 3, dp=1, ep=ep8, expert_params=experts)
expected_ratio = P / (dense + experts / ep8)
assert abs(mem_ep1 / mem_ep8 - expected_ratio) < 1e-9

# Context parallelism cuts activation memory proportionally, not parameter state.
_, st_cp1, act_cp1 = total_memory_gib(P, dp=8, tp=4, pp=4, cp=1)
_, st_cp4, act_cp4 = total_memory_gib(P, dp=8, tp=4, pp=4, cp=4)
assert abs(st_cp1 - st_cp4) < 1e-9
assert abs(act_cp1 / act_cp4 - 4.0) < 1e-9

five_d, st_5d, act_5d = total_memory_gib(P, dp=8, tp=4, pp=4, cp=2,
                                          batch=1, seq=4096, hidden=8192, layers=80)
assert five_d < 80.0, five_d
print(f"70B state+act GiB: DP-only(8)={dp_only:.1f}, ZeRO-1={z1:.1f}, ZeRO-2={z2:.1f}, ZeRO-3={z3:.1f}")
print(f"5D config (DP8 TP4 PP4 CP2): total={five_d:.2f} GiB (state={st_5d:.2f}, act={act_5d:.2f})")

# ---------- 2. Communication volume formulas ----------
def ring_all_reduce_factor(n):
    """Per-rank bytes sent+received for a ring all-reduce divided by payload."""
    assert n >= 1
    return 2.0 * (n - 1) / n

assert ring_all_reduce_factor(1) == 0.0
assert abs(ring_all_reduce_factor(2) - 1.0) < 1e-12
assert ring_all_reduce_factor(8) > ring_all_reduce_factor(4)
assert ring_all_reduce_factor(1024) < 2.0

def dp_allreduce_bytes(P, dp, grad_bytes=2.0):
    """Gradient all-reduce per optimizer step (per rank)."""
    return ring_all_reduce_factor(dp) * P * grad_bytes

assert dp_allreduce_bytes(P, 1) == 0.0
assert abs(dp_allreduce_bytes(P, 8) / dp_allreduce_bytes(P, 8) - 1.0) < 1e-12
# Doubling DP increases factor: 2*(1-1/2)=1 vs 2*(1-1/4)=1.5
assert abs(dp_allreduce_bytes(100, 4, grad_bytes=1.0) / 100.0 - 1.5) < 1e-9

def tp_comm_bytes_per_layer(batch, seq, hidden, tp, bytes_per_elem=2.0):
    """Megatron-LM TP: 2 all-reduces forward + 2 backward per transformer layer."""
    payload = batch * seq * hidden * bytes_per_elem
    return 4.0 * ring_all_reduce_factor(tp) * payload

tp1 = tp_comm_bytes_per_layer(4, 4096, 8192, tp=1)
tp2 = tp_comm_bytes_per_layer(4, 4096, 8192, tp=2)
tp4 = tp_comm_bytes_per_layer(4, 4096, 8192, tp=4)
tp8 = tp_comm_bytes_per_layer(4, 4096, 8192, tp=8)
assert tp1 == 0.0 and tp2 < tp4 < tp8
# TP volume is bounded by 4 * 2 * payload regardless of TP size.
assert tp8 < 8.0 * 4 * 4096 * 8192 * 2.0

def pp_1f1b_bubble(stages, microbatches):
    """Fraction of pipeline time spent in idle bubble for synchronous 1F1B."""
    assert stages >= 1 and microbatches >= 1
    return (stages - 1) / (microbatches + stages - 1)

bubble_4_8 = pp_1f1b_bubble(4, 8)
bubble_4_32 = pp_1f1b_bubble(4, 32)
assert abs(bubble_4_8 - 3 / 11) < 1e-12
assert bubble_4_32 < bubble_4_8
# Microbatch count required for <= 10% bubble: m >= 9*(p-1).
p = 8
m_needed = 9 * (p - 1)
assert pp_1f1b_bubble(p, m_needed - 1) > 0.10
assert pp_1f1b_bubble(p, m_needed) <= 0.10 + 1e-12

def cp_ring_comm_bytes_per_layer(batch, seq, kv_dim, cp, bytes_per_elem=2.0):
    """Per-rank K/V ring-pass comm in one attention layer (forward-only, K and V)."""
    local_tokens = seq / cp
    block_bytes = batch * local_tokens * kv_dim * bytes_per_elem
    return 2.0 * (cp - 1) * block_bytes  # K and V, CP-1 ring steps

def cp_attention_flops_per_rank(batch, seq, hidden, cp, layers):
    local_seq = seq / cp
    return 2.0 * batch * (local_seq ** 2) * hidden * 2.0 * layers  # QK^T and AV ~ 2*2*S^2*d

cp1_flops = cp_attention_flops_per_rank(1, 4096, 8192, 1, 80)
cp4_flops = cp_attention_flops_per_rank(1, 4096, 8192, 4, 80)
assert abs(cp1_flops / cp4_flops - 16.0) < 1e-9   # quadratic attention split by CP^2
cp1_comm = cp_ring_comm_bytes_per_layer(1, 4096, 1024, 1)
cp4_comm = cp_ring_comm_bytes_per_layer(1, 4096, 1024, 4)
assert cp1_comm == 0.0 and cp4_comm < abs(cp_ring_comm_bytes_per_layer(1, 4096, 1024, 16))
# Per-rank comm saturates at 2 * batch * seq * kv_dim * bytes as CP grows.
assert cp_ring_comm_bytes_per_layer(1, 4096, 1024, 64) < 2.0 * 1 * 4096 * 1024 * 2.0

def ep_alltoall_bytes_per_layer(tokens, top_k, hidden, ep, bytes_per_elem=2.0):
    """Dispatch + combine all-to-all volume per rank per MoE layer."""
    assert top_k >= 1 and ep >= 1
    return 2.0 * (ep - 1) / ep * tokens * top_k * hidden * bytes_per_elem

ep1 = ep_alltoall_bytes_per_layer(4096, 2, 8192, ep=1)
ep4 = ep_alltoall_bytes_per_layer(4096, 2, 8192, ep=4)
ep4_k1 = ep_alltoall_bytes_per_layer(4096, 1, 8192, ep=4)
ep4_k2 = ep_alltoall_bytes_per_layer(4096, 2, 8192, ep=4)
assert ep1 == 0.0
assert abs(ep4_k2 / ep4_k1 - 2.0) < 1e-12      # communication scales with top-k
assert abs(ep4 / (2.0 * 0.75 * 4096 * 2 * 8192 * 2.0) - 1.0) < 1e-12

print(f"TP all-reduce per layer (b=4,S=4096,H=8192): TP2={tp2/1e9:.2f} GB, TP8={tp8/1e9:.2f} GB")
print(f"PP 1F1B bubble: p=4,m=8 -> {bubble_4_8:.3f}; p=4,m=32 -> {bubble_4_32:.3f}; p=8 needs m>={m_needed}")
print(f"CP comm/layer: CP1={cp1_comm/1e9:.2f} GB, CP4={cp4_comm/1e9:.2f} GB; attn FLOPs ratio={cp1_flops/cp4_flops:.1f}x")
print(f"EP all-to-all/layer: EP4 top1={ep4_k1/1e9:.2f} GB, top2={ep4_k2/1e9:.2f} GB")
print("LAB4 OK exit 0")
```

Expected verification output: for a 70B parameter model, per-GPU state plus activation memory is `1053.1 GiB` for vanilla DP with 8 replicas, `596.7 GiB` for ZeRO-1, `368.6 GiB` for ZeRO-2, and `140.4 GiB` for ZeRO-3; a 5D configuration with DP 8, TP 4, PP 4, and CP 2 fits in `9.40 GiB` (`8.15 GiB` state plus `1.25 GiB` activations). Tensor all-reduce per layer grows from `1.07 GB` at TP 2 to `1.88 GB` at TP 8, the 1F1B bubble is `0.273` for 4 stages and 8 microbatches versus `0.086` for 32 microbatches, 8 stages need at least 63 microbatches to reach a 10% bubble, and context parallelism with a factor of 4 cuts attention FLOPs by `16.0x` while slightly raising K/V ring traffic.

> [!question]- Think first: Why must the number of microbatches grow with pipeline depth to keep the 1F1B bubble below 10%?
> **Solution:** The bubble fraction is `(p - 1) / (m + p - 1)`. The numerator counts idle pipeline slots caused by filling and draining `p` stages, while more microbatches keep every stage busy for longer. Solving for a bubble at most 0.1 gives `m >= 9(p - 1)`, so doubling pipeline stages roughly doubles the required microbatches. Microbatch count is constrained by activation memory, which is why pipeline depth, activation checkpointing, and memory per GPU must be co-designed.

Before reading the solution, attempt the challenge below.

> [!success]- Show solution: Challenge — grid-search a 5D configuration under an 80 GiB memory budget
> **Answer:** Fix `P = 70e9`, sequence length 8192, hidden size 8192, 80 layers, and `factor = 2`. Loop over DP in `[1, 2, 4, 8, 16]`, TP in `[1, 2, 4, 8]`, PP in `[1, 2, 4, 8]`, CP in `[1, 2, 4]`, and EP in `[1, 2, 4, 8]` with 30B expert parameters. Keep configurations whose total memory is below 80 GiB, estimate per-rank communication as the sum of DP all-reduce, TP all-reduce, CP ring traffic, and EP all-to-all, and choose the minimum-communication feasible configuration. Assert that increasing DP with ZeRO-3 reduces state memory but grows the ring factor toward 2, and that TP and EP increase per-layer communication monotonically with the ring factor `(N-1)/N`.
>
> **Why:** Memory and communication compete: more sharding lowers memory but saturates collective volume near twice the payload, while TP and EP add per-layer exchanges that grow with model width and top-k. A grid search makes the constraining resource explicit instead of guessing a configuration from parameter count alone.

## Lab 5 (Toy Models of Superposition; sparse autoencoders): 5 features in 2D and L1 dictionary recovery

**Prerequisites:** Python 3.10+ with NumPy; linear algebra, ReLU networks, L1 regularization, and dictionary learning; mechanistic interpretability notes on superposition and sparse autoencoders.

A toy model of superposition tests what happens when a network must represent more features than it has dimensions [16]. Five sparse nonnegative features pass through a two-dimensional ReLU bottleneck with a tied decoder and a ReLU output, and the trained model keeps all five feature directions in the plane even though they cannot be orthogonal, accepting interference to preserve all features. A sparse autoencoder applies the same idea to interpretability: an overcomplete dictionary of 24 atoms in 16 observations, trained on sparse codes that activate one or two true features, recovers the ground-truth dictionary when an L1 code penalty selects a sparse solution [17]. Without L1, the overcomplete model drives reconstruction error near zero but spreads each observation across many atoms and aligns poorly with the true dictionary; with L1, about two atoms activate per sample and every true atom matches a learned atom with high cosine similarity.

```python
import numpy as np

# ============================================================
# Part 1: Toy Model of Superposition (5 features packed in 2D)
# ============================================================
def train_tms(n_feat=5, n_hidden=2, p=0.05, steps=2500, batch=512,
              lr=0.001, seed=0):
    r = np.random.default_rng(seed)
    W = r.normal(0, 0.5, size=(n_hidden, n_feat))  # feature directions (columns)
    D = W.copy()                                    # tied decoder
    b1 = np.zeros(n_hidden)
    b2 = np.zeros(n_feat)
    pars = [W, D, b1, b2]
    mm = [np.zeros_like(q) for q in pars]
    vv = [np.zeros_like(q) for q in pars]
    eps = 1e-8
    for t in range(1, steps + 1):
        mask = r.random((batch, n_feat)) < p
        x = mask.astype(float) * r.uniform(0.0, 1.0, (batch, n_feat))
        pre = x @ pars[0].T + pars[2]
        h = np.maximum(pre, 0.0)
        out_pre = h @ pars[1] + pars[3]
        x_hat = np.maximum(out_pre, 0.0)  # ReLU unembedding clips negative interference
        err = x_hat - x
        d_out = (2.0 / batch) * err * (out_pre > 0)
        gD = h.T @ d_out
        gb2 = d_out.sum(axis=0)
        d_h = d_out @ pars[1].T
        d_pre = d_h * (pre > 0)
        gW = d_pre.T @ x + gD                 # tied encoder + decoder gradient
        gb = d_pre.sum(axis=0)
        gs = [gW, np.zeros_like(gD), gb, gb2]
        for k in range(4):
            mm[k] = 0.9 * mm[k] + 0.1 * gs[k]
            vv[k] = 0.999 * vv[k] + 0.001 * gs[k] ** 2
            pars[k] -= lr * (mm[k] / (1 - 0.9 ** t)) / (np.sqrt(vv[k] / (1 - 0.999 ** t)) + eps)
        pars[1][:] = pars[0]
        mm[1][:] = mm[0]
        vv[1][:] = vv[0]
    return pars[0], pars[2], pars[1], pars[3]

def tms_eval(W, b, D, b2, p=0.05, seed=99):
    r = np.random.default_rng(seed)
    mask = r.random((2048, 5)) < p
    x = mask.astype(float) * r.uniform(0.0, 1.0, (2048, 5))
    h = np.maximum(x @ W.T + b, 0.0)
    x_hat = np.maximum(h @ D + b2, 0.0)
    mse = float(np.mean((x_hat - x) ** 2))
    base_mse = float(np.mean((x - x.mean(axis=0)) ** 2))
    return mse, base_mse

W, b, D, b2 = train_tms()
mse, base_mse = tms_eval(W, b, D, b2)
norms = np.linalg.norm(W, axis=0)
Wn = W / (norms + 1e-9)
cos = np.abs(Wn.T @ Wn) - np.eye(5)
mean_abs_cos = float(cos.sum() / 20.0)
# All five features are kept in a 2D space, so their directions cannot be orthogonal.
assert mse < 0.5 * base_mse, (mse, base_mse)
assert np.all(norms > 0.4), norms
assert mean_abs_cos > 0.25, mean_abs_cos
assert np.max(cos) > 0.5, np.max(cos)

# ============================================================
# Part 2: Sparse Autoencoder (SAE) L1 dictionary recovery
# ============================================================
def train_sae(lam=0.2, seed=1, n_true=8, d=16, m_sae=24, N=1024,
              steps=1200, lr=0.01):
    r = np.random.default_rng(seed)
    Dtrue = r.normal(size=(n_true, d))
    Dtrue /= np.linalg.norm(Dtrue, axis=1, keepdims=True)
    z = np.zeros((N, n_true))
    for i in range(N):
        k = r.integers(1, 3)
        idx = r.choice(n_true, size=k, replace=False)
        z[i, idx] = r.uniform(0.5, 2.0, size=k)
    X = z @ Dtrue                        # observed activations
    D = r.normal(0, 0.3, size=(m_sae, d))
    D /= np.linalg.norm(D, axis=1, keepdims=True)
    b = np.zeros(m_sae)
    bd = np.zeros(d)
    pars = [D, b, bd]
    mm = [np.zeros_like(q) for q in pars]
    vv = [np.zeros_like(q) for q in pars]
    eps = 1e-8
    for t in range(1, steps + 1):
        pre = X @ pars[0].T + pars[1]
        f = np.maximum(pre, 0.0)
        x_hat = f @ pars[0] + pars[2]
        err = x_hat - X
        d_xh = (2.0 / N) * err
        gbd = d_xh.sum(axis=0)
        gD = f.T @ d_xh
        df = d_xh @ pars[0].T + lam / N     # subgradient of L1 penalty
        d_pre = df * (pre > 0)
        gD = gD + d_pre.T @ X
        gb = d_pre.sum(axis=0)
        gs = [gD, gb, gbd]
        for k in range(3):
            mm[k] = 0.9 * mm[k] + 0.1 * gs[k]
            vv[k] = 0.999 * vv[k] + 0.001 * gs[k] ** 2
            pars[k] -= lr * (mm[k] / (1 - 0.9 ** t)) / (np.sqrt(vv[k] / (1 - 0.999 ** t)) + eps)
    D, b, bd = pars
    pre = X @ D.T + b
    f = np.maximum(pre, 0.0)
    x_hat = f @ D + bd
    rel_mse = float(np.mean((x_hat - X) ** 2) / np.mean(X ** 2))
    active = float((f > 1e-3).sum(axis=1).mean())
    Dn = D / (np.linalg.norm(D, axis=1, keepdims=True) + 1e-9)
    cos_td = Dtrue @ Dn.T
    align = cos_td.max(axis=1)  # each true atom matched to its best learned atom
    return rel_mse, active, align, Dtrue

sae_dense = train_sae(lam=0.0)
sae_l1 = train_sae(lam=0.2)
rel_mse_l1, active_l1, align_l1, _ = sae_l1
rel_mse_0, active_0, align_0, _ = sae_dense
assert rel_mse_l1 < 0.1, rel_mse_l1
assert 1.0 < active_l1 < 3.0, active_l1
assert active_l1 < active_0 * 0.3, (active_l1, active_0)
assert align_l1.min() > 0.8, align_l1
assert align_l1.mean() > 0.9, align_l1.mean()
assert align_l1.mean() > align_0.mean() + 0.15

print(f"TMS: mse={mse:.4f} vs base={base_mse:.4f}; feature norms={np.round(norms,2)}")
print(f"TMS: mean |cosine| off-diagonal={mean_abs_cos:.2f}, max |cos|={np.max(cos):.2f}")
print(f"SAE lam=0:   relMSE={rel_mse_0:.5f} active={active_0:.2f} align_mean={align_0.mean():.2f}")
print(f"SAE lam=0.2: relMSE={rel_mse_l1:.4f} active={active_l1:.2f} align_min={align_l1.min():.2f} align_mean={align_l1.mean():.2f}")
print("LAB5 OK exit 0")
```

Expected verification output: the superposition model reaches mean squared error `0.0039` versus `0.0145` for a mean predictor, all five feature columns have norm above `0.4` (`[0.52 1.14 1.03 1.33 0.82]`), and the mean absolute off-diagonal cosine between feature directions is `0.53` with maximum `0.97`, proving the directions are non-orthogonal. The unregularized sparse autoencoder uses `16.99` active atoms per sample with mean alignment `0.69`, while the L1-penalized autoencoder uses `1.97` active atoms with minimum true-atom alignment `0.88` and mean alignment `0.98` at relative reconstruction error `0.0298`.

> [!question]- Think first: Why does the L1 penalty improve dictionary recovery even though it makes reconstruction error slightly worse?
> **Solution:** An overcomplete dictionary has many exact factorizations related by rotations or feature splitting, so near-zero reconstruction error does not identify the generating dictionary. The L1 penalty selects a sparse code, and if the data truly arise from a sparse combination of atoms, the sparsest accurate factorization aligns with those atoms. A small amount of reconstruction error is traded for identifiability, yielding interpretable near-monosemantic atoms instead of a dense rotated basis.

Before reading the solution, attempt the challenge below.

> [!success]- Show solution: Challenge — map the superposition phase transition across feature sparsity
> **Answer:** Rerun `train_tms` with feature probabilities `[0.01, 0.05, 0.1, 0.2, 0.3]` using the same architecture and seed. For each sparsity report the number of features with column norm above 0.4, the mean absolute pairwise cosine, and the held-out mean squared error. At sparse probabilities around 0.05 all five features remain active with non-orthogonal directions; as the probability rises toward 0.2 and 0.3 the interference cost exceeds the benefit of keeping all features, so the model prunes down toward the two orthogonal directions that fit without crosstalk. Assert that the active feature count at sparsity 0.3 is smaller than at sparsity 0.05.
>
> **Why:** Superposition trades representation interference against feature capacity. Sparse features rarely co-occur, so packing them into shared directions causes little expected interference; dense features co-occur often, making pruning to an orthogonal basis cheaper than the reconstruction error caused by interference.

## Lab 6 (DeepSeekMath; Dr. GRPO; DAPO; DeepSeek-R1): GRPO versus Dr. GRPO versus DAPO advantage and loss ablation

**Prerequisites:** Python 3.10+ with NumPy; policy-gradient and group-relative reinforcement learning notes; [[AI/02_Atomic_Concepts/01_Foundations/Reasoning_Models_RLVR_GRPO_And_Test_Time_Compute|Reasoning models, RLVR, GRPO, and test-time compute]]; [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/03_RLVR_GRPO_And_Distillation/01_Training_Reasoning_Models_With_RLVR_And_GRPO|Training reasoning models with RLVR and GRPO]].

Group Relative Policy Optimization (GRPO) samples a group of responses per prompt, computes group-relative advantages with std normalization, and optimizes a clipped importance-ratio surrogate with a KL penalty to a reference policy [18][21]. Dr. GRPO identifies two objective biases in this formulation: dividing advantages by the group standard deviation distorts prompt difficulty and makes advantages scale-invariant, and per-response length normalization gives short responses higher per-token weight and introduces a length bias; Dr. GRPO removes both normalizations [19]. DAPO makes four changes for large-scale reasoning RL: Clip-Higher decouples the lower and upper clipping thresholds so low-probability tokens with positive advantage keep a learning signal, dynamic sampling filters prompt groups whose rewards are all identical because their advantages are zero, token-level loss normalization weights every token equally across the batch, and the KL term is removed [20]. The GRPO advantage is

$$
A_i = \frac{r_i - \mu_r}{\sigma_r + \epsilon}
$$

where $r_i$ is the reward of response $i$ in the group, $\mu_r$ and $\sigma_r$ are the group mean and standard deviation, and $\epsilon$ is a small stability constant.

```python
import numpy as np

rng = np.random.default_rng(17)
G = 8

# ---------- Advantage estimators ----------
def adv_grpo(r, eps=1e-4):
    r = np.asarray(r, dtype=float)
    return (r - r.mean()) / (r.std() + eps)      # std normalization included

def adv_dr_grpo(r):
    r = np.asarray(r, dtype=float)
    return r - r.mean()                          # no std normalization

def adv_dapo(r):
    """DAPO uses group-relative advantages without dividing by std."""
    return adv_dr_grpo(r)

# Scale invariance vs scale sensitivity
r = np.array([1, 0, 1, 0, 0, 1, 0, 0], dtype=float)
a_grpo = adv_grpo(r)
a_grpo_scaled = adv_grpo(10.0 * r)
a_dr = adv_dr_grpo(r)
a_dr_scaled = adv_dr_grpo(10.0 * r)
assert np.allclose(a_grpo, a_grpo_scaled, atol=1e-3)
assert np.allclose(a_dr_scaled, 10.0 * a_dr, atol=1e-12)
assert abs(np.sqrt(np.mean(a_grpo ** 2)) - 1.0) < 1e-3
assert abs(np.sqrt(np.mean(a_dr ** 2)) - r.std()) < 1e-12
# Degenerate group (all rewards equal) carries zero signal in every variant.
deg = np.full(G, 1.0)
assert np.allclose(adv_grpo(deg), 0.0)
assert np.allclose(adv_dr_grpo(deg), 0.0)

# ---------- PPO/GRPO clipped surrogate ----------
def surrogate(ratio, A, eps_low=0.2, eps_high=0.2):
    """min(r*A, clip(r, 1-eps_low, 1+eps_high)*A); returns value and active mask."""
    ratio = np.asarray(ratio, dtype=float)
    unclipped = ratio * A
    clipped = np.clip(ratio, 1.0 - eps_low, 1.0 + eps_high) * A
    take_unclipped = unclipped <= clipped
    return np.where(take_unclipped, unclipped, clipped), take_unclipped

def ratio_gradient_active(ratio, A, eps_low=0.2, eps_high=0.2):
    _, active = surrogate(np.asarray([ratio]), A, eps_low, eps_high)
    return bool(active[0])

# Clip-Higher: GRPO clips positive advantage at 1+0.2; DAPO allows up to 1+0.28.
val_grpo, _ = surrogate(np.array([1.25]), 1.0, 0.2, 0.2)
val_dapo, _ = surrogate(np.array([1.25]), 1.0, 0.2, 0.28)
assert abs(val_grpo[0] - 1.2) < 1e-12
assert abs(val_dapo[0] - 1.25) < 1e-12
assert not ratio_gradient_active(1.25, 1.0, 0.2, 0.2)   # GRPO gradient is killed
assert ratio_gradient_active(1.25, 1.0, 0.2, 0.28)      # DAPO keeps learning signal
val_dapo_hi, _ = surrogate(np.array([1.35]), 1.0, 0.2, 0.28)
assert abs(val_dapo_hi[0] - 1.28) < 1e-12
# Negative advantages keep the same lower clip 1-eps_low.
assert not ratio_gradient_active(0.7, -1.0, 0.2, 0.28)

# ---------- Loss normalizations: GRPO vs Dr. GRPO vs DAPO ----------
lengths = np.array([2, 10, 4, 6])
rew = np.array([1.0, 0.0, 1.0, 0.0])
ratios = [np.ones(L) for L in lengths]   # at the on-policy start ratio == 1

def loss_and_weights(variant):
    A = adv_grpo(rew) if variant == "grpo" else adv_dr_grpo(rew)
    per_tok = []
    for i, L in enumerate(lengths):
        s, _ = surrogate(ratios[i], A[i], 0.2, 0.28 if variant == "dapo" else 0.2)
        per_tok.append(s)
    if variant == "grpo":
        loss = np.mean([np.mean(s) for s in per_tok])
        weights = [np.full(L, 1.0 / (4 * L)) for L in lengths]
    elif variant == "dr_grpo":
        loss = sum(np.sum(s) for s in per_tok) / 4.0
        weights = [np.full(L, 1.0 / 4.0) for L in lengths]
    else:  # dapo token-level policy gradient loss
        total_tokens = lengths.sum()
        loss = sum(np.sum(s) for s in per_tok) / total_tokens
        weights = [np.full(L, 1.0 / total_tokens) for L in lengths]
    return float(loss), weights

loss_grpo, w_grpo = loss_and_weights("grpo")
loss_dr, w_dr = loss_and_weights("dr_grpo")
loss_dapo, w_dapo = loss_and_weights("dapo")
for ws in (w_grpo, w_dapo):
    assert abs(sum(w.sum() for w in ws) - 1.0) < 1e-12
assert abs(sum(w.sum() for w in w_dr) - lengths.sum() / 4.0) < 1e-12
# GRPO per-token weight favors short responses (1/L); the others weight tokens equally.
assert abs(w_grpo[0][0] - 1 / (4 * 2)) < 1e-12
assert abs(w_grpo[1][0] - 1 / (4 * 10)) < 1e-12
assert w_grpo[0][0] > w_grpo[1][0] * 4.0
for variant_ws in (w_dr, w_dapo):
    flat = np.concatenate(variant_ws)
    assert np.allclose(flat, flat[0])
# Dr. GRPO and DAPO differ only by a global scalar, preserving gradient direction.
scale = 4.0 / lengths.sum()
assert abs(loss_dapo / loss_dr - scale) < 1e-12

# ---------- KL penalty (k3 estimator) ----------
def kl_k3(logp, ref_logp):
    d = ref_logp - logp
    return np.exp(d) - d - 1.0

logp = rng.normal(-1.0, 0.5, size=(6, 12))
ref_logp = rng.normal(-1.0, 0.5, size=(6, 12))
assert np.all(kl_k3(logp, ref_logp) >= -1e-12)
assert np.allclose(kl_k3(logp, logp), 0.0, atol=1e-12)
assert np.mean(kl_k3(logp, ref_logp)) > 0.0
# GRPO includes beta * KL; DAPO sets the KL coefficient to zero.
beta = 0.04
kl = float(np.mean(kl_k3(logp, ref_logp)))
assert loss_grpo + beta * kl > loss_grpo
assert loss_dapo == loss_and_weights("dapo")[0]  # no KL term added in DAPO

# ---------- Dynamic sampling (DAPO) ----------
stream = [
    np.zeros(G), np.ones(G), np.array([1, 0, 1, 0, 1, 0, 1, 0], float),
    np.ones(G), np.array([1, 1, 0, 0, 0, 0, 0, 0], float), np.zeros(G),
    np.array([1, 1, 1, 0, 0, 0, 0, 0], float), np.ones(G), np.zeros(G),
    np.array([1, 0, 0, 0, 0, 0, 0, 0], float),
]
def is_nondegenerate(rewards):
    return float(np.std(rewards)) > 1e-12

batch_size = 3
naive = stream[:batch_size]
naive_degenerate = sum(not is_nondegenerate(g) for g in naive)
assert naive_degenerate > 0
accepted, consumed = [], 0
while len(accepted) < batch_size and consumed < len(stream):
    g = stream[consumed]
    consumed += 1
    if is_nondegenerate(g):
        accepted.append(g)
assert len(accepted) == batch_size
assert all(is_nondegenerate(g) for g in accepted)
filter_rate = 1.0 - len(accepted) / consumed
assert 0.0 < filter_rate < 1.0
assert np.mean([not is_nondegenerate(g) for g in naive]) > filter_rate * 0.8
# Every accepted group yields non-zero advantages.
for g in accepted:
    assert np.any(adv_dr_grpo(g) != 0)

print(f"advantages GRPO (std-norm): {np.round(a_grpo[:4], 3)}; Dr. GRPO: {np.round(a_dr[:4], 3)}")
print(f"clip-higher @ratio=1.25: GRPO={val_grpo[0]:.2f} DAPO={val_dapo[0]:.2f}")
print(f"losses on ratio=1 batch: GRPO={loss_grpo:.4f} Dr.GRPO={loss_dr:.4f} DAPO={loss_dapo:.4f}")
print(f"dynamic sampling: accepted={len(accepted)} consumed={consumed} filter_rate={filter_rate:.2f}")
print(f"k3 KL estimate: {kl:.4f}")
print("LAB6 OK exit 0")
```

Expected verification output: for the sample rewards, GRPO advantages are `[1.291 -0.774 1.291 -0.774]` while Dr. GRPO advantages are `[0.625 -0.375 0.625 -0.375]`; scaling rewards by ten leaves GRPO advantages unchanged but multiplies Dr. GRPO advantages by ten. At ratio 1.25 with positive advantage, GRPO clips the surrogate to `1.20` and kills its gradient while DAPO allows `1.25`, and at ratio 1.35 DAPO caps at `1.28`. On the ratio-one ablation batch, losses are `0.0000` for GRPO, `-1.2500` for Dr. GRPO, and `-0.2273` for DAPO, differing only because of length normalization. Dynamic sampling consumes 7 groups to accept 3 non-degenerate ones, a filter rate of `0.57`, and the k3 KL estimate averages `0.3706` while remaining nonnegative.

> [!question]- Think first: Why does dividing by the group standard deviation create a prompt-difficulty bias, and why does Dr. GRPO remove it?
> **Solution:** Dividing each group's centered rewards by that group's standard deviation forces every non-degenerate group to have unit advantage variance regardless of how large its raw reward spread is. A prompt with nearly identical rewards gets amplified to the same advantage magnitude as a prompt with clear winners and losers, and an all-equal group has zero numerator so its advantage collapses to zero despite the small epsilon. Removing std normalization preserves the raw reward differences, so groups with larger reward variance contribute proportionally larger advantages while all-equal groups still produce zero advantage from the centered numerator.

Before reading the solution, attempt the challenge below.

> [!success]- Show solution: Challenge — measure Clip-Higher's retained gradient region and entropy implications
> **Answer:** For a token with positive advantage, the surrogate derivative with respect to the ratio is `A` while the ratio lies in `(1 - eps_low, 1 + eps_high)` where the unclipped branch is selected, and zero above `1 + eps_high`. With GRPO settings (`eps_low = 0.2`, `eps_high = 0.2`) the active upper boundary is 1.2; with DAPO (`eps_low = 0.2`, `eps_high = 0.28`) it is 1.28. Generate a batch of low-probability tokens whose current-to-old probability ratios lie between 1.2 and 1.28 with positive advantage, and count how many retain nonzero gradient: GRPO retains none above 1.2, while DAPO retains all tokens up to 1.28, a strictly larger set. Assert that `ratio_gradient_active(1.25, 1.0, 0.2, 0.28)` is true while `ratio_gradient_active(1.25, 1.0, 0.2, 0.2)` is false.
>
> **Why:** Low-probability tokens can see large ratio increases when a correct reasoning path is reinforced, and clipping them at 1.2 prevents them from gaining enough probability, which contributes to entropy collapse and reduced exploration. Raising only the upper clip bound keeps the pessimistic lower bound for negative advantages while allowing positive updates to recover rare tokens.

## Key takeaways

- Leakage-free pipelines fit preprocessing only on training folds; ROC-AUC stays flattering under 2% imbalance while average precision exposes low precision, and exact SHAP verifies the efficiency axiom to machine precision.
- Sparse MoE routing keeps non-selected experts out of token outputs; the Switch auxiliary loss is minimized at uniform routing, while DeepSeek-V3's load-based selection bias balances experts without an auxiliary gradient term.
- Group-wise symmetric INT4 quantization isolates outlier channels and raises SQNR dramatically over per-tensor scaling; AWQ protects salient input channels, and SmoothQuant migrates activation outliers into weights to improve W8A8 SQNR.
- The 5D parallelism calculator shows ZeRO-3 dividing all 16 training-state bytes per parameter by DP, EP sharding only expert parameters, CP reducing activation memory and attention FLOPs by CP and CP squared, TP all-reduce volume saturating with the ring factor, and the 1F1B bubble requiring `m >= 9(p - 1)` microbatches for a 10% bubble.
- Superposition packs five features into two dimensions by accepting non-orthogonal interference; an L1 sparse autoencoder recovers an overcomplete dictionary with high cosine alignment while the unregularized autoencoder spreads codes across many atoms.
- GRPO's std normalization is scale-invariant and biases prompt difficulty; Dr. GRPO removes std and length normalization, while DAPO adds Clip-Higher, token-level loss normalization, dynamic sampling of non-degenerate groups, and no KL penalty.
- Every lab closes with deterministic assertions and printed checkpoints, so rerunning a script after a conceptual change immediately reveals whether the claimed invariant still holds.

## References

[1] Tianqi Chen, Carlos Guestrin (2016). *XGBoost: A Scalable Tree Boosting System.* arXiv:1603.02754. https://arxiv.org/abs/1603.02754 — Second-order gradient boosting with regularized split gain used in Lab 1.

[2] Scott Lundberg, Su-In Lee (2017). *A Unified Approach to Interpreting Model Predictions.* arXiv:1705.07874. https://arxiv.org/abs/1705.07874 — Shapley-value attribution framework verified in Lab 1.

[3] Aurélien Géron (2022). *Hands-On Machine Learning with Scikit-Learn, Keras, and TensorFlow* (3rd ed.). O'Reilly Media. ISBN 978-1-098-12597-4 — Practical leakage, pipeline, and imbalance evaluation guidance for Lab 1.

[4] William Fedus, Barret Zoph, Noam Shazeer (2021). *Switch Transformers: Scaling to Trillion Parameter Models with Simple and Efficient Sparsity.* arXiv:2101.03961. https://arxiv.org/abs/2101.03961 — Sparse MoE routing and auxiliary load-balancing loss implemented in Lab 2.

[5] Albert Q. Jiang, Alexandre Sablayrolles, Antoine Roux et al. (2024). *Mixtral of Experts.* arXiv:2401.04088. https://arxiv.org/abs/2401.04088 — Top-k sparse mixture-of-experts architecture contextualized in Lab 2.

[6] DeepSeek-AI, Aixin Liu, Bei Feng et al. (2024). *DeepSeek-V3 Technical Report.* arXiv:2412.19437. https://arxiv.org/abs/2412.19437 — Bias-based auxiliary-loss-free expert balancing simulated in Lab 2.

[7] Ji Lin, Jiaming Tang, Haotian Tang et al. (2023). *AWQ: Activation-aware Weight Quantization for LLM Compression and Acceleration.* arXiv:2306.00978. https://arxiv.org/abs/2306.00978 — Activation-aware per-channel scaling implemented in Lab 3.

[8] Guangxuan Xiao, Ji Lin, Mickael Seznec et al. (2022). *SmoothQuant: Accurate and Efficient Post-Training Quantization for Large Language Models.* arXiv:2211.10438. https://arxiv.org/abs/2211.10438 — Outlier migration between activations and weights implemented in Lab 3.

[9] Elias Frantar, Saleh Ashkboos, Torsten Hoefler et al. (2022). *GPTQ: Accurate Post-Training Quantization for Generative Pre-trained Transformers.* arXiv:2210.17323. https://arxiv.org/abs/2210.17323 — Low-bit weight quantization and quantization-error context for Lab 3.

[10] Tim Dettmers, Artidoro Pagnoni, Ari Holtzman et al. (2023). *QLoRA: Efficient Finetuning of Quantized LLMs.* arXiv:2305.14314. https://arxiv.org/abs/2305.14314 — Group-wise low-bit quantization background for Lab 3.

[11] Samyam Rajbhandari, Jeff Rasley, Olatunji Ruwase et al. (2019). *ZeRO: Memory Optimizations Toward Training Trillion Parameter Models.* arXiv:1910.02054. https://arxiv.org/abs/1910.02054 — Optimizer, gradient, and parameter sharding stages modeled in Lab 4.

[12] Yanli Zhao, Andrew Gu, Rohan Varma et al. (2023). *PyTorch FSDP: Experiences on Scaling Fully Sharded Data Parallel.* arXiv:2304.11277. https://arxiv.org/abs/2304.11277 — Fully sharded data parallel memory model in Lab 4.

[13] Mohammad Shoeybi, Mostofa Patwary, Raul Puri et al. (2019). *Megatron-LM: Training Multi-Billion Parameter Language Models Using Model Parallelism.* arXiv:1909.08053. https://arxiv.org/abs/1909.08053 — Tensor-parallel all-reduce volume per layer in Lab 4.

[14] Hao Liu, Matei Zaharia, Pieter Abbeel (2023). *Ring Attention with Blockwise Transformers for Near-Infinite Context.* arXiv:2310.01889. https://arxiv.org/abs/2310.01889 — Ring context-parallel K/V communication modeled in Lab 4.

[15] Chris Fregly (2025). *AI Systems Performance Engineering: Optimizing Hardware, Software, and Algorithms for AI.* O'Reilly Media. — Distributed memory, collective, and roofline engineering context for Lab 4.

[16] Nelson Elhage, Tristan Hume, Catherine Olsson et al. (2022). *Toy Models of Superposition.* arXiv:2209.10652. https://arxiv.org/abs/2209.10652 — Five-features-in-two-dimensions superposition setup recreated in Lab 5.

[17] Hoagy Cunningham, Aidan Ewart, Logan Riggs et al. (2023). *Sparse Autoencoders Find Highly Interpretable Features in Language Models.* arXiv:2309.08600. https://arxiv.org/abs/2309.08600 — L1 sparse-autoencoder dictionary recovery verified in Lab 5.

[18] Zhihong Shao, Peiyi Wang, Qihao Zhu et al. (2024). *DeepSeekMath: Pushing the Limits of Mathematical Reasoning in Open Language Models.* arXiv:2402.03300. https://arxiv.org/abs/2402.03300 — GRPO group-relative advantage and clipped objective implemented in Lab 6.

[19] Zichen Liu, Changyu Chen, Wenjun Li et al. (2025). *Understanding R1-Zero-Like Training: A Critical Perspective.* arXiv:2503.20783. https://arxiv.org/abs/2503.20783 — Dr. GRPO removal of std and length normalization analyzed in Lab 6.

[20] Qiying Yu, Zheng Zhang, Ruofei Zhu et al. (2025). *DAPO: An Open-Source LLM Reinforcement Learning System at Scale.* arXiv:2503.14476. https://arxiv.org/abs/2503.14476 — Clip-Higher, dynamic sampling, token-level loss, and KL-free RLVR ablation in Lab 6.

[21] DeepSeek-AI, Daya Guo, Dejian Yang et al. (2025). *DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning.* arXiv:2501.12948. https://arxiv.org/abs/2501.12948 — RLVR reasoning-training context for Lab 6.

**Next chapter:** Continue to the [[AI/03_Labs_And_Practice/Cheat_Sheets/LLM_Reasoning_And_Systems_Perf_Cheat_Sheet|LLM Reasoning and Systems Performance Cheat Sheet]] for one-page formulas and decision rules covering quantization, parallelism, MoE routing, and RLVR objectives, or revisit [[AI/02_Atomic_Concepts/01_Foundations/Classical_ML_And_Evaluation|Classical ML and evaluation]] for the evaluation theory behind Lab 1.
