---
type: course
domain: AI
level: intermediate
status: consolidated
sources:
  - "Deisenroth, Faisal & Ong (2020), Mathematics for Machine Learning, Ch. 12 — Classification with Support Vector Machines"
  - "Corinna Cortes, Vladimir Vapnik (1995), Support-Vector Networks"
  - "Arthur Jacot, Franck Gabriel, Clément Hongler (2018), Neural Tangent Kernel: Convergence and Generalization in Neural Networks"
  - "Stephen Boyd, Lieven Vandenberghe (2004), Convex Optimization"
related:
  - "[[AI/01_Courses/Math_For_ML/Math_For_ML|Mathematics for Machine Learning]]"
  - "[[AI/01_Courses/Math_For_ML/00_Study_Plan|00_Study_Plan]]"
  - "[[AI/01_Courses/Math_For_ML/03_Central_ML_Problems/03_Density_Estimation_With_GMMs_And_EM|03 — Density estimation, Gaussian mixture models, and EM]]"
  - "[[AI/01_Courses/Math_For_ML/03_Central_ML_Problems/05_Bayesian_Linear_Regression_And_Marginal_Likelihood|05 — Bayesian linear regression and marginal likelihood]]"
  - "[[AI/01_Courses/Math_For_ML/02_Calculus_Probability_And_Optimization/03_Continuous_Optimization_Lagrange_And_Convexity|03 — Continuous optimization, Lagrange multipliers, and convexity]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Classical_ML_And_Evaluation|Classical ML and evaluation]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Mathematics_For_AI|Mathematics for AI]]"
tags:
  - ai
  - math
  - support-vector-machine
  - kernels
  - convex-optimization
  - kkt-conditions
  - classification
  - course
created: 2026-12-24
updated: 2026-12-24
---

# 04 — Support vector machines and kernel methods

> Up: [[AI/01_Courses/Math_For_ML/Math_For_ML|Mathematics for Machine Learning]] · Theme: [[AI/01_Courses/Math_For_ML/Math_For_ML|Theme 3 — Central ML problems]] · Prev: [[AI/01_Courses/Math_For_ML/03_Central_ML_Problems/03_Density_Estimation_With_GMMs_And_EM|03 — Density estimation, Gaussian mixture models, and EM]] · Next: [[AI/01_Courses/Math_For_ML/03_Central_ML_Problems/05_Bayesian_Linear_Regression_And_Marginal_Likelihood|05 — Bayesian linear regression and marginal likelihood]]

> [!abstract] Abstract
> Binary classification can be approached geometrically rather than probabilistically: among all hyperplanes that separate two labeled classes, the support vector machine (SVM) selects the one with the largest margin [1][2]. Maximizing the geometric margin $2/\lVert \mathbf{w}\rVert$ yields a convex quadratic program whose soft-margin extension introduces per-example slack variables, and eliminating the slacks exposes regularized empirical risk minimization with the hinge loss [1]. Applying Lagrange duality converts the $D + 1$ primal variables into $N$ dual multipliers constrained to a box, where the optimal weight vector is a sparse combination of support vectors and the data enter only through pairwise inner products [1][2]. Replacing those inner products with a symmetric positive semidefinite kernel $k(\mathbf{x}_i, \mathbf{x}_j)$ produces nonlinear decision boundaries while preserving convexity, a construction that also connects to infinite-width neural networks through the neural tangent kernel [3].

**In one sentence:** An SVM maximizes the geometric margin between classes through a convex quadratic program whose Lagrangian dual depends on data only through inner products, so replacing those inner products by valid kernels yields nonlinear maximum-margin classifiers.

**If you remember only one thing:** Only support vectors with $\alpha_n > 0$ determine the hyperplane; the dual objective $\frac{1}{2}\sum_{ij} y_i y_j \alpha_i \alpha_j k(\mathbf{x}_i, \mathbf{x}_j) - \sum_i \alpha_i$ can be solved without ever constructing the feature map $\phi(\mathbf{x})$.

> [!info] New to margins and kernels?
> Imagine two neighborhoods separated by a street, with houses of class $+1$ on one side and class $-1$ on the other. Many streets separate them, but the safest street is the widest boulevard: it keeps the largest possible buffer from the nearest house of each side. Those nearest houses are the support vectors; moving any far-away house does not shift the boulevard at all. Now imagine the two neighborhoods are not linearly separable in the original map because one class wraps around the other. A kernel is a clever distance ruler that computes inner products as if the map had been folded into a higher-dimensional curved surface where a straight boulevard exists, without ever building that surface explicitly.

```mermaid
flowchart TD
  X["Labeled data (x_n, y_n), y_n in {-1, +1}"] --> H["Hyperplane f(x) = <w, x> + b"]
  H --> M["Geometric margin 2 / ||w||"]
  M --> P["Hard-margin primal: min 1/2 ||w||^2 s.t. y_n f(x_n) >= 1"]
  P --> S["Soft-margin primal: slacks xi_n >= 0, penalty C"]
  S --> HINGE["Equivalent unconstrained objective: 1/2 ||w||^2 + C sum hinge(y_n f(x_n))"]
  P --> L["Lagrangian with multipliers alpha_n >= 0, gamma_n >= 0"]
  L --> D["Dual QP: maximize sum alpha_n - 1/2 sum y_i y_j alpha_i alpha_j <x_i, x_j>"]
  D --> KKT["KKT: 0 <= alpha_n <= C, sum y_n alpha_n = 0"]
  KKT --> SV["Support vectors alpha_n > 0; w = sum alpha_n y_n x_n"]
  D --> KER["Kernel trick: replace <x_i, x_j> by k(x_i, x_j)"]
  KER --> DEC["Decision f(x) = sum alpha_n y_n k(x_n, x) + b"]
  KER --> NTK["Neural tangent kernel: infinite-width network as kernel [3]"]
```

*Figure 1: The full SVM roadmap from the geometric margin to the primal quadratic program, the Lagrangian dual, KKT conditions, support vectors, and the kernelized decision function.*

## 1. Separating hyperplanes and the two notions of margin

Given training pairs $\{(\mathbf{x}_n, y_n)\}_{n=1}^{N}$ with $\mathbf{x}_n \in \mathbb{R}^D$ and binary labels $y_n \in \{+1, -1\}$, a linear classifier is defined by an affine function

$$
f(\mathbf{x}) = \langle \mathbf{w}, \mathbf{x} \rangle + b, \qquad \hat{y}(\mathbf{x}) = \operatorname{sign}(f(\mathbf{x})),
$$

