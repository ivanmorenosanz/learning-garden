---
type: course
domain: AI
level: intermediate
status: consolidated
sources:
  - "Aurélien Géron, Hands-On Machine Learning with Scikit-Learn, Keras, and TensorFlow (3rd ed., O'Reilly, 2022), Chapter 4"
  - "Stephen Boyd & Lieven Vandenberghe (2004), Convex Optimization"
  - "Marc Peter Deisenroth, A. Aldo Faisal, Cheng Soon Ong (2020), Mathematics for Machine Learning"
  - "Mikhail Belkin, Daniel Hsu, Siyuan Ma, Soumik Mandal (2018), Reconciling modern machine learning practice and the bias-variance trade-off, arXiv:1812.11118"
related:
  - "[[AI/01_Courses/Classical_ML_Hands_On/Classical_ML_Hands_On|Hands-On Classical Machine Learning]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Classical_ML_And_Evaluation|Classical ML and Evaluation]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Mathematics_For_AI|Mathematics for AI]]"
  - "[[AI/01_Courses/Math_For_ML/03_Central_ML_Problems/01_Models_Data_And_Linear_Regression|Models, Data, and Linear Regression]]"
tags:
  - ai
  - machine-learning
  - classical-ml
  - linear-regression
  - regularization
  - logistic-regression
created: 2026-12-24
updated: 2026-12-24
---

# 03 — Linear, regularized, and logistic models

