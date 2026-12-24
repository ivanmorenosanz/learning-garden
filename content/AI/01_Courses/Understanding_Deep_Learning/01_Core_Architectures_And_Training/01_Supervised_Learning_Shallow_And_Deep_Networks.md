---
type: course
domain: AI
level: fundamentals
status: consolidated
sources:
  - "Prince, S. J. D. (2023/2026). Understanding Deep Learning. MIT Press. ISBN 978-0-262-04864-4, chapters 1–4."
  - "Cybenko, G. (1989). Approximation by superpositions of a sigmoidal function. Mathematics of Control, Signals and Systems, 2(4), 303–314."
  - "Hornik, K., Stinchcombe, M., White, H. (1989). Multilayer feedforward networks are universal approximators. Neural Networks, 2(5), 359–366."
  - "Goodfellow, I., Bengio, Y., Courville, A. (2016). Deep Learning. MIT Press."
related:
  - "[[AI/01_Courses/Understanding_Deep_Learning/Understanding_Deep_Learning|Understanding deep learning — course index]]"
  - "[[AI/01_Courses/Understanding_Deep_Learning/01_Core_Architectures_And_Training/02_Loss_Functions_And_Maximum_Likelihood|02 — Loss functions and maximum likelihood]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Deep_Learning_And_Autograd|Deep learning and autograd]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Mathematics_For_AI|Mathematics for AI]]"
  - "[[AI/99_Meta/AI_Glossary|AI Glossary]]"
tags:
  - ai
  - deep-learning
  - neural-networks
  - universal-approximation
  - course
created: 2026-12-24
updated: 2026-12-24
---

# 01 — Supervised learning, shallow and deep networks

> Up: [[AI/01_Courses/Understanding_Deep_Learning/Understanding_Deep_Learning|Understanding deep learning]] · Theme: [[AI/01_Courses/Understanding_Deep_Learning/Understanding_Deep_Learning|Theme 1 — Core architectures and training]] · Prev: [[AI/01_Courses/Understanding_Deep_Learning/00_Study_Plan|00 — Study plan]] · Next: [[AI/01_Courses/Understanding_Deep_Learning/01_Core_Architectures_And_Training/02_Loss_Functions_And_Maximum_Likelihood|02 — Loss functions and maximum likelihood]]

> [!abstract] Abstract
> Machine learning fits parametric functions to observed data, and modern deep learning specializes in composition of simple nonlinear maps. This chapter formalizes the supervised problem $y = f[x, \phi]$ with loss $L[\phi]$, distinguishes regression, binary classification, multiclass classification, and structured outputs, and contrasts supervised, unsupervised, and reinforcement learning paradigms. A shallow ReLU network builds a continuous piecewise-linear function whose linear regions are bounded by $D+1$ for width $D$, and the universal approximation theorem guarantees that sufficiently wide shallow networks can approximate any continuous function on a compact domain to arbitrary precision [1][2]. Deep composition instead folds the input space repeatedly, producing up to $(D+1)^K$ linear regions with far fewer parameters than a shallow network needs, which motivates the depth-efficient architectures studied for the rest of the book [3].

**In one sentence:** A neural network is a parameterized equation with a nonlinearity that turns linear maps into flexible function families; depth makes those families exponentially more expressive per parameter than width alone.

**If you remember only one thing:** Shallow ReLU networks are piecewise-linear function approximators whose number of linear regions grows linearly with width; deep ReLU networks compose that construction and grow regions exponentially with depth.

> [!info] New to neural networks?
> Imagine approximating a curvy hill path with straight ramp segments. A shallow ReLU network is a set of ramps laid side by side: each hidden unit adds a "joint" where the slope is allowed to change. A deep network is a recipe that bends, folds, and feeds the path through another set of ramps, so the same small set of parameters can carve far more corners into the landscape.

```mermaid
flowchart LR
    X["Input x"] --> L1["Layer 1: linear + ReLU"]
    L1 -->|"piecewise-linear output"| FOLD["Fold / map space"]
    FOLD --> L2["Layer 2: linear + ReLU"]
    L2 -->|"new joints clipped"| OUT["Output y"]
    L1 -.->|"shallow stops here"| OUT
```

*Figure 1: A shallow network stops after one linear-plus-ReLU layer and sums the clipped pieces into a continuous piecewise-linear output. A deep network feeds that output into further layers; each layer folds the previous representation and adds new joints, which is the geometric source of its greater expressiveness.*

