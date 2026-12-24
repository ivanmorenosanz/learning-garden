---
type: course
domain: AI
level: intermediate
status: consolidated
sources:
  - "Deisenroth, Faisal & Ong (2020), Mathematics for Machine Learning, Chapter 1 (Introduction and Motivation) and Chapter 2 (Linear Algebra), pp. 11–69"
  - "Glorot & Bengio (2010), Understanding the difficulty of training deep feedforward neural networks, AISTATS 2010, PMLR 9, 249–256"
related:
  - "[[AI/00_MOCs/MOC_AI|AI Engineering MOC]]"
  - "[[AI/01_Courses/Math_For_ML/Math_For_ML|Mathematics for Machine Learning]]"
  - "[[AI/01_Courses/Math_For_ML/00_Study_Plan|00 — Study plan]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Mathematics_For_AI|Mathematics for AI]]"
tags:
  - ai
  - math
  - linear-algebra
  - vector-spaces
  - course
created: 2026-12-24
updated: 2026-12-24
---

# 01 — Linear algebra: vectors, spaces, and mappings

> Up: [[AI/01_Courses/Math_For_ML/Math_For_ML|Mathematics for Machine Learning]] · Theme: [[AI/01_Courses/Math_For_ML/Math_For_ML|Theme 1 — Linear Algebra and Geometry]] · Prev: [[AI/01_Courses/Math_For_ML/Math_For_ML|Course map]] · Next: [[AI/01_Courses/Math_For_ML/01_Linear_Algebra_And_Geometry/02_Analytic_Geometry_Inner_Products_And_Projections|02 — Analytic geometry, inner products, and projections]]

> [!abstract] Abstract
> Machine learning represents data as vectors and models as matrices, so the first mathematical task is to decide when a linear system has a unique solution and how linear maps act on vector spaces [1]. Deisenroth, Faisal & Ong derive these answers through Gaussian elimination, row-reduced echelon form, linear independence, basis and rank, coordinate changes, and affine subspaces [1]. The central structural result is that a linear mapping between finite-dimensional spaces is fully determined by its action on a basis, and that every matrix representation of the same map under two bases is related by similarity $A' = B^{-1}AB$ [1]. This chapter covers Chapter 1's data–model–learning framing and Chapter 2's vector-space machinery, with runnable NumPy verification and the numerical traps that appear when rank is decided by floating-point pivots.

**In one sentence:** Linear algebra turns tables of numbers into vectors and linear maps, and Gaussian elimination plus basis theory tells you whether those maps are invertible, what they preserve, and how they look in a different coordinate system.

**If you remember only one thing:** A linear system $Ax=b$ has a unique solution exactly when the columns of $A$ are linearly independent (full column rank), and every solution set is a particular solution plus the null space of $A$.

> [!info] New to vector spaces and linear mappings?
> Think of a recipe book where each ingredient amount is a coordinate. Adding two recipes adds their ingredient lists; doubling a recipe scales every amount. A matrix is a machine that transforms one ingredient list into another, and Gaussian elimination is the systematic bookkeeping that cancels one ingredient at a time until the answer is exposed. A change of basis is simply rewriting the same recipe in different units—cups instead of grams—so the physical dish is unchanged while the numbers look different.

## 1. Data, models, and learning as vectors

Machine learning has three core components: data, a model, and learning [1]. Data is converted into numerical vectors $x \in \mathbb R^D$; a model is a function or probability distribution that maps inputs to predictions; and learning optimizes model parameters so that predictions generalize to unseen data rather than merely memorizing the training set [1].

Formally, a dataset is a collection $\{x_1, \dots, x_N\}$ with $x_n \in \mathbb R^D$, stacked into a design matrix $X \in \mathbb R^{N \times D}$ whose rows are examples and columns are features. A linear model with parameters $\theta \in \mathbb R^D$ and bias $b \in \mathbb R$ scores an input as a dot product:

$$
f_\theta(x) = x^\top \theta + b.
$$