where $\mathbf{w} \in \mathbb{R}^D$ is the normal vector of the hyperplane and $b \in \mathbb{R}$ is the intercept [1]. The hyperplane itself is the affine set $\{\mathbf{x} \in \mathbb{R}^D : \langle \mathbf{w}, \mathbf{x} \rangle + b = 0\}$. For any two points $\mathbf{x}_a, \mathbf{x}_b$ on the hyperplane, $\langle \mathbf{w}, \mathbf{x}_a - \mathbf{x}_b \rangle = f(\mathbf{x}_a) - f(\mathbf{x}_b) = 0$, which proves $\mathbf{w}$ is orthogonal to every direction inside the hyperplane [1].

Correct classification requires $y_n f(\mathbf{x}_n) > 0$ for every training example, summarized as $y_n(\langle \mathbf{w}, \mathbf{x}_n \rangle + b) \ge 0$. This condition alone admits infinitely many separating hyperplanes when the data are linearly separable [1]. The SVM chooses the unique maximum-margin separator using the orthogonal projection of a point onto the hyperplane.

**Geometric margin derivation.** Let $\mathbf{x}_a$ lie on the positive side and let $\mathbf{x}_a'$ be its orthogonal projection onto the hyperplane. Because $\mathbf{w}/\lVert \mathbf{w}\rVert$ is a unit normal, vector addition gives

$$
\mathbf{x}_a = \mathbf{x}_a' + r\,\frac{\mathbf{w}}{\lVert \mathbf{w}\rVert},
$$

where $r > 0$ is the Euclidean distance from $\mathbf{x}_a$ to the hyperplane. Substituting into the hyperplane equation $\langle \mathbf{w}, \mathbf{x}_a' \rangle + b = 0$ yields

$$
\langle \mathbf{w}, \mathbf{x}_a \rangle + b - r\frac{\langle \mathbf{w}, \mathbf{w} \rangle}{\lVert \mathbf{w} \rVert} = 0 \quad \Longrightarrow \quad \langle \mathbf{w}, \mathbf{x}_a \rangle + b = r\lVert \mathbf{w}\rVert,
$$

and therefore the distance from any point to the hyperplane is

$$
r(\mathbf{x}) = \frac{\langle \mathbf{w}, \mathbf{x} \rangle + b}{\lVert \mathbf{w} \rVert}, \qquad \text{signed geometric margin of example } n:\quad \gamma_n = \frac{y_n(\langle \mathbf{w}, \mathbf{x}_n \rangle + b)}{\lVert \mathbf{w} \rVert}.
$$

The **functional margin** is the unscaled numerator $\hat{\gamma}_n = y_n(\langle \mathbf{w}, \mathbf{x}_n \rangle + b)$ [1]. It depends on the arbitrary scaling of $(\mathbf{w}, b)$, whereas the geometric margin is scale-invariant. Because only the direction of $\mathbf{w}$ matters, one can either normalize $\lVert \mathbf{w} \rVert = 1$ and maximize $r$ subject to $y_n f(\mathbf{x}_n) \ge r$, or fix the scale so that the closest points satisfy $y_n f(\mathbf{x}_n) = 1$; rescaling $\mathbf{w} \to \mathbf{w}/r$ and $b \to b/r$ maps one formulation to the other [1]. The total **margin width** between the two classes is $2/\lVert \mathbf{w} \rVert$, with the closest points lying at distance $1/\lVert \mathbf{w} \rVert$ on each side.

*Table 1: Functional versus geometric margin [1].*

| Quantity | Definition | Scale dependence | Role in SVM |
|---|---|---|---|
| Functional margin | $\hat{\gamma}_n = y_n(\langle \mathbf{w}, \mathbf{x}_n \rangle + b)$ | Changes under $(\mathbf{w}, b) \mapsto (c\mathbf{w}, cb)$ | Constraint is normalized to $\hat{\gamma}_n \ge 1$ |
| Geometric margin | $\gamma_n = y_n(\langle \mathbf{w}, \mathbf{x}_n \rangle + b)/\lVert \mathbf{w} \rVert$ | Invariant to nonzero rescaling | True Euclidean distance to hyperplane |
| Dataset margin | $\min_n \gamma_n = 1/\lVert \mathbf{w} \rVert$ at optimum | Invariant | Maximized by minimizing $\lVert \mathbf{w} \rVert^2$ |
| Total width | $2/\lVert \mathbf{w} \rVert$ | Invariant | The quantity the hard-margin SVM maximizes |

> [!question]- Think first: Why can we set the right-hand side of the margin constraints to exactly $1$ without changing the set of reachable classifiers?
> **Solution:** If a separating classifier has margin $r > 0$, then $y_n(\langle \mathbf{w}, \mathbf{x}_n \rangle + b) \ge r$ for all $n$. Dividing both sides by $r$ and defining $\mathbf{w}' = \mathbf{w}/r$, $b' = b/r$ gives $y_n(\langle \mathbf{w}', \mathbf{x}_n \rangle + b') \ge 1$. Scaling does not change the decision boundary or predictions, only the norms of the parameters, so fixing the margin to $1$ is a harmless normalization.
>
> **Why:** A hyperplane is defined up to a positive scalar multiple; using that freedom to pin the closest points at functional margin $1$ turns an arbitrary constraint threshold into a convex quadratic objective in $\mathbf{w}$.

## 2. Primal SVM: hard margin, soft margin, and hinge loss

**Hard-margin SVM.** Maximizing $1/\lVert \mathbf{w} \rVert$ is equivalent to minimizing $\frac{1}{2}\lVert \mathbf{w} \rVert^2$, which leads to the convex quadratic program [1]

$$
\min_{\mathbf{w}, b} \frac{1}{2}\lVert \mathbf{w} \rVert^2 \quad \text{subject to} \quad y_n(\langle \mathbf{w}, \mathbf{x}_n \rangle + b) \ge 1, \quad n = 1, \dots, N.
$$

The word "hard" signals that no example may enter the margin or be misclassified. When data overlap, this program is infeasible.

**Soft-margin SVM.** Introduce one slack variable $\xi_n \ge 0$ per example that measures the allowed violation of the margin [1]:

$$
\min_{\mathbf{w}, b, \boldsymbol{\xi}} \frac{1}{2}\lVert \mathbf{w} \rVert^2 + C\sum_{n=1}^{N}\xi_n \quad \text{subject to} \quad y_n(\langle \mathbf{w}, \mathbf{x}_n \rangle + b) \ge 1 - \xi_n, \quad \xi_n \ge 0.
$$

