---
type: course
domain: AI
level: intermediate
status: consolidated
sources:
  - "Deisenroth, Faisal & Ong (2020), Mathematics for Machine Learning, Ch. 5 — Vector Calculus"
  - "Rumelhart, Hinton & Williams (1986), Learning representations by back-propagating errors"
  - "Kingma & Ba (2014), Adam: A Method for Stochastic Optimization"
  - "Loshchilov & Hutter (2017), Decoupled Weight Decay Regularization"
  - "Jacot, Gabriel & Hongler (2018), Neural Tangent Kernel"
related:
  - "[[AI/01_Courses/Math_For_ML/Math_For_ML|Mathematics for Machine Learning]]"
  - "[[AI/01_Courses/Math_For_ML/00_Study_Plan|00_Study_Plan]]"
  - "[[AI/01_Courses/Math_For_ML/01_Linear_Algebra_And_Geometry/03_Matrix_Decompositions_Eigen_SVD_And_Cholesky|03 — Matrix decompositions, eigen, SVD, and Cholesky]]"
  - "[[AI/01_Courses/Math_For_ML/02_Calculus_Probability_And_Optimization/02_Probability_Distributions_And_Change_Of_Variables|02 — Probability distributions and change of variables]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Mathematics_For_AI|Mathematics for AI]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Deep_Learning_And_Autograd|Deep learning and autograd]]"
tags:
  - ai
  - math
  - calculus
  - vector-calculus
  - jacobian
  - backpropagation
  - automatic-differentiation
  - course
created: 2026-12-24
updated: 2026-12-24
---

# 01 — Vector calculus, Jacobians, and backpropagation

> Up: [[AI/01_Courses/Math_For_ML/Math_For_ML|Mathematics for Machine Learning]] · Theme: [[AI/01_Courses/Math_For_ML/Math_For_ML|Theme 2 — Calculus, probability, and optimization]] · Prev: [[AI/01_Courses/Math_For_ML/01_Linear_Algebra_And_Geometry/03_Matrix_Decompositions_Eigen_SVD_And_Cholesky|03 — Matrix decompositions, eigen, SVD, and Cholesky]] · Next: [[AI/01_Courses/Math_For_ML/02_Calculus_Probability_And_Optimization/02_Probability_Distributions_And_Change_Of_Variables|02 — Probability distributions and change of variables]]

> [!abstract] Abstract
> Training any parametric model requires knowing how its scalar objective changes when a high-dimensional parameter vector moves. Vector calculus generalizes the ordinary derivative into gradients, Jacobian matrices, and Hessians, and the chain rule turns composition into a product of local Jacobians [1]. Reverse-mode automatic differentiation evaluates that product in the opposite direction of data flow, reusing intermediate derivatives so a deep network's full gradient costs roughly one additional forward pass regardless of parameter count, an idea formalized by Rumelhart, Hinton, and Williams as backpropagation [1][2]. This chapter derives univariate and multivariate differentiation, matrix derivatives, computational graphs, forward versus reverse mode, and Taylor-series linearization, and connects each object to modern optimizers and stability practice [3][4][5].

**In one sentence:** Vector calculus is the bookkeeping system that tells every parameter which way to move; backpropagation is simply the chain rule applied backward through a computation graph so all those directions are computed at once.

**If you remember only one thing:** A gradient has a shape dictated by its output and input, and reverse-mode automatic differentiation computes the gradient of one scalar output with respect to millions of inputs for the cost of a constant number of forward passes.

> [!info] New to vector calculus?
> Imagine tuning a thousand knobs on a soundboard to make one recording sound as close as possible to a master track. Each knob's derivative tells you which direction to turn it for a small improvement, and the gradient is the full list of those directions across all knobs. The Jacobian is the same idea when the mixer produces many output tracks at once: a grid saying how each output responds to each knob. Backpropagation is the engineer walking backward from the final master output through every effects rack, asking each rack for its local sensitivity only once and passing credit upstream, instead of re-tuning the entire chain for every single knob.

```mermaid
flowchart LR
  x["Input x"] --> f1["Layer 1: f1(x; theta 1)"]
  f1 --> f2["Layer 2: f2(f1; theta 2)"]
  f2 --> L["Scalar loss L"]
  L -. "Reverse pass: dL/dy" .-> f2
  f2 -. "dL/dtheta 2 and dL/df1" .-> f1
  f1 -. "dL/dtheta 1 and dL/dx" .-> x
  x -. "Forward cache reused" .-> f1
```

