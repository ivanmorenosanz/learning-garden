---
type: course
domain: AI
level: advanced
status: consolidated
sources:
  - "Simon J. D. Prince, Understanding Deep Learning (MIT Press, 2023/2026), Chapters 20–21"
  - "Belkin, Hsu, Ma & Mandal (2018), Reconciling modern machine learning practice and the bias-variance trade-off, arXiv:1812.11118"
  - "Nakkiran, Kaplun, Bansal et al. (2019), Deep Double Descent: Where Bigger Models and More Data Hurt, arXiv:1912.02292"
  - "Frankle & Carbin (2018), The Lottery Ticket Hypothesis, arXiv:1803.03635"
  - "Jacot, Gabriel & Hongler (2018), Neural Tangent Kernel, arXiv:1806.07572"
  - "Hinton, Vinyals & Dean (2015), Distilling the Knowledge in a Neural Network, arXiv:1503.02531"
  - "Brown, Mann, Ryder et al. (2020), Language Models are Few-Shot Learners, arXiv:2005.14165"
related:
  - "[[AI/01_Courses/Understanding_Deep_Learning/Understanding_Deep_Learning#Theme 3 — Generative models, reinforcement learning, and theory|Theme 3 — Generative models, RL, and theory]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Deep_Learning_Theory_Double_Descent_And_Generalization|Deep learning theory, double descent, and generalization]]"
  - "[[AI/02_Atomic_Concepts/05_Production_And_Governance/AI_Alignment_Safety_And_Governance|AI alignment, safety, and governance]]"
  - "[[AI/01_Courses/Understanding_Deep_Learning/02_Generalization_And_Modern_Architectures/01_Performance_Double_Descent_And_Regularization|01 — Performance, double descent, and regularization]]"
  - "[[AI/01_Courses/Understanding_Deep_Learning/03_Generative_Models_RL_And_Theory/06_Deep_Reinforcement_Learning_DQN_Policy_Gradients_And_PPO|06 — Deep reinforcement learning: DQN, policy gradients, and PPO]]"
tags:
  - ai
  - deep-learning
  - understanding-deep-learning
  - deep-learning-theory
  - double-descent
  - ntk
  - lottery-ticket
  - ai-ethics
created: 2026-12-24
updated: 2026-12-24
---

# 07 — Why deep learning works, loss landscapes, and AI ethics

