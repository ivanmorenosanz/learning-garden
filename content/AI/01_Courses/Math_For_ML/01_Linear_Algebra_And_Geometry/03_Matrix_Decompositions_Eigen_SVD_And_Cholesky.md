---
type: course
domain: AI
level: intermediate
status: consolidated
sources:
  - "Deisenroth, Faisal & Ong (2020), Mathematics for Machine Learning, Chapter 4 (Matrix Decompositions), pp. 98–129"
  - "Hu et al. (2021), LoRA: Low-Rank Adaptation of Large Language Models, arXiv:2106.09685"
  - "Dettmers et al. (2023), QLoRA: Efficient Finetuning of Quantized LLMs, arXiv:2305.14314"
  - "Hotelling (1933), Analysis of a Complex of Statistical Variables into Principal Components, Journal of Educational Psychology"
  - "Kingma & Welling (2013), Auto-Encoding Variational Bayes, arXiv:1312.6114"
related:
  - "[[AI/00_MOCs/MOC_AI|AI Engineering MOC]]"
  - "[[AI/01_Courses/Math_For_ML/Math_For_ML|Mathematics for Machine Learning]]"
  - "[[AI/01_Courses/Math_For_ML/00_Study_Plan|00 — Study plan]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Deep_Learning_And_Autograd|Deep Learning and Autograd]]"
tags:
  - ai
  - math
  - matrix-decompositions
  - svd
  - eigenvalues
  - course
created: 2026-12-24
updated: 2026-12-24
---

# 03 — Matrix decompositions: eigen, SVD, and Cholesky

> Up: [[AI/01_Courses/Math_For_ML/Math_For_ML|Mathematics for Machine Learning]] · Theme: [[AI/01_Courses/Math_For_ML/Math_For_ML|Theme 1 — Linear Algebra and Geometry]] · Prev: [[AI/01_Courses/Math_For_ML/01_Linear_Algebra_And_Geometry/02_Analytic_Geometry_Inner_Products_And_Projections|02 — Analytic geometry, inner products, and projections]] · Next: [[AI/01_Courses/Math_For_ML/02_Calculus_Probability_And_Optimization/01_Vector_Calculus_Jacobians_And_Backpropagation|01 — Vector calculus, Jacobians, and backpropagation]]

> [!abstract] Abstract
> Matrix decompositions factor a matrix into interpretable pieces, just as integer factorization exposes prime structure [1]. Deisenroth, Faisal & Ong develop determinants and traces, the characteristic polynomial, eigenvalues and eigenvectors, the spectral theorem for symmetric matrices, the Cholesky factorization of SPD matrices, the singular value decomposition (SVD) for arbitrary rectangular matrices, low-rank approximation via the Eckart-Young-Mirsky theorem, and the Moore-Penrose pseudoinverse [1]. These factorizations underpin principal component analysis [4], Gaussian sampling and variational autoencoders [5], and low-rank adaptation of large language models [2][3]. This chapter covers Chapter 4 with worked $2 \times 2$ calculations, a NumPy verification script, and warnings on numerical rank, SVD sign ambiguity, and Cholesky failure modes.

**In one sentence:** Decompositions expose the intrinsic geometry of a matrix—eigenvalues along invariant directions, singular values as axis scalings between two orthonormal bases, and Cholesky as the square root of a positive definite form—and turn hard inverse and approximation problems into stable, structured computations.

**If you remember only one thing:** The SVD $A = U\Sigma V^\top$ exists for every matrix, its squared singular values are the eigenvalues of $A^\top A$, and truncating to the $K$ largest singular values gives the best rank-$K$ approximation of $A$ in both Frobenius and spectral norm.

> [!info] New to eigenvalues and singular values?
> Imagine stretching a rubber sheet with a patterned grid printed on it. Some grid lines rotate and stretch in a complicated way. But there are always a few special directions that come out of the stretch pointing in the same direction they started—those are the eigenvectors, and their stretch factors are eigenvalues. For a general rectangular transformation between two different spaces, the SVD is the slightly more generous version: it rotates the input grid to a set of perpendicular axes, stretches each axis by a singular value, and rotates the result into the output space.

## 1. Determinant and trace

The **determinant** is defined only for square matrices $A \in \mathbb R^{n \times n}$ and maps $A$ to a real number $\det(A)$ (also written $|A|$). It measures the signed volume of the parallelepiped spanned by the columns of $A$, so it vanishes exactly when the columns are linearly dependent [1]. For small matrices,

$$
\det\begin{bmatrix}a_{11}&a_{12}\\a_{21}&a_{22}\end{bmatrix} = a_{11}a_{22} - a_{12}a_{21},
$$

and for triangular matrices $\det(T) = \prod_{i=1}^n T_{ii}$. The determinant is multiplicative, invariant under transposition, satisfies $\det(A^{-1}) = 1/\det(A)$, changes sign when two rows or columns are swapped, scales by $\lambda$ when a single row or column is multiplied by $\lambda$ (and by $\lambda^n$ for $\lambda A$), and is unchanged when a multiple of one row is added to another [1]. These properties let Gaussian elimination compute determinants from the product of pivots, with a sign flip per row swap.

