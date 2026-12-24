---
type: concept
domain: AI
level: fundamentals
status: consolidated
sources:
  - "AI Engineering from Scratch, Phase 01 — Math Foundations (lessons 01–13)"
  - "Deisenroth, Faisal, and Ong, Mathematics for Machine Learning (2020), Chapters 2–7"
  - "Gilbert Strang, Linear Algebra and Its Applications (SVD and low-rank structure)"
  - "Goodfellow, Bengio, and Courville, Deep Learning (2016), Chapters 3–4 and 8"
  - "Boyd and Vandenberghe, Convex Optimization (2004), Chapters 2–5"
  - "Shannon (1948) — A Mathematical Theory of Communication"
  - "Kahan (1965) — Further Remarks on Reducing Truncation Errors; Welford (1962) — Note on a Method for Calculating Corrected Sums of Squares"
related:
  - "[[AI/02_Atomic_Concepts/01_Foundations/Classical_ML_And_Evaluation|Classical ML and Evaluation]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Deep_Learning_And_Autograd|Deep Learning and Autograd]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Tokenization_And_Embeddings|Tokenization and Embeddings]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Transformers_Attention_And_KV_Cache|Transformers, Attention, and KV Cache]]"
  - "[[AI/01_Courses/Math_For_ML/Math_For_ML|Mathematics for Machine Learning course]]"
tags:
  - ai
  - ai-engineering
  - math
  - linear-algebra
  - autodiff
  - probability
  - information-theory
  - optimization
created: 2026-12-22
updated: 2026-12-24
---

# Mathematics for AI

