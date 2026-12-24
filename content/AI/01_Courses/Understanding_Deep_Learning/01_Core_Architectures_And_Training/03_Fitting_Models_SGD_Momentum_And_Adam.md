---
type: course
domain: AI
level: intermediate
status: consolidated
sources:
  - "Prince, S. J. D. (2023/2026). Understanding Deep Learning. MIT Press. ISBN 978-0-262-04864-4, chapter 6."
  - "Kingma, D. P., Ba, J. (2014). Adam: A Method for Stochastic Optimization. arXiv:1412.6980."
  - "Loshchilov, I., Hutter, F. (2017). Decoupled Weight Decay Regularization. arXiv:1711.05101."
  - "Boyd, S., Vandenberghe, L. (2004). Convex Optimization. Cambridge University Press."
  - "Goodfellow, I., Bengio, Y., Courville, A. (2016). Deep Learning. MIT Press, chapter 8."
related:
  - "[[AI/01_Courses/Understanding_Deep_Learning/Understanding_Deep_Learning|Understanding deep learning — course index]]"
  - "[[AI/01_Courses/Understanding_Deep_Learning/01_Core_Architectures_And_Training/02_Loss_Functions_And_Maximum_Likelihood|02 — Loss functions and maximum likelihood]]"
  - "[[AI/01_Courses/Understanding_Deep_Learning/01_Core_Architectures_And_Training/04_Gradients_Backpropagation_And_Initialization|04 — Gradients, backpropagation, and initialization]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Deep_Learning_And_Autograd|Deep learning and autograd]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Mathematics_For_AI|Mathematics for AI]]"
  - "[[AI/99_Meta/AI_Glossary|AI Glossary]]"
tags:
  - ai
  - deep-learning
  - optimization
  - sgd
  - adam
  - course
created: 2026-12-24
updated: 2026-12-24
---

# 03 — Fitting models: SGD, momentum, and Adam

> Up: [[AI/01_Courses/Understanding_Deep_Learning/Understanding_Deep_Learning|Understanding deep learning]] · Theme: [[AI/01_Courses/Understanding_Deep_Learning/Understanding_Deep_Learning|Theme 1 — Core architectures and training]] · Prev: [[AI/01_Courses/Understanding_Deep_Learning/01_Core_Architectures_And_Training/02_Loss_Functions_And_Maximum_Likelihood|02 — Loss functions and maximum likelihood]] · Next: [[AI/01_Courses/Understanding_Deep_Learning/01_Core_Architectures_And_Training/04_Gradients_Backpropagation_And_Initialization|04 — Gradients, backpropagation, and initialization]]

> [!abstract] Abstract
> Training a neural network means minimizing a non-convex loss $L[\phi]$ by repeatedly stepping downhill. Gradient descent follows the exact gradient, but nonlinear models introduce local minima and saddle points, and stochastic gradient descent (SGD) computes noisy minibatch gradients that are cheaper per step and help escape poor stationary regions. Momentum accumulates a smoothed velocity that damps oscillations, Nesterov momentum evaluates gradients at the predicted next position, and Adam combines first- and second-moment estimates with bias correction and coordinate-wise normalization [1][2]. Decoupled weight decay (AdamW) fixes the mismatch between $L_2$ regularization and adaptive scaling [3], and modern training pairs these optimizers with warmup and cosine learning-rate schedules.

**In one sentence:** Gradient descent gives the direction, SGD supplies cheap noisy steps, momentum smooths them, and Adam rescales each coordinate using running moment estimates — with weight decay and learning-rate schedules tuned around that core.

**If you remember only one thing:** Every optimizer in this chapter is a small stateful update rule around the gradient; the important differences are which history is kept, how it is normalized, and whether regularization is coupled to the gradient or decoupled from it.

> [!info] New to optimization?
> Imagine descending a foggy mountain toward a valley. Full-batch gradient descent measures the exact slope at your feet; SGD samples a few nearby rocks to estimate the slope, which is faster but jittery. Momentum is a heavy ball that keeps rolling through small bumps and smooths zig-zags across narrow ravines, while Adam gives each direction its own step size so you move at a steady pace whether a direction is steep or flat.

