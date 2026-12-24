---
type: course
domain: AI
level: intermediate
status: consolidated
sources:
  - "Deisenroth, Faisal & Ong (2020), Mathematics for Machine Learning, Cambridge University Press, ISBN 978-1-108-45514-5 — Parts I–II (Chapters 1–12)"
  - "Glorot & Bengio (2010), Understanding the difficulty of training deep feedforward neural networks, AISTATS"
  - "Vaswani et al. (2017), Attention Is All You Need, arXiv:1706.03762"
  - "Su et al. (2021), RoFormer: Enhanced Transformer with Rotary Position Embedding, arXiv:2104.09864"
  - "Hu et al. (2021), LoRA: Low-Rank Adaptation of Large Language Models, arXiv:2106.09685"
related:
  - "[[AI/00_MOCs/MOC_AI|AI Engineering MOC]]"
  - "[[AI/01_Courses/Math_For_ML/00_Study_Plan|00 — Study plan]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Mathematics_For_AI|Mathematics for AI]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Deep_Learning_And_Autograd|Deep Learning and Autograd]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Classical_ML_And_Evaluation|Classical ML and Evaluation]]"
  - "[[AI/99_Meta/AI_Glossary|AI Glossary]]"
tags:
  - ai
  - math
  - linear-algebra
  - calculus
  - probability
  - optimization
  - course
  - moc
created: 2026-12-24
updated: 2026-12-24
---

# Mathematics for Machine Learning — master course map

> Up: [[AI/00_MOCs/MOC_AI|AI Engineering MOC]] · Related: [[AI/02_Atomic_Concepts/01_Foundations/Mathematics_For_AI|Mathematics for AI]] · [[AI/02_Atomic_Concepts/01_Foundations/Deep_Learning_And_Autograd|Deep Learning and Autograd]] · [[AI/02_Atomic_Concepts/01_Foundations/Classical_ML_And_Evaluation|Classical ML and Evaluation]]

> [!abstract] Abstract
> This course is a chapter-by-chapter mathematical spine for machine learning built on Deisenroth, Faisal & Ong's *Mathematics for Machine Learning* (2020) [1]. It covers the three mathematical foundations of learning systems: linear algebra and geometry (Chapters 2–4), vector calculus, probability, and continuous optimization (Chapters 5–7), and four canonical machine learning problems that apply those tools—linear regression, principal component analysis, Gaussian mixture models, and support vector machines (Chapters 8–12) [1]. Each chapter pairs formal definitions and proofs with worked numbers, runnable NumPy verification, and explicit links to modern model-building practice such as attention scaling, rotary position embeddings, and low-rank adaptation [2][3][4]. The expected outcome is the ability to derive, implement, and debug the linear-algebraic and probabilistic primitives behind modern AI systems without relying on black-box libraries.

**In one sentence:** This course turns the mathematics of Deisenroth, Faisal & Ong into a working toolset—vectors, geometry, decompositions, calculus, probability, and optimization—and applies it to regression, PCA, Gaussian mixtures, and SVMs.

**If you remember only one thing:** Machine learning is data as vectors, a model as a mapping or distribution, and learning as optimization; every later algorithm is a composition of the linear-algebraic, geometric, probabilistic, and calculus primitives built in the first three themes.

## Start here

- [[AI/01_Courses/Math_For_ML/00_Study_Plan|00 — Study plan (10-day mastery ladder)]] — **start here**; the day-by-day skill ladder, cold drills, topic AI tutor prompts, setup checklist, and spaced-review tracker.
- [[AI/01_Courses/Math_For_ML/01_Linear_Algebra_And_Geometry/01_Linear_Algebra_Vectors_And_Mappings|01 — Linear algebra: vectors, spaces, and linear mappings]] — Chapter 1; systems of linear equations, Gaussian elimination, vector spaces, independence, basis, and change of basis.
- [[AI/01_Courses/Math_For_ML/01_Linear_Algebra_And_Geometry/02_Analytic_Geometry_Inner_Products_And_Projections|02 — Analytic geometry: inner products and projections]] — Chapter 2; norms, inner products, SPD matrices, Mahalanobis distance, Gram-Schmidt, and orthogonal projections.
- [[AI/01_Courses/Math_For_ML/01_Linear_Algebra_And_Geometry/03_Matrix_Decompositions_Eigen_SVD_And_Cholesky|03 — Matrix decompositions: eigen, SVD, and Cholesky]] — Chapter 3; determinants, trace, eigenvalues, spectral theorem, Cholesky, SVD, low-rank approximation, and the pseudoinverse.