The regularization parameter $C > 0$ trades margin width against total slack: a large $C$ penalizes violations heavily and approaches the hard-margin solution, while a small $C$ allows more violations for a wider margin [1]. Notice that $\mathbf{w}$ is regularized but $b$ is not.

**Hinge-loss equivalence.** Define $t_n = y_n(\langle \mathbf{w}, \mathbf{x}_n \rangle + b)$ and $\ell_{\text{hinge}}(t) = \max\{0, 1 - t\}$. The soft-margin SVM is equivalent to the unconstrained regularized empirical-risk problem

$$
\min_{\mathbf{w}, b} \frac{1}{2}\lVert \mathbf{w} \rVert^2 + C\sum_{n=1}^{N} \max\{0, 1 - t_n\}.
$$

*Proof.* For a fixed $t$, $\min_{\xi} \xi$ subject to $\xi \ge 0$ and $\xi \ge 1 - t$ has optimum $\xi^* = \max\{0, 1 - t\}$. Substituting this optimal slack into the soft-margin objective and using the constraint $t_n \ge 1 - \xi_n$ gives exactly the hinge objective; conversely, any feasible $(\mathbf{w}, b, \boldsymbol{\xi})$ can be improved or matched by setting $\xi_n = \max\{0, 1 - t_n\}$. $\square$

The hinge loss is a convex upper bound on the zero-one loss $\mathbf{1}(t \le 0)$ and is differentiable everywhere except at the kink $t = 1$ [1]. It is zero for points correctly classified beyond the margin, grows linearly for violations, and its subgradient is

$$
g(t) = \begin{cases} -1 & t < 1, \\ [-1, 0] & t = 1, \\ 0 & t > 1. \end{cases}
$$

*Table 2: Hard-margin versus soft-margin SVM [1].*

| Property | Hard-margin SVM | Soft-margin SVM |
|---|---|---|
| Constraints | $y_n f(\mathbf{x}_n) \ge 1$ | $y_n f(\mathbf{x}_n) \ge 1 - \xi_n$, $\xi_n \ge 0$ |
| Extra variables | None | Slacks $\xi_1, \dots, \xi_N$ |
| Feasibility | Only linearly separable data | Any dataset for $C > 0$ |
| Objective | $\frac{1}{2}\lVert \mathbf{w} \rVert^2$ | $\frac{1}{2}\lVert \mathbf{w} \rVert^2 + C\sum_n \xi_n$ |
| Loss view | Hinge limit with $C \to \infty$ | Regularized hinge loss |
| Margin width | $2/\lVert \mathbf{w} \rVert$ | $2/\lVert \mathbf{w} \rVert$, shrunk by outliers |

## 3. Lagrangian duality, KKT conditions, and support vectors

The soft-margin primal is convex with linear constraints, so strong duality holds under Slater's condition whenever a strictly feasible point exists [1][4]. Introduce multipliers $\alpha_n \ge 0$ for the margin constraints and $\gamma_n \ge 0$ for the slack nonnegativity constraints. The Lagrangian is

$$
\mathcal{L}(\mathbf{w}, b, \boldsymbol{\xi}, \boldsymbol{\alpha}, \boldsymbol{\gamma}) = \frac{1}{2}\lVert \mathbf{w} \rVert^2 + C\sum_{n=1}^{N}\xi_n - \sum_{n=1}^{N}\alpha_n\left(y_n(\langle \mathbf{w}, \mathbf{x}_n \rangle + b) - 1 + \xi_n\right) - \sum_{n=1}^{N}\gamma_n\xi_n.
$$

Stationarity with respect to the primal variables yields

$$
\frac{\partial \mathcal{L}}{\partial \mathbf{w}} = \mathbf{0} \;\Rightarrow\; \mathbf{w} = \sum_{n=1}^{N} \alpha_n y_n \mathbf{x}_n,
$$

$$
\frac{\partial \mathcal{L}}{\partial b} = 0 \;\Rightarrow\; \sum_{n=1}^{N} \alpha_n y_n = 0,
$$

$$
\frac{\partial \mathcal{L}}{\partial \xi_n} = 0 \;\Rightarrow\; C - \alpha_n - \gamma_n = 0 \;\Rightarrow\; 0 \le \alpha_n \le C.
$$

The first equation is an instance of the **representer theorem**: the optimal weight vector lies in the span of the training examples [1]. Substituting these relations back into $\mathcal{L}$ eliminates $\mathbf{w}$, $b$, and $\boldsymbol{\xi}$ and yields the dual quadratic program

$$
\min_{\boldsymbol{\alpha}} \frac{1}{2}\sum_{i=1}^{N}\sum_{j=1}^{N} y_i y_j \alpha_i \alpha_j \langle \mathbf{x}_i, \mathbf{x}_j \rangle - \sum_{i=1}^{N}\alpha_i
$$

$$
\text{subject to} \quad \sum_{i=1}^{N}\alpha_i y_i = 0, \qquad 0 \le \alpha_i \le C.
$$

The nonnegativity $\alpha_i \ge 0$ comes from Lagrange multipliers of inequality constraints; the upper bound $\alpha_i \le C$ follows from $\gamma_i = C - \alpha_i \ge 0$ [1]. The dual has $N$ variables inside a box, whereas the primal has $D + 1$ parameters.

**KKT conditions and support vectors.** At the optimum, complementary slackness requires

$$
\alpha_n\left(y_n f(\mathbf{x}_n) - 1 + \xi_n\right) = 0, \qquad \gamma_n \xi_n = 0, \qquad (C - \alpha_n)\xi_n = 0.
$$

These three products classify every training point [1]:

1. $\alpha_n = 0$: the point lies strictly outside the margin and does not affect $\mathbf{w}$ or $b$.
2. $0 < \alpha_n < C$: then $\gamma_n = C - \alpha_n > 0$, so $\xi_n = 0$ and the first condition gives $y_n f(\mathbf{x}_n) = 1$; the point sits exactly on the margin.
3. $\alpha_n = C$: the point violates the margin ($\xi_n > 0$ is allowed) and is either inside the margin or misclassified.

Examples with $\alpha_n > 0$ are the **support vectors**; only they appear in $\mathbf{w} = \sum_n \alpha_n y_n \mathbf{x}_n$ [1]. The intercept is recovered from any margin-boundary support vector with $0 < \alpha_n < C$ via