**Worked example — determinant.** For the $3\times 3$ matrix from the book,

$$
A = \begin{bmatrix}1&2&3\\3&1&2\\0&0&1\end{bmatrix},
$$

Laplace expansion along the first row gives $\det(A) = 1(1\cdot1 - 2\cdot0) - 2(3\cdot1 - 2\cdot0) + 3(3\cdot0 - 1\cdot0) = 1 - 6 + 0 = -5$ [1].

> [!note] Formal definition — determinant properties and invertibility
> For any square matrix $A \in \mathbb R^{n\times n}$: $A$ is invertible iff $\det(A) \neq 0$, iff $\operatorname{rk}(A) = n$. Laplace expansion along row $i$ gives
>
> $$\det(A) = \sum_{j=1}^n (-1)^{i+j} a_{ij} \det(A_{i,j}),$$
>
> where $A_{i,j}$ is the $(n-1)\times(n-1)$ minor obtained by deleting row $i$ and column $j$.

The **trace** is the sum of diagonal entries, $\operatorname{tr}(A) = \sum_{i=1}^n a_{ii}$. It is linear, satisfies $\operatorname{tr}(I_n)=n$, and is cyclic: $\operatorname{tr}(AB)=\operatorname{tr}(BA)$ for conformable rectangular $A,B$, hence $\operatorname{tr}(AKL) = \operatorname{tr}(KLA)$ [1]. Because a change of basis turns the matrix of a linear map into $S^{-1}AS$, cyclicity gives $\operatorname{tr}(S^{-1}AS) = \operatorname{tr}(A)$: the trace is basis-invariant.

The **characteristic polynomial** of $A$ is

$$
p_A(\lambda) = \det(A - \lambda I) = c_0 + c_1\lambda + \dots + c_{n-1}\lambda^{n-1} + (-1)^n \lambda^n.
$$

Its roots are the eigenvalues. Two coefficients are especially useful: the constant term is $c_0 = \det(A)$, and the coefficient of $\lambda^{n-1}$ is $- \operatorname{tr}(A)$, which yields the general identities $\sum_i \lambda_i = \operatorname{tr}(A)$ and $\prod_i \lambda_i = \det(A)$ counting algebraic multiplicities [1].

## 2. Eigenvalues, eigenvectors, and diagonalization

A nonzero vector $x \in \mathbb R^n$ is an **eigenvector** of $A \in \mathbb R^{n\times n}$ with **eigenvalue** $\lambda$ if

$$
Ax = \lambda x, \qquad x \neq 0.
$$

Geometrically, $A$ preserves the direction of an eigenvector and only scales it by $\lambda$. Eigenvectors are not unique in magnitude: any nonzero scalar multiple $\alpha x$ is again an eigenvector with the same eigenvalue [1]. Eigenvalues are the roots of the characteristic polynomial $p_A(\lambda)=0$, and they can be complex even for real matrices; a rotation by $90^\circ$ has eigenvalues $\pm i$. A symmetric real matrix always has real eigenvalues and a full set of orthogonal eigenvectors.

**Worked example — eigenvalues of a symmetric matrix.** For $A = \begin{bmatrix}2&1\\1&2\end{bmatrix}$,

$$
p_A(\lambda) = (2-\lambda)^2 - 1 = \lambda^2 - 4\lambda + 3 = (\lambda-3)(\lambda-1),
$$

so $\lambda_1 = 3$ and $\lambda_2 = 1$. Substituting $\lambda=3$ gives $(A-3I)x = \begin{bmatrix}-1&1\\1&-1\end{bmatrix}x = 0$, so $x \propto [1,1]^\top$; for $\lambda=1$, $(A-I)x = \begin{bmatrix}1&1\\1&1\end{bmatrix}x=0$, so $x \propto [1,-1]^\top$. Normalizing gives the orthonormal eigenvectors $q_1 = [1,1]^\top/\sqrt2$ and $q_2=[1,-1]^\top/\sqrt2$. Check the invariants: $\operatorname{tr}(A) = 4 = 3 + 1$ and $\det(A) = 3 = 3 \cdot 1$.

> [!note] Formal definition — diagonalization and the spectral theorem
> A matrix $A \in \mathbb R^{n\times n}$ is **diagonalizable** if it has $n$ linearly independent eigenvectors $p_1,\dots,p_n$; stacking them as columns of $P$ gives $A = P D P^{-1}$ with $D = \operatorname{diag}(\lambda_1,\dots,\lambda_n)$.
>
> **Spectral theorem.** If $S \in \mathbb R^{n\times n}$ is symmetric, it can be orthogonally diagonalized: $S = Q \Lambda Q^\top$ with $Q^\top Q = I$ and $\Lambda = \operatorname{diag}(\lambda_1,\dots,\lambda_n) \in \mathbb R^{n\times n}$. Moreover, $S$ is positive definite iff all $\lambda_i > 0$.