*Figure 1: Forward data flow and the reverse credit-assignment pass that defines backpropagation. Each layer computes its local Jacobian once and multiplies it by the incoming upstream gradient.*

## 1. Univariate differentiation, Taylor series, and linearization

The derivative of a function $f : \mathbb{R} \to \mathbb{R}$ at $x_0$ is the limit of the difference quotient,

$$
f'(x_0) = \lim_{h \to 0} \frac{f(x_0 + h) - f(x_0)}{h},
$$

where $f'$ denotes the derivative, $x_0$ is the expansion or evaluation point, and $h$ is a small displacement. Geometrically, the derivative is the slope of the tangent line to $f$ at $x_0$; algorithmically, it answers how much the output changes per unit change in the input. The standard rules for sums, products, quotients, and compositions follow directly: $(fg)' = f'g + fg'$, $(f/g)' = (f'g - fg')/g^2$, and the chain rule $[f(g(x))]' = f'(g(x))\,g'(x)$.

Taylor's theorem turns local derivatives into global approximation, and it is the mathematical backbone of every first- and second-order optimization method [1]. The degree-$n$ Taylor polynomial of a smooth $f$ at $x_0$ is

$$
T_n(x) = \sum_{k=0}^{n} \frac{f^{(k)}(x_0)}{k!}(x - x_0)^k,
$$

where $f^{(k)}(x_0)$ is the $k$-th derivative evaluated at $x_0$ and $k!$ is its factorial normalization. Truncating at $n=1$ gives the linear approximation $f(x) \approx f(x_0) + f'(x_0)(x - x_0)$, while $n=2$ adds curvature through $\tfrac{1}{2} f''(x_0)(x - x_0)^2$. For the polynomial $f(x) = x^4$ expanded at $x_0 = 1$, the derivatives are $1, 4, 12, 24, 24, 0, 0$ for orders $0$ through $6$, so

$$
T_6(x) = 1 + 4(x-1) + 6(x-1)^2 + 4(x-1)^3 + (x-1)^4 = x^4,
$$

which is exact because all higher derivatives vanish [1].

> [!note] Formal definition (Taylor series and analyticity)
> For a smooth function $f \in C^{\infty}$, the Taylor series at $x_0$ is $T_{\infty}(x) = \sum_{k=0}^{\infty} \frac{f^{(k)}(x_0)}{k!}(x-x_0)^k$. If $f(x) = T_{\infty}(x)$ on a neighborhood, $f$ is called analytic. For $x_0 = 0$ the expansion is called the Maclaurin series.

## 2. Partial derivatives, gradients, Jacobians, and Hessians

For $f : \mathbb{R}^n \to \mathbb{R}$, the partial derivative with respect to $x_i$ differentiates along one coordinate axis while holding the remaining coordinates fixed. Stacking all partials gives the gradient,

$$
\nabla_{\mathbf{x}} f(\mathbf{x}) = \left[ \frac{\partial f}{\partial x_1}, \dots, \frac{\partial f}{\partial x_n} \right]^{\top} \in \mathbb{R}^n,
$$

where $\mathbf{x} \in \mathbb{R}^n$ is the input vector and each entry measures the local sensitivity along one coordinate. The gradient points in the direction of steepest increase, so $-\nabla f$ is the steepest descent direction used throughout Chapter 7 and every gradient-based training loop.

When the output is itself a vector, $\mathbf{f} : \mathbb{R}^n \to \mathbb{R}^m$, the derivative becomes the $m \times n$ Jacobian matrix,

$$
\mathbf{J} = \frac{\partial \mathbf{f}}{\partial \mathbf{x}} = \begin{bmatrix} \dfrac{\partial f_1}{\partial x_1} & \cdots & \dfrac{\partial f_1}{\partial x_n} \\ \vdots & \ddots & \vdots \\ \dfrac{\partial f_m}{\partial x_1} & \cdots & \dfrac{\partial f_m}{\partial x_n} \end{bmatrix} \in \mathbb{R}^{m \times n},
$$

where row $i$ is the gradient of output $f_i$ and column $j$ is the response of all outputs to input $x_j$ [1]. This orientation, called numerator layout, is the convention of Deisenroth, Faisal, and Ong: row $i$ belongs to output $i$, and gradients of scalar functions are written as row vectors when composed with Jacobians.

For a scalar function of a vector, differentiating twice yields the Hessian matrix,