## 1. The machine learning landscape

Machine learning sits inside artificial intelligence as the practice of fitting mathematical models to observed data, rather than hand-writing logical rules or search heuristics. The field is conventionally divided into three paradigms that all use deep networks today: supervised learning, unsupervised learning, and reinforcement learning. The book opens with this taxonomy because the same function-approximation machinery is reused across prediction, density modeling, and decision-making.

Supervised learning learns a mapping from inputs to outputs from labeled pairs $\{x_i, y_i\}$. When the output is a real vector the task is regression; when it is one of two or $K$ categories the task is binary or multiclass classification. The output may itself be structured — a segmentation map, a translation, or an image — which introduces ambiguity and grammar constraints that generative models can help represent. Unsupervised learning has no labels and instead describes data structure, most visibly through generative models that sample new examples from a learned distribution, often via low-dimensional latent variables. Reinforcement learning introduces an agent that chooses actions in a world, receives delayed rewards, and must trade off exploration against exploitation while solving temporal credit assignment.

Deep learning's ethical dimension is part of the foundational chapter, not an afterthought: bias and fairness, explainability, weaponization, concentration of power, and existential risk are all documented concerns when predictive systems are trained on historical data. A rigorous practitioner records the data provenance, intended use, failure modes, and affected populations alongside the model itself.

> [!note] Formal definition
> **Supervised learning.** Given a training set $\mathcal{D} = \{x_i, y_i\}_{i=1}^{I}$ drawn from an unknown joint distribution, choose a model $y = f[x, \phi]$ from a parameterized family and find
> $$\hat\phi = \arg\min_{\phi} L[\phi], \qquad L[\phi] = \sum_{i=1}^{I} \ell\big(f[x_i,\phi], y_i\big).$$
> **Inference** is evaluating $f[x, \hat\phi]$ on a new input; **generalization** is its expected error on unseen inputs.

The symbols denote: $x_i \in \mathbb{R}^{D_i}$ the input vector, $y_i$ the target (a real number, vector, or class label), $\phi$ the learnable parameters, $\ell$ the per-example loss, and $L$ the scalar training objective. Everything that follows in Theme 1 is an elaboration of which family $f$ to use, which distribution $\ell$ to derive, and how to compute and minimize $L$ efficiently.

## 2. Linear regression as the template problem

A 1D linear regression model is a straight line $y = f[x, \phi] = \phi_0 + \phi_1 x$, with $\phi_0$ the intercept and $\phi_1$ the slope. Different parameter choices produce different lines, so the equation defines a family of relationships; training selects the family member that fits the training pairs. The least-squares loss sums the squared vertical deviations:

$$L[\phi] = \sum_{i=1}^{I} \big(f[x_i, \phi] - y_i\big)^2 = \sum_{i=1}^{I} \big(\phi_0 + \phi_1 x_i - y_i\big)^2.$$

Here $f[x_i,\phi] - y_i$ is the residual for example $i$, and squaring removes the sign and penalizes large errors disproportionately. Because this loss is convex and quadratic, its minimum is unique and can be found analytically by solving the normal equations, or numerically by the gradient descent methods of Chapter 03.

The template generalizes directly: replace the line by a more flexible $f$, replace least squares by a loss appropriate to the output type (Chapter 02), and replace the analytic solution by gradient-based optimization (Chapter 03) with gradients computed by backpropagation (Chapter 04). Every remaining chapter changes one of those three choices and measures the consequences.

> [!question]- Think first: A colleague fits a 10-degree polynomial with least-squares loss to 12 noisy points and reports near-zero training error. Why is that not yet evidence that the model is good?
> **Solution:** Training error measures fit on the same points used to choose the parameters. With as many parameters as data points a polynomial can interpolate the noise, so the model may mispredict new inputs. The necessary next step is measuring error on held-out validation or test data, which is the subject of Theme 2 Chapter 01.

## 3. Shallow neural networks and ReLU geometry

A shallow neural network has one hidden layer. For a scalar input and scalar output with $D$ hidden units it is:

$$h_d = a[\theta_{d0} + \theta_{d1}x], \qquad y = \phi_0 + \sum_{d=1}^{D}\phi_d h_d, \qquad a[z] = \mathrm{ReLU}[z] = \max(0, z).$$