The spectral theorem is why symmetric matrices are so well behaved in machine learning: covariance matrices, Hessians of smooth losses, and kernel matrices are symmetric, so their eigenbases are orthonormal and their eigenvalues reveal exactly the directions of maximum variance, curvature, or energy. The SVD of a symmetric positive definite matrix coincides with its eigendecomposition: if $S = Q\Lambda Q^\top$ with $\lambda_i > 0$, then $U = V = Q$ and $\Sigma = \Lambda$ [1].

```mermaid
flowchart TB
    A["Square matrix A"] --> T["Determinant and trace"]
    A --> E["Eigenvalues and eigenvectors: A = P D P_inv"]
    A --> S["If symmetric: S = Q Lambda Q^T"]
    S --> C["Cholesky if SPD: A = L L^T"]
    A --> SVD["Any rectangular A: A = U Sigma V^T"]
    SVD --> LRA["Rank-K approximation: sum sigma_i u_i v_i^T"]
    SVD --> PINV["Moore-Penrose inverse: V Sigma^+ U^T"]
    E --> DET["det = prod lambda_i, trace = sum lambda_i"]
```

*Figure 1: The decomposition landscape of Chapter 4. Determinants and traces summarize square matrices; the eigendecomposition handles diagonalizable and symmetric matrices; Cholesky factors SPD matrices; the SVD handles every rectangular matrix and yields low-rank approximation and the pseudoinverse [1].*

> [!question]- Think first: A $3\times 3$ symmetric matrix has eigenvalues $2, 0, -1$. Is it positive definite? Is it invertible? What does its quadratic form $x^\top S x$ look like?
> **Solution:** It is not positive definite because one eigenvalue is negative (and one is zero), so it is indefinite, not positive semidefinite. It is not invertible because an eigenvalue is zero, so $\det(S) = 2\cdot 0\cdot(-1) = 0$. In its eigenbasis, $x^\top S x = 2y_1^2 - y_3^2$, which is positive along one eigen-direction, zero along another, and negative along a third; so the surface has a saddle direction.

## 3. Cholesky decomposition

A symmetric positive definite matrix $A$ admits a **Cholesky decomposition** $A = LL^\top$, where $L$ is lower triangular with positive diagonal entries [1]. It is the matrix analogue of taking a square root and exists iff $A$ is SPD; algorithms fail with a non-positive pivot when the matrix is not SPD.

The formulas follow from matching entries of $LL^\top$:

$$
L_{jj} = \sqrt{A_{jj} - \sum_{k=1}^{j-1} L_{jk}^2}, \qquad
L_{ij} = \frac{1}{L_{jj}}\left(A_{ij} - \sum_{k=1}^{j-1} L_{ik}L_{jk}\right) \quad (i > j).
$$

**Worked example.** For $A = \begin{bmatrix}9&6\\6&5\end{bmatrix}$, $L_{11} = \sqrt9 = 3$; $L_{21} = 6/3 = 2$; and $L_{22} = \sqrt{5 - 2^2} = 1$. Thus $L = \begin{bmatrix}3&0\\2&1\end{bmatrix}$ and $LL^\top = \begin{bmatrix}9&6\\6&5\end{bmatrix}$. The determinant is also immediate: $\det(A) = \det(L)^2 = (3\cdot1)^2 = 9$.

Cholesky is a workhorse for Gaussian models: if $z \sim \mathcal N(0,I)$ and $\Sigma = LL^\top$, then $x = \mu + Lz$ has covariance $LL^\top = \Sigma$ and density obtained by change of variables with Jacobian factor $|\det L|^{-1}$ [1][5]. This reparameterization $x = \mu + L z$ is exactly the device that makes gradients flow through sampling in the variational autoencoder [5], and the log-determinant term $\log\det\Sigma = 2\sum_i \log L_{ii}$ is cheap once $L$ is computed. Solving linear systems with the factor costs two triangular solves instead of a full matrix inversion.

## 4. Singular value decomposition

The SVD exists for every real matrix $A \in \mathbb R^{m\times n}$, rectangular or square, of any rank [1]. It factors $A$ into two orthogonal basis changes and a diagonal scaling:

$$
A = U \Sigma V^\top,
$$

where $U \in \mathbb R^{m\times m}$ and $V \in \mathbb R^{n\times n}$ are orthogonal ($U^\top U = I_m$, $V^\top V = I_n$) and $\Sigma \in \mathbb R^{m\times n}$ holds the nonnegative singular values $\sigma_1 \ge \sigma_2 \ge \dots \ge \sigma_{\min(m,n)} \ge 0$ on its diagonal with zeros off-diagonal [1].