$$
b^* = y_n - \langle \mathbf{w}^*, \mathbf{x}_n \rangle,
$$

and for numerical robustness one averages this estimate over all boundary support vectors or uses the median of $y_n - \langle \mathbf{w}^*, \mathbf{x}_n \rangle$ over support vectors [1].

*Table 3: Support vector taxonomy and KKT diagnostics [1].*

| Region | Multiplier range | Slack $\xi_n$ | Position relative to margin | Contribution to $\mathbf{w}$ |
|---|---|---|---|---|
| Non-support vector | $\alpha_n = 0$ | $0$ | Correctly outside margin, $y_n f > 1$ | None |
| Margin support vector | $0 < \alpha_n < C$ | $0$ | Exactly on margin, $y_n f = 1$ | Yes, used to recover $b$ |
| Margin violator | $\alpha_n = C$ | $0 < \xi_n < 1$ | Inside margin or misclassified | Yes, slack enters objective |

*Figure 2: Geometric view of the maximum-margin hyperplane. The solid hyperplane sits at $\langle \mathbf{w}, \mathbf{x} \rangle + b = 0$; the dashed margin hyperplanes at $\pm 1$ are supported by the nearest examples, giving total width $2/\lVert \mathbf{w} \rVert$.*

```mermaid
flowchart LR
  A["Primal QP: w, b, xi"] --> B["Lagrangian L(w, b, xi, alpha, gamma)"]
  B --> C["Stationarity: w = sum alpha_n y_n x_n; sum alpha_n y_n = 0; alpha_n + gamma_n = C"]
  C --> D["Dual QP in alpha: box 0 <= alpha_n <= C"]
  D --> E["KKT complementary slackness"]
  E --> F["Support vectors alpha_n > 0"]
  E --> G["Recover b from margin vectors 0 < alpha_n < C"]
```

*Figure 3: Duality derivation and KKT recovery of primal parameters from the dual solution.*

> [!question]- Think first: A training point is far from the decision boundary and correctly classified. What are its multiplier $\alpha_n$ and slack $\xi_n$, and how would removing it change the SVM?
> **Solution:** For a point strictly outside the margin with correct sign, $y_n f(\mathbf{x}_n) > 1$, so the margin constraint is slack; complementary slackness forces $\alpha_n = 0$, and consequently $\gamma_n = C > 0$ forces $\xi_n = 0$. Removing the point leaves the dual optimization and hence $\mathbf{w}$ and $b$ unchanged.
>
> **Why:** Only constraints active at the optimum carry nonzero multipliers; inactive constraints do not enter the KKT stationarity conditions that determine $\mathbf{w}$.

## 4. Kernels, Mercer's theorem, and the kernel trick

In the dual objective and in the decision function

$$
f(\mathbf{x}) = \sum_{n=1}^{N}\alpha_n y_n \langle \mathbf{x}_n, \mathbf{x} \rangle + b,
$$

training examples appear only through inner products $\langle \mathbf{x}_i, \mathbf{x}_j \rangle$ [1]. Replace each $\mathbf{x}_n$ by a feature map $\phi(\mathbf{x}_n)$ into a Hilbert space $\mathcal{H}$; then the dual depends on data only through $\langle \phi(\mathbf{x}_i), \phi(\mathbf{x}_j) \rangle_{\mathcal{H}}$. A **kernel** is a function $k : \mathcal{X} \times \mathcal{X} \to \mathbb{R}$ for which there exists a feature map $\phi : \mathcal{X} \to \mathcal{H}$ such that

$$
k(\mathbf{x}, \mathbf{z}) = \langle \phi(\mathbf{x}), \phi(\mathbf{z}) \rangle_{\mathcal{H}}.
$$

The **kernel trick** evaluates $k(\mathbf{x}_i, \mathbf{x}_j)$ directly and never constructs $\phi(\mathbf{x})$ [1].

**Mercer's condition.** A symmetric function $k$ is a valid positive definite kernel if and only if for every finite set $\{\mathbf{x}_1, \dots, \mathbf{x}_N\}$ the Gram matrix $\mathbf{K}$ with entries $K_{ij} = k(\mathbf{x}_i, \mathbf{x}_j)$ is positive semidefinite:

$$
\forall \mathbf{z} \in \mathbb{R}^N: \quad \mathbf{z}^{\top}\mathbf{K}\mathbf{z} \ge 0.
$$

*Why this is necessary.* If $k(\mathbf{x}, \mathbf{z}) = \langle \phi(\mathbf{x}), \phi(\mathbf{z}) \rangle$, then

$$
\mathbf{z}^{\top}\mathbf{K}\mathbf{z} = \sum_{i,j} z_i z_j \langle \phi(\mathbf{x}_i), \phi(\mathbf{x}_j) \rangle = \left\lVert \sum_i z_i \phi(\mathbf{x}_i) \right\rVert_{\mathcal{H}}^2 \ge 0.
$$

Sufficiency is Mercer's theorem, which states that a continuous symmetric positive semidefinite kernel admits an expansion $k(\mathbf{x}, \mathbf{z}) = \sum_{m=1}^{\infty}\lambda_m \psi_m(\mathbf{x})\psi_m(\mathbf{z})$ with $\lambda_m \ge 0$ and orthonormal eigenfunctions $\psi_m$, giving the canonical feature map $\phi(\mathbf{x}) = (\sqrt{\lambda_1}\psi_1(\mathbf{x}), \sqrt{\lambda_2}\psi_2(\mathbf{x}), \dots)$ [1][4].

**Common kernels.** The linear kernel $k(\mathbf{x}, \mathbf{z}) = \langle \mathbf{x}, \mathbf{z} \rangle$ recovers the ordinary linear SVM. The polynomial kernel is

$$
k(\mathbf{x}, \mathbf{z}) = (\langle \mathbf{x}, \mathbf{z} \rangle + c)^d,
$$

whose explicit feature map has dimension $\binom{D + d - 1}{d}$, growing combinatorially with $d$ while kernel evaluation costs one dot product [1]. For $D = 2$, $d = 2$, and $c = 0$, $(\langle \mathbf{x}, \mathbf{z} \rangle)^2 = (x_1 z_1 + x_2 z_2)^2$ expands into inner products of the features $(x_1^2, \sqrt{2}x_1 x_2, x_2^2)$. The Gaussian radial basis function (RBF) kernel is

$$
k(\mathbf{x}, \mathbf{z}) = \exp\!\left(-\frac{\lVert \mathbf{x} - \mathbf{z} \rVert^2}{2\ell^2}\right),
$$

