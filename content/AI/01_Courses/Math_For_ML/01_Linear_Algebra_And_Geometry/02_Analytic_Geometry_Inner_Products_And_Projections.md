---
type: course
domain: AI
level: intermediate
status: consolidated
sources:
  - "Deisenroth, Faisal & Ong (2020), Mathematics for Machine Learning, Chapter 3 (Analytic Geometry), pp. 70–95"
  - "Vaswani et al. (2017), Attention Is All You Need, arXiv:1706.03762"
  - "Su et al. (2021), RoFormer: Enhanced Transformer with Rotary Position Embedding, arXiv:2104.09864"
  - "Malkov & Yashunin (2016), Efficient and robust approximate nearest neighbor search using Hierarchical Navigable Small World graphs, arXiv:1603.09320"
related:
  - "[[AI/00_MOCs/MOC_AI|AI Engineering MOC]]"
  - "[[AI/01_Courses/Math_For_ML/Math_For_ML|Mathematics for Machine Learning]]"
  - "[[AI/01_Courses/Math_For_ML/00_Study_Plan|00 — Study plan]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Mathematics_For_AI|Mathematics for AI]]"
tags:
  - ai
  - math
  - analytic-geometry
  - inner-products
  - projections
  - course
created: 2026-12-24
updated: 2026-12-24
---

# 02 — Analytic geometry: inner products and projections

> Up: [[AI/01_Courses/Math_For_ML/Math_For_ML|Mathematics for Machine Learning]] · Theme: [[AI/01_Courses/Math_For_ML/Math_For_ML|Theme 1 — Linear Algebra and Geometry]] · Prev: [[AI/01_Courses/Math_For_ML/01_Linear_Algebra_And_Geometry/01_Linear_Algebra_Vectors_And_Mappings|01 — Linear algebra: vectors, spaces, and mappings]] · Next: [[AI/01_Courses/Math_For_ML/01_Linear_Algebra_And_Geometry/03_Matrix_Decompositions_Eigen_SVD_And_Cholesky|03 — Matrix decompositions: eigen, SVD, and Cholesky]]

> [!abstract] Abstract
> Vector spaces become geometric once equipped with an inner product that induces norms, distances, and angles [1]. Deisenroth, Faisal & Ong formalize $\ell_1$, $\ell_2$, and $\ell_\infty$ norms, general symmetric positive definite inner products, the Cauchy-Schwarz inequality, orthogonality, orthonormal bases via Gram-Schmidt, and orthogonal projections onto lines and higher-dimensional subspaces [1]. These constructs are the direct mathematical support for scaled dot-product attention [2], cosine-based embedding retrieval [4], and rotary position embeddings built from block-diagonal 2D rotations [3]. This chapter covers Chapter 3 of the book with worked numerical examples, a NumPy verification script, and numerical warnings about Gram-Schmidt loss of orthogonality, covariance inverses, and rotation conventions.

**In one sentence:** An inner product gives a vector space its geometry—lengths, angles, distances, orthogonality, and orthogonal projections—and those operations are the engine behind similarity search, attention, and position rotations in modern AI.

**If you remember only one thing:** Orthogonal projection onto a subspace with matrix basis $B$ is $\pi_U(x) = B(B^\top B)^{-1}B^\top x$ (or $BB^\top x$ when $B$ has orthonormal columns), and the residual $x - \pi_U(x)$ is orthogonal to every vector in $U$.

> [!info] New to norms, inner products, and projections?
> Imagine shining a flashlight straight down onto a tabletop. A floating point (your vector) casts a shadow on the tabletop (the subspace); the shadow is the orthogonal projection. The distance from the point to the shadow is the shortest possible distance to the tabletop, so the residual is perpendicular to the table. The inner product is the tool that measures how much two directions point the same way, which is how you know the light hits the table at a right angle; changing the inner product is like bending the lens, which changes what "right angle" and "shortest shadow" mean.

## 1. Norms: measuring vector length

A norm assigns every vector a nonnegative length that respects scaling and the triangle inequality. Formally, a norm is absolutely homogeneous, subadditive, and positive definite [1]. In $\mathbb R^n$, three norms appear constantly in machine learning: the Manhattan ($\ell_1$) norm, the Euclidean ($\ell_2$) norm, and the maximum ($\ell_\infty$) norm.

