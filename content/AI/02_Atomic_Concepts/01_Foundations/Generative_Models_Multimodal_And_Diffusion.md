---
type: concept
domain: AI
level: intermediate
status: consolidated
sources:
  - "AI Engineering from Scratch, Phase 8 — Generative AI: VAE, GAN, Diffusion, Flow, and VAR"
  - "AI Engineering from Scratch, Phase 4 — Computer Vision Foundations"
  - "AI Engineering from Scratch, Phase 6 — Speech and Audio Foundations"
  - "AI Engineering from Scratch, Phase 12 — Multimodal AI, VLMs, and Embodied Models"
  - "AI Engineering from Scratch, Phase 7 — Transformers, Attention, and Scaling (ViT and Whisper reuse)"
  - "Prince, Understanding Deep Learning (2023/2026), Chapters 14–18"
  - "Goodfellow et al. (2014) — Generative Adversarial Networks; Arjovsky et al. (2017) — Wasserstein GAN"
  - "Kingma and Welling (2013) — Auto-Encoding Variational Bayes; Dinh et al. (2016) — Real NVP; Kingma and Dhariwal (2018) — Glow"
  - "Ho et al. (2020) — DDPM; Song et al. (2020) — DDIM; Lipman et al. (2022) — Flow Matching"
related:
  - "[[AI/02_Atomic_Concepts/01_Foundations/Transformers_Attention_And_KV_Cache|Transformers, Attention, and KV Cache]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Tokenization_And_Embeddings|Tokenization and Embeddings]]"
  - "[[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Embeddings_And_Vector_Search|Embeddings and Vector Search]]"
  - "[[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/RAG_Architecture_And_Lifecycle|RAG Architecture and Lifecycle]]"
  - "[[AI/01_Courses/Understanding_Deep_Learning/Understanding_Deep_Learning|Understanding Deep Learning course]]"
tags:
  - ai
  - ai-engineering
  - generative-models
  - diffusion
  - multimodal
  - vlms
  - vision
  - audio
created: 2026-12-22
updated: 2026-12-24
---

# Generative Models, Multimodal AI, and Diffusion