with bandwidth $\ell > 0$; its feature space is infinite-dimensional because the Taylor expansion of $\exp(\langle \mathbf{x}, \mathbf{z} \rangle/\ell^2)$ contains terms of every degree [1]. The rational quadratic kernel generalizes RBF as a scale mixture of Gaussian bandwidths.

*Table 4: Common SVM kernels and their properties [1].*

| Kernel | Formula | Explicit feature dimension | Hyperparameters | Notes |
|---|---|---|---|---|
| Linear | $\langle \mathbf{x}, \mathbf{z} \rangle$ | $D$ | None | Ordinary linear SVM |
| Polynomial | $(\langle \mathbf{x}, \mathbf{z} \rangle + c)^d$ | $\binom{D + d - 1}{d}$ | $c$, degree $d \ge 1$ | Captures feature interactions up to degree $d$ |
| Gaussian RBF | $\exp(-\lVert \mathbf{x} - \mathbf{z} \rVert^2/(2\ell^2))$ | Infinite | Bandwidth $\ell > 0$ | Universal approximator; sensitive to feature scaling |
| Rational quadratic | $(1 + \lVert \mathbf{x} - \mathbf{z} \rVert^2/(2\alpha\ell^2))^{-\alpha}$ | Infinite | $\alpha > 0$, $\ell > 0$ | Scale mixture of RBF kernels |

The final kernelized decision function is

$$
f(\mathbf{x}) = \sum_{n=1}^{N} \alpha_n y_n k(\mathbf{x}_n, \mathbf{x}) + b.
$$

Kernel selection and hyperparameter tuning ($C$, $\ell$, $d$, $c$) are normally performed by nested cross-validation [1]. Because kernels can be defined on arbitrary objects through valid similarity functions, the same machinery applies to strings, graphs, sequences, and distributions.

**Bad:**

```text
Standardize nothing, tune C and RBF bandwidth on the same split used to
report accuracy, solve the primal with explicit high-degree polynomial
features, and negate the RBF exponent instead of using Euclidean distance.
```

**Good:**

```text
Standardize features, precompute a symmetric PSD Gram matrix, tune C and
kernel hyperparameters with nested cross-validation, solve the dual with a
box-aware QP or SMO solver, and report held-out metrics plus support-vector count.
```

## 5. Numerical solution and kernel SVM in NumPy

Both primal and dual are convex quadratic programs; the dual is especially convenient when the kernel matrix is precomputed as $\mathbf{K} \in \mathbb{R}^{N \times N}$ [1]. Writing $\mathbf{Y} = \operatorname{diag}(\mathbf{y})$ and $\mathbf{Q} = \mathbf{Y}\mathbf{K}\mathbf{Y}$, the dual becomes

$$
\min_{\boldsymbol{\alpha}} \frac{1}{2}\boldsymbol{\alpha}^{\top}\mathbf{Q}\boldsymbol{\alpha} - \mathbf{1}^{\top}\boldsymbol{\alpha} \quad \text{subject to} \quad \mathbf{y}^{\top}\boldsymbol{\alpha} = 0, \quad \mathbf{0} \le \boldsymbol{\alpha} \le C\mathbf{1}.
$$

The equality constraint prevents naive coordinate descent because changing one $\alpha_i$ alone violates $\sum_i \alpha_i y_i = 0$. Sequential minimal optimization (SMO) updates pairs $(\alpha_i, \alpha_j)$ analytically so the equality is preserved, while the box constraints clip each pair to an admissible segment [1][2]. Generic solvers instead pass the matrix form to interior-point QP libraries. For large $N$, storing the full $N \times N$ Gram matrix costs $O(N^2)$ memory, so kernel approximations and specialized solvers become necessary.

The implementation below solves the kernel dual with a compact SMO loop, tests a nonlinear XOR problem using an RBF kernel, verifies the Gram matrix is positive semidefinite, checks the KKT equality constraint, and recovers the intercept from support vectors.

```python
import numpy as np

def kernel_matrix(X, Z, kind="rbf", lengthscale=1.0, degree=2, coef0=1.0):
    if kind == "linear":
        return X @ Z.T
    if kind == "poly":
        return (X @ Z.T + coef0) ** degree
    if kind == "rbf":
        sq = np.sum(X ** 2, axis=1)[:, None] + np.sum(Z ** 2, axis=1)[None, :] - 2 * X @ Z.T
        return np.exp(-sq / (2 * lengthscale ** 2))
    raise ValueError("unknown kernel")

def smo_dual(K, y, C=1.0, tol=1e-3, max_epochs=3000, seed=0):
    """Simplified SMO for min 1/2 a^T Q a - 1^T a s.t. y^T a = 0, 0 <= a <= C."""
    rng = np.random.default_rng(seed)
    N = len(y)
    alpha = np.zeros(N)
    b = 0.0
    for _ in range(max_epochs):
        changed = False
        for i in range(N):
            f_i = np.dot(alpha * y, K[:, i]) + b
            E_i = f_i - y[i]
            violates = (alpha[i] < C and y[i] * E_i < -tol) or (alpha[i] > 0 and y[i] * E_i > tol)
            if not violates:
                continue
            j = int(rng.integers(N - 1))
            if j >= i:
                j += 1
            f_j = np.dot(alpha * y, K[:, j]) + b
            E_j = f_j - y[j]
            ai_old, aj_old = alpha[i], alpha[j]
            if y[i] != y[j]:
                L = max(0.0, aj_old - ai_old)
                H = min(C, C + aj_old - ai_old)
            else:
                L = max(0.0, ai_old + aj_old - C)
                H = min(C, ai_old + aj_old)
            if L >= H:
                continue
            eta = K[i, i] + K[j, j] - 2.0 * K[i, j]
            if eta <= 1e-12:
                continue
            alpha[j] = np.clip(aj_old + y[j] * (E_i - E_j) / eta, L, H)
            alpha[i] = ai_old + y[i] * y[j] * (aj_old - alpha[j])
            b1 = b - E_i - y[i] * (alpha[i] - ai_old) * K[i, i] - y[j] * (alpha[j] - aj_old) * K[i, j]
            b2 = b - E_j - y[i] * (alpha[i] - ai_old) * K[i, j] - y[j] * (alpha[j] - aj_old) * K[j, j]
            if 0.0 < alpha[i] < C:
                b = b1
            elif 0.0 < alpha[j] < C:
                b = b2
            else:
                b = 0.5 * (b1 + b2)
            changed = True
        if not changed:
            break
    return alpha, b

# XOR-like nonlinear dataset
X = np.array([[-1.5, -1.5], [-1.0, -0.5], [-0.5, -1.0], [1.5, 1.5],
              [1.0, 0.5], [0.5, 1.0], [-1.5, 1.5], [1.5, -1.5]])
y = np.array([-1.0, -1.0, -1.0, 1.0, 1.0, 1.0, 1.0, -1.0])

K = kernel_matrix(X, X, kind="rbf", lengthscale=0.8)
eigvals = np.linalg.eigvalsh(K)
print("min RBF Gram eigenvalue:", round(float(eigvals.min()), 6))
assert eigvals.min() >= -1e-10, "RBF kernel must produce a PSD Gram matrix"

alpha, b = smo_dual(K, y, C=5.0, tol=1e-3, max_epochs=2000, seed=1)
pred_margin = (y * alpha) @ K + b
pred = np.sign(pred_margin)
print("dual equality |sum y_i alpha_i|:", float(abs(y @ alpha)))
print("support vectors:", int(np.sum(alpha > 1e-6)))
print("training accuracy:", float(np.mean(pred == y)))
assert np.allclose(y @ alpha, 0.0, atol=1e-6), "dual equality constraint must hold"
assert np.all(alpha >= -1e-9) and np.all(alpha <= 5.0 + 1e-9)
assert np.mean(pred == y) >= 0.875, "RBF SVM should fit the nonlinear dataset"
print("all kernel SVM checks passed")
```

