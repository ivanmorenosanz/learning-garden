---
type: course
domain: AI
level: fundamentals
status: consolidated
sources:
  - "https://github.com/rohitg00/ai-engineering-from-scratch"
  - "phases/01-math-foundations/01-linear-algebra-intuition/code/vectors.py"
  - "phases/01-math-foundations/05-chain-rule-and-autodiff/code/autodiff.py"
  - "phases/01-math-foundations/07-bayes-theorem/code/bayes.py"
  - "phases/01-math-foundations/08-optimization/code/optimizers.py"
  - "phases/01-math-foundations/09-information-theory/code/information_theory.py"
  - "phases/01-math-foundations/11-singular-value-decomposition/code/svd.py"
  - "phases/01-math-foundations/13-numerical-stability/code/numerical.py"
  - "Deisenroth, Faisal & Ong (2020), Mathematics for Machine Learning, Cambridge University Press"
  - "Boyd & Vandenberghe (2004), Convex Optimization, Cambridge University Press"
  - "Kingma & Ba (2014), Adam: A Method for Stochastic Optimization, arXiv:1412.6980"
  - "Shannon (1948), A Mathematical Theory of Communication"
related:
  - "[[AI/00_MOCs/MOC_AI|AI Engineering MOC]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Mathematics_For_AI|Mathematics for AI]]"
  - "[[AI/01_Courses/AI_From_Scratch/00_Study_Plan|00_Study_Plan]]"
  - "[[AI/01_Courses/Math_For_ML/Math_For_ML|Mathematics for Machine Learning]]"
  - "[[AI/01_Courses/Math_For_ML/01_Linear_Algebra_And_Geometry/01_Linear_Algebra_Vectors_And_Mappings|Math for ML: vectors and mappings]]"
  - "[[AI/01_Courses/Math_For_ML/02_Calculus_Probability_And_Optimization/01_Vector_Calculus_Jacobians_And_Backpropagation|Math for ML: vector calculus and backpropagation]]"
  - "[[AI/01_Courses/Understanding_Deep_Learning/01_Core_Architectures_And_Training/04_Gradients_Backpropagation_And_Initialization|UDL: gradients, backpropagation, and initialization]]"
tags:
  - ai
  - ai-engineering
  - ai-from-scratch
  - course
  - math
  - linear-algebra
  - autodiff
  - optimization
created: 2026-12-22
updated: 2026-12-24
---

# 02 — Math foundations from scratch