> [!note] Formal definition — norm
> A norm on a vector space $\mathcal V$ is a function $\|\cdot\| : \mathcal V \to \mathbb R$ such that for all $x,y \in \mathcal V$ and $\lambda \in \mathbb R$:
>
> - **Absolute homogeneity:** $\|\lambda x\| = |\lambda|\,\|x\|$.
> - **Triangle inequality:** $\|x+y\| \le \|x\| + \|y\|$.
> - **Positive definiteness:** $\|x\| \ge 0$ and $\|x\| = 0 \iff x = 0$.

The three canonical norms are

$$
\|x\|_1 = \sum_{i=1}^n |x_i|, \qquad
\|x\|_2 = \sqrt{\sum_{i=1}^n x_i^2} = \sqrt{x^\top x}, \qquad
\|x\|_\infty = \max_{1 \le i \le n} |x_i|.
$$

| Symbol | Meaning |
| --- | --- |
| $x \in \mathbb R^n$ | input vector |
| $n$ | number of coordinates |
| $\|x\|_1$ | Manhattan norm, sum of absolute coordinates |
| $\|x\|_2$ | Euclidean norm, length from origin |
| $\|x\|_\infty$ | maximum absolute coordinate |

For $x = [3, -4]^\top$: $\|x\|_1 = 7$, $\|x\|_2 = 5$, and $\|x\|_\infty = 4$. The unit balls differ sharply: the $\ell_1$ ball is a diamond with corners on the axes, the $\ell_2$ ball is a circle, and the $\ell_\infty$ ball is an axis-aligned square. That geometry is why $\ell_1$ regularization promotes sparse parameters (their optimal solution sits at a diamond corner) while $\ell_2$ regularization shrinks weights smoothly toward the origin [1].

> [!question]- Think first: Does every norm come from an inner product through $\|x\| = \sqrt{\langle x,x\rangle}$?
> **Solution:** No. The $\ell_1$ norm is not induced by any inner product, which can be seen from the parallelogram law: an inner-product norm must satisfy $\|x+y\|^2 + \|x-y\|^2 = 2\|x\|^2 + 2\|y\|^2$, and $x=[1,0]^\top$, $y=[0,1]^\top$ gives $4+4=8 \neq 2+2=4$ for $\ell_1$. Only norms satisfying the parallelogram law arise from inner products.

## 2. Inner products and general geometries

The dot product $x^\top y = \sum_i x_i y_i$ is the default, but a general inner product is any symmetric, positive definite, bilinear map $\langle \cdot, \cdot \rangle : \mathcal V \times \mathcal V \to \mathbb R$ [1]. Bilinearity makes the form linear in each argument separately, symmetry makes $\langle x,y\rangle=\langle y,x\rangle$, and positive definiteness requires $\langle x,x\rangle > 0$ for every nonzero $x$.

> [!note] Formal definition — inner product
> An **inner product** on a real vector space $\mathcal V$ is a bilinear map $\langle \cdot,\cdot\rangle : \mathcal V \times \mathcal V \to \mathbb R$ that is symmetric and positive definite: $\langle x,y\rangle = \langle y,x\rangle$, $\langle x,x\rangle > 0$ for all $x \neq 0$, and $\langle 0,0\rangle = 0$. The pair $(\mathcal V, \langle\cdot,\cdot\rangle)$ is an inner product space.

When $\mathcal V = \mathbb R^n$, any inner product is uniquely determined in a chosen basis by a symmetric positive definite matrix $A$: $\langle x,y\rangle = x^\top A y$. Symmetry makes $A$ symmetric, and positive definiteness becomes $x^\top A x > 0$ for all $x \neq 0$ [1]. A matrix $A \in \mathbb R^{n\times n}$ is **symmetric positive definite (SPD)** if $A = A^\top$ and $x^\top A x > 0$ for all nonzero $x$; if the inequality is non-strict, it is symmetric positive semidefinite (PSD).

**Worked example — SPD versus indefinite.** Consider

$$
A_1 = \begin{bmatrix}9&6\\6&5\end{bmatrix}, \qquad A_2 = \begin{bmatrix}9&6\\6&3\end{bmatrix}.
$$

For $A_1$, the quadratic form factors as

$$
x^\top A_1 x = 9x_1^2 + 12x_1x_2 + 5x_2^2 = (3x_1 + 2x_2)^2 + x_2^2 > 0
$$

for every $x \neq 0$, so $A_1$ is SPD. For $A_2$,

$$
x^\top A_2 x = 9x_1^2 + 12x_1x_2 + 3x_2^2 = (3x_1 + 2x_2)^2 - x_2^2,
$$

