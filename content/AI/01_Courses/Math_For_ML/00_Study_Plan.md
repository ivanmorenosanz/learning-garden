---
type: course
domain: AI
level: intermediate
status: consolidated
sources:
  - "Deisenroth, Faisal & Ong (2020), Mathematics for Machine Learning, Cambridge University Press, ISBN 978-1-108-45514-5"
  - "Glorot & Bengio (2010), Understanding the difficulty of training deep feedforward neural networks, AISTATS"
  - "Vaswani et al. (2017), Attention Is All You Need, arXiv:1706.03762"
  - "Su et al. (2021), RoFormer: Enhanced Transformer with Rotary Position Embedding, arXiv:2104.09864"
  - "Hu et al. (2021), LoRA: Low-Rank Adaptation of Large Language Models, arXiv:2106.09685"
related:
  - "[[AI/00_MOCs/MOC_AI|AI Engineering MOC]]"
  - "[[AI/01_Courses/Math_For_ML/Math_For_ML|Mathematics for Machine Learning]]"
  - "[[AI/01_Courses/Math_For_ML/01_Linear_Algebra_And_Geometry/01_Linear_Algebra_Vectors_And_Mappings|01 — Linear algebra: vectors, spaces, and mappings]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Mathematics_For_AI|Mathematics for AI]]"
tags:
  - ai
  - math
  - linear-algebra
  - calculus
  - probability
  - optimization
  - course
  - study-plan
created: 2026-12-24
updated: 2026-12-24
---

# 00 — Mathematics for Machine Learning study plan (12 daily skills)

> Up: [[AI/01_Courses/Math_For_ML/Math_For_ML|Mathematics for Machine Learning]] · Theory: [[AI/02_Atomic_Concepts/01_Foundations/Mathematics_For_AI|Mathematics for AI]] · Autograd: [[AI/02_Atomic_Concepts/01_Foundations/Deep_Learning_And_Autograd|Deep Learning and Autograd]]

**In one sentence:** This plan turns the mathematics of Deisenroth, Faisal & Ong into twelve working skills—linear systems and mappings, geometry and projections, eigen/SVD decompositions, vector calculus and backpropagation, probability and change of variables, constrained optimization, linear regression, Bayesian linear regression and evidence, PCA, GMM/EM, and SVM/kernels—one small skill per day.

**If you remember only one thing:** Derive each formula by hand, verify it with a short NumPy script, and name the geometric or probabilistic object it represents before trusting any library call.

## How to use this plan

- Work one row of the daily skill ladder per session, in order, and produce the cold-drill artifact (written derivation plus script output) before reading the linked chapter note.
- Start each day with the try-it-first cold drill using pen, paper, and a bare NumPy interpreter with the chapter notes and AI closed.
- Read the chapter file and run its runnable NumPy snippet only after attempting the cold drill; then compare your numbers and derivation against the worked example.
- Use one Topic AI tutor prompt per session for critique or quizzing, and finish with the Solo pass check with notes and AI closed.
- If the Solo pass check fails, repeat the same cold drill in the next session before moving to the next day.

## Setup checklist

- Python 3.11 or newer; verify with `python3 --version`.
- NumPy 2.x and SciPy 1.11 or newer installed in an isolated environment; verify with `python3 -c "import numpy, scipy; print(numpy.__version__, scipy.__version__)"`.
- Optional PyTorch 2.x for the backpropagation and change-of-variables labs; verify with `python3 -c "import torch; print(torch.__version__)"`.
- A notebook or script runner (`jupyter lab`, VS Code, or a plain `python3` REPL) and a scratch folder for the twelve cold-drill scripts.
- A copy of the book chapters or chapter notes for offline reference; confirm `mml-book.com` is reachable for errata and tutorials.
- Run the smoke test once to confirm float64 linear algebra and `scipy.linalg` work: `python3 -c "import numpy as np, scipy.linalg as la; A=np.array([[3.,1.],[1.,3.]]); print(np.linalg.eigh(A)[0], la.cholesky(A))"`.

## Daily skill ladder