The symbols denote: $\theta_{d0}$ the bias and $\theta_{d1}$ the input weight of hidden unit $d$; $a[\cdot]$ the ReLU activation applied elementwise; $h_d$ the activation of unit $d$; $\phi_d$ the output weight and $\phi_0$ the output bias. Each hidden unit's pre-activation is a linear function of $x$; ReLU clips it at zero, and each point where a pre-activation crosses zero creates a joint in the output function. With $D$ units there are at most $D$ joints and therefore at most $D+1$ linear regions, so the model is a continuous piecewise-linear function.

A worked example makes the construction concrete. Take three units with pre-activations $x+1$, $x$, and $x-1$, output weights $\phi = (2, -1, 3)$, and bias $\phi_0 = 1$. Then $y = 1 + 2\max(0,x+1) - \max(0,x) + 3\max(0,x-1)$ produces four regions:

| Region | Active units | Expression for $y$ | Slope |
| --- | --- | --- | --- |
| $x < -1$ | none | $1$ | $0$ |
| $-1 \le x < 0$ | $h_1$ | $3 + 2x$ | $2$ |
| $0 \le x < 1$ | $h_1, h_2$ | $3 + x$ | $1$ |
| $x \ge 1$ | $h_1, h_2, h_3$ | $4x$ | $4$ |

*Table 1: Activation patterns and region equations for the worked 1D ReLU network. The slope of each region is the sum of $\phi_d\theta_{d1}$ over active units; continuity at the joints follows because each ReLU term vanishes exactly where it activates.*

For multivariate inputs $x \in \mathbb{R}^{D_i}$, each hidden unit's pre-activation is an affine hyperplane $\theta_{d0} + \theta_d^\top x$. The hyperplanes divide the input space into convex polytopes, and the network output is linear on each polytope. With scalar input and $D$ units there are at most $D+1$ regions; in $D_i$ dimensions the number of regions grows combinatorially and can be very large even for modest widths, which is why shallow networks are already expressive in high dimension.

> [!warning] Production / technical rigor note
> "At most $D+1$ regions" is a property of a *fixed* parameter vector with nonsingular joints. During training, units can be inactive on the whole domain, collapse to the same hyperplane, or be scaled so that a region shrinks to zero measure. When counting regions empirically, sample the piecewise slopes on a dense grid or compute them analytically rather than assuming the upper bound is attained.

## 4. Universal approximation

The universal approximation theorem makes the expressiveness of width precise. It states that for any continuous function $g$ on a compact set $K \subset \mathbb{R}^{D_i}$ and any $\varepsilon > 0$, there exists a shallow network with a nonlinear activation and enough hidden units such that $\sup_{x \in K} |g(x) - f[x,\phi]| < \varepsilon$ [1][2]. Cybenko proved the result for sigmoidal activations [1]; Hornik, Stinchcombe, and White generalized it to a broad class of squashing activations [2].

The proof for 1D ReLU networks is geometrically transparent: each added hidden unit adds one joint and thus one more linear piece, and as pieces become finer, the piecewise-linear interpolant approaches any continuous curve on a compact interval. In higher dimensions the same idea holds in principle, but the number of pieces needed can grow exponentially with input dimension $D_i$ for a fixed approximation tolerance.

Two limitations are essential for engineering judgment. First, the theorem is an existence result: it says a width exists, not that gradient descent will find it, nor how much data or compute is needed. Second, the required width can be impractically large for functions with strong interaction structure or high dimensionality. Universal approximation therefore answers "can a shallow network represent this?" but not "can we train it efficiently?" — the gap that motivates depth.

> [!question]- Think first: Universal approximation says a shallow network can approximate any continuous function, yet deep networks dominate practice. Give one reason that does not contradict the theorem.
> **Solution:** The theorem fixes a target and asserts some width exists, but says nothing about the parameter cost, sample efficiency, or optimization ease. Deep composition can represent some functions with exponentially fewer parameters than any shallow network achieves at comparable accuracy, so depth is a practical efficiency advantage rather than a refutation of the theorem.

## 5. Deep networks as composition and folding

A deep network stacks hidden layers. With pre-activations $f_k$ and activations $h_k$, and weights $\Omega_k$, biases $\beta_k$:

$$h_1 = a[\beta_0 + \Omega_0 x], \qquad h_k = a[\beta_{k-1} + \Omega_{k-1}h_{k-1}]\ \text{for } k=2,\dots,K, \qquad y = \beta_K + \Omega_K h_K.$$

