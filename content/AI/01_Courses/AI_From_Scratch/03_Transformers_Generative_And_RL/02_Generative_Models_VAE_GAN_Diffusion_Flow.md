---
type: course
domain: AI
level: advanced
status: consolidated
sources:
  - "https://github.com/rohitg00/ai-engineering-from-scratch"
  - "phases/08-generative-ai/01-generative-models-taxonomy-history/code/main.py"
  - "phases/08-generative-ai/02-autoencoders-vae/code/main.py"
  - "phases/08-generative-ai/03-gans-generator-discriminator/code/main.py"
  - "phases/08-generative-ai/04-conditional-gans-pix2pix/code/main.py"
  - "phases/08-generative-ai/05-stylegan/code/main.py"
  - "phases/08-generative-ai/06-diffusion-ddpm-from-scratch/code/main.py"
  - "phases/08-generative-ai/07-latent-diffusion-stable-diffusion/code/main.py"
  - "phases/08-generative-ai/08-controlnet-lora-conditioning/code/main.py"
  - "phases/08-generative-ai/09-inpainting-outpainting-editing/code/main.py"
  - "phases/08-generative-ai/10-video-generation/code/main.py"
  - "phases/08-generative-ai/11-audio-generation/code/main.py"
  - "phases/08-generative-ai/12-3d-generation/code/main.py"
  - "phases/08-generative-ai/13-flow-matching-rectified-flows/code/main.py"
  - "phases/08-generative-ai/14-evaluation-fid-clip-score/code/main.py"
  - "phases/08-generative-ai/19-visual-autoregressive-var/code/main.py"
  - "Prince (2023/2026), Understanding Deep Learning, MIT Press"
  - "Kingma & Welling (2013), Auto-Encoding Variational Bayes, arXiv:1312.6114"
  - "Goodfellow et al. (2014), Generative Adversarial Networks, arXiv:1406.2661"
  - "Ho, Jain & Abbeel (2020), Denoising Diffusion Probabilistic Models, arXiv:2006.11239"
related:
  - "[[AI/00_MOCs/MOC_AI|AI Engineering MOC]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Generative_Models_Multimodal_And_Diffusion|Generative models, multimodal, and diffusion]]"
  - "[[AI/01_Courses/AI_From_Scratch/00_Study_Plan|00_Study_Plan]]"
  - "[[AI/01_Courses/Understanding_Deep_Learning/03_Generative_Models_RL_And_Theory/02_Variational_Autoencoders_And_ELBO|UDL: VAEs and the ELBO]]"
  - "[[AI/01_Courses/Understanding_Deep_Learning/03_Generative_Models_RL_And_Theory/01_Generative_Models_GANs_And_Normalizing_Flows|UDL: GANs and normalizing flows]]"
  - "[[AI/01_Courses/Understanding_Deep_Learning/03_Generative_Models_RL_And_Theory/03_Diffusion_Models_And_Score_Matching|UDL: diffusion models and score matching]]"
  - "[[AI/01_Courses/Build_LLM_From_Scratch/02_GPT_Pretraining_And_Finetuning/03_Classification_Instruction_Finetuning_And_LoRA|Build LLM: classification, instruction finetuning, and LoRA]]"
tags:
  - ai
  - ai-engineering
  - ai-from-scratch
  - course
  - generative-models
  - vae
  - gans
  - diffusion
  - flow-matching
created: 2026-12-22
updated: 2026-12-24
---

# 02 — Generative models: VAE, GAN, diffusion, and flow