> [!warning] Technical rigor note
> Several textbook simplifications require care in practice. First, the dual derivation assumes the primal is convex and that strong duality holds; with $C > 0$ and the linear constraints, this is satisfied, but the unregularized intercept $b$ complicates both the standard form and convergence proofs, which is why many libraries center or regularize the intercept implicitly [1][4]. Second, the hinge loss has a subdifferential interval at $t = 1$, so subgradient descent can oscillate; coordinate or interior-point QP solvers with KKT stopping criteria are preferred. Third, merged bias and kernel hyperparameter tuning must be nested inside cross-validation or the reported error is optimistic. Fourth, the kernel matrix must be symmetric positive semidefinite for every finite sample; adding arbitrary nonlinear functions to the kernel often breaks PSD validity. Fifth, the SMO code above is pedagogical and uses a simplified pair-selection heuristic with a tolerance; production solvers use second-order working-set selection and cached kernel columns, and the scikit-learn `SVC` implementation scales in $O(N^2)$ to $O(N^3)$ time, so exact kernel SVMs are not suitable for very large $N$ without approximation. Finally, the kernels in Chapter 12 use Euclidean inner products; the neural tangent kernel shows that gradient descent on an infinite-width neural network corresponds to kernel regression with a data-dependent kernel determined by the architecture and activation, which turns the kernel view into a theory of overparameterized networks rather than a competitor to them [3].

The bandwidth trade-off below is the most common practical failure of kernel SVMs and is worth checking explicitly before deployment.

> [!question]- Think first: In the dual SVM with RBF kernel, what happens as the bandwidth $\ell \to 0$ and as $\ell \to \infty$, and which limit risks overfitting?
> **Solution:** As $\ell \to 0$, $k(\mathbf{x}_i, \mathbf{x}_j) \to 0$ for distinct points and $k(\mathbf{x}_i, \mathbf{x}_i) = 1$, so the Gram matrix approaches the identity; the model can fit every training point with an individual local bump and has high variance (overfitting). As $\ell \to \infty$, the kernel approaches the constant kernel $k(\mathbf{x}, \mathbf{z}) \approx 1$, the feature space collapses to essentially one dimension, and the classifier becomes a near-constant linear threshold with high bias (underfitting).
>
> **Why:** The bandwidth sets the length scale of similarity; very small scales make each support vector influence only itself, while very large scales wash out all input differences.

## 6. Kernel methods beyond classification and connection to neural tangent kernels

The same representer structure appears whenever an algorithm accesses data only through inner products. Kernel ridge regression solves $(\mathbf{K} + \lambda\mathbf{I})\boldsymbol{\alpha} = \mathbf{y}$ and predicts $f(\mathbf{x}) = \sum_n \alpha_n k(\mathbf{x}_n, \mathbf{x})$, while kernel PCA replaces the data covariance eigenvectors with eigenvectors of the centered Gram matrix [1]. In each case, the number of parameters scales with $N$ rather than $D$, and the kernel encodes all nonlinearity.

For two-layer networks, the neural tangent kernel (NTK) is defined as the limiting covariance of the parameters' Jacobian under lazy training at initialization [3]. As width tends to infinity, gradient descent on the squared loss stays close to its linearization around initialization and is equivalent to kernel regression with

$$
\Theta(\mathbf{x}, \mathbf{z}) = \mathbb{E}_{\boldsymbol{\theta}}\left[\left\langle \frac{\partial f(\mathbf{x}; \boldsymbol{\theta})}{\partial \boldsymbol{\theta}}, \frac{\partial f(\mathbf{z}; \boldsymbol{\theta})}{\partial \boldsymbol{\theta}} \right\rangle\right],
$$

which itself is a valid positive semidefinite kernel [3]. This connects the SVM dual's inner-product structure to modern overparameterized networks: the NTK is a kernel whose feature map is the network's gradient features, and its spectrum governs training dynamics and generalization in the lazy regime.

> [!question]- Think first: Why does the representer theorem imply that the SVM solution cannot depend on directions orthogonal to the training span?
> **Solution:** Stationarity of the Lagrangian gives $\mathbf{w} = \sum_n \alpha_n y_n \phi(\mathbf{x}_n)$, so $\mathbf{w}$ lies in $\operatorname{span}\{\phi(\mathbf{x}_1), \dots, \phi(\mathbf{x}_N)\}$. Any component orthogonal to this span increases $\lVert \mathbf{w} \rVert^2$ without changing any training constraint $y_n\langle \mathbf{w}, \phi(\mathbf{x}_n)\rangle$, so an optimum cannot contain such a component.
>
> **Why:** The objective penalizes the squared norm while constraints only see projections onto training feature directions; projecting away orthogonal components strictly improves the objective.

## Key takeaways

