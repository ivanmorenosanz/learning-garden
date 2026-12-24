---
type: course
domain: AI
level: intermediate
status: consolidated
sources:
  - "Deisenroth, Faisal & Ong (2020), Mathematics for Machine Learning, Ch. 7 — Continuous Optimization"
  - "Boyd & Vandenberghe (2004), Convex Optimization"
  - "Kingma & Ba (2014), Adam: A Method for Stochastic Optimization"
  - "Loshchilov & Hutter (2017), Decoupled Weight Decay Regularization"
related:
  - "[[AI/01_Courses/Math_For_ML/Math_For_ML|Mathematics for Machine Learning]]"
  - "[[AI/01_Courses/Math_For_ML/00_Study_Plan|00_Study_Plan]]"
  - "[[AI/01_Courses/Math_For_ML/02_Calculus_Probability_And_Optimization/02_Probability_Distributions_And_Change_Of_Variables|02 — Probability distributions and change of variables]]"
  - "[[AI/01_Courses/Math_For_ML/03_Central_ML_Problems/01_Models_Data_And_Linear_Regression|01 — Models, data, and linear regression]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Mathematics_For_AI|Mathematics for AI]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Deep_Learning_And_Autograd|Deep learning and autograd]]"
tags:
  - ai
  - math
  - optimization
  - gradient-descent
  - lagrangian
  - kkt
  - convexity
  - course
created: 2026-12-24
updated: 2026-12-24
---

# 03 — Continuous optimization, Lagrange multipliers, and convexity

> Up: [[AI/01_Courses/Math_For_ML/Math_For_ML|Mathematics for Machine Learning]] · Theme: [[AI/01_Courses/Math_For_ML/Math_For_ML|Theme 2 — Calculus, probability, and optimization]] · Prev: [[AI/01_Courses/Math_For_ML/02_Calculus_Probability_And_Optimization/02_Probability_Distributions_And_Change_Of_Variables|02 — Probability distributions and change of variables]] · Next: [[AI/01_Courses/Math_For_ML/03_Central_ML_Problems/01_Models_Data_And_Linear_Regression|01 — Models, data, and linear regression]]

> [!abstract] Abstract
> Learning is almost always an optimization problem: choose parameters that minimize an empirical or regularized objective. This chapter develops gradient descent, step-size selection, momentum, and stochastic gradient descent for unconstrained problems, then introduces Lagrange multipliers, Lagrangian duality, and the Karush–Kuhn–Tucker conditions for constrained problems [1][2]. Convex sets and convex functions, captured by first- and second-order conditions and Jensen's inequality, identify the cases where local optimality implies global optimality and where strong duality holds [1][2]. Linear and quadratic programs connect these ideas to support vector machines and regularized regression, while adaptive optimizers connect gradient theory to practical deep learning [3][4].

**In one sentence:** Optimization turns a loss surface into a trajectory: first-order methods follow gradients, constrained methods trade off objective against active constraints, and convexity is the condition that makes a local win a global guarantee.

**If you remember only one thing:** At a constrained optimum, the gradient of the objective is a nonnegative combination of the gradients of the active constraints, and the Lagrange multipliers are exactly the prices you pay for tightening those constraints.

> [!info] New to optimization?
> Picture navigating a mountain range to reach the lowest valley. Gradient descent says "walk downhill along the steepest slope in small steps"; the learning rate is step length, and momentum is the carrying speed of a heavy ball that rolls through small bumps instead of zigzagging. If a cliff boundary or a fence restricts where you can walk, the best point is where the downhill direction pushes straight into the fence; Lagrange multipliers measure how much the altitude would drop if you were allowed to move the fence slightly. Convexity is the promise that the terrain is a single smooth bowl, so any valley you find is the bottom of the whole world.

```mermaid
flowchart TD
  U["Unconstrained: min f(x)"] --> GD["Gradient descent: x <- x - gamma grad f"]
  GD --> S["Step size, momentum, SGD, Adam"]
  U --> C["Constrained: min f(x) s.t. g_i(x) <= 0"]
  C --> L["Lagrangian: L(x, lambda) = f(x) + sum lambda_i g_i(x)"]
  L --> D["Dual: max_{lambda >= 0} min_x L(x, lambda)"]
  D --> K["KKT conditions and strong duality"]
  K --> CV["Convex f and convex feasible set"]
  CV --> P["LP and QP: guaranteed global optimum"]
  P --> ML["Regression, SVMs, resource allocation"]
```

*Figure 1: The optimization landscape of this chapter: unconstrained methods on top, constrained duality and KKT on the left, and the convex special cases that guarantee global optimality at the bottom.*