> [!note] Formal definition — SVD theorem
> Every matrix $A \in \mathbb R^{m\times n}$ can be decomposed as $A = U\Sigma V^\top$ with orthogonal $U \in \mathbb R^{m\times m}$, orthogonal $V \in \mathbb R^{n\times n}$, and diagonal-rectangular $\Sigma$ of singular values. The columns of $V$ are right-singular vectors, the columns of $U$ are left-singular vectors, and $\sigma_i$ are the nonnegative square roots of the eigenvalues of $A^\top A$; the columns of $U$ corresponding to positive $\sigma_i$ satisfy $u_i = Av_i/\sigma_i$.

Geometrically, $A$ acts on a vector $x$ in three steps: $V^\top$ rotates $x$ into the right-singular basis, $\Sigma$ scales (and possibly projects or pads) each coordinate by a singular value, and $U$ rotates the result into the left-singular basis. The construction of the SVD mirrors eigen-decomposition of $A^\top A$: diagonalize the symmetric positive semidefinite matrix $A^\top A = V D V^\top$, where $D = \operatorname{diag}(\sigma_1^2,\dots,\sigma_n^2)$ with zeros for null directions; the nonzero $\sigma_i$ become the singular values, and $u_i = Av_i/\sigma_i$ yields the left-singular vectors; any remaining columns of $U$ are completed by an orthonormal basis of the orthogonal complement [1]. The **thin SVD** keeps only the first $r = \min(m,n)$ or $\operatorname{rk}(A)$ singular triplets, which is what production libraries return by default with `full_matrices=False`.

**Worked example.** For $A = \begin{bmatrix}3&1\\1&3\end{bmatrix}$, the matrix is symmetric positive definite with eigenvalues $4$ and $2$ from Section 2's pattern (here $p(\lambda)=(\lambda-4)(\lambda-2)$), so the singular values are $\sigma_1 = 4$, $\sigma_2 = 2$, with right and left singular vectors $v_1 = u_1 = [1,1]^\top/\sqrt2$ and $v_2 = u_2 = [1,-1]^\top/\sqrt2$. Then

$$
A = 4\,u_1 v_1^\top + 2\,u_2 v_2^\top = \begin{bmatrix}2&2\\2&2\end{bmatrix} + \begin{bmatrix}1&-1\\-1&1\end{bmatrix}.
$$

The rank-1 truncation $A_1 = 4\,u_1 v_1^\top = \begin{bmatrix}2&2\\2&2\end{bmatrix}$ captures the dominant direction, and the reconstruction error is $A - A_1 = \begin{bmatrix}1&-1\\-1&1\end{bmatrix}$ with Frobenius norm $\sqrt{1+1+1+1} = 2 = \sigma_2$.

> [!question]- Think first: A matrix $A \in \mathbb R^{1000 \times 20}$ has rank 20. How many nonzero singular values does it have, and how many orthonormal columns are needed for each of $U$ and $V$ in a thin SVD?
> **Solution:** It has $\min(1000,20) = 20$ singular values, and rank 20 means all 20 are positive. A thin SVD has $U \in \mathbb R^{1000\times 20}$, $\Sigma \in \mathbb R^{20\times 20}$ diagonal, and $V \in \mathbb R^{20\times 20}$, so $20$ orthonormal columns in $U$ and $20$ in $V$ suffice. A full SVD would pad $U$ with 980 extra orthonormal columns corresponding to zero singular values that carry no information.

## 5. Low-rank approximation and the Eckart-Young-Mirsky theorem

Truncating the SVD to the $K$ largest singular values gives

$$
A_K = \sum_{i=1}^K \sigma_i u_i v_i^\top = U_K \Sigma_K V_K^\top, \qquad K < r = \operatorname{rk}(A).
$$

The **Eckart-Young-Mirsky theorem** states that $A_K$ is the best rank-$K$ approximation in both the spectral and Frobenius norms [1]:

$$
\min_{\operatorname{rk}(B) \le K} \|A - B\|_F = \|A - A_K\|_F = \sqrt{\sum_{i=K+1}^{r} \sigma_i^2}, \qquad
\min_{\operatorname{rk}(B) \le K} \|A - B\|_2 = \sigma_{K+1}.
$$

The fraction of squared Frobenius energy retained is $\sum_{i\le K}\sigma_i^2 / \sum_i \sigma_i^2$; this is the quantity behind PCA's "explained variance ratio" when applied to a centered data matrix, because the sample covariance is $\frac{1}{N-1}X^\top X$ and its eigenvectors are the right-singular vectors of $X$ [4]. Keeping $K$ components compresses $m \times n$ storage into $K(m+n+1)$ numbers, which is why SVD truncation is a standard compression and denoising step.

In modern LLM fine-tuning, the same low-rank structure is imposed on weight updates rather than the weights themselves. **LoRA** freezes a pretrained weight matrix $W_0 \in \mathbb R^{d\times k}$ and parameterizes the update as a product of two small matrices, $\Delta W = B A$ with $B \in \mathbb R^{d\times r}$, $A \in \mathbb R^{r\times k}$, and rank $r \ll \min(d,k)$ [2]. The number of trainable parameters drops from $d k$ to $r(d+k)$; with $d=k=4096$ and $r=8$, that is $8 \cdot 8192 = 65{,}536$ instead of $16{,}777{,}216$, a 256-fold reduction. QLoRA extends this by quantizing the frozen base weights while training LoRA adapters in higher precision [3]. The SVD provides the conceptual justification: if an adaptation has low intrinsic rank, a rank-$r$ factorization captures it with far fewer parameters, and the product $BA$ can be initialized with $B=0$ so $\Delta W=0$ at the start of training.