which is negative at $x = [2,-3]^\top$: substituting gives $36 - 72 + 27 = -9 < 0$. Hence $A_2$ is symmetric but indefinite and does not define an inner product [1]. Completing squares or checking leading principal minors are both valid SPD tests; Section 4 of the decomposition chapter shows that positive eigenvalues are equivalent.

**Mahalanobis distance.** For an SPD covariance matrix $\Sigma$, the inner product $\langle x,y\rangle_\Sigma = x^\top \Sigma^{-1} y$ yields the **Mahalanobis distance**

$$
d_\Sigma(x,y) = \sqrt{(x-y)^\top \Sigma^{-1}(x-y)}.
$$

Unlike Euclidean distance, Mahalanobis distance divides by the variance along each direction and decorrelates features, so a displacement along a high-variance axis counts less than the same displacement along a low-variance axis. With diagonal $\Sigma = \operatorname{diag}(4,9)$, the point $[4,0]^\top$ has squared Mahalanobis distance $16/4 = 4$ (distance 2), while $[0,9]^\top$ has squared distance $81/9 = 9$ (distance 3), whereas both have Euclidean distance 4 and 9 respectively.

## 3. Lengths, distances, angles, and Cauchy-Schwarz

Every inner product induces a norm by $\|x\| = \sqrt{\langle x,x\rangle}$, and the induced norm automatically satisfies the **Cauchy-Schwarz inequality**

$$
|\langle x,y\rangle| \le \|x\|\,\|y\|, \qquad
\text{(with equality iff } x \text{ and } y \text{ are linearly dependent).}
$$

The distance between vectors is $d(x,y) = \|x-y\|$, which satisfies positive definiteness, symmetry, and the triangle inequality—the axioms of a metric [1]. Dividing the inner product by the two lengths yields the cosine of the angle $\omega \in [0,\pi]$ between nonzero vectors:

$$
\cos \omega = \frac{\langle x,y\rangle}{\|x\|\,\|y\|}.
$$

| Symbol | Meaning |
| --- | --- |
| $\langle x,y\rangle$ | inner product of $x$ and $y$ |
| $\|x\| = \sqrt{\langle x,x\rangle}$ | norm induced by the inner product |
| $d(x,y)=\|x-y\|$ | distance / metric |
| $\omega \in [0,\pi]$ | angle between nonzero vectors |
| $\cos\omega$ | cosine similarity when the dot product is used |

For $x=[1,1]^\top$ and $y=[1,2]^\top$ with the dot product, $x^\top y = 3$, $\|x\|=\sqrt2$, $\|y\|=\sqrt5$, so $\cos\omega = 3/\sqrt{10} \approx 0.9487$ and $\omega \approx 0.32$ rad $\approx 18.4^\circ$ [1]. Changing the inner product changes the angle: with $x=[1,1]^\top$, $y=[-1,1]^\top$ and the dot product the vectors are orthogonal ($\cos\omega=0$), but with $\langle x,y\rangle = x^\top\operatorname{diag}(2,1)y$ the same pair gives $\cos\omega = -1/3$ and $\omega \approx 109.5^\circ$ [1]. Geometry is not intrinsic to the coordinate list; it is supplied by the inner product.

> [!question]- Think first: An embedding pipeline normalizes each vector to unit $\ell_2$ length before computing dot products. What quantity is it computing, and why does the normalization matter?
> **Solution:** For unit vectors, $\|x\|=\|y\|=1$, so the dot product equals $\cos\omega$, the cosine similarity. Without normalization, dot products grow with vector magnitudes, so long or high-magnitude embeddings would look more similar simply because they are larger; normalizing makes the score bounded in $[-1,1]$ and depends only on orientation. This is the same reason scaled dot-product attention divides the raw dot products by $\sqrt{d_k}$ [2].

## 4. Orthogonality, orthogonal matrices, and rotations

Two vectors $x$ and $y$ are **orthogonal**, written $x \perp y$, iff $\langle x,y\rangle = 0$; they are **orthonormal** if additionally both have unit norm [1]. Under the dot product on $\mathbb R^n$, orthogonality is perpendicularity, and the zero vector is orthogonal to every vector.

A square matrix $Q \in \mathbb R^{n \times n}$ is **orthogonal** iff its columns are orthonormal, equivalently $Q^\top Q = Q Q^\top = I$, so $Q^{-1} = Q^\top$. Orthogonal transformations preserve Euclidean norms and angles:

$$
\|Qx\|^2 = x^\top Q^\top Q x = x^\top x = \|x\|^2, \qquad
(Qx)^\top(Qy) = x^\top y.
$$