| Symbol | Meaning | Shape |
| --- | --- | --- |
| $x$ | one data point (feature vector) | $\mathbb R^D$ |
| $X$ | dataset matrix, one row per point | $\mathbb R^{N \times D}$ |
| $\theta$ | model weights | $\mathbb R^D$ |
| $b$ | scalar offset | $\mathbb R$ |
| $f_\theta(x)$ | predicted scalar output | $\mathbb R$ |

The same notation scales to deep networks: a layer is $h = \sigma(Wx + b)$ with weight matrix $W \in \mathbb R^{m \times d}$, and training seeks $W$ columns that align with informative input directions. Initialization theory already depends on this view: Glorot & Bengio analyze how the variance of $Wx$ propagates through layers and choose the fan-in/fan-out scaling of $W$ to keep activations and gradients well conditioned [2].

## 2. Systems of linear equations and Gaussian elimination

A system of $m$ linear equations in $n$ unknowns is written compactly as $Ax = b$, where $A \in \mathbb R^{m \times n}$ holds the coefficients, $x \in \mathbb R^n$ the unknowns, and $b \in \mathbb R^m$ the right-hand side. Row $i$ reads $\sum_{j=1}^n a_{ij} x_j = b_i$.

> [!note] Formal definition — system of linear equations
> A **system of linear equations** is the compact equation
>
> $$
> Ax = b, \qquad A \in \mathbb R^{m \times n},\; x \in \mathbb R^n,\; b \in \mathbb R^m.
> $$
>
> The **solution set** is $\{x \in \mathbb R^n : Ax = b\}$. If $b = 0$, the system is **homogeneous** and its solution set is $\ker A$, the null space of $A$.

Gaussian elimination operates on the augmented matrix $[A \mid b]$ using three elementary row operations that preserve the solution set: swap two rows, multiply a row by a nonzero scalar, and add a scalar multiple of one row to another [1]. The goal is **row echelon form (REF)**: every leading entry (pivot) lies to the right of the pivot above it, and all entries below a pivot are zero.

**Worked example — unique solution.** Solve

$$
\begin{aligned}
x_1 + 2x_2 &= 5,\\
3x_1 + 4x_2 &= 11.
\end{aligned}
$$

The augmented matrix starts as

$$
\left[\begin{array}{cc|c}1 & 2 & 5\\ 3 & 4 & 11\end{array}\right]
\xrightarrow{R_2 \leftarrow R_2 - 3R_1}
\left[\begin{array}{cc|c}1 & 2 & 5\\ 0 & -2 & -4\end{array}\right].
$$

Back-substitution gives $-2x_2 = -4 \Rightarrow x_2 = 2$, then $x_1 + 4 = 5 \Rightarrow x_1 = 1$. The unique solution is $x = [1, 2]^\top$.

**Worked example — infinitely many solutions.** Now solve

$$
\begin{aligned}
x_1 + x_2 &= 2,\\
2x_1 + 2x_2 &= 4.
\end{aligned}
$$

Elimination gives $\left[\begin{array}{cc|c}1&1&2\\0&0&0\end{array}\right]$. Column 1 is a pivot column and column 2 is free, so set $x_2 = t \in \mathbb R$. Then $x_1 = 2 - t$, and the solution set is the line

$$
x = \begin{bmatrix}2\\0\end{bmatrix} + t\begin{bmatrix}-1\\1\end{bmatrix}.
$$

The vector $[2,0]^\top$ is one particular solution of $Ax=b$; the direction $[-1,1]^\top$ spans $\ker A$; the general solution is particular plus homogeneous [1].

The **reduced row echelon form (RREF)** additionally scales every pivot to 1 and clears both above and below each pivot. In general, if RREF has $r$ pivot columns with indices $j_1,\dots,j_r$, the pivot variables are expressed in terms of the $n-r$ free variables, and the homogeneous solutions are obtained by setting one free variable to 1 and the rest to 0.

## 3. Vector spaces and subspaces