## The 60-second mental model

The book's Part I builds four tools, and Part II applies them to four machine learning pillars. A vector is the data point; a matrix is the linear map or dataset; an inner product turns a vector space into a geometry; a matrix decomposition exposes the directions and scales hidden inside a transformation. Calculus supplies the gradient, probability supplies uncertainty and likelihood, and optimization turns both into parameter updates.

```mermaid
flowchart TB
    LA["Theme 1 — Linear Algebra & Geometry: vectors, bases, norms, projections, eigen/SVD"] --> VC["Theme 2 — Calculus: Jacobians, chain rule, backpropagation"]
    LA --> PR["Theme 2 — Probability: distributions, change of variables, likelihood"]
    LA --> OP["Theme 2 — Optimization: gradients, Lagrange, convexity"]
    VC --> ML["Theme 3 — Central ML Problems: regression, PCA, GMM/EM, SVM"]
    PR --> ML
    OP --> ML
    ML --> REG["Linear regression & model selection"]
    ML --> PCA["PCA & low-rank approximation"]
    ML --> GMM["Gaussian mixture models & EM"]
    ML --> SVM["Support vector machines & kernels"]
```

*Figure 1: Dependency map of the three themes. Theme 1 supplies the geometry and decompositions consumed by Themes 2 and 3; Theme 2 supplies the calculus, probability, and optimization machinery; Theme 3 combines all of them into the four pillars of machine learning [1].*

## Theme 1 — Linear Algebra and Geometry

*Chapters 2–4 of the book: study vectors, vector spaces, linear mappings, inner products, and matrix decompositions. These chapters are the vocabulary for every representation and every matrix operation in deep learning.*

| Chapter | Core question | Key objects | Canonical link |
| --- | --- | --- | --- |
| [[AI/01_Courses/Math_For_ML/01_Linear_Algebra_And_Geometry/01_Linear_Algebra_Vectors_And_Mappings\|01 — Linear algebra: vectors, spaces, and mappings]] | When does a linear system have a unique solution, and what is a linear map? | Gaussian elimination, RREF, rank, basis, change of basis, affine subspaces | [[AI/02_Atomic_Concepts/01_Foundations/Mathematics_For_AI\|Mathematics for AI]] |
| [[AI/01_Courses/Math_For_ML/01_Linear_Algebra_And_Geometry/02_Analytic_Geometry_Inner_Products_And_Projections\|02 — Analytic geometry: inner products and projections]] | How do we measure length, angle, similarity, and projection? | $\ell_1/\ell_2/\ell_\infty$ norms, SPD matrices, Mahalanobis distance, Gram-Schmidt, rotations | [[AI/02_Atomic_Concepts/01_Foundations/Mathematics_For_AI\|Mathematics for AI]] |
| [[AI/01_Courses/Math_For_ML/01_Linear_Algebra_And_Geometry/03_Matrix_Decompositions_Eigen_SVD_And_Cholesky\|03 — Matrix decompositions: eigen, SVD, and Cholesky]] | What are the intrinsic directions and scales of a matrix? | Determinant, trace, eigendecomposition, Cholesky, SVD, pseudoinverse | [[AI/02_Atomic_Concepts/01_Foundations/Deep_Learning_And_Autograd\|Deep Learning and Autograd]] |

## Theme 2 — Calculus, Probability, and Optimization

*Chapters 5–7 of the book: vector calculus gives gradients and Jacobians, probability gives distributions and likelihood, and optimization gives the rules for finding minima and maxima under constraints.*