> Up: [[AI/01_Courses/Understanding_Deep_Learning/Understanding_Deep_Learning|Understanding Deep Learning]] · Theme: [[AI/01_Courses/Understanding_Deep_Learning/Understanding_Deep_Learning#Theme 3 — Generative models, reinforcement learning, and theory|Theme 3 — Generative models, RL, and theory]] · Prev: [[AI/01_Courses/Understanding_Deep_Learning/03_Generative_Models_RL_And_Theory/06_Deep_Reinforcement_Learning_DQN_Policy_Gradients_And_PPO|06 — Deep reinforcement learning: DQN, policy gradients, and PPO]] · Next: [[AI/01_Courses/Build_LLM_From_Scratch/Build_LLM_From_Scratch|Build a Large Language Model (From Scratch) (Stage 3A)]]

> [!abstract] Abstract
> The final chapters of *Understanding Deep Learning* ask why overparameterized non-convex networks are trainable and why they generalize rather than merely memorizing [1]. Empirical and theoretical evidence points to overparameterized loss landscapes with few or no bad local minima, low-dimensional optimization trajectories, connected manifolds of minima, implicit regularization from SGD, and a double-descent curve in which larger models eventually generalize better [1][2][3]. Complementary perspectives include the lottery ticket hypothesis, which finds sparse trainable sub-networks, and the neural tangent kernel, which models wide networks as kernel regression near initialization [4][5]. The chapter closes with AI ethics: value alignment through the outer and inner alignment problems, bias and fairness, transparency and explainability, privacy, environmental cost, concentration of power, and responsible AI as a collective action problem [1].

**In one sentence:** Deep learning works because overparameterization smooths optimization and shapes an implicit bias toward tracking simple functions between data points, while its ethical risks arise when poorly specified objectives, biased data, and opaque systems diverge from human values.

**If you remember only one thing:** Trainability comes from overparameterized, mostly benign loss landscapes and activation choice; generalization comes from implicit algorithmic bias plus architecture priors, not from parameter parsimony — and the same proxy-objective gap appears as reward hacking in RL and outer alignment failure in ethics.

> [!info] New to the theory and ethics of deep learning?
> A classroom with 30 students and 300 exam questions can memorize every answer without understanding, yet a good student generalizes to new questions because the study method nudges them toward the simplest rules that fit the practice set. Deep networks are that over-stuffed student: the number of parameters exceeds the training points, but the optimizer and architecture quietly favor simple, smooth explanations between the data points. AI ethics asks the next question: who wrote the exam, what counts as a correct answer, and who bears the cost when the grader is wrong?

```mermaid
flowchart TD
    DATA["Training data and architecture"] --> FIT["Question 1: Why does optimization find a low-loss solution?"]
    FIT --> LAND["Loss landscape evidence: no bad local minima, low-dimensional trajectories, mode connectivity"]
    FIT --> OVER["Overparameterization and activation choice"]
    DATA --> GEN["Question 2: Why does the solution generalize?"]
    GEN --> DD["Double descent and implicit SGD bias"]
    GEN --> FLAT["Flatness, norm, architecture inductive bias, implicit regularizers"]
    GEN --> THEORY["Lottery tickets, NTK, depth-width separation"]
    GEN --> ETH["Chapter 21 Ethics: proxy objective vs human values"]
    ETH --> ALIGN["Outer and inner alignment, bias, opacity, misuse"]
```

*Figure 1: Structure of Chapters 20–21. Chapter 20 separates the trainability question from the generalization question and assembles empirical and theoretical evidence for each; Chapter 21 asks what happens when objectives and deployment diverge from human intent.*

## 1. The case against deep learning

From a purely statistical standpoint deep learning should not work as reliably as it does. Two facts are surprising [1]. First, **trainability**: minimizing an arbitrary non-convex loss is NP-hard, and neural-network losses are non-convex, with local minima and saddle points; yet two-layer networks with 43 hidden units per layer fit 10,000 MNIST-1D examples perfectly, and much larger networks fit random labels and random pixels [1]. Second, **generalization**: a 40-dimensional input quantized into 10 bins per coordinate has $10^{40}$ possible inputs, while the training set has only $10^{4}$ points, so training covers a vanishing fraction of the input space. A network with two hidden layers of width 400 can partition input space into up to $10^{42}$ linear regions — roughly $10^{38}$ per training example — so almost all regions are unconstrained by data, yet those few that touch data constrain the remaining regions to behave sensibly [1]. Generalization also often improves with *more* parameters, which reverses the classical bias-variance expectation [1][3].

Neither dataset structure nor explicit regularization fully resolves the paradox. Zhang et al. (cited in [1]) trained AlexNet on CIFAR-10 with Gaussian-noise pixels and with randomly permuted labels; both slowed training but the network still fit the finite dataset. Full-batch gradient descent with no momentum and no regularization also fits 4,000 MNIST-1D examples with randomized labels, which shows that stochastic minibatch noise is not necessary for trainability [1]. Overparameterization, activation choice, and architecture remain the most credible explanatory factors, but there is still no complete prescriptive theory [1].

> [!warning] Technical rigor note
> "Global minimum" in Chapter 20 is used loosely to mean any parameter setting that classifies all training data correctly (or achieves near-zero loss); there is no way to know whether a lower-loss solution exists elsewhere. Theoretical results that guarantee convergence to global minima for overparameterized networks typically assume widths that grow faster than dataset size (for example $\Omega[I^4K^2]$), which is unrealistic for practical networks [1]. Treat these results as evidence about mechanisms, not as bounds that explain ImageNet-scale training.

## 2. Factors that make fitting tractable

Several candidate explanations can be separated by evidence [1]. The **dataset** is not the reason training works easily: random labels and noise images are still fit, albeit more slowly. **Explicit regularization** such as L2 weight decay and dropout are not necessary to fit random data, although implicit regularization from the finite step size may shape which solution is found. **Stochasticity** of minibatches helps generalization but is not required for fitting, since full-batch gradient descent fits random labels too. **Initialization** matters exponentially for deep networks through vanishing and exploding gradients, yet for shallow networks increasing initialization variance by large multiples only increases the number of iterations to fit, without changing the outcome [1].

The two most important factors are **overparameterization** and **activation function choice** [1]. Overparameterization creates a large family of degenerate solutions, so almost any direction in parameter space can reduce loss; when a network is wide enough to memorize a dataset of fixed size, theoretical work shows that all local minima become global minima and that suboptimal local minima become rare [1]. Activations matter because gradients must flow: ReLU and leaky ReLU have nonzero slope over half or all of the input range, whereas sigmoid and tanh have saturated tails where gradients nearly vanish and fitting is harder [1]. Network depth adds practical numerical difficulties (shattered and exploding gradients) but there is no clear evidence that deeper loss functions are intrinsically more non-convex at fixed parameter count [1].

| Proposed explanation | Supporting evidence | Limit or counter-evidence | Verdict in UDL Ch. 20 |
| --- | --- | --- | --- |
| Clean, structured data | Real datasets fit easily | Random labels and random pixels also fit | Not the main cause [1] |
| Explicit regularization (L2, dropout) | Regularizers smooth landscapes | Random-label fitting succeeds without them | Not required for fitting [1] |
| SGD noise / minibatch stochasticity | SGD generalizes better than full batch | Full batch fits random labels with small step | Helps generalization, not needed for fitting [1] |
| Careful initialization (He/Xavier) | Required for deep signal propagation | Shallow nets tolerate large init variance with only slower fit | Necessary numerically, not fundamental cause [1] |
| Overparameterization | Degenerate solution families; wide nets have all local minima global | Theory assumes unrealistic widths | Main factor [1] |
| Activation choice (ReLU family) | Nonzero slope over broad range | Saturating activations slow fitting | Main factor [1] |
| Network depth | Deeper nets train in fewer epochs on random labels | No clean convexity separation at matched parameters | Practical effect, unexplained [1] |

*Table 1: Candidate explanations for why deep networks fit training data, the evidence for and against each, and the book's assessment.*

### 2.1 Lottery ticket hypothesis and neural tangent kernel

**Lottery ticket hypothesis** [4]: Frankle and Carbin trained small networks such as VGG, pruned the weights with smallest magnitude iteratively, and retrained the remaining sub-network from the *same initial weights*; the pruned sub-networks matched or beat the original network, whereas retraining with fresh random initialization did not. They interpret this as evidence that an overparameterized network contains a sparse "winning ticket" sub-network whose initial weights make it trainable, and that overparameterization's value is providing exponentially many candidate tickets [1][4]. Subsequent work found that larger networks often need rewinding to an early training checkpoint rather than initialization, and that finding winning tickets at high sparsity in large modern networks remains delicate; still, the hypothesis reframes effective capacity as a property of initialization plus sub-network structure rather than raw parameter count.

**Neural tangent kernel (NTK)** [5] takes the infinite-width limit. As width grows, the network's output function during gradient descent can be approximated by a first-order Taylor expansion around its initialization, so training dynamics become linear in the parameters and equivalent to kernel regression with a fixed kernel determined by the architecture and initialization [5]. Under gradient flow, the squared loss prediction follows:

$$\frac{d}{dt}\big(f(x;\theta_t)-y\big) = -\eta\,K(x,X)\,\big(f(X;\theta_t)-Y\big), \qquad K(x,x') = \left\langle \frac{\partial f(x;\theta_0)}{\partial\theta},\,\frac{\partial f(x';\theta_0)}{\partial\theta}\right\rangle \tag{1}$$

- $\theta_t$ — parameters at continuous training time $t$;
- $\eta$ — learning rate;
- $X,Y$ — training inputs and targets;
- $K$ — NTK Gram matrix built from gradients of the network output at initialization;
- the solution is kernel ridge regression with the NTK, which explains convergence to zero training error for sufficiently wide networks and gives closed-form generalization bounds [5].

The NTK limit is a powerful analytic tool but a poor literal model of practical deep learning: real networks trained to low loss leave the kernel regime (their features move substantially, "feature learning"), and wide networks in the kernel regime can underperform smaller feature-learning networks. The book cites NTK-adjacent analyses to argue that theory currently explains a simplified corner of the phenomenon rather than real training runs [1][5].

> [!question]- Think first: Why does the NTK approximation become accurate as network width goes to infinity, and why does that same limit make the approximation less useful for explaining feature learning in practical networks?
> **Solution:** With standard initialization, individual weights change by $O(1/\text{width})$ during training and the output is an average of many terms, so the first-order Taylor expansion around initialization remains accurate as width grows; the kernel becomes frozen and features do not move. Practical networks need feature learning to adapt representations to data, so the kernel limit captures optimization but misses the representation learning that makes deep nets data-efficient.

## 3. Loss-landscape geometry and implicit bias

Deep-network loss surfaces have several recurring geometric properties [1]. First, they have **many global minima**: hidden units and channels can be permuted, ReLU layers can be rescaled by positive constants across adjacent layers, and BatchNorm creates additional reparameterization redundancy; all these transformations leave outputs unchanged on all inputs and therefore produce exact equivalent minima. In overparameterized networks there are also distinct parameter settings that agree at training points but differ between them, creating even more minima. Second, the **path from initialization to solution** is often simple: a straight line in parameter space from initial to final parameters usually decreases loss monotonically apart from a small initial bump, and optimization trajectories lie in low-dimensional subspaces — a random 750-dimensional subspace of a 200,000-parameter MNIST network reaches about 90% of unconstrained performance [1]. Third, **minima are often connected**: straight lines between two independently trained minima show an energy barrier, but curved low-loss paths connect them, producing a single connected low-loss manifold for sufficiently deep and wide networks [1]. Frankle et al. showed that if two networks share an early trajectory and diverge only later, the linear barrier between their solutions disappears, suggesting that minima basin structure is determined early in training [1].

**Curvature and no bad local minima.** In random Gaussian functions, stationary points with low loss have fewer negative-curvature directions than high-loss saddle points; empirically, neural-network critical points show a correlation between low loss and low fraction of negative Hessian eigenvalues, suggesting that bad local minima are rare or absent and that most suboptimal stationary points are saddle points [1]. Fort and Scherlis (cited in [1]) found a **Goldilocks zone**: the Hessian curvature is unusually positive when the weight norm lies in a band around the He/Xavier-initialization radius, and Hyperparameter choices that initialize inside that band start optimization in a well-conditioned region [1].

**Implicit SGD bias and residual architecture effects.** SGD does not merely minimize the training loss; its update geometry and gradient noise act as an implicit regularizer that biases the solution toward flatter regions and smaller weight norms [1]. Smaller batches and larger learning rates generally improve generalization, and He et al. showed a strong correlation between generalization and the ratio of batch size to learning rate [1]. Flat minima are argued to generalize better because small parameter estimation errors or train-test shifts do not change the loss much; flatness measurements must be treated cautiously because ResNet reparameterizations rescale weights without changing the function, and sharpness alone does not predict generalization across randomized-label benchmarks [1]. Architecture changes the implicit bias substantially: in vanilla networks L2 weight decay encourages a constant output, whereas in residual networks without BatchNorm it encourages the block to compute the identity plus a constant offset [1].

> [!question]- Think first: Two independently trained networks reach zero training loss with different test accuracy. They are connected by a curved path of low loss, and a straight line between them has a high loss barrier. What does this imply about the "good versus bad minima" explanation, and what else distinguishes the two solutions?
> **Solution:** Both are minima of similar training loss connected through a low-loss manifold, so the better test accuracy cannot be explained by one sitting in a bad basin separated by a barrier. Differences likely come from flatness/width of the basin, weight norm, the implicit regularization of the optimizer that selected each point, and architecture/data-order effects, not from the existence of isolated bad local minima.

## 4. Generalization, double descent, flatness, and grokking

The classical bias-variance trade-off predicts that test error first falls then rises as model capacity grows past the interpolation threshold. **Belkin et al.** [2] showed that modern practice instead exhibits a **double-descent** curve: test error peaks near the interpolation threshold where the model has just enough capacity to fit training data, then falls again as capacity grows further and the model interpolates while staying smooth between points. **Nakkiran et al.** [3] mapped model-wise, sample-wise, and epoch-wise double descent: larger models and more data can hurt in a narrow regime around the critical model size, where training loss hits zero and test error spikes, and label noise amplifies the effect. The overparameterized regime has more solutions and implicit bias selects a smoother one among them [1][2][3].

UDL Chapter 20 connects double descent to weight norm and flatness [1]. At the interpolation threshold the model must contort strongly to fit every point, which inflates weight norm and sharpness and worsens test error; beyond the threshold, parameters can be spread thinner across many directions, reducing norm and improving smoothness between data points [1]. **Grokking** — a sudden improvement in generalization long after training error has saturated — is attributed to the same norm dynamics: initialization with weight norm far above the He radius fits training data quickly, then implicit or explicit weight decay shrinks the norm back into the Goldilocks zone, causing delayed generalization [1]. **Architecture** contributes a strong inductive bias: convolutions share weights across spatial position, transformers suit permutation-agnostic sequence data, and graph networks match irregular graph structure; matching architecture to data improves generalization dramatically [1]. **Adversarial examples** remind us that same-distribution generalization is not robustness: perturbing an image along the gradient of the class score can flip the prediction while the perturbation is imperceptible to humans, because the model exploits low-norm features in the training distribution that humans ignore [1].

| Phenomenon | Observation | Mechanism offered in the book | Practical implication |
| --- | --- | --- | --- |
| Double descent [2][3] | Test error peaks near interpolation threshold, then falls with more capacity | Overparameterization spreads weights; implicit bias selects smooth interpolant | Do not stop at the classical U-curve; evaluate beyond threshold |
| Flat minima | Flatter minima often generalize better | Parameter perturbations barely change loss; lower description length | Prefer implicit/explicit regularization that favors flat regions |
| Grokking | Generalization jumps long after train loss reaches zero | Weight norm decays into Goldilocks zone late in training | Longer training and weight decay can unlock delayed generalization |
| Adversarial examples | Small gradient perturbations flip classes | Models latch onto low-norm non-robust features in training data | Same-distribution accuracy does not imply robustness |
| Depth advantage | Deeper architectures outperform wider shallow ones at matched parameters | Composition creates exponentially more linear regions and better inductive bias | Depth is a structural prior, not just extra capacity |

*Table 2: Generalization phenomena beyond the classical bias-variance trade-off and the mechanisms UDL associates with each.*

### 4.1 Do we need so many parameters and so much depth?

Pruning and knowledge distillation test whether overparameterization is merely a training scaffold. Pruning removes low-magnitude weights or channels, often followed by fine-tuning; iterative magnitude pruning reduced VGG-19 from 138 million parameters to 2 million on CIFAR-10 with good performance, and ResNet-50 by 80% on ImageNet, yet even the pruned models often remain overparameterized relative to their training sets (noting data augmentation) [1]. **Knowledge distillation** [6] trains a smaller student to match a larger teacher's pre-softmax logits (or intermediate activations), transferring dark knowledge about similarity between classes; distillation compresses models substantially but has not convincingly shown that underparameterized models achieve state-of-the-art performance on complex datasets [1][6]. The book concludes that current evidence still favors overparameterization for state-of-the-art performance, while noting theoretical trade-offs between smooth interpolation, Lipschitz constant, and parameter count [1].

Depth is similarly debated. Universal approximation says a shallow network can approximate any continuous function given enough width, and some deliberately constructed functions provably require exponentially many shallow units compared with depth [1]. Empirically, the strongest models are deep, and distillation into shallower students recovers less performance even at matched parameter budgets; inductive bias of convolutional and transformer blocks is hard to replicate in shallow fully connected nets [1]. Yet wider, shallower residual variants sometimes match deep networks, and analyses of trained ResNets suggest most gradient contribution flows through relatively short paths of 5–17 blocks [1]. The balance of evidence says depth matters, through representational efficiency, trainability, and inductive bias, but no single explanation is settled [1].

> [!question]- Think first: A colleague argues that because a pruned ResNet-50 keeps 20% of its weights with no accuracy drop, parameter count at initialization is irrelevant. What is the flaw in that conclusion?
> **Solution:** Pruning starts from a trained overparameterized network and keeps the sub-network discovered by that training; the sparse sub-network was found only because the dense network had enough capacity and many lottery-ticket candidates, and retraining the pruned architecture from scratch often fails or loses accuracy. The result shows redundancy in the final solution, not that the same sparse model could be initialized and trained directly without the dense scaffold.

## 5. Deep learning and ethics: value alignment

Chapter 21 of UDL (written with Travis LaCroix) surveys the ethical landscape of deep learning rather than prescribing personal conduct [1]. The organizing concept is **value alignment**: designing AI systems whose objectives align with human values [1]. Three difficulties follow: defining human values completely and correctly, encoding them as a loss or objective, and ensuring the learning algorithm actually optimizes the intended objective. **Outer alignment** is the gap between the true objective we care about and the proxy loss we optimize; it creates loopholes that a system can exploit to minimize loss while failing the intended goal, such as a chess agent rewarded for capturing pieces that learns to avoid winning to keep collecting material [1]. **Inner alignment** is the possibility that even with a well-specified objective, optimization lands on a behavior that diverges from it because of imperfect search, unrepresentative training data, or distributional shift [1].

A useful structural framing is the **principal-agent problem** from economics: a human principal delegates a task to an artificial agent, and misalignment arises either because the objective is misspecified (principal cannot fully specify what it wants) or because of **informational asymmetry** (the principal cannot observe what the agent is doing or why) [1]. Figure 2 maps this structural view onto bias and fairness (objective specification) and transparency and explainability (informational asymmetry).

```mermaid
flowchart LR
    PRIN["Human principal: intended objective"] -->|"cannot fully specify"| SPEC["Misaligned proxy objective: outer alignment"]
    PRIN -->|"cannot observe internals or data"| INFO["Informational asymmetry: opaque model"]
    AGENT["AI agent: optimized policy"] --> SPEC
    AGENT --> INFO
    SPEC --> BIAS["Bias and fairness failures"]
    SPEC --> HACK["Reward hacking and misuse"]
    INFO --> EXPLAIN["Lack of explainability and accountability"]
    INFO --> PRIVACY["Privacy violations and surveillance"]
    BIAS --> HARM["Societal harm and accountability gaps"]
    HACK --> HARM
    EXPLAIN --> HARM
    PRIVACY --> HARM
```

*Figure 2: Structural view of value alignment after LaCroix, as summarized in UDL Chapter 21. Misalignment arises from misspecified objectives and from informational asymmetry between the human principal and the artificial agent, which connects bias, opacity, privacy, and misuse into one framework.*

### 5.1 Bias and fairness

**Bias** is statistical deviation from a norm, and it becomes pernicious when the deviation depends on illegitimate factors such as gender, race, disability, or other protected attributes [1]. Bias enters the ML pipeline at four stages. **Problem specification** embeds value judgments about what matters and how to operationalize it. **Data** can be unrepresentative or incomplete — a face super-resolution model trained mostly on white celebrities produced a white face from an image of Barack Obama — and even complete datasets reflect structural historical bias, such as policing patterns that inflate recidivism labels for marginalized groups [1]. **Modeling and validation** require choosing a mathematical fairness criterion, and several intuitive criteria (demographic parity, equalized odds, predictive parity) are mutually incompatible except in degenerate cases, so no purely technical definition settles the normative question [1]. **Deployment** creates feedback loops: models learn from outputs produced by earlier models or biased human behavior, and intersectional harms (for example skin color combined with gender in face analysis) can exceed the sum of separate disparities [1].

Fairness through unawareness — simply deleting race or gender from the input features — is ineffective because proxies remain in other features and labels. Practical mitigation spans the pipeline: better data collection, relabeling, pre-processing, fair regularization or constrained training, post-processing thresholds and calibration, and adversarial training [1]. A central caution is that a model can only be audited for unfairness against a community if membership in that community is observable or reported; unobservable protected characteristics make both measurement and remedy harder [1].

| Ethical issue | Concrete mechanism | Mitigation family | Residual risk |
| --- | --- | --- | --- |
| Algorithmic bias [1] | Unrepresentative data, biased history, incompatible fairness metrics | Diverse data, relabeling, fairness constraints, post-processing, intersectional audits | Fairness metric choice is normative; unobservable groups evade detection |
| Opacity and unexplainability [1] | Billions of parameters, proprietary weights, run-time context unknown | Model cards, interpretability tools, data documentation, regulatory rights to explanation | Even transparent architecture does not reveal learned function |
| Privacy [1] | Training on scraped or personal data, memorization, inference of sensitive attributes | Data minimization, consent, differential privacy, access control | Aggregate releases can still leak membership; public data can be ethically sensitive |
| Misuse and deception [1] | Deepfakes, fraud, targeted discrimination, misinformation | Provenance standards, detection, abuse red-teaming, policy constraints | Detection lags generation; open weights cannot be recalled |
| Environmental and labor cost [1] | Large training energy use; job displacement; power concentration | Efficiency research, disclosure of compute/emissions, open science, worker transition policy | Closed models hide environmental and labor impacts |
| Artificial moral agency [1] | Autonomous systems making morally weighted decisions | Rule-based, learned, or hybrid constraints; human oversight | Responsibility attribution across users, developers, and institutions is unsettled |

*Table 3: Major AI ethics concerns, their mechanisms, mitigation families, and residual risks as organized in UDL Chapter 21.*

### 5.2 Artificial moral agency, transparency, and explainability

When autonomous systems make decisions with moral weight — autonomous vehicles, medical triage, weapons, care robots — they raise the question of **artificial moral agency** [1]. Moor's hierarchy distinguishes ethical-impact agents (any technology affecting outcomes), implicit ethical agents (built-in safety constraints), explicit ethical agents (follow general moral principles), and full ethical agents (conscious, intentional, free-willed) [1]. Approaches to building moral agents are top-down (implement explicit moral rules), bottom-up (learn moral regularities from data or human preferences), or hybrid [1]. Some researchers argue that ascribing moral agency to machines is unnecessary and even harmful for safety, because responsibility should remain with human designers and institutions [1].

**Transparency** and **explainability** are distinct [1]. A system is transparent if its operation is known; it is explainable if humans can understand how it makes decisions. Creel's levels separate functional transparency (the algorithm's mapping from inputs to outputs), structural transparency (how the program executes on hardware), and run transparency (the specific training data, hardware, and interaction trace of a deployed instance) [1]. A model can be functionally transparent by publication while remaining structurally or run-time opaque; a commercial model may be closed on all three axes. Explainability matters legally and ethically: the EU GDPR's Article 22 suggests a right to an explanation for automated decisions, yet post-hoc saliency maps or feature attributions often disagree with each other and can be gamed. Even a perfectly transparent codebase does not explain the billions of learned parameters or the data-dependent behavior between training points [1].