A vector space is the closure of vectors under addition and scalar multiplication, abstracted from geometric arrows, polynomials, audio signals, and tuples in $\mathbb R^n$ [1]. Formally, $(\mathcal V, +, \cdot)$ consists of an Abelian group $(\mathcal V, +)$ plus four scalar-multiplication axioms: distributivity over vector addition, distributivity over scalar addition, associativity of scaling, and the neutral element $1\cdot x = x$.

> [!note] Formal definition — vector space and subspace
> A **real vector space** $\mathcal V = (\mathcal V, +, \cdot)$ is a set closed under vector addition $+ : \mathcal V \times \mathcal V \to \mathcal V$ and scalar multiplication $\cdot : \mathbb R \times \mathcal V \to \mathcal V$, such that $(\mathcal V,+)$ is an Abelian group with identity $\mathbf 0$ and, for all $\lambda,\psi \in \mathbb R$ and $x,y \in \mathcal V$, $\lambda(x+y)=\lambda x+\lambda y$, $(\lambda+\psi)x=\lambda x+\psi x$, $\lambda(\psi x)=(\lambda\psi)x$, and $1x=x$.
>
> A **subspace** $\mathcal U \subseteq \mathcal V$ is a nonempty subset closed under addition and scalar multiplication; equivalently $\mathcal U$ is a vector space under the restricted operations.

The zero vector is always in every subspace, and the kernel $\ker A = \{x : Ax = 0\}$ of any matrix $A \in \mathbb R^{m\times n}$ is a subspace of $\mathbb R^n$. Every subspace of $\mathbb R^n$ is the null space of a suitable matrix [1].

> [!question]- Think first: Is the set $S = \{x \in \mathbb R^2 : x_1 + x_2 = 2\}$ a subspace of $\mathbb R^2$?
> **Solution:** No. The zero vector $[0,0]^\top$ does not satisfy $0+0=2$, and adding two points on the line gives $x_1+x_2=4$, not 2. The set is an **affine subspace** (a shifted line), not a linear subspace; Section 7 makes this precise.

## 4. Linear independence, basis, and rank

A set of vectors $x_1,\dots,x_k$ is **linearly independent** if the only scalars satisfying $\sum_{i=1}^k \lambda_i x_i = 0$ are $\lambda_i = 0$. Otherwise the set is dependent, and at least one vector is a linear combination of the others [1].

> [!note] Formal definition — linear independence and spanning set
> Vectors $x_1,\dots,x_k \in \mathcal V$ are **linearly independent** iff $\sum_{i=1}^k \lambda_i x_i = 0$ with $\lambda_i \in \mathbb R$ forces $\lambda_1=\dots=\lambda_k=0$. A set $S \subseteq \mathcal V$ **generates** $\mathcal V$ if every $v \in \mathcal V$ is a finite linear combination of vectors in $S$.

Useful counting and closure facts follow from the definition [1]. In $\mathbb R^n$, any set of more than $n$ vectors is linearly dependent, and the minimum size of a generating set is $n$. A basis is a minimal generating set: its vectors are linearly independent and span the space, so every vector $x$ has a unique coordinate representation $x = \sum_{i=1}^n \psi_i b_i$.

> [!note] Formal definition — basis and rank
> A **basis** of $\mathcal V$ is a linearly independent set that generates $\mathcal V$; if $\dim \mathcal V = n$, every basis has exactly $n$ vectors. For a matrix $A \in \mathbb R^{m \times n}$, the **rank** $\operatorname{rk}(A)$ is the maximum number of linearly independent columns (equivalently rows), and equals $\dim \operatorname{im} A$.

The **rank-nullity theorem** links the dimensions of the image and kernel:

$$
\dim \ker A + \dim \operatorname{im} A = n, \qquad \operatorname{rk}(A) = \dim \operatorname{im} A.
$$

| Symbol | Meaning |
| --- | --- |
| $A \in \mathbb R^{m\times n}$ | linear map from $\mathbb R^n$ to $\mathbb R^m$ |
| $\ker A$ | null space $\{x : Ax = 0\}$ |
| $\operatorname{im} A$ | column space $\{Ax : x \in \mathbb R^n\}$ |
| $\operatorname{rk}(A)$ | rank = number of pivot columns in RREF |