| Decomposition | Exists for | Factor form | Key property | Typical AI use |
| --- | --- | --- | --- | --- |
| Eigendecomposition | diagonalizable square matrices | $A = P D P^{-1}$ | preserves invariant directions | dynamical systems, Markov chains, stability analysis |
| Spectral theorem | symmetric matrices | $S = Q \Lambda Q^\top$ | orthonormal eigenbasis, real eigenvalues | covariance, Hessians, PCA [4] |
| Cholesky | symmetric positive definite | $A = L L^\top$ | lower triangular, cheaper than LU | Gaussian sampling, VAEs [5], determinants, linear solves |
| SVD (full/thin) | every real matrix | $A = U \Sigma V^\top$ | orthogonal bases on both sides | compression, pseudoinverse, PCA, LoRA analysis [2] |
| Truncated SVD | any rank-$r$ matrix, $K<r$ | $A_K = \sum_{i\le K} \sigma_i u_i v_i^\top$ | optimal rank-$K$ in Frob./spectral norm | denoising, embeddings, model compression |
| Moore-Penrose pseudoinverse | every matrix | $A^+ = V \Sigma^+ U^\top$ | least-squares minimum-norm solution | rank-deficient regression, underdetermined systems |

*Table 1: Comparison of the matrix decompositions in Chapter 4, their existence domains, key mathematical property, and canonical machine-learning applications [1][2][4][5].*

## 6. Moore-Penrose pseudoinverse

For an invertible square matrix, $A^+ = A^{-1}$. For any matrix $A = U\Sigma V^\top \in \mathbb R^{m\times n}$, the **Moore-Penrose pseudoinverse** is

$$
A^+ = V \Sigma^+ U^\top \in \mathbb R^{n\times m},
$$

where $\Sigma^+$ is obtained from $\Sigma$ by transposing its rectangular shape, replacing each nonzero singular value $\sigma_i$ by $1/\sigma_i$, and leaving zeros zero [1]. It satisfies the four Penrose conditions $AA^+A = A$, $A^+AA^+ = A^+$, $(AA^+)^\top = AA^+$, and $(A^+A)^\top = A^+A$.

The practical use is solving $Ax \approx b$ in the least-squares sense. If $A$ has full column rank, $A^+ b = (A^\top A)^{-1}A^\top b$ is the unique least-squares solution; if $A$ is underdetermined or rank-deficient, $A^+ b$ is the minimum-norm solution among all minimizers of $\|Ax-b\|_2^2$. The SVD form shows why this is numerically stable: inverting small nonzero singular values would blow up noise, so libraries truncate singular values below a tolerance or add Tikhonov damping $(A^\top A + \lambda I)^{-1}A^\top b$, which shrinks directions with small $\sigma_i$ exactly where $1/\sigma_i$ would be largest.

## 7. Runnable NumPy verification

```python
import numpy as np

# Determinant, trace, eigenvalue invariants
A = np.array([[2., 1.], [1., 2.]])
evals, evecs = np.linalg.eigh(A)           # symmetric -> eigh returns ascending
print("eigenvalues:", evals, "trace:", np.trace(A), "det:", np.linalg.det(A))
assert np.allclose(evals.sum(), np.trace(A))
assert np.allclose(evals.prod(), np.linalg.det(A))

# Cholesky for SPD matrix
S = np.array([[9., 6.], [6., 5.]])
L = np.linalg.cholesky(S)
print("L =\n", L)
assert np.allclose(L @ L.T, S) and np.isclose(np.linalg.det(S), 9.0)

# Worked SVD and rank-K approximation
B = np.array([[3., 1.], [1., 3.]])
U, s, Vt = np.linalg.svd(B)
print("singular values:", s)
B1 = s[0] * np.outer(U[:, 0], Vt[0, :])
print("rank-1 approx:\n", np.round(B1, 6))
print("Frobenius error:", np.linalg.norm(B - B1), "sigma_2:", s[1])
assert np.allclose(B1, [[2., 2.], [2., 2.]]) and np.isclose(np.linalg.norm(B - B1), 2.0)

# Pseudoinverse on a rank-deficient matrix
C = np.array([[1., 2., 3.], [2., 4., 6.]])
C_pinv = np.linalg.pinv(C)
assert np.allclose(C @ C_pinv @ C, C)
print("C^+ b:", C_pinv @ np.array([1., 2.]))  # minimum-norm least-squares solution

# LoRA parameter count
d, k, r = 4096, 4096, 8
print("LoRA params:", r * (d + k), "| full:", d * k)
```