Geometrically, orthogonal matrices are rotations and reflections. In two dimensions the rotation by angle $\theta$ is

$$
R(\theta) = \begin{bmatrix}\cos\theta & -\sin\theta\\ \sin\theta & \cos\theta\end{bmatrix}, \qquad
R(\theta)^\top R(\theta) = I,
$$

and $R(\theta_1)R(\theta_2) = R(\theta_1+\theta_2)$, so rotations compose by adding angles. A **Givens rotation** embeds such a $2\times 2$ block into an $n\times n$ identity, zeroing one chosen off-diagonal entry of a matrix at a time; sequences of Givens rotations realize QR factorizations and manipulate large matrices sparsely. Rotary Position Embedding (RoPE) applies the same idea to query and key vectors: for each 2D coordinate pair $(x_{2i}, x_{2i+1})$ it multiplies by a rotation $R(m\theta_i)$ whose angle depends on token position $m$, so the inner product $\langle R(m\theta)q, R(n\theta)k\rangle$ depends only on the relative offset $m-n$ [3]. This gives attention a relative-position inductive bias without learned positional tokens.

```mermaid
flowchart LR
    V["Input vector x"] --> P1["Project onto orthonormal basis q1..qk"]
    P1 --> S["Subspace coordinates: coefficients c_i = q_i^T x"]
    S --> R["Reconstruct projection pi_U(x) = sum c_i q_i"]
    V --> RES["Residual r = x - pi_U(x), orthogonal to U"]
    R --> SUM["x = pi_U(x) + r"]
    RES --> SUM
```

*Figure 1: Orthogonal decomposition of a vector $x$ into its projection onto a subspace $U$ plus a residual in the orthogonal complement $U^\perp$ [1].*

## 5. Orthonormal bases and Gram-Schmidt

An **orthonormal basis (ONB)** of an $n$-dimensional space is a basis $\{b_1,\dots,b_n\}$ with $\langle b_i,b_j\rangle = 0$ for $i\neq j$ and $\langle b_i,b_i\rangle = 1$. In an ONB, coordinates are just inner products: if $x = \sum_i c_i b_i$, then $c_i = \langle x,b_i\rangle$.

The **Gram-Schmidt process** converts any basis $(\tilde b_1,\dots,\tilde b_n)$ into an ONB iteratively [1]. At step $k$, subtract from $\tilde b_k$ its projection onto all previously constructed orthonormal vectors, then normalize:

$$
u_k = \tilde b_k - \sum_{i=1}^{k-1} \langle \tilde b_k, b_i\rangle\, b_i, \qquad
b_k = \frac{u_k}{\|u_k\|}, \qquad k=1,\dots,n.
$$

**Worked example.** With $\tilde b_1 = [1,1]^\top$ and $\tilde b_2 = [1,2]^\top$:

1. $b_1 = \tilde b_1 / \|\tilde b_1\| = [1,1]^\top/\sqrt2$.
2. Subtract: $u_2 = [1,2]^\top - \langle [1,2]^\top, b_1\rangle b_1 = [1,2]^\top - \frac{3}{\sqrt2}\cdot\frac{1}{\sqrt2}[1,1]^\top = [1,2]^\top - 1.5[1,1]^\top = [-0.5, 0.5]^\top$.
3. Normalize: $b_2 = [-1,1]^\top/\sqrt2$.

Check: $b_1^\top b_2 = -1/2 + 1/2 = 0$ and both have norm 1. Stacking $b_1,b_2$ as columns gives an orthogonal matrix $Q$, and the decomposition $\tilde B = Q R$ with upper-triangular $R$ is a QR factorization.

> [!warning] Technical rigor note
> Classical Gram-Schmidt as written above loses orthogonality quickly in floating point when basis vectors are nearly parallel: small rounding errors get amplified at every subtraction. Production implementations use **modified Gram-Schmidt** (subtract the projection onto $b_i$ immediately for each $i$ before moving on) or, more robustly, Householder reflections / `scipy.linalg.qr`, which keep $\|Q^\top Q - I\|$ near machine epsilon. If a residual norm $\|u_k\|$ falls below a tolerance, the input vectors are numerically dependent and no orthonormal basis of the same dimension exists; do not divide by near zero. For Mahalanobis distance, the inverse covariance $\Sigma^{-1}$ does not exist when data is rank-deficient or $n \gg N$; regularize with $\Sigma + \epsilon I$ or use the pseudoinverse, and exploit Cholesky solves $\Sigma = LL^\top$ instead of forming the inverse.

## 6. Orthogonal complements