Gaussian elimination determines rank: $\operatorname{rk}(A)$ equals the number of pivots in any echelon form of $A$ [1]. For the singular matrix $A = \begin{bmatrix}1&1\\2&2\end{bmatrix}$, RREF is $\begin{bmatrix}1&1\\0&0\end{bmatrix}$, so $\operatorname{rk}(A)=1$, $\dim \ker A = 2 - 1 = 1$, and the columns are dependent because the second is the first.

> [!question]- Think first: A matrix $A \in \mathbb R^{3 \times 3}$ has three linearly independent columns. What can you say about solutions of $Ax=b$ for every $b \in \mathbb R^3$?
> **Solution:** Independence of the three columns gives full rank $\operatorname{rk}(A)=3$ and by rank-nullity $\dim \ker A = 0$. Therefore the linear map is injective, and since the codomain has dimension 3 it is also surjective; $Ax=b$ has exactly one solution for every $b$.

## 5. Linear mappings and matrix representations

A mapping $\Phi : \mathcal V \to \mathcal W$ is linear if it respects addition and scalar multiplication: $\Phi(x+y)=\Phi(x)+\Phi(y)$ and $\Phi(\lambda x)=\lambda\Phi(x)$ [1]. Once bases $B=(b_1,\dots,b_n)$ of $\mathcal V$ and $C=(c_1,\dots,c_m)$ of $\mathcal W$ are fixed, $\Phi$ is completely determined by the images $\Phi(b_j)$, which are expanded in the codomain basis:

$$
\Phi(b_j) = \sum_{i=1}^m a_{ij} c_i, \qquad j = 1,\dots,n.
$$

The scalars $a_{ij}$ form the matrix $A_{\Phi} \in \mathbb R^{m \times n}$, and acting on coordinates is $\hat y = A_\Phi \hat x$. Composition corresponds to matrix multiplication: if $\Psi : \mathcal U \to \mathcal V$ has matrix $B_\Psi$ and $\Phi : \mathcal V \to \mathcal W$ has $A_\Phi$ in compatible bases, then $(\Phi \circ \Psi)$ has matrix $A_\Phi B_\Psi$ [1].

| Symbol | Meaning | Shape |
| --- | --- | --- |
| $\Phi : \mathcal V \to \mathcal W$ | linear map | — |
| $B = (b_1,\dots,b_n)$ | basis of domain $\mathcal V$ | $n$ vectors |
| $C = (c_1,\dots,c_m)$ | basis of codomain $\mathcal W$ | $m$ vectors |
| $A_\Phi$ | matrix of $\Phi$ in bases $B,C$ | $\mathbb R^{m\times n}$ |
| $A_\Phi B_\Psi$ | matrix of $\Phi \circ \Psi$ | $\mathbb R^{m\times k}$ |

Injectivity, surjectivity, and invertibility have rank characterizations: $\Phi$ is injective iff $\ker \Phi = \{0\}$; surjective iff $\operatorname{im}\Phi = \mathcal W$; bijective iff both hold, which for square matrices is equivalent to $\operatorname{rk}(A)=n$ and existence of $A^{-1}$ with $A A^{-1} = A^{-1} A = I$.

```mermaid
flowchart LR
    X["Coordinates x in R^n"] --> B["Basis B and change matrix B_inv"] --> Y["Coordinates x_hat in basis B"]
    Y --> A["Matrix A_Phi maps x_hat to y_hat"] --> Z["Coordinates y_hat in codomain basis C"]
    Z --> C["Basis C change matrix C"] --> W["Coordinates y in R^m"]
```

*Figure 1: A linear map between abstract vector spaces factors into coordinate extraction, matrix multiplication in the chosen bases, and coordinate reconstruction in the codomain [1].*

## 6. Change of basis and similarity

Suppose $B = (b_1,\dots,b_n)$ is a basis of $\mathbb R^n$ and the matrix $\mathbf B = [b_1,\dots,b_n]$ collects the basis vectors as columns. The coordinate vector $\hat x$ of $x$ in basis $B$ satisfies