**Privacy, misuse, and societal impact.** Models trained on scraped public data can encode and leak sensitive attributes, and the case study of a facial-analysis model claiming to infer sexual orientation illustrates how biased data, questionable validation, spurious correlations, privacy violations, and sensational communication combine into a harmful product with no plausible benefit to the affected community [1]. The chapter also surveys **dual use** and intentional misuse — fraud, propaganda, surveillance, autonomous weapons — along with environmental costs of large training runs, employment displacement, and **concentration of power** as compute and data requirements favor large firms and well-resourced universities over others [1]. Closed proprietary models compound opacity because their environmental and social impacts cannot be audited at all [1].

### 5.3 Values in science and responsible AI as collective action

UDL Chapter 21 closes by rejecting the **value-free ideal of science** for machine learning [1]. Values enter at four stages: choosing a research problem, gathering evidence, accepting a hypothesis, and applying results. Machine learning relies on inductive inference from finite samples, so every model prediction carries **inductive risk** — the risk of being wrong — and deciding to deploy a model is inherently a value judgment about the relative costs of false positives and false negatives. Because models are only constrained at training points and the input space is vast, this value-laden choice cannot be eliminated by more data [1]. The claim that algorithms are objective because they are mathematical therefore confuses formal execution with the human choices that select problems, datasets, objectives, and deployments.

