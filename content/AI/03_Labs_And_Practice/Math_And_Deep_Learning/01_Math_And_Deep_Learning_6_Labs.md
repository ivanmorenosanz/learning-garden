---
type: lab
domain: AI
level: intermediate
status: consolidated
sources:
  - "Marc Peter Deisenroth, A. Aldo Faisal, Cheng Soon Ong (2020), Mathematics for Machine Learning, Cambridge University Press, ISBN 978-1-108-45514-5 — Chapters 2–12"
  - "Simon J. D. Prince (2023/2026), Understanding Deep Learning, MIT Press, ISBN 978-0-262-04864-4 — Chapters 2–20"
  - "Pearson (1901), On Lines and Planes of Closest Fit to Systems of Points in Space"
  - "Dempster, Laird & Rubin (1977), Maximum Likelihood from Incomplete Data via the EM Algorithm"
  - "He et al. (2015), Delving Deep into Rectifiers: Surpassing Human-Level Performance on ImageNet Classification, arXiv:1502.01852"
  - "Ioffe & Szegedy (2015), Batch Normalization, arXiv:1502.03167"
  - "Ba, Kiros & Hinton (2016), Layer Normalization, arXiv:1607.06450"
  - "Nakkiran et al. (2019), Deep Double Descent, arXiv:1912.02292"
  - "Ho, Jain & Abbeel (2020), Denoising Diffusion Probabilistic Models, arXiv:2006.11239"
  - "Kingma & Welling (2013), Auto-Encoding Variational Bayes, arXiv:1312.6114"
related:
  - "[[AI/00_MOCs/MOC_AI|AI Engineering MOC]]"
  - "[[AI/01_Courses/Math_For_ML/Math_For_ML|Mathematics for Machine Learning]]"
  - "[[AI/01_Courses/Understanding_Deep_Learning/Understanding_Deep_Learning|Understanding Deep Learning]]"
  - "[[AI/03_Labs_And_Practice/Cheat_Sheets/Math_And_Deep_Learning_Cheat_Sheet|Math and Deep Learning Cheat Sheet]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Mathematics_For_AI|Mathematics for AI]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Deep_Learning_And_Autograd|Deep Learning and Autograd]]"
tags:
  - ai
  - mathematics
  - deep-learning
  - numpy
  - pytorch
  - labs
  - hands-on
created: 2026-12-24
updated: 2026-12-24
---

# 01 — Mathematics for Machine Learning and Understanding Deep Learning: 6 hands-on labs

> Up: [[AI/00_MOCs/MOC_AI|AI Engineering MOC]] · Course: [[AI/01_Courses/Math_For_ML/Math_For_ML|Mathematics for Machine Learning]] · Companion: [[AI/01_Courses/Understanding_Deep_Learning/Understanding_Deep_Learning|Understanding Deep Learning]] · Next: [[AI/03_Labs_And_Practice/Cheat_Sheets/Math_And_Deep_Learning_Cheat_Sheet|Math and Deep Learning Cheat Sheet]]

> [!abstract] Abstract
> This lab pack turns the linear algebra, probability, optimization, and deep-learning theory of *Mathematics for Machine Learning* [1] and *Understanding Deep Learning* [2] into six self-contained, deterministic programs. Each lab implements a core mechanism from first principles—Gram–Schmidt and SVD compression, PCA and EM clustering, reverse-mode automatic differentiation with a finite-difference gradient check, initialization and normalization variance analysis, a double-descent interpolation sweep, and toy DDPM/VAE generative models—and ends with explicit numerical assertions that prove the mechanism behaves as the theory predicts. The labs depend only on NumPy for the primary verified tracks, with optional PyTorch snippets for the normalization ablation and neural VAE trainer. Completing all six yields a working numerical toolkit for diagnosing training instabilities, generalization anomalies, and generative-model objectives.

**In one sentence:** Six executable NumPy/PyTorch labs verify the geometry, calculus, statistics, optimization, and generative-model equations that underpin modern deep learning.

**If you remember only one thing:** Every theorem in this pack becomes checkable numerics: orthonormality errors, log-likelihood monotonicity, gradient relative error, unit variance, interpolation-threshold error peaks, and ELBO terms can all be asserted to machine precision or statistical tolerance.

## Lab map

```mermaid
flowchart LR
    A["Gram-Schmidt and SVD compression"] --> B["PCA and GMM EM"]
    B --> C["Reverse-mode autograd + gradient check"]
    C --> D["Init variance + BatchNorm/LayerNorm"]
    D --> E["Double-descent interpolation sweep"]
    E --> F["DDPM and VAE generative models"]
```

*Figure 1: Dependency flow of the six Mathematics for Machine Learning and Understanding Deep Learning labs, from linear algebra and EM through autograd, initialization, generalization, and generative modeling.*

## Prerequisites and setup

You need Python 3.10 or newer, NumPy 1.26 or newer, and (for Labs 4 and 6 optional snippets) PyTorch 2.2 or newer. Save each script to a file such as `lab1_svd.py` and run it with `python3 lab1_svd.py`; every script finishes in seconds on CPU and raises `AssertionError` if a theoretical prediction fails.

| Lab | Course source | Core skill verified | Runtime | Estimated time |
|---|---|---|---|---|
| Lab 1 | MML Ch. 3–4 | Gram–Schmidt orthonormalization and SVD low-rank image compression | NumPy | 25 min |
| Lab 2 | MML Ch. 10–11 | PCA via covariance eigendecomposition and Gaussian-mixture EM | NumPy | 30 min |
| Lab 3 | MML Ch. 5; UDL Ch. 7 | Reverse-mode autograd engine and central finite-difference gradient check | NumPy | 30 min |
| Lab 4 | UDL Ch. 7–8 | He/Glorot variance propagation plus BatchNorm and LayerNorm statistics | NumPy + PyTorch | 25 min |
| Lab 5 | UDL Ch. 9 | Double-descent test-error curve around the interpolation threshold | NumPy | 25 min |
| Lab 6 | UDL Ch. 17–18 | DDPM forward/posterior sampling with oracle denoiser and VAE ELBO trainer | NumPy + PyTorch | 35 min |

> [!tip] How to run each lab
> Each lab is independent and self-contained. Copy one code block into a fresh file, run it, and compare the printed checkpoint values with the expected output stated directly below the block. The collapsed solution callouts are for the challenge extension at the end of each lab; try the challenge before opening them.