| Day | Daily skill | Read / lab | Try-it-first cold drill (notes & AI closed) | Solo pass check (notes & AI closed) |
| --- | --- | --- | --- | --- |
| Day 1 | Solve linear systems, compute RREF and rank, and represent a linear map in a new basis | [[AI/01_Courses/Math_For_ML/01_Linear_Algebra_And_Geometry/01_Linear_Algebra_Vectors_And_Mappings\|01 — Linear algebra: vectors, spaces, and mappings]] | Solve the system $x_1 + 2x_2 = 5$, $3x_1 + 4x_2 = 11$ by Gaussian elimination; find the null space of $\begin{bmatrix}1&1\\2&2\end{bmatrix}$; then run the chapter NumPy RREF snippet and compare the rank and pivot columns. | You write the solution $x=[1,2]^\top$, the general solution $[2,0]^\top + t[-1,1]^\top$ for the singular system, the rank-nullity identity $\dim\ker A + \dim\operatorname{im} A = n$, and the change-of-basis formula $A' = B^{-1}AB$ from memory. |
| Day 2 | Measure lengths, angles, and distances under different inner products, including Mahalanobis distance | [[AI/01_Courses/Math_For_ML/01_Linear_Algebra_And_Geometry/02_Analytic_Geometry_Inner_Products_And_Projections\|02 — Analytic geometry: inner products and projections]] | Compute the $\ell_1$, $\ell_2$, and $\ell_\infty$ norms of $x=[3,-4]^\top$, the angle between $[1,1]^\top$ and $[1,2]^\top$, and decide whether $\begin{bmatrix}9&6\\6&3\end{bmatrix}$ is positive definite; then run the chapter NumPy norm/SPD check. | You report $\|x\|_1=7$, $\|x\|_2=5$, $\|x\|_\infty=4$, angle $\arccos(3/\sqrt{10})\approx 18^\circ$, explain why the second matrix is indefinite with $x=[2,-3]^\top$, and write the Mahalanobis distance formula. |
| Day 3 | Orthonormalize a basis with Gram-Schmidt and compute orthogonal projections onto lines and subspaces | [[AI/01_Courses/Math_For_ML/01_Linear_Algebra_And_Geometry/02_Analytic_Geometry_Inner_Products_And_Projections\|02 — Analytic geometry: inner products and projections]] | Gram-Schmidt the vectors $b_1=[1,1]^\top$, $b_2=[1,2]^\top$; project $x=[3,4]^\top$ onto $b_1$ and compute the residual; then run the chapter projection snippet and check $P^2=P$. | You derive $q_1=[1,1]^\top/\sqrt2$, $q_2=[-1,1]^\top/\sqrt2$, the projection $[3.5,3.5]^\top$, residual $[-0.5,0.5]^\top$, and write $\pi_U(x)=B(B^\top B)^{-1}B^\top x$ for a general basis $B$. |
| Day 4 | Compute determinants, eigenvalues/eigenvectors, and the spectral and Cholesky decompositions | [[AI/01_Courses/Math_For_ML/01_Linear_Algebra_And_Geometry/03_Matrix_Decompositions_Eigen_SVD_And_Cholesky\|03 — Matrix decompositions: eigen, SVD, and Cholesky]] | Compute $\det$, $\operatorname{tr}$, eigenvalues, and eigenvectors of $\begin{bmatrix}2&1\\1&2\end{bmatrix}$ by hand, then its Cholesky factor; verify $\det = \lambda_1\lambda_2 = \operatorname{tr} = \lambda_1+\lambda_2$. | You obtain $\lambda=3,1$, orthonormal eigenvectors $[1,1]^\top/\sqrt2$ and $[1,-1]^\top/\sqrt2$, Cholesky $L=\begin{bmatrix}\sqrt2&0\\1/\sqrt2&\sqrt{3/2}\end{bmatrix}$, and state that symmetric matrices have an orthonormal eigenbasis. |
| Day 5 | Compute the SVD, rank-$k$ approximation, and Moore-Penrose pseudoinverse | [[AI/01_Courses/Math_For_ML/01_Linear_Algebra_And_Geometry/03_Matrix_Decompositions_Eigen_SVD_And_Cholesky\|03 — Matrix decompositions: eigen, SVD, and Cholesky]] | Find the SVD of $A=\begin{bmatrix}3&1\\1&3\end{bmatrix}$, form its best rank-1 approximation, compute the Frobenius error, and verify $AA^+A=A$ with `np.linalg.pinv`. | You report singular values $4,2$, right/left vectors $[1,1]^\top/\sqrt2$ and $[1,-1]^\top/\sqrt2$, rank-1 approximation $\begin{bmatrix}2&2\\2&2\end{bmatrix}$, error $2=\sigma_2$, and LoRA's $\Delta W=BA$ rank bound $r$. |
| Day 6 | Differentiate vector-valued functions, build Jacobians and Hessians, and derive reverse-mode backpropagation | [[AI/01_Courses/Math_For_ML/02_Calculus_Probability_And_Optimization/01_Vector_Calculus_Jacobians_And_Backpropagation\|01 — Vector calculus, Jacobians, and backpropagation]] | For $f(x)=Wx+b$ and $L=\frac12\|f(x)-y\|^2$, hand-derive $\nabla_x L$ and $\nabla_W L$; then verify with the chapter finite-difference check. | You write $\nabla_W L = (f(x)-y)x^\top$, $\nabla_x L = W^\top(f(x)-y)$, distinguish Jacobian shape $m\times n$ from gradient shape $n\times1$, and explain why reverse mode costs one pass independent of parameter count. |
| Day 7 | Apply probability distributions, expectations, and the change-of-variables formula to densities | [[AI/01_Courses/Math_For_ML/02_Calculus_Probability_And_Optimization/02_Probability_Distributions_And_Change_Of_Variables\|02 — Probability distributions and change of variables]] | For $z\sim\mathcal N(0,I)$, $x=\mu+Lz$, derive $p(x)$ using the Jacobian determinant; compute the normalizing constant of a 2D Gaussian with covariance $\operatorname{diag}(4,9)$. | You write $p(x)=\mathcal N(\mu,LL^\top)$, $|\det L|^{-1}$, $\det(LL^\top)=36$, and explain the log-determinant term in maximum likelihood and VAE reparameterization. |
| Day 8 | Solve constrained optimization problems with Lagrange multipliers and classify convexity | [[AI/01_Courses/Math_For_ML/02_Calculus_Probability_And_Optimization/03_Continuous_Optimization_Lagrange_And_Convexity\|03 — Continuous optimization: Lagrange and convexity]] | Minimize $f(x,y)=x^2+y^2$ subject to $x+y=1$ with Lagrange multipliers; compute the gradient and Hessian of $f$ and classify the objective; compare one gradient-descent step. | You obtain $x=y=0.5$, $\lambda=-1$ with the correct sign convention, state the KKT conditions for inequality constraints, and justify why a convex objective with a convex constraint set has a global minimum. |
| Day 9 | Fit linear regression via maximum likelihood and least squares, and analyze overfitting with model selection | [[AI/01_Courses/Math_For_ML/03_Central_ML_Problems/01_Models_Data_And_Linear_Regression\|01 — Models, data, and linear regression]] | Fit a one-feature linear model to points $(0,1),(1,3),(2,5)$ via the normal equations, compute the residuals and MSE, then derive the ridge estimate for $\lambda=1$. | You recover $\hat w=2$, $\hat b=1$, zero residuals, write $\hat\theta=(X^\top X)^{-1}X^\top y$, the ridge closed form $(X^\top X+\lambda I)^{-1}X^\top y$, and explain why the log-likelihood equals negative least squares under Gaussian noise. |
| Day 10 | Derive the conjugate Gaussian posterior, posterior predictive uncertainty, evidence, and Laplace approximation in Bayesian linear regression | [[AI/01_Courses/Math_For_ML/03_Central_ML_Problems/05_Bayesian_Linear_Regression_And_Marginal_Likelihood\|05 — Bayesian linear regression and marginal likelihood]] | With prior $\mathcal N(0,I)$, noise $\sigma^2=1$, $\Phi=\begin{bmatrix}1&1\\1&-1\end{bmatrix}$, and $y=[3,1]^\top$, compute the posterior mean and covariance, the predictive variance at a test point, and the marginal likelihood covariance; then derive the Laplace posterior for a 1D log posterior. | You write $\mathbf S_N=(\mathbf S_0^{-1}+\sigma^{-2}\Phi^\top\Phi)^{-1}$, $\mathbf m_N=\mathbf S_N(\mathbf S_0^{-1}\mathbf m_0+\sigma^{-2}\Phi^\top y)$, the predictive variance $\phi^\top S_N\phi+\sigma^2$, the evidence covariance $\Phi S_0\Phi^\top+\sigma^2 I$, the Laplace covariance $-H^{-1}$, and prove the bias-variance decomposition. |
| Day 11 | Derive PCA from the covariance eigenproblem, run EM for a Gaussian mixture, and prove EM monotonicity via the ELBO | [[AI/01_Courses/Math_For_ML/03_Central_ML_Problems/02_PCA_GMMs_EM_And_Support_Vector_Machines\|02 — PCA, GMMs, EM, and support vector machines]] · [[AI/01_Courses/Math_For_ML/03_Central_ML_Problems/03_Density_Estimation_With_GMMs_And_EM\|03 — Density estimation, Gaussian mixture models, and EM]] | Compute the top principal component of the 2D data $\{(1,1),(2,2),(3,3)\}$; for the 1D data $\{-1,0,1\}$ with responsibilities $r_{n1}=[0.8,0.2,0.1]$ and $r_{n2}=[0.2,0.8,0.9]$, compute $N_1,N_2$, updated means, and weights; write the ELBO gap identity. | You report PC1 $=[1,1]^\top/\sqrt2$, $N_1=1.1$, $N_2=1.9$, $\mu_1\approx-0.636$, $\mu_2\approx0.368$, $\pi_1\approx0.367$, $\pi_2\approx0.633$, state why the E-step sets $q$ to the exact posterior, and explain the KL gap and why singularity regularization is required. |
| Day 12 | Derive the soft-margin SVM primal, dual, KKT conditions, and kernelized decision function | [[AI/01_Courses/Math_For_ML/03_Central_ML_Problems/04_Support_Vector_Machines_And_Kernel_Methods\|04 — Support vector machines and kernel methods]] | For a hard-margin SVM on $x=[1,-1]$, $y=[+1,-1]$ in 1D, find $w$, $b$, margin width, and support vectors; compute the slack for a point with $y_n f(x_n)=0.4$ and $\alpha_n=C$; check the RBF Gram matrix is PSD for two points. | You recover $w=1$, $b=0$, margin width $2$, both points as support vectors, slack $0.6$, KKT products zero, the dual objective with box constraints $0\le\alpha\le C$ and $\sum\alpha_n y_n=0$, and Mercer's PSD condition for valid kernels. |