> Up: [[AI/01_Courses/AI_From_Scratch/INDEX|AI Engineering from Scratch MOC]] · Theme: [[AI/01_Courses/AI_From_Scratch/INDEX#Theme 1 — Foundations: setup, math, and classical ML|Theme 1 — Foundations]] · Prev: [[AI/01_Courses/AI_From_Scratch/01_Foundations/01_Repo_Architecture_Setup_And_Tooling|01 — Repo architecture, setup, and tooling]] · Next: [[AI/01_Courses/AI_From_Scratch/01_Foundations/03_Classical_ML_And_Evaluation|03 — Classical ML and evaluation]]

> [!abstract] Abstract
> Every machine-learning algorithm is a composition of linear maps, differentiable functions, probability models, and optimization steps; this chapter implements each building block in dependency-free code so the mathematics becomes operational rather than declarative [1]. It covers vector and matrix geometry, reverse-mode automatic differentiation via a topological chain rule, Bayes' rule and information theory, gradient descent with momentum and Adam, singular value decomposition and low-rank approximation, and floating-point stabilization with log-sum-exp, Welford, Kahan, and norm clipping [1][2]. The theoretical derivations are developed in full in the companion `Math_For_ML` course and the canonical atomic note, while this chapter keeps the repository-specific code paths, numerical examples, and executable checks [1]. The chapter ends with a gradient-check drill that extends the autograd engine with a new differentiable operation.

**In one sentence:** Every AI algorithm is a composition of vectors and matrices, differentiable functions, probability models, and optimization loops, and the mathematics only becomes real when you implement each piece in code.

**If you remember only one thing:** A neural network forward pass is matrix-vector algebra, its training signal is the chain rule applied over a computational graph, and its stability depends on numerical tricks like subtracting the maximum before exponentiation.

> [!info] New to the math stack?
> Picture a recipe that uses four kitchen scales: one measures direction and length (linear algebra), one measures sensitivity to tiny ingredient changes (calculus and autodiff), one measures uncertainty (probability and information), and one decides how much to adjust the recipe each batch (optimization). A single floating-point error is like misreading a scale; the stability tricks keep the kitchen from catching fire.

```mermaid
flowchart LR
  LIN["Linear algebra: vectors, matrices, SVD"] --> NN["Neural network layer and embeddings"]
  AUTO["Autodiff: chain rule on a DAG"] --> NN
  PROB["Probability and information: Bayes, entropy, KL"] --> LOSS["Loss functions and uncertainty"]
  OPT["Optimization: GD, momentum, Adam"] --> NN
  NUM["Numerical stability: log-sum-exp, Welford, clipping"] --> AUTO
  NUM --> LOSS
  NN --> LOSS
  LOSS --> OPT
  OPT -->|"parameter update"| NN
```

*Figure 1: How the five mathematical pillars of this chapter connect into one trainable model: linear algebra builds the forward pass, autodiff differentiates it, probability defines the loss, optimization updates parameters, and numerical stability protects every step [1].*

## Prerequisites

- Complete [[AI/01_Courses/AI_From_Scratch/01_Foundations/01_Repo_Architecture_Setup_And_Tooling|01 — Repo architecture, setup, and tooling]] or confirm Python 3.11+ and NumPy work from the repository root.
- High-school algebra and comfort with sums, functions, and basic derivatives.
- Optional refresher from [[AI/01_Courses/AI_From_Scratch/00_Study_Plan|00 — Study plan]] and [[AI/01_Courses/AI_From_Scratch/INDEX|AI Engineering from Scratch MOC]].

## Theory anchors

Deep theory and math live in the canonical atomic concepts and the formal textbook course; this chapter keeps the repository-specific walkthrough, code paths, and commands.

- [[AI/02_Atomic_Concepts/01_Foundations/Mathematics_For_AI|Mathematics for AI]]
- [[AI/01_Courses/Math_For_ML/Math_For_ML|Mathematics for Machine Learning]] — full derivations of linear algebra, geometry, decompositions, vector calculus, probability, convex optimization, PCA/GMM/EM, and SVMs [1][2].

## 1. Vectors, matrices, and the geometry of a layer

A vector is a list of numbers with geometry: it has a length and a direction. The dot product of two vectors measures how much they point the same way, and its magnitude depends on both lengths and the angle between them. Dividing the dot product by the product of magnitudes gives cosine similarity, which is scale-invariant and therefore useful for comparing embeddings. Projection decomposes one vector into the part along another vector plus a perpendicular residual.

The key formulas are compact. The dot product and cosine similarity are:

$$a \cdot b = \sum_i a_i b_i, \qquad \cos(a,b) = \frac{a \cdot b}{\lVert a \rVert\,\lVert b \rVert} \tag{1}$$

- $a, b \in \mathbb{R}^d$ — two vectors of the same dimension $d$;
- $a_i$ — the $i$-th coordinate of $a$;
- $\lVert a \rVert = \sqrt{a\cdot a}$ — Euclidean norm.

The projection of $a$ onto $b$ is $\frac{a \cdot b}{b \cdot b}\,b$. A matrix is a linear transformation, and a dense neural layer with no bias is exactly one: $(W v)_i = \sum_j W_{ij} v_j$. Matrix multiplication composes such transformations, which is why stacked layers are a chain of matrix products interleaved with nonlinearities. Matrix rank is the number of linearly independent rows or columns.

**Bad:**

```text
Compare raw dot products between embeddings of different lengths and magnitudes,
then conclude that the larger-magnitude vector is "more similar".
```

**Good:**

```text
Use cosine similarity or normalize vectors first, then compare alignment.
```

`phases/01-math-foundations/01-linear-algebra-intuition/code/vectors.py` implements this geometry with no dependencies. The `Vector` class stores `components` and `dim`, and defines `__add__`, `__sub__`, `__mul__` for scalar scaling, `dot`, `magnitude`, `normalize`, `cosine_similarity`, `angle_between`, and `project_onto`. `angle_between` clamps cosine similarity into $[-1, 1]$ before calling `math.acos`, a small guard against floating-point drift that would otherwise raise a domain error. `is_independent(vectors)` computes rank with Gaussian elimination over the vectors as rows, and `gram_schmidt(vectors)` orthonormalizes a list of vectors by subtracting earlier projections and normalizing, skipping vectors whose residual magnitude falls below `1e-10`.

The `Matrix` class stores `rows` and `shape`. Its `__matmul__` overload handles both `Matrix @ Vector` and `Matrix @ Matrix`, and `transpose()` and `rank()` round out the operations. The `__main__` block is a guided tour: it shows vector arithmetic and dot products, rotates `Vector([3, 1])` by 90 degrees with `Matrix([[0, -1], [1, 0]])`, prints angles between basis and diagonal vectors, shows a projection and its near-zero residual dot product, tests linear independence, runs Gram-Schmidt, checks ranks of several matrices, and finishes by multiplying a random 2x3 weight matrix by a 3D input vector. That final print is the lesson's punchline: a neural network layer is literally a matrix times a vector.

```bash
python3 phases/01-math-foundations/01-linear-algebra-intuition/code/vectors.py
```

> [!question]- Think first: In `vectors.py`, why does `angle_between` clamp cosine similarity to `[-1.0, 1.0]` before calling `math.acos`, and what input could trigger the problem?
> **Solution:** Floating-point rounding can make cosine similarity slightly above 1.0 or slightly below -1.0 for identical or opposite vectors. `math.acos` raises `ValueError` outside `[-1, 1]`, especially for nearly parallel or normalized vectors where the computed ratio can round just above 1.0 or below -1.0. Clamping keeps the geometry correct while preventing a domain error.

## 2. Chain rule and automatic differentiation

Training a model means adjusting parameters to reduce a loss. The loss is a composition of many simple operations, so its gradient with respect to each input follows from the chain rule. Backpropagation is not a different calculus; it is the chain rule evaluated efficiently on a graph where shared subexpressions are visited once. The efficiency comes from processing operations in reverse topological order and reusing derivatives already computed for downstream nodes [4].

The plain-language intuition is that each operation knows its own local derivative, and the engine routes responsibility backward. For addition, both inputs receive the output gradient. For multiplication, each input receives the output gradient times the other input. For a node used by two parents, the incoming gradient contributions add. That accumulation is the subtle part: forgetting it silently produces wrong answers in any model with reuse or branching.

```mermaid
flowchart RL
  x1["x1 = Value(2.0)"] --> a["a = x1 * x2"]
  x2["x2 = Value(3.0)"] --> a
  a --> b["b = a + 1.0"]
  b --> y["y = relu(b)"]
  y -. "y.backward(): grad = 1.0" .-> b
  b -. "route gradient to a" .-> a
  a -. "x2.data to x1, x1.data to x2" .-> x1
  a -.-> x2
```

*Figure 2: A tiny computational graph from `autodiff.py`; the solid arrows are the forward pass and the dashed arrows are the reverse-mode gradient routing after `y.backward()` seeds the output gradient with 1.0 [4].*

The value-based engine in `phases/01-math-foundations/05-chain-rule-and-autodiff/code/autodiff.py` follows that design. Each `Value` stores `data`, `grad`, `_backward`, `_prev` (a set of children), and `_op`. Operators create a new `Value` and attach a closure that adds the appropriate contribution to each child's `grad` using `+=`. The supported operations are `__add__`, `__mul__`, `__pow__`, `__truediv__` (implemented via a power of -1), `relu`, `tanh`, `exp`, and `log`. Operator overloads such as `__radd__`, `__rmul__`, `__neg__`, `__sub__`, and `__rsub__` let Python numbers interact with `Value` objects.

`Value.backward()` is the core. It recursively walks `_prev` with a `visited` set to build a topological order, sets `self.grad = 1.0`, then iterates the reversed order and calls each node's `_backward`. Built on top are `Neuron`, `Layer`, and `MLP` classes with `parameters()` helpers. `gradient_check(build_expr, x_val, h=1e-7)` compares the autodiff gradient against a central finite difference $(f(x+h) - f(x-h)) / (2h)$. The demo functions include a basic `relu(x1 * x2 + 1)` check, a power demo, a single neuron, exp and log checks, a table of five expressions checked numerically, a 100-step XOR training loop for an `MLP([2, 4, 1])`, and an optional comparison against PyTorch tensors with `requires_grad=True`.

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

> [!warning] Technical rigor note — accumulation and reverse topological order
> Using `=` instead of `+=` in `_backward` passes simple chain-shaped tests because each node is used once. It fails as soon as a value is reused, such as `y = x * x` or a residual connection, because the second contribution overwrites the first. The same discipline applies in production frameworks: PyTorch accumulates into `.grad` across `backward()` calls until `zero_grad()` resets it, which is why gradient accumulation is deliberate and why a forgotten reset corrupts a training step.

Run the engine and watch the assertions print `PASSED`:

```bash
python3 phases/01-math-foundations/05-chain-rule-and-autodiff/code/autodiff.py
```

## 3. Probability, Bayes, and information theory

Machine learning predicts under uncertainty, and probability is how uncertainty is represented. Bayes' theorem updates a prior belief with evidence: a rare disease stays rare after one positive test because the base rate dominates the false positive rate. In classification, Naive Bayes applies the same logic with a simplifying assumption that features are conditionally independent given the class. That assumption is usually false, yet the classifier is quick, interpretable, and effective on text.

Information theory supplies the loss functions [6]. The surprise of an event with probability $p$ is $-\log p$, and entropy is the average surprise $H(p) = -\sum_i p_i \log p_i$. Cross-entropy $H(p, q) = -\sum_i p_i \log q_i$ measures how many bits you spend encoding outcomes drawn from $p$ using a model $q$:

$$D_{\mathrm{KL}}(p \,\|\, q) = H(p, q) - H(p) = \sum_i p_i \log \frac{p_i}{q_i} \tag{2}$$

- $p_i$ — true probability of outcome $i$;
- $q_i$ — model probability of outcome $i$;
- $H(p,q)$ — cross-entropy, the expected code length under model $q$;
- $D_{\mathrm{KL}}$ — extra cost of using the wrong model, nonnegative and asymmetric.

Mutual information measures how much knowing one variable reduces uncertainty about another.

The practical problem is numerical. Multiplying hundreds of small probabilities underflows to zero, so Naive Bayes works in log space, and softmax subtracts the maximum logit before exponentiating.

`phases/01-math-foundations/07-bayes-theorem/code/bayes.py` implements both the simple and sequential forms. `bayes(prior, likelihood, false_positive_rate)` computes the posterior from the evidence; `sequential_bayes` repeats the update across tests.

The `NaiveBayes` class stores `class_counts`, `word_counts`, `class_word_totals`, and `vocab`. Its `train` method counts tokens; `_log_prior` and `_log_likelihood` apply Laplace smoothing with `(count + smoothing) / (total + smoothing * vocab_size)`; `predict` and `predict_proba` sum log scores, and `predict_proba` stabilizes the exponentiation by subtracting the maximum score. `top_words` ranks the strongest indicators per class.

The demo blocks in `bayes.py` include a medical test with prior `0.0001`, sensitivity `0.99`, and false positive rate `0.01`; a spam-filter probability calculation; a `NaiveBayes` classifier trained on twelve short messages; an MLE versus MAP comparison on seven heads in ten flips; sequential Beta updating with batch equivalence; and a Bayesian A/B test that samples `_beta_sample` through `_gamma_sample` to estimate `P(B > A)` and a 90% credible interval for lift.

`phases/01-math-foundations/09-information-theory/code/information_theory.py` covers the information side. `information_content` returns `-log(p) / log(base)` and treats $p \le 0$ as infinite surprise. `entropy`, `cross_entropy`, `kl_divergence`, `mutual_information`, `conditional_entropy`, and `joint_entropy` are implemented directly from their definitions.

`softmax(logits)` subtracts `max_logit` before `math.exp`, and `cross_entropy_loss(true_class, logits)` returns the negative log probability of the true class. `negative_log_likelihood` averages that over a batch; `perplexity(avg_cross_entropy, base="e")` returns `math.exp(avg_cross_entropy)` for natural-log loss. The demos verify that cross-entropy equals negative log-likelihood, that KL is asymmetric, that $H(X, Y) = H(X) + H(Y | X)$, and that label smoothing raises target entropy.

**Bad:**

```python
p = 1.0
for word in words:
    p *= word_counts[word] / total_words
return p
```

**Good:**

```python
score = log_prior
for word in words:
    score += math.log((count + smoothing) / (total + smoothing * vocab_size))
return score
```

> [!question]- Think first: A medical test is 99% sensitive with a 1% false positive rate, and the disease has a prior of 0.0001. Why is the posterior probability after one positive test still far below 50%, and what happens to it after a second positive test?
> **Solution:** The evidence is `0.99 * 0.0001 + 0.01 * 0.9999`, which is dominated by the false positive term because healthy people are about ten thousand times more common. So the posterior is about `0.000099 / 0.010099`, roughly 1%. A second positive test updates the prior to about 1%, pulling the posterior up to roughly 50% but still not certainty. The base rate matters as much as the test accuracy.

## 4. Optimization: the gradient descent family

Optimization is how a model learns: you compute a loss, compute its gradient with respect to parameters, and move the parameters opposite the gradient. Plain gradient descent is the simplest version and is sensitive to the learning rate. Too small and training is slow; too large and the loss oscillates or diverges. Momentum addresses slow progress along shallow valleys by carrying a running velocity. Adam adds per-parameter adaptive scaling plus bias correction so that early steps are not biased toward zero [5].

The update rules are short. Gradient descent is $\theta \leftarrow \theta - \eta \nabla f(\theta)$. SGD with momentum keeps $v \leftarrow \beta v + g$ and updates $\theta \leftarrow \theta - \eta v$. Adam keeps exponential moving averages $m$ and $v$ and applies bias correction:

$$\hat{m}_t = \frac{m_t}{1-\beta_1^t}, \qquad \hat{v}_t = \frac{v_t}{1-\beta_2^t}, \qquad \theta_t = \theta_{t-1} - \eta\,\frac{\hat{m}_t}{\sqrt{\hat{v}_t}+\epsilon} \tag{3}$$

- $\theta_t$ — parameter vector after step $t$;
- $\eta$ — learning rate;
- $m_t, v_t$ — exponential moving averages of the gradient and squared gradient;
- $\beta_1, \beta_2 \in [0,1)$ — decay rates for the two moments;
- $\hat{m}_t, \hat{v}_t$ — bias-corrected moment estimates;
- $\epsilon$ — small constant preventing division by zero.

The Rosenbrock function $f(x, y) = (1 - x)^2 + 100(y - x^2)^2$ is the test case because its narrow curved valley makes plain gradient descent struggle.

`phases/01-math-foundations/08-optimization/code/optimizers.py` implements all three optimizers with the same interface. `rosenbrock(params)` and `rosenbrock_gradient(params)` provide the test objective. `GradientDescent(lr)`, `SGDMomentum(lr, momentum)` (which lazily initializes `velocity`), and `Adam(lr, beta1, beta2, epsilon)` (which lazily initializes `m`, `v`, and `t`) each implement `step(params, grads)`. The `optimize(optimizer, func, grad_func, start, steps=5000)` loop records the parameter history and breaks if any gradient or parameter becomes `nan`, `inf`, or larger than `1e15` in absolute value, with `OverflowError` and `ValueError` guarded too.

Supporting utilities make the demos readable. `distance_to_minimum` measures distance to `(1.0, 1.0)`, `find_convergence_step` finds the first step under a loss threshold, `print_trajectory` prints sampled rows, and `print_ascii_convergence` plots log10 loss as a simple bar chart. The demo blocks compare the three optimizers starting from `[-1.0, 1.0]` for 5000 steps, sweep learning rates `[0.0001, 0.0005, 0.001, 0.005]`, sweep momentum values `[0.0, 0.5, 0.9, 0.99]`, and test escaping a saddle point $f(x, y) = x^2 - y^2$ from `[0.01, 0.01]` where momentum and Adam move off the unstable direction while plain gradient descent barely escapes.

```bash
python3 phases/01-math-foundations/08-optimization/code/optimizers.py
```

> [!question]- Think first: Why does `optimize` test both gradients and parameters for `nan`, `inf`, or magnitude above `1e15` and break out of the loop instead of continuing?
> **Solution:** A non-finite or exploding gradient means the next parameter update is meaningless. Continuing would either raise on a subsequent operation or silently poison the rest of the history. Breaking preserves the trajectory up to the failure and lets the demos report divergence cleanly, which is also what makes the learning-rate sweep safe.

## 5. SVD, low-rank structure, and numerical stability

Singular value decomposition rewrites any matrix as a rotation, a scaling along axes, and another rotation [1]:

$$A = U \Sigma V^{\top}, \qquad \sigma_1 \ge \sigma_2 \ge \cdots \ge \sigma_r \ge 0 \tag{4}$$

- $A \in \mathbb{R}^{m \times n}$ — input matrix of rank $r$;
- $U \in \mathbb{R}^{m \times m}$ — left orthogonal matrix (rotation in output space);
- $\Sigma \in \mathbb{R}^{m \times n}$ — diagonal matrix of singular values $\sigma_i$;
- $V^{\top} \in \mathbb{R}^{n \times n}$ — right orthogonal matrix (rotation in input space).

This is the most useful factorization in applied linear algebra. Keeping only the largest $k$ singular values gives the best rank-$k$ approximation, which underlies image compression, latent semantic analysis, recommendation systems, and PCA [1][3]. The same factorization gives the pseudoinverse by inverting nonzero singular values and setting the rest to zero, and it exposes the condition number $\sigma_{\max} / \sigma_{\min}$, which bounds how much input error can amplify through the matrix.

The intuition comes before the formulas. A matrix stretches space unevenly; SVD finds the orthogonal directions that are only stretched and shrinks them by singular values. Power iteration finds the dominant eigenvector by repeatedly multiplying by the matrix and normalizing. For $A$, finding the top singular vector means applying power iteration to $A^{\top} A$, then taking $u = A v / \sigma$ and subtracting the rank-one component to deflate.

`phases/01-math-foundations/11-singular-value-decomposition/code/svd.py` implements `power_iteration(M, num_iters=200, tol=1e-10)`, `svd_from_scratch(A, k=None)` with deflation, `truncated_svd`, `reconstruct`, `compression_ratio`, and `pseudoinverse_via_svd`. The demos cover basics versus `numpy.linalg.svd`, the rotate-scale-rotate geometry, Eckart-Young low-rank approximation, image compression on a synthetic 256x256 image, recommendation with missing ratings, latent semantic analysis, noise reduction, pseudoinverse on overdetermined, underdetermined, and singular systems, condition numbers, PCA as SVD on centered data, and rank, Frobenius norm, spectral norm, nuclear norm, and the determinant product identity.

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

*Figure 3: The singular value decomposition and its three downstream uses: truncated reconstruction, Moore-Penrose pseudoinverse, and condition-number analysis [1][3].*

Numerical stability is the other half of making math work in code. Floating-point numbers have finite precision: `0.1 + 0.2 != 0.3`, adding a small number to a large one can lose the small number, and softmax on logits `[1000, 1001, 1002]` overflows `math.exp`. The fixes are standard: subtract the maximum before exponentiation, compute log-softmax and cross-entropy from log probabilities, use Welford's algorithm for variance instead of `E[x^2] - E[x]^2`, use Kahan summation for long sums, and clip gradients by norm during training.

| Topic | Core object in the repo | Failure it prevents | Companion deep dive |
| --- | --- | --- | --- |
| Linear algebra and geometry | `Vector`, `Matrix`, `gram_schmidt` | Comparing embeddings by raw dot product | [[AI/01_Courses/Math_For_ML/01_Linear_Algebra_And_Geometry/02_Analytic_Geometry_Inner_Products_And_Projections\|Math for ML: inner products and projections]] |
| Autodiff | `Value`, `backward`, `gradient_check` | Overwriting instead of accumulating gradients | [[AI/01_Courses/Math_For_ML/02_Calculus_Probability_And_Optimization/01_Vector_Calculus_Jacobians_And_Backpropagation\|Math for ML: vector calculus and backprop]] |
| Probability and information | `bayes`, `NaiveBayes`, `entropy`, `kl_divergence` | Underflow from multiplying probabilities | [[AI/01_Courses/Math_For_ML/02_Calculus_Probability_And_Optimization/02_Probability_Distributions_And_Change_Of_Variables\|Math for ML: probability distributions]] |
| Optimization | `GradientDescent`, `SGDMomentum`, `Adam` | Divergence from unscaled learning rates | [[AI/01_Courses/Math_For_ML/02_Calculus_Probability_And_Optimization/03_Continuous_Optimization_Lagrange_And_Convexity\|Math for ML: continuous optimization]] |
| SVD and low rank | `svd_from_scratch`, `pseudoinverse_via_svd` | Squared condition number through $A^T A$ | [[AI/01_Courses/Math_For_ML/01_Linear_Algebra_And_Geometry/03_Matrix_Decompositions_Eigen_SVD_And_Cholesky\|Math for ML: matrix decompositions]] |
| Numerical stability | `softmax_stable`, `logsumexp_stable`, `clip_by_norm` | `exp` overflow and exploding gradients | [[AI/02_Atomic_Concepts/01_Foundations/Mathematics_For_AI\|Mathematics for AI]] |

*Table 1: Comparative map from each mathematical pillar to its repository implementation, the numerical failure it guards against, and the canonical deep-dive note for full derivations.*

`phases/01-math-foundations/13-numerical-stability/code/numerical.py` implements each of those fixes side by side with the naive version. `softmax_naive` versus `softmax_stable`, `logsumexp_naive` versus `logsumexp_stable`, `log_softmax_stable`, `cross_entropy_naive` versus `cross_entropy_stable`, `sigmoid_naive` versus `sigmoid_stable`, `binary_cross_entropy_naive` versus `binary_cross_entropy_stable`, `numerical_gradient`, `check_gradient`, `clip_by_value`, `clip_by_norm`, `check_tensor`, `simulate_float16`, `simulate_bfloat16`, `kahan_sum`, `welford_variance`, `variance_naive`, and `layer_norm`. The demos show float precision limits, catastrophic cancellation, overflow and underflow, stable softmax and log-sum-exp, stable cross-entropy and sigmoid, gradient checking, NaN and Inf propagation, gradient clipping, mixed precision and loss scaling, layer normalization, common ML numerical bugs, and a format comparison table.

**Bad:**

```python
exps = [math.exp(z) for z in logits]
probs = [e / sum(exps) for e in exps]
```

**Good:**

```python
max_logit = max(logits)
exps = [math.exp(z - max_logit) for z in logits]
total = sum(exps)
probs = [e / total for e in exps]
```

> [!question]- Think first: Why does `clip_by_norm` preserve the direction of the gradient while `clip_by_value` can change it, and why does that matter for training?
> **Solution:** `clip_by_norm` computes the total norm and scales every component by `max_norm / total_norm` when the norm is too large, which is a uniform positive scaling. Uniform scaling preserves direction. `clip_by_value` clamps each component independently, so a gradient like `[10, 1]` clamped at 15 becomes `[10, 1]` but `[10, 20]` becomes `[10, 15]`, changing the angle. Direction changes can make the update point somewhere other than downhill, which is why norm clipping is preferred for exploding gradients.

Direction preservation is a geometry question, which brings us back to the SVD and its conditioning.

> [!warning] Technical rigor note — condition number and the $A^T A$ shortcut
> Computing the SVD directly from $A$ and forming $A^T A$ for eigen-decomposition are not numerically equivalent: the condition number of $A^T A$ is the square of that of $A$, so small singular values of $A$ become much smaller eigenvalues and lose roughly half the available floating-point digits [1]. This is why `svd_from_scratch` operates on $A$, why `pseudoinverse_via_svd` thresholds singular values directly, and why production least-squares solvers use QR or SVD rather than normal equations.

## Build and experiment task

Extend the from-scratch autodiff engine with a new operation and verify it mathematically.

1. Open `phases/01-math-foundations/05-chain-rule-and-autodiff/code/autodiff.py` and run it once to see all demos pass:

   ```bash
   python3 phases/01-math-foundations/05-chain-rule-and-autodiff/code/autodiff.py
   ```

2. Add a `sigmoid(self)` method to `Value` that computes `1 / (1 + exp(-self.data))`, creates a new `Value`, and sets a `_backward` closure multiplying `out.grad` by `out.data * (1 - out.data)` (the derivative expressed from the output value).

3. Add a call to the existing `gradient_check` helper with an expression such as `lambda x: x.sigmoid()` at `x_val=0.5`. Confirm the autodiff and numerical gradients agree to better than `1e-5`.

4. Also test a shared-node expression like `lambda x: x * x + x * x` and confirm the gradient is nonzero and matches the numerical check.

5. Rerun `autodiff.py` and confirm existing assertions still pass and your new check prints `OK`.

**Verification criteria:** The script exits 0, all existing `PASSED` assertions still hold, your sigmoid gradient check reports a difference below `1e-5`, and the shared-node check proves that `+=` accumulation is working.

## Key takeaways

- A dense neural layer is a matrix-vector product; cosine similarity and projection are the geometry you reuse when comparing embeddings.
- Automatic differentiation is the chain rule over a DAG; every backward closure must accumulate gradients with `+=` because nodes can be reused.
- Bayes' theorem explains why base rates dominate rare-event diagnosis, and Naive Bayes applies the same update in log space with smoothing to avoid underflow.
- Cross-entropy equals average negative log-likelihood, KL is asymmetric, and perplexity is exponentiated cross-entropy.
- Gradient descent, momentum, and Adam differ in how they respond to curvature and noisy scales; learning rate and momentum sweeps make divergence and slow convergence visible.
- SVD decomposes a matrix into rotation, scaling, and rotation, enabling low-rank compression, PCA, pseudoinverse, and condition-number analysis.
- Numerical stability is not optional: subtract the max before softmax, prefer Welford and Kahan for accumulation, use log-softmax for loss, and clip gradients by norm.

## Chapter exam

Pass bar: answer at least 6 of 8 correctly before moving on. Revisit [[AI/01_Courses/AI_From_Scratch/00_Study_Plan|00_Study_Plan]] if you miss more than two.

### Question 1

In `autodiff.py`, what are the two things `Value.backward()` must do before it runs `_backward` closures, and why does order matter?

> [!success]- Show solution
> **Answer:** It must build a topological order of the graph reachable through `_prev` and seed `self.grad = 1.0` on the output node. It then calls `_backward` in reversed topological order so each node's gradient is complete before it propagates further back.
>
> **Why:** A node with multiple parents needs contributions from all of them before passing its accumulated gradient to its own children.

### Question 2

Which of these operations in `autodiff.py` creates a `Value` with two children: `x + y`, `x ** n`, `x.relu()`, or `x.log()`?

> [!success]- Show solution
> **Answer:** `x + y` passes `(self, other)` as the `children` tuple, so the output's `_prev` set contains both operands. The power, ReLU, and log operations create outputs with a single child.
>
> **Why:** Addition and multiplication are binary, so their backward closure must route gradients to two parents. Unary operations have one parent and one local derivative.

### Question 3

Using `bayes.py`'s `bayes(prior, likelihood, false_positive_rate)` formula, what happens to the posterior as the prior shrinks toward zero while sensitivity and false positive rate stay fixed?

> [!success]- Show solution
> **Answer:** As the prior shrinks, both the numerator and the evidence term shrink, but the false positive term is multiplied by `(1 - prior)`, which is near 1. The posterior approaches zero proportionally to the prior.
>
> **Why:** In a rare-event setting, almost all positive tests come from the much larger healthy population, so the base rate gates the posterior.

### Question 4

If a model's predicted probabilities assign probability 0 to the true class, what happens to `cross_entropy(true_probs, model_probs)` in `information_theory.py`, and what design change prevents it?

> [!success]- Show solution
> **Answer:** `cross_entropy` returns `float('inf')` when a term has `pi > 0` and `qi <= 0`, because `-log(0)` is infinite. To prevent it, keep probabilities nonzero through smoothing, clipping, or computing directly from logits with `log_softmax` instead of from probabilities.
>
> **Why:** A confident wrong prediction should carry a large penalty, but a literal infinity breaks gradient computation; stable softmax and log-softmax avoid ever materializing zero probability for finite logits.

### Question 5

In `optimizers.py`'s saddle-point demo with $f(x, y) = x^2 - y^2$, why can momentum and Adam escape from `[0.01, 0.01]` while plain gradient descent struggles?

> [!success]- Show solution
> **Answer:** The gradient is `[2x, -2y]`. At the saddle, the y direction is an unstable maximum, so tiny movement grows, but the x direction pushes toward zero. Momentum and Adam carry accumulated movement and adaptive scaling that amplify the unstable direction faster, allowing escape from the neighborhood.
>
> **Why:** A saddle point is not a local minimum; first-order signals are near zero at the origin, and stateful optimizers break the symmetry faster than raw gradient steps.

### Question 6

If `A` is a 100x80 matrix of rank 5, what do the top five singular values look like in `svd_from_scratch` compared with the rest, and why?

> [!success]- Show solution
> **Answer:** The first five singular values are large, and the remaining ones are essentially zero (within tolerance, causing the loop to `break` when `eigenvalue < 1e-10`). Rank equals the number of nonzero singular values.
>
> **Why:** SVD orders singular values by how much variance each rank-one component contributes, and a rank-5 matrix has only five nonzero components.

### Question 7

In `numerical.py`, why is `logsumexp_stable(values)` computed as `max(values) + log(sum(exp(v - max)))` rather than `log(sum(exp(v)))`?

> [!success]- Show solution
> **Answer:** Subtracting the maximum keeps every exponent non-positive, so `exp` never overflows, and the additive `max` term corrects the logarithm. The result is mathematically identical but numerically safe for large values like `[500, 501, 502]`.
>
> **Why:** Floating-point `exp` overflows for large positive arguments, and the max shift is the standard log-sum-exp stabilization.

### Question 8

A recommendation matrix has missing entries. How does `pseudoinverse_via_svd` handle singular values near zero, and why is that different from inverting every eigenvalue of `A^T A`?

> [!success]- Show solution
> **Answer:** `pseudoinverse_via_svd` builds `S_inv` where each singular value above `tol` becomes `1/s`, and values at or below `tol` become 0. It avoids the squared condition number of `A^T A`, where a small singular value of `A` becomes a much smaller eigenvalue and amplifies numerical error.
>
> **Why:** Direct SVD operates on `A` rather than `A^T A`, preserving roughly twice the numerical precision for ill-conditioned matrices.

## References

[1] Deisenroth, M. P., Faisal, A. A., & Ong, C. S. (2020). *Mathematics for Machine Learning.* Cambridge University Press, ISBN 978-1-108-45514-5. — Primary textbook companion covering linear algebra, analytic geometry, matrix decompositions, vector calculus, probability, and optimization.

[2] Boyd, S., & Vandenberghe, L. (2004). *Convex Optimization.* Cambridge University Press. — Reference for convexity, descent methods, stochastic gradients, and convergence analysis behind the optimization section.

[3] Pearson, K. (1901). *On Lines and Planes of Closest Fit to Systems of Points in Space.* Philosophical Magazine, 2(11), 559–572. — Origin of principal-component analysis, the statistical application of truncated SVD on centered data.

[4] Rumelhart, D. E., Hinton, G. E., & Williams, R. J. (1986). *Learning representations by back-propagating errors.* Nature, 323, 533–536. DOI: 10.1038/323533a0. — Foundational paper on backpropagation through computation graphs, the mechanism implemented in `autodiff.py`.

[5] Kingma, D. P., & Ba, J. (2014). *Adam: A Method for Stochastic Optimization.* arXiv:1412.6980. https://arxiv.org/abs/1412.6980 — Introduces the bias-corrected adaptive optimizer implemented in `optimizers.py`.

[6] Shannon, C. E. (1948). *A Mathematical Theory of Communication.* Bell System Technical Journal, 27(3), 379–423. DOI: 10.1002/j.1538-7305.1948.tb01338.x. — Defines entropy, cross-entropy, and the information-theoretic basis of cross-entropy loss.

---

**Next chapter:** Continue to [[AI/01_Courses/AI_From_Scratch/01_Foundations/03_Classical_ML_And_Evaluation|03 — Classical ML and evaluation]], where these linear-algebra, gradient, and probability tools become regression, classification, trees, SVMs, and evaluation systems.