Here $\Omega_0 \in \mathbb{R}^{D_1 \times D_i}$, $\Omega_k \in \mathbb{R}^{D_{k+1}\times D_k}$ for hidden-to-hidden layers, $\Omega_K \in \mathbb{R}^{D_o \times D_K}$, and $\beta_k$ is a bias vector of the dimension of the layer it feeds. If every hidden layer has width $D$, a scalar-input scalar-output network with $K$ hidden layers has $(D+1)^K$ possible linear regions and $3D + 1 + (K-1)D(D+1)$ parameters.

| Architecture | Hidden layers | Max linear regions (scalar I/O) | Parameter count (scalar I/O, width $D$) |
| --- | --- | --- | --- |
| Shallow | 1 | $D+1$ | $3D+1$ |
| Deep | $K$ | $(D+1)^K$ | $3D+1+(K-1)D(D+1)$ |

*Table 2: Linear-region capacity versus parameter budget for scalar-input, scalar-output networks with ReLU activations. For $D=3$ and $K=3$, depth gives $64$ regions with $34$ parameters; a shallow network needs $D=63$ and $190$ parameters to reach $64$ regions.*

Composition can be visualized as folding. If one network maps several separate intervals of $x$ into the same output range, the next network applies its function once to that folded range, and unfolding replicates its features across all preimages. This is why depth can produce many linear regions with few parameters, and why deep networks can represent hierarchically composed functions efficiently. The price is that the regions are not independent: they inherit symmetries and shared structure from the folding, which helps when the target function has composition structure and can hurt when it does not.

At some functions, deep networks are provably more parameter-efficient: specific hierarchical or oscillatory functions require exponentially more hidden units in a shallow network than in a deep one to achieve the same approximation accuracy. That depth-efficiency result turns the geometric intuition into a formal separation between width-only and depth-enabled approximation.

```python
import torch
import torch.nn as nn

torch.manual_seed(0)

# 1) Count linear regions of a 1D shallow ReLU network by detecting slope jumps.
class Shallow(nn.Module):
    def __init__(self, width: int):
        super().__init__()
        self.hidden = nn.Linear(1, width)
        self.out = nn.Linear(width, 1)

    def forward(self, x):
        return self.out(torch.relu(self.hidden(x)))

net = Shallow(width=3)
xs = torch.linspace(-5, 5, 2001, requires_grad=True)
ys = net(xs)
slopes = torch.autograd.grad(ys.sum(), xs, retain_graph=True)[0].squeeze()
# A slope jump larger than tolerance marks a joint between linear regions.
jumps = (slopes[1:] - slopes[:-1]).abs() > 1e-4
print("detected regions:", int(jumps.sum().item()) + 1)
print("slopes on regions:", slopes[torch.cat([torch.tensor([0]), torch.nonzero(jumps).flatten() + 1])].detach().numpy())

# 2) Compare deep vs shallow parameter budgets for equal region capacity.
D, K = 3, 3
deep_regions, deep_params = (D + 1) ** K, 3 * D + 1 + (K - 1) * D * (D + 1)
shallow_width_for_same = deep_regions - 1
shallow_params = 3 * shallow_width_for_same + 1
print(f"deep: {deep_regions} regions, {deep_params} params")
print(f"shallow matching regions: width {shallow_width_for_same}, {shallow_params} params")
```

Running the snippet reproduces the table's numbers and shows that the width-3 shallow network cannot exceed four regions regardless of how the input is sampled; only the joint locations and slopes change when the parameters change.

> [!note] Formal definition
> **Shallow vs deep capacity.** For scalar-input scalar-output ReLU networks of width $D$, the shallow family spans all continuous piecewise-linear functions with at most $D+1$ regions. The deep family with $K$ hidden layers can span functions with up to $(D+1)^K$ regions, though the attainable combinations are constrained by shared upstream features.

## 6. Inference, training, and the supervised loop

Training a neural network couples three operations: forward inference $f[x,\phi]$ to compute predictions, loss evaluation $\ell$ to measure mismatch, and parameter updates driven by gradients. In the linear regression template the model was convex, so the global minimum was unique; neural network losses are generally non-convex and may contain local minima and saddle points, which is why stochastic optimization is introduced later. Still, the supervised loop is unchanged: compute the loss on a minibatch, backpropagate gradients to every parameter, update parameters with an optimizer, and evaluate on held-out data.

The representations learned in hidden layers are learnable features, not hand-designed ones. This is the practical reason a single framework — layers of affine maps with elementwise nonlinearities — covers tabular, image, audio, and text inputs once the architecture is matched to the input structure, which is the subject of Theme 2.