## Topic AI tutor prompts

### 1. Socratic tutor (hints, never answers)

```text
You are my Socratic tutor for Mathematics for Machine Learning (Deisenroth, Faisal & Ong, 2020). Use only the Math_For_ML chapter notes I supply and the book sections they cite. Ask me which day of the 00_Study_Plan ladder I am on. Then ask one question at a time, wait for my attempt, and give only the smallest hint that unblocks me. Never give the answer or a complete worked solution. Confirm a step only after I state it correctly, and cite the chapter path or book section that supports each confirmation.
```

### 2. Attempt critique (no rewriting)

```text
You are a strict mathematical reviewer. Use only the Math_For_ML chapter notes I paste and the book sections they reference. I will paste my attempt — an elimination, Gram-Schmidt derivation, eigen/SVD calculation, Jacobian, change-of-variables density, Lagrange multiplier setup, regression derivation, Bayesian posterior or evidence calculation, Laplace approximation, PCA, EM update, ELBO proof, SVM primal/dual derivation, or KKT check. Do not rewrite it and do not produce a corrected version. Point to the single most important mistake, explain why it breaks the geometry, probability, or optimization result, and ask one guiding question. Cite the rule from the note. Wait for my revised attempt and repeat.
```

### 3. Active quizzer

```text
You are an active quizzer on Mathematics for Machine Learning. Use only the Math_For_ML chapter notes I name. Ask one question at a time, mixing quick definition checks with hard derivation and debugging scenarios: RREF and free variables, rank-nullity, change of basis, SPD tests, Mahalanobis distance, Gram-Schmidt orthogonality loss, orthogonal projection idempotence, determinant properties, spectral theorem, Cholesky failure modes, SVD construction, Eckart-Young error, pseudoinverse on rank-deficient matrices, Jacobian shapes, reverse-mode cost, Gaussian change of variables, Jacobian determinants, Lagrange signs, KKT conditions, least squares normal equations, ridge bias, Bayesian posterior covariance, posterior predictive uncertainty growth, marginal likelihood Occam factor, Laplace approximation assumptions, bias-variance decomposition, double descent, PCA variance explained, GMM responsibilities, EM closed-form updates and monotonicity, log-sum-exp stability and singular covariance collapse, SVM margin and hinge loss, dual constraints and support vectors, kernel validity and RBF bandwidth, and the neural tangent kernel. Do not reveal the answer until I reply. After each reply, score it, cite the source note, and resurface any missed concept two questions later. Start with question 1.
```

