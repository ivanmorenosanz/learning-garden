---
type: course
domain: AI
level: intermediate
status: consolidated
sources:
  - "Simon J. D. Prince, Understanding Deep Learning (MIT Press, 2023/2026), Chapters 8–9"
  - "Belkin et al. (2018) — Reconciling modern machine learning practice and the bias-variance trade-off"
  - "Nakkiran et al. (2019) — Deep Double Descent: Where Bigger Models and More Data Hurt"
  - "Loshchilov & Hutter (2017) — Decoupled Weight Decay Regularization"
  - "Srivastava et al. (2014) — Dropout: A Simple Way to Prevent Neural Networks from Overfitting"
related:
  - "[[AI/02_Atomic_Concepts/01_Foundations/Deep_Learning_Theory_Double_Descent_And_Generalization|Deep learning theory: double descent and generalization]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Deep_Learning_And_Autograd|Deep learning and autograd]]"
  - "[[AI/01_Courses/Understanding_Deep_Learning/01_Core_Architectures_And_Training/04_Gradients_Backpropagation_And_Initialization|04 — Gradients, backpropagation, and initialization]]"
tags:
  - ai
  - deep-learning
  - understanding-deep-learning
  - generalization
  - double-descent
  - regularization
created: 2026-12-24
updated: 2026-12-24
---

# 01 — Performance, double descent, and regularization