For an $M$-dimensional subspace $U \subseteq \mathbb R^D$, the **orthogonal complement**

$$
U^\perp = \{v \in \mathbb R^D : \langle v,u\rangle = 0 \text{ for all } u \in U\}
$$

is a $(D-M)$-dimensional subspace satisfying $U \cap U^\perp = \{0\}$ and $U \oplus U^\perp = \mathbb R^D$ [1]. Every vector splits uniquely as $x = \pi_U(x) + x_\perp$ with $\pi_U(x)\in U$ and $x_\perp \in U^\perp$. If the columns of $B \in \mathbb R^{D\times M}$ form a basis of $U$ (not necessarily orthonormal), the orthogonal projection is

$$
\pi_U(x) = B(B^\top B)^{-1}B^\top x, \qquad P_U = B(B^\top B)^{-1}B^\top,
$$

while for an orthonormal basis $Q$ ($Q^\top Q = I_M$) this simplifies to $\pi_U(x) = Q Q^\top x$ and $P_U = Q Q^\top$. The projection matrix is idempotent ($P_U^2 = P_U$) and symmetric, and the residual $x - \pi_U(x)$ lies in $U^\perp$ [1].

**Worked example — projection onto a line.** Let $x = [3,4]^\top$ and let $U = \operatorname{span}(b)$ with $b=[1,1]^\top$. Then

$$
\pi_U(x) = \frac{b^\top x}{b^\top b} b = \frac{7}{2}\begin{bmatrix}1\\1\end{bmatrix} = \begin{bmatrix}3.5\\3.5\end{bmatrix}, \qquad
r = x - \pi_U(x) = \begin{bmatrix}-0.5\\0.5\end{bmatrix}.
$$

Check orthogonality: $r^\top b = -0.5 + 0.5 = 0$. The projection matrix is $P = \frac{bb^\top}{b^\top b} = \frac12\begin{bmatrix}1&1\\1&1\end{bmatrix}$; indeed $P^2 = P$, $Px = [3.5,3.5]^\top$, and $\|r\| = 1/\sqrt2$ is the minimum Euclidean distance from $x$ to the line $\operatorname{span}(b)$.

| Operation | Formula | When it applies | ML connection |
| --- | --- | --- | --- |
| $\ell_1$ / $\ell_2$ / $\ell_\infty$ norms | $\sum|x_i|$; $\sqrt{x^\top x}$; $\max|x_i|$ | any vector | regularization, embedding similarity, gradient clipping |
| General inner product | $x^\top A y$, $A$ SPD | $\mathbb R^n$ with chosen geometry | Mahalanobis distance, kernel features |
| Cauchy-Schwarz bound | $|\langle x,y\rangle|\le\|x\|\|y\|$ | any inner product | cosine similarity bounds, attention scaling |
| Gram-Schmidt | $u_k = \tilde b_k - \sum_{i<k}\langle \tilde b_k,b_i\rangle b_i$ | independent basis | QR, orthonormal feature transforms |
| 1D projection | $\frac{\langle x,b\rangle}{\langle b,b\rangle}b$ | line $\operatorname{span}(b)$ | attention score direction, gradient projection |
| Subspace projection | $B(B^\top B)^{-1}B^\top x$ | basis matrix $B$ | least squares, PCA reconstruction, LoRA subspace |
| Orthogonal matrix | $Q^\top Q = I$ | square with orthonormal columns | rotations, RoPE, Givens, orthogonal initialization |

*Table 1: Comparative summary of the geometric objects in Chapter 3, their formulas, domains of validity, and canonical machine-learning uses [1][3].*

## 7. Runnable NumPy verification

The snippet verifies the norm examples, the SPD test, the Gram-Schmidt output, the projection identity $P^2=P$, and the RoPE relative-position property for two tokens.