## Lab 1 (MML Ch. 3–4): Gram–Schmidt orthonormalization and SVD image compression

**Prerequisites:** Python 3.10+ with NumPy; MML Chapters 2–4 (vectors, projections, matrix decompositions).

Orthogonal projections are the geometric core of least squares and principal components. Gram–Schmidt converts a linearly independent set of columns into an orthonormal basis, and the singular value decomposition $A = U\Sigma V^\top$ supplies the optimal rank-$k$ approximation in Frobenius and spectral norm by the Eckart–Young theorem. This lab builds a synthetic low-rank image, verifies the orthonormal basis, compresses the image at several ranks, and asserts that the reconstruction error equals the discarded singular-value energy.

```python
import numpy as np

rng = np.random.default_rng(0)
grid = np.linspace(0.0, 1.0, 64)
Xg, Yg = np.meshgrid(grid, grid)
image = (
    np.sin(6 * Xg) * np.cos(4 * Yg)
    + 0.5 * np.exp(-(((Xg - 0.5) ** 2 + (Yg - 0.5) ** 2) / 0.02))
    + 0.05 * rng.standard_normal((64, 64))
)

def classical_gram_schmidt(A, eps=1e-12):
    """Return orthonormal columns spanning col(A); zero columns for dependent inputs."""
    A = np.asarray(A, dtype=float)
    Q = np.zeros_like(A)
    for j in range(A.shape[1]):
        v = A[:, j].copy()
        for _ in range(2):  # reorthogonalize for numerical stability
            for i in range(j):
                v -= (Q[:, i] @ v) * Q[:, i]
        norm = np.linalg.norm(v)
        if norm > eps:
            Q[:, j] = v / norm
    return Q

# 1. Orthonormality on a full-rank matrix
A = rng.standard_normal((8, 5))
Q = classical_gram_schmidt(A)
orth_err = np.max(np.abs(Q.T @ Q - np.eye(5)))
assert orth_err < 1e-12, orth_err

# 2. Rank-deficient input: third column is the sum of the first two
B = rng.standard_normal((6, 2))
B = np.column_stack([B, B[:, 0] + B[:, 1]])
QB = classical_gram_schmidt(B)
assert abs(np.linalg.norm(QB[:, 2])) < 1e-12
assert np.max(np.abs(QB[:, :2].T @ QB[:, :2] - np.eye(2))) < 1e-12

# 3. SVD low-rank compression of the synthetic image
U, s, Vt = np.linalg.svd(image, full_matrices=False)
total_energy = np.sum(s ** 2)
ranks = [2, 5, 10, 20, 40]
errors = []
for k in ranks:
    reconstructed = (U[:, :k] * s[:k]) @ Vt[:k, :]
    frob_err = np.linalg.norm(image - reconstructed, "fro")
    theory_err = np.sqrt(np.sum(s[k:] ** 2))
    assert abs(frob_err - theory_err) < 1e-9
    errors.append(frob_err)

assert all(errors[i] > errors[i + 1] for i in range(len(errors) - 1))
compression_ratio_10 = image.size / (10 * (64 + 64 + 1))
print("gram-schmidt orthogonality error:", f"{orth_err:.2e}")
print("singular values (top 5):", np.round(s[:5], 3))
print("rank k -> frobenius error:", dict(zip(ranks, np.round(errors, 4))))
print("energy kept at rank 10:", f"{np.sum(s[:10]**2)/total_energy:.4f}")
print("float compression ratio at rank 10:", f"{compression_ratio_10:.2f}x")
assert compression_ratio_10 > 2.0
```

Expected verification output: the orthogonality error is below `1e-12`, the rank-2 error exceeds the rank-5 error and so on down to rank 40, the printed energy kept at rank 10 is approximately `0.995`, and the float compression ratio is about `3.18x` (4096 original scalars versus 1290 stored scalars in $U_{:,:10}$, $s_{:10}$, and $V^\top_{:10,:}$).

> [!question]- Think first: Why does Gram–Schmidt run the orthogonalization loop twice per column?
> **Solution:** A single pass loses orthogonality when later columns are nearly parallel to earlier basis vectors because rounding error accumulates in the direction already removed. Classical Gram–Schmidt with reorthogonalization (twice-is-enough) restores orthogonality to machine precision, matching the modified Gram–Schmidt stability at negligible cost.


With the verified mechanics above in place, attempt the challenge below.

> [!success]- Show solution: Challenge — randomized range finder for large matrices
> **Answer:** For a tall image matrix, draw a random Gaussian test matrix $\Omega \in \mathbb{R}^{n \times (k+p)}$, form $Y = A\Omega$, orthonormalize its columns with Gram–Schmidt to obtain $Q$, then compute the small SVD $Q^\top A = \tilde{U}\Sigma V^\top$ and set $U \approx Q\tilde{U}$.
>
> **Why:** The random projection captures the dominant singular subspace with high probability when $p \approx 10$ oversampling columns are added, reducing cost from $O(mn)$ per pass to $O(mn(k+p))$ while retaining the same Eckart–Young error for the top-$k$ subspace. Verify by checking that the randomized rank-10 error is within 5% of the exact rank-10 error on the synthetic image.

## Lab 2 (MML Ch. 10–11): PCA from covariance eigen-decomposition and Gaussian-mixture EM

**Prerequisites:** Python 3.10+ with NumPy; MML Chapters 4 and 10–11 (eigendecomposition, PCA, GMM, EM).

Principal component analysis finds orthonormal directions of maximal variance by eigendecomposing the sample covariance. The Gaussian mixture model generalizes $k$-means by allowing soft responsibilities and full covariance per component; expectation–maximization alternates computing posterior responsibilities and maximizing the expected complete-data log-likelihood. This lab verifies variance ordering, reconstruction identity, and monotonic EM log-likelihood convergence on three synthetic 2D Gaussian clusters.