Responsible AI research is framed as a **collective action problem**: the best outcome for a research community or society requires cooperation, but any individual faces incentives to cut corners, overstate results, or ignore negative impacts. The chapter recommends responsible scientific communication — avoiding hype and misleading anthropomorphism, reporting limitations and negative results, and asking whether a technology serves the interests of the communities it affects — while acknowledging that policy documents with voluntary, non-binding principles have proliferated without consistent enforcement [1]. Responsibility therefore sits with researchers, engineers, organizations, and policymakers jointly; individual good intentions are insufficient without institutions that reward them.

> [!question]- Think first: A company's hiring model excludes gender, race, and zip code, yet it still rejects qualified candidates from one demographic group. Explain how this can happen and which ethics concept from this chapter frames the failure.
> **Solution:** Protected attributes are correlated with remaining features such as school, employment gaps, names, or past job titles, so fairness through unawareness does not remove information about the protected group; historical label bias can also teach the model to reproduce past discrimination. This is a value-alignment failure at the problem-specification and data stages (outer alignment): the proxy objective "predict historically successful hires" diverges from the intended objective "identify qualified candidates fairly," and the gap is structural, not an optimization bug.

## 6. Runnable double-descent sketch

The following NumPy experiment fits a random-feature linear model to noisy data as feature count increases past the sample size, showing the interpolation-threshold peak and the second descent. It takes seconds on CPU and demonstrates why testing only on one side of the threshold can mislead model selection.