$$
x = \mathbf B \hat x \qquad\Longleftrightarrow\qquad \hat x = \mathbf B^{-1} x.
$$

If the same linear map $\Phi$ is represented by $A$ in the standard basis and by $A'$ in basis $B$, then applying $\Phi$ directly and applying it in coordinates must agree: $A'\hat x = \widehat{Ax} = \mathbf B^{-1} A \mathbf B \hat x$ for all $\hat x$. Hence $A' = \mathbf B^{-1} A \mathbf B$; such matrices are called **similar**, and they share eigenvalues, determinant, trace, and rank [1].

**Worked example — change of basis.** Let $\Phi(x) = Ax$ with $A = \begin{bmatrix}2&1\\1&2\end{bmatrix}$, and let $B = (b_1,b_2)$ with $b_1=[1,1]^\top$, $b_2=[1,-1]^\top$. Then $\mathbf B = \begin{bmatrix}1&1\\1&-1\end{bmatrix}$ and $\mathbf B^{-1}=\frac12\mathbf B$. Direct computation gives

$$
A b_1 = \begin{bmatrix}3\\3\end{bmatrix} = 3 b_1, \qquad A b_2 = \begin{bmatrix}1\\-1\end{bmatrix} = 1 b_2,
$$

so in basis $B$ the matrix is diagonal: $A' = \mathbf B^{-1} A \mathbf B = \begin{bmatrix}3&0\\0&1\end{bmatrix}$. The new basis vectors are eigenvectors of $A$, which is exactly the diagonalization strategy developed in [[AI/01_Courses/Math_For_ML/01_Linear_Algebra_And_Geometry/03_Matrix_Decompositions_Eigen_SVD_And_Cholesky|03 — Matrix decompositions: eigen, SVD, and Cholesky]].

> [!question]- Think first: Two matrices are similar if $A' = S^{-1} A S$. Can a similarity change transform a singular matrix into an invertible one?
> **Solution:** No. Similar matrices share rank, determinant, and kernel dimension: $\dim\ker(S^{-1}AS)=\dim\ker(AS)=\dim\ker A$ because $S^{-1}$ and $S$ are invertible. A zero determinant remains zero, so singularity is basis-invariant.

## 7. Affine subspaces and solution geometry

Solutions of an inhomogeneous system $Ax = b$ are never a linear subspace when $b \neq 0$; they form an **affine subspace**. Given a particular solution $x_0$ with $A x_0 = b$ and the subspace $\mathcal U = \ker A$, the solution set is the translated set

$$
x_0 + \mathcal U := \{x_0 + u : u \in \mathcal U\}.
$$

Conversely, any affine subspace $x_0 + \mathcal U$ is the solution set of a linear system whose coefficient matrix has null space $\mathcal U$. In machine learning, affine subspaces describe the span of a linear layer plus bias, and the set of parameters consistent with a set of linear observations [1].

| Concept | Linear system view | Geometric view | ML use |
| --- | --- | --- | --- |
| Linear subspace $\mathcal U$ | $\ker A$ for some $A$ | flat set through the origin | weight directions, null space, low-rank structure |
| Affine subspace $x_0 + \mathcal U$ | solution set of $Ax=b$ | shifted flat set | bias-augmented layers, constrained parameters |
| Basis | independent generating set | coordinate axes | feature axes, weight columns |
| Rank | number of pivots in RREF | dimension of image | capacity, redundancy, rank deficiency |

*Table 1: Linear versus affine subspaces, their system-theoretic and geometric interpretations, and their machine-learning roles [1].*

## 8. Numerical implementation in NumPy

The RREF algorithm is short enough to verify the book's hand calculations and to expose floating-point issues. The snippet below constructs a random matrix with rank 2 from a $3 \times 3$ product, computes its rank, solves a full-rank system, and verifies the change-of-basis identity from the worked example.