| Chapter | Core question | Key objects | Canonical link |
| --- | --- | --- | --- |
| [[AI/01_Courses/Math_For_ML/02_Calculus_Probability_And_Optimization/01_Vector_Calculus_Jacobians_And_Backpropagation\|01 — Vector calculus, Jacobians, and backpropagation]] | How does a change in input move the output, and how is that computed efficiently? | Partial derivatives, gradients, Jacobians, Hessians, chain rule, reverse-mode autodiff | [[AI/02_Atomic_Concepts/01_Foundations/Deep_Learning_And_Autograd\|Deep Learning and Autograd]] |
| [[AI/01_Courses/Math_For_ML/02_Calculus_Probability_And_Optimization/02_Probability_Distributions_And_Change_Of_Variables\|02 — Probability distributions and change of variables]] | How do we represent uncertainty, and how do densities transform under maps? | Random variables, expectations, Gaussians, change of variables, Jacobian determinant, likelihood | [[AI/02_Atomic_Concepts/01_Foundations/Mathematics_For_AI\|Mathematics for AI]] |
| [[AI/01_Courses/Math_For_ML/02_Calculus_Probability_And_Optimization/03_Continuous_Optimization_Lagrange_And_Convexity\|03 — Continuous optimization: Lagrange and convexity]] | How do we find minima and maxima, with and without constraints? | Gradient descent, Lagrange multipliers, KKT conditions, convex sets, convex functions, duality | [[AI/02_Atomic_Concepts/01_Foundations/Classical_ML_And_Evaluation\|Classical ML and Evaluation]] |

## Theme 3 — Central Machine Learning Problems

*Chapters 8–12 of the book: the four pillars of machine learning—regression, dimensionality reduction, density estimation, and classification—are rebuilt from the mathematics of Themes 1 and 2.*

| Chapter | Core question | Key objects | Canonical link |
| --- | --- | --- | --- |
| [[AI/01_Courses/Math_For_ML/03_Central_ML_Problems/01_Models_Data_And_Linear_Regression\|01 — Models, data, and linear regression]] | How do we fit a linear model to data and avoid fooling ourselves? | Empirical risk, maximum likelihood, least squares, normal equations, ridge, Bayesian linear regression | [[AI/02_Atomic_Concepts/01_Foundations/Classical_ML_And_Evaluation\|Classical ML and Evaluation]] |
| [[AI/01_Courses/Math_For_ML/03_Central_ML_Problems/02_PCA_GMMs_EM_And_Support_Vector_Machines\|02 — PCA, GMMs, EM, and support vector machines]] | How do we compress data, model its density, and separate classes? | PCA, Gaussian mixtures, EM algorithm, margin maximization, kernels, dual formulation | [[AI/02_Atomic_Concepts/01_Foundations/Classical_ML_And_Evaluation\|Classical ML and Evaluation]] |

## Canonical atomic concepts

These notes are the single source of truth for cross-cutting ideas. Read them before or alongside the course chapters rather than duplicating their deep dives here.

- [[AI/02_Atomic_Concepts/01_Foundations/Mathematics_For_AI|Mathematics for AI]] — vectors, rank, chain rule, autodiff, probability and information-theory formulas, numerical stability.
- [[AI/02_Atomic_Concepts/01_Foundations/Deep_Learning_And_Autograd|Deep Learning and Autograd]] — reverse-mode differentiation, Jacobians in neural layers, and gradient-checking practice.
- [[AI/02_Atomic_Concepts/01_Foundations/Classical_ML_And_Evaluation|Classical ML and Evaluation]] — bias–variance reasoning, cross-validation, classification metrics, and model-selection discipline.
- [[AI/02_Atomic_Concepts/01_Foundations/Probability_Distributions_Bayesian_Inference_And_Information_Theory|Probability Distributions, Bayesian Inference, and Information Theory]] — probability distributions, expectations, Bayesian inference, entropy, and likelihood foundations used in Theme 2 and Theme 3.