```mermaid
flowchart LR
    G["Gradient on minibatch B_t"] --> M["First moment m_t: momentum"]
    G --> V["Second moment v_t: squared gradients"]
    M --> BC1["Bias correction: divide by 1 - beta^t"]
    V --> BC2["Bias correction: divide by 1 - gamma^t"]
    BC1 --> U["Update phi -= alpha * m_hat / (sqrt(v_hat) + eps)"]
    BC2 --> U
    U --> W["Optional AdamW decoupled decay phi *= (1 - alpha * lambda)"]
```

*Figure 1: The Adam/AdamW update pipeline. The gradient feeds two exponential moving averages; each average is bias-corrected by its own $(1-\beta^t)$ or $(1-\gamma^t)$ factor before the normalized step is applied. AdamW applies weight decay directly to the parameter rather than adding it to the gradient.*

## 1. Gradient descent

Given a loss $L[\phi]$ with parameters $\phi = [\phi_0, \phi_1,\dots,\phi_N]^\top$, gradient descent iterates two steps: compute the gradient vector and update opposite to it:

$$\frac{\partial L}{\partial \phi} = \begin{bmatrix}\frac{\partial L}{\partial\phi_0}\\ \vdots\\ \frac{\partial L}{\partial\phi_N}\end{bmatrix}, \qquad \phi \leftarrow \phi - \alpha\frac{\partial L}{\partial \phi}.$$

Here $\alpha > 0$ is the step size or learning rate, and the negative sign moves in the steepest downhill direction $-\partial L/\partial\phi$. The learning rate can be fixed or chosen at each iteration by a **line search** that tests several values of $\alpha$ and picks the one lowering the loss most. At a local minimum the gradient vanishes; in practice training stops when the gradient norm or the loss improvement falls below a threshold.

For a 1D linear regression model $f[x,\phi]=\phi_0+\phi_1 x$ with least-squares loss, the gradient decomposes as a sum over examples:

$$\frac{\partial L}{\partial\phi} = \sum_{i=1}^{I}\frac{\partial \ell_i}{\partial\phi}, \qquad \frac{\partial\ell_i}{\partial\phi} = \begin{bmatrix}2(\phi_0+\phi_1 x_i - y_i)\\ 2x_i(\phi_0+\phi_1 x_i - y_i)\end{bmatrix}.$$

Each term is the residual-weighted feature vector. This loss is convex, so every chord lies above the function and every downhill trajectory reaches the unique global minimum regardless of initialization [4]. A worked step: for $L(\phi)=\phi_0^2+\phi_1^2$, gradient $(2\phi_0,2\phi_1)$, starting at $(2,3)$ with $\alpha=0.1$, the first update gives $(2,3)-0.1(4,6)=(1.6,2.4)$ and the second gives $(1.6,2.4)-0.1(3.2,4.8)=(1.28,1.92)$.

## 2. Non-convex landscapes: local minima and saddle points

Neural network losses are non-convex. A compact visualization uses the two-parameter Gabor model:

$$f[x,\phi] = \sin[\phi_0 + 0.06\phi_1 x]\exp\!\left(-\frac{(\phi_0+0.06\phi_1 x)^2}{32.0}\right),$$

where $\phi_0$ shifts the oscillation center and $\phi_1$ stretches it. Its least-squares loss over a small training set has several local minima where the gradient is zero but the loss is higher than the global minimum, sometimes multiple global minima with distinct parameter values (non-identifiability), and saddle points where the gradient is zero while the surface curves upward in one direction and downward in another. Gradient descent initialized outside the global basin converges to whichever local minimum lies in its path, and the final destination is fully determined by the starting point; a stopping rule based only on small gradient norm can mistakenly halt near a saddle point.

> [!note] Formal definition
> **Stationary point classification.** At a point $\phi^*$ with $\nabla L(\phi^*)=0$, the Hessian $H=\nabla^2 L(\phi^*)$ determines the local geometry: all eigenvalues positive gives a local minimum, all negative a local maximum, and mixed signs a saddle point. The loss is **convex** if $L(\lambda u + (1-\lambda)v)\le \lambda L(u)+(1-\lambda)L(v)$ for all $u,v$ and $\lambda\in[0,1]$, in which case every local minimum is global.