**Bad:** "A shallow network can represent any continuous function, so adding depth is unnecessary; I will just use a very wide single hidden layer."

**Good:** "Universal approximation guarantees existence at some width, but deep composition can represent composition-structured functions with exponentially fewer parameters and fewer linear regions per parameter; I choose depth and width by validation performance and parameter budget."

## Key takeaways

- A supervised model defines a family of functions $f[x,\phi]$; training minimizes a loss $L[\phi]$ over a training set, and generalization is measured on unseen data.
- Regression, binary classification, multiclass classification, and structured prediction differ in output domain, input structure, and ambiguity — not in the basic training loop.
- A shallow ReLU network computes continuous piecewise-linear functions with at most $D+1$ linear regions for width $D$ and parameters $\{ \theta_{d0},\theta_{d1},\phi_d,\phi_0\}$.
- The universal approximation theorem guarantees that wide shallow networks can approximate any continuous function on a compact domain to arbitrary precision, but it says nothing about learnability, sample efficiency, or width cost [1][2].
- Deep networks compose affine-plus-ReLU layers; each layer folds the previous representation and adds new joints, allowing up to $(D+1)^K$ linear regions with $3D+1+(K-1)D(D+1)$ parameters for scalar I/O.
- Width and depth both increase capacity; depth offers an exponential region advantage for specific hierarchical functions, at the cost of inheriting symmetries from shared lower layers.
- Good engineering practice pairs a capacity argument with an empirical check: count regions or parameters, then validate error on held-out data.

## Chapter exam

Pass bar: answer all questions closed-book, reproduce every formula, and run the code check; compare against [[AI/01_Courses/Understanding_Deep_Learning/00_Study_Plan|00 — Study plan]] Day 1.

### Question 1

Write the general equation of a shallow ReLU network mapping $x \in \mathbb{R}^{D_i}$ to $y \in \mathbb{R}^{D_o}$ with $D$ hidden units, and state the total parameter count.

> [!success]- Show solution
> **Answer:** $h_d = a[\theta_{d0} + \sum_{i=1}^{D_i}\theta_{di}x_i]$ and $y_j = \phi_{j0} + \sum_{d=1}^{D}\phi_{jd}h_d$. Parameters: hidden layer has $D(D_i+1)$ weights and biases; output layer has $D_o(D+1)$ weights and biases; total $D(D_i+1) + D_o(D+1)$.
>
> **Why:** Each hidden unit owns one bias and $D_i$ input weights; each output owns one bias and $D$ hidden weights. For scalar I/O this reduces to $2D + (D+1) = 3D+1$.

### Question 2

A shallow ReLU network has two hidden units with pre-activations $-2x+1$ and $x-2$, output weights $\phi_1=3$, $\phi_2=-2$, and output bias $\phi_0=4$. Determine the joints and the equation of each linear region.

> [!success]- Show solution
> **Answer:** Joints occur where $x=0.5$ and $x=2$. For $x<0.5$: both inactive, $y=4$, slope $0$. For $0.5\le x<2$: unit 1 active, $y=4+3(1-2x)=7-6x$, slope $-6$. For $x\ge2$: both active, $y=7-6x-2(x-2)=11-8x$, slope $-8$.
>
> **Why:** ReLU clipping changes at each pre-activation root; on each interval the active set is fixed, so the sum of active linear pieces is linear. Continuity holds at $x=0.5$ ($y=4$) and $x=2$ ($y=-5$).

### Question 3

Explain precisely what the universal approximation theorem does and does not guarantee. Name one reason a very wide shallow network may still fail in practice.

> [!success]- Show solution
> **Answer:** It guarantees that for any continuous function on a compact domain and any $\varepsilon>0$, some shallow network (with a suitable nonlinear activation and sufficiently many hidden units) achieves uniform error below $\varepsilon$. It does not guarantee that gradient descent finds those parameters, nor bound the required width, sample size, or compute. A high-dimensional function with strong interactions may require impractically large width, and poor conditioning may make optimization fail.
>
> **Why:** The theorem is an existence statement in function space [1][2]; optimization and statistics live outside its quantifiers.

### Question 4

For scalar input and output, derive the parameter count of a deep ReLU network with $K=3$ hidden layers of width $D=4$ and compute its maximum number of linear regions. Compare with the shallow width needed to attain the same number of regions.