$$
\nabla^2_{\mathbf{x}} f(\mathbf{x}) = \begin{bmatrix} \dfrac{\partial^2 f}{\partial x_1^2} & \cdots & \dfrac{\partial^2 f}{\partial x_1 \partial x_n} \\ \vdots & \ddots & \vdots \\ \dfrac{\partial^2 f}{\partial x_n \partial x_1} & \cdots & \dfrac{\partial^2 f}{\partial x_n^2} \end{bmatrix} \in \mathbb{R}^{n \times n},
$$

which is symmetric whenever the mixed partials commute, and whose eigenvalues describe local curvature along each eigen-direction [1].

*Table 1: Derivative objects, their shapes, and their role in learning.*

| Object | Mapping | Shape | Notation | Primary use |
|---|---|---|---|---|
| Derivative | $\mathbb{R} \to \mathbb{R}$ | scalar | $f'(x)$ | Slopes, univariate Taylor expansion |
| Gradient | $\mathbb{R}^n \to \mathbb{R}$ | $n \times 1$ | $\nabla_{\mathbf{x}} f$ | First-order parameter updates |
| Jacobian | $\mathbb{R}^n \to \mathbb{R}^m$ | $m \times n$ | $\partial \mathbf{f}/\partial \mathbf{x}$ | Layer mappings, change of variables, chain rule |
| Hessian | $\mathbb{R}^n \to \mathbb{R}$ (second order) | $n \times n$ | $\nabla^2_{\mathbf{x}} f$ | Curvature, Newton steps, convexity tests |

**Worked example.** Let $\mathbf{f}(x_1, x_2) = [x_1^2 x_2,\; \sin x_1]^{\top}$. Then the Jacobian is

$$
\frac{\partial \mathbf{f}}{\partial \mathbf{x}} = \begin{bmatrix} 2 x_1 x_2 & x_1^2 \\ \cos x_1 & 0 \end{bmatrix},
$$

which has shape $2 \times 2$ because the map sends two inputs to two outputs. Evaluating at $(1, 3)$ gives $\begin{bmatrix} 6 & 1 \\ \cos 1 & 0 \end{bmatrix}$; each row answers how one output changes under small perturbations of both inputs.

> [!question]- Think first: A function maps three inputs to two outputs. What are the shapes of its gradient if it is scalar-valued versus its Jacobian if it is vector-valued, and why does the convention matter?
> **Solution:** A scalar function on three inputs has a $3$-vector gradient (written as a row or column depending on layout). A vector-valued function from three inputs to two outputs has a $2 \times 3$ Jacobian. The convention matters because the chain rule is matrix multiplication: mismatched row/column conventions silently transpose factors and produce wrong parameter shapes, especially when tensors are involved [1].

## 3. Matrix derivatives and the multivariate chain rule

Many losses depend directly on matrices, such as weight matrices $\mathbf{A} \in \mathbb{R}^{m \times n}$, and the most common identities follow from the quadratic form and linear form rules [1]:

$$
\frac{\partial}{\partial \mathbf{x}} (\mathbf{A}\mathbf{x}) = \mathbf{A}, \qquad \frac{\partial}{\partial \mathbf{x}} \left(\mathbf{x}^{\top} \mathbf{A} \mathbf{x}\right) = \mathbf{x}^{\top}(\mathbf{A} + \mathbf{A}^{\top}), \qquad \frac{\partial}{\partial \mathbf{A}} \operatorname{tr}(\mathbf{A}\mathbf{B}) = \mathbf{B}^{\top},
$$

where $\mathbf{x}$ is a vector, $\mathbf{A}$ and $\mathbf{B}$ are compatible matrices, and $\operatorname{tr}(\cdot)$ is the trace. The quadratic-form derivative is the workhorse behind the normal equations of linear regression and the gradient of a Gaussian log-likelihood. For a symmetric $\mathbf{A}$ it simplifies to $2\mathbf{x}^{\top}\mathbf{A}$, and for scalar losses differentiated with respect to matrix parameters, trace identities convert matrix calculus into ordinary vector algebra.

The multivariate chain rule is the central rule of this chapter. If $\mathbf{g} : \mathbb{R}^n \to \mathbb{R}^m$ and $\mathbf{f} : \mathbb{R}^m \to \mathbb{R}^k$, then

$$
\frac{\partial \mathbf{f}}{\partial \mathbf{x}} = \frac{\partial \mathbf{f}}{\partial \mathbf{g}} \frac{\partial \mathbf{g}}{\partial \mathbf{x}} \in \mathbb{R}^{k \times n},
$$