> Up: [[AI/01_Courses/Understanding_Deep_Learning/Understanding_Deep_Learning|Understanding Deep Learning]] · Theme: [[AI/01_Courses/Understanding_Deep_Learning/Understanding_Deep_Learning#Theme 2 — Generalization and modern architectures|02 — Generalization and modern architectures]] · Prev: [[AI/01_Courses/Understanding_Deep_Learning/01_Core_Architectures_And_Training/04_Gradients_Backpropagation_And_Initialization|04 — Gradients, backpropagation, and initialization]] · Next: [[AI/01_Courses/Understanding_Deep_Learning/02_Generalization_And_Modern_Architectures/02_Convolutional_And_Residual_Networks|02 — Convolutional and residual networks]]

> [!abstract] Abstract
> A neural network with enough capacity can drive its training error to zero while still failing on held-out data, so measuring generalization requires a separate test set and a careful decomposition of expected error into noise, bias, and variance [1]. Classical statistics predicts a U-shaped bias–variance trade-off, yet modern over-parameterized networks exhibit double descent: test error falls, rises near the interpolation threshold, and then falls again as capacity grows [1][2]. The book separates explicit regularization (L2 weight decay with its Bayesian MAP reading) from the implicit regularization of gradient descent and stochastic gradient descent, and surveys practical heuristics including early stopping, ensembling, dropout, label smoothing, augmentation, and transfer learning [1][5]. This chapter develops the exact decomposition, the double-descent mechanism, decoupled weight decay, and diagnostics for choosing regularization in real training pipelines.

**In one sentence:** Generalization is the gap between what a model fits and what it can predict on new data, shaped by an additive error decomposition, the double-descent geometry of over-parameterization, and an interplay of explicit and implicit regularizers.

**If you remember only one thing:** Do not choose capacity or regularization from training loss alone; use a validation set, understand whether you sit in the under- or over-parameterized regime, and remember that SGD, weight decay, dropout, and Ensembling each bias the optimization toward different solutions.

> [!info] New to generalization and regularization?
> Imagine studying for an exam by memorizing every practice problem you can find. Perfect recall on the practice set proves nothing about a new problem: you have fit the surface quirks, not the underlying rule. A small amount of deliberate simplification (ignoring tiny details), studying from multiple mock exams, or averaging several students' answers all help because they stop you from contorting your knowledge to fit one specific sheet of examples. Modern large models are paradoxically good at this: with far more parameters than examples they can memorize the training set and still generalize, because the way they fill the gaps between observed points is smooth rather than erratic.

```mermaid
flowchart LR
    Data["Dataset"] --> Train["Training set: fit parameters"]
    Data --> Val["Validation set: choose hyperparameters"]
    Data --> Test["Test set: estimate true performance"]
    Train --> Model["Trained model"]
    Val --> Model
    Model --> Perf["Test error = noise + bias^2 + variance (regression)"]
    Model --> DD["Double descent curve: under-parameterized, critical, over-parameterized"]
    Perf --> Reg["Regularization: explicit, implicit, heuristics"]
    DD --> Reg
```

*Figure 1: The measurement and regularization loop. Parameters are fit on the training set, hyperparameters are selected on a validation set, and final performance is estimated once on a test set; regularization acts on the solution selected in either the under- or over-parameterized regime.*

## 1. Measuring performance: training error is not generalization

The training set loss measures how well a model fits the examples it saw; the test set loss estimates how well it predicts unseen examples drawn from the same distribution. In the book's MNIST-1D example, a two-hidden-layer network reduces training error to zero, yet test error plateaus near 40% and test loss starts increasing after roughly 1,500 steps because the softmax pre-activations become increasingly confident about wrong predictions [1].

The gap between training and test performance defines the generalization gap. Three ingredients determine it: the inherent uncertainty of the task (noise), the mismatch between the model family and the true function (bias), and the sensitivity of the fitted model to the particular training sample (variance) [1].

> [!note] Formal definition — Generalization gap
> For a model $f_\phi$ trained on $I$ examples $\mathcal{D} = \{(\mathbf{x}_i, y_i)\}_{i=1}^{I}$ and a loss $\ell$, the empirical training risk $\hat{R}_{\text{train}}(\phi) = \frac{1}{I}\sum_{i=1}^{I}\ell(f_\phi(\mathbf{x}_i), y_i)$ estimates the expected risk $R(\phi) = \mathbb{E}_{(\mathbf{x},y)\sim P}[\ell(f_\phi(\mathbf{x}), y)]$. The generalization gap is $R(\phi) - \hat{R}_{\text{train}}(\phi)$ evaluated on an independent test sample.
>
> - $\hat{R}_{\text{train}}$: average loss on the observed training examples.
> - $R$: expected loss under the data-generating distribution $P$.
> - The gap can be negative on a finite sample but is non-negative in expectation over independent draws of training and test data.

**Bad:** selecting the number of layers and learning rate by the lowest test error, then reporting that same test error as an unbiased estimate.

**Good:** split data into training, validation, and test subsets; select hyperparameters on validation, retrain or keep the selected model, and touch the test set once for the final estimate [1].

## 2. The noise–bias–variance decomposition

Consider 1D regression with additive noise of variance $\sigma^2$: for an input $x$, $y[x] = \mu[x] + \epsilon$ where $\mathbb{E}[\epsilon] = 0$ and $\mathbb{E}[\epsilon^2] = \sigma^2$. The book adds and subtracts $\mu[x]$ in the squared error and then averages over the training-set draw $\mathcal{D}$ to obtain the decomposition [1].

> [!note] Formal definition — Expected squared-error decomposition
> With $f_\phi$ learned from a random training set $\mathcal{D}$ and $\bar{f}(x) = \mathbb{E}_{\mathcal{D}}[f_\phi(x)]$, the expected test loss at $x$ is
>
> $$\mathbb{E}_{\mathcal{D},y}\!\left[\bigl(f_\phi(x) - y[x]\bigr)^2\right] = \underbrace{\mathbb{E}_{\mathcal{D}}\!\left[\bigl(f_\phi(x) - \bar{f}(x)\bigr)^2\right]}_{\text{variance}} + \underbrace{\bigl(\bar{f}(x) - \mu[x]\bigr)^2}_{\text{bias}^2} + \underbrace{\sigma^2}_{\text{noise}}.$$
>
> - $f_\phi(x)$: prediction of the model trained on a particular sample $\mathcal{D}$.
> - $\bar{f}(x)$: expected prediction over all possible training sets of the same size.
> - $\mu[x]$: conditional mean of the target given $x$.
> - $\sigma^2$: irreducible noise variance; variance is the model's instability across training sets; bias$^2$ is the systematic gap between the average model and the truth.

This decomposition is exact for squared loss and additive noise. For cross-entropy and classification it is approximate in form and can even behave counter-intuitively, because increasing variance can push a biased decision boundary across the correct side of the threshold in some regions [1]. The decomposition also adds, not multiplies, so a huge variance term cannot be hidden by a small bias term when $\sigma^2$ is fixed.

A worked numeric example makes the trade-off concrete. Suppose at a point $x$ the true mean is $\mu = 0.50$, the model family has average prediction $\bar{f} = 0.58$ (so bias $= 0.08$ and bias$^2 = 0.0064$), predictions across training sets have standard deviation $0.14$ (so variance $= 0.0196$), and the observation noise has standard deviation $0.10$ (so noise $= 0.0100$). The expected squared error is $0.0064 + 0.0196 + 0.0100 = 0.0360$.

> [!question]- Think first: If adding hidden units decreases bias but doubles variance at a fixed training-set size, when can test error still improve?
> **Solution:** Test error improves only if the reduction in bias$^2$ exceeds the increase in variance. This is exactly the classical U-curve: capacity helps while bias dominates and hurts once variance dominates. In the over-parameterized regime, the variance term need not keep increasing monotonically because the implicit bias of the optimizer picks smoother interpolating solutions.

## 3. The classical bias–variance trade-off

Adding training data almost always reduces variance: the average over many independent samples washes out idiosyncratic noise and samples the input space more densely [1]. Increasing capacity, such as adding hidden units or layers, reduces bias because the model can represent more complex functions, but with a fixed number of data points the fitted function can also contort itself to match noise, which increases variance [1].

The book's piecewise-linear toy model with $D$ hidden units has $D$ linear regions; as $D$ grows from three toward ten, the fit to a quasi-sinusoidal truth improves, but the three fitted curves from three datasets diverge more from each other. Figure 8.9 numerically confirms that the sum of bias$^2$ and variance is minimized at capacity four for that dataset [1].

*Table 1: Classical remedies and which error term they target.*

| Intervention | Primary effect | Cost / risk | When to use |
|---|---|---|---|
| More training data | Lowers variance | Data collection cost | Always preferred when labels are obtainable |
| Increase capacity | Lowers bias, raises variance | Overfitting at critical capacity | Under-parameterized models with high bias |
| Increase explicit regularization | Lowers variance, may raise bias | Underfitting for large $\lambda$ | High-variance fits, many parameters |
| Reduce noise / fix labels | Lowers irreducible noise | Label-quality audits | Noisy or mislabeled targets |
| Early stopping | Trims effective capacity along the trajectory | Needs validation monitoring | Classical training where validation error rises |

## 4. Double descent: the modern regime

When the authors repeat the capacity sweep on MNIST-1D with 10,000 examples, test error does not rise monotonically after the classical minimum: it keeps decreasing with capacity. With 15% randomized labels, test error first follows the classical U-shape, peaks near the interpolation threshold where the parameter count is close to the number of examples, and then falls again, ultimately beating the under-parameterized minimum. This is double descent [1][2].

```mermaid
flowchart LR
    A["Under-parameterized<br/>high bias, low variance"] --> B["Critical regime<br/>parameters ~ examples<br/>test error peak"]
    B --> C["Over-parameterized<br/>zero training error<br/>smooth interpolation"]
    C --> D["Test error improves<br/>with more capacity or data"]
```

*Figure 2: Three regimes of double descent. The first descent follows the classical bias–variance trade-off; the critical regime near the interpolation threshold produces a peak; the second descent occurs once the model is over-parameterized and interpolates smoothly between sparse data points.*

Belkin et al. show the phenomenon for two-layer networks and random features, and Nakkiran et al. document it across modern architectures, datasets, optimizers, and even training epochs (epoch-wise double descent) [2][3]. The mechanism is still debated, but the book offers a geometric explanation: in high dimensions training points are extremely sparse (the curse of dimensionality), and a model with just enough capacity to interpolate them must contort itself, whereas extra capacity lets it choose smoother interpolants [1]. Which interpolant is chosen depends on the optimizer's inductive bias and initialization, so regularization in the broadest sense includes the optimization algorithm itself.

> [!warning] Production / technical rigor note
> Double descent implies a counter-intuitive warning: in the over-parameterized regime, increasing training data toward the model's effective capacity can temporarily *worsen* test performance by moving the operating point toward the critical peak [1]. Also, "capacity" is not the raw parameter count but the effective capacity: the largest number of samples for which a given architecture and optimizer reach zero training error [3]. Report effective capacity alongside parameter counts when diagnosing scaling behavior.

With the double-descent curve and its capacity warning established, test the mechanism behind the second descent.

> [!question]- Think first: Why can a larger model with zero training error still generalize better than a smaller interpolating model?
> **Solution:** Both models achieve zero training loss, so the difference lies in how they behave between training points. Extra parameters allow smoother interpolation and the initialization plus finite-step optimizer bias the solution toward smoother functions; the smaller model is forced to bend sharply through every point. However, a poorly chosen optimizer or heavy label noise can make the critical peak severe, so smoothness is not automatic.

## 5. Hyperparameter selection and validation

Model and algorithm hyperparameters include depth, width, kernel choices, learning rate, batch size, weight decay, and training duration. They are selected empirically by training on the training set, evaluating on a validation set, and reserving the test set for a final unbiased estimate [1]. When data are scarce, $k$-fold cross-validation partitions the training and validation data into $K$ folds, trains on $K-1$, validates on the held-out fold, averages validation performance across folds, and evaluates the chosen hyperparameters on a separate test set [1].

## 6. Explicit regularization and weight decay

Explicit regularization adds a penalty $\lambda g(\phi)$ to the empirical loss:

$$\hat{\phi} = \arg\min_\phi \left[\sum_{i=1}^{I}\ell_i(\mathbf{x}_i, y_i) + \lambda\, g(\phi)\right].$$

- $\phi$: all trainable parameters.
- $\ell_i$: per-example loss.
- $g(\phi)$: scalar penalty that grows as parameters become less preferred.
- $\lambda \ge 0$: regularization strength balancing data fit against the prior.

From a probabilistic viewpoint, maximizing the posterior $\Pr(\phi)\prod_i \Pr(y_i\mid \mathbf{x}_i,\phi)$ equals minimizing the negative log-likelihood plus $-\log\Pr(\phi)$; hence $\lambda g(\phi) = -\log\Pr(\phi)$ [1]. L2 regularization uses $g(\phi) = \sum_j \phi_j^2$, which corresponds to a zero-mean Gaussian prior, encourages small weights, and produces smoother output functions. For neural networks it is usually applied to weights but not biases, where it is called weight decay [1].

In modern optimizers, L2 regularization in the loss and true weight decay differ under adaptive gradient updates. Loshchilov and Hutter show that decoupling the weight decay from the gradient-based adaptive update (AdamW) yields better regularization behavior than L2-in-the-loss Adam [4].

```python
import torch
import torch.nn as nn

# Explicit L2 in the loss (coupled with Adam's adaptive updates)
model = nn.Sequential(nn.Linear(40, 100), nn.ReLU(), nn.Linear(100, 10))
optimizer = torch.optim.Adam(model.parameters(), lr=3e-4, weight_decay=0.0)

def train_step(x, y, lam=1e-2):
    logits = model(x)
    data_loss = nn.functional.cross_entropy(logits, y)
    l2 = sum((p ** 2).sum() for name, p in model.named_parameters() if name.endswith("weight"))
    loss = data_loss + lam * l2
    optimizer.zero_grad()
    loss.backward()
    optimizer.step()
    return loss.item()

# Decoupled weight decay (AdamW): decay is applied directly to weights, not gradients
adamw = torch.optim.AdamW(model.parameters(), lr=3e-4, weight_decay=1e-2)
```

> [!warning] Production / technical rigor note
> Do not apply weight decay to normalization parameters or biases without a deliberate reason; shrinking a LayerNorm/BatchNorm scale toward zero can destroy representational capacity. Also note that with AdamW, `weight_decay` scales with the learning rate, so sweeps over learning rate and weight decay are coupled; evaluate them jointly.

## 7. Implicit regularization of gradient descent and SGD

Gradient descent with a finite step size does not follow the continuous gradient flow exactly. For infinitesimal steps the parameter evolution is $d\phi/dt = -\partial L/\partial\phi$; for step size $\alpha$, expanding the discrete update shows that it behaves like continuous descent on a modified objective [1]:

$$\tilde{L}_{\mathrm{GD}}[\phi] = L[\phi] + \frac{\alpha}{4}\left\|\frac{\partial L}{\partial \phi}\right\|^2.$$

For stochastic gradient descent with $B$ batches, whose batch losses are $L_b$, the modified objective adds one more term:

$$\tilde{L}_{\mathrm{SGD}}[\phi] = L[\phi] + \frac{\alpha}{4}\left\|\frac{\partial L}{\partial \phi}\right\|^2 + \frac{\alpha}{4B}\sum_{b=1}^{B}\left\|\frac{\partial L_b}{\partial \phi} - \frac{\partial L}{\partial \phi}\right\|^2.$$

- $\alpha$: learning rate / step size.
- $\partial L/\partial \phi$: full-dataset gradient.
- $\partial L_b/\partial \phi$: gradient on batch $b$.
- The first extra term discourages steep regions (large gradient norm); the second discourages directions where different batches disagree (large gradient variance).

These terms vanish at exact stationary points but reshape the trajectory and can select different minima in over-parameterized networks. They help explain the observation that full-batch GD often generalizes better with larger step sizes and that smaller batch SGD often generalizes better than large-batch SGD [1].

## 8. Practical heuristics that improve generalization

**Early stopping** halts training when validation performance stops improving. Because weights start small, limiting training time resembles L2 regularization and reduces effective complexity; it requires only one training run with periodic validation checks and parameter checkpoints [1].

**Ensembling** averages predictions (or pre-softmax activations for classification) from multiple models trained with different initializations, bootstrap resamples (bagging), or hyperparameters. Independent errors cancel, and averaging is especially helpful in regions far from training data where individual models disagree [1].

**Dropout** randomly clamps a fraction $p$ (often 50%) of hidden units to zero at each SGD iteration, effectively training a different thinned network each step and discouraging co-adaptation and unnecessary kinks [1][5]. At test time the standard weight-scaling rule multiplies outgoing weights by $1-p$; Monte Carlo dropout instead averages several stochastic forward passes and approximates a Bayesian ensemble.

```python
import torch
import torch.nn as nn

class DropoutMLP(nn.Module):
    def __init__(self, d_in=40, d_hidden=100, d_out=10, p=0.5):
        super().__init__()
        self.net = nn.Sequential(
            nn.Linear(d_in, d_hidden), nn.ReLU(), nn.Dropout(p),
            nn.Linear(d_hidden, d_hidden), nn.ReLU(), nn.Dropout(p),
            nn.Linear(d_hidden, d_out),
        )

    def forward(self, x):
        return self.net(x)  # nn.Dropout handles train/eval scaling automatically

model = DropoutMLP()
model.train()
out_train = model(torch.randn(8, 40))
model.eval()
out_eval = model(torch.randn(8, 40))
```

**Input and weight noise** smooth the learned function; noise on inputs is related to penalizing the Jacobian of outputs with respect to inputs, while noise on weights drives solutions toward wide, flat minima. **Label smoothing** replaces the one-hot target with probability $1-\rho$ on the true class and $\rho/(K-1)$ on each other class, discouraging overconfident logits [1]. **Mixup** extends input-space regularization by training on convex combinations of examples and their soft labels; it is a modern relative of noise and augmentation methods.

## 9. Transfer learning, multi-task learning, and self-supervision

**Transfer learning** pre-trains a network on a data-rich secondary task and adapts it to the target task by replacing the final layer(s) and either freezing the backbone or fine-tuning all parameters [1]. It acts as a good initialization over parameters learned from related structure.

**Multi-task learning** trains one shared body on several tasks simultaneously (for example segmentation, depth, and captioning from an image), so shared representations absorb common structure [1]. **Self-supervised learning** manufactures labels from unlabeled data: generative methods mask parts of the input and predict them, while contrastive methods learn representations by comparing related and unrelated pairs [1]. **Data augmentation** expands the dataset with label-preserving transformations such as crops, flips, color perturbs, or synonym substitution, enforcing invariance to irrelevant variation [1].

> [!question]- Think first: You have a small labeled dataset and a large unlabeled corpus. Why might generative self-supervision plus transfer learning beat heavy dropout on the small dataset alone?
> **Solution:** Dropout only regularizes capacity against the tiny labeled set, capping achievable accuracy. Self-supervision first learns reusable features from the large corpus and transfer learning reuses them as an initialization, effectively increasing the data the representation has seen. Dropout can still be combined with fine-tuning to control variance during the target task.

## Key takeaways

- Training error alone never proves generalization; use a separate validation set to choose hyperparameters and a held-out test set for the final estimate.
- For squared-loss regression with additive noise, expected test error decomposes additively into variance, bias$^2$, and irreducible noise; more data reduces variance and more capacity reduces bias but can raise variance.
- Double descent has three regimes: under-parameterized, critical near the interpolation threshold, and over-parameterized where test error improves again; effective capacity depends on architecture, optimizer, and training length.
- Explicit L2 regularization corresponds to a Gaussian prior; decoupled weight decay (`AdamW`) regularizes differently from L2-in-the-loss under adaptive optimizers.
- Finite-step gradient descent and stochastic gradient descent are themselves regularizers through gradient-norm and batch-gradient-variance penalties.
- Early stopping, ensembling, dropout, label smoothing, input/weight noise, and augmentation each bias training toward smoother or more robust functions; combine them deliberately rather than blindly.
- Transfer learning, multi-task learning, and self-supervised pretraining exploit related or unlabeled data to reduce variance when labeled targets are scarce.

## Chapter exam

Pass bar: complete every question below without consulting the notes; this exam aligns with the §5 solo pass standard in [[AI/01_Courses/Understanding_Deep_Learning/00_Study_Plan|00_Study_Plan]].

### Question 1

A regression model has bias$^2 = 0.02$, variance $= 0.03$, and irreducible noise $= 0.01$ at a test point. You can either double the training set (variance drops to $0.015$) or switch to a larger model (bias$^2$ drops to $0.01$, variance rises to $0.055$). Which option has lower expected test error?

> [!success]- Show solution
> **Answer:** Doubling the training set: $0.02 + 0.015 + 0.01 = 0.045$ vs. larger model $0.01 + 0.055 + 0.01 = 0.075$. Keep the current model with more data.
>
> **Why:** The decomposition is additive for squared loss; the larger model's variance increase outweighs its bias reduction, moving further up the classical U-curve.

### Question 2

Explain why the test loss in Figure 8.2b can increase while the test classification error remains roughly flat.

> [!success]- Show solution
> **Answer:** The model keeps making the same mistakes but becomes more confident in them, so the negative log-likelihood of wrong answers rises while the argmax classification stays the same.
>
> **Why:** Cross-entropy penalizes confident wrong predictions harshly; softmax pre-activations grow toward extreme values to make training probabilities approach one. Monitor calibration and loss, not accuracy alone.

### Question 3

Sketch double descent as a function of model width and describe what happens at the interpolation threshold when 15% of labels are randomized.

> [!success]- Show solution
> **Answer:** Test error first decreases, then rises to a peak near the capacity where the model can just interpolate all training points, then decreases again in the over-parameterized regime, eventually reaching below the first minimum.
>
> **Why:** The critical region forces the model to contort to fit noise; extra capacity permits smoother interpolation, and high label noise amplifies the peak by making memorization harder and more harmful.

### Question 4

Write the penalty term added to the loss by L2 regularization and state its Bayesian interpretation. Why is it typically applied only to weights?

> [!success]- Show solution
> **Answer:** $\lambda \sum_j \phi_j^2$, equivalent to a zero-mean Gaussian prior $-\log \Pr(\phi) \propto \sum_j \phi_j^2 / (2\sigma_\phi^2)$ with $\lambda = 1/(2\sigma_\phi^2)$ up to constants. Applying it only to weights keeps the function smooth and avoids shrinking biases or normalization scales that set output offsets.
>
> **Why:** Regularizing weights limits output variation; penalizing biases or scale parameters can remove necessary representational offsets.

### Question 5

Derive the intuition behind the SGD implicit-regularization term involving batch-gradient variance. Why does it favor solutions where all examples fit well rather than a few examples fitting extremely well?

> [!success]- Show solution
> **Answer:** The term $\frac{\alpha}{4B}\sum_b \|\partial L_b/\partial\phi - \partial L/\partial\phi\|^2$ is small when all batch gradients agree with the full gradient. A solution that fits a few examples extremely well and others poorly produces large gradient disagreement across batches, so SGD's implicit objective penalizes it relative to a balanced fit.
>
> **Why:** SGD moves along noisy batch gradients; solutions where batches consistently point in the same direction are more stable and generalize better.

### Question 6

A classifier trained on a small medical dataset reaches 99% training accuracy and 71% validation accuracy. Give three concrete, technically justified interventions and state which term each addresses.

> [!success]- Show solution
> **Answer:** (1) Add data or augmentation to reduce variance and diversify coverage; (2) apply weight decay, dropout, or early stopping to reduce effective capacity and variance; (3) initialize from a self-supervised or related transfer-learning pretraining run to reduce bias/variance with scarce labels. Label-quality audit addresses irreducible noise if labels are noisy.
>
> **Why:** The wide generalization gap signals high variance; each intervention either shrinks effective capacity, increases the effective sample size, or provides a better prior.

### Question 7

Why is `Adam(weight_decay=...)` not equivalent to adding $\lambda \sum_j w_j^2$ to the loss? What optimizer change fixes it?

> [!success]- Show solution
> **Answer:** In Adam, weight decay is added to the gradient and then passed through adaptive per-parameter preconditioning, so parameters with small gradient history receive disproportionately large effective decay. AdamW decouples the decay from the adaptive update, applying $w \leftarrow w - \eta \lambda w$ directly.
>
> **Why:** Adaptive preconditioning breaks the correspondence between L2 penalty and true shrinkage; decoupled weight decay restores consistent regularization across parameter scales.

### Question 8

Design a validation protocol for choosing between three architectures, five learning rates, and four weight-decay values when you have 8,000 examples and want an unbiased final estimate. What are the main leakage traps?

> [!success]- Show solution
> **Answer:** Reserve an untouched test split (e.g., 1,000 examples); split the remaining 7,000 into training and validation, or use $k$-fold cross-validation over the 7,000 with hyperparameter selection based on average validation performance. Retrain or ensemble the best configuration(s) and evaluate exactly once on the reserved test split. Leakage traps include using test data for model selection, tuning weight decay on the test set, and preprocessing/normalization statistics fit before splitting.
>
> **Why:** Hyperparameter choice is itself fitting; using the test set for any decision makes the reported estimate optimistically biased. Cross-validation reduces variance in the validation estimate when data are limited.

## References

[1] Simon J. D. Prince (2023/2026). *Understanding Deep Learning.* MIT Press. ISBN 978-0-262-04864-4. Chapters 8–9 — error decomposition, double descent, explicit and implicit regularization, and generalization heuristics.

[2] Mikhail Belkin, Daniel Hsu, Siyuan Ma, and Soumik Mandal (2018). *Reconciling modern machine learning practice and the bias-variance trade-off.* arXiv:1812.11118. https://arxiv.org/abs/1812.11118 — names and demonstrates double descent in over-parameterized models.

[3] Preetum Nakkiran, Gal Kaplun, Yamini Bansal, Tristan Yang, Boaz Barak, and Ilya Sutskever (2019). *Deep Double Descent: Where Bigger Models and More Data Hurt.* arXiv:1912.02292. https://arxiv.org/abs/1912.02292 — broad empirical study of double descent across architectures, optimizers, and label noise.

[4] Ilya Loshchilov and Frank Hutter (2017). *Decoupled Weight Decay Regularization.* arXiv:1711.05101. https://arxiv.org/abs/1711.05101 — introduces AdamW and separates weight decay from adaptive gradient updates.

[5] Nitish Srivastava, Geoffrey Hinton, Alex Krizhevsky, Ilya Sutskever, and Ruslan Salakhutdinov (2014). *Dropout: A Simple Way to Prevent Neural Networks from Overfitting.* JMLR, 15(56), 1929–1958. https://jmlr.org/papers/v15/srivastava14a.html — introduces dropout as stochastic thinning and weight-scaling inference.

**Next chapter:** [[AI/01_Courses/Understanding_Deep_Learning/02_Generalization_And_Modern_Architectures/02_Convolutional_And_Residual_Networks|02 — Convolutional and residual networks]]