> Up: [[AI/01_Courses/AI_From_Scratch/INDEX|AI Engineering from Scratch MOC]] · Theme: [[AI/01_Courses/AI_From_Scratch/INDEX#Theme 3 — Transformers, generative models, and reinforcement learning|Theme 3 — Transformers, generative models, and reinforcement learning]] · Prev: [[AI/01_Courses/AI_From_Scratch/03_Transformers_Generative_And_RL/01_Transformers_Attention_And_Scaling|01 — Transformers, attention, and scaling]] · Next: [[AI/01_Courses/AI_From_Scratch/03_Transformers_Generative_And_RL/03_Reinforcement_Learning_And_PostTraining_Foundations|03 — Reinforcement learning and post-training foundations]]

> [!abstract] Abstract
> Generative modeling learns a sampler for an unknown high-dimensional distribution, and the major families represent different compromises over explicit density, implicit sampling, and iterative refinement [1]. This chapter derives the variational autoencoder objective with the reparameterization trick [2], the adversarial minimax game and its stability variants including Wasserstein GAN [3], diffusion forward-noising and reverse-denoising objectives with classifier-free guidance [4][5], and the straight-line conditional velocity objective of flow matching [6]. It implements conditional and style-controlled generation, latent diffusion with ControlNet and LoRA conditioning, inpainting and editing, video/audio/3D extensions, and visual autoregressive next-scale prediction, then closes with the evaluation triad of distribution distance, prompt adherence, and human preference [1]. The chapter ends with a diffusion-versus-flow-matching step-count experiment that measures quality per sampling step.

**In one sentence:** Every generative model is a different compromise for learning a sampler from an unknown distribution — VAEs and diffusion optimize a bound, GANs learn through an adversarial game, flow matching learns a velocity field, and token models factorize a discrete code.

**If you remember only one thing:** Diffusion and flow matching won because their training objective is a simple, stable regression (`predict noise` or `predict velocity`), while their inference cost is a controllable step count — so the same backbone adapts to images, video, audio, and 3D.

> [!info] New to generative models?
> Think of four ways to manufacture convincing snowflakes. A VAE writes a compact recipe card for each flake and mixes the cards into a smooth library so new cards still make plausible flakes. A GAN hires a forger and a detective who train against each other until the forgeries fool the detective. Diffusion starts with static and repeatedly removes a tiny bit of noise, like restoring a blurred photograph over a hundred careful passes. Flow matching teaches a wind field that blows random static along straight lines straight into snowflake shapes, so a few big gusts are enough.

```mermaid
flowchart TD
  DATA["Data distribution p_data(x)"] --> TAX{"Model family"}
  TAX --> VAE["VAE: maximize ELBO with reparameterized latent z"]
  TAX --> GAN["GAN: generator vs discriminator minimax game"]
  TAX --> DIFF["Diffusion: learn epsilon_theta(x_t, t) and reverse the noise chain"]
  TAX --> FLOW["Flow matching: learn velocity v_theta(x_t, t) along straight paths"]
  DIFF --> LAT["Latent diffusion + CFG + ControlNet/LoRA"]
  FLOW --> FEW["Few-step ODE sampling"]
  VAE --> LAT
  LAT --> EVAL["Evaluation: FID/CMMD, CLIP score, human preference"]
  FEW --> EVAL
  GAN --> EVAL
```

*Figure 1: The generative-model family map of Phase 08, showing the four main training objectives and how latent diffusion, conditioning, fast flow sampling, and the three-pillar evaluation feed into one production pipeline [1][4].*

## Prerequisites

- [[AI/01_Courses/AI_From_Scratch/02_Neural_Networks_And_Modalities/01_Deep_Learning_Core_And_Autograd|01 — Deep learning core and autograd]] for backpropagation, reconstruction losses, and optimizers.
- [[AI/01_Courses/AI_From_Scratch/03_Transformers_Generative_And_RL/01_Transformers_Attention_And_Scaling|01 — Transformers, attention, and scaling]] for attention blocks, ViT patches, DiT backbones, and latent representations.
- [[AI/01_Courses/AI_From_Scratch/01_Foundations/02_Math_Foundations_From_Scratch|02 — Math foundations from scratch]] for Gaussian distributions, KL divergence, expectations, and gradient descent.

## Theory anchors

Deep theory and math live in the canonical atomic concepts and textbook course; this chapter keeps the repository-specific walkthrough, code paths, and commands.

- [[AI/02_Atomic_Concepts/01_Foundations/Generative_Models_Multimodal_And_Diffusion|Generative models, multimodal, and diffusion]]
- [[AI/01_Courses/Understanding_Deep_Learning/03_Generative_Models_RL_And_Theory/01_Generative_Models_GANs_And_Normalizing_Flows|UDL: GANs and normalizing flows]]
- [[AI/01_Courses/Understanding_Deep_Learning/03_Generative_Models_RL_And_Theory/02_Variational_Autoencoders_And_ELBO|UDL: VAEs and the ELBO]]
- [[AI/01_Courses/Understanding_Deep_Learning/03_Generative_Models_RL_And_Theory/03_Diffusion_Models_And_Score_Matching|UDL: diffusion models and score matching]]

## 1. The generative model taxonomy and the density trade-off

A generative model learns to draw new samples from `p_data(x)`. In high dimensions the data sits on a thin manifold (a 512×512 RGB image has ~786,000 coordinates), so writing down the density directly is hopeless. Five families survive because each makes a different compromise.

| Family | What it learns | Example | Strength | Failure mode |
| --- | --- | --- | --- | --- |
| Explicit, tractable | Exact `log p(x)` | Autoregressive models, normalizing flows | Clean likelihood | Slow sequential sampling or restrictive invertible layers |
| Explicit, approximate | Lower bound (ELBO) | VAE, diffusion | Stable training | Blurry VAE samples, iterative diffusion cost |
| Implicit | Generator only | GAN | Fast one-shot sharp samples | Unstable minimax training, mode collapse |
| Score / continuous-time | `grad log p(x)` or velocity field | Score SDE, flow matching | Straight paths, fast sampling | Schedule and time-parameterization sensitivity |
| Token autoregressive | Discrete code sequence | VQ-VAE + transformer, VAR | Reuses LLM scaling | Needs a learned tokenizer, long sequences |

*Table 1: Comparative taxonomy of generative-model families, showing what each learns, representative instances, main strength, and dominant failure mode [1].*

The key distinction is explicit versus implicit density. With an explicit or approximate density you can ask "how likely is this point?" and optimize a stable likelihood bound. With an implicit generator you can only sample, which is why GANs need an auxiliary classifier to provide a learning signal.

`phases/08-generative-ai/01-generative-models-taxonomy-history/code/main.py` visualizes the split on a 1-D two-mode Gaussian mixture. `sample_mixture(n, rng)` draws from a 40/60 mixture at `-2` and `+2`. `histogram_density(samples, x, bin_width=0.25)` and `kde_density(samples, x, bandwidth=0.3)` estimate explicit densities; `integrate_density(density_fn, samples, lo, hi)` integrates over `[-0.5, 0.5]` with the trapezoid rule; `implicit_generator(samples, k, rng)` samples a training point plus noise and returns samples with no density function; `ascii_histogram` prints the modes in the terminal.

**Bad:** Pick an implicit generator for a task that requires calibrated likelihoods or reliable 1-step sampling without an adversarial supervisor.

**Good:** Ask the five-question triage first — what is modeled (pixels, latents, tokens, 3D), explicit or implicit density, one-shot or iterative sampling, conditioning type, and evaluation metric — before choosing a family.

> [!question]- Think first: Why can a kernel density estimate answer "what is `p(x)`" while the nearest-sample implicit generator cannot?
> **Solution:** A KDE defines an explicit normalized function centered on each sample, so evaluating a point is just summing kernel values and dividing by `n * bandwidth`. The implicit generator only maps random numbers to samples; it has no closed-form density attached to the points it emits.

That explicit-versus-implicit split determines whether a model can answer likelihood questions or only produce samples, and it explains why later sections add their own supervision and evaluation signals.

> [!info] New to generative evaluation?
> A low training loss does not guarantee realistic samples or prompt adherence. Every family in this chapter needs a distribution metric (FID or CMMD), a conditioning metric (CLIP score), and a preference or task check. Section 6 covers their failure modes.

## 2. Autoencoders, VAEs, and GANs

### 2.1 VAE: making the latent code sampleable

A plain autoencoder minimizes `||x - decoder(encoder(x))||^2`, which compresses well but leaves the latent space unstructured: decode a random point and you get noise. A variational autoencoder makes the encoder output two vectors, `mu` and `log_sigma2`, defines `q(z | x) = N(mu, diag(sigma^2))`, and pulls that distribution toward a fixed prior `N(0, I)` with a KL penalty [2].

Sampling `z ~ q(z | x)` is not differentiable, so the VAE uses the reparameterization trick: compute `z = mu + sigma * epsilon` where `epsilon ~ N(0, I)`. Gradients flow through `mu` and `sigma`; only the noise sample is outside the computation graph. The loss is the negative ELBO, with the Gaussian KL in closed form rather than Monte Carlo:

$$\mathcal{L}_{\mathrm{VAE}} = \underbrace{\lVert x - \hat{x}\rVert^2}_{\text{reconstruction}} + \beta \cdot \underbrace{\tfrac{1}{2}\sum_{j}\left(e^{\log\sigma_j^2} + \mu_j^2 - \log\sigma_j^2 - 1\right)}_{\text{KL to }\mathcal{N}(0,I)} \tag{1}$$

- $x, \hat{x}$ — input and reconstructed output;
- $\mu_j, \log\sigma_j^2$ — encoder outputs for latent dimension $j$;
- $\beta$ — weight trading reconstruction sharpness against prior regularity;
- the KL sum is the exact divergence between a diagonal Gaussian proposal and the standard normal prior [1].

```mermaid
flowchart LR
    X["Input x"] --> E["Encoder MLP"]
    E --> M["mu (z_dim)"]
    E --> S["log_sigma2 (z_dim)"]
    M --> R["Reparameterize: z = mu + sigma * eps"]
    S --> R
    EPS["Noise eps ~ N(0, I)"] --> R
    R --> D["Decoder MLP"]
    D --> XH["Reconstruction x_hat"]
    XH --> L["Loss: reconstruction + beta * KL"]
    M --> L
    S --> L
```

*Figure 2: The variational autoencoder with the reparameterization trick, implemented with a hand-written backward pass in `02-autoencoders-vae/code/main.py` [2].*

`beta` trades sharpness against structure: too small gives sharp samples but a lumpy code space, too large causes posterior collapse where the encoder ignores `x` and outputs the prior. Modern image pipelines use the VAE only as the first-stage compressor for latent diffusion, not as the final generator.

`phases/08-generative-ai/02-autoencoders-vae/code/main.py` implements a complete tiny VAE with hand-written backward pass. `init_vae(in_dim, hidden, z_dim, rng)` creates encoder weights `W1`, `W_mu`, `W_sig` and decoder weights `W1`, `W_out`. `forward(x, params, eps)` computes `h_enc = tanh(...)`, clamps `log_sigma2` to `[-6, 6]`, builds `z = mu + sigma * eps`, and decodes to `x_hat`. `loss_value(x, fwd, beta)` returns `(total, recon, kl)` and `backward(x, fwd, params, beta)` derives all gradients through the reparameterization and KL, including `d_lv_recon = 0.5 * d_z * sigma * eps`. `sample_mixture(n, d, rng)` generates two 8-D clusters, and `main()` trains for 40 epochs with `beta=0.2`, then samples from `N(0, I)` through the decoder.

### 2.2 GAN: learning plausibility without a density

A VAE's MSE decoder predicts the mean of plausible outputs, which is a blurry image. A GAN replaces pixel distance with a learned classifier [3]. A generator `G(z)` maps noise to samples; a discriminator `D(x)` outputs the probability that a sample is real. They play a minimax game: train `D` to separate real from fake, train `G` to fool `D`.

The original generator objective `log(1 - D(G(z)))` saturates when `D` is confident, so practical GANs use the non-saturating loss `-log D(G(z))` instead. Two failure modes dominate debugging. Mode collapse happens when `G` finds one mode that `D` cannot reject and repeats it forever. Vanishing gradient happens when `D` learns too fast and its output saturates, leaving `G` almost no learning signal. Stabilizers include lower discriminator learning rate, spectral normalization, and WGAN's Wasserstein objective with a gradient penalty [7].

`phases/08-generative-ai/03-gans-generator-discriminator/code/main.py` trains a 1-D GAN on a two-mode Gaussian mixture with pure standard library. `init_mlp(in_dim, hidden, out_dim, rng)` builds one-hidden-layer networks; `forward_g(z, G)` and `forward_d(x, D)` apply `leaky_relu` and `sigmoid`; `sample_real` and `sample_noise` create batches. `update_d(reals, fakes, D, lr)` accumulates gradients for real targets `1.0` and fake targets `0.0`; `update_g(noise_batch, G, D, lr)` differentiates through `D` to get `dL/dx_hat` and backpropagates into `G`. `main()` runs 800 steps and every 100 steps prints `D(real)`, `D(fake)`, and mode counts, flagging `[!] mode collapse` when either mode drops below 50 of 400 probes.

| Symptom | Likely cause | Repository fix to try |
| --- | --- | --- |
| `D(real)` near 0.99 and `D(fake)` near 0.01, generator loss flat | Discriminator too strong | Lower `d_lr` relative to `g_lr` in `main()` |
| One mode count collapses | Mode collapse | Add noise to `D` inputs or switch loss to WGAN-GP |
| Both `D` outputs near 0.5 early | Generator too strong or learning rate too high | Balance `g_lr` and `d_lr` |

*Table 2: GAN training diagnostics and the corresponding stabilizer to try in `03-gans-generator-discriminator/code/main.py` [3][7].*

**Bad:** Train a GAN and judge progress only by the loss curves. Losses in adversarial training oscillate even when quality improves.

**Good:** Print or inspect sample distributions at fixed intervals and watch mode coverage, as the repo's `modeA`, `modeB`, and `warn` diagnostics do.

> [!question]- Think first: Why does the non-saturating GAN generator loss `-log D(G(z))` avoid the vanishing gradient of `log(1 - D(G(z)))`?
> **Solution:** When `D` confidently classifies a fake as fake, `D(G(z))` is near zero and `log(1 - D(G(z)))` is near zero, so its gradient is tiny. In the non-saturating form `-log D` has a large gradient when `D` is near zero, giving the generator a strong push away from the mistake.

## 3. Conditioning and style: cGAN, Pix2Pix, and StyleGAN

### 3.1 Conditional GANs and Pix2Pix

An unconditional GAN produces arbitrary samples. Conditioning adds a signal `c` to both networks: `G(z, c)` and `D(x, c)`. In Pix2Pix the condition is a full input image, the generator is a U-Net with skip connections so low-level structure survives the bottleneck, and the discriminator is a PatchGAN that scores overlapping patches rather than the whole image. The generator loss combines an adversarial term with an L1 reconstruction term, `-log D(x, G(x)) + lambda * ||y - G(x)||_1`, typically with `lambda = 100`; L1 encourages sharper edges than L2. The discriminator must see the pair `(condition, output)` so it can judge consistency, not just realism.

CycleGAN removes the paired-data requirement by training two generators `G: X -> Y` and `F: Y -> X` with a cycle-consistency loss `||F(G(x)) - x||_1` plus the reverse. In 2026 unpaired editing is mostly diffusion with ControlNet or IP-Adapter, but the cycle-consistency idea still appears in domain adaptation.

`phases/08-generative-ai/04-conditional-gans-pix2pix/code/main.py` implements a 1-D labeled conditional GAN. `one_hot(c, num)` appends the class to the input, `g_forward(z, c, G, num_classes)` and `d_forward(x, c, D, num_classes)` condition both networks, `sample_real_conditional(n, num_classes, rng)` maps class 0 to mode `-2` and class 1 to `+2`, `update_d` alternates real and fake accumulation, and `update_g(noise, cs, G, D, num_classes, lr, l1_w=0.0, targets=None)` includes an optional L1 term toward targets. `main()` trains for 600 steps and prints per-class mean probes to verify conditioning is not ignored.

**Bad:** Feed `y` alone to the discriminator and expect it to learn that the output must match the input condition.

**Good:** Concatenate `(condition, output)` for `D` and keep an L1 term toward the paired target so the generator is anchored to a specific correct answer when one exists.

### 3.2 StyleGAN

StyleGAN separates the latent from style control. A mapping network maps `z` to an intermediate `w`, and a synthesis network starts from a learned constant feature map, injecting `w` at each resolution through adaptive instance normalization (AdaIN): normalize the feature map, then scale and shift with affine projections of `w`. Per-layer Gaussian noise supplies stochastic detail without changing global structure.

```text
AdaIN(x, y) = y_scale * (x - mean(x)) / std(x) + y_bias
w' = w_mean + psi * (w - w_mean)   # truncation trick
```

The truncation trick `psi < 1` pulls a sample toward the mean style, trading diversity for quality (`psi ≈ 0.7` is standard). StyleGAN2 replaced AdaIN with weight demodulation to remove droplet artifacts; StyleGAN3 made convolutions alias-free to stop texture sticking to the pixel grid. StyleGAN still wins narrow-domain photorealistic cases on latency because inference is one forward pass.

`phases/08-generative-ai/05-stylegan/code/main.py` implements a 1-D toy version. `init_mapping(z_dim, w_dim, depth, rng)` builds the MLP, `mapping(z, layers)` applies leaky ReLU layers, `mean_std(xs)` computes normalization statistics, `adain(features, scale, bias)` applies the style transform, `stylegan_forward(w, const, synth, noise_sigma, rng, adain_on=True)` runs three synthesis blocks with optional AdaIN and per-layer noise, and `init_synth(hidden, w_dim, rng)` initializes weights plus `scale` and `bias` projections. `main()` compares output spread with and without AdaIN, sweeps truncation `psi` from 0.0 to 1.0, and changes the noise seed to show detail changes while `w` stays fixed.

The mapping network reshapes the isotropic Gaussian `Z` into a learned `W` whose axes are closer to independent factors such as pose, lighting, and identity. AdaIN then injects that style at every resolution, letting low-resolution blocks control coarse structure and high-resolution blocks control fine detail, which also allows style mixing between images.

## 4. Diffusion: forward noise, reverse denoising, and conditional control

### 4.1 DDPM from scratch

Diffusion adds Gaussian noise to data over `T` small steps and trains one network to predict the noise added [4]. The forward process has a closed form: for a schedule `beta_t` with `alpha_t = 1 - beta_t` and `alpha_bar_t = prod alpha_s`, a noised sample is:

$$x_t = \sqrt{\bar{\alpha}_t}\,x_0 + \sqrt{1-\bar{\alpha}_t}\,\epsilon, \qquad \epsilon \sim \mathcal{N}(0,I), \qquad \mathcal{L} = \mathbb{E}\left[\lVert \epsilon - \epsilon_\theta(x_t, t)\rVert^2\right] \tag{2}$$

- $x_0$ — clean data sample;
- $x_t$ — noised sample at timestep $t$;
- $\beta_t$ — variance added at step $t$; $\alpha_t = 1 - \beta_t$;
- $\bar{\alpha}_t = \prod_{s=1}^{t}\alpha_s$ — cumulative signal retention;
- $\epsilon$ — the Gaussian noise actually added;
- $\epsilon_\theta(x_t, t)$ — network prediction used as the training target.

Sampling starts from `x_T ~ N(0, I)` and applies the reverse step for `t = T-1 ... 0`: estimate `eps_theta`, compute the posterior mean `(x_t - beta_t / sqrt(1 - alpha_bar_t) * eps_theta) / sqrt(alpha_t)`, and add noise of scale `sqrt(beta_t)` except on the final step. The network needs to know which timestep it is denoising; a sinusoidal embedding `sin_embed(t, T, dim)` is concatenated to the input in the toy, while production U-Nets use FiLM conditioning.

```mermaid
flowchart TD
    X0["Clean sample x_0"] --> Q["Forward noising: x_t = sqrt(alpha_bar_t) x_0 + sqrt(1 - alpha_bar_t) eps"]
    EPS["Gaussian noise eps"] --> Q
    Q --> XT["Noisy x_t"]
    XT --> NET["Denoiser epsilon_theta(x_t, t)"]
    T["Timestep embedding sin_embed(t)"] --> NET
    NET --> LOSS["Training loss: || epsilon - epsilon_theta ||^2"]
    XT --> REV["Reverse step: remove predicted noise and add sqrt(beta_t) noise"]
    NET --> REV
    REV --> X0H["Sample x_0 (or latent z_0, then VAE decode)"]
```

*Figure 3: The DDPM forward-noising and reverse-denoising loop implemented in `06-diffusion-ddpm-from-scratch/code/main.py`, including timestep conditioning and the noise-regression loss [4].*

`phases/08-generative-ai/06-diffusion-ddpm-from-scratch/code/main.py` implements the full loop. `make_schedule(T)` builds linear `betas` from `1e-4` to `0.02`, `alphas`, and `alpha_bars`. `init_net(x_dim, t_dim, hidden, rng)` builds an MLP whose first layer takes `x_dim + t_dim`; `forward(x_t, t_embed, net)` returns `(eps_hat, cache)`; `backward(target_eps, eps_hat, cache, net)` computes gradients for every parameter; `train(net, alpha_bars, T, steps, lr, t_dim, rng)` runs 4,000 steps on a two-mode 1-D mixture; `sample(net, alphas, alpha_bars, T, t_dim, rng)` runs the reverse chain; `histogram(samples, lo, hi, bins)` prints the recovered distribution.

Failure modes to know: the schedule matters (cosine schedules often improve FID over linear), raw timestep scalars do not condition image models properly, and epsilon prediction has poor signal-to-noise at extreme timesteps, which is why SD3, Flux, and SDXL use v-prediction `v = alpha * epsilon - sigma * x`.

### 4.2 Latent diffusion and classifier-free guidance

Pixel-space diffusion at 512×512 wastes compute on imperceptible high-frequency detail. Latent diffusion trains a VAE first, freezes it, and runs the diffusion model on compressed latents `z = E(x)`; sampling produces `z_0` and decodes `x = D(z_0)`. Text enters through cross-attention from prompt tokens into every U-Net or DiT block.

Conditioning uses classifier-free guidance (CFG): during training, drop the condition with some probability (replacing it with a null token), and at sampling compute both `eps_cond` and `eps_uncond`, then combine:

$$\epsilon_{\mathrm{cfg}} = (1 + w)\,\epsilon_{\mathrm{cond}} - w\,\epsilon_{\mathrm{uncond}} \tag{3}$$

- $\epsilon_{\mathrm{cond}}$ — denoiser prediction with the condition;
- $\epsilon_{\mathrm{uncond}}$ — denoiser prediction with the null condition;
- $w$ — guidance scale; higher values strengthen prompt adherence at the cost of diversity and saturation.

`w = 3-7` is the typical range.

`phases/08-generative-ai/07-latent-diffusion-stable-diffusion/code/main.py` demonstrates the two-stage idea in 1-D. `encode(x)` and `decode(z)` are a toy scale-by-0.5 map and its inverse; `NULL_CLASS = 2` is the drop-in null token; `init_net(x_dim, t_dim, c_dim, hidden, rng)` takes `x + t + c` embeddings; the training loop drops the class label 10% of the time; `sample(c_target, w)` runs the reverse chain with both conditional and unconditional predictions and applies `eps_cfg = (1 + w) * eps_c_0 - w * eps_u_0`. `main()` sweeps `w` in `[0.0, 1.0, 3.0, 7.0]` and prints per-class means.

**Bad:** Forget the VAE scaling factor (`~0.18215` in SD 1.x) so latents enter the diffusion model with the wrong variance, or mix SDXL LoRAs onto an SD3 latent space.

**Good:** Keep the latent scale, VAE, and text encoder version pinned together with the checkpoint, and tune CFG in `[3, 7]` rather than pushing to saturation.

> [!question]- Think first: Why does classifier-free guidance need an unconditional prediction from the *same* network instead of a separately trained unconditional model?
> **Solution:** Dropping the condition during training teaches one network both the conditional and unconditional distributions, so the two predictions are aligned in scale and represent the guidance difference cleanly. It also doubles the number of forward passes at inference but avoids maintaining two models.

### 4.3 ControlNet, LoRA, and editing

Text pins down semantics but not layout. ControlNet clones the frozen diffusion encoder, freezes the original, trains the clone to read an extra conditioning map (pose, depth, edges), and connects the clone back to the decoder through zero-initialized convolutions so it starts as a no-op. LoRA freezes a weight `W` and adds a low-rank delta `B A` with rank `r << d`, training a few million parameters instead of billions [8]; runtime scaling `W + alpha * B A` lets multiple adapters stack. IP-Adapter adds an image reference through a small CLIP-image token adapter.

Inpainting regenerates inside a mask and keeps the rest. The naive method replaces unmasked latent dimensions at each reverse step with the forward-noised clean image; proper inpainting models (SD-Inpaint, Flux-Fill) use a 9-channel U-Net input `[noisy latent, encoded source, mask]` so the model sees surrounding context. SDEdit adds noise to a source image up to an intermediate time `t/T` and denoises with a new prompt; `t/T` controls fidelity versus creative change. Outpainting is inpainting with mask inverted.

`phases/08-generative-ai/08-controlnet-lora-conditioning/code/main.py` tests the two mechanisms in 1-D. `lora_forward(W_frozen, A, B, x, alpha=1.0)` computes `(W + alpha B A) x`; `train_lora(W_frozen, W_target, r, rng, steps=4000, lr=0.01)` learns `A` and `B` by gradient descent on a random input stream and reports residual MSE for ranks 1, 2, and 4; `controlnet_toy(steps, rng)` trains a gated side signal where `gate` starts at 0.0 and ramps up as the side network learns. `phases/08-generative-ai/09-inpainting-outpainting-editing/code/main.py` implements `train`, `inpaint(net, alphas, alpha_bars, T, t_dim, d, clean, mask, rng)` which pins unmasked dimensions to the forward-noised clean sample at every step, and `sample_unconditional`. `main()` tests masking dims `3-4` and outpainting dims `0-2`.

| Task | Mechanism | Repo evidence |
| --- | --- | --- |
| Layout control | ControlNet cloned encoder plus zero-conv skips | `controlnet_toy` gate starts at 0 |
| Concept/style tuning | LoRA `W + alpha B A` | `train_lora` MSE drops once `r` reaches true delta rank |
| Fill a masked region | Context-aware denoising with pinned unmasked dims | `inpaint` pins `clean` on each reverse step |
| Stylize whole image | SDEdit noise up to `t/T` | Same reverse loop with a higher starting noise |

*Table 3: Comparative summary of conditional and editing mechanisms for pretrained diffusion models, with the repository evidence that demonstrates each.*

**Bad:** Stack a LoRA at `alpha = 3.0` and two ControlNets at weight `1.0` each to "make it stronger"; the output over-saturates and loses prompt fidelity.

**Good:** Treat LoRA `alpha` and ControlNet weights as regularizers with total weight near `1.0`, and verify each addition with a fixed seed and prompt set.

## 5. Modalities, faster sampling, and a different axis: video, audio, 3D, flow matching, and VAR

### 5.1 Video generation

Video adds a temporal axis. A 3D VAE compresses `(T, H, W, C)` into spatiotemporal latents, a DiT operates on 3D patches, and factorization splits attention into spatial attention within frames and temporal attention across frames to avoid cubic cost. Independent per-frame sampling flickers because each frame gets independent noise; joint sequence sampling couples frames through shared attention or shared noise. Production models also accept image-to-video conditioning on the first frame and dense re-captioned prompts.

`phases/08-generative-ai/10-video-generation/code/main.py` models this in 1-D. `T_FRAMES = 6`, `POS_DIM = 4`, `make_video(rng)` generates a smooth linear trajectory plus noise, `patchify_with_pos(video)` concatenates each frame value with a sinusoidal time-position embedding, `train_joint(net, alpha_bars, T, t_dim, steps, lr, rng)` denoises all frames jointly, `sample_joint` samples a coherent clip, `independent_per_frame` samples each frame separately, and `frame_deltas` measures frame-to-frame jumps. `main()` trains 3,000 steps and prints joint versus independent average deltas; the joint sampler has smaller deltas, the analog of less flicker.

### 5.2 Audio generation

Audio is a 1-D signal at 16–48 kHz, too long to model raw. Neural codecs (Encodec, SoundStream, DAC) compress waveform to discrete tokens at 50–75 Hz using residual vector quantization (RVQ), and a transformer or diffusion model generates the token sequence. Token-autoregressive models dominate streaming speech and voice cloning; flow matching wins on music and effects where fixed-clip latency is acceptable. Voice prompts of a few seconds act as prefix conditioning for cloning, which makes abuse detection and consent checks part of the production stack.

`phases/08-generative-ai/11-audio-generation/code/main.py` simulates codec-token generation with a bigram-style model. `make_tokens(style, length, rng)` creates style 0 alternating and style 1 ramp sequences; `init_counts()` and `update_counts(counts, sequence, style)` build per-style conditional token counts; `probs(counts, style, prev_tok)` normalizes; `entropy(p)` reports uncertainty; `generate(counts, style, start, length, rng, temperature=1.0)` samples with optional temperature; `main()` trains on 500 sequences per style, generates at temperatures 0.7 and 1.0, prints entropy, and runs a VALL-E-style prompt continuation.

### 5.3 3D generation

3D has no single runtime. Gaussian Splatting represents a scene as a cloud of 3D Gaussians that are projected and alpha-composited, fitting scenes in minutes with fast rendering. Generative pipelines usually run multi-view diffusion (Zero123, MVDream, SV3D, CAT3D) to produce consistent views and then reconstruct to a Gaussian splat or mesh. NeRF represents a scene with an MLP that outputs color and density along rays; DreamFusion's score distillation sampling uses a 2D diffusion score as a gradient for 3D optimization.

`phases/08-generative-ai/12-3d-generation/code/main.py` is a 2-D Gaussian-splat fit. `SIZE = 12`, `make_target(size)` builds two smooth bright blobs, `init_gaussians(n, rng)` initializes positions, sigma, and color, `gaussian_value(x, y, g)` and `render(gaussians)` sum Gaussian contributions into an image, `mse(a, b)` measures error, `finite_diff_step(gaussians, target, lr, eps=0.1)` estimates gradients numerically for position, sigma, and color, and `ascii_img` prints the fit. `main()` fits 2, 4, and 8 Gaussians for 30 steps and reports final MSE.

### 5.4 Flow matching and rectified flows

Diffusion walks a curved path from noise to data. Flow matching defines a straight-line interpolant `x_t = t * x_1 + (1 - t) * x_0` with `x_0` from data and `x_1 ~ N(0, I)`, then trains a network `v_theta(x_t, t)` to predict the constant velocity `x_1 - x_0` [6]:

$$\mathcal{L}_{\mathrm{CFM}} = \mathbb{E}_{t, x_0, x_1}\left[\lVert v_\theta(x_t, t) - (x_1 - x_0)\rVert^2\right], \qquad x_{t-dt} = x_t - dt\,v_\theta(x_t, t) \tag{4}$$

- $t \in [0,1]$ — interpolation time, data at 0 and noise at 1;
- $x_0$ — data sample; $x_1$ — Gaussian noise sample;
- $x_t = t x_1 + (1-t) x_0$ — straight-line interpolant;
- $v_\theta(x_t, t)$ — learned velocity field;
- $dt$ — Euler integration step when sampling backward in time.

Training is simulation-free because the target is a closed-form difference. Sampling integrates the ODE backward in time with a few Euler steps. Rectified flow adds a reflow loop: integrate the learned model to create matched pairs and retrain on them, straightening the paths further. SD3, Flux, and AudioCraft 2 use flow matching; distillation (Consistency Models, LCM, Flux-schnell, SD3-Turbo) collapses the remaining steps; DDIM provides deterministic non-Markovian sampling for diffusion models [5].

`phases/08-generative-ai/13-flow-matching-rectified-flows/code/main.py` implements this in 1-D. `forward(x, t, net)` featurizes `[x, t, t^2, sin(2 pi t), cos(2 pi t)]`; `train(net, steps, lr, rng)` samples `x0` and `x1`, interpolates `x_t = t * x1 + (1 - t) * x0`, and regresses `target = x1 - x0`; `sample(net, num_steps, rng)` Euler-integrates backward with step `dt = 1 / num_steps`; `histogram` prints the result. `main()` compares 1, 2, 4, 8, and 20 steps on a two-mode mixture and shows the straight-line flow recovering modes at far fewer steps than DDPM.

**Bad:** Confuse time direction between DDPM (`t = 0` data, `t = T` noise) and flow matching (`t = 0` data, `t = 1` noise), or compute CFG on `epsilon` when the model predicts `v`.

**Good:** Keep the convention documented, scale `t` consistently, and use velocity-form guidance `v_cfg = (1 + w) * v_cond - w * v_uncond`.

> [!warning] Technical rigor note — time conventions, guidance forms, and score-theory equivalence
> DDPM, score-based SDEs, and flow matching are different coordinate systems for the same denoising idea [5][6]. DDPM indexes data at $t=0$ and noise at $t=T$; flow matching indexes data at $t=0$ and noise at $t=1$, and the model parameterization changes the sign and scale of the CFG combination. Mixing conventions across a checkpoint, scheduler, or guidance wrapper silently corrupts samples. Also remember that continuous-time formulations are approximations of finite-step samplers; reporting quality must always state step count, discretization, and random seed.

Holding the orientation fixed makes the step-count comparison between the two families meaningful.

> [!question]- Think first: Why can flow matching use a one-step Euler sampler while DDPM with `T = 1000` typically needs dozens of steps?
> **Solution:** The flow-matching target `x_1 - x_0` is constant along a straight path, so a large Euler step approximates the true integral well. DDPM's reverse process follows a curved, stochastic trajectory whose score changes across noise levels, so coarse steps accumulate error unless a smarter schedule or deterministic sampler is used.

### 5.5 Visual autoregressive modeling (VAR)

Pixel-by-pixel or token-by-token raster generation suffers from an unnatural generation order: an early corner has no knowledge of the final image. VAR changes the axis from space to scale. A multi-scale residual VQ tokenizer produces token grids at `1×1`, `2×2`, `4×4`, and so on, each scale encoding the residual missed by coarser scales; the decoder sums upsampled scale embeddings. A transformer predicts the whole next scale in parallel, conditioning causally on all previous scales, so generation takes `K` forward passes instead of `H × W` token steps. The paper reports power-law scaling of FID with compute.

`phases/08-generative-ai/19-visual-autoregressive-var/code/main.py` implements the mechanism on 8×8 synthetic patterns with NumPy. Constants are `IMG = 8`, `SCALES = (1, 2, 4, 8)`, `CODEBOOK = 16`. `make_patterns` builds solid, gradient, ring, checker, and cross images; `fit_codebook(samples, k, iters=30, seed=0)` runs k-means; `encode` and `downsample`/`upsample` convert between images and grids; `tokenize_multiscale(img, codebooks)` computes residual tokens per scale; `detokenize_multiscale(tokens, codebooks)` sums scale embeddings; `train_codebooks(images)` fits per-scale codebooks; `fit_predictor(token_streams)` stores per-scale conditional histograms keyed by previous-scale context; `generate(predictors, codebooks, rng)` samples one scale at a time in parallel within the scale; `reconstruction_mse` checks rebuild error. `main()` prints train/validation MSE, three generated trials, and the scale-order attention counts.

## 6. Evaluation and the phase 8 runbook

### 6.1 FID, CLIP score, and human preference

FID extracts Inception-v3 features for real and generated images, fits a Gaussian to each, and computes the Fréchet distance:

$$\mathrm{FID} = \lVert \mu_r - \mu_g \rVert^2 + \operatorname{Tr}\!\left(\Sigma_r + \Sigma_g - 2(\Sigma_r\Sigma_g)^{1/2}\right) \tag{5}$$

- $\mu_r, \Sigma_r$ — mean and covariance of real-image features;
- $\mu_g, \Sigma_g$ — mean and covariance of generated-image features;
- $\operatorname{Tr}$ — matrix trace;
- lower is better, and the value depends on the feature extractor chosen.

It is biased upward at small sample counts (always use at least 10,000), depends on Inception features trained on ImageNet, and can be gamed by overfitting the Inception prior. CMMD replaces the Inception feature map with CLIP features and uses maximum mean discrepancy instead of a Gaussian fit.

CLIP score computes cosine similarity between a generated image's CLIP embedding and a prompt's CLIP text embedding. It measures adherence, not realism, and has blind spots on compositional prompts. Human preference is collected as blinded pairwise wins and aggregated with Elo or Bradley-Terry. The production rule is that no single metric is a claim: report sample quality, prompt adherence, preference win rate, and a sample-based failure audit.

`phases/08-generative-ai/14-evaluation-fid-clip-score/code/main.py` implements all three on synthetic feature vectors. `mean_vec`, `covariance`, and `trace` compute the statistics; `matmul` and `inverse` support `jacobi_sqrt(M, iters=30)` which uses Denman-Beavers iteration; `fid(real_features, gen_features)` computes the Fréchet distance; `clip_like(a, b)` computes cosine similarity; `elo_update(r_a, r_b, winner, k=32)` updates Elo ratings; `make_features(center, n, d, rng, scale=0.4)` creates synthetic pools. `main()` shows FID bias at `N = 50, 200, 1000` on identical distributions, separation across center shifts, CLIP-like scores, and an Elo curve after 200 synthetic wins.

**Bad:** Report FID on 1,000 samples at a different resolution than the baseline, with one seed. That number is noise.

**Good:** Use 10–30k samples, matched resolution and feature extractor, multiple seeds with standard deviation, plus CLIP/CMMD and a blinded preference test.

### 6.2 Runbook

All phase 8 Python scripts run standalone from the repository root. Only `19-visual-autoregressive-var` requires NumPy; the rest are pure standard library.

```bash
python3 phases/08-generative-ai/01-generative-models-taxonomy-history/code/main.py
python3 phases/08-generative-ai/02-autoencoders-vae/code/main.py
python3 phases/08-generative-ai/03-gans-generator-discriminator/code/main.py
python3 phases/08-generative-ai/04-conditional-gans-pix2pix/code/main.py
python3 phases/08-generative-ai/05-stylegan/code/main.py
python3 phases/08-generative-ai/06-diffusion-ddpm-from-scratch/code/main.py
python3 phases/08-generative-ai/07-latent-diffusion-stable-diffusion/code/main.py
python3 phases/08-generative-ai/08-controlnet-lora-conditioning/code/main.py
python3 phases/08-generative-ai/09-inpainting-outpainting-editing/code/main.py
python3 phases/08-generative-ai/10-video-generation/code/main.py
python3 phases/08-generative-ai/11-audio-generation/code/main.py
python3 phases/08-generative-ai/12-3d-generation/code/main.py
python3 phases/08-generative-ai/13-flow-matching-rectified-flows/code/main.py
python3 phases/08-generative-ai/14-evaluation-fid-clip-score/code/main.py
python3 phases/08-generative-ai/19-visual-autoregressive-var/code/main.py
```

To modify behavior safely, change one knob at a time:

- In `02-autoencoders-vae`, sweep `beta` in `main()` from `0.01` to `5.0` and record reconstruction versus KL.
- In `03-gans-generator-discriminator`, change `d_lr` to `0.02` and watch `D(real)` and `D(fake)` collapse together.
- In `04-conditional-gans-pix2pix`, add `l1_w > 0` and inspect per-class means.
- In `06-diffusion-ddpm-from-scratch`, lower `T` from 40 to 10 and watch the two-mode histogram blur.
- In `07-latent-diffusion-stable-diffusion`, run CFG at `w = 0.0` then `w = 7.0` and compare class separation.
- In `08-controlnet-lora-conditioning`, raise `r` past the true delta rank and confirm residual MSE reaches near zero.
- In `13-flow-matching-rectified-flows`, compare 1, 4, and 20 Euler steps.
- In `19-visual-autoregressive-var`, change `SCALES` or `CODEBOOK` and observe reconstruction MSE.

| File | What it proves | Primary symbols |
| --- | --- | --- |
| `phases/08-generative-ai/01-generative-models-taxonomy-history/code/main.py` | Explicit vs implicit density | `kde_density`, `histogram_density`, `implicit_generator` |
| `phases/08-generative-ai/02-autoencoders-vae/code/main.py` | Reparameterization and ELBO | `forward`, `loss_value`, `backward` |
| `phases/08-generative-ai/03-gans-generator-discriminator/code/main.py` | Minimax and mode collapse | `update_d`, `update_g`, `forward_d` |
| `phases/08-generative-ai/04-conditional-gans-pix2pix/code/main.py` | Conditional generation | `g_forward`, `d_forward`, `update_g` |
| `phases/08-generative-ai/05-stylegan/code/main.py` | Mapping plus AdaIN | `mapping`, `adain`, `stylegan_forward` |
| `phases/08-generative-ai/06-diffusion-ddpm-from-scratch/code/main.py` | DDPM training and reverse chain | `make_schedule`, `forward`, `sample` |
| `phases/08-generative-ai/07-latent-diffusion-stable-diffusion/code/main.py` | CFG on latent diffusion | `encode`, `decode`, `sample` |
| `phases/08-generative-ai/08-controlnet-lora-conditioning/code/main.py` | LoRA rank and gated ControlNet | `lora_forward`, `train_lora`, `controlnet_toy` |
| `phases/08-generative-ai/13-flow-matching-rectified-flows/code/main.py` | Straight-line velocity field | `forward`, `train`, `sample` |
| `phases/08-generative-ai/14-evaluation-fid-clip-score/code/main.py` | FID, CLIP, Elo | `fid`, `clip_like`, `elo_update` |
| `phases/08-generative-ai/19-visual-autoregressive-var/code/main.py` | Next-scale prediction | `tokenize_multiscale`, `fit_predictor`, `generate` |

*Table 4: Phase 08 lesson files, the mechanism each demonstrates, and the primary symbols implementing it.*

## Build and experiment task

Goal: build a small diffusion-versus-flow-matching step-count experiment on top of the repo's 1-D toy models and measure quality per sampling step.

1. Read `phases/08-generative-ai/06-diffusion-ddpm-from-scratch/code/main.py` and `phases/08-generative-ai/13-flow-matching-rectified-flows/code/main.py`, then copy the training and sampling functions into a scratch script you control.
2. For both models, train on the same two-mode mixture for the repo's default budgets (4,000 DDPM steps, 6,000 flow-matching steps) and record final training loss.
3. Sample 500 values from each. Compute the fraction falling in each mode (`x < 0` versus `x > 0`) and the mean absolute deviation from the nearest true mode center (`-2.0` and `+2.0`).
4. For the flow model, sweep Euler steps over `{1, 2, 4, 8, 20}` and record the same two metrics; for DDPM, try `T` values `{10, 20, 40}` by regenerating the schedule and retraining or sampling.
5. Read `phases/08-generative-ai/07-latent-diffusion-stable-diffusion/code/main.py`, then extend your flow sampler with classifier-free guidance `w in {0, 3, 7}` on a two-class mixture and record the per-class means.

**Verification criteria:** both samplers recover both modes with roughly balanced mode counts when given enough steps, the flow model's 4-step quality is close to its 20-step quality while DDPM degrades earlier as `T` shrinks, and your CFG sweep shows class separation increasing with `w` until saturation.

## Key takeaways

- Generative models trade explicit density, implicit sampling, and iterative refinement; the right family depends on whether you need likelihoods, speed, controllability, or quality.
- The VAE's reparameterization `z = mu + sigma * epsilon` makes sampling differentiable; the KL penalty shapes the latent space, and `beta` controls the sharpness/structure trade.
- GANs learn plausibility without a density, but require careful balancing to avoid mode collapse and vanishing gradients; StyleGAN adds a mapping network and AdaIN for disentangled style control.
- Pix2Pix's recipe — U-Net generator, PatchGAN discriminator, L1 anchor, paired `(condition, output)` discriminator input — remains strong on narrow paired image-to-image tasks.
- DDPM reduces generative modeling to noise regression; latent diffusion compresses the data domain with a frozen VAE first, and CFG amplifies conditioning at sampling time.
- ControlNet, LoRA, SDEdit, and mask-aware inpainting make pretrained diffusion controllable without retraining the base model.
- Flow matching replaces the curved diffusion path with a straight velocity field, enabling 4–8 step sampling and powering SD3, Flux, and modern audio models; VAR changes the generation axis from tokens to scales.
- Evaluation needs all three pillars — distribution distance (FID/CMMD), prompt adherence (CLIP score), and preference (Elo) — plus a qualitative failure audit; any single metric can be gamed.

## Chapter exam

Pass bar: score at least 6 of 8 before moving on, and mark any misses against [[AI/01_Courses/AI_From_Scratch/00_Study_Plan|00_Study_Plan]]. Answer each question before opening the solution.

### Question 1

In `phases/08-generative-ai/02-autoencoders-vae/code/main.py`, why does `forward` sample `z = mu + sigma * eps` instead of calling a Gaussian sampler directly on `mu` and `sigma`?

> [!success]- Show solution
> **Answer:** Writing the stochastic sample as a deterministic function of `mu` and `sigma` plus fixed noise `eps` moves the randomness outside the parameter path. Gradients then flow through `mu` and `sigma` exactly as through any deterministic arithmetic, so the encoder can be trained by backpropagation.
>
> **Why:** A direct sample from `q(z | x)` has no derivative with respect to its parameters; reparameterization replaces that with a differentiable shift-and-scale.

### Question 2

You train the VAE with `beta = 5.0` from the first epoch and reconstruction MSE stays high while KL is near zero. What failure mode is this, and how do you fix it?

> [!success]- Show solution
> **Answer:** Posterior collapse: the KL term dominates and pushes `q(z | x)` to the prior, so `z` carries no information about `x` and the decoder can only produce the dataset mean. Fix by annealing `beta` from near zero, lowering its final value, or using free bits so inactive dimensions stop being penalized.
>
> **Why:** The KL term is a regularizer; starting with a large weight removes the incentive to encode the input before the decoder has learned anything useful.

### Question 3

In `phases/08-generative-ai/03-gans-generator-discriminator/code/main.py`, why does `update_g` use `dL_dpre2 = p - 1.0`?

> [!success]- Show solution
> **Answer:** The generator maximizes `log D(G(z))`, so its loss is `-log p` where `p = D(x_hat)`. The derivative of `-log p` with respect to the discriminator logit is `- (1/p) * p * (1 - p) = p - 1`. That gradient is backpropagated through `D` to produce `dL/dx_hat`, then through `G`.
>
> **Why:** This is the non-saturating generator objective; computing gradients through the discriminator is what turns its judgment into a learning signal for the generator.

### Question 4

Why must a conditional discriminator in Pix2Pix take the pair `(condition, output)` instead of only the output image?

> [!success]- Show solution
> **Answer:** Realism of the output alone does not prove it matches the condition. Receiving both lets `D` detect outputs that look like real images but are inconsistent with the sketch, mask, or class label. Without the condition, `G` can ignore the condition and still fool `D`.
>
> **Why:** Conditioning is a joint property of input and output; the training signal must observe both to enforce it.

### Question 5

In `phases/08-generative-ai/06-diffusion-ddpm-from-scratch/code/main.py`, why does `sample` skip adding noise when `t == 0`?

> [!success]- Show solution
> **Answer:** The final reverse step should land directly on the denoised data estimate. Adding `sqrt(beta_t) * noise` at the last step would perturb the clean sample back into noise with no subsequent step to remove it, lowering sample quality.
>
> **Why:** The reverse chain adds stochasticity only between intermediate noise levels; the `t = 0` endpoint is the deterministic posterior mean.

### Question 6

A latent diffusion pipeline outputs noisy, washed-out images. You changed the VAE to a new version that uses a different scaling factor. What is the most likely bug, and where does `phases/08-generative-ai/07-latent-diffusion-stable-diffusion/code/main.py` show the equivalent invariant?

> [!success]- Show solution
> **Answer:** The latents entering the diffusion model have the wrong variance because the VAE's scaling constant was not updated or applied. In the toy, `encode(x)` scales to a smaller domain and `decode(z)` applies the exact inverse, and `sample` decodes before returning; the encoder and decoder must stay paired. For real checkpoints, the VAE and its scale factor must match the diffusion model's training latent space.
>
> **Why:** Diffusion assumes a specific latent distribution; a mismatched scale shifts the noise schedule and the model's predictions become out of distribution.

### Question 7

Why does the joint video sampler in `phases/08-generative-ai/10-video-generation/code/main.py` have smaller `frame_deltas` than `independent_per_frame`?

> [!success]- Show solution
> **Answer:** `train_joint` denoises all frames together with a single noise prediction that sees all frame values and their time-position embeddings, so adjacent frames are coupled during training and sampling. `independent_per_frame` draws independent noise per frame, so frame-to-frame jumps are just independent noise fluctuations, the 1-D analog of flicker.
>
> **Why:** Temporal coherence is learned from coupled denoising; independent per-frame generation has no signal telling consecutive frames to agree.

### Question 8

In `phases/08-generative-ai/14-evaluation-fid-clip-score/code/main.py`, why does `fid` on two identical synthetic distributions grow as `N` gets small, and what should you do before comparing two image generators?

> [!success]- Show solution
> **Answer:** The covariance estimate from a finite sample is biased and noisy; with small `N` the Gaussian fits and the trace term produce an upward-biased distance even for identical distributions. Use at least 10,000 samples, matched resolution and feature extractor, multiple seeds, and triangulate with CLIP/CMMD and human preference.
>
> **Why:** FID is a sample-statistic estimator, not an exact distance; low-N numbers are dominated by estimator variance rather than model quality.

## References

[1] Prince, S. J. D. (2023/2026). *Understanding Deep Learning.* MIT Press, ISBN 978-0-262-04864-4. — Textbook companion for generative-model taxonomies, normalizing flows, VAEs, GANs, and diffusion with the full ELBO derivations.

[2] Kingma, D. P., & Welling, M. (2013). *Auto-Encoding Variational Bayes.* arXiv:1312.6114. https://arxiv.org/abs/1312.6114 — Introduces amortized variational inference, the reparameterization trick, and the VAE objective implemented in `02-autoencoders-vae`.

[3] Goodfellow, I., Pouget-Abadie, J., Mirza, M., et al. (2014). *Generative Adversarial Networks.* arXiv:1406.2661. https://arxiv.org/abs/1406.2661 — Introduces the adversarial minimax game implemented in `03-gans-generator-discriminator`.

[4] Ho, J., Jain, A., & Abbeel, P. (2020). *Denoising Diffusion Probabilistic Models.* arXiv:2006.11239. https://arxiv.org/abs/2006.11239 — Introduces the DDPM forward-noising closed form, noise-regression loss, and reverse chain implemented in `06-diffusion-ddpm-from-scratch`.

[5] Song, Y., Sohl-Dickstein, J., Kingma, D. P., et al. (2020). *Score-Based Generative Modeling through Stochastic Differential Equations.* arXiv:2011.13456. https://arxiv.org/abs/2011.13456 — Unifies diffusion and score matching under stochastic differential equations; also motivates deterministic samplers such as DDIM (Song, Meng, & Ermon, 2020, arXiv:2010.02502, https://arxiv.org/abs/2010.02502).

[6] Lipman, Y., Chen, R. T. Q., Ben-Hamu, H., et al. (2022). *Flow Matching for Generative Modeling.* arXiv:2210.02747. https://arxiv.org/abs/2210.02747 — Introduces conditional flow matching and the straight-line regression target implemented in `13-flow-matching-rectified-flows`.

[7] Arjovsky, M., Chintala, S., & Bottou, L. (2017). *Wasserstein GAN.* arXiv:1701.07875. https://arxiv.org/abs/1701.07875 — Introduces the Wasserstein objective and gradient-penalty stabilizers cited for GAN training.

[8] Hu, E. J., Shen, Y., Wallis, P., et al. (2021). *LoRA: Low-Rank Adaptation of Large Language Models.* arXiv:2106.09685. https://arxiv.org/abs/2106.09685 — Introduces low-rank adapters used here for diffusion fine-tuning and implemented in `08-controlnet-lora-conditioning`.

[9] Kingma, D. P., & Dhariwal, P. (2018). *Glow: Generative Flow with Invertible 1x1 Convolutions.* arXiv:1807.03039. https://arxiv.org/abs/1807.03039 — Representative exact-likelihood invertible normalizing flow; the explicit-density family referenced in Table 1.

---

**Next chapter:** [[AI/01_Courses/AI_From_Scratch/03_Transformers_Generative_And_RL/03_Reinforcement_Learning_And_PostTraining_Foundations|03 — Reinforcement learning and post-training foundations]] turns to sequential decision making, value estimation, and the policy-gradient stack that aligns modern generative models.