High-dimensional saddles are especially common: it is much easier for a random critical point to have a mix of positive and negative curvature directions than for all eigenvalues to share a sign. Exact saddle points are measure zero, but exponentially flat regions near them can slow small-gradient methods, which is one reason stochastic noise helps.

## 3. Stochastic gradient descent

Stochastic gradient descent replaces the full gradient with the gradient of a randomly selected **minibatch** $B_t \subset \{1,\dots,I\}$:

$$\phi_{t+1} \leftarrow \phi_t - \alpha\sum_{i\in B_t}\frac{\partial \ell_i[\phi_t]}{\partial \phi}.$$

A single pass through all training examples is called an **epoch**; batches are typically drawn without replacement within an epoch and reshuffled each epoch. A batch of size one is pure online SGD, and a batch containing the whole dataset is full-batch gradient descent. Because each minibatch defines a different empirical loss, SGD can be viewed as deterministic descent on a loss that changes every step, while its expected gradient equals the full gradient (by linearity of expectation under uniform sampling). The gradient variance scales as $\sigma^2/|B|$ for i.i.d. examples, so larger batches reduce noise at the cost of more compute per step.

SGD has several practical advantages: each iteration is much cheaper; the added noise lets the trajectory jump out of shallow local minima and avoids stalling near saddles; and the noise itself often correlates with solutions that generalize well. SGD does not usually converge to an exact minimum; near a good solution the noise shrinks and iterates oscillate in a small basin. The learning rate is commonly reduced over training — **step decay** multiplies $\alpha$ by a constant factor every $N$ epochs — to explore broadly early and refine later.

> [!question]- Think first: You double the minibatch size from 32 to 64 under Prince's unnormalized-sum update rule. What happens to the expected step and to the gradient signal-to-noise ratio compared with the PyTorch mean-gradient convention?
> **Solution:** For the unnormalized sum, doubling the batch doubles the expected step magnitude (signal $\times 2$) while the gradient noise standard deviation grows only by $\sqrt{2}$, so the signal-to-noise ratio improves by $\sqrt{2}$; the learning rate must be rescaled to preserve step size. Under the mean-gradient convention, the expected direction is unchanged and the gradient variance is halved, so the signal-to-noise ratio also improves by $\sqrt{2}$.

## 4. Momentum and Nesterov accelerated momentum

**Momentum** adds a velocity state $m_t$ that accumulates a weighted average of past gradients:

$$m_{t+1} \leftarrow \beta m_t + (1-\beta)\sum_{i\in B_t}\frac{\partial\ell_i[\phi_t]}{\partial\phi}, \qquad \phi_{t+1}\leftarrow \phi_t - \alpha m_{t+1},$$

where $\beta \in [0,1)$ controls how much history is smoothed (typical values $0.9$ to $0.99$) and $\alpha$ is the learning rate. Unrolling the recursion shows that $m_{t+1}=(1-\beta)\sum_{k=0}^{t}\beta^{t-k}g_k$, a convex combination of all past gradients whose effective memory is about $1/(1-\beta)$ steps. If successive gradients align, the effective step is larger; if they alternate, as across a narrow ravine, the opposing terms cancel and oscillations damp out.

**Nesterov accelerated momentum** evaluates the gradient at the *look-ahead* point where momentum alone would take the parameters:

$$m_{t+1} \leftarrow \beta m_t + (1-\beta)\sum_{i\in B_t}\frac{\partial\ell_i[\phi_t - \alpha\beta m_t]}{\partial\phi}, \qquad \phi_{t+1}\leftarrow \phi_t - \alpha m_{t+1}.$$

The gradient term corrects the momentum prediction rather than reacting to the current point, which can reduce overshoot on curved valleys. In both variants the state adds one parameter-sized buffer, which is negligible compared with model memory for large networks.

## 5. Adam and AdamW

Gradient descent uses one scalar learning rate for all coordinates. When one direction has a much steeper gradient than another, the same $\alpha$ either makes slow progress along the flat direction or oscillates and diverges along the steep one. A simple fix is to normalize each coordinate by the magnitude of its gradient so every coordinate moves a fixed distance $\alpha$ in the downhill direction (the sign-SGD idea), which makes progress in all directions but bounces around minima and does not converge.