## 1. Unconstrained optimization, gradient descent, and momentum

For a differentiable objective $f : \mathbb{R}^D \to \mathbb{R}$, a local minimum $\mathbf{x}^*$ satisfies the first-order stationarity condition $\nabla f(\mathbf{x}^*) = \mathbf{0}$; a point where the gradient vanishes can also be a local maximum or a saddle point, so first-order conditions are necessary but not sufficient [1]. Gradient descent starts from an initial guess $\mathbf{x}_0$ and repeatedly moves opposite the gradient:

$$
\mathbf{x}_{t+1} = \mathbf{x}_t - \gamma \nabla f(\mathbf{x}_t),
$$

where $\gamma > 0$ is the step-size (learning rate) and $t$ indexes iterations. Because $-\nabla f(\mathbf{x}_t)$ points in the steepest local descent direction, sufficiently small steps decrease the objective, but the step size controls everything: too small and progress stalls, too large and iterates overshoot, oscillate, or diverge.

The condition number $\kappa = \sigma_{\max}/\sigma_{\min}$ of the Hessian (or of the matrix $\mathbf{A}$ in a least-squares problem) measures how elongated the loss valley is. On an ill-conditioned quadratic, gradient descent zigzags across the steep direction while creeping along the flat direction, and the stability limit for a quadratic with largest curvature $L$ is $\gamma < 2/L$ [1]. Momentum damps that oscillation by maintaining a moving average of past updates [1]:

$$
\mathbf{x}_{t+1} = \mathbf{x}_t - \gamma \nabla f(\mathbf{x}_t) + \alpha \Delta \mathbf{x}_t, \qquad \Delta \mathbf{x}_t = \mathbf{x}_t - \mathbf{x}_{t-1},
$$

where $\alpha \in [0, 1)$ is the momentum coefficient. The momentum term accumulates velocity in consistent directions and cancels alternating signs, which is why it accelerates progress along long, narrow valleys.

When the objective is a sum over data points, $L(\boldsymbol{\theta}) = \sum_{n=1}^{N} L_n(\boldsymbol{\theta})$, stochastic gradient descent (SGD) replaces the full gradient with a gradient of a small minibatch $\mathcal{B}$:

$$
\boldsymbol{\theta}_{t+1} = \boldsymbol{\theta}_t - \gamma_t \frac{1}{|\mathcal{B}|}\sum_{n \in \mathcal{B}} \nabla_{\boldsymbol{\theta}} L_n(\boldsymbol{\theta}_t).
$$

The minibatch gradient is an unbiased noisy estimate of the full gradient, and decaying step sizes plus noise allow SGD to escape shallow local minima and saddles while scaling to massive datasets. Adaptive methods such as Adam [3] rescale each coordinate by running estimates of first and second moments, while AdamW changes the regularization geometry by decoupling weight decay from the adaptive denominator [4].

*Table 1: First-order optimization variants and what each fixes.*

| Method | Update core | Main benefit | Main failure mode |
|---|---|---|---|
| Batch gradient descent | $-\gamma \nabla f$ | Exact descent direction | Slow on large data, zigzags on ill-conditioned problems |
| Momentum | Adds $\alpha \Delta \mathbf{x}_t$ | Accelerates consistent directions, damps oscillation | Overshoots if $\alpha$ and $\gamma$ are both too high |
| SGD / minibatch | Noisy gradient over subset | Cheap per step, escapes shallow traps | Gradient noise, needs learning-rate schedule |
| Adam | Per-coordinate moments | Robust to scale differences and sparse gradients | Can generalize worse; decoupled weight decay matters [4] |

**Bad:**

```text
Run gradient descent with a fixed large learning rate on unnormalized features
(income in dollars, age in years), see loss spike, and lower the rate 1000x
until training takes hours.
```

**Good:**

```text
Standardize the features or preconditions, estimate the stability limit from
curvature, and use momentum or an adaptive optimizer with a sane schedule.
```

```python
import numpy as np

# Compare plain gradient descent and heavy-ball momentum on a narrow valley
Q = np.diag([1.0, 100.0])
f = lambda x: 0.5 * x @ Q @ x
grad = lambda x: Q @ x

lr = 0.018          # below the stability limit 2/100 = 0.02
alpha = 0.8

x_gd = np.array([1.0, 1.0])
x_mom = np.array([1.0, 1.0])
v = np.zeros(2)

for _ in range(300):
    x_gd = x_gd - lr * grad(x_gd)
    v = alpha * v - lr * grad(x_mom)
    x_mom = x_mom + v

print("plain GD  :", np.round(x_gd, 6))
print("momentum  :", np.round(x_mom, 6))
# plain GD  : [0.0043 0.    ]
# momentum  : [0. 0.]
print("GD objective   :", f(x_gd))
print("mom objective  :", f(x_mom))
```