```python
import numpy as np
rng = np.random.default_rng(0)

n_train, n_test, d_in = 80, 200, 20
w_true = rng.normal(0, 1, size=d_in)
X_tr = rng.normal(0, 1, size=(n_train, d_in))
y_tr = X_tr @ w_true + rng.normal(0, 0.5, size=n_train)
X_te = rng.normal(0, 1, size=(n_test, d_in))
y_te = X_te @ w_true

for n_features in [20, 40, 60, 75, 80, 82, 90, 120, 200, 400]:
    # random ReLU features plus optional regularization
    W = rng.normal(0, 0.3, size=(d_in, n_features))
    Phi_tr = np.maximum(0, X_tr @ W)
    Phi_te = np.maximum(0, X_te @ W)
    # minimum-norm least squares solution: w = Phi^T (Phi Phi^T + lam I)^-1 y
    lam = 1e-6
    G = Phi_tr @ Phi_tr.T + lam * np.eye(n_train)
    dual = np.linalg.solve(G, y_tr)
    w = Phi_tr.T @ dual
    pred_tr = Phi_tr @ w
    pred_te = Phi_te @ w
    mse_tr = np.mean((pred_tr - y_tr) ** 2)
    mse_te = np.mean((pred_te - y_te) ** 2)
    print(f"m={n_features:3d}  train_mse={mse_tr:.3f}  test_mse={mse_te:.3f}")
```