where the Jacobian of the composition is the product of the two Jacobians, with inner dimensions $m$ canceling. For a scalar objective $L(\mathbf{g}(\mathbf{x}))$, the row vector gradient is

$$
\frac{\partial L}{\partial \mathbf{x}} = \frac{\partial L}{\partial \mathbf{g}} \frac{\partial \mathbf{g}}{\partial \mathbf{x}},
$$

so a change of coordinates, a reparameterization in a generative model, or a stacked neural layer all propagate derivatives by the same matrix-multiplication mechanism.

**Bad:**

```text
Multiply a (2, 3) Jacobian on the right by a (2, 3) Jacobian because both have
the right values, then debug exploding parameter shapes in the optimizer.
```

**Good:**

```text
Check the inner dimensions first: (k, m) @ (m, n) -> (k, n). Verify every
hand-derived Jacobian against finite differences before training.
```

> [!warning] Technical rigor note
> Deisenroth, Faisal, and Ong use numerator layout, treating the gradient of a scalar as a row vector when writing Jacobians. PyTorch and JAX return gradients in denominator layout, where the gradient with respect to $\mathbf{x}$ has the same shape as $\mathbf{x}$. The results are transposes of one another for vectors and get more subtle for tensors; never mix a hand-derived formula with a framework without checking a small finite-difference test. Also note that the directional derivative along a unit vector $\mathbf{u}$ is $\nabla f^{\top}\mathbf{u}$, not $\lVert \nabla f \rVert$, unless $\mathbf{u} = \nabla f / \lVert \nabla f \rVert$.

## 4. Backpropagation and reverse-mode automatic differentiation

A deep feedforward network is a composition of $K$ parameterized layers [1],

$$
\mathbf{f}^0 = \mathbf{x}, \qquad \mathbf{f}^i = \sigma_i\left(\mathbf{A}_{i-1}\mathbf{f}^{i-1} + \mathbf{b}_{i-1}\right), \quad i = 1, \dots, K,
$$

where $\mathbf{x}$ is the input, $\mathbf{A}_{i-1}$ and $\mathbf{b}_{i-1}$ are the weight matrix and bias of layer $i$, and $\sigma_i$ is a component-wise activation such as ReLU, sigmoid, or tanh. With a scalar loss $L(\theta) = \lVert \mathbf{y} - \mathbf{f}^K \rVert^2$ and parameters $\theta = \{\mathbf{A}_0, \mathbf{b}_0, \dots, \mathbf{A}_{K-1}, \mathbf{b}_{K-1}\}$, the chain rule gives

$$
\frac{\partial L}{\partial \theta_i} = \frac{\partial L}{\partial \mathbf{f}^{K}} \frac{\partial \mathbf{f}^{K}}{\partial \mathbf{f}^{K-1}} \cdots \frac{\partial \mathbf{f}^{i+1}}{\partial \mathbf{f}^{i}} \frac{\partial \mathbf{f}^{i}}{\partial \theta_i}.
$$

Every factor is a local Jacobian. Computing each parameter gradient from scratch would repeat the long prefix of the product $K-i$ times; backpropagation instead computes the suffix from the output backward once, reuses it for every earlier layer, and combines it with each layer's local parameter Jacobian [1][2]. This is why training a network with $P$ parameters costs a small constant multiple of the forward pass rather than $O(P)$ forward passes.

Automatic differentiation (AD) is the general technique behind this reuse. It evaluates exact derivatives up to machine precision by applying the chain rule to elementary operations recorded in a computation graph; it differs from symbolic differentiation, which manipulates expressions and can blow up in size, and from finite differences, which approximate and suffer cancellation. Given the composition $y = f(b(a(x)))$, associativity of matrix multiplication yields two orders [1]:

$$
\frac{\mathrm{d}y}{\mathrm{d}x} = \left(\frac{\mathrm{d}y}{\mathrm{d}b}\frac{\mathrm{d}b}{\mathrm{d}a}\right)\frac{\mathrm{d}a}{\mathrm{d}x} \quad \text{(reverse mode)}, \qquad \frac{\mathrm{d}y}{\mathrm{d}x} = \frac{\mathrm{d}y}{\mathrm{d}b}\left(\frac{\mathrm{d}b}{\mathrm{d}a}\frac{\mathrm{d}a}{\mathrm{d}x}\right) \quad \text{(forward mode)}.
$$

*Table 2: Forward-mode versus reverse-mode automatic differentiation.*