> [!warning] Technical rigor note
> Three numerical traps recur in production. First, never decide invertibility or rank by comparing `det(A)` to zero: determinants underflow or overflow for moderately sized matrices and depend on scaling ($\det(\lambda A) = \lambda^n \det(A)$), so use singular values via `np.linalg.matrix_rank` with a tolerance relative to the largest singular value. Second, use `np.linalg.eigh` (not `eig`) for symmetric matrices—it exploits symmetry, returns real eigenvalues, and sorts them—and note that a non-symmetric matrix can have complex eigenvalues while a symmetric one never does. Third, singular vectors and eigenvectors are defined only up to sign (and up to rotation within repeated singular values), so compare reconstructions or subspaces, not individual vector entries, when testing SVD code. `np.linalg.cholesky` raises `LinAlgError` when the matrix is not numerically SPD; add a small jitter $\epsilon I$ only with a documented tolerance, and prefer `scipy.linalg.solve` with a Cholesky factor over forming $A^{-1}$.

**Bad:**

```text
inv = np.linalg.inv(X.T @ X)          # normal equations, squares condition number
if abs(np.linalg.det(X)) < 1e-12: ... # brittle rank test
```

**Good:**

```text
coef, *_ = np.linalg.lstsq(X, y, rcond=None)   # SVD-backed least squares
rank = np.linalg.matrix_rank(X)                # scale-aware singular-value test
```

> [!question]- Think first: Why is solving $(A^\top A + \lambda I)^{-1}A^\top b$ safer than $(A^\top A)^{-1}A^\top b$ when features are strongly correlated, and how does this relate to singular values?
> **Solution:** If $A$ has singular value $\sigma_i$, then $A^\top A$ has eigenvalue $\sigma_i^2$, so forming and inverting the normal equations squares the condition number $\sigma_{\max}/\sigma_{\min}$. A tiny singular value becomes a tiny squared eigenvalue, and dividing by it amplifies noise. Adding $\lambda I$ shifts every eigenvalue of $A^\top A$ to $\sigma_i^2 + \lambda$, bounding the inverse by $1/\lambda$; directions with small $\sigma_i$ are damped toward zero instead of exploding. This is ridge regression's mechanism and the same damping that stabilizes the pseudoinverse.

## Key takeaways

- The determinant measures signed volume, vanishing exactly for singular matrices, and equals the product of eigenvalues; the trace is the sum of diagonal entries and eigenvalues and is invariant under change of basis [1].
- Eigenvalues solve the characteristic polynomial $\det(A-\lambda I)=0$; eigenvectors are unique only up to scaling, and a symmetric matrix has an orthonormal eigenbasis with real eigenvalues (spectral theorem).
- A symmetric matrix is positive definite iff all eigenvalues are positive; it then admits a uniquely defined Cholesky factor $A=LL^\top$ with positive diagonal, enabling stable solves, log-determinants, and Gaussian sampling [1][5].
- Every rectangular matrix has an SVD $A=U\Sigma V^\top$; singular values are nonnegative square roots of eigenvalues of $A^\top A$, and the geometric action is rotate–scale–rotate between two orthonormal bases.
- Truncating the SVD to $K$ terms gives the optimal rank-$K$ approximation by Eckart-Young-Mirsky, with Frobenius error $\sqrt{\sum_{i>K}\sigma_i^2}$ and spectral error $\sigma_{K+1}$ [1].
- The Moore-Penrose pseudoinverse $A^+=V\Sigma^+U^\top$ solves least squares for full-rank and rank-deficient systems, yielding the minimum-norm solution when solutions are not unique.
- LoRA and QLoRA exploit low-rank structure directly: $\Delta W = BA$ with rank $r \ll \min(d,k)$ reduces trainable parameters by orders of magnitude while keeping the frozen base weights intact [2][3].
- Numerical hygiene means using SVD or QR-based solvers instead of normal equations, `eigh` for symmetric matrices, and tolerance-aware rank checks.

## Chapter exam

Pass bar: answer at least 6 of 7 correctly with pen, paper, and a bare interpreter, without consulting this note or an AI; show the formula or check behind each answer. A full pass links back to [[AI/01_Courses/Math_For_ML/00_Study_Plan|00 — Study plan]] Days 4–5.

### Question 1

First check whether $A = \begin{bmatrix}4&2\\2&1\end{bmatrix}$ is symmetric positive definite, then compute $\det(A)$, $\operatorname{tr}(A)$, its eigenvalues, and its orthonormal eigenvectors.