### 4. Teach-back curious 12-year-old

```text
You are a curious 12-year-old who has never heard of vectors, matrices, eigenvalues, gradients, probability densities, uncertainty, margins, or optimization. I will explain one Math_For_ML concept at a time to you. After each explanation, ask two "why" or "what happens if" questions that expose any gap or hand-waving, give one everyday counterexample, and ask me to explain it again in one sentence without jargon. Do not accept a formula until I describe what geometric or probabilistic object it acts on. Start by asking me to explain an orthogonal projection.
```

### 5. Spaced-repetition cards (D+1/D+3/D+7/D+16)

```text
Generate 12 active-recall cards for the Math_For_ML chapter or day I name, scheduled for D+1, D+3, D+7, and D+16 review. Each card must have a concrete trigger (definition, formula derivation, numeric calculation, or failure mode) and a short hidden answer. Use only formulas and examples from the chapter notes and book: RREF and rank, basis change, SPD matrices, Mahalanobis distance, Gram-Schmidt, projection matrices, determinant/trace identities, eigen/SVD, Cholesky, low-rank approximation, pseudoinverse, Jacobians, change of variables, Lagrange/KKT, MLE/ridge, Bayesian posterior and predictive variance, marginal likelihood and Bayes factor, Laplace approximation, bias-variance decomposition, PCA, GMM responsibilities, EM updates and ELBO, log-sum-exp and singularity regularization, SVM margin, hinge loss, dual SVM, support vectors, Mercer kernels, and the neural tangent kernel. Keep cards atomic: one fact or one derivation step per card, and include a worked numeric instance on at least half of them.
```