| Property | Forward mode | Reverse mode (backpropagation) |
|---|---|---|
| Propagation order | Data flow, input to output | Reverse data flow, output to input |
| Natural cost regime | Few inputs, many outputs | One scalar loss, many parameters |
| Cost scaling | $O(n)$ for $n$ inputs | $O(m)$ for $m$ outputs |
| Typical ML use | Jacobian-vector products, sensitivities | Neural network training gradients |
| Memory trade-off | Low memory per pass | Stores activations for the backward pass |

A minimal reverse-mode engine makes the mechanism concrete. Each operation returns a value and stores a local derivative; backpropagation starts with $\bar{L} = 1$, visits operations in reverse order, and accumulates each node's contribution with addition so branching graphs are handled correctly. The finite-difference check compares the analytic gradient with $\left[f(x+h) - f(x-h)\right] / (2h)$ for small $h$, and the relative error should fall below about $10^{-6}$ [1].

```python
import numpy as np

class Node:
    """Scalar reverse-mode autodiff node."""
    def __init__(self, value, parents=(), local_grads=()):
        self.value = float(value)
        self.grad = 0.0
        self.parents = parents
        self.local_grads = local_grads  # d(self)/d(parent) evaluated at forward time
        self._backward = lambda: None

def _op(value, parents, grads, backward):
    node = Node(value, parents, grads)
    def run():
        for parent, g in zip(parents, grads):
            parent.grad += node.grad * g
    node._backward = run
    return node

def add(a, b):
    return _op(a.value + b.value, (a, b), (1.0, 1.0), None)

def mul(a, b):
    return _op(a.value * b.value, (a, b), (b.value, a.value), None)

def tanh(a):
    out = np.tanh(a.value)
    return _op(out, (a,), (1.0 - out ** 2,), None)

def backward(root):
    topo, seen = [], set()
    def build(node):
        if id(node) not in seen:
            seen.add(id(node))
            for p in node.parents:
                build(p)
            topo.append(node)
    build(root)
    root.grad = 1.0
    for node in reversed(topo):
        node._backward()

# Forward: L = tanh(x1*w1 + x2*w2 + b)^2
x1, x2 = Node(0.7), Node(-1.3)
w1, w2, b = Node(1.1), Node(-0.4), Node(0.2)
z = add(add(mul(x1, w1), mul(x2, w2)), b)
h = tanh(z)
L = mul(h, h)
backward(L)

assert np.isclose(L.value, np.tanh(0.7 * 1.1 - 1.3 * -0.4 + 0.2) ** 2)

# Analytic gradient of L = tanh(z)^2 w.r.t. w1, w2, b
z_val = z.value
h_val = np.tanh(z_val)
dL_dz = 2 * h_val * (1 - h_val ** 2)
expected = [dL_dz * x1.value, dL_dz * x2.value, dL_dz]
got = [w1.grad, w2.grad, b.grad]
print("analytic :", np.round(got, 6))       # analytic : [ 0.232702 -0.432161  0.332431]
print("expected :", np.round(expected, 6))   # expected : [ 0.232702 -0.432161  0.332431]

# Central finite-difference gradient check for w1
eps = 1e-6
plus = np.tanh(0.7 * (1.1 + eps) - 1.3 * -0.4 + 0.2) ** 2
minus = np.tanh(0.7 * (1.1 - eps) - 1.3 * -0.4 + 0.2) ** 2
print("numeric  :", round((plus - minus) / (2 * eps), 6))  # numeric  : 0.232702
```

```mermaid
flowchart LR
  x1["x1 = 0.7"] --> m1["mul(x1, w1)"]
  w1["w1 = 1.1"] --> m1
  x2["x2 = -1.3"] --> m2["mul(x2, w2)"]
  w2["w2 = -0.4"] --> m2
  m1 --> s1["add"]
  m2 --> s1
  b["b = 0.2"] --> s2["add -> z"]
  s1 --> s2
  s2 --> t["tanh"]
  t --> sq["square -> L"]
  sq -. "grad = 1" .-> t
  t -. "2 tanh(z)(1 - tanh^2 z)" .-> s2
  s2 -. "chain rule product" .-> w1
  s2 -. "chain rule product" .-> w2
  s2 -. "chain rule product" .-> b
```

*Figure 2: Computation graph for the NumPy backpropagation example, showing how upstream gradients flow from the loss back to each parameter through local derivatives.*