> [!success]- Show solution
> **Answer:** $\det(A) = 4\cdot1 - 2\cdot2 = 0$, so $A$ is singular and not positive definite; $\operatorname{tr}(A) = 5$. The characteristic polynomial is $(4-\lambda)(1-\lambda) - 4 = \lambda^2 - 5\lambda = \lambda(\lambda-5)$, so $\lambda_1 = 5$ and $\lambda_2 = 0$. For $\lambda=5$, $(A-5I)x = \begin{bmatrix}-1&2\\2&-4\end{bmatrix}x=0$ gives $x \propto [2,1]^\top$, normalized $[2,1]^\top/\sqrt5$. For $\lambda=0$, $Ax=0$ gives $x \propto [-1,2]^\top$, normalized $[-1,2]^\top/\sqrt5$. The eigenvectors are orthogonal: $2(-1) + 1(2) = 0$, and eigenvalues sum to 5 and multiply to 0, matching trace and determinant.
>
> **Why:** A symmetric matrix always has orthogonal eigenvectors; singular values here are $5$ and $0$, so the matrix scales one direction by 5 and collapses the orthogonal direction to zero.

### Question 2

Find the Cholesky factor of $A=\begin{bmatrix}4&2\\2&5\end{bmatrix}$ and verify $LL^\top = A$. Then explain why `np.linalg.cholesky` would fail on $\begin{bmatrix}4&2\\2&1\end{bmatrix}$.

> [!success]- Show solution
> **Answer:** $L_{11} = \sqrt4 = 2$; $L_{21} = 2/2 = 1$; $L_{22} = \sqrt{5 - 1^2} = 2$. So $L=\begin{bmatrix}2&0\\1&2\end{bmatrix}$ and $LL^\top = \begin{bmatrix}4&2\\2&5\end{bmatrix}$. For the second matrix, $L_{11}=2$, $L_{21}=1$, and $L_{22} = \sqrt{1 - 1} = 0$; a zero diagonal makes the factor non-invertible and the matrix has $\det = 4 - 4 = 0$, so it is only positive semidefinite, not positive definite, and Cholesky requires a strictly positive pivot at every step.
>
> **Why:** Cholesky is a sequential square root that fails exactly when a Schur-complement diagonal entry becomes non-positive, which happens iff the matrix is not SPD.

### Question 3

For $A = \begin{bmatrix}2&0\\0&1\\0&0\end{bmatrix}$, write the SVD directly and compute the pseudoinverse $A^+$. Verify $AA^+A=A$.

> [!success]- Show solution
> **Answer:** $A$ maps $\mathbb R^2$ to $\mathbb R^3$ by scaling the first axis by 2, the second by 1, and adding a zero third coordinate. A valid SVD is $U = I_3$, $\Sigma = \begin{bmatrix}2&0\\0&1\\0&0\end{bmatrix}$, $V = I_2$, so singular values are $2,1$ and $u_1=e_1, u_2=e_2$. Then $\Sigma^+ = \begin{bmatrix}1/2&0&0\\0&1&0\end{bmatrix}$, giving $A^+ = \begin{bmatrix}1/2&0&0\\0&1&0\end{bmatrix}$. Check: $AA^+A = A$ since $AA^+ = \operatorname{diag}(1,1,0)$ and multiplying by $A$ returns $A$.
>
> **Why:** The pseudoinverse inverts the nonzero singular values and maps the unused third output direction to zero; the resulting $AA^+$ is the orthogonal projector onto the column space of $A$.

### Question 4

A data matrix $X \in \mathbb R^{500 \times 50}$ has singular values $\sigma_1,\dots,\sigma_{50}$. Explain how PCA components and explained variance follow from its SVD, and why centering $X$ first matters.

> [!success]- Show solution
> **Answer:** Center each column by subtracting its mean, then take the thin SVD $X_c = U\Sigma V^\top$. The columns of $V$ are the principal directions (right-singular vectors), the scores are $U\Sigma$, and the variance captured by component $i$ is $\sigma_i^2/(N-1)$. The explained variance ratio for $K$ components is $\sum_{i\le K}\sigma_i^2/\sum_{i=1}^{r}\sigma_i^2$, and the rank-$K$ reconstruction in original space is $X_c^{(K)} = \sum_{i\le K}\sigma_i u_i v_i^\top$. Centering matters because PCA seeks directions of maximum variance around the mean; without centering, the first singular vector points toward the data centroid (a mean-effect direction) rather than the dominant direction of variation, giving a misleading "principal component" [4].
>
> **Why:** The covariance matrix is $C = \frac{1}{N-1}X_c^\top X_c = V\,\operatorname{diag}(\sigma_i^2/(N-1))\,V^\top$, so its eigendecomposition is exactly the SVD of the centered data; uncentered second-moment matrices confuse mean with variance.

### Question 5

Prove why the rank-1 matrix $\sigma_1 u_1 v_1^\top$ is the best rank-1 approximation of $A$ in the Frobenius norm for the worked matrix $A = \begin{bmatrix}3&1\\1&3\end{bmatrix}$, and compute the error magnitude.