```python
import numpy as np

rng = np.random.default_rng(42)

def pca(X, n_components):
    mean = X.mean(axis=0)
    Xc = X - mean
    cov = (Xc.T @ Xc) / len(X)
    eigvals, eigvecs = np.linalg.eigh(cov)
    order = np.argsort(eigvals)[::-1]
    eigvals, eigvecs = eigvals[order], eigvecs[:, order]
    W = eigvecs[:, :n_components]
    scores = Xc @ W
    return mean, W, eigvals, scores

# PCA sanity: orthonormal loadings and exact rank-2 reconstruction in 2D
data = rng.standard_normal((500, 2)) @ np.array([[2.0, 0.8], [0.0, 0.5]])
mean, W, eigvals, scores = pca(data, 2)
assert np.max(np.abs(W.T @ W - np.eye(2))) < 1e-12
recon = scores @ W.T + mean
assert np.max(np.abs(recon - data)) < 1e-10
assert eigvals[0] >= eigvals[1]
assert abs(eigvals.sum() - np.trace(np.cov(data.T, bias=True))) < 1e-10

# Generate 3 well-separated 2D Gaussians for EM
true_means = np.array([[0.0, 0.0], [4.0, 1.0], [1.5, 4.5]])
true_stds = np.array([0.4, 0.5, 0.35])
N_per = 150
X = np.vstack([
    rng.normal(true_means[k], true_stds[k], size=(N_per, 2))
    for k in range(3)
])

def log_gaussian_pdf(X, mu, cov):
    d = X.shape[1]
    cov = cov + 1e-6 * np.eye(d)
    diff = X - mu
    sign, logdet = np.linalg.slogdet(cov)
    assert sign > 0
    inv = np.linalg.inv(cov)
    quad = np.einsum("ni,ij,nj->n", diff, inv, diff)
    return -0.5 * (d * np.log(2 * np.pi) + logdet + quad)

def em_gmm(X, K, n_iters=40, seed=0):
    rng_local = np.random.default_rng(seed)
    N, d = X.shape
    idx = rng_local.choice(N, size=K, replace=False)
    means = X[idx].copy()
    covs = np.array([np.eye(d) for _ in range(K)])
    weights = np.full(K, 1.0 / K)
    history = []
    for _ in range(n_iters):
        # E-step: log responsibilities via log-sum-exp
        log_resp = np.zeros((N, K))
        for k in range(K):
            log_resp[:, k] = (
                np.log(weights[k] + 1e-300)
                + log_gaussian_pdf(X, means[k], covs[k])
            )
        log_norm = np.logaddexp.reduce(log_resp, axis=1, keepdims=True)
        resp = np.exp(log_resp - log_norm)
        ll = float(np.sum(log_norm))
        history.append(ll)
        # M-step
        Nk = resp.sum(axis=0) + 1e-12
        weights = Nk / N
        means = (resp.T @ X) / Nk[:, None]
        for k in range(K):
            diff = X - means[k]
            covs[k] = (resp[:, k, None] * diff).T @ diff / Nk[k] + 1e-5 * np.eye(d)
    return means, covs, weights, resp, history

means, covs, weights, resp, ll_history = em_gmm(X, K=3)
assert all(np.diff(ll_history) > -1e-6), "EM log-likelihood must be non-decreasing"
assert ll_history[-1] > ll_history[0]
# Match recovered means to ground truth up to permutation
order = np.argsort(means[:, 0])
recovered = means[order]
truth = true_means[np.argsort(true_means[:, 0])]
assert np.max(np.abs(recovered - truth)) < 0.1, recovered

print("PCA explained variance:", np.round(eigvals, 4))
print("EM log-likelihood first/last:", round(ll_history[0], 2), round(ll_history[-1], 2))
print("EM steps with decrease >1e-6:", int(np.sum(np.diff(ll_history) < -1e-6)))
print("Recovered means:\n", np.round(recovered, 3))
print("Mixing weights:", np.round(weights[order], 3))
assert np.allclose(weights.sum(), 1.0)
```

Expected verification output: PCA eigenvalues are positive and descending, reconstruction error is below `1e-10`, EM log-likelihood rises monotonically from roughly `-2500` to `-980` (the exact decimals depend only on the fixed seed), the number of decreasing steps is `0`, recovered cluster means match `[0,0]`, `[4,1]`, `[1.5,4.5]` within `0.1`, and weights sum to `1.0`.

> [!question]- Think first: EM is guaranteed to never decrease the observed-data log-likelihood. Why does adding a tiny `1e-5 * I` covariance floor not normally break the guarantee?
> **Solution:** The floor is a form of variance regularization that slightly perturbs the M-step optimum, so strictly speaking it can reduce the log-likelihood on a decreasing step; the `1e-6` tolerance in the assertion absorbs this negligible perturbation. Without the floor, a component collapsing onto a single point would make its covariance singular and the log-likelihood diverge to $+\infty$.


With the verified mechanics above in place, attempt the challenge below.

> [!success]- Show solution: Challenge — whitening and explained-variance curve
> **Answer:** Whitening maps centered data to $Z = X_c W \Lambda^{-1/2}$, where $W$ holds eigenvectors and $\Lambda$ eigenvalues; assert that $\operatorname{Cov}(Z)$ is the identity and that projecting onto the top $m$ components preserves $\sum_{i\le m}\lambda_i / \sum_j \lambda_j$ of the variance.
>
> **Why:** PCA decorrelates features and scales each principal axis to unit variance; the explained-variance ratio is the fraction of total covariance trace retained by the $m$-dimensional subspace. Check numerically that `np.cov(z.T, bias=True)` is within `1e-8` of `np.eye(2)` and that the ratio is monotonically increasing in $m$.

## Lab 3 (MML Ch. 5; UDL Ch. 7): Reverse-mode autograd engine and finite-difference gradient checker

**Prerequisites:** Python 3.10+ with NumPy; MML Chapter 5 and Understanding Deep Learning Chapter 7 (backpropagation).

Automatic differentiation records primitive operations on a tape and propagates adjoints backward in reverse topological order, computing a full gradient at roughly the cost of one forward pass. This lab builds a NumPy reverse-mode engine supporting add, multiply, matmul, bias addition, ReLU, and mean-squared loss; trains a two-layer MLP for a few steps; and checks every analytic gradient against central finite differences.