**Adaptive moment estimation (Adam)** combines momentum for both the gradient and its elementwise square [2]:

$$m_{t+1} = \beta m_t + (1-\beta)g_t, \qquad v_{t+1} = \gamma v_t + (1-\gamma)g_t^2, \qquad g_t = \frac{\partial L[\phi_t]}{\partial\phi}.$$

Because $m_0=v_0=0$, the early estimates are biased toward zero, especially for $\gamma$ close to $1$. Adam corrects this with time-dependent normalization:

$$\tilde m_{t+1} = \frac{m_{t+1}}{1-\beta^{t+1}}, \qquad \tilde v_{t+1} = \frac{v_{t+1}}{1-\gamma^{t+1}}, \qquad \phi_{t+1} = \phi_t - \alpha\frac{\tilde m_{t+1}}{\sqrt{\tilde v_{t+1}}+\epsilon}.$$

Here $\beta \in [0,1)$ (typically $0.9$) and $\gamma \in [0,1)$ (typically $0.999$) are decay rates for the two moments, $\epsilon$ (typically $10^{-8}$) prevents division by zero, and all operations except the scalar $\alpha$ are elementwise. The bias-corrected correction matters most during the first few steps: without it, the first update would be shrunk by roughly a factor $\beta$ in the numerator and $\sqrt{\gamma}\approx 0.03$ in the denominator, making early steps erratic. A worked first step with $g_1=2$, $\beta=0.9$, $\gamma=0.999$, $\alpha=0.01$, $\epsilon=10^{-8}$ gives $m_1=0.2$, $v_1=0.004$, $\tilde m_1=2.0$, $\tilde v_1=4.0$, and a first parameter move of $0.01\cdot 2.0/(\sqrt{4.0}+10^{-8})\approx 0.01$.

Despite its name, **weight decay** in Adam is not equivalent to $L_2$ regularization. Loshchilov and Hutter showed that adding $\frac{\lambda}{2}\|\phi\|^2$ to the loss couples the decay to the adaptive denominator: coordinates with large historical gradient magnitudes receive less decay, which is inconsistent with true weight decay [3]. They proposed **AdamW**, which decouples decay from the gradient step:

$$\phi_{t+1} = \phi_t - \alpha\big(\lambda\phi_t + \frac{\tilde m_{t+1}}{\sqrt{\tilde v_{t+1}}+\epsilon}\big) \quad\text{(equivalently, scale }\phi\text{ by }1-\alpha\lambda\text{ then take the Adam step)}.$$

AdamW is the default optimizer for most modern deep learning and large language model training, and the regularization interpretation is discussed in Theme 2 Chapter 01.

| Feature | SGD | SGD + momentum | Nesterov momentum | Adam | AdamW |
| --- | --- | --- | --- | --- | --- |
| State per parameter | none | velocity $m$ | velocity $m$ | $m$, $v$ | $m$, $v$ |
| Step scaling | global $\alpha$ | smoothed gradient | look-ahead gradient | per-coordinate normalized | normalized + decoupled decay |
| Memory overhead | $1\times$ params | $2\times$ params | $2\times$ params | $3\times$ params | $3\times$ params |
| Handles ill-conditioning | poorly | better | better | well | well |
| Removing $\beta,\gamma$ bias | not applicable | not applicable | not applicable | required | required |
| Decoupled weight decay | $\lambda\phi$ in loss | $\lambda\phi$ in loss | $\lambda\phi$ in loss | no | yes, $\lambda\phi$ outside gradient |
| Typical learning rate | $0.1$–$1.0$ | $0.01$–$0.1$ | $0.01$–$0.1$ | $10^{-4}$–$10^{-3}$ | $10^{-4}$–$10^{-3}$ |
| Common default | $\beta=0.9$ | $\beta=0.9$ | $\beta=0.9$ | $\beta=0.9,\gamma=0.999,\epsilon=10^{-8}$ | $\beta=0.9,\gamma=0.999,\epsilon=10^{-8}$ |