> [!question]- Think first: A network has one scalar loss and ten million parameters. Roughly how many forward passes' worth of compute does one reverse-mode gradient require, and what happens to memory as depth grows?
> **Solution:** One backward pass costs a small constant multiple (typically around two to three times) of a forward pass regardless of the parameter count, because all ten million partials reuse the same upstream gradients. Memory grows with depth and batch size because intermediate activations must be stored until the backward sweep consumes them; activation checkpointing trades extra compute for lower memory. Forward mode would require one pass per parameter and is hopeless at this scale.

## 5. Second-order structure, linearization, and curvature

The multivariate second-order Taylor expansion of $f : \mathbb{R}^n \to \mathbb{R}$ around $\mathbf{x}_0$ is

$$
f(\mathbf{x}) \approx f(\mathbf{x}_0) + \nabla f(\mathbf{x}_0)^{\top}(\mathbf{x} - \mathbf{x}_0) + \frac{1}{2}(\mathbf{x} - \mathbf{x}_0)^{\top} \nabla^2 f(\mathbf{x}_0) (\mathbf{x} - \mathbf{x}_0),
$$

where the first term is the value, the second is the tangent-plane correction, and the third is the quadratic curvature correction. Minimizing this quadratic model gives a Newton step $\Delta \mathbf{x} = -\left[\nabla^2 f(\mathbf{x}_0)\right]^{-1} \nabla f(\mathbf{x}_0)$, which converges quadratically near a well-conditioned minimum but costs $O(n^3)$ to invert and requires positive curvature to be a descent direction. Quasi-Newton methods, Gauss-Newton, and natural-gradient methods all approximate or regularize this Hessian to trade exact curvature for tractability.

Linearization is also a conceptual tool. Collecting a first-order Taylor expansion of every layer is exactly the local Jacobian used by backpropagation, and the linearized behavior of a wide neural network around initialization has been analyzed through the neural tangent kernel [5], which explains why very wide networks can behave like kernel methods during early training. In practice, the curvature's condition number determines how badly gradient descent zigzags: an ill-conditioned valley with largest-to-smallest Hessian eigenvalue ratio $\kappa$ requires roughly $\kappa \log(1/\epsilon)$ steps for first-order methods to reach error $\epsilon$.

> [!warning] Technical rigor note
> MML's presentation of automatic differentiation is a clean introduction, not an implementation guide. Real frameworks handle non-scalar Jacobians with vector-Jacobian products, fuse kernels, support higher-order derivatives, and guard against NaN gradients from non-differentiable points such as ReLU at zero and $\sqrt{0}$ in naive formulas. Also, adaptive optimizers such as Adam [3] and decoupled weight decay in AdamW [4] do not follow the plain gradient descent step analyzed by Taylor expansions; their moment estimates rescale coordinates, and decoupled weight decay is not equivalent to L2 regularization under adaptive step sizes. Finally, gradient checking with finite differences must be done in double precision; in float32, $h \approx 10^{-4}$ is the practical floor before round-off dominates.

```python
import numpy as np

# Gradient descent versus Newton on an ill-conditioned quadratic
Q = np.diag([1.0, 100.0])
c = np.array([1.0, -2.0])
f = lambda x: 0.5 * x @ Q @ x + c @ x

x_gd = np.zeros(2)
x_newton = np.zeros(2)

for _ in range(200):
    x_gd = x_gd - 0.01 * (Q @ x_gd + c)
    x_newton = x_newton - np.linalg.solve(Q, Q @ x_newton + c)

x_star = np.linalg.solve(Q, -c)
print("optimum      :", x_star)                       # optimum      : [-1.   0.02]
print("after 200 GD :", np.round(x_gd, 4))             # after 200 GD : [-0.866  0.02 ]
print("after 1 Newton:", x_newton)                     # after 1 Newton: [-1.   0.02]

# One Newton step solves a quadratic exactly; GD zigzags along ill-conditioned axes.
# Condition number kappa = 100: the steep coordinate is solved in one step
# (lr = 1/100 is the stability limit), while the flat coordinate creeps slowly.
print("condition number:", np.linalg.cond(Q))          # condition number: 100.0
```

The condition-number experiment shows the geometric effect of curvature; connect it to the second-order Taylor model.