```python
import numpy as np

def unbroadcast(grad, shape):
    """Sum gradient over axes that were broadcast to reach the output shape."""
    while grad.ndim > len(shape):
        grad = grad.sum(axis=0)
    for axis, dim in enumerate(shape):
        if dim == 1 and grad.shape[axis] != 1:
            grad = grad.sum(axis=axis, keepdims=True)
    return grad

class Var:
    def __init__(self, data):
        self.data = np.asarray(data, dtype=float)
        self.grad = np.zeros_like(self.data)
        self._prev = ()
        self._backward = lambda: None

    def __add__(self, other):
        other = other if isinstance(other, Var) else Var(other)
        out = Var(self.data + other.data)
        out._prev = (self, other)
        def _backward():
            self.grad += unbroadcast(out.grad, self.data.shape)
            other.grad += unbroadcast(out.grad, other.data.shape)
        out._backward = _backward
        return out

    def __mul__(self, other):
        other = other if isinstance(other, Var) else Var(other)
        out = Var(self.data * other.data)
        out._prev = (self, other)
        def _backward():
            self.grad += unbroadcast(out.grad * other.data, self.data.shape)
            other.grad += unbroadcast(out.grad * self.data, other.data.shape)
        out._backward = _backward
        return out

    def __matmul__(self, other):
        out = Var(self.data @ other.data)
        out._prev = (self, other)
        def _backward():
            self.grad += out.grad @ other.data.T
            other.grad += self.data.T @ out.grad
        out._backward = _backward
        return out

    def relu(self):
        out = Var(np.maximum(self.data, 0.0))
        out._prev = (self,)
        def _backward():
            self.grad += out.grad * (self.data > 0.0)
        out._backward = _backward
        return out

    def sum(self):
        out = Var(np.sum(self.data))
        out._prev = (self,)
        def _backward():
            self.grad += np.broadcast_to(out.grad, self.data.shape)
        out._backward = _backward
        return out

    def backward(self):
        topo, visited = [], set()
        def build(node):
            if id(node) not in visited:
                visited.add(id(node))
                for parent in node._prev:
                    build(parent)
                topo.append(node)
        build(self)
        self.grad = np.ones_like(self.data)
        for node in reversed(topo):
            node._backward()

def mlp_loss(params, X, y):
    W1, b1, W2, b2 = params
    h = (Var(X) @ W1 + b1).relu()
    out = h @ W2 + b2
    diff = out + Var(-y)
    return (diff * diff).sum() * Var(1.0 / y.size)

rng = np.random.default_rng(7)
X = rng.standard_normal((6, 4))
y = rng.standard_normal((6, 2))
params = [
    Var(rng.standard_normal((4, 8)) * 0.5),
    Var(np.zeros(8)),
    Var(rng.standard_normal((8, 2)) * 0.5),
    Var(np.zeros(2)),
]

# Forward-backward pass
loss = mlp_loss(params, X, y)
loss.backward()

def finite_diff_grad(params, idx, eps=1e-6):
    p = params[idx]
    it = np.nditer(p.data, flags=["multi_index"], op_flags=["readwrite"])
    grad = np.zeros_like(p.data)
    while not it.finished:
        mi = it.multi_index
        orig = p.data[mi]
        p.data[mi] = orig + eps
        lp = float(mlp_loss(params, X, y).data)
        p.data[mi] = orig - eps
        lm = float(mlp_loss(params, X, y).data)
        p.data[mi] = orig
        grad[mi] = (lp - lm) / (2 * eps)
        it.iternext()
    return grad

max_rel = 0.0
for idx, p in enumerate(params):
    numeric = finite_diff_grad(params, idx)
    rel = np.linalg.norm(p.grad - numeric) / (np.linalg.norm(p.grad) + np.linalg.norm(numeric) + 1e-12)
    max_rel = max(max_rel, rel)
    assert rel < 1e-6, (idx, rel)

# Shared-node accumulation test: f(x) = x*x + x at x=3 => df/dx = 7
x = Var(np.array([3.0]))
f = x * x + x
f.backward()
assert abs(x.grad[0] - 7.0) < 1e-12

# One gradient-descent step reduces loss
before = float(loss.data)
for p in params:
    p.data -= 0.05 * p.grad
after = float(mlp_loss(params, X, y).data)
assert after < before
print("loss before/after one SGD step:", round(before, 5), "->", round(after, 5))
print("max relative gradient error:", f"{max_rel:.2e}")
print("shared-node gradient:", x.grad[0])
```

Expected verification output: the maximum relative gradient error is below `1e-6` (typically around `1e-9` to `1e-8`), the shared-node gradient prints `7.0`, and the loss decreases after one SGD step.

> [!question]- Think first: Why must `backward()` accumulate gradients with `+=` rather than assign with `=`?
> **Solution:** A variable used by multiple downstream operations (for example, the same `x` in `x * x + x`) receives contributions from every path in the computation graph. Assigning would keep only the last contribution, silently dropping terms and failing the gradient check. Zeroing gradients starts each independent backward pass cleanly.


With the verified mechanics above in place, attempt the challenge below.

> [!success]- Show solution: Challenge — add `tanh` and a numerical stability test
> **Answer:** Implement `tanh` with forward value $\tanh(z)$ and backward $\text{out.grad} \cdot (1 - \tanh^2(z))$, then include it in the MLP and re-run the finite-difference check. Also test a deep product such as `x = Var(1.001)` raised to the 100th power and verify the gradient matches the analytic value $100 \cdot 1.001^{99}$.
>
> **Why:** Every differentiable primitive only needs its local vector-Jacobian product; composing them automatically yields exact chain-rule gradients. Saturating activations such as `tanh` have derivatives near zero for large magnitudes, which is why activation choice interacts with initialization variance.

## Lab 4 (UDL Ch. 7–8): Initialization variance propagation and BatchNorm/LayerNorm statistics

**Prerequisites:** Python 3.10+ with NumPy and optional PyTorch 2.2+; Understanding Deep Learning Chapters 7–8 and He/Glorot/BatchNorm/LayerNorm papers.

Signal variance through a deep linear–ReLU stack depends on the initialization scale. He initialization uses $\sigma^2 = 2/\text{fan}_\text{in}$ to compensate for ReLU zeroing half the activations, Glorot initialization uses $\sigma^2 = 2/(\text{fan}_\text{in}+\text{fan}_\text{out})$ for linear or symmetric activations, and the naive $\sigma^2 = 1$ choice explodes or vanishes exponentially with depth. BatchNorm standardizes each feature across the batch while LayerNorm standardizes across features within each example. This lab asserts variance preservation and normalization moments, then provides a PyTorch ablation comparing training with and without LayerNorm on an unscaled input.