*Table 1: Optimizer comparison for fixed hyperparameters typical in deep learning. Learning-rate ranges are illustrative starting points; warmup and schedules move them during training.*

## 6. Learning-rate schedules

The book treats learning rate, batch size, and momentum coefficients as hyperparameters. Modern training adds explicit schedules. **Warmup** starts from a tiny rate and increases linearly over the first $T_w$ steps, which avoids early instability caused by large gradients and uncalibrated Adam variance estimates. **Cosine decay** then anneals the learning rate to a small minimum $\eta_{\min}$:

$$\eta_t = \eta_{\min} + \frac{1}{2}(\eta_{\max}-\eta_{\min})\left(1+\cos\frac{\pi(t-T_w)}{\max(1,T-T_w)}\right) \quad \text{for } t \ge T_w.$$

Here $\eta_{\max}$ is the peak learning rate, $T$ the total number of steps, and $T_w$ the warmup length. Step decay multiplies the rate by a constant factor every few epochs and remains a common simple alternative. Two practical notes: Adam is less sensitive to the *initial* learning rate than SGD for ill-conditioned losses, but it still benefits from warmup and decay at large scale; and scaling the learning rate with batch size is approximate, not a law, because optimizer dynamics also depend on the number of steps.

> [!warning] Production / technical rigor note
> Three Adam implementation traps recur in published code. First, epsilon placement differs between formulations ($\epsilon$ inside the denominator versus inside the square root); the original paper uses $\sqrt{\hat v}+\epsilon$ and this matters when gradients are tiny. Second, passing `weight_decay` to `torch.optim.Adam` applies coupled $L_2$-style decay through the gradient, whereas `torch.optim.AdamW` applies decoupled decay directly to parameters — switching between them silently changes the effective regularization. Third, in mixed precision, master weights and optimizer moments must stay in `float32`, and gradient clipping must occur before optimizer steps; otherwise overflow silently corrupts the moments.

## 7. Choosing and diagnosing an optimizer

A sensible default workflow is: start with AdamW at $\eta \approx 3\times10^{-4}$ with warmup and cosine decay for transformer-like models; use SGD with momentum and a higher learning rate when memory is tight, when the problem is well-conditioned, or when the generalization behavior of SGD is specifically wanted. Diagnose with loss curves: a loss that drops then spikes suggests instability from too high a learning rate or missing warmup; a loss that plateaus far above the target suggests too few steps, too small a model, or a learning-rate schedule that decayed too early; divergence to NaN suggests overflow, exploding gradients, bad initialization, or extreme class imbalance interacting with the loss.

```python
import torch
import torch.nn as nn

torch.manual_seed(0)

# 1) Ill-conditioned quadratic: compare SGD, momentum, Adam on z0^2 + 20*z1^2.
def quadratic(steps=200, lr=0.05, optimizer="sgd"):
    z = torch.tensor([5.0, 5.0], requires_grad=True)
    if optimizer == "sgd":
        opt = torch.optim.SGD([z], lr=lr)
    elif optimizer == "momentum":
        opt = torch.optim.SGD([z], lr=lr, momentum=0.9)
    else:
        opt = torch.optim.Adam([z], lr=lr)
    for _ in range(steps):
        opt.zero_grad()
        loss = z[0] ** 2 + 20.0 * z[1] ** 2
        loss.backward()
        opt.step()
    return loss.item(), z.detach().tolist()

for name in ("sgd", "momentum", "adam"):
    print(name, quadratic(optimizer=name))

# 2) Manual Adam first step and bias correction check.
phi = torch.tensor(1.0, requires_grad=True)
m = torch.zeros(1); v = torch.zeros(1)
beta, gamma, alpha, eps = 0.9, 0.999, 0.01, 1e-8
for t in range(1, 4):
    loss = (phi - 0.0) ** 2
    loss.backward()
    g = phi.grad.detach()
    m = beta * m + (1 - beta) * g
    v = gamma * v + (1 - gamma) * g ** 2
    m_hat = m / (1 - beta ** t)
    v_hat = v / (1 - gamma ** t)
    with torch.no_grad():
        phi -= alpha * m_hat / (torch.sqrt(v_hat) + eps)
    phi.grad.zero_()
    print(t, "g:", g.item(), "m_hat:", m_hat.item(), "v_hat:", v_hat.item(), "phi:", round(phi.item(), 5))

# 3) AdamW decoupled decay in PyTorch: weight_decay is applied outside the adaptive step.
model = nn.Linear(10, 1)
opt = torch.optim.AdamW(model.parameters(), lr=3e-4, weight_decay=0.01)
x, y = torch.randn(8, 10), torch.randn(8, 1)
for _ in range(5):
    opt.zero_grad()
    loss = nn.functional.mse_loss(model(x), y)
    loss.backward()
    opt.step()
print("final loss:", loss.item())
```