### 6. High-stakes role-play (5 personas)

```text
Run a high-stakes role-play for Mathematics for Machine Learning. Choose one persona per session from these five: (a) a skeptical ML research scientist reviewing whether my derivation or proof is rigorous enough for a paper; (b) a numerical linear algebra engineer debugging a production training run where a covariance Cholesky fact, an SVD-based compression, or a gradient check fails; (c) a quantitative risk analyst questioning whether my distance metric, regression calibration, Bayesian uncertainty interval, or PCA variance claim is defensible; (d) a graduate qualifying-exam examiner scoring a timed derivation under pressure; (e) a Bayesian statistician challenging my model-evidence claim, prior specification, Laplace approximation error, or Occam factor interpretation. Stay in persona, ask one demanding scenario question at a time drawn only from the Math_For_ML chapter notes I name, challenge any hand-waving or missing assumption, and give a score out of 5 with the exact line or formula that would have earned full marks. Start with the persona I choose.
```

## Progress and spaced-review tracker

| [ ] | Daily skill | Cold drill | Solo pass | D+1 | D+3 | D+7 | D+16 | Confidence 1–5 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [ ] | Day 1 — linear systems, RREF, rank, change of basis | | | | | | | |
| [ ] | Day 2 — norms, inner products, SPD, Mahalanobis | | | | | | | |
| [ ] | Day 3 — Gram-Schmidt and orthogonal projections | | | | | | | |
| [ ] | Day 4 — determinant, trace, eigen, Cholesky | | | | | | | |
| [ ] | Day 5 — SVD, low-rank approximation, pseudoinverse | | | | | | | |
| [ ] | Day 6 — Jacobians, Hessians, reverse-mode backprop | | | | | | | |
| [ ] | Day 7 — distributions and change of variables | | | | | | | |
| [ ] | Day 8 — Lagrange multipliers and convexity | | | | | | | |
| [ ] | Day 9 — linear regression, MLE, ridge, model selection | | | | | | | |
| [ ] | Day 10 — Bayesian linear regression, evidence, Laplace, bias–variance | | | | | | | |
| [ ] | Day 11 — PCA, GMM, EM, ELBO, monotonicity | | | | | | | |
| [ ] | Day 12 — SVM margin, dual, KKT, kernels, NTK | | | | | | | |

The Solo pass check is passed only when you derive the key formula from memory and reproduce the worked numeric answer within 10% without notes or AI. Keep every learner artifact public-safe: no private company names, internal hostnames, tickets, local filesystem paths, or confidential data in scripts, notes, or prompts.

## Next step

Start with [[AI/01_Courses/Math_For_ML/01_Linear_Algebra_And_Geometry/01_Linear_Algebra_Vectors_And_Mappings|01 — Linear algebra: vectors, spaces, and mappings]].