> Up: [[AI/00_MOCs/MOC_AI|AI Engineering MOC]] · Group: [[AI/00_MOCs/MOC_AI#01 — Foundations and core models|01 — Foundations and core models]]

> [!abstract] Abstract
> Generative models learn to approximate an unknown data distribution through explicit likelihoods, variational bounds, adversarial games, or continuous-time transport. The major families make distinct trade-offs: variational autoencoders optimize the evidence lower bound (ELBO) with a reparameterized latent, generative adversarial networks learn an implicit sampler through a minimax or Wasserstein game [1][2], normalizing flows invertible maps compute exact likelihoods via change of variables [3][4], and diffusion and flow-matching models learn vector fields or noise predictors that transport noise to data over many or few steps [5][6][7]. This atom derives those objectives, contrasts their sampling and stability properties, and connects them to multimodal systems where images, audio, and text share tokenizers or continuous-patch losses.

**In one sentence:** Generative models are different compromises for learning a sampler from an unknown data distribution, and multimodal AI turns pixels, video frames, audio waveforms, and robot actions into tokens or continuous patches that a shared transformer can see, hear, read, generate, and act on.

**If you remember only one thing:** Diffusion and flow matching won visual and audio generation because their training objective is a simple, stable regression (`predict noise` or `predict velocity`) while inference cost is a controllable step count — and on the multimodal side, the entire design space reduces to one question: **when and where do modalities meet?**

## 1. Intuition and mental model

A generative model learns to draw new samples from `p_data(x)`. In high dimensions data sits on a thin manifold (a 512×512 RGB image has roughly 786,000 coordinates), so writing down the density directly is hopeless. Every surviving family makes a different compromise: **explicit tractable** densities (autoregressive models, normalizing flows), **explicit approximate** bounds (VAEs, diffusion), **implicit** generators (GANs), **score/continuous-time** models (score SDEs, flow matching), and **token autoregressive** models (VQ-VAE plus a transformer, VAR). The key split is explicit versus implicit density: with a density you can ask "how likely is this point?" and optimize a stable likelihood bound; with an implicit generator you can only sample, which is why GANs need an adversarial classifier to supply a learning signal [1].

For vision and audio, think in terms of **inductive bias**. A convolution assumes local, translation-equivariant patterns and reuses one small kernel everywhere; a spectrogram turns sound into a 2D time-frequency image; a transformer trades that locality prior for scale and flexibility by cutting any modality into tokens. Vision-language and audio-language models then attach those modality encoders to a language model through a connector, gated cross-attention, or a shared vocabulary. Embodied models go one step further and map observations to actions, with deterministic safety clamps below the learned policy.

```mermaid
flowchart TD
    X0["Clean sample x_0"] --> Q["Forward noising: x_t = sqrt(alpha_bar_t) x_0 + sqrt(1 - alpha_bar_t) eps"]
    EPS["Gaussian noise eps"] --> Q
    Q --> XT["Noisy x_t"]
    XT --> NET["Denoiser epsilon_theta(x_t, t)"]
    T["Timestep embedding"] --> NET
    NET --> LOSS["Training loss: || eps - eps_theta ||^2"]
    XT --> REV["Reverse step: remove predicted noise, add sqrt(beta_t) noise"]
    NET --> REV
    REV --> X0H["Sample x_0 (or latent z_0, then VAE decode)"]
```
*Figure 1: Diffusion training adds noise with a closed-form forward process and trains one denoiser to reverse it.*

## 2. Internal mechanics (deep dive)

### 2.1 The generative taxonomy and the density trade-off

*Table 1: Generative model families.*

| Family | What it learns | Example | Strength | Failure mode |
|---|---|---|---|---|
| Explicit, tractable | Exact `log p(x)` | Autoregressive models, normalizing flows | Clean likelihood | Slow sequential sampling or restrictive invertible layers |
| Explicit, approximate | Lower bound (ELBO) | VAE, diffusion | Stable training | Blurry VAE samples, iterative diffusion cost |
| Implicit | Generator only | GAN | Fast one-shot sharp samples | Unstable minimax training, mode collapse |
| Score / continuous-time | `grad log p(x)` or velocity field | Score SDE, flow matching | Straight paths, fast sampling | Schedule and time-parameterization sensitivity |
| Token autoregressive | Discrete code sequence | VQ-VAE + transformer, VAR | Reuses LLM scaling | Needs a learned tokenizer, long sequences |

A kernel density estimate (KDE) is an explicit normalized function centered on each sample, so evaluating a point sums kernel values and divides by `n * bandwidth`. An implicit generator only maps random numbers to samples and has no closed-form density attached to the points it emits. Before choosing a family, run a five-question triage: what is modeled (pixels, latents, tokens, 3D), explicit or implicit density, one-shot or iterative sampling, conditioning type, and evaluation metric. Also remember that low training loss does not guarantee realistic samples or prompt adherence; every family needs a distribution metric (FID or CMMD), a conditioning metric (CLIP score), and a preference or task check.

### 2.2 VAEs: making the latent code sampleable

A plain autoencoder minimizes `||x - decoder(encoder(x))||^2`, which compresses well but leaves the latent space unstructured: decode a random point and you get noise. A **variational autoencoder (VAE)** makes the encoder output two vectors, `mu` and `log_sigma2`, defines `q(z | x) = N(mu, diag(sigma^2))`, and pulls that distribution toward a fixed prior `N(0, I)` with a KL penalty [8].

The marginal likelihood is intractable because it integrates over all latents, so the VAE optimizes the evidence lower bound. By Jensen's inequality:

$$
\log p(x) \ge \mathbb{E}_{q(z \mid x)}\left[\log p(x \mid z)\right] - D_{KL}\left(q(z \mid x) \,\|\, p(z)\right) = \text{ELBO}.
$$

| Symbol | Meaning |
|---|---|
| $q(z \mid x)$ | Encoder posterior approximated as diagonal Gaussian |
| $p(z)$ | Fixed prior $\mathcal{N}(0, I)$ |
| $p(x \mid z)$ | Decoder likelihood (Gaussian for continuous data, Bernoulli/categorical for bounded data) |
| $\beta$ | Weight on the KL term balancing reconstruction and prior matching |

The gap between $\log p(x)$ and the ELBO is exactly $D_{KL}(q(z\mid x)\|p(z\mid x))$, so maximizing the ELBO maximizes likelihood and tightens the variational approximation. Sampling `z ~ q(z | x)` is not differentiable, so the VAE uses the **reparameterization trick**: `z = mu + sigma * epsilon` with `epsilon ~ N(0, I)`. Gradients flow through `mu` and `sigma`; only the noise sample is outside the computation graph. The loss is the negative ELBO:

```text
recon = ||x - x_hat||^2
kl = 0.5 * sum(exp(log_sigma2) + mu^2 - log_sigma2 - 1)
loss = recon + beta * kl
z = mu + sigma * eps,   sigma = exp(0.5 * log_sigma2)
```

The Gaussian KL is computed in closed form rather than by Monte Carlo. `beta` trades sharpness against structure: too small gives sharp samples but a lumpy code space; too large causes **posterior collapse**, where the encoder ignores `x` and outputs the prior. The toy implementation clamps `log_sigma2` to `[-6, 6]`, trains 40 epochs with `beta = 0.2`, and samples from `N(0, I)` through the decoder. Modern image pipelines use the VAE only as the first-stage compressor for latent diffusion, not as the final generator.

**Bad:** start training with a large `beta` (for example 5.0) and wonder why reconstruction MSE stays high while KL is near zero.

**Good:** anneal `beta` from near zero, lower its final value, or use free bits so inactive dimensions stop being penalized.

> [!question]- Think first: Why does the VAE require the reparameterization trick, and what changes if `beta` is set very high from epoch one?
> **Solution:** Sampling `z ~ q(z | x)` has no derivative with respect to `mu` and `sigma`, so writing `z = mu + sigma * epsilon` with fixed noise moves randomness outside the parameter path and lets gradients flow through `mu` and `sigma`. A very high `beta` makes the KL term dominate, pushing the posterior toward the prior (posterior collapse), so reconstruction stays poor and the decoder outputs the dataset mean.
>
> **Why:** Backpropagation needs a differentiable path through the stochastic node, and the KL term is a regularizer whose weight must be balanced against reconstruction or annealed.

### 2.2.1 Normalizing flows: exact likelihood through invertible maps

A normalizing flow defines a bijection $f: \mathbb{R}^D \to \mathbb{R}^D$ mapping data to a simple base density $p_z$ (usually Gaussian). The change-of-variables formula gives exact likelihood [3][4]:

$$
\log p_x(x) = \log p_z(f(x)) + \log \left|\det \frac{\partial f(x)}{\partial x}\right|.
$$

| Symbol | Meaning |
|---|---|
| $f$ | Invertible network; sampling uses $x = f^{-1}(z)$ |
| $\frac{\partial f}{\partial x}$ | Jacobian matrix of the transformation |
| $\log|\det J|$ | Volume change term; must be cheap to compute |
| $K$ | Number of flow steps composed as $f = f_K \circ \dots \circ f_1$ |

Stacking invertible layers keeps the model invertible and makes the log-determinant additive across steps. **RealNVP** (Dinh et al., 2016) uses **affine coupling layers**: split input into $x_1, x_2$; leave $x_1$ unchanged; transform $x_2 \mapsto x_2 \odot \exp(s(x_1)) + t(x_1)$. The Jacobian is triangular, so $\log|\det J| = \sum_i s(x_1)_i$, and computation is $O(D)$ [3]. **Glow** (Kingma and Dhariwal, 2018) adds invertible $1 \times 1$ convolutions (a learned channel-mixing matrix whose log-det is computed from its LU decomposition) and ActNorm layers, enabling high-resolution image synthesis and exact likelihood evaluation [4]. Flows give exact densities and fast one-shot sampling but require architectural invertibility and equal latent/data dimensions, which makes them less flexible than diffusion for high-resolution generation.

### 2.3 GANs, conditional GANs, Pix2Pix, and StyleGAN

A VAE's MSE decoder predicts the mean of plausible outputs, which is a blurry image. A **GAN** replaces pixel distance with a learned classifier: a generator `G(z)` maps noise to samples; a discriminator `D(x)` outputs the probability that a sample is real. They play a minimax game: train `D` to separate real from fake, train `G` to fool `D` [1]:

$$
\min_G \max_D \; \mathbb{E}_{x \sim p_{\text{data}}}[\log D(x)] + \mathbb{E}_{z}[\log(1 - D(G(z)))].
$$

The original generator objective `log(1 - D(G(z)))` saturates when `D` is confident, so practical GANs use the **non-saturating loss** `-log D(G(z))`, whose derivative with respect to the discriminator logit is `p - 1`, giving a strong gradient when `D` is near zero.

*Table 2: GAN instability symptoms and remedies.*

| Symptom | Likely cause | Repository fix to try |
|---|---|---|
| `D(real)` near 0.99 and `D(fake)` near 0.01, generator loss flat | Discriminator too strong | Lower `d_lr` relative to `g_lr` |
| One mode count collapses | Mode collapse | Add noise to `D` inputs or switch loss to WGAN-GP |
| Both `D` outputs near 0.5 early | Generator too strong or learning rate too high | Balance `g_lr` and `d_lr` |

Stabilizers include lower discriminator learning rate, spectral normalization, and WGAN's Wasserstein objective with a gradient penalty. Loss curves in adversarial training oscillate even when quality improves, so inspect sample distributions and mode coverage at fixed intervals.

#### 2.3.1 WGAN: Wasserstein distance and the Lipschitz critic

The Jensen-Shannon divergence used by the original GAN saturates and provides poor gradients when the generator distribution and data distribution have disjoint supports. **Wasserstein GAN** replaces the discriminator with a **critic** $f_w$ that estimates the 1-Wasserstein distance via the Kantorovich–Rubinstein dual [2]:

$$
\max_{w: \|f_w\|_L \le 1} \; \mathbb{E}_{x \sim p_{\text{data}}}[f_w(x)] - \mathbb{E}_{z \sim p_z}[f_w(G(z))].
$$

| Symbol | Meaning |
|---|---|
| $f_w$ | Critic (not probability discriminator); outputs a scalar score |
| $\|f_w\|_L \le 1$ | 1-Lipschitz constraint, enforced by weight clipping or gradient penalty |
| $W_1$ | Earth-mover distance with smoother, non-saturating gradients |
| $\lambda_{\text{GP}}$ | Gradient-penalty weight in WGAN-GP |

Because the critic must be 1-Lipschitz, WGAN clips weights to `[-c, c]` (crude but the original recipe) or adds a gradient penalty $\lambda_{\text{GP}}(\lVert \nabla_{\hat{x}} f_w(\hat{x})\rVert_2 - 1)^2$ on interpolated samples (WGAN-GP), which yields more stable training across architectures. The critic is trained several steps per generator step and has no sigmoid output or log loss; its loss decreases as generated quality improves, giving a meaningful training curve unlike the oscillating GAN minimax loss [2].

**Conditional GANs and Pix2Pix.** Conditioning adds a signal `c` to both networks: `G(z, c)` and `D(x, c)`. In Pix2Pix the condition is a full input image, the generator is a U-Net with skip connections so low-level structure survives the bottleneck, and the discriminator is a **PatchGAN** that scores overlapping patches rather than the whole image. The generator loss combines an adversarial term with an L1 reconstruction term, `-log D(x, G(x)) + lambda * ||y - G(x)||_1`, typically with `lambda = 100`; L1 encourages sharper edges than L2. The discriminator must see the pair `(condition, output)` so it can judge consistency, not just realism. **CycleGAN** removes the paired-data requirement by training two generators `G: X -> Y` and `F: Y -> X` with a cycle-consistency loss `||F(G(x)) - x||_1` plus the reverse.

**StyleGAN.** StyleGAN separates the latent from style control. A mapping network maps `z` to an intermediate `w`, and a synthesis network starts from a learned constant feature map, injecting `w` at each resolution through **adaptive instance normalization (AdaIN)**: normalize the feature map, then scale and shift with affine projections of `w`.

```text
AdaIN(x, y) = y_scale * (x - mean(x)) / std(x) + y_bias
w' = w_mean + psi * (w - w_mean)   # truncation trick
```

Per-layer Gaussian noise supplies stochastic detail without changing global structure. The **truncation trick** `psi < 1` pulls a sample toward the mean style, trading diversity for quality (`psi ≈ 0.7` is standard).

StyleGAN2 replaced AdaIN with weight demodulation to remove droplet artifacts; StyleGAN3 made convolutions alias-free to stop texture sticking to the pixel grid. StyleGAN still wins narrow-domain photorealistic cases on latency because inference is one forward pass. The mapping network reshapes the isotropic Gaussian `Z` into a learned `W` whose axes are closer to independent factors such as pose, lighting, and identity.

The non-saturating form avoids the vanishing gradient of `log(1 - D(G(z)))`: when `D` confidently classifies a fake as fake, `D(G(z))` is near zero and `log(1 - D(G(z)))` is near zero, so its gradient is tiny. In `-log D`, a value near zero produces a large gradient, giving the generator a strong push away from the mistake.

> [!question]- Think first: Why is WGAN's critic loss a useful progress signal while the original GAN discriminator loss oscillates without tracking sample quality?
> **Solution:** The critic estimates a Wasserstein distance, which is continuous and decreases smoothly as the generator distribution approaches the data distribution. The original discriminator minimizes a classification loss that saturates once real and fake are separated, so its value says little about sample quality. The Lipschitz constraint prevents unbounded critic scores that would break the distance estimate.
>
> **Why:** A meaningful scalar distance requires a constrained function class; an unconstrained discriminator can achieve perfect separation even when generated samples are poor.

### 2.4 Diffusion: DDPM, DDIM, latent diffusion, guidance, and control

Diffusion adds Gaussian noise to data over `T` small steps and trains one network to predict the noise added [5]. For a schedule `beta_t` with `alpha_t = 1 - beta_t` and `alpha_bar_t = prod alpha_s`, the forward process has a closed form:

```text
x_t = sqrt(alpha_bar_t) * x_0 + sqrt(1 - alpha_bar_t) * epsilon
L = E[ || epsilon - eps_theta(x_t, t) ||^2 ]
```

| Symbol | Meaning |
|---|---|
| $x_0$ | Clean data sample |
| $\bar{\alpha}_t$ | Cumulative product of $1 - \beta_s$ up to step $t$ |
| $\epsilon$ | Standard Gaussian noise added at step $t$ |
| $\epsilon_\theta(x_t, t)$ | Denoising network prediction of the added noise |

Sampling starts from `x_T ~ N(0, I)` and applies the reverse step for `t = T-1 ... 0`: estimate `eps_theta`, compute the posterior mean `(x_t - beta_t / sqrt(1 - alpha_bar_t) * eps_theta) / sqrt(alpha_t)`, and add noise of scale `sqrt(beta_t)` except on the final step, which should land on the deterministic data estimate. The network needs to know which timestep it is denoising: a sinusoidal embedding `sin_embed(t, T, dim)` is concatenated in the toy, while production U-Nets use FiLM conditioning. The reference toy builds linear `betas` from `1e-4` to `0.02`, trains 4,000 steps on a two-mode 1-D mixture, and runs the reverse chain.

Failure modes to know: the schedule matters (cosine schedules often improve FID over linear), raw timestep scalars do not condition image models properly, and epsilon prediction has poor signal-to-noise at extreme timesteps, which is why SD3, Flux, and SDXL use **v-prediction** `v = alpha * epsilon - sigma * x`.

#### 2.4.1 DDIM: deterministic and fewer-step sampling

DDPM's reverse chain is stochastic and requires hundreds of steps. **DDIM** (Denoising Diffusion Implicit Models) defines a non-Markovian forward chain with the same marginals and derives a deterministic reverse sampler by setting the stochastic noise term to zero [6]. With variance parameter $\eta \in [0, 1]$, the DDIM update is:

$$
x_{t-1} = \sqrt{\bar{\alpha}_{t-1}}\,\hat{x}_0 + \sqrt{1 - \bar{\alpha}_{t-1} - \sigma_t^2}\,\epsilon_\theta(x_t, t) + \sigma_t \epsilon,
\quad \sigma_t = \eta\sqrt{\frac{1 - \bar{\alpha}_{t-1}}{1 - \bar{\alpha}_t}\left(1 - \frac{\bar{\alpha}_t}{\bar{\alpha}_{t-1}}\right)}
$$

where $\hat{x}_0 = (x_t - \sqrt{1 - \bar{\alpha}_t}\,\epsilon_\theta(x_t, t))/\sqrt{\bar{\alpha}_t}$ is the predicted clean sample. Setting $\eta = 0$ gives a deterministic mapping from noise to image and allows skipping timesteps (for example 20–50 steps instead of 1000) while preserving sample quality in many settings [6]. Higher $\eta$ restores stochasticity and diversity at the cost of more steps.

**Latent diffusion and classifier-free guidance.** Pixel-space diffusion at 512×512 wastes compute on imperceptible high-frequency detail. Latent diffusion trains a VAE first, freezes it, and runs the diffusion model on compressed latents `z = E(x)`; sampling produces `z_0` and decodes `x = D(z_0)`. Text enters through cross-attention from prompt tokens into every U-Net or DiT block.

Conditioning uses **classifier-free guidance (CFG)**: during training, drop the condition with some probability (replacing it with a null token); at sampling compute both `eps_cond` and `eps_uncond`, then combine:

```text
eps_cfg = (1 + w) * eps_cond - w * eps_uncond
```

Higher `w` strengthens prompt adherence at the cost of diversity and saturation; `w = 3–7` is the typical range. Dropping the condition during training teaches one network both conditional and unconditional distributions, so the two predictions are aligned in scale and represent the guidance difference cleanly; inference doubles the number of forward passes but avoids maintaining two models.

**Bad:** forget the VAE scaling factor (`~0.18215` in SD 1.x) so latents enter the diffusion model with the wrong variance, or mix SDXL LoRAs onto an SD3 latent space.

**Good:** keep the latent scale, VAE, and text encoder version pinned together with the checkpoint, and tune CFG in `[3, 7]` rather than pushing to saturation.

**ControlNet, LoRA, and editing.** Text pins down semantics but not layout. **ControlNet** clones the frozen diffusion encoder, freezes the original, trains the clone to read an extra conditioning map (pose, depth, edges), and connects the clone back to the decoder through zero-initialized convolutions so it starts as a no-op. **LoRA** freezes a weight `W` and adds a low-rank delta `B A` with rank `r << d`, training a few million parameters instead of billions; runtime scaling `W + alpha * B A` lets multiple adapters stack. **IP-Adapter** adds an image reference through a small CLIP-image token adapter.

Inpainting regenerates inside a mask and keeps the rest. The naive method replaces unmasked latent dimensions at each reverse step with the forward-noised clean image; proper inpainting models (SD-Inpaint, Flux-Fill) use a 9-channel U-Net input `[noisy latent, encoded source, mask]` so the model sees surrounding context. **SDEdit** adds noise to a source image up to an intermediate time `t/T` and denoises with a new prompt; `t/T` controls fidelity versus creative change. Outpainting is inpainting with the mask inverted.

*Table 3: Conditional and editing mechanisms.*

| Task | Mechanism | Evidence |
|---|---|---|
| Layout control | ControlNet cloned encoder plus zero-conv skips | Gate starts at 0 |
| Concept/style tuning | LoRA `W + alpha B A` | MSE drops once `r` reaches true delta rank |
| Fill a masked region | Context-aware denoising with pinned unmasked dims | Unmasked dims pinned to forward-noised clean sample |
| Stylize whole image | SDEdit noise up to `t/T` | Same reverse loop with higher starting noise |

**Bad:** stack a LoRA at `alpha = 3.0` and two ControlNets at weight `1.0` each to "make it stronger"; the output over-saturates and loses prompt fidelity.

**Good:** treat LoRA `alpha` and ControlNet weights as regularizers with total weight near `1.0`, and verify each addition with a fixed seed and prompt set.

> [!question]- Think first: Explain classifier-free guidance at inference and why the same network supplies both conditional and unconditional predictions.
> **Solution:** During training the condition is dropped with some probability and replaced by a null token, so one network learns both distributions. At sampling the model computes `eps_cond` and `eps_uncond`, then combines `eps_cfg = (1 + w) * eps_cond - w * eps_uncond`; higher `w` strengthens prompt adherence at the cost of diversity and saturation (`w = 3–7` typical). Using the same network keeps the two predictions aligned in scale and avoids maintaining a second model, at the cost of two forward passes per step.
>
> **Why:** The guidance difference amplifies the conditional direction relative to the shared unconditional baseline, and training with condition dropout aligns both predictions on the same parameterization.

### 2.5 Video, audio, 3D, flow matching, and VAR

**Video generation.** Video adds a temporal axis. A 3D VAE compresses `(T, H, W, C)` into spatiotemporal latents, a DiT operates on 3D patches, and factorization splits attention into spatial attention within frames and temporal attention across frames to avoid cubic cost. Independent per-frame sampling flickers because each frame gets independent noise; joint sequence sampling couples frames through shared attention or shared noise. Production models also accept image-to-video conditioning on the first frame and dense recaptioned prompts. The `count_tokens` helper makes the cost visible: a 5-second 360p clip at 150 frames and 480×360 with 2×8×8 patches becomes a large token sequence before attention even runs.

**Audio generation.** Audio is a 1-D signal at 16–48 kHz, too long to model raw. Neural codecs (Encodec, SoundStream, DAC) compress waveform to discrete tokens at 50–75 Hz using residual vector quantization (RVQ), and a transformer or diffusion model generates the token sequence. Token-autoregressive models dominate streaming speech and voice cloning; flow matching wins on music and effects where fixed-clip latency is acceptable. Voice prompts of a few seconds act as prefix conditioning for cloning (VALL-E-style prompt continuation), which makes abuse detection and consent checks part of the production stack.

**3D generation.** 3D has no single runtime. **3D Gaussian Splatting** represents a scene as a cloud of 3D Gaussians that are projected and alpha-composited, fitting scenes in minutes with fast rendering; each Gaussian stores mean, log scale, rotation, color logits, opacity logits, and depth, with covariance `R @ S @ R^T` and spherical harmonics for view-dependent color. **NeRF** represents a scene with an MLP that outputs color and density along rays; DreamFusion's score distillation sampling uses a 2D diffusion score as a gradient for 3D optimization. Generative pipelines usually run multi-view diffusion (Zero123, MVDream, SV3D, CAT3D) to produce consistent views and then reconstruct to a Gaussian splat or mesh.

**Flow matching and rectified flows.** Diffusion walks a curved path from noise to data. Flow matching defines a straight-line interpolant `x_t = t * x_1 + (1 - t) * x_0` with `x_0` from data and `x_1 ~ N(0, I)`, then trains a network `v_theta(x_t, t)` to predict the constant velocity `x_1 - x_0` [7]:

```text
L = E[ || v_theta(x_t, t) - (x_1 - x_0) ||^2 ]
x_{t - dt} = x_t - dt * v_theta(x_t, t)
```

| Symbol | Meaning |
|---|---|
| $x_0$ | Data sample at flow time $t = 0$ |
| $x_1$ | Gaussian noise sample at flow time $t = 1$ |
| $v_\theta(x_t, t)$ | Learned velocity field |
| $t \in [0, 1]$ | Flow interpolation time (opposite convention to DDPM's $0 \dots T$) |

Training is simulation-free because the target is a closed-form difference. Sampling integrates the ODE backward in time with a few Euler steps. **Rectified flow** adds a reflow loop: integrate the learned model to create matched pairs and retrain on them, straightening the paths further.

SD3, Flux, and AudioCraft 2 use flow matching; distillation (Consistency Models, LCM, Flux-schnell, SD3-Turbo) collapses the remaining steps. The toy sweeps 1, 2, 4, 8, and 20 Euler steps and recovers modes at far fewer steps than DDPM.

**Bad:** confuse time direction between DDPM (`t = 0` data, `t = T` noise) and flow matching (`t = 0` data, `t = 1` noise), or compute CFG on `epsilon` when the model predicts `v`.

**Good:** keep the convention documented, scale `t` consistently, and use velocity-form guidance `v_cfg = (1 + w) * v_cond - w * v_uncond`.

**Visual autoregressive modeling (VAR).** Pixel-by-pixel or token-by-token raster generation suffers from an unnatural generation order: an early corner has no knowledge of the final image. VAR changes the axis from space to scale. A multi-scale residual VQ tokenizer produces token grids at `1×1`, `2×2`, `4×4`, and so on, each scale encoding the residual missed by coarser scales; the decoder sums upsampled scale embeddings. A transformer predicts the whole next scale in parallel, conditioning causally on all previous scales, so generation takes `K` forward passes instead of `H × W` token steps. The paper reports power-law scaling of FID with compute.

> [!question]- Think first: Why can flow matching use a one-step Euler sampler while DDPM with `T = 1000` typically needs dozens of steps?
> **Solution:** The flow-matching target `x_1 - x_0` is constant along a straight path, so a large Euler step approximates the true integral well. DDPM's reverse process follows a curved, stochastic trajectory whose score changes across noise levels, so coarse steps accumulate error unless a smarter schedule or deterministic sampler is used.
>
> **Why:** Integration error depends on path curvature and step size; straight conditional paths admit coarser discretization.

Because both families share the same noise-prediction intuition, implementation mistakes usually come from carrying constants or time conventions between them.

> [!warning] Technical rigor note: diffusion conventions and latent-scale constants are checkpoint-specific
> The `~0.18215` VAE scaling factor belongs to Stable Diffusion 1.x; SDXL, SD3, and Flux use different VAEs, scaling factors, and latent spaces. Never mix LoRAs, ControlNets, or inpaint models across latent spaces or text encoders. Similarly, DDPM indexes time from `0` (data) to `T` (noise) while flow matching indexes `0` (data) to `1` (noise); CFG must be applied to whichever quantity the model predicts (noise `epsilon` or velocity `v`).

### 2.6 Generative evaluation: FID, CMMD, CLIP score, and preference

**FID** extracts Inception-v3 features for real and generated images, fits a Gaussian to each, and computes the Fréchet distance:

```text
FID = || mu_r - mu_g ||^2 + Tr(Sigma_r + Sigma_g - 2 (Sigma_r Sigma_g)^(1/2))
```

Lower is better. It is biased upward at small sample counts (always use at least 10,000), depends on Inception features trained on ImageNet, and can be gamed by overfitting the Inception prior.

**CMMD** replaces the Inception feature map with CLIP features and uses maximum mean discrepancy instead of a Gaussian fit. **CLIP score** computes cosine similarity between a generated image's CLIP embedding and a prompt's CLIP text embedding; it measures adherence, not realism, and has blind spots on compositional prompts. Human preference is collected as blinded pairwise wins and aggregated with Elo or Bradley-Terry.

**Bad:** report FID on 1,000 samples at a different resolution than the baseline, with one seed. That number is noise.

**Good:** use 10–30k samples, matched resolution and feature extractor, multiple seeds with standard deviation, plus CLIP/CMMD and a blinded preference test.

FID on two identical synthetic distributions still grows as `N` gets small because the covariance estimate from a finite sample is biased and noisy; with small `N` the Gaussian fits and the trace term produce an upward-biased distance even for identical distributions. Use at least 10,000 samples, matched resolution and feature extractor, multiple seeds, and triangulate with CLIP/CMMD and human preference.

### 2.7 Vision foundations: CNN backbones, detection, segmentation, and 3D

An image is a grid of numbers `(channels, height, width)`. A **convolution** slides a small learnable kernel across the spatial grid, reusing the same kernel everywhere, so it learns local patterns with far fewer parameters than a fully connected layer and preserves spatial layout. The forward size formula is `H_out = (H_in + 2*padding - kernel) // stride + 1`; padding preserves border size, stride downsamples, and stacking convolutions grows the receptive field without a huge kernel.

`im2col` flattens every receptive patch into a matrix column so convolution becomes a single matrix multiply `w_flat @ cols`, which is how libraries map convolution onto BLAS. It is an exact rearrangement of the same sums as naive nested loops, verified against them within floating-point tolerance; the cost is extra memory for the column matrix. The backbone lineage moves from LeNet-5 through VGG blocks to **ResNet** `BasicBlock`, which adds the input back through a skip connection so gradients have a short path through deep stacks; older plain stacks must learn the identity mapping from scratch, which gets harder as depth grows.

*Table 4: Vision tasks and their mechanisms.*

| Task | Output | Key loss or metric | Mechanism |
|---|---|---|---|
| Classification | One label per image | Cross-entropy | CNN backbone / ViT |
| Detection | Boxes, classes, scores | `yolo_loss`, IoU, NMS | Grid cells, box encode/decode, objectness, non-maximum suppression |
| Semantic segmentation | One label per pixel | `combined_loss`, `iou_per_class` | U-Net encoder-decoder with skip concatenations |
| Instance segmentation | Mask per object | Mask loss + box + class loss | Mask R-CNN ROI align with bilinear interpolation |
| 3D scene | Gaussians or depth | Rasterization reconstruction error | 3D Gaussian splatting, NeRF, multi-view diffusion |

**Detection (YOLO).** Detection predicts a dense grid of box parameters, an objectness score, and class logits. Boxes are encoded relative to a grid cell and anchor shape; decode and postprocess undo the encoding, threshold on objectness times class probability, and apply non-maximum suppression to remove overlapping duplicates. `yolo_loss` sums coordinate regression over positive cells with separate positive and negative objectness BCE terms plus classification loss, weighted by `lambda_coord`, `lambda_obj`, `lambda_noobj`, and `lambda_cls`. The negative-objectness weight matters because most grid cells contain background, so unweighted background loss would dominate. Clamp encoded terms before `exp()` — a wild prediction sends width and height to infinity. A detector with strong average mAP can still fail on small or rare objects; inspect per-class and per-scale results.

**Segmentation.** Semantic segmentation assigns a class to every pixel. U-Net has an encoder path of downsampling blocks and a decoder path of upsampling blocks; each `Up` concatenates upsampled features with the matching encoder skip feature, recovering fine spatial detail lost during downsampling. Dice loss measures overlap; combined loss adds cross-entropy plus dice. Instance segmentation distinguishes individual objects: ROI align samples the feature map at box coordinates with bilinear interpolation so boxes of different sizes produce fixed-size features without quantization error. Open-vocabulary segmentation splits user utterances on separators such as `" and "`, `" or "`, `"&"`, and `";"`, detects each concept, and serializes masks with run-length encoding.

**ViT and OCR.** A Vision Transformer turns an image into a sequence of patch tokens (details in Section 2.9). OCR combines convolutional feature extraction with sequence decoding: a CRNN runs a CNN stack, collapses height, feeds a bidirectional LSTM, and outputs per-timestep log probabilities; **CTC** introduces a blank symbol so greedy or beam decoding can map variable-length frames to text.

**Bad:** fine-tune a ViT from random initialization on a tiny dataset and expect it to beat a ResNet trained with augmentation.

**Good:** start from a pretrained backbone or use a smaller convolutional model when data is limited.

`im2col` plus a matrix multiply produces the same result as nested convolution loops because each local receptive patch is copied into a column and the flattened kernel matrix multiplies those columns, computing the same dot product for every output position — an exact rearrangement of the same sums, not an approximation, whose gain is mapping the loop onto BLAS and accelerators.

### 2.8 Audio and speech foundations

Sound is a time series of pressure samples. A pure tone at frequency `f` sampled at rate `sr` is `amp * sin(2 * pi * f * i / sr)`. Lower sample rates reduce storage but break **Nyquist**: if a signal contains frequencies above `sr / 2`, sampling folds them into lower false frequencies (aliasing). Never downsample by simple decimation; apply an anti-aliasing low-pass filter below the new Nyquist frequency first.

The Discrete Fourier Transform over a whole clip loses time information. The **Short-Time Fourier Transform (STFT)** frames the signal, applies a window (Hann), and computes the spectrum per frame. The perceptually spaced **Mel filterbank** puts narrower filters at low frequencies and wider filters at high frequencies because human pitch perception is roughly logarithmic. The pipeline is waveform → framing + Hann window → STFT magnitude → Mel filterbank → log compression → optional DCT-II for MFCCs.

```text
waveform samples (sr) -> frame + Hann window -> STFT magnitude per frame
  -> Mel filterbank (perceptual spacing) -> log compression
  -> log-Mel spectrogram (time x mel bins) -> audio classifier or speech model
  (optional branch: log -> DCT-II -> MFCC features)
```

**ASR and CTC.** Automatic speech recognition maps audio frames to text. **Connectionist temporal classification (CTC)** handles the alignment problem between variable-length audio and text by introducing a blank symbol. `ctc_greedy` takes the most likely symbol per frame, collapses repeats, and drops blanks; the blank is not noise — it separates repeated characters, so `"hello"`'s two `l` labels stay distinct. `ctc_beam` keeps multiple hypotheses with log-probability accumulation and a beam width, recovering paths greedy decoding loses on noisy frames. Word error rate (WER) is edit distance over reference and hypothesis tokens.

**Whisper.** Whisper treats audio as a spectrogram image: resample to 16 kHz, clip or pad to 30 seconds, a log-mel spectrogram with 80 mel bins and 10 ms hop yields about 3,000 frames. A two-layer convolutional stem halves the frame count to 1,500, a transformer encoder processes those timesteps, and a causal decoder emits text tokens. Task control is a short special-token prefix built from `<|startoftranscript|>`, a language tag such as `<|en|>` or `<|fr|>`, a task tag such as `<|transcribe|>` or `<|translate|>`, and optionally `<|notimestamps|>`. Long audio is cut into 30-second windows with overlap (for example stride 5 seconds) and boundary text is deduplicated. Whisper trained on 680k hours of weakly supervised multilingual speech and established a strong encoder for ASR.

**TTS and neural audio codecs.** Text-to-speech runs the reverse direction: convert text to phonemes, predict a duration per phone, and expand durations into a frame-level mel schedule for a neural vocoder or acoustic model. Neural audio codecs compress continuous audio into discrete tokens a language model can predict using **residual vector quantization (RVQ)**: learn a codebook for the signal, quantize it, compute residuals, and repeat for several codebooks; later codebooks refine what earlier ones missed, and decode sums selected codebook vectors. A single fine-grained codebook would need a huge number of entries; successive small codebooks keep each stage's search space small.

**Real-time voice and omni dialogue.** Real-time assistants need voice activity detection and turn taking: `energy_vad` compares RMS level in dBFS against a threshold, a transient-shape check stops a brief loud cough from triggering speech, and a turn detector separates `speaking` from `idle` using `min_speech_ms` and `silence_hangover_ms` so short pauses inside a sentence do not end the turn. Streaming speech-to-speech models such as Moshi and Hibiki predict audio tokens and text in parallel: a depth transformer predicts residual codebook tokens for one time step while an inner monologue produces text tokens alongside the audio stream. Audio anti-spoofing and watermarking inspect spectral-band energy proportions or perturb selected samples to embed a detectable payload.

**Bad:** feed a 10-minute recording into a Whisper-style encoder as one pass without chunking; positional context overflows and memory grows with input length.

**Good:** chunk long audio with overlap, deduplicate boundary text, and keep a streaming VAD and turn detector in front of the recognizer.

### 2.9 Vision-language foundations: ViT, CLIP, BLIP-2, and Flamingo

**ViT patch tokens.** A transformer consumes a sequence of vectors, so multimodal AI starts by turning an image into a sequence. ViT cuts the image into fixed-size patches, flattens each patch's pixels, linearly projects each to `d_model`, prepends a learnable `[CLS]` token, adds positional embeddings, and feeds the result to a vanilla encoder [9]. Some encoders add **register tokens** — scratch space that absorbs global information without corrupting patch features.

*Table 5: Vision transformer encoder configurations.*

| Encoder | Resolution | Patch | Hidden | Depth | Heads | Special |
|---|---|---|---|---|---|---|
| ViT-B/16 | 224 | 16 | 768 | 12 | 12 | CLS token |
| ViT-L/14 CLIP | 336 | 14 | 1024 | 24 | 16 | CLS token |
| DINOv2 ViT-g/14 | 224 | 14 | 1536 | 40 | 24 | 4 register tokens |
| SigLIP SO400m/14 | 378 | 14 | 1152 | 27 | 16 | 4 registers, no CLS |
| Qwen2.5-VL ViT | 896 | 14 | 1280 | 32 | 16 | native high resolution |

For a 224×224 image with 16×16 patches, the grid is 14×14 and the sequence is 196 patches plus CLS. Token count is `(H/P) * (W/P)`, so doubling resolution roughly quadruples patch count and attention cost per layer. Smaller patches and higher resolution improve OCR and fine-grained detail but increase attention cost quadratically; registers and pooling are the counterweights.

**CLIP and contrastive alignment.** CLIP aligns image and text towers in a shared embedding space [10]. `similarity_matrix(images, texts, tau)` produces `S[i][j] = cos(image_i, text_j) / tau`; `infonce_loss(S)` computes symmetric cross-entropy with the diagonal as the positive pair and all off-diagonal entries as negatives. **SigLIP** replaces the softmax over the whole row with pairwise sigmoid binary classification plus a learnable bias, avoiding the global normalization bottleneck and scaling better across devices. CLIP trained on 400M web image–caption pairs with no supervised labels; `tau` controls softmax sharpness, and CLIP learns `log(1/tau)` clipped to avoid collapse. Zero-shot classification encodes class-name text and selects the most similar class embedding, so no classifier head needs retraining for new labels. The zero-shot ceiling is real: CLIP is strong on visual concepts present in its pretraining text distribution and weaker on fine-grained or out-of-distribution labels.

**Bad:** fine-tune a ViT from random initialization on a tiny dataset; the vision-specific code is only patchify and CLS pooling, and the block needs large-scale pretraining because ViT discards the convolutional locality prior.

**Good:** start from a pretrained backbone; for open-vocabulary tasks, align image and text embeddings with a contrastive objective such as InfoNCE.

**BLIP-2 Q-Former and MiniGPT.** BLIP-2 keeps the ViT and LLM frozen and trains only the **Q-Former** — roughly 188M parameters of bridge — in a two-stage recipe: representation learning with image-text contrastive, matching, and generation objectives; then generative learning with the frozen LLM. `make_queries()` creates a fixed set of learnable query vectors (`NUM_QUERY = 32` in production; 8 in the toy); cross-attention lets queries supply `Q` while patches supply `K` and `V`. InstructBLIP makes the Q-Former instruction-aware so queries condition on the text prompt. MiniGPT-4 took the simpler route: freeze encoder and LLM and train only a linear projector, the ancestor of LLaVA's two-layer MLP.

**Flamingo gated cross-attention and Perceiver resampler.** DeepMind's Flamingo compresses a variable-length patch sequence into a fixed number of visual tokens with a **Perceiver resampler**: in Flamingo, `K = 64` latents pass through 6 resampler blocks, so a 196-patch image and a 900-patch image both leave as 64 tokens of dimension 1024. **Gated cross-attention** computes an update `tanh(alpha) * cross_attention(...)` added to the text residual. At initialization `alpha = 0`, so `tanh(alpha) = 0` and the visual branch contributes exactly zero — the pretrained text model starts unchanged and learns to open the gate gradually. Flamingo inserts gated cross-attention every `M = 4` LLM layers while keeping the LLM frozen. Masked cross-attention lets a later image token attend only to images seen so far, supporting in-context few-shot prompts with several image–caption examples. The same no-op-at-initialization logic appears in LoRA adapters, where the `B` matrix starts at zero.

> [!question]- Think first: Why does Flamingo initialize the gating scalar `alpha` to zero instead of a small positive value?
> **Solution:** A zero gate makes the visual branch exactly zero at step 0, so the frozen LLM's outputs and gradients are identical to the pretrained text model. As training proceeds, the gate opens smoothly and the model learns how much visual evidence to inject. A positive initial value would perturb the frozen backbone immediately and risk instability.

### 2.10 Open-weight VLM recipes and native resolution

**LLaVA.** LLaVA uses a two-layer MLP with GELU mapping ViT patch width to the LLM hidden width, then replaces an `<image>` placeholder in the prompt with the projected visual tokens. Stage 1 freezes the ViT and LLM and trains only the projector on image–caption pairs to align representations. Stage 2 unfreezes the LLM (or keeps the encoder frozen) and trains on 158k visual-instruction turns generated by GPT-4 from text-only captions. Naive token concatenation is cheap, general, and lets the LLM's own attention handle grounding. LLaVA-1.5 improved data quality and resolution, LLaVA-NeXT added AnyRes tiling, and LLaVA-OneVision unified single-image, multi-image, and video with a three-stage curriculum.

**Any-resolution strategies.** Three resolution strategies differ in token cost and batching:

- **AnyRes (LLaVA-NeXT):** splits the image into a grid of `k` high-resolution sub-tiles plus a thumbnail; pays multiplicative tile overhead but gives high-resolution crops.
- **M-RoPE (Qwen2-VL):** encodes height, width, and temporal position directly into rotary embeddings, giving linear token cost in native resolution without tile overhead, though a forward pass still expects one image. Qwen2.5-VL adds dynamic-FPS sampling plus absolute-time alignment.
- **NaFlex (SigLIP 2):** makes the vision encoder itself flexible across aspect ratios and adds dense features.

**Patch-n'-pack (NaViT)** is a batching technique orthogonal to the above: pack variable-length sequences from several images into one flattened sequence `N = sum(n_i)` with a block-diagonal attention mask that allows full attention inside each image block and blocks cross-image attention. A causal mask would wrongly prevent a patch from seeing later patches of the same image.

**The five-axis open-weight VLM recipe.** Controlled ablations (MM1's 13 encoder/connector/data combinations, Cambrian-1's 20+ encoder comparisons, Idefics2's five-axis formalization, Prismatic's 27 controlled recipes) converge on:

1. **Encoder beats connector.** Vision encoder quality matters more than the connector design; a stronger ViT beats a cleverer projector.
2. **Connector is near a wash.** MLP, Q-Former, and gated cross-attention land within noise when encoder and data are controlled.
3. **LLM size sets the ceiling.** Reasoning and instruction-following track the language backbone more than the vision side.
4. **Data beats distillation.** Detailed human captions beat GPT-4V distillation for fine-grained grounding.
5. **Resolution and schedule.** Higher resolution helps OCR and documents, but token budgets and pooling schedules must be tuned.

**Lineage snapshots.** Qwen-VL (August 2023) was a connector-based baseline; Qwen2-VL (September 2024) added M-RoPE and native dynamic resolution; Qwen2.5-VL (February 2025) added dynamic-FPS sampling, absolute-time alignment, and structured agent JSON parsing; Qwen3-VL (November 2025) followed. InternVL3 bets on native multimodal pretraining rather than bolting vision onto a finished text LLM, with a Visual Resolution Router (ViR) that routes images to lower or higher resolution tiers to save tokens and Decoupled Vision-Language Deployment (DvD) that runs vision encoding and language generation on separate resources; it also uses variable visual position encoding (V2PE) and has InternVL3.5 and InternVL-U follow-ups.

Packed multi-image attention needs a block-diagonal mask instead of a causal mask because patches from different images are concatenated into one sequence, while patches within a single image should attend bidirectionally to each other like a ViT and patches from another image should not leak in. A block-diagonal mask allows full attention inside each image block and blocks cross-image attention; a causal mask would wrongly prevent a patch from seeing later patches of the same image.

### 2.11 Unified and any-to-any models: Chameleon to MIO

The connector era keeps text and vision separate. The unified era asks what happens when modalities share one vocabulary, one decoder, or one loss: discrete-token early fusion, continuous two-loss hybrids, decoupled encoders, and any-to-any streaming models.

**Chameleon: shared vocabulary and early fusion.** Chameleon trains a VQ-VAE image tokenizer whose codes share one vocabulary with text, so a mixed document is one token sequence with `<image>` and `</image>` separators. Image codes are offset into the shared range, and a transformer (in the toy, a bigram model) generates mixed text and image token sequences. The tokenizer introduces a **reconstruction ceiling**: whatever details VQ-VAE loses can never be recovered by the LLM. Training a joint early-fusion model is unstable, so the recipe names stabilization tricks: QK-Norm, dropout, and careful LayerNorm ordering. Fuyu and AnyGPT are sibling approaches.

**Emu3: one next-token loss for three roles.** A single Llama-style decoder trained only on next-token prediction over a unified text, image-VQ, and 3D-video-VQ vocabulary handles generation, perception, and editing. Its classifier-free guidance combines logits as `uncond + gamma * (cond - uncond)` before temperature sampling (for example `gamma = 3.0`, `temp = 0.8`). Emu3 removes the CLIP loss and diffusion objective entirely; its reported result beats SDXL on image generation and LLaVA-1.6 on perception benchmarks. The cost is tokenizer overhead and token count: a 512×512 image at 1,024 tokens with a 16,384-entry codebook is about 14,336 bits (~1.75 KiB) of discrete data — the quantization bottleneck is the price of putting images in the token stream.

**Transfusion: continuous patches with two losses.** Keep image patches continuous and drop the VQ-VAE. Text tokens use next-token prediction; image patches use a diffusion or flow-matching loss inside the same transformer. A block-triangular mask enforces causal attention over text tokens, bidirectional attention within image blocks, and blocks cross-image and separator attention. The flow-matching formulation interpolates `x_t = (1 - t) * x_0 + t * noise`, and the transformer predicts the velocity field `v_theta(x_t, t)` with an MSE target `noise - x_0`. MMDiT is the Stable Diffusion 3 variant of this shared transformer. Image quality stays in continuous space while text generation stays autoregressive.

**Show-o: discrete diffusion for images.** Combines causal next-token prediction for text with masked discrete diffusion for image tokens in the MaskGIT style. A cosine masking schedule runs from all masked at step 0 to none masked at step `T`; each step unmasks the most confident tokens in parallel. A hybrid attention mask lets text attend causally while masked image tokens attend bidirectionally. Show-o unifies VQA, text-to-image, inpainting, and mixed-modality generation in one checkpoint; Show-o2 is the follow-up.

**Janus-Pro and decoupled encoders.** Understanding wants semantic embeddings (SigLIP or DINOv2 feature vectors) rich in concepts; generation wants reconstruction-friendly VQ codes. Janus-Pro uses two specialized visual encoders feeding a shared language model, avoiding forcing one encoder to do both jobs; JanusFlow combines this with a rectified-flow module. InternVL-U takes a unified architecture approach.

**MIO: four tokenizers, one causal stream.** MIO reserves disjoint vocabulary slots for text, image, speech, and music, routes each input modality to its tokenizer slot, and interleaves tokenized modalities into one causal transformer that generates any modality from any other. Streaming decode emits tokens as they are generated rather than waiting for a full sequence, which is essential for speech-to-speech. Intermediate visual tokens can act as a chain of visual thought before answering.

```mermaid
flowchart TD
    P["Image patches from a frozen ViT"] --> Q{"Connector choice"}
    Q -->|"Q-Former queries (BLIP-2)"| QF["32 learnable queries attend over patches"]
    Q -->|"Two-layer MLP (LLaVA)"| MP["Project patches into LLM hidden width"]
    Q -->|"Perceiver resampler plus gate (Flamingo)"| PR["64 latents then tanh-gated cross-attention"]
    QF --> LLM["Frozen or tuned LLM"]
    MP --> LLM
    PR --> LLM
    P --> EF{"Early fusion option"}
    EF -->|"Shared VQ vocabulary (Chameleon)"| SV["Text and image tokens in one vocabulary"]
    SV --> LLM
```
*Figure 2: Multimodal connector and early-fusion design space collapsing into one shared transformer.*

> [!question]- Think first: Why does Transfusion's attention mask make image tokens bidirectional while text tokens remain causal?
> **Solution:** Text generation is autoregressive, so each text token may only attend to earlier tokens. Diffusion denoising reconstructs each image patch using the whole noisy image context, so patches within an image block must see each other. The block-triangular mask enforces causal text attention, full attention inside image blocks, and blocks cross-image attention and attention to or from separator tokens.
>
> **Why:** Different losses impose different dependency structure; one mask encodes both without leaking between modalities.

Reading the attention mask is the fastest way to see how one transformer serves two losses at once.

> [!warning] Technical rigor note: the VQ tokenizer ceiling is permanent, and model-era claims are snapshots
> A VQ image tokenizer loses detail once, and no amount of decoder capacity recovers it; before training a Chameleon-style or Emu3-style model, measure reconstruction fidelity on small text, thin chart lines, and faces at a distance. Continuous-patch models such as Transfusion trade that ceiling for a second loss and a hybrid mask. Model names, release dates (Qwen lineage, InternVL3 variants, Gemini 1.5 context/recall figures, benchmark comparisons such as Emu3 versus SDXL/LLaVA-1.6), and latency numbers in this section are dated snapshots — re-verify against current model cards and papers before relying on them.

### 2.12 Video, audio, and omni models

**Video temporal grounding.** A video model samples frames and grounds events. `uniform_sample` picks evenly spaced timestamps; `dynamic_sample` spends more samples where motion is high, up to a per-second cap and a total budget. Grounding outputs come as timestamps, intervals, or structured event lists, scored with temporal intersection-over-union at a chosen tolerance (for example `tol_iou = 0.3`). The architecture lineage runs from Video-LLaMA (Q-Former per clip plus audio branch) through VideoChat and Video-LLaVA to time-aligned M-RoPE, where temporal positions carry clock-time semantics. Per-frame pooling reduces token cost, and frame sampling strategy is the main lever balancing temporal resolution against context length.

**Long video: four scaling paths.** A single Qwen2.5-VL-sized frame at 384 resolution is about 729 tokens; 3×3 pooling makes it 81 tokens per frame. A 30-minute clip at 1 FPS is 1,800 frames = 145,800 tokens; at 2 FPS it is 291,600. A 2-hour movie at 1 FPS is about 583k tokens; a raw 1-hour 4K video at 24 FPS patched and embedded can be on the order of 60 million tokens.

1. **Brute context (Gemini 1.5, long-context models):** scale the window to millions of tokens and process everything in one pass. Gemini 1.5 Pro launched at 1M tokens and 1.5 Ultra reached 10M, with reported needle-in-a-haystack recall around 99.7% up to roughly 9.5M tokens.
2. **Ring attention (LWM, LongVILA):** distribute long sequences across devices in a ring, each holding a chunk and passing partial attention around; LongVILA adapted this to 1,400-frame video at 192 tokens per frame (268k context) with 8-way parallelism.
3. **Token compression (Video-XL, LongVA):** replace clip segments with summary tokens so the LLM sees far fewer tokens; Video-XL's visual summary token attends over a clip and emits one summary token per clip.
4. **Agentic retrieval (VideoAgent):** treat the video as a searchable store, retrieve relevant segments for the question, and assemble a smaller grounded context.

For production, pooling and dynamic FPS are cheap wins; ring attention and brute-force long context are expensive; agentic retrieval is the most scalable but introduces retrieval errors.

**Audio-language: log-mel to Q-Former.** Audio-language models window the waveform into 25 ms frames with a 10 ms hop, compute spectra, apply a mel filterbank, apply `log(1 + x)` compression, and feed an audio encoder (Whisper, BEATs, or a purpose-built audio transformer) through a Q-Former or projector to an LLM. Cascaded designs run ASR then an LLM over the transcript, which is simple but loses prosody, emotion, and non-speech sounds; end-to-end designs preserve the full acoustic signal but need audio-language training data. SALMONN, Qwen-Audio, and Audio-Flamingo 3 (AF3) are examples; the MMAU benchmark measures reasoning over audio rather than transcription accuracy.

**Omni models: Thinker–Talker and streaming latency.** Qwen2.5-Omni splits the system into a **Thinker** (a 7B–80B text-generating transformer consuming interleaved text, image, and audio tokens) and a **Talker** (a smaller 200M–1B speech-generating transformer consuming the Thinker's text tokens plus recent speech context and emitting residual-VQ speech tokens). The split matters because reasoning needs a big model while speech synthesis needs a small fast one. TMRoPE gives time-aligned positions so speech tokens and video frames line up. Reported latency figures: GPT-4o around 250 ms, Moshi around 160 ms, Qwen2.5-Omni around 350–500 ms; below roughly 500 ms round-trip a conversation starts to feel responsive. Streaming lets the Talker begin speaking before the Thinker finishes a long answer, and time-to-first-audio-byte (TTFAB) includes the Talker delay plus the wait for enough Thinker text tokens.

TTFAB includes the Talker delay even though the Thinker does the reasoning because time-to-first-audio-byte measures when the user hears something, not when the Thinker starts producing text. The Talker must wait for enough Thinker text tokens to begin speech synthesis, and then its own decode latency adds to the delay. Reducing Talker size and streaming text tokens early are the main ways to cut TTFAB without shrinking the Thinker.

### 2.13 Embodied VLAs, document understanding, and vision-native RAG

**Embodied vision-language-action models (VLAs).** Three action representations dominate:

- **Discrete bin tokens (RT-2, OpenVLA):** discretize a continuous action in `[-1, 1]` into integer bins (for example 256 bins) and map back with `undiscretize`. OpenVLA shipped open 7B weights using a Llama backbone with a DINOv2 + SigLIP dual vision encoder and 256-bin action tokenization.
- **FAST DCT compression:** compute a type-II DCT per trajectory dimension, keep low-frequency coefficients, and quantize. A 30-step action trajectory becomes roughly 10 FAST tokens instead of about 300 discrete-bin tokens, giving 3–5× faster action decode without quality loss.
- **Continuous flow-matching actions (π0):** the action expert predicts a continuous velocity field rather than discrete tokens, preserving smooth trajectories that discretization destroys.

Lineage: RT-2 (July 2023) proved web vision-language knowledge transfers to robot control; OpenVLA (June 2024) is the open reference; GR00T N1 (March 2025) uses a dual-system design with a fast System 1 action expert and a slower System 2 reasoner for humanoid control; Open X-Embodiment supplies the multi-robot dataset. **Embodied safety belongs below the model:** always wrap a learned policy in hard clamps on joint, velocity, and workspace limits; the model outputs an action proposal and the controller enforces physical safety.

**Document and diagram understanding.** Three eras: Era 1 (pre-2021) was an OCR pipeline — detect boxes, read text, heuristically parse; TrOCR (2021) replaced handwriting OCR with a transformer. Era 2 (2022–2023) was OCR-free: Donut reads the page image directly into a document schema, Nougat handles formula-heavy scientific PDFs, LayoutLMv3 fuses text, layout, and image patches, DocLLM handles layout with LLM decoders. Era 3 (2024+) is VLM-native: a frontier VLM reads the page image directly and outputs structured Markdown or LaTeX, with schema-constrained outputs for mixed documents. Keep a layout model when bounding boxes and structured extraction over dense tabular pages matter, and budget tokens because high-resolution page images consume many visual tokens.

**ColPali: late-interaction vision-native retrieval.** ColPali embeds page images directly with a PaliGemma-style vision-language model, producing a set of patch embeddings per page, and matches query token embeddings to page patch embeddings via **MaxSim**:

```text
score(query, page) = sum over query tokens of max over document patches of cosine similarity
```

Every OCR and chunking loss disappears because no text is extracted. The price is storage: a page has many patch vectors, so vector count and index size grow — run a storage estimate before choosing it. ColQwen2 and ColSmol are model variants, VisRAG is a related vision-native pipeline, M3DocRAG extends to multi-page and multi-document retrieval, and ViDoRe is the benchmark. Hybrid designs often combine ColPali page retrieval on visually rich documents with text embeddings on plain text.

**Multimodal RAG and computer-use agents.** A production multimodal RAG pipeline retrieves per modality (text, image, audio), normalizes and fuses scores with weighted summation, takes top-k evidence, and generates an answer with inline citations. When top confidence falls below a floor, an agentic loop reformulates or expands the query and retrieves again. Evaluation separates retrieval quality (did the right item enter the candidate set) from grounded generation quality (does the answer cite and stay faithful to retrieved evidence).

Computer-use agents ground an instruction to a screenshot coordinate or UI element and emit typed actions (`click`, `type`, `scroll`, `drag`, `select`, `hover`, `navigate`, `wait`, `screenshot_region`, `done`). Action schemas keep outputs executable: every action has named fields and a bounded vocabulary. Screenshot-only agents work across opaque apps but pay vision-token and coordinate-error costs; accessibility-tree agents use structured UI metadata and are more reliable where available, at the cost of coverage.

Cite SeeClick and CogAgent (2024) as grounding exemplars, Ferret-UI for mobile, ChartAgent for visual tool use, and VisualWebArena and AgentVista (2026) as benchmarks. Computer-use agents still fail on long-horizon tasks, flaky UIs, and subtle state changes. For host-side safety, validate actions against the schema, allowlist navigation domains, require approval for irreversible actions, and log state for audit and rollback.

ColPali uses MaxSim instead of a single pooled vector per page because MaxSim sums each query token's maximum cosine similarity to any page patch, letting each part of the query match its own region of the page; pooling blends a table header, a chart, and a footnote into one vector and loses which region matters. The storage consequence is that every page stores many patch vectors instead of one, so index size and retrieval compute grow linearly with patch count per page.

> [!question]- Think first: Compare a Chameleon-style shared-vocabulary model and a Transfusion-style two-loss model for generating both high-fidelity images and long text.
> **Solution:** Chameleon uses one next-token loss and one autoregressive decoder over VQ image tokens sharing a text vocabulary: architecturally simple, but image fidelity is capped by the VQ-VAE tokenizer's reconstruction ceiling. Transfusion keeps image patches continuous and adds a diffusion/flow-matching loss alongside text cross-entropy, with a block-triangular mask (causal over text, bidirectional within image blocks): higher image fidelity, but two loss heads, a hybrid mask, and a diffusion sampler.
>
> **Why:** Discrete tokens make mixed-modality generation uniform but quantize away detail; continuous patches preserve detail but require a second objective and mask structure inside the same transformer.

## 3. Cross-domain connections

*Table 6: Cross-domain links inside Learning.*

| Related domain | Verified note | How it connects |
|---|---|---|
| Microsoft Azure / Storage | [[Microsoft/Azure/AZ-104/03_Storage/02_Blob_Storage\|Azure Blob Storage]] | Image, video, and audio training corpora and model checkpoints live in versioned object storage where VAE, tokenizer, and checkpoint versions must stay pinned |
| Self-Hosting / Docker | [[Self-Hosting/03_Docker_Containers_and_Networking\|Docker Containers and Networking]] | Diffusion and VLM serving stacks are containerized GPU workloads; image sets, model caches, and GPU passthrough are configured at the container layer |
| DevOps / Terraform | [[DevOps/Terraform/05_Azure_Workloads_And_Compute/03_Azure_Kubernetes_Service_AKS_With_Terraform\|AKS with Terraform]] | Multi-GPU inference and batch generation jobs are scheduled on Kubernetes node pools with the memory, scaling, and rollout controls defined in infrastructure code |
| Self-Hosting / Observability | [[Self-Hosting/06_Observability_Monitoring_and_Alerting\|Observability, Monitoring, and Alerting]] | Generation latency (TTFAB), GPU utilization, and regression metrics on sampled generations follow the same metrics-and-alerts discipline as infrastructure observability |

## 4. Common traps and troubleshooting

*Table 7: Generative and multimodal troubleshooting.*

| Symptom | Likely root cause | Diagnostic signal | Fix |
|---|---|---|---|
| VAE outputs blurry blobs or ignores input | Posterior collapse from high `beta` | KL near zero, reconstruction MSE high | Anneal `beta`, lower final value, or use free bits |
| GAN generator loss flat, one mode repeated | Discriminator too strong or mode collapse | `D(real)` near 0.99, `D(fake)` near 0.01, mode counts collapse | Lower discriminator learning rate, add noise, use WGAN-GP |
| WGAN critic scores explode | Lipschitz constraint violated | Critic output magnitude grows without bound | Clip weights or add gradient penalty on interpolated samples; lower critic LR |
| GAN quality judged by loss curves only | Adversarial losses oscillate while quality changes | Loss noise with sample quality drifting | Inspect fixed-seed sample grids and mode coverage |
| Latent diffusion outputs noisy, washed-out images | VAE scaling factor or latent space mismatch | Latent variance wrong; model out of distribution | Pin VAE, scaling constant, and text encoder to the checkpoint; never cross-mix latents |
| CFG makes images oversaturated and loses prompt fidelity | Guidance weight pushed too high or stacked adapters | Saturation and loss of diversity at `w > 7` | Tune `w` in `[3, 7]`; keep total LoRA/ControlNet weight near 1.0 |
| Flow-matching sampler produces garbage | Time direction or guidance target wrong | `t` convention inverted; CFG applied to `epsilon` when model predicts `v` | Document the convention (`t=0` data, `t=1` noise); apply velocity-form guidance |
| DDIM with too few steps loses diversity | Determinism (`eta = 0`) and coarse timestep skipping | Duplicate or blurry samples across seeds | Tune number of steps, use `eta > 0` when diversity matters, or distill the sampler |
| Flow log-determinant NaN | Singular coupling transform or unstable invertible 1x1 conv | `s(x)` grows large; determinant underflows | Clamp scale outputs, use ActNorm, compute log-det via LU with stable pivoting |
| FID looks great but human raters disagree | Small sample size, mismatched resolution/extractor, or gaming Inception prior | High variance across seeds or baselines | Use 10–30k samples, matched extractor/resolution, multiple seeds, add CLIP/CMMD and blinded preference |
| Video clips flicker between frames | Independent per-frame noising | Frame-to-frame jumps large in delta metric | Denoise frames jointly or couple through shared attention/noise |
| VLM hallucinates fine text after image generation | VQ tokenizer reconstruction ceiling | Small text and thin lines unreadable in reconstructed image | Measure tokenizer fidelity on OCR tasks; consider continuous-patch models |
| VLM training loss spikes at step 1 after adding vision | Flamingo gate or LoRA `B` not zero-initialized | Non-zero visual contribution before training | Initialize gate `alpha = 0` (or adapter `B = 0`) so the frozen backbone starts unchanged |
| ColPali index explodes in size | Many patch vectors per page | Storage estimate far above text-embedding baseline | Hybrid retrieval: ColPali for visually rich pages, text embeddings for plain text |
| Cascaded audio pipeline misses emotion | ASR transcript discards prosody | Transcript accurate but acoustic reasoning wrong | Use end-to-end audio encoder plus Q-Former/projector feeding the LLM |
| Robot policy violates joint limits | Safety left to the learned policy | Action outside physical envelope | Hard clamps below the model on joint, velocity, and workspace limits |

**Bad:** judge a generative model by one scalar metric from one seed, or trust a VLM's OCR output after its image tokenizer visibly blurred small fonts.

**Good:** combine distribution metrics, conditioning metrics, preference tests, and a sample-based failure audit, and measure tokenizer fidelity on the exact tasks you care about before choosing a generative architecture.

## 5. Expert judgment (when to use and when not to)

*Table 8: Generative and multimodal architecture selection.*

| Option | Cost | Latency | Complexity | Best fit |
|---|---|---|---|---|
| Autoregressive token model (VQ + transformer) | Medium | Sequential per token | Medium | Unified multimodal models reusing LLM scaling; generation quality capped by tokenizer |
| VAE + latent diffusion / flow matching | High training, adjustable inference | Controllable step count | High | High-fidelity image, video, audio, and 3D generation; modern default |
| Normalizing flow (RealNVP, Glow) | Medium training | One forward pass | Medium | Exact likelihood, fast sampling, and anomaly detection with fixed dimensionality |
| GAN / StyleGAN | Medium training | One forward pass | Medium | Narrow-domain photorealistic generation and real-time inference |
| Flow matching / rectified flow | High training | Few Euler steps (4–8) | High | Fast high-quality generation (SD3, Flux, modern audio) |
| VAR (next-scale prediction) | Medium to high | `K` parallel scale passes | High | Image generation with compute scaling; alternative generation axis |
| Late connector VLM (LLaVA, BLIP-2) | Low adapter training | Low | Low to medium | Open-weight VLM recipes; modular frozen encoders and LLMs |
| Gated cross-attention VLM (Flamingo) | Medium | Medium | Medium | Interleaved image-text few-shot prompting with a frozen LLM |
| Early-fusion unified model (Chameleon, Emu3) | High pretraining | Per-token | High | Any-to-any generation with a single next-token objective, when tokenizer fidelity is acceptable |
| Continuous two-loss model (Transfusion) | High | Diffusion steps for images | High | Both strong text and high-fidelity image generation in one transformer |
| ColPali vision-native retrieval | High storage | Medium | Medium | Visually rich documents where OCR and chunking lose layout meaning |

**Use this when:** choosing a generative architecture for a modality, designing a VLM/omni pipeline, or deploying vision/audio models where token budgets and safety boundaries drive cost and risk.

**Choose an alternative when:** narrow-domain real-time generation dominates (GAN/StyleGAN), exact text extraction is available and cheaper (text RAG instead of ColPali), or a cascaded ASR pipeline suffices when prosody and non-speech audio are irrelevant.

**Anti-pattern to avoid:** picking a unified early-fusion architecture before measuring tokenizer reconstruction quality on your actual documents, or picking a connector architecture before checking encoder and LLM quality, which dominate outcomes.

## 6. Sources and evolution

- **AI Engineering from Scratch, Phase 8:** generative taxonomy, VAE reparameterization and ELBO math, GAN minimax and non-saturating loss, Pix2Pix/U-Net/PatchGAN/L1 and CycleGAN, StyleGAN mapping/AdaIN/truncation, DDPM forward/reverse equations and schedules, latent diffusion and CFG, ControlNet/LoRA/IP-Adapter, inpainting/SDEdit, video/audio/3D generation, flow matching and rectified flow, VAR, and FID/CLIP/Elo evaluation.
- **Prince, Understanding Deep Learning (2023/2026), Chapters 14–18:** unified treatment of GAN/WGAN stability, normalizing flows and change of variables, VAE ELBO, DDPM/DDIM, and flow matching [5][6][7][12].
- **AI Engineering from Scratch, Phase 4:** convolution mechanics and `im2col`, LeNet/VGG/ResNet residual blocks, YOLO detection loss and NMS, U-Net segmentation and Dice/IoU, Mask R-CNN ROI align, ViT patch embedding, CLIP training, CTC OCR, SAM3-style open-vocabulary segmentation, and 3D Gaussian splatting with spherical harmonics.
- **AI Engineering from Scratch, Phase 6:** sampling/Nyquist/aliasing, DFT/STFT/Hann/Mel/MFCC pipeline, CTC greedy and beam decoding and WER, Whisper framing and prompt tokens, TTS phonemization and duration schedules, RVQ codecs, VAD and turn detection, Moshi/Hibiki streaming with depth transformer and inner monologue, and anti-spoofing/watermarking.
- **AI Engineering from Scratch, Phase 12:** ViT encoder zoo and token cost, CLIP InfoNCE and SigLIP, BLIP-2 Q-Former, Flamingo Perceiver resampler and zero gated cross-attention, LLaVA pipeline, AnyRes/M-RoPE/NaFlex/patch-n'-pack, five-axis recipe conclusions, Qwen/InternVL lineages, Chameleon/Emu3/Transfusion/Show-o/Janus-Pro/MIO, video grounding and long-video paths, audio-language models, Thinker–Talker omni latency, OpenVLA/FAST/π0/GR00T, document eras, ColPali, multimodal RAG, and computer-use agents.
- **AI Engineering from Scratch, Phase 7:** ViT and Whisper reuse of the transformer block (problem framing, patch/frame geometry, special-token prompting).
- **Evolution:** generative modeling moved from VAEs and GANs to pixel diffusion, latent diffusion, then flow matching and rectified flows for faster sampling, with VAR offering a next-scale alternative and unified token models reusing LLM infrastructure. Multimodal AI moved from separate OCR/ASR pipelines to late connectors (BLIP-2, LLaVA), gated cross-attention (Flamingo), and unified early-fusion and two-loss architectures. Release dates, benchmark comparisons, and latency numbers cited in this note are snapshots of the 2023–2026 literature and should be re-verified before production decisions.

## Active recall

### Question 1

Why does the VAE require the reparameterization trick, and what changes if `beta` is set very high from epoch one?

> [!success]- Show solution
> **Answer:** Sampling `z ~ q(z | x)` has no derivative with respect to `mu` and `sigma`, so writing `z = mu + sigma * epsilon` with fixed noise moves randomness outside the parameter path and lets gradients flow through `mu` and `sigma`. A very high `beta` makes the KL term dominate, pushing the posterior toward the prior (posterior collapse), so reconstruction stays poor and the decoder outputs the dataset mean.
>
> **Why:** Backpropagation needs a differentiable path through the stochastic node, and the KL term is a regularizer whose weight must be balanced against reconstruction or annealed.

### Question 2

Explain classifier-free guidance at inference and why the same network supplies both conditional and unconditional predictions.

> [!success]- Show solution
> **Answer:** During training the condition is dropped with some probability and replaced by a null token, so one network learns both distributions. At sampling the model computes `eps_cond` and `eps_uncond`, then combines `eps_cfg = (1 + w) * eps_cond - w * eps_uncond`; higher `w` strengthens prompt adherence at the cost of diversity and saturation (`w = 3–7` typical). Using the same network keeps the two predictions aligned in scale and avoids maintaining a second model, at the cost of two forward passes per step.
>
> **Why:** The guidance difference amplifies the conditional direction relative to the shared unconditional baseline, and training with condition dropout aligns both predictions on the same parameterization.

### Question 3

Compare a Chameleon-style shared-vocabulary model and a Transfusion-style two-loss model for generating both high-fidelity images and long text.

> [!success]- Show solution
> **Answer:** Chameleon uses one next-token loss and one autoregressive decoder over VQ image tokens sharing a text vocabulary: architecturally simple, but image fidelity is capped by the VQ-VAE tokenizer's reconstruction ceiling. Transfusion keeps image patches continuous and adds a diffusion/flow-matching loss alongside text cross-entropy, with a block-triangular mask (causal over text, bidirectional within image blocks): higher image fidelity, but two loss heads, a hybrid mask, and a diffusion sampler.
>
> **Why:** Discrete tokens make mixed-modality generation uniform but quantize away detail; continuous patches preserve detail but require a second objective and mask structure inside the same transformer.

### Question 4

A VLM ignores fine print in receipts, and a latent diffusion pipeline outputs washed-out images after a VAE swap. Diagnose both and give one fix for each.

> [!success]- Show solution
> **Answer:** The VLM likely loses fine detail at the visual tokenizer or resolution stage: VQ tokenization caps reconstruction or small patch resolution lacks tokens for tiny text. Measure tokenizer reconstruction and OCR on receipts; add higher resolution or tiling (AnyRes/M-RoPE) or use a continuous-patch model. The diffusion pipeline has a latent-space mismatch: the new VAE uses a different scaling factor or latent distribution, so the diffusion model sees out-of-distribution latents. Restore the matching VAE and scaling constant pinned to the checkpoint, or retrain/fine-tune the diffusion model on the new latent space.
>
> **Why:** Each stage is a contract — tokenizer fidelity bounds perception, and the diffusion model's noise schedule assumes the exact latent distribution and scale it was trained on.

### Question 5

Write the normalizing-flow log-likelihood for an affine coupling layer and explain why the Jacobian is cheap to compute.

> [!success]- Show solution
> **Answer:** For a coupling layer with $y_1 = x_1$ and $y_2 = x_2 \odot \exp(s(x_1)) + t(x_1)$, the Jacobian is block-triangular with an identity block and a diagonal block $\text{diag}(\exp(s(x_1)))$, so $\log|\det J| = \sum_i s(x_1)_i$. The log-likelihood is the base Gaussian log-density of $y$ plus that sum. Triangularity avoids a general $D \times D$ determinant and makes both forward and inverse $O(D)$.
>
> **Why:** Change of variables requires the Jacobian determinant; coupling designs keep it triangular so exact likelihood stays computationally tractable.

### Question 6

What does DDIM change relative to DDPM, and when would you choose `eta = 0` versus `eta > 0`?

> [!success]- Show solution
> **Answer:** DDIM replaces the Markovian stochastic reverse chain with a non-Markovian family sharing the same marginals and a tunable variance parameter $\eta$. At $\eta = 0$ sampling is deterministic and can skip timesteps, enabling 20–50 step generation with consistent outputs for a fixed noise seed. At $\eta > 0$ stochasticity returns, adding diversity at the cost of more steps or slightly noisier samples.
>
> **Why:** The deterministic update follows an implicit probability-flow trajectory; removing noise eliminates accumulated stochastic error across skipped steps.

## References

1. **Ian J. Goodfellow, Jean Pouget-Abadie, Mehdi Mirza et al. (2014).** *Generative Adversarial Networks.* arXiv:1406.2661. https://arxiv.org/abs/1406.2661 — introduces the adversarial minimax generative framework [1].
2. **Martin Arjovsky, Soumith Chintala, Léon Bottou (2017).** *Wasserstein GAN.* arXiv:1701.07875. https://arxiv.org/abs/1701.07875 — Wasserstein distance objective and Lipschitz critic [2].
3. **Laurent Dinh, Jascha Sohl-Dickstein, Samy Bengio (2016).** *Density estimation using Real NVP.* arXiv:1605.08803. https://arxiv.org/abs/1605.08803 — affine coupling layers and exact likelihood flows [3].
4. **Diederik P. Kingma, Prafulla Dhariwal (2018).** *Glow: Generative Flow with Invertible 1x1 Convolutions.* arXiv:1807.03039. https://arxiv.org/abs/1807.03039 — invertible 1x1 convolutions and ActNorm for image flows [4].
5. **Jonathan Ho, Ajay Jain, Pieter Abbeel (2020).** *Denoising Diffusion Probabilistic Models.* arXiv:2006.11239. https://arxiv.org/abs/2006.11239 — DDPM forward/reverse process and noise-prediction objective [5].
6. **Jiaming Song, Chenlin Meng, Stefano Ermon (2020).** *Denoising Diffusion Implicit Models.* arXiv:2010.02502. https://arxiv.org/abs/2010.02502 — deterministic non-Markovian DDIM sampler and step skipping [6].
7. **Yaron Lipman, Ricky T. Q. Chen, Heli Ben-Hamu et al. (2022).** *Flow Matching for Generative Modeling.* arXiv:2210.02747. https://arxiv.org/abs/2210.02747 — simulation-free flow matching with straight conditional paths [7].
8. **Diederik P Kingma, Max Welling (2013).** *Auto-Encoding Variational Bayes.* arXiv:1312.6114. https://arxiv.org/abs/1312.6114 — variational autoencoder, ELBO, and reparameterization trick [8].
9. **Alexey Dosovitskiy, Lucas Beyer, Alexander Kolesnikov et al. (2020).** *An Image is Worth 16x16 Words: Transformers for Image Recognition at Scale.* arXiv:2010.11929. https://arxiv.org/abs/2010.11929 — vision transformer patch tokenization [9].
10. **Alec Radford, Jong Wook Kim, Chris Hallacy et al. (2021).** *Learning Transferable Visual Models From Natural Language Supervision.* arXiv:2103.00020. https://arxiv.org/abs/2103.00020 — CLIP contrastive image-text alignment [10].
11. **Yang Song, Jascha Sohl-Dickstein, Diederik P. Kingma et al. (2020).** *Score-Based Generative Modeling through Stochastic Differential Equations.* arXiv:2011.13456. https://arxiv.org/abs/2011.13456 — score SDE unification of diffusion and probability flow ODEs.
12. **Simon J. D. Prince (2023/2026).** *Understanding Deep Learning.* MIT Press. ISBN 978-0-262-04864-4 — Chapters 14–18 textbook treatment of generative models.