The quadratic result shows the motivation for both momentum and Adam: SGD crawls along the flat second coordinate, momentum accelerates along consistent directions, and Adam equalizes the progress across coordinates with different curvature. (Reduce the SGD learning rate further and it becomes stable; raise it and the steep coordinate oscillates or diverges.)

> [!question]- Think first: Why does Adam's bias correction divide by $1-\gamma^t$ with $\gamma=0.999$ but numerator by $1-\beta^t$ with $\beta=0.9$, and what happens to the first step if the denominator correction is omitted?
> **Solution:** The expected value of $v_t$ under a stationary gradient is $(1-\gamma^t)\mathbb{E}[g^2]$, so dividing by $(1-\gamma^t)$ makes it unbiased; the same holds for $m_t$ with $1-\beta^t$. Without denominator correction at $t=1$, $\sqrt{v_1}=\sqrt{0.001}\,|g_1|\approx 0.0316|g_1|$ while $m_1=0.1 g_1$, so the first step is about three times larger than intended and directionally noisy; with both corrections $\tilde m_1=g_1$ and $\sqrt{\tilde v_1}=|g_1|$ the step is exactly $\alpha\,\mathrm{sign}(g_1)$.

## Key takeaways

- Gradient descent updates $\phi\leftarrow\phi-\alpha\nabla L(\phi)$; convex losses guarantee convergence to a global minimum, while neural network losses are non-convex.
- Non-convex landscapes contain local minima, multiple non-identifiable minima, and saddle points; small gradient norm alone is not proof of a good minimum.
- SGD uses minibatch gradients whose expectation equals the full gradient but whose noise helps escape shallow minima and saddles and lowers cost per step.
- Momentum accumulates an exponential moving average of gradients with effective horizon $1/(1-\beta)$; Nesterov evaluates the gradient at the momentum look-ahead point.
- Adam tracks first and second moments, bias-corrects both, and normalizes each coordinate; its first bias-corrected step has magnitude $\approx\alpha$ per coordinate.
- AdamW decouples weight decay from the adaptive gradient step, unlike $L_2$ regularization coupled through the loss [3].
- Warmup followed by cosine or step decay stabilizes early training and refines late training; default hyperparameters are starting points, not guarantees.
- Step size, batch size, and schedules are hyperparameters selected on validation data, not learned from training gradients.

## Chapter exam

Pass bar: answer all questions closed-book, derive each update rule, and run the optimizer comparison; compare against [[AI/01_Courses/Understanding_Deep_Learning/00_Study_Plan|00 — Study plan]] Days 3–4.

### Question 1

Derive two gradient-descent steps for $L(\phi)=\phi_0^2+10\phi_1^2$ starting from $(1,1)$ with $\alpha=0.1$. What happens if $\alpha=0.12$?

> [!success]- Show solution
> **Answer:** Gradient is $(2\phi_0,20\phi_1)$. Step 1: $(1,1)-0.1(2,20)=(0.8,-1.0)$. Step 2: $(0.8,-1.0)-0.1(1.6,-20)=(0.64,1.0)$. The second coordinate alternates sign with constant magnitude because the update factor is $|1-20\alpha|=1$; with $\alpha=0.12$ the factor is $|1-2.4|=1.4$, so that coordinate oscillates with growing magnitude and diverges.
>
> **Why:** On a quadratic, each eigen-direction follows $\phi_{t+1}=(1-\alpha\lambda)\phi_t$; stability requires $0<\alpha\lambda<2$, so the step size is limited by the largest curvature.