> [!success]- Show solution
> **Answer:** Parameters: first hidden layer $2D=8$; two hidden-to-hidden layers each $D^2+D=20$, so $40$; output layer $D+1=5$; total $8+40+5=53$. The formula gives $3D+1+(K-1)D(D+1)=12+1+2\cdot4\cdot5=53$. Regions: $(D+1)^K=5^3=125$. A shallow network needs width $124$, which has $3(124)+1=373$ parameters.
>
> **Why:** Each subsequent hidden layer can multiply the number of linear regions of its input by at most $D+1$, while its weight matrix costs $D(D+1)$ parameters.

### Question 5

Sketch the computation of a 2-layer ReLU network on a 2D input and explain geometrically what the first and second hidden layers do to the input space.

> [!success]- Show solution
> **Answer:** Layer 1 divides $\mathbb{R}^2$ with affine lines into convex polygonal cells, with a linear function on each cell. The pre-activations of layer 2 are piecewise-linear functions that share the same joints; applying ReLU clips them and introduces additional joints along new lines where each layer-2 pre-activation crosses zero. The final linear combination produces a continuous piecewise-linear surface whose regions are convex polygons (interior) and are refined by each layer.
>
> **Why:** Composition of piecewise-linear maps creates new break lines in the folded coordinates; each break line can split existing cells, which is why depth grows region count multiplicatively.

### Question 6

A colleague says: "My shallow network has 1000 hidden units, so by the universal approximation theorem it can learn any function." Give two concrete counterarguments rooted in the geometry of linear regions.

> [!success]- Show solution
> **Answer:** First, with 1000 hidden units the network has at most 1001 linear regions along any 1D slice, no matter how the parameters are trained; targets with far more oscillations or fine structure are beyond its capacity. Second, in $D_i$ dimensions the regions are convex polytopes tied to hyperplane arrangements, so regions cannot freely encode arbitrary nonlinear interactions; a target whose regions are non-convex or hierarchical may need exponentially many units. Existence of some width for a fixed tolerance also does not imply 1000 is enough.
>
> **Why:** Width fixes an upper bound on regions and imposes convex-region geometry; both are stronger practical limits than the qualitative headline of the theorem.

### Question 7

Write a minimal PyTorch forward pass for a shallow ReLU network with 5 hidden units and a scalar output, then explain how you would numerically verify its number of linear regions.

> [!success]- Show solution
> **Answer:** `class Net(nn.Module): ... self.h = nn.Linear(1,5); self.o = nn.Linear(5,1); forward(x): return self.o(torch.relu(self.h(x)))`. To verify regions, sample a dense grid of $x$ with `requires_grad=True`, compute $y$ and $dy/dx$, group adjacent grid points with equal slope, and count transitions where the slope changes beyond a small tolerance.
>
> **Why:** A ReLU network is piecewise linear, so its derivative is piecewise constant; slope jumps occur exactly at active joint locations, and a dense grid with tolerance recovers the region count up to numerical precision.

## References

[1] **Cybenko, G. (1989).** *Approximation by superpositions of a sigmoidal function.* Mathematics of Control, Signals and Systems, 2(4), 303–314. https://doi.org/10.1007/BF02551274 — Original universal approximation theorem for sigmoidal shallow networks on compact domains.

[2] **Hornik, K., Stinchcombe, M., White, H. (1989).** *Multilayer feedforward networks are universal approximators.* Neural Networks, 2(5), 359–366. https://doi.org/10.1016/0893-6080(89)90020-8 — Generalized universal approximation to arbitrary squashing activations and multilayer feedforward networks.

[3] **Prince, S. J. D. (2023/2026).** *Understanding Deep Learning.* MIT Press. ISBN 978-0-262-04864-4, chapters 1–4. https://udlbook.com/ — Primary source: machine learning taxonomy, linear regression, shallow and deep piecewise-linear networks, folding, and region-count comparisons.

[4] **Goodfellow, I., Bengio, Y., Courville, A. (2016).** *Deep Learning.* MIT Press. ISBN 978-0-262-03561-3. https://www.deeplearningbook.org/ — Comprehensive textbook reference for machine learning foundations and neural network terminology.

**Next chapter:** Continue to [[AI/01_Courses/Understanding_Deep_Learning/01_Core_Architectures_And_Training/02_Loss_Functions_And_Maximum_Likelihood|02 — Loss functions and maximum likelihood]].