```python
import numpy as np

def rref(M, tol=1e-10):
    A = M.astype(float).copy()
    rows, cols = A.shape
    pivots = []
    r = 0
    for c in range(cols):
        if r >= rows:
            break
        p = r + np.argmax(np.abs(A[r:, c]))
        if abs(A[p, c]) < tol:
            continue
        A[[r, p]] = A[[p, r]]
        A[r] = A[r] / A[r, c]
        for i in range(rows):
            if i != r and abs(A[i, c]) > tol:
                A[i] -= A[i, c] * A[r]
        pivots.append(c)
        r += 1
    return A, pivots

# Full-rank system Ax = b
A = np.array([[1., 2.], [3., 4.]])
b = np.array([5., 11.])
x = np.linalg.solve(A, b)
assert np.allclose(x, [1., 2.])
print("solution:", x)

# Singular system and rank
S = np.array([[1., 1.], [2., 2.]])
R, piv = rref(S)
print("RREF:\n", R, "pivots:", piv, "rank:", np.linalg.matrix_rank(S))

# Change of basis: A' = B^{-1} A B
A2 = np.array([[2., 1.], [1., 2.]])
B = np.array([[1., 1.], [1., -1.]])
A_prime = np.linalg.inv(B) @ A2 @ B
print("A' =\n", np.round(A_prime, 6))
assert np.allclose(A_prime, np.diag([3., 1.]))
```

> [!warning] Technical rigor note
> In exact arithmetic Gaussian elimination with any nonzero pivot is valid, but in floating-point arithmetic dividing by a tiny pivot amplifies rounding error. Production libraries use partial pivoting (choose the largest-magnitude entry in the current column) or LU with pivoting, and they never compute matrix rank by comparing entries to an exact zero. `np.linalg.matrix_rank` thresholds singular values relative to the largest singular value; when features have wildly different scales this threshold can zero out genuinely informative directions, so center/scale features or inspect the singular-value spectrum before trusting a rank call. Also avoid forming $A^{-1}$ explicitly to solve $Ax=b$; use `np.linalg.solve` or an LU/QR factorization so the residual is minimized numerically.

**Bad:**

```text
rank(A) == n  checked by testing det(A) != 0.0 in float64
```

**Good:**

```text
rank from an SVD (np.linalg.matrix_rank) with a scale-aware tolerance,
and solve linear systems with np.linalg.solve or a factorization.
```

## Key takeaways

- Data points are vectors $x \in \mathbb R^D$, datasets are matrices $X \in \mathbb R^{N\times D}$, and models are linear maps or nonlinear compositions of them [1].
- Gaussian elimination uses row swaps, row scaling, and row addition to reach ref/RREF without changing the solution set.
- A consistent system has either a unique solution (all columns pivot) or infinitely many solutions parameterized as particular plus null-space directions when free variables exist.
- A vector space is an Abelian group closed under scalar multiplication; subspaces are nonempty subsets closed under both operations, and every null space is a subspace.
- Vectors are linearly independent when $\sum_i \lambda_i x_i = 0$ has only the trivial solution; a basis is an independent generating set; rank is the image dimension and obeys $\dim\ker A + \operatorname{rk}(A) = n$.
- A linear map is fully determined by the images of a basis; composition is matrix multiplication; changing basis transforms the matrix by similarity $A' = B^{-1}AB$.
- Solutions of $Ax=b$ with $b\neq 0$ form an affine subspace $x_0 + \ker A$; they become a linear subspace only when $b=0$.
- Prefer `np.linalg.solve` and SVD-based rank over explicit inverses and determinant sign tests in floating-point code.

## Chapter exam

Pass bar: answer at least 6 of 7 correctly using only pen, paper, and a bare Python interpreter, without consulting this note or an AI; cite the relevant formula or theorem for each answer. A full pass links back to [[AI/01_Courses/Math_For_ML/00_Study_Plan|00 — Study plan]] Day 1.

### Question 1

Solve by Gaussian elimination and give the general solution in parametric form:

$$
\begin{aligned}
x_1 + 2x_2 + x_3 &= 4,\\
2x_1 + 4x_2 + 2x_3 &= 8,\\
x_2 - x_3 &= 1.
\end{aligned}
$$