> [!question]- Think first: Why can gradient descent diverge on a convex quadratic if the learning rate exceeds $2/L$, and what does momentum change about that limit?
> **Solution:** On a quadratic, each eigen-direction obeys $e_{t+1} = (1 - \gamma \lambda_i) e_t$; if $\gamma \lambda_i > 2$, the factor has magnitude greater than one and the error grows in that direction. Momentum changes the effective second-order recurrence to one with a larger stable range (roughly $\gamma < 2(1+\alpha)/L$ for heavy-ball on quadratics), but introducing momentum without re-tuning the step size can still destabilize training.

## 2. Constrained optimization, Lagrange multipliers, and duality

The canonical constrained problem is

$$
\min_{\mathbf{x}} f(\mathbf{x}) \quad \text{subject to} \quad g_i(\mathbf{x}) \le 0, \; i = 1, \dots, m,
$$

where $f$ is the objective and each $g_i$ defines an inequality constraint [1]. One could add an infinite penalty $J(\mathbf{x}) = f(\mathbf{x}) + \sum_i \mathbb{1}(g_i(\mathbf{x}))$ that equals infinity outside the feasible set, but the resulting function is even harder to optimize. Lagrange multipliers replace the step function by a linear penalty weighted by $\lambda_i \ge 0$, yielding the Lagrangian

$$
\mathcal{L}(\mathbf{x}, \boldsymbol{\lambda}) = f(\mathbf{x}) + \sum_{i=1}^{m} \lambda_i g_i(\mathbf{x}) = f(\mathbf{x}) + \boldsymbol{\lambda}^{\top}\mathbf{g}(\mathbf{x}),
$$

where $\boldsymbol{\lambda} \in \mathbb{R}^m_{\ge 0}$ collects the Lagrange multipliers [1]. For any feasible $\mathbf{x}$ (so $g_i(\mathbf{x}) \le 0$) and any $\boldsymbol{\lambda} \ge 0$, we have $\mathcal{L}(\mathbf{x}, \boldsymbol{\lambda}) \le f(\mathbf{x})$, so the Lagrangian is a lower bound on the objective; maximizing over $\boldsymbol{\lambda}$ recovers the indicator behavior, giving the equality $f(\mathbf{x}) = \max_{\boldsymbol{\lambda} \ge 0} \mathcal{L}(\mathbf{x}, \boldsymbol{\lambda})$ for feasible $\mathbf{x}$.

The primal problem is therefore $\min_{\mathbf{x}} \max_{\boldsymbol{\lambda} \ge 0} \mathcal{L}(\mathbf{x}, \boldsymbol{\lambda})$. Swapping the order gives the Lagrangian dual problem

$$
\max_{\boldsymbol{\lambda} \ge 0} D(\boldsymbol{\lambda}), \qquad D(\boldsymbol{\lambda}) = \min_{\mathbf{x}} \mathcal{L}(\mathbf{x}, \boldsymbol{\lambda}),
$$

where $D$ is the dual objective and $\boldsymbol{\lambda}$ are the dual variables [1]. The minimax inequality $\max_{\boldsymbol{\lambda}} \min_{\mathbf{x}} \mathcal{L} \le \min_{\mathbf{x}} \max_{\boldsymbol{\lambda}} \mathcal{L}$ yields weak duality: the dual value is always a lower bound on the primal value, with nonnegative duality gap $\text{gap} = f(\mathbf{x}^*) - D(\boldsymbol{\lambda}^*)$. When the problem is convex and constraint qualifications hold, strong duality gives zero gap and the dual optimum equals the primal optimum [1][2].

For equality constraints $h_j(\mathbf{x}) = 0$, the multiplier sign is unrestricted: one can write $h_j \le 0$ and $-h_j \le 0$ with two nonnegative multipliers, whose difference is a single free multiplier [1]. Geometrically, at an optimum with an active boundary, the negative objective gradient lies in the cone spanned by the outward constraint gradients, so no feasible descent direction exists. The multiplier value is sensitive to the constraint: at a regular optimum, $\partial f^* / \partial b_i = -\lambda_i$ for a constraint $g_i(\mathbf{x}) \le b_i$, which is why multipliers are called shadow prices [2].