> Up: [[AI/01_Courses/Classical_ML_Hands_On/Classical_ML_Hands_On|Hands-On Classical Machine Learning]] · Theme: [[AI/01_Courses/Classical_ML_Hands_On/Classical_ML_Hands_On#Theme 1 — Pipelines and supervised learning|Pipelines and supervised learning]] · Prev: [[AI/01_Courses/Classical_ML_Hands_On/01_Pipelines_And_Supervised_Learning/02_Classification_PR_ROC_And_Probability_Calibration|02 — Classification, PR/ROC, and calibration]] · Next: [[AI/01_Courses/Classical_ML_Hands_On/02_Ensembles_Manifolds_And_Clustering/01_Decision_Trees_Random_Forests_And_Gradient_Boosting|01 — Decision trees, random forests, and gradient boosting]]

> [!abstract] Abstract
> Linear models are the analytic backbone of classical machine learning: ordinary least squares has a closed-form normal equation, a numerically stable SVD solution, and scalable batch, mini-batch, and stochastic gradient descent variants, while polynomial features let the same linear machinery fit nonlinear curves [1][2]. Géron's Chapter 4 shows how learning curves separate bias from variance, then introduces regularized objectives — Ridge ($\ell_2$), Lasso ($\ell_1$), ElasticNet, and early stopping — whose geometry explains sparse versus dense coefficients [1]. The chapter closes by extending linear predictors through the logistic sigmoid and softmax to binary and multiclass classification trained with cross-entropy loss [1]. The scope is the full linear-model family, the bias-variance diagnostics that govern all subsequent models, and the probabilistic foundation for calibrated classifiers.

**In one sentence:** This chapter teaches you how linear regression is solved analytically and iteratively, how regularization and learning curves control its variance, and how logistic and softmax regression turn linear scores into class probabilities.

**If you remember only one thing:** Linear models are not weak baselines — with the right features, regularization, and loss they are fast, interpretable, and calibrated, and the learning-curve diagnosis you learn here applies to every model that follows.

> [!info] New to linear models?
> Fitting a straight line to data is like stretching a rigid ruler across points: you choose the slope and intercept that minimize total squared vertical gap. Ridge regularization is a soft spring pulling the slope toward zero; Lasso is a ratchet that snaps irrelevant slopes exactly to zero; logistic regression is the same ruler used to score how likely a point sits on the positive side of a boundary.

## 1. Ordinary least squares: normal equation, SVD, and gradient descent

For a design matrix $X \in \mathbb{R}^{m \times (n+1)}$ whose first column is ones and target vector $y \in \mathbb{R}^m$, least squares minimizes $\|X\theta - y\|_2^2$. Setting the gradient to zero yields the **normal equation**:

$$
\hat{\theta} = \left( X^{\top} X \right)^{-1} X^{\top} y
$$

| Symbol | Meaning |
| --- | --- |
| $X$ | Design matrix with $m$ instances and $n+1$ features (including bias column) |
| $y$ | Target vector of length $m$ |
| $\theta$ | Parameter vector $[\,\theta_0, \theta_1, \ldots, \theta_n\,]^{\top}$ |
| $\hat{\theta}$ | Closed-form minimizer of the mean squared error |

The normal equation costs $O(n^3)$ because of inverting the $(n+1)\times(n+1)$ Gram matrix $X^{\top}X$ and is only practical when $n$ is modest (Géron notes it is fine up to a few tens of thousands of features, and slow beyond $O(n^2)$ for SVD [1]). When $X^{\top}X$ is singular — for instance two perfectly collinear features — the inverse does not exist. The **singular value decomposition** $X = U \Sigma V^{\top}$ yields the pseudoinverse solution $\hat{\theta} = V \Sigma^{+} U^{\top} y$, which is numerically stable and handles rank deficiency by zeroing tiny singular values [1].

*Table 1: Four ways to fit linear regression, with complexity and practical sweet spots [1].*

| Method | Complexity per step | Handles collinearity? | Scales when $n$ or $m$ is huge? | Best use |
| --- | --- | --- | --- | --- |
| Normal equation | $O(n^3)$ to invert $X^{\top}X$ | No, fails on singular matrix | No for large $n$ | Small $n$, exact analytic solution |
| SVD / `lstsq` | $O(m n^2)$ or less | Yes, via pseudoinverse | Moderate | Default exact solver in scikit-learn |
| Batch gradient descent | $O(m n)$ per step, many steps | Yes (with regularization) | Good for large $m$, okay for moderate $n$ | Smooth convex objectives, learning-rate tuning available |
| Mini-batch / SGD | $O(b n)$ per step | Yes with regularization | Yes, streaming data | Very large $m$ or online learning |

Batch gradient descent updates $\theta$ by the negative gradient of the mean squared error:

$$
\theta \leftarrow \theta - \eta \frac{2}{m} X^{\top} \left( X \theta - y \right)
$$

| Symbol | Meaning |
| --- | --- |
| $\eta > 0$ | Learning rate or step size |
| $m$ | Number of training instances (batch size $b$ for mini-batch) |
| $X^{\top}(X\theta - y)$ | Gradient of $\|X\theta - y\|_2^2$ with respect to $\theta$ |

Scaling features before gradient descent is mandatory: unscaled features make the loss surface an elongated ellipsoid and force a tiny learning rate. SGD introduces noise in the update, which can escape shallow local minima on nonconvex objectives (relevant later to neural networks) but requires decaying the learning rate to converge to a minimum [1]. Mini-batch SGD sits between batch and single-instance SGD and is what deep learning uses.

```python
import numpy as np
from sklearn.linear_model import LinearRegression, SGDRegressor
from sklearn.preprocessing import StandardScaler
from sklearn.pipeline import make_pipeline

rng = np.random.default_rng(42)
X = rng.normal(size=(200, 3))
y = 4.0 + 1.5 * X[:, 0] - 2.0 * X[:, 1] + rng.normal(0, 0.3, size=200)

X_b = np.c_[np.ones((len(X), 1)), X]
theta_normal, *_ = np.linalg.lstsq(X_b, y, rcond=None)       # SVD-based exact solution
print("SVD theta:", np.round(theta_normal, 3))

sgd = make_pipeline(StandardScaler(), SGDRegressor(
    max_iter=2000, tol=1e-4, learning_rate="invscaling", eta0=0.01, random_state=42))
sgd.fit(X, y)
print("SGD RMSE:", np.sqrt(np.mean((sgd.predict(X) - y) ** 2)))
```

> [!note] Formal definition
> **Polynomial regression** augments the feature vector with powers and interactions up to degree $d$, $\phi_d(x) = (x_1, x_1^2, x_1 x_2, \ldots, x_n^d)$, and fits a linear model in the transformed space. The model remains linear in $\theta$ even though predictions are nonlinear in $x$.

## 2. Learning curves: diagnosing bias and variance

A **learning curve** plots training and validation error against training-set size $m$. High-degree polynomial regression illustrates the two failure modes: with too few training points it easily fits the noise perfectly (training error near zero, validation error high → **overfitting / variance**), while a pure linear model cannot bend enough to fit a curved truth (both errors high and close → **underfitting / bias**).

*Table 2: Learning-curve patterns and the corresponding remedy [1].*

| Pattern | Training error | Validation error | Gap | Diagnosis | Remedy |
| --- | --- | --- | --- | --- | --- |
| Underfitting | High | High | Small | Bias too high, model too simple | More expressive features, higher degree, less regularization |
| Overfitting | Very low | High | Large | Variance too high | More data, stronger regularization, simpler model, early stopping |
| Good fit | Moderate | Moderate | Small | Bias and variance balanced | Ship after test confirmation |
| Validation plateau below train | Moderate | Moderate | Small and stable | Adding data will not help | Improve features or model class |

```python
import matplotlib.pyplot as plt
from sklearn.metrics import mean_squared_error
from sklearn.model_selection import learning_curve
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import PolynomialFeatures

def plot_learning_curves(model, X, y):
    train_sizes, train_scores, val_scores = learning_curve(
        model, X, y, train_sizes=np.linspace(0.1, 1.0, 8), cv=5,
        scoring="neg_root_mean_squared_error")
    train_err = -train_scores.mean(axis=1)
    val_err = -val_scores.mean(axis=1)
    plt.plot(train_sizes, train_err, "r-+", label="Train RMSE")
    plt.plot(train_sizes, val_err, "b-", label="Validation RMSE")
    plt.xlabel("Training set size"); plt.ylabel("RMSE"); plt.legend()

poly_simple = make_pipeline(PolynomialFeatures(2, include_bias=False), LinearRegression())
poly_overfit = make_pipeline(PolynomialFeatures(30, include_bias=False), LinearRegression())
plot_learning_curves(poly_simple, X[:, :1], y)
plot_learning_curves(poly_overfit, X[:, :1], y)
```

The gap between curves tells you whether more data or more capacity is the next lever. In high dimensions the classical U-shaped bias-variance picture can break into **double descent**, where error rises with model complexity then falls again in the overparameterized regime [4]; the learning curve is still the empirical diagnostic to run.

```mermaid
flowchart TD
    L["Learning curve: train vs validation error as m grows"] --> G{"Large gap between train and validation?"}
    G -->|"yes: variance"| V["Overfitting"]
    G -->|"no: both high and close"| B["Underfitting: bias"]
    G -->|"both low and close"| OK["Balanced fit"]
    V --> V1["Add data or stronger regularization"]
    V --> V2["Simplify features, prune, or early stop"]
    V --> V3["Average models: bagging and forests"]
    B --> B1["Add polynomial / interaction features"]
    B --> B2["Reduce regularization, use tree or boosting model"]
    OK --> T["Confirm once on locked test set"]
```

*Figure 1: Learning curves as a diagnostic decision loop. The gap and levels of the two curves determine whether to reduce variance, reduce bias, or stop [1].*

> [!question]- Think first: A 20-degree polynomial has train RMSE 0.02 and validation RMSE 2.4; a linear model has both near 1.8. Which model is closer to production-ready and what is the next experiment?
> **Solution:** Neither is ready, but the linear model shows bias-dominated error while the polynomial shows variance-dominated error. Add intermediate complexity or regularize the polynomial (Ridge) and re-plot learning curves; if validation error stops falling with more data, reduce degree or increase regularization rather than collecting more rows.

## 3. Regularization: Ridge, Lasso, ElasticNet, and early stopping

Adding a penalty to the objective trades training fit for smaller coefficients and lower variance. **Ridge regression** adds an $\ell_2$ penalty:

$$
J(\theta) = \mathrm{MSE}(\theta) + \alpha \sum_{j=1}^{n} \theta_j^2, \qquad
\hat{\theta} = \left( X^{\top} X + \alpha A \right)^{-1} X^{\top} y
$$

| Symbol | Meaning |
| --- | --- |
| $\alpha \geq 0$ | Regularization strength: larger $\alpha$ shrinks coefficients more |
| $A$ | Identity matrix except $A_{00} = 0$ so the bias term is not penalized |
| $\theta_j$ | Feature coefficients (bias $\theta_0$ excluded from the sum) |

Ridge keeps all features but shrinks them toward zero; its objective is quadratic and has the closed form shown. **Lasso regression** adds an $\ell_1$ penalty, $J(\theta) = \mathrm{MSE}(\theta) + \alpha \sum_j |\theta_j|$, which has no closed form but can be solved by coordinate descent and **zeroes coefficients exactly**, performing automatic feature selection and producing sparse, interpretable models.

The geometry explains the sparsity difference. In parameter space, the constraint region for Lasso is a **diamond** (cross-polytope) with corners on the axes, while for Ridge it is a **sphere**. The unconstrained MSE contours are ellipses centered at the least-squares solution; the constrained optimum is the first point where an ellipse touches the constraint region. A diamond's sharp corners lie on axes, so the touch point frequently has one or more $\theta_j = 0$; a sphere has no corners, so coefficients shrink proportionally but rarely reach exact zero [1][3].

**ElasticNet** blends both penalties, $J(\theta) = \mathrm{MSE}(\theta) + r\alpha \sum_j |\theta_j| + \frac{1-r}{2}\alpha \sum_j \theta_j^2$, where $r \in [0, 1]$ is the $\ell_1$ ratio. It inherits Lasso's sparsity while keeping Ridge's stability when features are correlated and Lasso would arbitrarily pick one of a correlated group.

```python
from sklearn.linear_model import Ridge, Lasso, ElasticNet
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import StandardScaler

def rmse(model, X, y):
    return float(np.sqrt(np.mean((model.predict(X) - y) ** 2)))

for name, est in [
    ("Ridge", Ridge(alpha=1.0)),
    ("Lasso", Lasso(alpha=0.1, max_iter=10000)),
    ("ElasticNet", ElasticNet(alpha=0.1, l1_ratio=0.5, max_iter=10000)),
]:
    m = make_pipeline(StandardScaler(), est).fit(X, y)
    coefs = m[-1].coef_
    print(f"{name:10s} nonzero={np.sum(np.abs(coefs) > 1e-8)}/3 coefs={np.round(coefs, 2)}")
```

**Early stopping** is iterative regularization: monitor validation error during gradient descent and stop when it stops improving, restoring the best parameters. Géron shows that it can achieve Ridge-like regularization without an explicit penalty term [1].

Bad:

```python
# Regularization on raw, unscaled features and degree-30 polynomial: variance explodes.
model = make_pipeline(PolynomialFeatures(30), Ridge(alpha=1.0)).fit(X_train, y_train)
# Ridge alpha is unit-dependent; one large-scale column is barely penalized.
```

Good:

```python
# Standardize before regularizing, choose alpha and degree by cross-validation.
search_model = make_pipeline(
    StandardScaler(),
    PolynomialFeatures(degree=2, include_bias=False),
    Ridge(alpha=10.0),
).fit(X_train, y_train)
print("val RMSE:", rmse(search_model, X_val, y_val))
```

```mermaid
flowchart TD
    C["Constraint region around origin"] --> R{"Penalty norm"}
    R -->|"Ridge l2: sphere"| S["Smooth boundary; coefficients shrink but stay nonzero"]
    R -->|"Lasso l1: diamond"| D["Corners on axes; touching a corner sets coefficient exactly to 0"]
    R -->|"ElasticNet: l1 + l2"| E["Rounded diamond; sparse and stable with correlated features"]
    S --> A1["Keep all features, control magnitude"]
    D --> A2["Feature selection and interpretable sparse model"]
    E --> A3["Correlated feature groups, high-dimensional tabular data"]
```

*Figure 2: Regularization geometry. Lasso's diamond corners produce exact zeros; Ridge's sphere shrinks densely; ElasticNet rounds the corners to stabilize correlated features [1][3].*

> [!warning] Technical rigor note
> Géron notes that scikit-learn scales the penalties so that `alpha` comparisons across Ridge, Lasso, and ElasticNet are not directly equivalent in strength, and that regularization parameters must be tuned on scaled data [1]. Unscaled features make $|\theta_j|$ and $\theta_j^2$ incomparable across columns, so a large-magnitude feature is penalized far more than a small-magnitude one; always put `StandardScaler` before any regularized linear model. Also note that Lasso can behave arbitrarily among strongly correlated features — it selects one and sets the others to zero — which is why ElasticNet exists.

The next checkpoint tests the geometry behind sparsity.

> [!question]- Think first: Why does Lasso produce exact zeros while Ridge only shrinks coefficients toward zero?
> **Solution:** Lasso's $\ell_1$ ball has sharp corners at axis points where some coordinates are zero; MSE contours touch the diamond at a corner with positive probability in high dimensions, forcing exact zeros. Ridge's $\ell_2$ ball is strictly smooth, so the tangent point almost never lies exactly on an axis and coefficients are shrunk but not eliminated.

## 4. Logistic and softmax regression

For binary classification, logistic regression models the log-odds as a linear function of features:

$$
\hat{p} = \sigma\left( \theta^{\top} x \right) = \frac{1}{1 + e^{-\theta^{\top} x}}, \qquad
J(\theta) = -\frac{1}{m} \sum_{i=1}^{m} \left[ y^{(i)} \log \hat{p}^{(i)} + \left(1 - y^{(i)}\right) \log \left(1 - \hat{p}^{(i)}\right) \right]
$$

| Symbol | Meaning |
| --- | --- |
| $\sigma(z) = 1/(1 + e^{-z})$ | Logistic sigmoid mapping scores to $(0, 1)$ |
| $\hat{p}^{(i)}$ | Estimated probability that instance $i$ is positive |
| $y^{(i)} \in \{0,1\}$ | True label |
| $J(\theta)$ | Average binary cross-entropy (log loss) |

The cross-entropy loss has gradient $\frac{1}{m}\sum_i \left(\hat{p}^{(i)} - y^{(i)}\right) x^{(i)}$, the same clean residual form as least squares, and it is convex in $\theta$. Unlike least squares, there is no closed-form solution, so it is minimized by gradient descent or a second-order solver. Predicted probability 0 or 1 is penalized with infinite log loss, which is why scores are often clipped or regularized.

For $K$-class classification, **softmax regression** computes a score per class and applies the softmax function:

$$
\hat{p}_k = \frac{e^{s_k}}{\sum_{j=1}^{K} e^{s_j}}, \qquad s_k = \theta_k^{\top} x, \qquad
J(\Theta) = -\frac{1}{m} \sum_{i=1}^{m} \sum_{k=1}^{K} y_k^{(i)} \log \hat{p}_k^{(i)}
$$

| Symbol | Meaning |
| --- | --- |
| $s_k$ | Class score (logit) for class $k$ |
| $\hat{p}_k$ | Softmax probability for class $k$, summing to 1 over classes |
| $\Theta$ | Matrix of one parameter vector per class |
| $y_k^{(i)}$ | One-hot indicator that instance $i$ belongs to class $k$ |

With only two classes, softmax reduces to logistic regression. Scikit-learn's `LogisticRegression` selects between OvR and multinomial softmax; `solver="lbfgs"` with multiclass data is the modern default. Both losses are proper scoring rules, so unregularized logistic models tend to be reasonably calibrated, whereas heavy regularization shrinks probabilities toward the base rate and requires recalibration if used as probabilities rather than rankings.

```python
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import log_loss
from sklearn.datasets import make_classification

Xc, yc = make_classification(n_samples=1000, n_features=4, n_informative=3,
                             class_sep=1.2, random_state=42)
clf = make_pipeline(StandardScaler(), LogisticRegression(C=1.0, max_iter=1000))
clf.fit(Xc[:800], yc[:800])
prob = clf.predict_proba(Xc[800:])[:, 1]
print("log loss:", log_loss(yc[800:], prob))
print("coefs:", np.round(clf[-1].coef_, 3), "intercept:", np.round(clf[-1].intercept_, 3))
```

> [!question]- Think first: You add 500 irrelevant features to logistic regression and keep default regularization. Predict what happens to training log loss and validation log loss, and how you would detect it.
> **Solution:** Training log loss decreases because the optimizer can use noise to separate training points; validation log loss rises when regularization is too weak to suppress the noise coefficients — variance increases. Compare a learning curve or validation log loss across $C$ values to detect it; lowering $C$ strengthens $\ell_2$ regularization and shrinks the noise coefficients.

## Key takeaways

- OLS has a closed form $\hat{\theta} = (X^{\top}X)^{-1}X^{\top}y$, but SVD is numerically stabler and handles collinearity via the pseudoinverse.
- Gradient descent needs standardized features; batch, mini-batch, and SGD trade per-step accuracy for memory and scale.
- Learning curves separate bias (both errors high) from variance (large train–validation gap) and tell you whether more data will help.
- Ridge ($\ell_2$) shrinks all coefficients smoothly and has a closed form; Lasso ($\ell_1$) produces exact zeros because of the diamond constraint geometry.
- ElasticNet combines $\ell_1$ sparsity with $\ell_2$ stability for correlated features; early stopping is iterative regularization.
- Logistic regression minimizes binary cross-entropy with $\hat{p} = \sigma(\theta^{\top}x)$; softmax regression generalizes it to $K$ classes with categorical cross-entropy.
- Regularization parameters are scale-dependent and must be tuned on standardized features inside cross-validation.

## Chapter exam

Pass bar: complete Day 3 of [[AI/01_Courses/Classical_ML_Hands_On/00_Study_Plan|00_Study_Plan]] before taking this exam. Answer all seven questions with notes and AI closed.

### Question 1

Compare the computational cost and numerical stability of the normal equation and SVD for $n = 500$ features and $m = 10^6$ rows.

> [!success]- Show solution
> **Answer:** The normal equation inverts a $501\times 501$ matrix at $O(n^3)$ plus $O(m n^2)$ to form $X^{\top}X$; SVD also costs roughly $O(m n^2)$ but avoids squaring the condition number and handles rank deficiency with the pseudoinverse. For $10^6$ rows either exact method is memory- and compute-heavy, so mini-batch SGD or a linear solver with conjugate gradient is preferable.
>
> **Why:** Forming $X^{\top}X$ squares singular values and loses precision when features are nearly collinear; iterative methods scale to huge $m$.

### Question 2

A model has training RMSE 1.2 and validation RMSE 1.25 on $m = 5,000$, and the two curves converge as $m$ grows. Is the problem bias or variance, and what is the next step?

> [!success]- Show solution
> **Answer:** Both errors are high and close together, so the problem is bias (underfitting); more data will not help. Add more expressive features or interactions, reduce regularization, or use a nonlinear model such as a tree ensemble.
>
> **Why:** A small, converging gap indicates the model cannot represent the signal even with abundant data.

### Question 3

Explain geometrically why Lasso yields exact zero coefficients and Ridge does not.

> [!success]- Show solution
> **Answer:** The $\ell_1$ constraint region is a diamond whose corners lie on the coordinate axes; level sets of the MSE commonly touch the diamond at a corner, setting coordinates to zero. The $\ell_2$ constraint region is a smooth sphere with no corners, so the tangent point shrinks coordinates without hitting zero.
>
> **Why:** Sparsity is a consequence of constraint geometry, not of penalty magnitude alone.

### Question 4

You have 20 highly correlated features that all predict the target equally well. Which of Ridge, Lasso, and ElasticNet is most defensible and why?

> [!success]- Show solution
> **Answer:** ElasticNet, because its $\ell_2$ component shares weight across correlated features stably while its $\ell_1$ component still produces sparsity; Lasso would arbitrarily select one correlated feature and discard the others, and Ridge keeps all twenty with diffuse weights.
>
> **Why:** Pure $\ell_1$ solutions are unstable under collinearity; adding $\ell_2$ restores a unique, grouped solution.

### Question 5

Derive the gradient of average binary cross-entropy with respect to $\theta$ for $\hat{p} = \sigma(\theta^{\top}x)$ and explain its similarity to least squares.

> [!success]- Show solution
> **Answer:** $\nabla_\theta J = \frac{1}{m}\sum_i (\hat{p}^{(i)} - y^{(i)}) x^{(i)}$. Because $\sigma'(z) = \sigma(z)(1-\sigma(z))$ cancels the denominator in the log-loss derivative, the gradient is the prediction residual times the input, identical in form to the least-squares gradient.
>
> **Why:** The cancellation comes from choosing the log-likelihood (cross-entropy) matching the Bernoulli model; a squared loss on a sigmoid would give a different, non-convex gradient.

### Question 6

A logistic model trained with very strong $\ell_2$ regularization outputs probabilities all near 0.05 when the true base rate is 0.20. What happened and how do you fix the probability scale without changing the ranking?

> [!success]- Show solution
> **Answer:** Heavy regularization shrinks coefficients toward zero, pulling probabilities toward the base rate; ranking may remain similar but probabilities are underconfident. Recalibrate on held-out predictions with Platt scaling or isotonic regression, or reduce regularization strength and validate with log loss and Brier score.
>
> **Why:** Calibration is separate from discrimination; a post-hoc monotone calibrator can correct probability scale while preserving ordering.

### Question 7

Why must `StandardScaler` precede Ridge/Lasso, and what goes wrong if regularization is applied to unscaled features?

> [!success]- Show solution
> **Answer:** The penalty $\alpha\sum\theta_j^2$ or $\alpha\sum|\theta_j|$ acts on coefficient magnitude, which depends on feature units. A feature in thousands gets a tiny coefficient for the same effect, so it is penalized less than a feature in fractions; the penalty therefore encodes units rather than importance, and the selected model is biased and not comparable across features.
>
> **Why:** Regularized objectives are not invariant to feature rescaling, so scaling must be fitted inside the pipeline before the estimator.

## References

[1] Aurélien Géron (2022). *Hands-On Machine Learning with Scikit-Learn, Keras, and TensorFlow: Concepts, Tools, and Techniques to Build Intelligent Systems* (3rd ed.), Chapter 4. O'Reilly Media. ISBN 978-1-098-12597-4. — Linear regression, normal equation and SVD, gradient descent variants, polynomial regression, learning curves, Ridge/Lasso/ElasticNet, early stopping, logistic and softmax regression.

[2] Marc Peter Deisenroth, A. Aldo Faisal, Cheng Soon Ong (2020). *Mathematics for Machine Learning.* Cambridge University Press. ISBN 978-1-108-45514-5. — Linear algebra, SVD, and optimization foundations for least squares and regularized models.

[3] Stephen Boyd, Lieven Vandenberghe (2004). *Convex Optimization.* Cambridge University Press. — Convexity of least squares, $\ell_2$ and $\ell_1$ regularized objectives, and constraint geometry.

[4] Mikhail Belkin, Daniel Hsu, Siyuan Ma, Soumik Mandal (2018). *Reconciling modern machine learning practice and the bias-variance trade-off.* arXiv:1812.11118. https://arxiv.org/abs/1812.11118 — double-descent phenomenon beyond the classical learning curve picture.

**Next chapter:** [[AI/01_Courses/Classical_ML_Hands_On/02_Ensembles_Manifolds_And_Clustering/01_Decision_Trees_Random_Forests_And_Gradient_Boosting|01 — Decision trees, random forests, and gradient boosting]].