- An SVM selects the maximum-margin separating hyperplane; the margin width is $2/\lVert \mathbf{w} \rVert$, and the geometric margin is scale-invariant while the functional margin is not.
- The hard-margin SVM solves $\min \frac{1}{2}\lVert \mathbf{w} \rVert^2$ subject to $y_n f(\mathbf{x}_n) \ge 1$; the soft-margin SVM adds slacks $\xi_n \ge 0$ penalized by $C$ and is equivalent to regularized empirical risk with hinge loss.
- The Lagrangian dual depends on data only through inner products, introduces one multiplier $\alpha_n$ per example with box constraints $0 \le \alpha_n \le C$ and equality $\sum_n \alpha_n y_n = 0$, and yields $\mathbf{w} = \sum_n \alpha_n y_n \mathbf{x}_n$.
- Complementary slackness defines support vectors: $\alpha_n > 0$; points on the margin satisfy $0 < \alpha_n < C$, while margin violators saturate $\alpha_n = C$.
- A kernel $k(\mathbf{x}, \mathbf{z}) = \langle \phi(\mathbf{x}), \phi(\mathbf{z}) \rangle$ is valid exactly when every finite Gram matrix is positive semidefinite; polynomial and RBF kernels expand the linear classifier into a nonlinear decision boundary without explicit feature maps.
- The SVM decision function is $f(\mathbf{x}) = \sum_n \alpha_n y_n k(\mathbf{x}_n, \mathbf{x}) + b$, so prediction costs scale with the number of support vectors and the Gram matrix scales with $N^2$.
- The neural tangent kernel shows that infinite-width network training by gradient descent is equivalent to kernel regression, tying the kernel trick directly to modern deep learning theory [3].

## Chapter exam

Pass bar: solve at least 6 of 8 questions with notes and AI closed, and record your score in [[AI/01_Courses/Math_For_ML/00_Study_Plan|00_Study_Plan]].

### Question 1

For a hard-margin SVM in $\mathbb{R}^2$, the optimal weight vector is $\mathbf{w} = [3, 4]^{\top}$ and $b = -5$. Compute the margin width, the distance of the point $\mathbf{x} = [2, 2]^{\top}$ to the hyperplane, and its predicted class.

> [!success]- Show solution
> **Answer:** $\lVert \mathbf{w} \rVert = \sqrt{9 + 16} = 5$, so the total margin width is $2/\lVert \mathbf{w} \rVert = 2/5 = 0.4$. The signed value is $f(\mathbf{x}) = 3(2) + 4(2) - 5 = 9$, so the distance is $|9|/5 = 1.8$. Since $f(\mathbf{x}) = 9 > 0$, the predicted class is $+1$.
>
> **Why:** The geometric distance to the hyperplane divides the absolute functional value by the norm of the normal vector, and the margin width is twice the reciprocal of that norm.

### Question 2

Derive the dual SVM from the soft-margin primal, showing all stationarity equations and how the bound $\alpha_n \le C$ arises.

> [!success]- Show solution
> **Answer:** Form the Lagrangian $\mathcal{L} = \frac{1}{2}\lVert \mathbf{w} \rVert^2 + C\sum_n \xi_n - \sum_n \alpha_n(y_n(\langle \mathbf{w}, \mathbf{x}_n \rangle + b) - 1 + \xi_n) - \sum_n \gamma_n \xi_n$ with $\alpha_n, \gamma_n \ge 0$. Stationarity gives $\mathbf{w} = \sum_n \alpha_n y_n \mathbf{x}_n$, $\sum_n \alpha_n y_n = 0$, and $C - \alpha_n - \gamma_n = 0$. Since $\gamma_n \ge 0$, the last equation gives $\alpha_n \le C$, and the multiplier sign gives $\alpha_n \ge 0$. Substituting $\mathbf{w}$, $b$, and $\xi$ terms back yields $\min_{\boldsymbol{\alpha}} \frac{1}{2}\sum_{ij} y_i y_j \alpha_i \alpha_j \langle \mathbf{x}_i, \mathbf{x}_j \rangle - \sum_i \alpha_i$ subject to $\sum_i \alpha_i y_i = 0$ and $0 \le \alpha_i \le C$.
>
> **Why:** The slack constraints become the upper box bound through the nonnegativity of their Lagrange multipliers, and eliminating the primal variables leaves a convex quadratic program purely in the dual multipliers.

### Question 3

A soft-margin SVM is trained with $C = 1000$ on noisy overlapping data, and then with $C = 0.01$. Describe qualitatively what changes in margin width, slack values, and support vector counts, and relate this to the bias-variance trade-off.

> [!success]- Show solution
> **Answer:** With $C = 1000$, violations are heavily penalized: the optimizer shrinks the margin (larger $\lVert \mathbf{w} \rVert$), drives many slacks to zero at the cost of fitting noisy points, and typically uses more support vectors including margin violators at $\alpha_n = C$. This is low bias, high variance, and approximates the hard-margin solution. With $C = 0.01$, violations are cheap: the margin becomes wider (smaller $\lVert \mathbf{w} \rVert$), slack values grow to absorb many errors, fewer points determine the boundary, and the model is high bias, low variance.
>
> **Why:** The objective trades $\frac{1}{2}\lVert \mathbf{w} \rVert^2$ against $C\sum \xi_n$; $C$ controls the relative price of margin width versus training violations.

### Question 4

A point has $\alpha_n = C$ and lies at functional margin $t_n = y_n f(\mathbf{x}_n) = 0.4$. Compute its slack $\xi_n$, state whether it is a support vector, and verify the KKT conditions.

> [!success]- Show solution
> **Answer:** The optimal slack for the hinge is $\xi_n = \max(0, 1 - t_n) = 0.6$. Since $C > 0$, $\alpha_n = C$ makes it a support vector; it is inside the margin. KKT checks: $\alpha_n(y_n f_n - 1 + \xi_n) = C(0.4 - 1 + 0.6) = 0$; $\gamma_n = C - \alpha_n = 0$ so $\gamma_n \xi_n = 0$; and $(C - \alpha_n)\xi_n = 0$.
>
> **Why:** The slack measures exactly the shortfall from functional margin $1$, and $\alpha_n = C$ places the multiplier at the upper box boundary where the slack constraint can be active.

### Question 5

Show that the RBF kernel $k(\mathbf{x}, \mathbf{z}) = \exp(-\lVert \mathbf{x} - \mathbf{z} \rVert^2/(2\ell^2))$ corresponds to an infinite-dimensional feature space, and explain why it is a valid kernel.