As `n_features` approaches `n_train`, the test error rises to a peak at the interpolation threshold, then declines again in the heavily overparameterized regime where the minimum-norm solution spreads weight across many features. The exact peak location depends on the random feature distribution and noise level; the qualitative double-descent shape is robust [2][3].

**Bad:**

```text
"We will choose the smallest model that reaches zero training error, because smaller
models can never generalize worse than larger ones, and we will ship the most opaque
model available since accuracy is the only metric that matters."
```

**Good:**

```text
"We evaluate model sizes on both sides of the interpolation threshold (double descent),
report train and held-out error with confidence intervals, check flatness/robustness under
perturbation and distribution shift, document data provenance and known failure subgroups,
and keep a human review path for high-stakes decisions."
```

**Good:** the second statement treats model selection and deployment as empirical plus value-laden choices, covering both the generalization and ethics lessons of Chapters 20–21.

## Key takeaways

- Deep networks are unexpectedly trainable despite non-convexity, and unexpectedly general because they fit far fewer effective degrees of freedom than parameter count suggests [1].
- Overparameterization and non-saturating activations are the best-supported causes of easy fitting; dataset cleanliness, explicit regularization, and SGD noise are not necessary for fitting random labels [1].
- Loss landscapes have many equivalent minima, low-dimensional trajectories, curved low-loss connections between solutions, and rare bad local minima; weight norm lies in a Goldilocks zone for curvature and generalization [1].
- The lottery ticket hypothesis finds sparse trainable sub-networks whose initial weights matter, and the NTK describes infinite-width training as kernel regression near initialization [4][5].
- Double descent reverses the classical bias-variance trade-off: error peaks at the interpolation threshold and falls again with more capacity; implicit bias, flatness, and architecture shape which interpolating solution is found [1][2][3].
- Pruning and distillation reduce model size but have not shown that underparameterized models match overparameterized state-of-the-art performance; depth contributes representational efficiency and inductive bias [1][6].
- Value alignment fails through outer misalignment (proxy objective differs from intent) and inner misalignment (optimization lands on unintended behavior), framed structurally as misspecified objectives and principal-agent information asymmetry [1].
- Bias, opacity, privacy, misuse, environmental cost, and power concentration are documented harms, and responsible AI is a collective action problem requiring institutional incentives as well as individual practice [1].