**Worked example.** Minimize $f(x, y) = x^2 + y^2$ subject to $x + y = 1$. The Lagrangian is $x^2 + y^2 + \lambda(1 - x - y)$. Stationarity gives $2x - \lambda = 0$ and $2y - \lambda = 0$, so $x = y = \lambda/2$. The constraint gives $x = y = 1/2$ and $\lambda = 1$. The optimum is $(1/2, 1/2)$ with value $1/2$, and the multiplier $1$ means that relaxing the constraint to $x + y = 1 + \epsilon$ reduces the optimum by about $\epsilon$.

### Linear and quadratic programs

Two constrained families recur in machine learning [1]. A linear program (LP) minimizes a linear objective over affine inequalities:

$$
\min_{\mathbf{x} \in \mathbb{R}^d} \mathbf{c}^{\top}\mathbf{x} \quad \text{subject to} \quad \mathbf{A}\mathbf{x} \le \mathbf{b},
$$

where $\mathbf{A} \in \mathbb{R}^{m \times d}$ and $\mathbf{b} \in \mathbb{R}^m$. Its Lagrangian is $\mathcal{L}(\mathbf{x}, \boldsymbol{\lambda}) = (\mathbf{c} + \mathbf{A}^{\top}\boldsymbol{\lambda})^{\top}\mathbf{x} - \boldsymbol{\lambda}^{\top}\mathbf{b}$; minimizing over $\mathbf{x}$ requires $\mathbf{c} + \mathbf{A}^{\top}\boldsymbol{\lambda} = \mathbf{0}$ and gives the dual LP $\max_{\boldsymbol{\lambda} \ge 0} -\mathbf{b}^{\top}\boldsymbol{\lambda}$ subject to $\mathbf{c} + \mathbf{A}^{\top}\boldsymbol{\lambda} = \mathbf{0}$ [1]. One can solve whichever of primal or dual has fewer variables.

A quadratic program (QP) minimizes a convex quadratic over affine inequalities:

$$
\min_{\mathbf{x} \in \mathbb{R}^d} \frac{1}{2}\mathbf{x}^{\top}\mathbf{Q}\mathbf{x} + \mathbf{c}^{\top}\mathbf{x} \quad \text{subject to} \quad \mathbf{A}\mathbf{x} \le \mathbf{b},
$$

where $\mathbf{Q} \in \mathbb{R}^{d \times d}$ is symmetric positive definite [1]. Stationarity gives $\mathbf{Q}\mathbf{x} + \mathbf{c} + \mathbf{A}^{\top}\boldsymbol{\lambda} = \mathbf{0}$, so $\mathbf{x} = -\mathbf{Q}^{-1}(\mathbf{c} + \mathbf{A}^{\top}\boldsymbol{\lambda})$; substituting back yields a concave dual objective maximized over $\boldsymbol{\lambda} \ge 0$. Soft-margin support vector machines (Chapter 12) and ridge regression are QPs, and linear programs handle resource allocation, $\ell_1$ flows, and some combinatorial relaxations.

> [!question]- Think first: In the problem $\min x^2 + y^2$ subject to $x + y \ge 1$, written as $g(x, y) = 1 - x - y \le 0$, what is the optimal multiplier and what does its sign mean?
> **Solution:** The Lagrangian is $x^2 + y^2 + \lambda(1 - x - y)$ with $\lambda \ge 0$; stationarity gives $x = y = \lambda/2$ and the active constraint $x + y = 1$ gives $\lambda = 1$, so the optimum is $(1/2, 1/2)$. The positive multiplier means the constraint is binding and loosening it decreases the objective; the sensitivity is $\partial f^*/\partial b = -\lambda = -1$ when the constraint is written $x + y \ge b$.

## 3. Karush–Kuhn–Tucker conditions and strong duality

For a differentiable constrained problem with inequality constraints $g_i(\mathbf{x}) \le 0$ and equality constraints $h_j(\mathbf{x}) = 0$, the Karush–Kuhn–Tucker (KKT) conditions collect the necessary optimality conditions for a regular point [1][2]:

$$
\nabla f(\mathbf{x}^*) + \sum_{i=1}^{m} \lambda_i \nabla g_i(\mathbf{x}^*) + \sum_{j=1}^{n} \nu_j \nabla h_j(\mathbf{x}^*) = \mathbf{0} \quad \text{(stationarity)},
$$

$$
g_i(\mathbf{x}^*) \le 0 \quad \text{and} \quad h_j(\mathbf{x}^*) = 0 \quad \text{(primal feasibility)},
$$