> [!success]- Show solution
> **Answer:** Expand $\lVert \mathbf{x} - \mathbf{z} \rVert^2 = \lVert \mathbf{x} \rVert^2 + \lVert \mathbf{z} \rVert^2 - 2\langle \mathbf{x}, \mathbf{z} \rangle$, so $k(\mathbf{x}, \mathbf{z}) = \exp(-\lVert \mathbf{x} \rVert^2/(2\ell^2))\exp(-\lVert \mathbf{z} \rVert^2/(2\ell^2))\exp(\langle \mathbf{x}, \mathbf{z} \rangle/\ell^2)$. The last factor has the Taylor series $\sum_{m=0}^{\infty} \frac{1}{m!}(\langle \mathbf{x}, \mathbf{z} \rangle/\ell^2)^m$, which contains homogeneous polynomials of every degree $m$; each degree $m$ lives in a feature space of dimension $\binom{D + m - 1}{m}$, so the direct sum is infinite-dimensional. The kernel is valid because it is a pointwise limit or scale mixture of valid polynomial kernels and its Gram matrix for any finite set equals $\langle \phi(\mathbf{x}_i), \phi(\mathbf{x}_j) \rangle$ in that infinite-dimensional space, hence is PSD.
>
> **Why:** The exponential generating function of inner products produces all polynomial degrees with positive weights, and the product with positive radial scaling factors preserves positive definiteness.

### Question 6

Your dual SVM solver reports $\sum_i \alpha_i y_i = 3.7$ after many iterations. Why does this violate the problem, and what property of the solver must be fixed?

> [!success]- Show solution
> **Answer:** The dual equality constraint $\sum_i \alpha_i y_i = 0$ is a hard feasibility condition derived from $\partial \mathcal{L}/\partial b = 0$. A nonzero value means the solver is not preserving the equality constraint; coordinate updates that change only one $\alpha_i$ will violate it. Use pair updates (SMO) that adjust $\alpha_i$ and $\alpha_j$ together preserving $y_i \Delta\alpha_i + y_j \Delta\alpha_j = 0$, or project/parameterize $\alpha$ to satisfy the equality, or use a QP solver with an explicit equality constraint.
>
> **Why:** Without the equality constraint, the recovered $b$ term would not cancel from the Lagrangian, and the dual objective would no longer be a tight lower bound on the primal.

### Question 7

Explain why the kernelized decision function $f(\mathbf{x}) = \sum_n \alpha_n y_n k(\mathbf{x}_n, \mathbf{x}) + b$ is linear in the feature space but nonlinear in the input space, and name one practical cost.

> [!success]- Show solution
> **Answer:** Substituting $k(\mathbf{x}_n, \mathbf{x}) = \langle \phi(\mathbf{x}_n), \phi(\mathbf{x}) \rangle$ gives $f(\mathbf{x}) = \langle \sum_n \alpha_n y_n \phi(\mathbf{x}_n), \phi(\mathbf{x}) \rangle + b$, which is linear in $\phi(\mathbf{x})$ with weight $\mathbf{w} = \sum_n \alpha_n y_n \phi(\mathbf{x}_n)$. Since $\phi$ is nonlinear, the level set $f(\mathbf{x}) = 0$ bends in the original input space. A practical cost is computing $k(\mathbf{x}_n, \mathbf{x})$ for every support vector at test time, $O(N_{\text{SV}} D)$ per query, and $O(N^2)$ memory for the training Gram matrix.
>
> **Why:** The kernel trick decouples the classifier's linearity in feature space from the nonlinearity of the feature map, moving computational cost into pairwise evaluations.

### Question 8

The neural tangent kernel $\Theta(\mathbf{x}, \mathbf{z})$ of an infinite-width network is positive semidefinite. Explain why this makes gradient descent on the network's squared loss equivalent to kernel regression and why the in-distribution/out-of-distribution behavior still differs.

> [!success]- Show solution
> **Answer:** At infinite width, the network's output linearizes around initialization and the Jacobian features $\partial f(\mathbf{x}; \boldsymbol{\theta})/\partial\boldsymbol{\theta}$ remain approximately constant during training. Then the output evolves in the span of those features with kernel $\Theta(\mathbf{x}, \mathbf{z}) = \mathbb{E}\langle \nabla_{\boldsymbol{\theta}} f(\mathbf{x}), \nabla_{\boldsymbol{\theta}} f(\mathbf{z}) \rangle$, which is PSD because it is a Gram matrix of gradients. Training by gradient descent on squared loss then solves the linear system $\Theta \boldsymbol{\alpha} = \mathbf{y}$, i.e., kernel ridge regression. Out of distribution, however, the NTK's behavior is tied to the architecture and initialization, and finite-width networks can leave the lazy regime, learning data-dependent features that differ from the fixed kernel.
>
> **Why:** The NTK is a Gram matrix, so it defines a valid RKHS and kernel regression; the equivalence holds only in the lazy/infinite-width limit where the Jacobian does not move.

## References

[1] **Marc Peter Deisenroth, A. Aldo Faisal, Cheng Soon Ong (2020).** *Mathematics for Machine Learning.* Cambridge University Press, ISBN 978-1-108-45514-5. https://mml-book.com — Primary textbook, Chapter 12 (*Classification with Support Vector Machines*), covering separating hyperplanes, the margin, soft-margin SVMs, hinge loss, Lagrangian duality, kernels, and numerical optimization.

[2] **Corinna Cortes, Vladimir Vapnik (1995).** *Support-Vector Networks.* Machine Learning, 20(3), 273–297. DOI: 10.1007/BF00994018. https://doi.org/10.1007/BF00994018 — Introduces the soft-margin support vector machine and its dual kernel formulation.

[3] **Arthur Jacot, Franck Gabriel, Clément Hongler (2018).** *Neural Tangent Kernel: Convergence and Generalization in Neural Networks.* arXiv:1806.07572. https://arxiv.org/abs/1806.07572 — Shows that infinite-width neural networks trained by gradient descent converge to kernel regression with the neural tangent kernel.

[4] **Stephen Boyd, Lieven Vandenberghe (2004).** *Convex Optimization.* Cambridge University Press. ISBN 978-0-521-83378-3. — Standard reference for convex duality, Slater's condition, KKT conditions, and quadratic programming.

**Next chapter:** Continue to [[AI/01_Courses/Math_For_ML/03_Central_ML_Problems/05_Bayesian_Linear_Regression_And_Marginal_Likelihood|05 — Bayesian linear regression and marginal likelihood]], where the probabilistic view returns with a conjugate Gaussian posterior, predictive uncertainty, marginal likelihood, and the Laplace approximation.