> Up: [[AI/00_MOCs/MOC_AI|AI Engineering MOC]] · Group: [[AI/00_MOCs/MOC_AI#01 — Foundations and core models|01 — Foundations and core models]]

> [!abstract] Abstract
> Every machine-learning system is a composition of linear maps, differentiable functions, probability models, and optimization loops, and its correctness depends on how those pieces behave in finite-precision arithmetic [1][2]. The core mechanism is the chain rule over a directed acyclic computational graph, paired with matrix decompositions that expose rank, conditioning, and geometry [1][2]. Empirical and analytical practice shows that numerical choices — max-shifted softmax, log-sum-exp, Welford variance, and norm clipping — decide whether a correct derivation survives contact with real hardware. This note collects the canonical formulas, worked examples, and numerical traps that the downstream atoms reuse.

**In one sentence:** Every AI algorithm is a composition of vectors and matrices, differentiable functions, probability models, and optimization loops, and the mathematics becomes real only when each piece works in numerically stable code.

**If you remember only one thing:** A neural network forward pass is matrix-vector algebra, its training signal is the chain rule evaluated over a computational graph, and its stability depends on numerical tricks such as subtracting the maximum before exponentiation.

## 1. Intuition and mental model

A vector is a list of numbers with geometry: a length and a direction. The dot product measures how much two vectors point the same way, scaled by both of their lengths. Dividing by the product of lengths gives **cosine similarity**, which is scale-invariant and is the standard way to compare embeddings. Projection decomposes one vector into the part along another plus a perpendicular residual.

A matrix is a linear transformation. Multiplying a matrix by a vector computes one dot product per row, which is exactly a dense neural network layer with no bias: a weight matrix maps an input vector of one dimension into an output vector of another. Stacking layers is a chain of matrix products interleaved with nonlinearities [2].

The rest of the mathematics serves three practical questions. **Probability and information theory** answer "how do we score a prediction under uncertainty?" **Calculus and autodiff** answer "which direction should each parameter move?" **Optimization and numerical analysis** answer "how do we take that step reliably without overflow, underflow, or silent rounding error?" [1][3].

The everyday mental model is a road trip through a mountain valley. The loss surface is the terrain, the gradient is the steepest downhill direction, momentum is the inertia that carries you past small bumps and through flat stretches, and Adam is an adaptive suspension that scales the step per wheel based on recent bumps. Floating-point precision is the map resolution: when you report a coordinate as 1.0 but the real value is 1.0000001, some decisions near the boundary will be wrong.

```mermaid
flowchart TD
  V["Vectors and matrices: dot, projection, rank"] --> P["Probability and information: Bayes, entropy, KL"]
  V --> C["Calculus and autodiff: chain rule on a DAG"]
  P --> O["Optimization: SGD, momentum, AdamW, convexity"]
  C --> O
  O --> N["Numerical stability: log-sum-exp, Welford, clipping"]
  N --> M["Models: MLP, PCA, GMM, transformers"]
```
*Figure 1: The four mathematical pillars that feed every model in the AI curriculum.*

## 2. Internal mechanics (deep dive)

### 2.1 Vector geometry, matrices, and rank

The core formulas are compact. The dot product is $a \cdot b = \sum_i a_i b_i$. Cosine similarity is $\frac{a \cdot b}{\lVert a \rVert \lVert b \rVert}$. The projection of $a$ onto $b$ is $\frac{a \cdot b}{b \cdot b} b$.

| Symbol | Meaning |
| --- | --- |
| $a, b$ | Vectors in $\mathbb{R}^d$ |
| $\lVert a \rVert$ | Euclidean norm $\sqrt{\sum_i a_i^2}$ |
| $W_{ij}$ | Entry at row $i$, column $j$ of weight matrix $W$ |

For a matrix $W$ and vector $v$, $(Wv)_i = \sum_j W_{ij} v_j$. Matrix rank is the number of linearly independent rows or columns. Column space and row space are orthogonal complements when the matrix is square and symmetric after eigendecomposition; [[AI/01_Courses/Math_For_ML/01_Linear_Algebra_And_Geometry/01_Linear_Algebra_Vectors_And_Mappings|Linear Algebra: Vectors and Mappings]] develops the mapping view.

A from-scratch `Vector` class demonstrates this geometry with no dependencies: it stores `components` and `dim`, defines addition, subtraction, scalar scaling, `dot`, `magnitude`, `normalize`, `cosine_similarity`, `angle_between`, and `project_onto`. The angle routine clamps cosine similarity to $[-1, 1]$ before calling `acos` because floating-point rounding can push a ratio slightly outside the domain and raise a domain error. Independence is checked with Gaussian elimination over the vectors as rows, and Gram-Schmidt orthonormalizes a list by subtracting earlier projections, normalizing, and skipping vectors whose residual magnitude falls below `1e-10`.

**Bad:**

```text
Compare raw dot products between embeddings of different lengths and magnitudes,
then conclude that the larger-magnitude vector is "more similar".
```

**Good:**

```text
Use cosine similarity or normalize vectors first, then compare alignment.
```

> [!question]- Think first: In the from-scratch vector code, why does `angle_between` clamp cosine similarity to `[-1.0, 1.0]` before calling `acos`, and what input could trigger the problem?
> **Solution:** Floating-point rounding can make cosine similarity slightly above 1.0 or slightly below -1.0 for identical or opposite vectors, especially after normalization. `acos` raises a domain error outside `[-1, 1]`, so clamping preserves the geometry while preventing the crash.

### 2.2 Chain rule and reverse-mode automatic differentiation

Training adjusts parameters to reduce a loss. The loss is a composition of simple operations, so its gradient with respect to each input follows from the chain rule. Backpropagation is not separate calculus: it is the chain rule evaluated efficiently on a directed acyclic graph where shared subexpressions are visited once. The efficiency comes from processing operations in reverse topological order and reusing derivatives already computed for downstream nodes [2].

Each operation knows its own local derivative and the engine routes responsibility backward. For addition, both inputs receive the output gradient. For multiplication, each input receives the output gradient times the other input. For a composite $y = f(g(x))$ the local rule is $\frac{\partial y}{\partial x} = \frac{\partial y}{\partial g}\frac{\partial g}{\partial x}$.

| Symbol | Meaning |
| --- | --- |
| $\partial y / \partial g$ | Upstream gradient arriving at node $g$ |
| $\partial g / \partial x$ | Local Jacobian or scalar derivative of the operation |
| `grad` | Accumulated gradient on each `Value` node |

For a node used by two parents, incoming gradient contributions must be added. That accumulation is the subtle part: forgetting it silently produces wrong answers in any model with reuse or branching.

A value-based autodiff engine follows that design. Each `Value` stores `data`, `grad`, `_backward`, `_prev`, and `_op`. Operators create a new `Value` and attach a closure that adds the contribution to each child's `grad` using `+=`. Supported operations include addition, multiplication, power, division (implemented through a power of $-1$), `relu`, `tanh`, `exp`, and `log`, plus reflected operators so plain Python numbers interact with `Value` objects.

`Value.backward()` walks `_prev` with a visited set to build a topological order, seeds `self.grad = 1.0` on the output, then iterates the reversed order and invokes each node's `_backward`. `Neuron`, `Layer`, and `MLP` classes with `parameters()` build on top.

Gradient checking compares the autodiff gradient against a central finite difference:

$$
\frac{\partial f}{\partial x} \approx \frac{f(x + h) - f(x - h)}{2h}, \quad h = 10^{-7}\text{ to }10^{-4}.
$$

```mermaid
flowchart LR
  x1["x1 = Value(2.0)"] --> a["a = x1 * x2"]
  x2["x2 = Value(3.0)"] --> a
  a --> b["b = a + 1.0"]
  b --> y["y = relu(b)"]
  y -. "y.backward(): seed grad = 1.0" .-> b
  b -. "route gradient to a" .-> a
  a -. "x2.data to x1, x1.data to x2" .-> x1
  a -.-> x2
```
*Figure 2: Reverse-mode differentiation on a tiny computational graph; dashed arrows route gradients backward.*

**Bad:**

```python
def _backward():
    self.grad = out.grad
    other.grad = out.grad
```

**Good:**

```python
def _backward():
    self.grad += out.grad
    other.grad += out.grad
```

> [!warning] Technical rigor note — gradient overwrite and finite-difference limits
> Using `=` instead of `+=` in a backward closure passes chain-shaped tests because each node is used once. It fails as soon as a value is reused, such as `y = x * x + x * x` or a residual connection, because the second contribution overwrites the first. Gradient checking compares the analytic gradient against a numerical estimate with its own precision limits: a central finite difference with too large $h$ suffers truncation error, and with too small $h$ suffers catastrophic cancellation. It also tests the wrong thing near a non-differentiable point such as ReLU at zero. Treat gradient checks as a debugging instrument with tolerance around $10^{-4}$ relative error, not as a proof of gradient correctness for every input.

### 2.3 Probability, Bayes' theorem, and distributions

Machine learning predicts under uncertainty, and probability represents that uncertainty. Bayes' theorem updates a prior belief with evidence:

$$
P(H \mid E) = \frac{P(E \mid H) P(H)}{P(E \mid H) P(H) + P(E \mid \neg H) P(\neg H)}.
$$

| Symbol | Meaning |
| --- | --- |
| $P(H)$ | Prior probability of hypothesis $H$ |
| $P(E \mid H)$ | Likelihood of evidence under $H$ |
| $P(H \mid E)$ | Posterior probability after observing $E$ |

A rare disease stays rare after one positive test because the base rate dominates the false positive rate. With prior $0.0001$, sensitivity $0.99$, and false positive rate $0.01$, the evidence is $0.99 \times 0.0001 + 0.01 \times 0.9999 \approx 0.0101$, dominated by healthy people, so the posterior is about $0.000099 / 0.0101 \approx 1\%$. A second positive test updates the prior to about 1% and lifts the posterior to roughly 50%, still not certainty.

In classification, Naive Bayes applies the same logic with the simplifying assumption that features are conditionally independent given the class. That assumption is usually false, yet the classifier is fast, interpretable, and effective on text. Multiplication of hundreds of small probabilities underflows to zero, so Naive Bayes works in log space. Laplace smoothing uses $(count + \alpha) / (total + \alpha \cdot \text{vocab\_size})$, and `predict_proba` subtracts the maximum log score before exponentiation.

Beta-Bernoulli updating is the sequential form of the same rule: a Beta prior updated by observed successes and failures yields a Beta posterior, and sequential updates equal the batch update. MLE and MAP differ by the prior; MAP with a Beta(1,1) prior matches Laplace-smoothed estimates collectively. A Bayesian A/B test estimates $P(B > A)$ by drawing Beta samples (often via Gamma variates) and reporting a credible interval for lift. The multivariate Gaussian and change-of-variables machinery used by PCA and generative models are derived in [[AI/01_Courses/Math_For_ML/02_Calculus_Probability_And_Optimization/02_Probability_Distributions_And_Change_Of_Variables|Probability Distributions and Change of Variables]].

### 2.4 Information theory and loss functions

The surprise of an event with probability $p$ is $-\log p$ (in bits when the log base is 2). Shannon entropy is average surprise [4]:

$$
H(p) = -\sum_i p_i \log p_i.
$$

| Symbol | Meaning |
| --- | --- |
| $p_i$ | Probability assigned to outcome $i$ |
| $\log$ | Natural logarithm unless a bit base is stated |
| $D_{KL}(p \| q)$ | Relative entropy, always non-negative |

Cross-entropy $H(p, q) = -\sum_i p_i \log q_i$ measures how many bits are spent encoding outcomes drawn from $p$ using model $q$. For one-hot labels, cross-entropy equals negative log-likelihood, so training with cross-entropy is maximum likelihood estimation. Perplexity is $\exp(\text{average cross-entropy})$ for natural-log loss; a perplexity of 10 means the model is as uncertain as a uniform choice among 10 options.

KL divergence is the extra cost of using the wrong model:

$$
D_{KL}(p \| q) = H(p, q) - H(p) = \sum_i p_i \log \frac{p_i}{q_i}.
$$

KL is asymmetric, so order matters, and KL is zero only when $p = q$. Mutual information measures how much knowing one variable reduces uncertainty about another, and conditional entropy satisfies $H(X, Y) = H(X) + H(Y \mid X)$. Label smoothing raises target entropy by distributing a small amount of probability mass across all classes.

> [!warning] Technical rigor note: cross-entropy, KL, and perplexity are related but not interchangeable
> Cross-entropy of the empirical label distribution against the model equals average negative log-likelihood. KL equals cross-entropy minus the entropy of the true distribution, so minimizing cross-entropy is equivalent to minimizing KL but the reported numbers differ by $H(p)$. Perplexity is defined from natural-log cross-entropy as $e^{H}$ (or $2^{H}$ in bits); mixing log bases produces the wrong perplexity. Also note that a model assigning probability 0 to the true class returns infinite loss; log-softmax from logits prevents ever materializing zero probability for finite logits.

### 2.5 Optimization: the gradient descent family

Optimization is how a model learns: compute a loss, compute its gradient with respect to parameters, and move parameters opposite the gradient. Plain gradient descent is $\theta \leftarrow \theta - \eta \nabla f(\theta)$ and is sensitive to the learning rate. Too small and training is slow; too large and loss oscillates or diverges [1][3].

SGD with momentum carries a running velocity:

$$
v \leftarrow \beta v + g, \qquad \theta \leftarrow \theta - \eta v.
$$

Adam keeps exponential moving averages of the gradient $m$ and squared gradient $v$, applies bias correction $\hat{m} = m / (1 - \beta_1^t)$ and $\hat{v} = v / (1 - \beta_2^t)$, and updates:

$$
\theta \leftarrow \theta - \eta \frac{\hat{m}}{\sqrt{\hat{v}} + \epsilon}.
$$

| Symbol | Meaning |
| --- | --- |
| $\theta$ | Parameter vector being optimized |
| $\eta$ | Learning rate (step size) |
| $g$ | Gradient $\nabla_\theta f(\theta)$ at the current step |
| $\beta, \beta_1, \beta_2$ | Exponential decay rates for momentum and moments |
| $\epsilon$ | Small constant preventing division by zero |

RMSProp is the second-moment adaptive scaling without the first-moment term or full Adam style bias correction; it is the ancestor of Adam. AdamW decouples weight decay from the adaptive update, applying decay directly to the parameter rather than adding it to the gradient [5]. See [[AI/02_Atomic_Concepts/01_Foundations/Deep_Learning_And_Autograd|Deep Learning and Autograd]] for the training-loop consequences.

The Rosenbrock function $f(x, y) = (1 - x)^2 + 100(y - x^2)^2$ is the classic test case because its narrow curved valley makes plain gradient descent struggle. Optimizer demos sweep learning rates and momentum values and compare trajectories from the same start. On the saddle point $f(x, y) = x^2 - y^2$ started at `[0.01, 0.01]`, momentum and Adam escape faster than plain gradient descent because accumulated state amplifies the unstable direction while first-order steps near the saddle are tiny.

Convex versus non-convex matters for guarantees. A set $\mathcal{C}$ is convex when $(1-t)x + ty \in \mathcal{C}$ for all $x, y \in \mathcal{C}$ and $t \in [0, 1]$; a function $f$ is convex when its epigraph is convex or, for twice-differentiable functions, its Hessian $\nabla^2 f(x) \succeq 0$ everywhere [3]. By Jensen's inequality, $f(\mathbb{E}[X]) \le \mathbb{E}[f(X)]$. A convex loss has one global minimum and gradient descent converges under a suitable learning rate and smoothness assumptions. Deep network losses are non-convex with saddle points and flat directions, so optimizers trade theoretical guarantees for practical speed and robustness. Any optimizer loop should stop or flag when a gradient or parameter becomes `nan`, `inf`, or exceeds a magnitude like `1e15`; otherwise a corrupted update silently poisons the rest of the run.

#### 2.5.1 Constrained optimization: Lagrange multipliers and KKT

Constrained problems take the form $\min_x f(x)$ subject to $g_i(x) \le 0$ and $h_j(x) = 0$. For equality constraints the Lagrangian is:

$$
\mathcal{L}(x, \lambda) = f(x) + \sum_j \lambda_j h_j(x), \qquad \nabla_x \mathcal{L} = 0.
$$

| Symbol | Meaning |
| --- | --- |
| $f(x)$ | Objective to minimize |
| $h_j(x)$ | Equality constraint functions |
| $g_i(x)$ | Inequality constraint functions (KKT case) |
| $\lambda_j, \mu_i$ | Lagrange multipliers; $\mu_i \ge 0$ for inequalities |

With inequality constraints the Karush-Kuhn-Tucker conditions require stationarity $\nabla f + \sum_i \mu_i \nabla g_i + \sum_j \lambda_j \nabla h_j = 0$, primal feasibility $g_i \le 0$, $h_j = 0$, dual feasibility $\mu_i \ge 0$, and complementary slackness $\mu_i g_i(x) = 0$ [3]. Complementary slackness says an inactive constraint has zero multiplier. These conditions underpin support-vector-machine duals, maximum-margin derivations, and the constrained trust-region steps of policy optimization. Worked examples live in [[AI/01_Courses/Math_For_ML/02_Calculus_Probability_And_Optimization/03_Continuous_Optimization_Lagrange_And_Convexity|Continuous Optimization: Lagrange and Convexity]].

### 2.6 SVD, PCA, low-rank structure, and matrix factorizations

Singular value decomposition rewrites any matrix as a rotation, a scaling along axes, and another rotation [1]:

$$
A = U \Sigma V^T.
$$

| Symbol | Meaning |
| --- | --- |
| $U$ | Orthonormal left singular vectors ($m \times m$) |
| $\Sigma$ | Diagonal matrix of singular values $\sigma_1 \ge \sigma_2 \ge \dots \ge 0$ |
| $V^T$ | Orthonormal right singular vectors ($n \times n$) |
| $\sigma_{\max}/\sigma_{\min}$ | Condition number, error amplification bound |

Keeping only the largest $k$ singular values gives the best rank-$k$ approximation in Frobenius and spectral norm (Eckart-Young theorem), which underlies image compression, latent semantic analysis, recommendation systems, and PCA. PCA on centered data is SVD of the centered design matrix: principal directions are right singular vectors and explained variance is proportional to squared singular values. PCA was formalized by Pearson (1901) and Hotelling (1933); the full derivation is in [[AI/01_Courses/Math_For_ML/01_Linear_Algebra_And_Geometry/03_Matrix_Decompositions_Eigen_SVD_And_Cholesky|Matrix Decompositions: Eigen, SVD, and Cholesky]].

SVD also gives the Moore-Penrose pseudoinverse by inverting nonzero singular values and setting the rest to zero, and it exposes the condition number $\sigma_{\max} / \sigma_{\min}$, which bounds how much input error can amplify through a matrix. Solving through SVD avoids the squared condition number of forming normal equations with $A^T A$, roughly doubling usable precision for ill-conditioned matrices.

The geometric intuition is that a matrix stretches space unevenly. SVD finds the orthogonal directions that are only stretched or shrunk and reports each by a singular value. Power iteration finds the dominant eigenvector of $A^T A$ by repeatedly multiplying and normalizing; for the top singular vector $v$ one computes $\sigma = \lVert A v \rVert$ and $u = A v / \sigma$, subtracts the rank-one component $\sigma u v^T$ to deflate, and repeats.

Useful norms are Frobenius $\lVert A \rVert_F = \sqrt{\sum_{ij} A_{ij}^2} = \sqrt{\sum_k \sigma_k^2}$, spectral norm $\sigma_{\max}$, and nuclear norm $\sum_k \sigma_k$. The determinant equals the product of singular values for a square matrix up to sign, and its magnitude is the volume scaling.

The **Cholesky factorization** writes a symmetric positive-definite matrix as $A = L L^T$ with $L$ lower triangular; it costs roughly $n^3/3$ flops, half of LU, and is the numerically preferred way to sample multivariate Gaussians, solve normal equations, and compute determinants $\log\det A = 2\sum_i \log L_{ii}$. A symmetric matrix is positive definite exactly when its Cholesky factorization exists with strictly positive diagonal entries; failing Cholesky is a fast numerical test for loss of positive definiteness.

*Table 1: Matrix factorizations and their computational roles.*

| Factorization | Exists when | Cost (order) | Typical AI use |
| --- | --- | --- | --- |
| LU | General square $A$ | $O(n^3)$ | Solving $Ax = b$ once |
| Cholesky $A = LL^T$ | $A$ symmetric positive definite | $O(n^3/3)$ | Gaussian sampling, $\log\det$, GP covariance |
| Eigendecomposition $A = Q\Lambda Q^{-1}$ | Square, diagonalizable; orthonormal if symmetric | $O(n^3)$ | Spectral clustering, PSD analysis, stability |
| SVD $A = U\Sigma V^T$ | Any matrix, always exists | $O(mn\min(m,n))$ | Low-rank approximation, pseudoinverse, PCA |
| QR $A = QR$ | Any $m \times n$ matrix | $O(mn^2)$ | Least squares, orthogonalization, eigenvalues |

```mermaid
flowchart LR
  A["Input matrix A"] --> B["U: left rotation"]
  A --> C["Sigma: scaling along axes"]
  A --> D["V^T: right rotation"]
  B --> E["A = U Sigma V^T"]
  C --> E
  D --> E
  E --> F["Keep top k singular values (low-rank approximation)"]
  E --> G["Invert nonzero sigmas (pseudoinverse)"]
  E --> H["sigma_max / sigma_min (condition number)"]
```
*Figure 3: SVD decomposition and its three downstream uses in estimation and compression.*

### 2.7 Numerical stability

Floating-point numbers have finite precision: `0.1 + 0.2 != 0.3`, adding a small number to a large one can lose the small number, and softmax on logits `[1000, 1001, 1002]` overflows `math.exp`. Precision formats differ: float16 has 5 exponent bits and 10 mantissa bits with a small dynamic range, bfloat16 has 8 exponent bits and 7 mantissa bits with float32-like range, and mixed-precision training normally keeps a float32 master copy plus loss scaling to keep small gradients representable.

The standard fixes are well known:

- Subtract the maximum logit before exponentiation: `exp(z - max(z))` leaves the ratios unchanged and keeps every exponent non-positive.
- Compute log-softmax and cross-entropy directly from logits and log probabilities instead of materializing probabilities.
- Use the log-sum-exp trick: $\log \sum_i e^{v_i} = m + \log \sum_i e^{v_i - m}$ with $m = \max_i v_i$.
- Use Welford's algorithm for running variance instead of $E[x^2] - E[x]^2$, which suffers catastrophic cancellation.
- Use Kahan compensated summation for long sums.
- Clip gradients by norm during training, which preserves gradient direction; clipping each component independently (`clip_by_value`) can rotate the update away from downhill.
- Keep sigmoid stable for large negative inputs and binary cross-entropy stable by computing from logits.

```python
# Unstable
exps = [math.exp(z) for z in logits]
probs = [e / sum(exps) for e in exps]

# Stable
max_logit = max(logits)
exps = [math.exp(z - max_logit) for z in logits]
total = sum(exps)
probs = [e / total for e in exps]
```

> [!warning] Technical rigor note: mixed precision needs loss scaling in float16
> The exact behavior depends on the format and framework. Float16 weights and gradients can underflow in the small-magnitude tail, so frameworks scale the loss up before backward and unscale the gradients before clipping; bfloat16 has wide exponent range and usually needs no loss scaling. Both formats still accumulate many reductions in float32. Never assume "half precision" means the same numeric contract across float16, bfloat16, and quantized formats.

Two gradient-stabilizing operations that look similar act differently because norm clipping scales the whole vector while value clipping clamps each component independently.

> [!question]- Think first: Why does `clip_by_norm` preserve the direction of the gradient while `clip_by_value` can change it, and why does that matter for training?
> **Solution:** Norm clipping scales every component by the same positive factor `max_norm / total_norm`, so direction is unchanged. Value clipping clamps each component separately, which changes the angle; for example `[10, 20]` clamped at 15 becomes `[10, 15]`. A rotated update may no longer point downhill, so norm clipping is preferred for exploding gradients.

The same overflow concerns reappear when computing normalized probabilities in log space, where subtracting the maximum keeps every exponent safe.

> [!question]- Think first: Why is `logsumexp_stable(values)` computed as `max(values) + log(sum(exp(v - max)))` instead of `log(sum(exp(v)))`?
> **Solution:** Subtracting the maximum keeps exponents non-positive so `exp` cannot overflow, and adding the maximum back outside the log makes the expression mathematically identical. For values like `[500, 501, 502]`, the naive version overflows while the shifted version is accurate.

Numerical fragility also shows up in linear algebra routines, where a nearly singular matrix can fail a factorization even when theory says a solution exists.

> [!question]- Think first: A symmetric matrix fails Cholesky factorization during Gaussian-covariance sampling. What does that imply, and how does adding $\epsilon I$ change the matrix?
> **Solution:** Cholesky exists only for symmetric positive-definite matrices, so failure means the matrix has a non-positive eigenvalue (loss of positive definiteness) due to rounding or ill-conditioning. Adding $\epsilon I$ shifts every eigenvalue upward by $\epsilon$; choosing $\epsilon$ large enough restores positive definiteness while changing the distribution slightly.

## 3. Cross-domain connections

- **Observability metrics and thresholds:** [[Monitoring/Splunk/02_Architecture_Indexing_And_SPL_Essentials|Splunk Architecture, Indexing, and SPL Essentials]] uses inverse-document-frequency weighting and log-space scoring that mirror the information-theory and stable-log arithmetic in this note.
- **Statistical alerting:** [[Microsoft/Azure/AZ-104/06_Monitoring_And_Recovery/01_Azure_Monitor|Azure Monitor]] applies thresholding and statistical aggregation to time series, the same bias-variance and threshold trade-off that governs choosing decision thresholds and metrics.
- **Infrastructure drift and distribution shift:** [[DevOps/Terraform/03_Engine_And_State/04_State_Surgery_Refactoring_Import_And_Drift|Terraform State Surgery, Refactoring, Import, and Drift]] treats drift between desired and observed state; in ML, distribution drift is the statistical analog described in [[AI/02_Atomic_Concepts/01_Foundations/Classical_ML_And_Evaluation|Classical ML and Evaluation]].
- **Adaptive control loops:** [[Citrix/CitrixCloud/03_Adaptive_Transport_EDT|Citrix Cloud Adaptive Transport (EDT)]] is a feedback-controlled system that reacts to observed conditions; optimizers with momentum and adaptive scaling are feedback controllers on parameter space.

## 4. Common traps and troubleshooting

- **Gradient overwrite instead of accumulation.** Symptom: gradients pass single-path checks but diverge on shared nodes or residual connections. Cause: `=` in a backward closure. Fix: use `+=` and add a test expression such as `x * x + x * x`.
- **Unscaled features in gradient-based models.** Symptom: convergence stalls or oscillates on features with wildly different units. Cause: one feature's gradient dwarfs another's. Fix: standardize features and targets, or use adaptive optimizers with a validation sweep.
- **Overflow or NaN in softmax and cross-entropy.** Symptom: `inf` or `nan` loss with large logits. Cause: exponentiating raw logits or taking log of zero. Fix: log-sum-exp shifting, log-softmax from logits, probability clamping as a last resort.
- **Log-space underflow in Naive Bayes or language scoring.** Symptom: probabilities collapse to zero after a few features or tokens. Fix: sum log probabilities with Laplace smoothing for categorical features.
- **Naive normal equations on ill-conditioned matrices.** Symptom: wildly unstable coefficients for nearly collinear features. Fix: solve with SVD or QR, use a pseudoinverse tolerance, and inspect the condition number.
- **Optimizer blow-up.** Symptom: loss jumps to `inf` after a few steps. Fix: guard for non-finite values, lower learning rate, apply warmup, clip gradients by norm.

**Bad:**

```text
Debug "the model doesn't learn" by changing architecture before checking
feature scales, loss numerics, and a single-batch gradient check.
```

**Good:**

```text
Verify one analytic gradient against finite differences, confirm softmax
stability, standardize inputs, then sweep learning rate.
```

## 5. Expert judgment (when to use and when not to)

*Table 2: Technique selection and failure modes.*

| Technique | Use when | Avoid when |
| --- | --- | --- |
| Cosine similarity | Comparing embeddings across varying magnitudes | Length or magnitude is itself meaningful signal |
| Plain SGD | Small models, interpretable debugging, strong regularization | Ill-conditioned deep networks without tuning |
| SGD with momentum | Strong baseline for vision and many CNNs | Very noisy gradients with an unstable learning rate |
| Adam / AdamW | Transformers, sparse gradients, fast prototyping | Very tight generalization targets where tuned SGD wins; also avoid coupling weight decay into the gradient |
| Full SVD | Matrices up to a few thousand dimensions, analysis, PCA | Billion-scale sparse matrices where randomized/truncated SVD is needed |
| Cholesky | Symmetric positive-definite systems and Gaussian sampling | Indefinite or non-symmetric matrices; use LDL or QR/SVD instead |
| Exact closed form | Small linear/polynomial least squares with $X^T X$ well-conditioned | High-dimensional or ill-conditioned problems; use QR/SVD or gradient methods |

A core trade-off is interpretability and guarantees versus scalar performance. Convex linear models offer closed forms, calibration, and proofs of convergence [3]; non-convex deep networks offer capacity at the cost of tuning, initialization, and stability engineering. In practice, start with the simplest method whose assumptions match the data and move to more expressive models only after measuring the residual error of the simpler one.

Anti-patterns include selecting a model by training loss alone, trusting naive numerical code on logits, and treating gradient descent hyperparameters as universal constants instead of data- and architecture-dependent choices.

## 6. Sources and evolution

- **AI Engineering from Scratch, Phase 01 (Math Foundations):** supplied the vector and matrix geometry, from-scratch `Value` autodiff engine, Bayes and Naive Bayes examples, information theory functions, gradient descent/momentum/Adam implementations, SVD and low-rank compression work, and the numerical stability library.
- **Deisenroth, Faisal, and Ong, Mathematics for Machine Learning (2020):** supplied the unified linear-algebra, matrix-decomposition, vector-calculus, probability, and constrained-optimization (Lagrange/KKT/convexity) treatment [1].
- **Goodfellow, Bengio, and Courville, Deep Learning (2016):** supplied the rigorous treatment of linear algebra, probability, information theory, and numerical computation used to frame the section ordering [2].
- **Boyd and Vandenberghe, Convex Optimization (2004):** supplied the convexity definitions, Lagrangian duality, and KKT conditions [3].
- **Shannon (1948) and Cover and Thomas:** supplied the entropy, cross-entropy, KL, and mutual information definitions [4].
- **Kahan (1965) and Welford (1962):** supplied compensated summation and stable online variance.
- **Evolution of this note:** consolidated from the former math foundations chapter and cross-linked to the deep learning and classical ML atoms so formulas live here once and training mechanics live there.

## Active recall

### Question 1

In the autodiff engine, what are the two things `Value.backward()` must do before invoking backward closures, and why does order matter?

> [!success]- Show solution
> **Answer:** Build a topological order of the graph reachable through `_prev` and seed `self.grad = 1.0` on the output node. Then call each node's backward closure in reversed topological order.
>
> **Why:** A node with multiple parents must receive contributions from all of them before propagating its accumulated gradient to its own children.

### Question 2

Why does Naive Bayes work in log space with Laplace smoothing, and what fails without each part?

> [!success]- Show solution
> **Answer:** Logs turn products of many small probabilities into sums, avoiding underflow to zero; Laplace smoothing prevents zero counts from producing `-inf` log scores. Without logs, long documents underflow; without smoothing, unseen words dominate and entire classes score invalid.
>
> **Why:** Probabilities shrink multiplicatively with every feature, so numeric representation must be additive and every factor must remain strictly positive.

### Question 3

During Adam training, why do the bias-corrected estimates `m_hat` and `v_hat` matter most in the first steps?

> [!success]- Show solution
> **Answer:** With zero-initialized exponential moving averages, both `m` and `v` are biased toward zero early. Because `v` grows more slowly at first, the uncorrected ratio `m / sqrt(v)` is inflated and early steps are too large. Dividing by `1 - beta^t` corrects the initialization bias.
>
> **Why:** Adam normalizes by the square root of a second moment accumulated from a handful of samples; without bias correction, that small-sample estimate misstates the true gradient scale.

### Question 4

A rank-5 recommendation matrix of shape 100x80 has a pseudoinverse computed through SVD; why is this more accurate than inverting every eigenvalue of `A^T A`?

> [!success]- Show solution
> **Answer:** Singular values below a tolerance are set to zero in the pseudoinverse, and SVD operates directly on `A`. Forming `A^T A` squares the condition number, turning a small singular value into a much smaller eigenvalue and amplifying rounding error.
>
> **Why:** Numerical precision is lost as the condition number grows; working on `A` instead of `A^T A` keeps roughly twice the precision for ill-conditioned matrices.

### Question 5

For $\min_x f(x)$ subject to $h(x) = 0$, write the Lagrangian and the first-order condition. If a constraint is replaced by $g(x) \le 0$, which extra KKT conditions appear?

> [!success]- Show solution
> **Answer:** $\mathcal{L}(x, \lambda) = f(x) + \lambda h(x)$ with $\nabla_x \mathcal{L} = 0$ and $h(x) = 0$. For an inequality, stationarity gains $\mu \nabla g$, dual feasibility requires $\mu \ge 0$, and complementary slackness requires $\mu g(x) = 0$.
>
> **Why:** The multiplier measures the sensitivity of the objective to the constraint; non-negativity and complementary slackness encode that an inactive constraint contributes no gradient and an active one pushes only in the allowed direction.

### Question 6

A symmetric covariance matrix passes a positive-definite check but Cholesky fails in float32. Give two practical fixes and explain the trade-off.

> [!success]- Show solution
> **Answer:** Add a small jitter $\epsilon I$ to the diagonal (eigenvalue shift) or compute in higher precision / use an eigendecomposition-based square root with eigenvalue flooring. Jitter is simple and cheap but biases the covariance and must be small enough not to distort samples.
>
> **Why:** Cholesky is a finite-precision rank-revealing test; near-singular matrices can lose strict positive definiteness through rounding even when exact arithmetic would succeed.

## References

1. **Marc Peter Deisenroth, A. Aldo Faisal, Cheng Soon Ong (2020).** *Mathematics for Machine Learning.* Cambridge University Press. ISBN 978-1-108-45514-5 — unified linear algebra, matrix decompositions, vector calculus, probability, and continuous optimization textbook [1].
2. **Ian Goodfellow, Yoshua Bengio, Aaron Courville (2016).** *Deep Learning.* MIT Press — canonical treatment of the linear algebra, probability, information theory, and numerical computation foundations of deep learning [2].
3. **Stephen Boyd, Lieven Vandenberghe (2004).** *Convex Optimization.* Cambridge University Press — definitive reference for convexity, Lagrangian duality, and KKT conditions [3].
4. **Claude E. Shannon (1948).** *A Mathematical Theory of Communication.* Bell System Technical Journal, 27(3), 379–423. DOI: 10.1002/j.1538-7305.1948.tb01338.x — origin of entropy, mutual information, and channel capacity [4].
5. **Ilya Loshchilov, Frank Hutter (2017).** *Decoupled Weight Decay Regularization.* arXiv:1711.05101. https://arxiv.org/abs/1711.05101 — introduces AdamW and shows why decoupling weight decay from adaptive gradients improves generalization [5].
6. **Karl Pearson (1901).** *On Lines and Planes of Closest Fit to Systems of Points in Space.* Philosophical Magazine, 2(11), 559–572 — original principal-component formulation.
7. **Harold Hotelling (1933).** *Analysis of a Complex of Statistical Variables into Principal Components.* Journal of Educational Psychology, 24(6), 417–441 — statistical PCA derivation.