> [!question]- Think first: Why does the Hessian appear in the second-order Taylor expansion, and what does a negative Hessian eigenvalue tell you about the point?
> **Solution:** The Hessian is the matrix of second partial derivatives, so the quadratic form $(\mathbf{x}-\mathbf{x}_0)^{\top}\nabla^2 f(\mathbf{x}_0)(\mathbf{x}-\mathbf{x}_0)$ captures how the slope changes along each direction. A negative eigenvalue means the quadratic model curves downward along that eigen-direction, so the point is a saddle or local maximum rather than a local minimum; gradient descent can still be slowed severely by tiny positive eigenvalues or saddle plateaus.

## Key takeaways

- A derivative is a limit, a gradient is the vector of first partials, a Jacobian is the matrix of output-by-input first partials, and a Hessian is the matrix of second partials.
- Taylor series turn local derivatives into local polynomial models; first-order truncation yields gradient descent linearization, second-order truncation yields Newton-like curvature corrections.
- The multivariate chain rule multiplies Jacobians, and its associativity is the entire reason forward and reverse modes of automatic differentiation exist.
- Backpropagation is reverse-mode AD on a computation graph: it computes the gradient of one scalar loss with respect to all parameters in a constant multiple of the forward pass cost.
- Forward mode suits few inputs and many outputs; reverse mode suits many parameters and one scalar loss, which is the neural-network training regime.
- Numerical gradient checking with central differences is the standard sanity test; layout conventions (numerator versus denominator) are the most common source of shape bugs.
- Second-order curvature explains ill-conditioning and the value of preconditioning, quasi-Newton methods, and momentum; adaptive optimizers modify this picture but do not escape it.

## Chapter exam

Pass bar: solve at least 6 of 7 questions with notes and AI closed, and record your score in [[AI/01_Courses/Math_For_ML/00_Study_Plan|00_Study_Plan]].

### Question 1

Compute the Jacobian of $\mathbf{f}(x_1, x_2) = [x_1 x_2^2,\; e^{x_1} + x_2]^{\top}$ and evaluate it at $(0, 2)$. What are its dimensions and what does each row mean?

> [!success]- Show solution
> **Answer:** The Jacobian is $\begin{bmatrix} x_2^2 & 2x_1x_2 \\ e^{x_1} & 1 \end{bmatrix}$, which at $(0,2)$ equals $\begin{bmatrix} 4 & 0 \\ 1 & 1 \end{bmatrix}$. It is $2 \times 2$: row 1 gives the sensitivity of output $f_1$ to $(x_1, x_2)$, row 2 gives the sensitivity of $f_2$.
>
> **Why:** Outputs index rows and inputs index columns in numerator layout; evaluating each partial gives the local linear map around that point.

### Question 2

Why is a reverse-mode gradient pass for a network with one scalar loss and $10^7$ parameters affordable, while forward mode for the same gradient is not?

> [!success]- Show solution
> **Answer:** Reverse mode seeds $\partial L/\partial L = 1$ and propagates one upstream gradient backward through the graph, reusing it at every node, so the cost scales with the number of graph operations, not the number of parameters. Forward mode propagates one tangent per input; to build the full gradient with respect to $10^7$ parameters it would need $10^7$ forward passes (or one pass per parameter direction).
>
> **Why:** Reverse mode complexity is proportional to the number of outputs; forward mode complexity is proportional to the number of inputs, and the network has one output and very many parameters.

### Question 3

A colleague implements a custom backward pass for a shared weight $W$ used in two branches of a model. They overwrite `W.grad` in each branch's backward function instead of adding to it. What happens during training and how would you detect it?

> [!success]- Show solution
> **Answer:** The second branch overwrites the first branch's contribution, so the gradient is wrong whenever both branches are active. Training loss may still decrease slowly or fit partially, making the bug easy to miss. Detect it by comparing the analytic gradient against central finite differences on a tiny input, or by checking that gradients change when one branch's output is scaled to zero.
>
> **Why:** Gradients from multiple paths to the same node must accumulate by the multivariable chain rule; overwriting drops one path's contribution.

### Question 4

For the computation $y = \sin(u)$, $u = a b$, with $a = 2$, $b = 3$, compute $\mathrm{d}y/\mathrm{d}a$ by hand via the chain rule and explain which intermediate values reverse-mode AD stores.

> [!success]- Show solution
> **Answer:** $\mathrm{d}y/\mathrm{d}a = \cos(u) \cdot b = \cos(6) \cdot 3 \approx 2.8805$. Reverse-mode AD stores $u = 6$, $\cos(u)$ or $\sin(u)$ as needed from the forward pass, and then propagates $\mathrm{d}y/\mathrm{d}u = \cos(6)$ backward, multiplying by $\mathrm{d}u/\mathrm{d}a = b$ and $\mathrm{d}u/\mathrm{d}b = a$.
>
> **Why:** Each elementary operation saves its output or local derivative during the forward pass so the backward pass avoids recomputation, which is the memory-compute trade-off of backpropagation.