```python
import numpy as np

# 1. Norms and cosine similarity
x = np.array([3., -4.])
print("l1, l2, linf:", np.abs(x).sum(), np.linalg.norm(x), np.abs(x).max())

u, v = np.array([1., 1.]), np.array([1., 2.])
cos = u @ v / (np.linalg.norm(u) * np.linalg.norm(v))
print("angle rad:", np.arccos(np.clip(cos, -1.0, 1.0)))

# 2. SPD test via eigenvalues of the symmetric part
A1 = np.array([[9., 6.], [6., 5.]])
A2 = np.array([[9., 6.], [6., 3.]])
def is_spd(A):
    A = 0.5 * (A + A.T)
    return bool(np.all(np.linalg.eigvalsh(A) > 0))
print("A1 SPD:", is_spd(A1), "| A2 SPD:", is_spd(A2))

# 3. Gram-Schmidt
b1 = np.array([1., 1.])
b2 = np.array([1., 2.])
q1 = b1 / np.linalg.norm(b1)
u2 = b2 - (b2 @ q1) * q1
q2 = u2 / np.linalg.norm(u2)
Q = np.column_stack([q1, q2])
print("Q^T Q =\n", np.round(Q.T @ Q, 12))

# 4. Projection onto span([1,1]) and idempotence
b = np.array([1., 1.])
P = np.outer(b, b) / (b @ b)
xv = np.array([3., 4.])
proj = P @ xv
print("projection:", proj, "residual:", xv - proj)
assert np.allclose(P @ P, P) and np.allclose((xv - proj) @ b, 0.0)

# 5. RoPE relative-position check in 2D
def rotate(vec, theta):
    c, s = np.cos(theta), np.sin(theta)
    return np.array([c * vec[0] - s * vec[1], s * vec[0] + c * vec[1]])

m, n, theta = 5, 2, 0.3
q, k = np.array([1., 0.]), np.array([0.6, 0.8])
score_abs = rotate(q, m * theta) @ rotate(k, n * theta)
score_rel = q @ rotate(k, (n - m) * theta)
print("RoPE scores:", score_abs, score_rel)
assert np.isclose(score_abs, score_rel)
```

> [!question]- Think first: You have a subspace $U$ and a vector $x$. Someone proposes computing the residual as $x - B c$ where $c$ minimizes $\|x - Bc\|^2$ over all $c$. How does this connect to the projection formula, and what happens if $B$ has dependent columns?
> **Solution:** Minimizing $\|x-Bc\|^2$ sets the gradient $-2B^\top(x-Bc)=0$, so $B^\top B c = B^\top x$ and $Bc = B(B^\top B)^{-1}B^\top x = \pi_U(x)$ when $B$ has full column rank. If the columns are dependent, $B^\top B$ is singular and $c$ is not unique, although the fitted vector $Bc$ is still unique when the pseudoinverse is used; one should drop dependent columns or use `np.linalg.lstsq` / `pinv` rather than inverting $B^\top B$.

## 8. Bad versus good practice

**Bad:**

```text
Normalize with l1 norm while the model was trained with l2-normalized embeddings,
and invert an empirical covariance matrix that is rank-deficient because N < D.
```

**Good:**

```text
Match the norm used during training, clip cosine values to [-1, 1] before arccos,
and regularize or factorize the covariance (Sigma + eps*I or Cholesky solve).
```

## Key takeaways

- A norm satisfies absolute homogeneity, the triangle inequality, and positive definiteness; $\ell_1$, $\ell_2$, and $\ell_\infty$ have diamond, circle, and square unit balls, and only some norms come from inner products.
- On $\mathbb R^n$, every inner product has the form $x^\top A y$ with $A$ symmetric positive definite; testing $x^\top A x > 0$ for nonzero $x$ is the SPD criterion used throughout statistics and optimization [1].
- Cauchy-Schwarz bounds $|\langle x,y\rangle| \le \|x\|\|y\|$ and legitimizes the angle formula $\cos\omega = \langle x,y\rangle/(\|x\|\|y\|)$ and cosine similarity.
- Orthogonal matrices satisfy $Q^{-1}=Q^\top$ and preserve norms and angles; rotations $R(\theta)$ compose additively, giving Givens rotations and RoPE's relative-position property [3].
- Gram-Schmidt builds an orthonormal basis by subtracting projections onto earlier basis vectors and normalizing; use modified Gram-Schmidt or Householder QR when numerical stability matters.
- Orthogonal projection onto the span of a full-rank basis matrix $B$ is $B(B^\top B)^{-1}B^\top x$; the residual is orthogonal to the subspace, and $P^2=P$.
- Mahalanobis distance is Euclidean distance in the geometry defined by $\Sigma^{-1}$, handling correlated and differently scaled features at the cost of estimating and inverting a covariance matrix.

## Chapter exam

Pass bar: answer at least 6 of 7 correctly with pen, paper, and a bare interpreter, without consulting this note or an AI; cite the formula or example behind each answer. A full pass links back to [[AI/01_Courses/Math_For_ML/00_Study_Plan|00 — Study plan]] Days 2–3.

### Question 1

Compute the $\ell_1$, $\ell_2$, and $\ell_\infty$ norms of $x = [2, -2, 1]^\top$, and explain why the $\ell_1$ unit ball has corners while the $\ell_2$ unit ball is smooth.