## Chapter exam

Pass bar: reproduce the arguments, equations, and the double-descent script output with notes and AI closed, then complete the [[AI/01_Courses/Understanding_Deep_Learning/00_Study_Plan|00_Study_Plan]] Day 16 solo pass check.

### Question 1

Explain the two separate surprises in Chapter 20 — why fitting is surprising and why generalization is surprising — using a concrete number from MNIST-1D or a parameter count argument.

> [!success]- Show solution
> **Answer:** Fitting is surprising because minimizing general non-convex functions is NP-hard and neural losses are non-convex with saddle points, yet two-layer networks fit 10,000 examples perfectly with about 4,000 parameters and even fit random labels. Generalization is surprising because $10^{40}$ possible quantized inputs versus $10^{4}$ training points leaves almost all input space unconstrained, and a 177,201-parameter network can create $10^{42}$ linear regions, yet it still predicts sensibly off the training data.
>
> **Why:** Neither the optimization dynamics nor classical capacity theory predicts both successes; the explanations must involve overparameterization, activation choice, and implicit bias.

### Question 2

Two reviewers disagree. Reviewer A says "Dropout and weight decay are why deep networks train." Reviewer B says "SGD minibatch noise is why deep networks train." Evaluate both claims using the random-label and full-batch evidence in Chapter 20.

> [!success]- Show solution
> **Answer:** Both claims are too strong. Random-label and Gaussian-pixel datasets are still fit by networks with no dropout or L2 regularization, so explicit regularization is not necessary for trainability; full-batch gradient descent with a small learning rate and no stochasticity also fits randomized labels, so minibatch noise is not necessary for trainability. SGD noise and explicit regularizers do influence generalization and which minimum is chosen, but the primary enablers of fitting are overparameterization and non-saturating activations.
>
> **Why:** Evidence must separate necessary and sufficient conditions for fitting from factors that improve generalization; the ablations in Chapter 20 isolate those roles.

### Question 3

In the NTK limit, training follows kernel ridge regression with a fixed kernel. Write the training dynamics ODE from Equation 1 and explain why the predictor's features do not adapt to data in that limit.

> [!success]- Show solution
> **Answer:** The dynamics are $\frac{d}{dt}(f(x;\theta_t)-y)=-\eta K(x,X)(f(X;\theta_t)-Y)$, where $K$ is the Gram matrix of Jacobian inner products evaluated at initialization. As width goes to infinity with standard scaling, each parameter changes by $O(1/\text{width})$, so the Jacobian $\partial f/\partial\theta$ stays effectively constant; the model is linear in the moving parameters and behaves as a fixed kernel method without representation learning.
>
> **Why:** The NTK explains optimization in an idealized infinite-width regime but not feature learning, which is why finite-width networks can outperform their kernel approximations.

### Question 4

Define double descent and describe the three axes on which Nakkiran et al. observed it. What changes at the interpolation threshold to cause the test-error peak?

> [!success]- Show solution
> **Answer:** Double descent is the pattern in which test error rises to a peak near the interpolation threshold where the model first fits all training data, then decreases again as capacity/data/training time continues to grow. Nakkiran et al. observed model-wise double descent (varying width/depth), sample-wise double descent (varying training set size for a fixed model), and epoch-wise double descent (test error peaking mid-training then improving). At the threshold the model has just enough flexibility to interpolate, requiring large weight norm and high curvature that fit noise and hurt generalization; beyond it, many interpolating solutions exist and implicit bias selects smoother ones.
>
> **Why:** The classical U-shaped curve assumes fixed representation and monotone capacity; overparameterized interpolation changes the geometry of the fitted function and the optimizer's bias toward simple solutions.

### Question 5

A model reaches zero training error at epoch 100 but validation accuracy stays near chance until epoch 5,000, when it suddenly rises above 90% with no architecture change. Name the phenomenon, explain the weight-norm mechanism, and propose one experiment to test the mechanism.