> [!success]- Show solution
> **Answer:** The RREF is obtained after subtracting twice row 1 from row 2, which makes row 2 all zeros; swap if needed and eliminate the remaining coefficients. The pivot variables are $x_1,x_2$, the free variable is $x_3=t$, giving $x_2 = 1+t$ and $x_1 = 4 - 2(1+t) - t = 2 - 3t$. The solution set is
>
> $$x = \begin{bmatrix}2\\1\\0\end{bmatrix} + t\begin{bmatrix}-3\\1\\1\end{bmatrix}.$$
>
> **Why:** Row 2 is a dependent duplicate of row 1, so the rank is 2 and the nullity is $3-2=1$; the parametric form separates one particular solution from the one-dimensional null space.

### Question 2

For $A = \begin{bmatrix}1&2&3\\2&4&6\\0&1&1\end{bmatrix}$, determine $\operatorname{rk}(A)$ and $\dim\ker A$ without computing a determinant, and characterize the image of the map $x \mapsto Ax$.

> [!success]- Show solution
> **Answer:** Row 2 equals $2$ times row 1, so eliminate it; rows 1 and 3 are independent because row 3 has a nonzero second entry not proportional to row 1. Thus $\operatorname{rk}(A) = 2$ and $\dim\ker A = 3 - 2 = 1$. The image is a 2-dimensional subspace of $\mathbb R^3$, i.e. a plane spanned by the first and third columns, $[1,2,0]^\top$ and $[3,6,1]^\top$.
>
> **Why:** Rank-nullity ties domain dimension 3 to image dimension 2 plus kernel dimension 1; the duplicate row signals linear dependence but does not by itself prove the other rows are independent.

### Question 3

Let $x_1 = [1,0,0]^\top$, $x_2 = [1,1,0]^\top$, $x_3 = [1,1,1]^\top$. Are they linearly independent? If $B = (x_1,x_2,x_3)$ is a basis, express $v = [2,3,1]^\top$ in this basis.

> [!success]- Show solution
> **Answer:** The matrix $X = [x_1\ x_2\ x_3]$ is lower triangular with diagonal entries $1,1,1$, so $\det X = 1 \neq 0$ and the vectors are independent. Solve $X\hat v = v$ by back-substitution: $\hat v_3 = 1$, $\hat v_2 + 1 = 3 \Rightarrow \hat v_2 = 2$, $\hat v_1 + 2 + 1 = 2 \Rightarrow \hat v_1 = -1$. Thus $\hat v = [-1, 2, 1]^\top$ and $v = -x_1 + 2x_2 + x_3$.
>
> **Why:** The columns of $X$ are the basis vectors, so the coordinate vector $\hat v = X^{-1}v$ gives the unique coefficients of $v$; triangular structure makes back-substitution cheap.

### Question 4

A $4 \times 4$ matrix $A$ has $\ker A = \{0\}$. Prove that $Ax = b$ has a unique solution for every $b \in \mathbb R^4$, and state the rank of $A$.

> [!success]- Show solution
> **Answer:** $\ker A = \{0\}$ means the linear map is injective. For an endomorphism of $\mathbb R^4$, injectivity implies surjectivity by rank-nullity: $\dim\operatorname{im} A = 4 - \dim\ker A = 4$. Since $\operatorname{im} A = \mathbb R^4$, every $b$ is attained, and injectivity makes the preimage unique. Therefore $\operatorname{rk}(A)=4$ and $A$ is invertible.
>
> **Why:** For square matrices, full rank, trivial kernel, trivial cokernel, and invertibility are equivalent; rank-nullity formalizes the dimension count that prevents an injective map on a finite-dimensional space from missing any direction.

### Question 5

Let $A = \begin{bmatrix}2&1\\1&2\end{bmatrix}$ and $B = \begin{bmatrix}1&1\\1&-1\end{bmatrix}$. Compute $A' = B^{-1} A B$ and explain geometrically why the result is diagonal.