### Question 5

Suppose the Hessian of a 100-dimensional loss at a point has one eigenvalue equal to $-10$, one equal to $0.001$, and the remaining 98 eigenvalues equal to $1$. Classify the point and explain why plain gradient descent with a fixed learning rate struggles.

> [!success]- Show solution
> **Answer:** The point is a saddle point, not a local minimum, because a negative curvature direction exists. Gradient descent can escape it along the negative direction, but the condition number $1/0.001 = 1000$ creates an extremely flat direction along which progress is very slow, while a large enough learning rate to speed that direction risks overshooting the steep directions. Second-order information or adaptive preconditioning addresses both issues.
>
> **Why:** The Hessian eigenvalues determine local curvature; descent methods are sensitive to the ratio of largest to smallest eigenvalue and can stall near saddles.

### Question 6

In the scalar autodiff engine, why does `backward` first build a topological order of the graph and then iterate in reverse, rather than calling each node's `_backward` immediately during recursive traversal?

> [!success]- Show solution
> **Answer:** A node may be reachable through multiple paths, and its total gradient is the sum of contributions from all parents. A reverse topological order guarantees every parent (consumer) has already accumulated its gradient before the node propagates its own contribution to children, and a visited set prevents visiting shared nodes twice.
>
> **Why:** Reverse-mode AD requires children-by-dependency order (parents after all consumers), which is exactly reverse topological order on a DAG.

### Question 7

A model's training loss is lower after switching from plain SGD to AdamW with decoupled weight decay, but validation loss degrades. Give two distinct optimization reasons to investigate before blaming the data.

> [!success]- Show solution
> **Answer:** First, the learning rate may be too high for Adam's per-coordinate rescaling, causing noisy steps and poor generalization; second, the decoupled weight decay coefficient may be too weak or too strong relative to the new effective step sizes, so the regularization strength changed unintentionally. A third check is that the change in optimizer changed the effective epoch budget (number of steps and momentum warmup), which can mimic overfitting.
>
> **Why:** Adam rescales each coordinate by running moment estimates and AdamW decouples weight decay from the adaptive denominator [3][4]; both alter the effective learning rate and the regularization trade-off, so hyperparameters tuned for SGD do not transfer unchanged.

## References

[1] **Marc Peter Deisenroth, A. Aldo Faisal, Cheng Soon Ong (2020).** *Mathematics for Machine Learning.* Cambridge University Press, ISBN 978-1-108-45514-5. https://mml-book.com — Primary textbook, Chapter 5 (*Vector Calculus*), covering Taylor expansions, gradients, Jacobians, matrix calculus, backpropagation, automatic differentiation, and linearization.
[2] **David E. Rumelhart, Geoffrey E. Hinton, Ronald J. Williams (1986).** *Learning representations by back-propagating errors.* Nature, 323, 533–536. DOI: 10.1038/323533a0. https://doi.org/10.1038/323533a0 — The landmark paper that popularized backpropagation for learning internal representations in layered networks.
[3] **Diederik P. Kingma, Jimmy Ba (2014).** *Adam: A Method for Stochastic Optimization.* arXiv:1412.6980. https://arxiv.org/abs/1412.6980 — Introduces Adam's adaptive first- and second-moment gradient rescaling widely used for deep network training.
[4] **Ilya Loshchilov, Frank Hutter (2017).** *Decoupled Weight Decay Regularization.* arXiv:1711.05101. https://arxiv.org/abs/1711.05101 — Shows why L2 regularization and weight decay differ under adaptive optimizers and proposes AdamW with decoupled decay.
[5] **Arthur Jacot, Franck Gabriel, Clément Hongler (2018).** *Neural Tangent Kernel: Convergence and Generalization in Neural Networks.* arXiv:1806.07572. https://arxiv.org/abs/1806.07572 — Analyzes infinite-width networks via first-order linearization/Taylor expansion around initialization, linking curvature to kernel behavior.

**Next chapter:** Continue to [[AI/01_Courses/Math_For_ML/02_Calculus_Probability_And_Optimization/02_Probability_Distributions_And_Change_Of_Variables|02 — Probability distributions and change of variables]], where these same Jacobian determinants govern how densities transform under normalizing flows.