### Question 2

SGD uses a minibatch $B$ drawn uniformly. Prove that the expected minibatch gradient equals the full-batch gradient, and explain why individual steps may still go uphill.

> [!success]- Show solution
> **Answer:** With loss $L(\phi)=\sum_{i=1}^{I}\ell_i(\phi)$, the minibatch gradient is $g_B=\sum_{i\in B}\nabla\ell_i$. Drawing a subset of fixed size uniformly, each index appears with probability $|B|/I$, so $\mathbb{E}[g_B]=(|B|/I)\sum_i\nabla\ell_i=(|B|/I)\nabla L$. Individual realizations can point uphill with respect to $L$ because a small subset may over-weight examples whose local gradient opposes the global direction.
>
> **Why:** Linearity of expectation gives unbiasedness without independence assumptions on the individual gradients beyond the sampling scheme; variance, not bias, is what makes trajectories stochastic.

### Question 3

Contrast the two common momentum conventions under a constant gradient $g$ with $\beta=0.9$: the normalized EMA $m_{t+1}=\beta m_t+(1-\beta)g$ and the unnormalized accumulator $v_{t+1}=\beta v_t+g$. Derive each steady-state update and explain the practical consequence for porting hyperparameters.

> [!success]- Show solution
> **Answer:** Normalized EMA: $m_t=(1-\beta^t)g\to g$, so $\phi\leftarrow\phi-\alpha m$ approaches step $-\alpha g$, the same steady-state step as plain SGD. Unnormalized accumulator: $v_t=\frac{1-\beta^t}{1-\beta}g\to \frac{1}{1-\beta}g=10g$, so $\phi\leftarrow\phi-\alpha v$ approaches step $-\alpha g/(1-\beta)= -10\alpha g$, a $10\times$ larger effective learning rate. Porting hyperparameters between a codebase using one convention and the other without rescaling $\alpha$ changes the effective step by $1/(1-\beta)$ and commonly causes divergence.
>
> **Why:** Both store the same geometric weighting of past gradients; the difference is whether the weights sum to one. The normalized EMA keeps step magnitude comparable to $\alpha g$; the unnormalized accumulator amplifies sustained aligned gradients by the memory horizon $1/(1-\beta)$.

### Question 4

Compute the first two Adam steps for a scalar parameter starting at $\phi_0=0$ with losses giving $g_1=4$, $g_2=-2$, using $\beta=0.9$, $\gamma=0.999$, $\alpha=0.01$, $\epsilon=10^{-8}$. Show all bias-corrected quantities.

> [!success]- Show solution
> **Answer:** Step 1: $m_1=0.4$, $v_1=0.016$, $\tilde m_1=0.4/0.1=4$, $\tilde v_1=0.016/0.001=16$, $\phi_1=0-0.01\cdot4/(\sqrt{16}+10^{-8})=-0.01$. Step 2: $m_2=0.9(0.4)+0.1(-2)=0.16$, $v_2=0.999(0.016)+0.001(4)=0.019984$, $\tilde m_2=0.16/(1-0.81)=0.8421$, $\tilde v_2=0.019984/(1-0.998001)\approx 10.0$, $\phi_2=-0.01-0.01\cdot0.8421/(\sqrt{10}+10^{-8})\approx-0.012663$.
>
> **Why:** Bias correction removes the zero-initialized shrinking of both moments; note the second denominator $\tilde v_2$ reflects one large gradient and one smaller one, heavily damping the negative step relative to step 1.

### Question 5

Explain the difference between adding $\frac{\lambda}{2}\|\phi\|^2$ to the loss under Adam and using AdamW. Why does the distinction matter more for coordinates with different gradient scales?

> [!success]- Show solution
> **Answer:** With coupled $L_2$, the gradient becomes $g+\lambda\phi$, so the decay contribution enters $m$ and $v$ and is divided by $\sqrt{\tilde v}+\epsilon$. Coordinates with large historical gradient scale therefore receive relatively smaller decay, and coordinates with tiny gradients can receive almost no decay or unstable decays. AdamW instead applies the decay as a multiplicative factor $(1-\alpha\lambda)$ directly to every parameter, independent of gradient magnitudes, which matches the intent of weight decay and removes the interaction with adaptive scaling.
>
> **Why:** Adaptive optimization rescales the gradient coordinate-wise; anything added inside the gradient inherits that rescaling, while decoupled decay stays uniform across coordinates.