> [!success]- Show solution
> **Answer:** In the orthogonal bases $U,V$ we have $A = 4u_1v_1^\top + 2u_2v_2^\top$, so the matrix of $A$ in that basis is diagonal $\operatorname{diag}(4,2)$. By Eckart-Young, the nearest rank-1 matrix to a diagonal matrix in the Frobenius norm is obtained by keeping only the largest singular value, $\operatorname{diag}(4,0)$, giving error $\sqrt{0^2 + 2^2} = 2$. Concretely, the rank-1 approximation is $4u_1v_1^\top = \begin{bmatrix}2&2\\2&2\end{bmatrix}$ and $A - A_1 = \begin{bmatrix}1&-1\\-1&1\end{bmatrix}$ has Frobenius norm $\sqrt{1+1+1+1} = 2$.
>
> **Why:** Orthogonal transformations preserve Frobenius and spectral norms, so the problem reduces to approximating a diagonal matrix with nonnegative diagonal; dropping the smallest singular values minimizes the remaining sum of squares.

### Question 6

A colleague wants to adapt a $d \times k = 4096 \times 4096$ weight matrix with rank $r = 16$ LoRA. How many trainable parameters does LoRA add, and what fraction of the full matrix is that? Why does LoRA initialize $B = 0$?

> [!success]- Show solution
> **Answer:** LoRA adds $r(d+k) = 16 \times 8192 = 131{,}072$ trainable parameters versus $d k = 16{,}777{,}216$ for the full matrix, a fraction of $131{,}072 / 16{,}777{,}216 \approx 0.0078$, i.e. about $0.78\%$ (a 128-fold reduction). Initializing $B = 0$ makes $\Delta W = BA = 0$ at the start of training, so the adapted model reproduces exactly the pretrained model's outputs before any gradient step, ensuring stable fine-tuning starts from the pretrained function rather than a random perturbation [2].
>
> **Why:** The factorization $\Delta W = BA$ with $B \in \mathbb R^{d\times r}$ and $A \in \mathbb R^{r\times k}$ has rank at most $r$; parameter count scales linearly with $r$ instead of quadratically with dimension, and zero-init preserves the base model at step zero.

### Question 7

`np.linalg.inv(X.T @ X)` raises a `LinAlgError` or produces weights with entries of order $10^{12}$ on a design matrix whose columns are nearly collinear. Diagnose the failure with singular values and give the recommended repair.

> [!success]- Show solution
> **Answer:** Nearly collinear columns mean $X$ has a very small nonzero singular value $\sigma_{\min} \ll \sigma_{\max}$, so $X^\top X$ has eigenvalue $\sigma_{\min}^2$ and condition number $(\sigma_{\max}/\sigma_{\min})^2$, which is enormous in float64. Inverting $X^\top X$ amplifies rounding error along that direction, producing huge weights, or raises an error if the matrix is numerically singular. Repair by solving least squares directly with an SVD/QR-based routine (`np.linalg.lstsq`), or by ridge regularization $(X^\top X + \lambda I)^{-1}X^\top y$ with $\lambda > 0$, which bounds the inverse eigenvalue by $1/\lambda$. Check the singular-value ratio and standardize features if the issue is only scale.
>
> **Why:** Normal equations square the condition number; SVD and regularized solvers avoid explicitly forming the ill-conditioned Gram matrix and keep the small singular direction under control.

## References

[1] Marc Peter Deisenroth, A. Aldo Faisal, Cheng Soon Ong (2020). *Mathematics for Machine Learning*. Cambridge University Press. ISBN 978-1-108-45514-5. https://mml-book.com — Chapter 4 defines determinants, traces, eigenvalues, the spectral theorem, Cholesky decomposition, SVD, low-rank approximation, the pseudoinverse, and the matrix taxonomy.

[2] Edward J. Hu, Yelong Shen, Phillip Wallis et al. (2021). *LoRA: Low-Rank Adaptation of Large Language Models*. arXiv:2106.09685. https://arxiv.org/abs/2106.09685 — introduces low-rank adaptation $\Delta W = BA$ for large language models and shows strong task performance with dramatically fewer trainable parameters.

[3] Tim Dettmers, Artidoro Pagnoni, Ari Holtzman et al. (2023). *QLoRA: Efficient Finetuning of Quantized LLMs*. arXiv:2305.14314. https://arxiv.org/abs/2305.14314 — combines 4-bit quantization of frozen base weights with LoRA adapters.

[4] Harold Hotelling (1933). *Analysis of a Complex of Statistical Variables into Principal Components*. Journal of Educational Psychology, 24(6), 417–441. — foundational formulation of principal component analysis via the eigendecomposition/SVD of covariance structure.

[5] Diederik P. Kingma, Max Welling (2013). *Auto-Encoding Variational Bayes*. arXiv:1312.6114. https://arxiv.org/abs/1312.6114 — introduces the variational autoencoder and the reparameterization trick $z = \mu + \sigma \odot \epsilon$ whose multivariate form uses the Cholesky factor of a covariance.

**Next chapter:** [[AI/01_Courses/Math_For_ML/02_Calculus_Probability_And_Optimization/01_Vector_Calculus_Jacobians_And_Backpropagation|01 — Vector calculus, Jacobians, and backpropagation]] moves from static matrix geometry to how functions and matrices change when their inputs move.