## How this course connects to the rest of Learning/AI

The course is the mathematical layer beneath model-building courses. The geometry chapter feeds attention scaling and rotary position embeddings [2][3]; the decomposition chapter feeds PCA, weight compression, and low-rank adaptation [4]; the calculus and probability chapters feed autograd, maximum-likelihood training, and the variational autoencoder; and the central-problems chapter feeds the classical-ML and evaluation material used everywhere else in `Learning/AI`.

| Downstream topic | Course chapter that supplies the mathematics | Anchor |
| --- | --- | --- |
| Attention scaling and cosine similarity | Norms, inner products, Cauchy-Schwarz | [[AI/01_Courses/Math_For_ML/01_Linear_Algebra_And_Geometry/02_Analytic_Geometry_Inner_Products_And_Projections\|02 — Analytic geometry]] |
| Rotary position embeddings (RoPE) | Orthogonal rotations and block-diagonal 2×2 matrices | [[AI/01_Courses/Math_For_ML/01_Linear_Algebra_And_Geometry/02_Analytic_Geometry_Inner_Products_And_Projections\|02 — Analytic geometry]] |
| LoRA and low-rank fine-tuning | SVD, rank, low-rank approximation | [[AI/01_Courses/Math_For_ML/01_Linear_Algebra_And_Geometry/03_Matrix_Decompositions_Eigen_SVD_And_Cholesky\|03 — Matrix decompositions]] |
| Backpropagation and Jacobians | Vector calculus, chain rule, reverse mode | [[AI/01_Courses/Math_For_ML/02_Calculus_Probability_And_Optimization/01_Vector_Calculus_Jacobians_And_Backpropagation\|01 — Vector calculus]] |
| VAEs, normalizing flows, likelihood models | Change of variables, Jacobian determinant, SPD matrices | [[AI/01_Courses/Math_For_ML/02_Calculus_Probability_And_Optimization/02_Probability_Distributions_And_Change_Of_Variables\|02 — Probability distributions]] |
| Gradient descent, Adam, constrained training | Optimization, Lagrange multipliers, convexity | [[AI/01_Courses/Math_For_ML/02_Calculus_Probability_And_Optimization/03_Continuous_Optimization_Lagrange_And_Convexity\|03 — Continuous optimization]] |
| Linear and logistic models, bias–variance | Model fitting, MLE, regularization, model selection | [[AI/01_Courses/Math_For_ML/03_Central_ML_Problems/01_Models_Data_And_Linear_Regression\|01 — Models, data, and regression]] |
| PCA, clustering, SVM classification | Eigen-decomposition, EM, kernels | [[AI/01_Courses/Math_For_ML/03_Central_ML_Problems/01_Models_Data_And_Linear_Regression\|01 — Models, data, and regression]] |

## References

[1] Marc Peter Deisenroth, A. Aldo Faisal, Cheng Soon Ong (2020). *Mathematics for Machine Learning*. Cambridge University Press. ISBN 978-1-108-45514-5. https://mml-book.com — primary textbook; Part I (Chapters 2–7) supplies the mathematical foundations and Part II (Chapters 8–12) applies them to regression, dimensionality reduction, density estimation, and classification.

[2] Ashish Vaswani, Noam Shazeer, Niki Parmar et al. (2017). *Attention Is All You Need*. arXiv:1706.03762. https://arxiv.org/abs/1706.03762 — introduces scaled dot-product attention, which relies on inner products and norm scaling.

[3] Jianlin Su, Yu Lu, Shengfeng Pan et al. (2021). *RoFormer: Enhanced Transformer with Rotary Position Embedding*. arXiv:2104.09864. https://arxiv.org/abs/2104.09864 — defines RoPE using 2×2 orthogonal rotation matrices.

[4] Edward J. Hu, Yelong Shen, Phillip Wallis et al. (2021). *LoRA: Low-Rank Adaptation of Large Language Models*. arXiv:2106.09685. https://arxiv.org/abs/2106.09685 — applies low-rank matrix factorization to adapt large pretrained weights.