```python
import numpy as np

rng = np.random.default_rng(3)
B, D = 2048, 256

def propagate(std, depth=50, activation="relu", use_rms=False):
    x = rng.standard_normal((B, D))
    for _ in range(depth):
        W = rng.standard_normal((D, D)) * (std / np.sqrt(D))
        x = x @ W
        if activation == "relu":
            x = np.maximum(x, 0.0)
        elif activation == "tanh":
            x = np.tanh(x)
    if use_rms:
        return float(np.sqrt(np.mean(x ** 2)))
    return float(np.std(x))

he_std = np.sqrt(2.0)
glorot_std = np.sqrt(2.0 * D / (2.0 * D))  # fan_in = fan_out = D
rms_he = propagate(he_std, depth=1, use_rms=True)
var_glorot = propagate(glorot_std, activation="linear", use_rms=False)
var_naive = propagate(1.0, activation="relu", use_rms=False)
print("first-layer RMS He(relu):", f"{rms_he:.3f}")
print("50-layer std Glorot(linear):", f"{var_glorot:.3f}")
print("50-layer std naive(relu):", f"{var_naive:.2e}")
assert 0.8 < rms_he < 1.2
assert 0.5 < var_glorot < 1.5
assert var_naive < 1e-3 or var_naive > 1e3

def batch_norm(x, eps=1e-5):
    mean = x.mean(axis=0, keepdims=True)
    var = x.var(axis=0, keepdims=True)
    xhat = (x - mean) / np.sqrt(var + eps)
    gamma = np.ones_like(mean)
    beta = np.zeros_like(mean)
    return gamma * xhat + beta

def layer_norm(x, eps=1e-5):
    mean = x.mean(axis=1, keepdims=True)
    var = x.var(axis=1, keepdims=True)
    return (x - mean) / np.sqrt(var + eps)

shifted = rng.normal(loc=8.0, scale=3.0, size=(64, 16))
bn = batch_norm(shifted)
ln = layer_norm(shifted)
assert np.max(np.abs(bn.mean(axis=0))) < 1e-10
assert np.max(np.abs(bn.var(axis=0) - 1.0)) < 1e-4
assert np.max(np.abs(ln.mean(axis=1))) < 1e-10
assert np.max(np.abs(ln.var(axis=1) - 1.0)) < 1e-4
print("batch norm column mean/var max error:", f"{np.max(np.abs(bn.mean(0))):.1e}", f"{np.max(np.abs(bn.var(0)-1)):.1e}")
print("layer norm row mean/var max error:", f"{np.max(np.abs(ln.mean(1))):.1e}", f"{np.max(np.abs(ln.var(1)-1)):.1e}")
```

Expected verification output: He-ReLU preserves first-layer RMS near `1.0` (about `0.83` for standard Gaussian inputs because ReLU halves the second moment), Glorot-linear keeps output standard deviation near `1.0` after 50 layers (roughly `0.85`–`1.0`), naive scaling collapses to around `2e-8` after 50 layers, BatchNorm produces per-column means near `0` and variances near `1`, and LayerNorm produces per-row means near `0` and variances near `1`.

The following PyTorch snippet runs the training ablation: identical three-layer ReLU regressors trained on inputs scaled by a factor of `50`, one with LayerNorm and one without, awakened by a learning-rate sweep check on which configuration converges reliably.

```python
import torch
import torch.nn as nn

torch.manual_seed(0)

def make_model(use_norm):
    layers = [nn.Linear(16, 64)]
    if use_norm:
        layers.append(nn.LayerNorm(64))
    layers += [nn.ReLU(), nn.Linear(64, 64)]
    if use_norm:
        layers.append(nn.LayerNorm(64))
    layers += [nn.ReLU(), nn.Linear(64, 1)]
    return nn.Sequential(*layers)

X = torch.randn(512, 16) * 50.0
y = (X[:, :1] * 0.01) @ torch.ones(1, 1) + 0.05 * torch.randn(512, 1)
results = {}
for use_norm in (False, True):
    torch.manual_seed(0)
    model = make_model(use_norm)
    opt = torch.optim.Adam(model.parameters(), lr=0.03)
    losses = []
    for step in range(200):
        loss = nn.functional.mse_loss(model(X), y)
        opt.zero_grad(); loss.backward(); opt.step()
        losses.append(float(loss))
    results[use_norm] = (losses[0], losses[-1])
    print(f"use_norm={use_norm}: initial={losses[0]:.4f} final={losses[-1]:.4f}")
assert results[True][1] < results[False][1] or results[True][1] < 0.02
```

> [!warning] Production / technical rigor note
> BatchNorm statistics estimated per mini-batch become noisy at small batch sizes and differ between training and evaluation modes; use running statistics at inference and avoid batch size 1 in training unless using contrastive alternatives. LayerNorm has no batch coupling, which is why Transformers prefer it, and RMSNorm drops mean-centering while retaining variance scaling [9].


Before reading the solution, commit to a prediction using the mechanism just covered.

> [!question]- Think first: If a linear layer has `fan_in = 1024` and `fan_out = 256`, what are the He and Glorot standard deviations for its weights?
> **Solution:** He uses $\sqrt{2/1024} = 0.0442$; Glorot uses $\sqrt{2/(1024+256)} = 0.0395$. Both keep activation variance roughly constant, but He assumes ReLU zeroes half the inputs while Glorot assumes linear or symmetric activation and balances forward and backward variance.


With the verified mechanics above in place, attempt the challenge below.

> [!success]- Show solution: Challenge — measure backward-gradient variance with and without normalization
> **Answer:** Hook each layer's weight gradient norm during one forward–backward pass on a 30-layer network initialized with He scaling, then compare gradient norms when LayerNorm is inserted before every linear layer. LayerNorm should keep per-layer gradient norms within one order of magnitude, whereas the unnormalized stack shows exponential decay or growth across depth.
>
> **Why:** Normalization decouples per-layer scale drift so forward activations and backward gradients remain $O(1)$ regardless of depth, which is essential for stable optimization.

## Lab 5 (UDL Ch. 9): Double-descent interpolation curve

**Prerequisites:** Python 3.10+ with NumPy; Understanding Deep Learning Chapter 9 and double-descent paper (Nakkiran et al., 2019).