$$
\lambda_i \ge 0 \quad \text{(dual feasibility)}, \qquad \lambda_i g_i(\mathbf{x}^*) = 0 \quad \text{(complementary slackness)},
$$

where $\lambda_i$ are inequality multipliers, $\nu_j$ are unrestricted equality multipliers, and $\mathbf{x}^*$ is the candidate optimum. Complementary slackness says each inequality is either inactive ($g_i < 0$) with zero multiplier, or active ($g_i = 0$) with possibly positive multiplier; no constraint should be paid for when it is not binding.

KKT is necessary under constraint qualifications (such as linear independence of active constraint gradients, or Slater's condition for convex problems) and is sufficient for global optimality when the problem is convex: for convex $f$ and convex constraints, any KKT point is a global minimum and strong duality holds [1][2]. For nonconvex problems, KKT points can be local minima, maxima, or saddle points, and the duality gap can be positive. The SVM dual derivation in Chapter 12 is a direct application: stationarity yields $\mathbf{w} = \sum_n \alpha_n y_n \mathbf{x}_n$, complementary slackness identifies the support vectors as points with $\alpha_n > 0$, and the box constraint $\alpha_n \le C$ comes from the slack-variable multiplier being nonnegative [1].

*Table 2: Primal versus dual views of a constrained problem [1][2].*

| Concept | Primal | Dual |
|---|---|---|
| Variables | Decision vector $\mathbf{x}$ | Multipliers $\boldsymbol{\lambda}, \boldsymbol{\nu}$ |
| Objective | Minimize $f(\mathbf{x})$ | Maximize $D(\boldsymbol{\lambda}) = \min_{\mathbf{x}} \mathcal{L}$ |
| Feasibility | $g_i(\mathbf{x}) \le 0$, $h_j(\mathbf{x}) = 0$ | $\lambda_i \ge 0$ |
| Guarantee | KKT necessary at regular optima | Weak duality always; strong duality for convex problems |
| Sizing | Dimension $d$ of $\mathbf{x}$ | Number $m+n$ of constraints |
| Interpretive value | Optimal decision | Shadow prices / constraint sensitivity |

> [!question]- Think first: A constraint is strictly inactive ($g_i(\mathbf{x}^*) < 0$) at a KKT point. What must its multiplier be and what happens if you increase it slightly?
> **Solution:** Complementary slackness forces $\lambda_i = 0$. The constraint has no effect on the optimum, and a small change in its right-hand side leaves the optimal value unchanged; paying a positive multiplier for an inactive constraint would violate complementary slackness and stationarity at the true optimum.

## 4. Convex sets, convex functions, and Jensen's inequality

A set $C \subseteq \mathbb{R}^D$ is convex if for all $\mathbf{x}, \mathbf{y} \in C$ and every $\theta \in [0, 1]$, the convex combination $\theta \mathbf{x} + (1 - \theta)\mathbf{y}$ also lies in $C$; geometrically, the line segment between any two points stays inside the set [1]. A function $f : \mathbb{R}^D \to \mathbb{R}$ with convex domain is convex if

$$
f(\theta \mathbf{x} + (1 - \theta)\mathbf{y}) \le \theta f(\mathbf{x}) + (1 - \theta) f(\mathbf{y})
$$

for all $\mathbf{x}, \mathbf{y}$ in its domain and all $\theta \in [0, 1]$, meaning the line segment between two function values lies above the function graph [1]. A function is concave if $-f$ is convex. For differentiable functions, convexity is equivalent to the supporting-tangent inequality

$$
f(\mathbf{y}) \ge f(\mathbf{x}) + \nabla f(\mathbf{x})^{\top}(\mathbf{y} - \mathbf{x}),
$$

and for twice differentiable functions it is equivalent to $\nabla^2 f(\mathbf{x}) \succeq 0$ (positive semidefinite Hessian) everywhere in the domain [1][2]. The epigraph $\{(\mathbf{x}, t) : f(\mathbf{x}) \le t\}$ of a convex function is a convex set, and minimizing a convex function over a convex set is a convex optimization problem.

Convexity is preserved by many operations: nonnegative weighted sums of convex functions are convex, the pointwise maximum of convex functions is convex, composition with an affine map preserves convexity, and composition rules govern nonlinear transforms [1][2]. These closure rules let practitioners certify convexity of a loss by building it from simple convex primitives rather than proving it from the definition every time. In convex optimization, every local minimum is global, first-order stationarity is sufficient, and strong duality holds under mild constraint qualifications.

Jensen's inequality generalizes the convexity definition to expectations: for a convex function $f$ and random variable $X$,

$$
f\left(E[X]\right) \le E\left[f(X)\right].
$$

The inequality says the function of the average is at most the average of the function; it is equality for affine $f$ or constant $X$ [1]. Jensen's inequality is the engine behind the evidence lower bound in variational inference: $\log p(\mathbf{x}) = \log \int p(\mathbf{x}, \mathbf{z})\,\mathrm{d}\mathbf{z} = \log E_q[p(\mathbf{x}, \mathbf{z})/q(\mathbf{z})] \ge E_q[\log(p(\mathbf{x}, \mathbf{z})/q(\mathbf{z}))]$ because $\log$ is concave. It also yields the KL divergence nonnegativity $\text{KL}(q \parallel p) = E_q[\log(q/p)] \ge 0$ by applying the inequality to $-\log$, and it explains why maximizing a concave log-likelihood is a convex optimization problem when the negative log-likelihood is convex.

**Worked example.** For the convex function $f(x) = x^2$, the definition with $x = -1$, $y = 3$, and $\theta = 0.5$ gives $f(0.5(-1) + 0.5(3)) = f(1) = 1$ on the left and $0.5 f(-1) + 0.5 f(3) = 0.5(1) + 0.5(9) = 5$ on the right, and $1 \le 5$ holds. For the negative entropy $f(x) = x \log_2 x$ on $x > 0$, the same midpoint check at $x = 2, y = 4$ gives $f(3) = 3 \log_2 3 \approx 4.75 \le 0.5(2) + 0.5(8) = 5$, and its second derivative $1/(x \ln 2)$ is positive, confirming convexity [1].

```python
import numpy as np

# Constrained projection via Lagrange multiplier + bisection:
# minimize 0.5 ||x - a||^2 subject to ||x||^2 <= r^2 (a Euclidean ball).
def project_ball(a, r):
    norm = np.linalg.norm(a)
    if norm <= r:
        return a.copy(), 0.0
    # KKT: x = a / (1 + lambda), lambda > 0 solves ||a||/(1+lambda) = r
    lam = norm / r - 1.0
    return a / (1.0 + lam), lam

a = np.array([3.0, 4.0])          # norm 5
x_proj, lam = project_ball(a, r=2.0)
print("projection :", np.round(x_proj, 3))        # projection : [1.2 1.6]
print("multiplier :", round(lam, 3))              # multiplier : 1.5
print("constraint :", round(np.linalg.norm(x_proj), 3))  # constraint : 2.0
assert np.isclose(np.linalg.norm(x_proj), 2.0)
assert np.isclose(lam, 1.5)  # ||a|| / r - 1

# Jensen check for convex f(x) = x^2 on a discrete random variable
probs = np.array([0.2, 0.5, 0.3])
vals = np.array([-2.0, 0.0, 4.0])
f = lambda x: x ** 2
print("f(E[X]) :", f(probs @ vals))                # f(E[X]) : 0.64
print("E[f(X)] :", probs @ f(vals))                # E[f(X)] : 5.6
assert f(probs @ vals) <= probs @ f(vals) + 1e-12
```

> [!warning] Technical rigor note
> Convexity guarantees global optimality for convex objectives over convex feasible sets, but deep neural network training is nonconvex: local minima, saddle points, symmetry-induced flat directions, and stochastic noise all matter, and loss surfaces can exhibit double-descent-like behavior where overparameterized models generalize despite zero training error. MML's convexity chapter also stops at basic duality, LP, QP, and the Legendre–Fenchel conjugate; subgradient methods, proximal algorithms, and interior-point complexity are outside its scope [1][2]. Moreover, the statement "all local minima are global" requires both a convex objective and a convex constraint set; a convex objective over a nonconvex set can still have multiple local minima.

## Key takeaways

- Gradient descent moves opposite the gradient; step size must respect the curvature stability limit, and the condition number controls convergence speed.
- Momentum adds a moving average of past updates, damping oscillation and accelerating travel along ill-conditioned valleys; SGD replaces the full gradient with an unbiased minibatch estimate.
- The Lagrangian combines objective and constraints with nonnegative multipliers for inequalities and unrestricted multipliers for equalities; the dual swaps minimization and maximization.
- Weak duality always holds; strong duality, zero gap, and global optimality follow under convexity plus constraint qualification.
- KKT conditions consist of stationarity, primal feasibility, dual feasibility, and complementary slackness; multipliers act as shadow prices of active constraints.
- Convex sets, convex functions (supporting hyperplane and positive semidefinite Hessian tests), and Jensen's inequality underpin variational bounds, KL nonnegativity, and tractable convex programs.
- Linear programs have linear objectives and affine constraints; quadratic programs add a positive semidefinite quadratic term and cover ridge regression and soft-margin SVMs.
- Adaptive optimizers such as Adam and AdamW are practical modifications of gradient descent rather than consequences of convexity, and their hyperparameters interact with regularization [3][4].

## Chapter exam

Pass bar: solve at least 6 of 7 questions with notes and AI closed, and record your score in [[AI/01_Courses/Math_For_ML/00_Study_Plan|00_Study_Plan]].

### Question 1

A quadratic objective has Hessian eigenvalues 1 and 400. What is the condition number, what is the maximum stable learning rate for plain gradient descent, and what goes wrong near that rate?

> [!success]- Show solution
> **Answer:** The condition number is $400/1 = 400$, and the stability limit is $\gamma < 2/400 = 0.005$. Near the limit, the steep direction alternates sign and barely decays, while the flat direction with factor $1 - 0.005 \cdot 1 \approx 0.995$ needs about 2000 steps to reduce error by $e^{-1}$; the optimizer zigzags across the valley and converges very slowly.
>
> **Why:** Each eigendirection follows $e_{t+1} = (1 - \gamma \lambda_i)e_t$; the largest eigenvalue bounds the step size, while the smallest eigenvalue bounds the convergence rate, producing a speed gap proportional to the condition number.

### Question 2

Solve $\min x^2 + 2y^2$ subject to $x + y = 3$ using Lagrange multipliers. Compute the multiplier and interpret its sign.

> [!success]- Show solution
> **Answer:** $\mathcal{L} = x^2 + 2y^2 + \lambda(3 - x - y)$. Stationarity gives $2x = \lambda$ and $4y = \lambda$, so $x = 2y$. The constraint yields $3y = 3$, hence $y = 1$, $x = 2$, and $\lambda = 4$. The optimal value is $4 + 2 = 6$. Relaxing the constraint to $x + y = 3 + \delta$ increases the optimal value by about $4\delta$ at first order, so the multiplier measures the shadow price of the equality constraint in this Lagrangian convention.
>
> **Why:** At the optimum, the objective gradient $(2x, 4y) = (4, 4)$ is parallel to the constraint gradient $(1, 1)$, and the multiplier is the proportionality constant.

### Question 3

For the LP $\min 2x + 3y$ subject to $x + y \ge 1$, $x \ge 0$, $y \ge 0$, write the Lagrangian with the appropriate inequality form and verify whether strong duality holds.

> [!success]- Show solution
> **Answer:** Rewrite as $-x - y \le -1$, $x \ge 0 \Leftrightarrow -x \le 0$, and $y \ge 0 \Leftrightarrow -y \le 0$. With multipliers $\lambda, \mu, \nu \ge 0$, $\mathcal{L} = 2x + 3y + \lambda(1 - x - y) - \mu x - \nu y = \lambda + (2 - \lambda - \mu)x + (3 - \lambda - \nu)y$. For the minimum over $x, y \ge 0$ to be finite, $2 - \lambda - \mu \ge 0$ and $3 - \lambda - \nu \ge 0$. The dual maximizes $\lambda$ subject to $\lambda \le 2$ and $\lambda \le 3$, giving $\lambda^* = 2$ and dual value $2$. The primal optimum is $x = 1, y = 0$ with value $2$, so there is zero duality gap and strong duality holds because the LP is feasible and bounded.
>
> **Why:** The LP is convex with linear constraints and Slater's condition holds (for example $x = y = 1$ satisfies $x + y > 1$ strictly), so strong duality is guaranteed; the dual optimum reproduces the primal value.

### Question 4

Classify each function as convex, concave, or neither on its stated domain: (a) $f(x) = e^{2x}$ on $\mathbb{R}$, (b) $f(x) = \log x$ on $x > 0$, (c) $f(x) = x^3$ on $\mathbb{R}$, (d) $f(x, y) = x^2 + xy + y^2$ on $\mathbb{R}^2$.

> [!success]- Show solution
> **Answer:** (a) Convex, since $f'' = 4e^{2x} > 0$. (b) Concave, since $f'' = -1/x^2 < 0$. (c) Neither on all of $\mathbb{R}$: $f'' = 6x$ is negative for $x < 0$ and positive for $x > 0$; it is convex only on $[0, \infty)$. (d) Convex: the Hessian $\begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$ has eigenvalues 1 and 3, both positive.
>
> **Why:** For twice differentiable functions, convexity is equivalent to a positive semidefinite Hessian everywhere on the domain; a single change of Hessian sign breaks global convexity.

### Question 5

Apply Jensen's inequality to show that for any two distributions $q$ and $p$ over a discrete set, $\sum_z q(z)\log\frac{q(z)}{p(z)} \ge 0$. Which function do you apply it to, and why must it be concave?

> [!success]- Show solution
> **Answer:** Apply Jensen to the concave function $\log$ and the random variable $R = p(z)/q(z)$ with $z \sim q$: $E[\log R] \le \log E[R]$. Here $E[\log R] = \sum_z q(z)\log(p(z)/q(z)) = -\text{KL}(q \parallel p)$ and $E[R] = \sum_z q(z) p(z)/q(z) = \sum_z p(z) = 1$, so $\log E[R] = 0$. Therefore $-\text{KL}(q \parallel p) \le 0$, i.e., $\text{KL}(q \parallel p) \ge 0$. The function must be concave so Jensen gives $E[f(X)] \le f(E[X])$ in the direction used here.
>
> **Why:** Concavity gives $E[\log R] \le \log E[R]$; substituting the definition of KL and normalization of $p$ yields the nonnegativity of relative entropy.

### Question 6

A KKT solver returns $(\mathbf{x}^*, \boldsymbol{\lambda}^*)$ with one constraint $g_1(\mathbf{x}^*) = -0.5$ and $\lambda_1 = 0.7$. Is this solution consistent with KKT? Why or why not?

> [!success]- Show solution
> **Answer:** No. Complementary slackness requires $\lambda_1 g_1(\mathbf{x}^*) = 0$. Since $g_1(\mathbf{x}^*) = -0.5 \ne 0$, the constraint is strictly inactive and $\lambda_1$ must be zero; $\lambda_1 = 0.7$ violates both complementary slackness and the stationarity interpretation that an inactive constraint cannot exert a force. Either the solver failed, the constraint was mis-signed or mis-indexed, or the point is not optimal.
>
> **Why:** An inactive inequality constraint does not restrict local feasible directions, so a positive multiplier would incorrectly add a gradient term and the KKT system cannot hold.

### Question 7

In deep learning, training loss often decreases while validation loss rises, and the model is highly overparameterized. Explain why convex optimization guarantees do not describe this regime and what practical optimization choices remain principled.

> [!success]- Show solution
> **Answer:** The loss is nonconvex and the model has more parameters than data, so stationarity does not imply global or even good generalization, and the classical bias–variance U-curve does not directly apply. Principled choices include explicit regularization (weight decay, dropout), early stopping on validation data, learning-rate schedules, minibatch noise, and evaluating multiple random seeds; convexity-based tools such as duality and KKT remain useful locally, for example in the SVM dual or constrained layers.
>
> **Why:** Convexity and low dimension are what make local optimality global and uniform convergence bounds tight; overparameterized nonconvex networks rely on implicit regularization and empirical validation instead.

## References

[1] **Marc Peter Deisenroth, A. Aldo Faisal, Cheng Soon Ong (2020).** *Mathematics for Machine Learning.* Cambridge University Press, ISBN 978-1-108-45514-5. https://mml-book.com — Primary textbook, Chapter 7 (*Continuous Optimization*), covering gradient descent, step sizes, momentum, SGD, Lagrange multipliers, duality, convex sets and functions, Jensen's inequality, LP, QP, and the Legendre–Fenchel transform.
[2] **Stephen Boyd, Lieven Vandenberghe (2004).** *Convex Optimization.* Cambridge University Press. https://web.stanford.edu/~boyd/cvxbook/ — Standard reference for convex sets, convex functions, duality theory, KKT conditions, and conic optimization.
[3] **Diederik P. Kingma, Jimmy Ba (2014).** *Adam: A Method for Stochastic Optimization.* arXiv:1412.6980. https://arxiv.org/abs/1412.6980 — Adaptive first- and second-moment optimizer that rescales per-coordinate steps in deep learning.
[4] **Ilya Loshchilov, Frank Hutter (2017).** *Decoupled Weight Decay Regularization.* arXiv:1711.05101. https://arxiv.org/abs/1711.05101 — Demonstrates why decoupled weight decay (AdamW) is preferable to L2 regularization with adaptive optimizers.

**Next chapter:** Continue to [[AI/01_Courses/Math_For_ML/03_Central_ML_Problems/01_Models_Data_And_Linear_Regression|01 — Models, data, and linear regression]], where these optimization tools and the probability calculus from earlier chapters combine into maximum likelihood, MAP, and Bayesian linear regression.