> [!success]- Show solution
> **Answer:** The columns of $B$ are $b_1=[1,1]^\top$ and $b_2=[1,-1]^\top$, and $B$ is symmetric with $B^2 = 2I$, so $B^{-1} = \frac12 B$. Multiplying gives $AB = \begin{bmatrix}3&1\\3&-1\end{bmatrix}$ and $A' = B^{-1}(AB) = \frac12 B(AB) = \frac12\begin{bmatrix}6&0\\0&2\end{bmatrix} = \begin{bmatrix}3&0\\0&1\end{bmatrix}$.
>
> **Why:** The columns of $B$ satisfy $A b_1 = 3b_1$ and $A b_2 = 1b_2$, so they are eigenvectors of $A$; in the eigenbasis the map only stretches each axis and the matrix is diagonal with eigenvalues 3 and 1.

### Question 6

Explain the difference between a subspace and an affine subspace using the solution sets of $Ax=0$ and $Ax=b$, and give one machine-learning example of each.

> [!success]- Show solution
> **Answer:** $\{x : Ax=0\}=\ker A$ always contains $0$, is closed under addition and scaling, and is therefore a linear subspace; it is the set of homogeneous parameter directions that leave the model output unchanged. When $b\neq 0$, the solution set is a coset $x_0+\ker A$ that does not contain $0$, so it is an affine subspace: a linear subspace shifted by a particular solution. A machine-learning example of a linear subspace is the set of weight perturbations $\Delta w$ that produce zero change in a linear layer's output for all inputs; an affine subspace example is the set of bias-augmented weight vectors mapping fixed inputs to fixed targets, which is a shifted solution set.
>
> **Why:** Closure under addition fails for affine sets because the sum of two solutions has right-hand side $2b$ not $b$; the linear part is always the kernel of the same coefficient matrix.

### Question 7

A colleague computes the rank of a $1000 \times 50$ feature matrix with `np.linalg.matrix_rank` and gets 50, then adds a duplicate column and gets 50 again, and concludes "the duplicate column is harmless." Critique this reasoning and give the correct check.

> [!success]- Show solution
> **Answer:** The conclusion confuses numerical rank with statistical redundancy. The rank is unchanged at 50 because the added column lies in the span of the existing columns—by definition rank cannot increase by adding a dependent column. Harmless is false if the duplicate causes near-collinearity in the normal equations: $X^\top X$ becomes singular, weights are non-identifiable, and inference is unstable. The correct check compares singular values of the centered design matrix, inspects the condition number, and checks variance-inflation or uses ridge/regularization; the rank count alone only reports how many independent directions exist, not whether the inverse problem is well conditioned.
>
> **Why:** Rank is exact in theory but scale- and tolerance-dependent in floating point, and a rank-deficient design has infinitely many least-squares solutions with identical training loss but different generalization behavior.

## References

[1] Marc Peter Deisenroth, A. Aldo Faisal, Cheng Soon Ong (2020). *Mathematics for Machine Learning*. Cambridge University Press. ISBN 978-1-108-45514-5. https://mml-book.com — Chapters 1–2 define data-as-vectors, systems of linear equations, Gaussian elimination, vector spaces, linear independence, basis and rank, linear mappings, change of basis, and affine subspaces.

[2] Xavier Glorot, Yoshua Bengio (2010). *Understanding the difficulty of training deep feedforward neural networks*. AISTATS 2010, PMLR 9, 249–256. — analyzes activation and gradient variance through linear layers to motivate variance-preserving weight initialization.

[3] Ian Goodfellow, Yoshua Bengio, Aaron Courville (2016). *Deep Learning*. MIT Press. ISBN 978-0-262-03561-3. — standard reference for the linear-algebraic conventions and numerical linear algebra advice used in modern deep learning.

**Next chapter:** [[AI/01_Courses/Math_For_ML/01_Linear_Algebra_And_Geometry/02_Analytic_Geometry_Inner_Products_And_Projections|02 — Analytic geometry: inner products and projections]] equips these vector spaces with lengths, angles, and orthogonal projections.