> [!success]- Show solution
> **Answer:** $\|x\|_1 = 2+2+1 = 5$, $\|x\|_2 = \sqrt{4+4+1} = 3$, $\|x\|_\infty = 2$. The set $\{x : \|x\|_1 = 1\}$ is a polytope with vertices at $\pm e_i$ and edges along the axes, so it has sharp corners; the set $\{x : \|x\|_2 = 1\}$ is a smooth sphere because the $\ell_2$ norm is differentiable away from zero and satisfies the parallelogram law.
>
> **Why:** The shape of the unit ball controls regularized solutions: linear objectives minimize over a ball at an extreme point, so corners of the $\ell_1$ ball correspond to sparse solutions, while the smooth $\ell_2$ ball gives dense, uniformly shrunk weights.

### Question 2

Determine whether $A = \begin{bmatrix}4&2\\2&1\end{bmatrix}$ defines an inner product on $\mathbb R^2$. Show your test explicitly.

> [!success]- Show solution
> **Answer:** $A$ is symmetric, and $x^\top A x = 4x_1^2 + 4x_1x_2 + x_2^2 = (2x_1 + x_2)^2$, which is nonnegative but vanishes for any nonzero $x$ with $x_2 = -2x_1$, for example $x = [1,-2]^\top$. Hence $A$ is positive semidefinite, not positive definite, so it does not define an inner product; the associated bilinear form has a nontrivial null direction.
>
> **Why:** An inner product requires strict positivity on every nonzero vector; a zero quadratic form along a nonzero direction allows distinct vectors to have zero "distance" and breaks the norm axiom.

### Question 3

For $x=[2,1]^\top$, compute the orthogonal projection onto $b=[1,2]^\top$ and the residual, and verify orthogonality.

> [!success]- Show solution
> **Answer:** $b^\top x = 2 + 2 = 4$ and $b^\top b = 1 + 4 = 5$, so $\pi = \frac45[1,2]^\top = [0.8, 1.6]^\top$. The residual is $r = [2,1]^\top - [0.8,1.6]^\top = [1.2,-0.6]^\top$, and $r^\top b = 1.2 - 1.2 = 0$. The residual norm is $\sqrt{1.44+0.36}=\sqrt{1.8}\approx 1.342$.
>
> **Why:** The projection coefficient is $\langle x,b\rangle/\langle b,b\rangle$; the residual being orthogonal to $b$ confirms it is the closest point of the line to $x$.

### Question 4

Show that if $Q$ is orthogonal then $\|Qx\| = \|x\|$ and the angle between $Qx$ and $Qy$ equals the angle between $x$ and $y$.

> [!success]- Show solution
> **Answer:** $\|Qx\|^2 = (Qx)^\top(Qx) = x^\top Q^\top Q x = x^\top x = \|x\|^2$ since $Q^\top Q = I$. For the angle, $(Qx)^\top(Qy) = x^\top Q^\top Q y = x^\top y$, and both lengths are unchanged, so $\cos\omega = \frac{x^\top y}{\|x\|\|y\|}$ is identical before and after applying $Q$.
>
> **Why:** Orthogonal transformations are exactly the isometries of Euclidean space fixing the origin (rotations and reflections), which is why RoPE can rotate queries and keys without changing their norm or the relative-position character of attention scores [3].

### Question 5

Run Gram-Schmidt on the three vectors $\tilde b_1 = [1,0,0]^\top$, $\tilde b_2 = [1,1,0]^\top$, $\tilde b_3 = [1,1,1]^\top \in \mathbb R^3$. Find the resulting ONB.

> [!success]- Show solution
> **Answer:** First $b_1 = [1,0,0]^\top$. Then $u_2 = [1,1,0]^\top - 1\cdot b_1 = [0,1,0]^\top$, so $b_2 = [0,1,0]^\top$. For the third, $\langle \tilde b_3,b_1\rangle = 1$ and $\langle \tilde b_3,b_2\rangle = 1$, so $u_3 = [1,1,1]^\top - b_1 - b_2 = [0,0,1]^\top$ and $b_3 = [0,0,1]^\top$. The ONB is the standard basis.
>
> **Why:** Each projection subtracts the component along already-orthonormal vectors; for this triangular basis the components happen to land exactly on the coordinate axes, confirming the algorithm and showing that an ONB of lower-triangular vectors is the standard basis.

### Question 6