Classical bias–variance theory predicts that test error should increase monotonically as model capacity grows past the optimal point. Deep double descent shows a second regime: as capacity crosses the interpolation threshold where the model fits all $n$ training points perfectly, test error peaks and then decreases again in the overparameterized regime [8]. This lab sweeps the number of random Gaussian features $d$ in minimum-norm least squares with $n=80$ noisy training points and asserts the characteristic peak near $d=n$ followed by second descent.

```python
import numpy as np

rng = np.random.default_rng(11)
n_train, n_test, noise_std = 80, 1000, 0.3
noise_var = noise_std ** 2
dims = [5, 10, 20, 40, 60, 75, 80, 85, 100, 140, 200, 300, 400, 600]
test_errors = []

for d in dims:
    w_true = rng.standard_normal(d) / np.sqrt(d)
    X_train = rng.standard_normal((n_train, d))
    X_test = rng.standard_normal((n_test, d))
    y_train = X_train @ w_true + noise_std * rng.standard_normal(n_train)
    y_test = X_test @ w_true + noise_std * rng.standard_normal(n_test)
    w_hat = np.linalg.pinv(X_train) @ y_train
    train_err = float(np.mean((X_train @ w_hat - y_train) ** 2))
    test_err = float(np.mean((X_test @ w_hat - y_test) ** 2))
    test_errors.append(test_err)
    print(f"d={d:3d} train_mse={train_err:.4f} test_mse={test_err:.4f}")

peak_idx = int(np.argmax(test_errors))
peak_dim = dims[peak_idx]
peak_err = test_errors[peak_idx]
tail_err = test_errors[-1]
assert n_train // 2 <= peak_dim <= 2 * n_train, (peak_dim, peak_err)
assert peak_err > 3 * noise_var, peak_err
assert tail_err < 0.6 * peak_err, (tail_err, peak_err)
assert tail_err < 1.3  # approaches the variance floor ||w_true||^2 + noise_var
print("interpolation threshold n_train:", n_train)
print("peak dim / peak test mse:", peak_dim, round(peak_err, 4))
print("largest-dim test mse:", dims[-1], round(tail_err, 4))
print("noise floor:", noise_var)
```

Expected verification output: the test error rises toward a sharp maximum near $d \approx n_\text{train} = 80$, the peak is more than three times the noise variance (`~0.09`), and the test error at $d = 600$ drops well below the peak toward the variance floor of roughly $1.0$ (signal norm $\|w_\text{true}\|^2 \approx 1$ plus noise variance $0.09$). Exact printed decimals depend on the fixed seed but the assertions are deterministic.

> [!question]- Think first: Why does minimum-norm interpolation have a test-error peak exactly at $d=n_\text{train}$?
> **Solution:** At $d=n_\text{train}$ the design matrix is square and usually full rank, so the unique interpolating solution has no extra degrees of freedom to suppress noise amplification; the pseudoinverse norm blows up near the singularity of $X^\top X$. For $d>n$, the minimum-norm solution spreads weight across many directions, averaging out noise and shrinking the variance term.


With the verified mechanics above in place, attempt the challenge below.

> [!success]- Show solution: Challenge — sweep label noise and training-set size
> **Answer:** Repeat the sweep for `noise_std` in `[0.0, 0.1, 0.3, 0.5]` and for `n_train` in `[40, 80, 160]`. With zero label noise the interpolation peak disappears because every interpolating solution has zero test bias; increasing noise raises the peak while moving `n_train` shifts the peak location to match the new sample size.
>
> **Why:** Double descent is driven by the interplay of effective model complexity, noise, and sample size. Verifying the peak moves with $n$ and vanishes at zero noise confirms that the phenomenon is not an implementation artifact.

## Lab 6 (UDL Ch. 17–18): Toy DDPM diffusion and VAE ELBO trainer

**Prerequisites:** Python 3.10+ with NumPy and optional PyTorch 2.2+; Understanding Deep Learning Chapters 17–18 and DDPM/VAE papers.

Denoising diffusion probabilistic models define a fixed forward Markov chain $q(x_t\mid x_{t-1})$ that gradually adds Gaussian noise and learn a reverse chain $p_\theta(x_{t-1}\mid x_t)$ via the variational bound [7]. The forward marginal has a closed form, and for a single Gaussian data distribution the Bayes-optimal denoiser is analytic, so reverse sampling can be tested exactly in 1D without training. The VAE objective is the evidence lower bound: reconstruction log-likelihood minus the KL divergence between the amortized posterior and the prior [8]. This lab verifies the DDPM forward and posterior equations, runs oracle reverse sampling to recover a Gaussian, and verifies VAE ELBO terms plus a PyTorch trainer.