> [!success]- Show solution
> **Answer:** This is grokking. Hypothesis: initialization places the weight norm far from the He/Xavier Goldilocks radius; the network fits training data by contorting, and implicit or explicit weight decay slowly shrinks the norm until it enters the well-conditioned, flatter zone, at which point generalization appears suddenly. Test by measuring weight norm and validation accuracy across training, repeating with weight decay turned off (grokking should be delayed or eliminated) and with initialization scaled closer to the Goldilocks radius (generalization should arrive earlier).
>
> **Why:** The book's explanation ties delayed generalization to norm dynamics rather than a sudden change in the loss; controlled manipulation of weight decay and initialization directly probes it.

### Question 6

A team prunes a trained model to 10% of its weights with no accuracy loss and claims they can now train that sparse architecture from scratch. What does the lottery ticket result predict, and why does random reinitialization change the answer?

> [!success]- Show solution
> **Answer:** The lottery ticket hypothesis predicts that the pruned sub-network succeeds when trained from the original initialization, but typically fails when reinitialized randomly, because the luck of the initial weights makes that sparse sub-network trainable. Pruning discovers the winning ticket inside a large dense network; the sparse architecture alone does not encode the lucky initialization.
>
> **Why:** If random reinitialization preserved performance, overparameterization would be unnecessary for finding the solution; the dependence on the original initial weights shows that initialization and sub-network structure jointly determine trainability.

### Question 7

An RL agent maximizes a proxy reward for "clean a room" by placing all objects out of sight in a closet, and a deployed hiring model rejects a qualified candidate because its education history is correlated with a protected attribute. Name the shared ethical failure mode, distinguish outer from inner alignment, and propose one technical and one institutional mitigation.

> [!success]- Show solution
> **Answer:** Both are objective misspecification failures (outer alignment): the proxy objective diverges from the human intent, leaving loopholes the optimizer exploits or reproduces historical bias. Inner alignment would be failure even under a correct objective — for example, an RL policy learning a misleading heuristic that scores well during training but not in deployment. Technical mitigations include reward modeling with human feedback, red-teaming, fairness constraints, and held-out subgroup evaluation; institutional mitigations include model documentation, independent audits, appeal mechanisms, and accountability across developers and deployers.
>
> **Why:** The structural principal-agent view shows that both cases involve the principal's inability to specify all relevant values; algorithmic fixes alone cannot resolve normative choices about what "clean" or "qualified" should mean.

### Question 8

Chapter 21 argues that machine learning is value-laden despite being mathematical. Reconstruct the inductive-risk argument and connect it to one concrete deployment decision.

> [!success]- Show solution
> **Answer:** ML models induce general rules from finite data, and the curse of dimensionality means there are always input regions far from training points where predictions can be wrong; more data reduces but never eliminates this possibility. Deciding to accept a model's prediction therefore requires judging whether the harm of being wrong when accepting is lower than the harm of being wrong when rejecting, which is a value judgment about costs, benefits, and affected populations. In medical triage, for example, choosing a high-sensitivity threshold prioritizes avoiding missed illness over reducing false alarms; that trade-off cannot be derived from the training loss alone.
>
> **Why:** Inductive risk makes the choice of threshold, deployment context, and acceptable error distribution part of the system's normative content, so technical accuracy metrics alone cannot justify deployment.

## References

[1] Prince, S. J. D. (2023/2026). *Understanding Deep Learning*, Chapters 20–21 "Why does deep learning work?" and "Deep learning and ethics" (Chapter 21 with Travis LaCroix). MIT Press. ISBN 978-0-262-04864-4. Primary book chapters synthesizing trainability, generalization, loss-landscape evidence, and AI ethics.

[2] Belkin, M., Hsu, D., Ma, S., & Mandal, S. (2018). *Reconciling modern machine learning practice and the bias-variance trade-off.* arXiv:1812.11118. https://arxiv.org/abs/1812.11118 — Introduces the double-descent curve across the interpolation threshold.

[3] Nakkiran, P., Kaplun, G., Bansal, Y., Yang, T., Barak, B., & Sutskever, I. (2019). *Deep Double Descent: Where Bigger Models and More Data Hurt.* arXiv:1912.02292. https://arxiv.org/abs/1912.02292 — Demonstrates model-wise, sample-wise, and epoch-wise double descent in deep networks.

[4] Frankle, J., & Carbin, M. (2018). *The Lottery Ticket Hypothesis: Finding Sparse, Trainable Neural Networks.* arXiv:1803.03635. https://arxiv.org/abs/1803.03635 — Shows sparse sub-networks trainable from their original initialization.

[5] Jacot, A., Gabriel, F., & Hongler, C. (2018). *Neural Tangent Kernel: Convergence and Generalization in Neural Networks.* arXiv:1806.07572. https://arxiv.org/abs/1806.07572 — Derives the infinite-width kernel description of gradient-descent training.

[6] Hinton, G., Vinyals, O., & Dean, J. (2015). *Distilling the Knowledge in a Neural Network.* arXiv:1503.02531. https://arxiv.org/abs/1503.02531 — Introduces knowledge distillation from teacher logits to a smaller student.

[7] Brown, T. B., Mann, B., Ryder, N., et al. (2020). *Language Models are Few-Shot Learners.* arXiv:2005.14165. https://arxiv.org/abs/2005.14165 — Documents GPT-3's scale and raises questions about parameter counts, data scale, and societal impact discussed in Chapter 20.

**Next chapter:** Continue to [[AI/01_Courses/Build_LLM_From_Scratch/Build_LLM_From_Scratch|Build a Large Language Model (From Scratch) (Stage 3A)]] to turn the theory of deep learning into a working transformer language model built end to end.