Let $B = \begin{bmatrix}1&0\\0&1\\1&1\end{bmatrix}$ span a plane $U$ in $\mathbb R^3$. Compute the projection of $x = [1,2,3]^\top$ onto $U$ using the general formula, and verify the residual is orthogonal to both columns of $B$.

> [!success]- Show solution
> **Answer:** $B^\top B = \begin{bmatrix}2&1\\1&2\end{bmatrix}$, whose inverse is $\frac13\begin{bmatrix}2&-1\\-1&2\end{bmatrix}$. Then $B^\top x = \begin{bmatrix}4\\5\end{bmatrix}$, so $(B^\top B)^{-1}B^\top x = \frac13\begin{bmatrix}8-5\\-4+10\end{bmatrix} = \begin{bmatrix}1\\2\end{bmatrix}$. Thus $\pi_U(x) = B[1,2]^\top = [1,2,3]^\top = x$, and the residual is $0$, which is orthogonal to both columns. The vector $x$ already lies in $U$ because $[1,2,3]^\top = 1\cdot[1,0,1]^\top + 2\cdot[0,1,1]^\top$.
>
> **Why:** The normal equations $B^\top B c = B^\top x$ find coordinates in the basis $B$; when $x \in U$ the coefficients reproduce $x$ exactly and the residual vanishes.

### Question 7

An engineer computes the Mahalanobis distance between two points using an unregularized empirical covariance $\Sigma$ estimated from $N=20$ samples in $D=50$ dimensions, and `np.linalg.inv(Sigma)` raises `LinAlgError` or returns huge unstable values. Diagnose the cause and give two repairs.

> [!success]- Show solution
> **Answer:** With $N=20 < D=50$ the sample covariance has rank at most $19 < 50$, so it is singular and cannot be inverted. Even with $N > D$ but strong feature correlation, $\Sigma$ can be ill-conditioned and inversion amplifies noise. Two repairs are (1) shrink/regularize: use $\Sigma_\lambda = \Sigma + \lambda I$ or Ledoit-Wolf shrinkage, or use a diagonal variance model, and (2) reduce dimensionality first (PCA to fewer than $N-1$ components), estimate the covariance there, or use the Moore-Penrose pseudoinverse $\Sigma^+$ when a bilinear metric is required. Use a Cholesky or linear solve on the regularized matrix rather than explicitly inverting it.
>
> **Why:** Mahalanobis distance is only a metric when $\Sigma$ is SPD; high-dimensional covariance estimation is notoriously unstable, and regularizing restores positive definiteness while controlling variance.

## References

[1] Marc Peter Deisenroth, A. Aldo Faisal, Cheng Soon Ong (2020). *Mathematics for Machine Learning*. Cambridge University Press. ISBN 978-1-108-45514-5. https://mml-book.com — Chapter 3 defines norms, inner products, SPD matrices, Cauchy-Schwarz, orthogonality, orthogonal matrices, Gram-Schmidt, orthogonal complements, and projections; Sections 3.8–3.9 cover projections and rotations.

[2] Ashish Vaswani, Noam Shazeer, Niki Parmar et al. (2017). *Attention Is All You Need*. arXiv:1706.03762. https://arxiv.org/abs/1706.03762 — introduces scaled dot-product attention $\operatorname{softmax}(QK^\top/\sqrt{d_k})V$, using inner products and norm-based scaling.

[3] Jianlin Su, Yu Lu, Shengfeng Pan et al. (2021). *RoFormer: Enhanced Transformer with Rotary Position Embedding*. arXiv:2104.09864. https://arxiv.org/abs/2104.09864 — defines RoPE with 2D rotation matrices applied per coordinate pair so attention scores depend on relative position.

[4] Yu. A. Malkov, D. A. Yashunin (2016). *Efficient and robust approximate nearest neighbor search using Hierarchical Navigable Small World graphs*. arXiv:1603.09320. https://arxiv.org/abs/1603.09320 — builds approximate nearest-neighbor indexes over embeddings using distance/similarity geometry.

[5] Karl Pearson (1901). *On Lines and Planes of Closest Fit to Systems of Points in Space*. Philosophical Magazine, 2(11), 559–572. — historical origin of orthogonal least-squares fitting and principal axes, the geometric projection problem solved later by PCA.

**Next chapter:** [[AI/01_Courses/Math_For_ML/01_Linear_Algebra_And_Geometry/03_Matrix_Decompositions_Eigen_SVD_And_Cholesky|03 — Matrix decompositions: eigen, SVD, and Cholesky]] studies how matrices split into interpretable basis changes and scalings.