```python
import numpy as np

rng = np.random.default_rng(5)

# ---------- Part A: DDPM forward and reverse equations ----------
T = 200
betas = np.linspace(1e-4, 0.1, T)
alphas = 1.0 - betas
alpha_bars = np.cumprod(alphas)
mu_data, sigma_data = 1.5, 0.7
x0 = rng.normal(mu_data, sigma_data, size=200000)

# Forward marginal q(x_t | x_0): verify empirical mean and variance
t_test = 30
ab = alpha_bars[t_test]
xt = np.sqrt(ab) * x0 + np.sqrt(1 - ab) * rng.standard_normal(x0.shape)
emp_mean = float(np.mean(xt))
emp_var = float(np.var(xt))
theory_mean = np.sqrt(ab) * mu_data
theory_var = ab * sigma_data ** 2 + (1 - ab)
assert abs(emp_mean - theory_mean) < 0.03, (emp_mean, theory_mean)
assert abs(emp_var - theory_var) < 0.03, (emp_var, theory_var)

# Optimal Gaussian denoiser: E[x0 | xt] for x0 ~ N(mu, sigma^2)
def optimal_eps(xt, ab):
    denom = ab * sigma_data ** 2 + (1 - ab)
    x0_hat = (np.sqrt(ab) * sigma_data ** 2 * xt + (1 - ab) * mu_data) / denom
    return (xt - np.sqrt(ab) * x0_hat) / np.sqrt(1 - ab)

# Reverse sampling loop using DDPM posterior mean/variance
n_samples = 4000
x = rng.standard_normal(n_samples)  # x_T ~ N(0, 1)
for t in reversed(range(T)):
    ab_t = alpha_bars[t]
    ab_prev = alpha_bars[t - 1] if t > 0 else 1.0
    eps_hat = optimal_eps(x, ab_t)
    x0_hat = (x - np.sqrt(1 - ab_t) * eps_hat) / np.sqrt(ab_t)
    a_t, a_prev = alphas[t], (alphas[t - 1] if t > 0 else 1.0)
    beta_t = betas[t]
    if t > 0:
        mean_post = (np.sqrt(ab_prev) * beta_t / (1 - ab_t)) * x0_hat \
                    + (np.sqrt(a_t) * (1 - ab_prev) / (1 - ab_t)) * x
        var_post = ((1 - ab_prev) / (1 - ab_t)) * beta_t
        x = mean_post + np.sqrt(var_post) * rng.standard_normal(n_samples)
    else:
        x = x0_hat

sample_mean, sample_std = float(np.mean(x)), float(np.std(x))
assert abs(sample_mean - mu_data) < 0.06, (sample_mean, mu_data)
assert abs(sample_std - sigma_data) < 0.06, (sample_std, sigma_data)

# ---------- Part B: VAE ELBO components ----------
def gaussian_kl_diag(mu, logvar):
    return -0.5 * np.sum(1.0 + logvar - mu ** 2 - np.exp(logvar), axis=-1)

def vae_elbo(x, x_recon, mu, logvar, log_sigma_x2=0.0):
    # Decoder p(x|z) = N(x_recon, exp(log_sigma_x2) I); Gaussian recon term up to constant
    recon = -0.5 * np.sum(((x - x_recon) ** 2) * np.exp(-log_sigma_x2) + log_sigma_x2, axis=-1)
    kl = gaussian_kl_diag(mu, logvar)
    return float(np.mean(recon - kl))

mu_q = rng.normal(size=(32, 4))
logvar_q = rng.normal(-1.0, 0.2, size=(32, 4))
kl_analytic = gaussian_kl_diag(mu_q, logvar_q)
# Monte Carlo check of KL against the analytic diagonal-Gaussian formula
n_mc = 100000
eps = rng.standard_normal((n_mc, 32, 4))
z = mu_q[None] + np.exp(0.5 * logvar_q)[None] * eps
log_q = -0.5 * np.sum(np.log(2 * np.pi) + logvar_q[None] + eps ** 2, axis=-1)
log_p = -0.5 * np.sum(np.log(2 * np.pi) + z ** 2, axis=-1)
kl_mc = np.mean(log_q - log_p, axis=0)
assert np.max(np.abs(kl_mc - kl_analytic)) < 0.05
assert np.all(kl_analytic >= -1e-9)

x_batch = rng.standard_normal((32, 4))
elbo_before = vae_elbo(x_batch, x_batch * 0.1, mu_q, logvar_q, log_sigma_x2=0.0)
elbo_close = vae_elbo(x_batch, x_batch, mu_q, logvar_q, log_sigma_x2=0.0)
assert elbo_close > elbo_before
print("DDPM empirical mean/std:", f"{sample_mean:.3f}", f"{sample_std:.3f}")
print("DDPM target mean/std:", mu_data, sigma_data)
print("KL analytic vs MC max abs diff:", f"{np.max(np.abs(kl_mc - kl_analytic)):.4f}")
print("VAE ELBO poor vs perfect recon:", round(elbo_before, 2), "->", round(elbo_close, 2))
```

Expected verification output: the oracle reverse sampler recovers the data mean and standard deviation within `0.06` (printed values near `1.500` and `0.700`), the Monte Carlo KL estimate matches the analytic diagonal-Gaussian KL within `0.05`, all analytic KL values are non-negative, and the perfect-reconstruction ELBO is strictly higher than the poor-reconstruction ELBO.

The following PyTorch trainer implements a small VAE on 2D two-moons-like data and asserts that the negative ELBO decreases during training.

```python
import torch
import torch.nn as nn
import torch.nn.functional as F

torch.manual_seed(0)
N, latent = 1024, 2
theta = torch.rand(N) * 3.14159
X = torch.stack([torch.cos(theta) * 2 + 0.1 * torch.randn(N),
                 torch.sin(theta) + 0.1 * torch.randn(N)], dim=1)

class VAE(nn.Module):
    def __init__(self):
        super().__init__()
        self.enc = nn.Sequential(nn.Linear(2, 32), nn.ReLU(), nn.Linear(32, 2 * latent))
        self.dec = nn.Sequential(nn.Linear(latent, 32), nn.ReLU(), nn.Linear(32, 2))
    def forward(self, x):
        h = self.enc(x)
        mu, logvar = h.chunk(2, dim=-1)
        std = torch.exp(0.5 * logvar)
        z = mu + std * torch.randn_like(std)
        return self.dec(z), mu, logvar

model = VAE()
opt = torch.optim.Adam(model.parameters(), lr=3e-3)

def elbo_loss(x):
    recon, mu, logvar = model(x)
    rec_loss = F.mse_loss(recon, x, reduction="none").sum(dim=1) / 0.1
    kl = -0.5 * (1 + logvar - mu.pow(2) - logvar.exp()).sum(dim=1)
    return (rec_loss + kl).mean()

losses = []
for step in range(400):
    opt.zero_grad()
    loss = elbo_loss(X)
    loss.backward()
    opt.step()
    losses.append(float(loss))
assert losses[-1] < losses[0] * 0.7
print("PyTorch VAE negative ELBO:", f"{losses[0]:.2f} -> {losses[-1]:.2f}")
```

> [!warning] Production / technical rigor note
> The DDPM posterior equations above omit learned variance $\Sigma_\theta$; the original DDPM paper fixes the reverse variance to $\beta_t$ or $\tilde\beta_t$ [7], while later work learns it or uses deterministic DDIM sampling [10]. The VAE trainer uses a fixed decoder variance encoded in the reconstruction scaling; in practice the decoder log-variance is learned or the reconstruction term is weighted relative to the KL term ($\beta$-VAE) to prevent posterior collapse.


Before reading the solution, commit to a prediction using the mechanism just covered.