### Question 6

A training run diverges after a fast initial decrease despite using AdamW with $\eta=3\times10^{-3}$, and the loss becomes NaN at step ~500. List four concrete fixes in priority order and the diagnostic signal for each.

> [!success]- Show solution
> **Answer:** (1) Lower the peak learning rate or add linear warmup over 1–5% of steps; signal: loss spikes only after early decreases or gradients grow before warmup completes. (2) Add gradient-norm clipping (for example max norm 1.0) and log the gradient norm; signal: intermittent huge gradient bursts. (3) Raise epsilon to $10^{-6}$–$10^{-5}$ or predict log-variance with clamping in heteroscedastic losses; signal: division by near-zero $\sqrt{\tilde v}$ or variance collapse. (4) Audit mixed-precision overflow and ensure optimizer states and loss scaling are in `float32`; signal: NaN appears immediately after loss scaling or in specific layers.
>
> **Why:** AdamW normalizes by an estimated gradient magnitude, so uncalibrated early estimates and rare huge batches create large coordinate steps; warmup, clipping, epsilon, and precision hygiene each target a distinct failure mechanism.

### Question 7

Design a learning-rate schedule for fine-tuning a pretrained model for 10,000 steps: describe warmup, peak, decay shape, and why each phase exists.

> [!success]- Show solution
> **Answer:** Use linear warmup from $0$ to $\eta_{\max}$ over the first 300–500 steps (3–5% of total) so Adam's early moment estimates and any randomly initialized head stabilize. Hold or transition smoothly at peak until warmup ends, then cosine-decay to $\eta_{\min}\approx 0.1\eta_{\max}$ over the remaining steps. The warmup prevents early destructive updates to pretrained weights; the cosine decay gradually reduces noise and lets the model settle. If training is short, use a smaller number of warmup steps and a higher initial proportion of peak; monitor validation loss to detect premature decay.
>
> **Why:** Warmup and decay address different time scales: early update magnitude and late noise precision. Choosing $T_w$ and $\eta_{\min}$ trades stability against total progress and final fine-tuning quality.

## References

[1] **Prince, S. J. D. (2023/2026).** *Understanding Deep Learning.* MIT Press. ISBN 978-0-262-04864-4, chapter 6. — Primary source: gradient descent, line search, convex versus non-convex losses, local minima and saddle points, SGD, momentum, Nesterov momentum, Adam, and hyperparameters.

[2] **Kingma, D. P., Ba, J. (2014).** *Adam: A Method for Stochastic Optimization.* arXiv:1412.6980. https://arxiv.org/abs/1412.6980 — Introduces Adam's first and second moment estimates with bias correction and coordinate-wise adaptive steps.

[3] **Loshchilov, I., Hutter, F. (2017).** *Decoupled Weight Decay Regularization.* arXiv:1711.05101. https://arxiv.org/abs/1711.05101 — Shows that $L_2$ regularization and weight decay diverge under adaptive optimizers and introduces AdamW with decoupled decay.

[4] **Boyd, S., Vandenberghe, L. (2004).** *Convex Optimization.* Cambridge University Press. ISBN 978-0-521-83378-3. — Reference for convexity, gradients, Hessians, and convergence analysis of gradient methods. https://web.stanford.edu/~boyd/cvxbook/

[5] **Goodfellow, I., Bengio, Y., Courville, A. (2016).** *Deep Learning.* MIT Press. ISBN 978-0-262-03561-3, chapter 8. — Optimization background including conditioning, stochastic gradients, and momentum methods. https://www.deeplearningbook.org/

**Next chapter:** Continue to [[AI/01_Courses/Understanding_Deep_Learning/01_Core_Architectures_And_Training/04_Gradients_Backpropagation_And_Initialization|04 — Gradients, backpropagation, and initialization]].