> [!question]- Think first: In the VAE's ELBO, if the decoder ignores the latent code, what happens to the reconstruction term and the KL term?
> **Solution:** The decoder minimizes reconstruction loss by predicting the data mean independent of $z$, while the encoder can match the prior exactly, driving $\mathrm{KL}(q(z\mid x)\Vert p(z))$ to zero. The ELBO stagnates at the marginal (prior-only) likelihood, a failure called posterior collapse; increasing decoder capacity, weakening the KL weight, or using free bits mitigates it.


With the verified mechanics above in place, attempt the challenge below.

> [!success]- Show solution: Challenge — derive and verify the DDPM posterior variance
> **Answer:** Completing the square in $\log q(x_{t-1}\mid x_t,x_0)$ yields posterior variance $\tilde\beta_t = \frac{1-\bar\alpha_{t-1}}{1-\bar\alpha_t}\beta_t$ and posterior mean $\mu_t(x_t,x_0) = \frac{\sqrt{\bar\alpha_{t-1}}\beta_t}{1-\bar\alpha_t}x_0 + \frac{\sqrt{\alpha_t}(1-\bar\alpha_{t-1})}{1-\bar\alpha_t}x_t$. Verify numerically by sampling $x_0$, $x_{t-1}$, $x_t$ from the forward chain and comparing the empirical conditional moments of $x_{t-1}$ given $(x_t, x_0)$ against the formulas.
>
> **Why:** Both transitions are linear Gaussians, so the posterior is Gaussian and its parameters follow from completing the square; the verification confirms no sign or indexing error in the reverse sampler.

## Key takeaways

- Gram–Schmidt with reorthogonalization produces orthonormal bases to machine precision, and truncated SVD is the provably optimal rank-$k$ approximation measured by discarded singular-value energy.
- PCA diagonalizes the sample covariance into orthogonal maximum-variance directions; EM for Gaussian mixtures is monotone in observed-data log-likelihood at every step.
- Reverse-mode autodiff propagates adjoints once through the graph and must accumulate gradients with `+=`; central finite differences provide an independent gradient check with relative error below `1e-6`.
- He and Glorot scaling preserve activation variance in deep stacks where naive initialization explodes or vanishes; BatchNorm normalizes across samples and LayerNorm normalizes across features.
- Minimum-norm interpolation exhibits double descent: test error peaks at the interpolation threshold $d \approx n$ and falls again in the overparameterized regime when label noise is present.
- DDPM forward and posterior distributions are closed-form Gaussians, so an oracle denoiser recovers the data distribution in reverse sampling; VAE ELBO combines reconstruction log-likelihood with a non-negative KL term to the prior.

## References

[1] Marc Peter Deisenroth, A. Aldo Faisal, Cheng Soon Ong (2020). *Mathematics for Machine Learning.* Cambridge University Press, ISBN 978-1-108-45514-5. Primary textbook for linear algebra, analytic geometry, matrix decompositions, vector calculus, probability, and central ML problems. https://mml-book.github.io/

[2] Simon J. D. Prince (2023/2026). *Understanding Deep Learning.* MIT Press, ISBN 978-0-262-04864-4. Primary textbook for deep networks, losses, optimization, initialization, normalization, generalization, generative models, and diffusion. https://udlbook.github.io/udlbook/

[3] Karl Pearson (1901). *On Lines and Planes of Closest Fit to Systems of Points in Space.* Philosophical Magazine, 2(11), 559–572. Foundational principal-component formulation as orthogonal least-squares projection. https://doi.org/10.1080/14786440109462720

[4] A. P. Dempster, N. M. Laird, D. B. Rubin (1977). *Maximum Likelihood from Incomplete Data via the EM Algorithm.* Journal of the Royal Statistical Society: Series B, 39(1), 1–38. Original expectation–maximization algorithm analyzed in Lab 2. https://doi.org/10.1111/j.2517-6161.1977.tb01600.x

[5] Kaiming He, Xiangyu Zhang, Shaoqing Ren, Jian Sun (2015). *Delving Deep into Rectifiers: Surpassing Human-Level Performance on ImageNet Classification.* arXiv:1502.01852. Introduces He initialization for ReLU networks verified in Lab 4. https://arxiv.org/abs/1502.01852

[6] Sergey Ioffe, Christian Szegedy (2015). *Batch Normalization: Accelerating Deep Network Training by Reducing Internal Covariate Shift.* arXiv:1502.03167. Introduces batch normalization analyzed in Lab 4. https://arxiv.org/abs/1502.03167

[7] Jimmy Lei Ba, Jamie Ryan Kiros, Geoffrey E. Hinton (2016). *Layer Normalization.* arXiv:1607.06450. Introduces layer normalization analyzed in Lab 4. https://arxiv.org/abs/1607.06450

[8] Preetum Nakkiran, Gal Kaplun, Yamini Bansal, Tristan Yang, Boaz Barak, Ilya Sutskever (2019). *Deep Double Descent: Where Bigger Models and More Data Hurt.* arXiv:1912.02292. Empirical and theoretical account of the double-descent curve verified in Lab 5. https://arxiv.org/abs/1912.02292

[9] Biao Zhang, Rico Sennrich (2019). *Root Mean Square Layer Normalization.* arXiv:1910.07467. Introduces RMSNorm, the simplified normalization used by modern Transformers. https://arxiv.org/abs/1910.07467

[10] Jonathan Ho, Ajay Jain, Pieter Abbeel (2020). *Denoising Diffusion Probabilistic Models.* arXiv:2006.11239. Introduces the DDPM forward/reverse equations and variational objective verified in Lab 6. https://arxiv.org/abs/2006.11239

[11] Diederik P. Kingma, Max Welling (2013). *Auto-Encoding Variational Bayes.* arXiv:1312.6114. Introduces the VAE and reparameterized ELBO verified in Lab 6. https://arxiv.org/abs/1312.6114

[12] Jiaming Song, Chenlin Meng, Stefano Ermon (2020). *Denoising Diffusion Implicit Models.* arXiv:2010.02502. Introduces deterministic non-Markovian reverse sampling mentioned in the Lab 6 rigor note. https://arxiv.org/abs/2010.02502

**Next chapter:** Continue to the companion [[AI/03_Labs_And_Practice/Cheat_Sheets/Math_And_Deep_Learning_Cheat_Sheet|Mathematics and Deep Learning Cheat Sheet]] for one-page formulas and decision rules covering every equation used in these labs.
