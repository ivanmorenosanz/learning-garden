---
type: course
domain: AI
level: intermediate
status: consolidated
sources:
  - "https://github.com/rohitg00/ai-engineering-from-scratch"
  - "phases/04-computer-vision/02-convolutions-from-scratch/code/main.py"
  - "phases/04-computer-vision/03-cnns-lenet-to-resnet/code/main.py"
  - "phases/04-computer-vision/06-object-detection-yolo/code/main.py"
  - "phases/04-computer-vision/07-semantic-segmentation-unet/code/main.py"
  - "phases/04-computer-vision/08-instance-segmentation-mask-rcnn/code/main.py"
  - "phases/04-computer-vision/14-vision-transformers/code/main.py"
  - "phases/04-computer-vision/18-open-vocab-clip/code/main.py"
  - "phases/04-computer-vision/19-ocr-document-understanding/code/main.py"
  - "phases/04-computer-vision/22-3d-gaussian-splatting/code/main.py"
  - "phases/04-computer-vision/24-sam3-open-vocab-segmentation/code/main.py"
  - "phases/04-computer-vision/28-world-models-video-diffusion/code/main.py"
  - "phases/06-speech-and-audio/01-audio-fundamentals/code/main.py"
  - "phases/06-speech-and-audio/02-spectrograms-mel-features/code/main.py"
  - "phases/06-speech-and-audio/04-speech-recognition-asr/code/main.py"
  - "phases/06-speech-and-audio/05-whisper-architecture-finetuning/code/main.py"
  - "phases/06-speech-and-audio/07-text-to-speech/code/main.py"
  - "phases/06-speech-and-audio/13-neural-audio-codecs/code/main.py"
  - "phases/06-speech-and-audio/14-voice-activity-detection-turn-taking/code/main.py"
  - "phases/06-speech-and-audio/15-streaming-speech-to-speech-moshi-hibiki/code/main.py"
  - "phases/06-speech-and-audio/16-anti-spoofing-audio-watermarking/code/main.py"
  - "Prince (2023/2026), Understanding Deep Learning, MIT Press"
  - "LeCun, Bottou, Bengio & Haffner (1998), Gradient-Based Learning Applied to Document Recognition"
  - "He, Zhang, Ren & Sun (2015), Deep Residual Learning for Image Recognition, arXiv:1512.03385"
related:
  - "[[AI/00_MOCs/MOC_AI|AI Engineering MOC]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Generative_Models_Multimodal_And_Diffusion|Generative models, multimodal, and diffusion]]"
  - "[[AI/01_Courses/AI_From_Scratch/00_Study_Plan|00_Study_Plan]]"
  - "[[AI/01_Courses/Understanding_Deep_Learning/02_Generalization_And_Modern_Architectures/02_Convolutional_And_Residual_Networks|UDL: convolutional and residual networks]]"
  - "[[AI/01_Courses/Understanding_Deep_Learning/02_Generalization_And_Modern_Architectures/03_Transformers_And_Self_Attention|UDL: transformers and self-attention]]"
  - "[[AI/01_Courses/AI_From_Scratch/02_Neural_Networks_And_Modalities/01_Deep_Learning_Core_And_Autograd|01 — Deep learning core and autograd]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Tokenization_And_Embeddings|Tokenization and embeddings]]"
tags:
  - ai
  - ai-engineering
  - ai-from-scratch
  - course
  - computer-vision
  - speech-audio
  - cnns
  - vision-transformers
  - speech-recognition
created: 2026-12-22
updated: 2026-12-24
---

# 02 — Computer vision and audio foundations

> Up: [[AI/01_Courses/AI_From_Scratch/INDEX|AI Engineering from Scratch MOC]] · Theme: [[AI/01_Courses/AI_From_Scratch/INDEX#Theme 2 — Deep learning, vision, NLP, and speech|Theme 2 — Deep learning, vision, NLP, and speech]] · Prev: [[AI/01_Courses/AI_From_Scratch/02_Neural_Networks_And_Modalities/01_Deep_Learning_Core_And_Autograd|01 — Deep learning core and autograd]] · Next: [[AI/01_Courses/AI_From_Scratch/02_Neural_Networks_And_Modalities/03_NLP_Tokenization_And_PreTransformer_Models|03 — NLP, tokenization, and pre-transformer models]]

> [!abstract] Abstract
> Vision and audio are signal-processing problems with the same architectural arc: move raw high-dimensional samples into representations where convolutions, attention, or sequence models can exploit structure [1]. This chapter implements two-dimensional convolution from scratch and via `im2col`, builds LeNet-to-ResNet backbones with residual skip connections, and covers detection, segmentation, and 3D scene representations before moving to Vision Transformers and CLIP contrastive alignment [2][3][4][5]. On the audio side it derives waveforms, sampling and aliasing, the Short-Time Fourier Transform, Mel filterbanks, and log-Mel features, then applies them to CTC speech recognition, Whisper-style encoder-decoder models, TTS, residual vector quantization codecs, streaming voice, and audio anti-spoofing [1]. Every modality ends with its own evaluation granularity, from per-class IoU to word error rate.

**In one sentence:** Vision and audio are two sides of the same signal-processing problem: move raw high-dimensional samples into representations where convolutions, attention, and sequence models can find structure.

**If you remember only one thing:** Inductive bias is the whole design story: convolutions assume local translation-equivariant patterns, spectrograms turn sound into a 2D time-frequency image, and transformers trade that bias for scale and flexibility.

> [!info] New to vision and audio models?
> Think of a camera and a microphone as two ways of sampling a continuous world. An image is a frozen grid of brightness measurements; a sound is a long ribbon of air-pressure readings. A convolution is a small stencil slid over the grid looking for edges, while a Mel spectrogram is a stack of tuning-fork filters that turns the ribbon into a picture of which pitches are present over time — and once sound is a picture, the same visual machinery can read it.

```mermaid
flowchart LR
  IMG["Image: pixel grid (C, H, W)"] --> CONV["Convolution / CNN backbone"]
  CONV --> DET["Detection, segmentation, 3D"]
  CONV --> VIT["Patch tokens / ViT / CLIP"]
  WAV["Audio waveform samples"] --> STFT["Framing + STFT + Mel + log"]
  STFT --> FEAT["Log-Mel spectrogram"]
  FEAT --> ASR["CTC ASR, Whisper, TTS, RVQ codecs"]
```

*Figure 1: The shared representation pipeline for vision and audio: raw samples are mapped into structured grids (feature maps or log-Mel spectrograms) that convolutional, transformer, and sequence models consume [1][2].*

## Prerequisites

- [[AI/01_Courses/AI_From_Scratch/02_Neural_Networks_And_Modalities/01_Deep_Learning_Core_And_Autograd|01 — Deep learning core and autograd]] for layers, activations, backpropagation, and training loops.
- [[AI/01_Courses/AI_From_Scratch/01_Foundations/02_Math_Foundations_From_Scratch|02 — Math foundations from scratch]] for matrices, norms, Fourier intuition, and numerical stability.
- Python with NumPy for phase 4 and PyTorch for the deep vision lessons; phase 6 early demos use only the standard library.

## Theory anchors

Deep theory and math live in the canonical atomic concepts and textbook course; this chapter keeps the repository-specific walkthrough, code paths, and commands.

- [[AI/02_Atomic_Concepts/01_Foundations/Generative_Models_Multimodal_And_Diffusion|Generative models, multimodal, and diffusion]]
- [[AI/01_Courses/Understanding_Deep_Learning/02_Generalization_And_Modern_Architectures/02_Convolutional_And_Residual_Networks|UDL: convolutional and residual networks]]
- [[AI/01_Courses/Understanding_Deep_Learning/02_Generalization_And_Modern_Architectures/03_Transformers_And_Self_Attention|UDL: transformers and self-attention]]

## 1. Images, convolutions, and CNN backbones

An image is a grid of numbers, usually shaped `(channels, height, width)` or `(height, width, channels)`. A convolution slides a small learnable kernel across the spatial grid, multiplying and summing a local patch at every position. Unlike a fully connected layer that mixes every pixel with every other pixel, a convolution reuses the same kernel everywhere, so it learns local patterns with far fewer parameters and preserves spatial layout [2].

The forward size formula is:

$$H_{\text{out}} = \left\lfloor \frac{H_{\text{in}} + 2p - k}{s} \right\rfloor + 1 \tag{1}$$

- $H_{\text{in}}$ — input height (width uses the same formula with $W_{\text{in}}$);
- $p$ — padding added to each border;
- $k$ — kernel size;
- $s$ — stride;
- $H_{\text{out}}$ — output feature-map height.

Padding preserves border size, stride downsamples, and kernel size controls the local receptive field. Stacking convolutions grows the receptive field without needing a huge kernel.

`phases/04-computer-vision/02-convolutions-from-scratch/code/main.py` implements the mechanics directly: `pad2d`, `output_size(h_in, k, p, s)`, `conv2d_naive`, `im2col`, `conv2d_im2col`, `receptive_field(layers)`, and `apply_kernel`. The naive version loops over output channels, rows, and columns and sums `patch * w[oc]`. The `im2col` version flattens every receptive patch into a matrix column so the convolution becomes a single matrix multiply `w_flat @ cols`, which is how real libraries map convolution onto BLAS. `test_against_naive` checks that both paths agree within floating-point tolerance, and `KERNELS` includes identity, blur, sharpen, Sobel X, and Sobel Y.

The backbone lessons build the same pattern on top of PyTorch modules. `phases/04-computer-vision/03-cnns-lenet-to-resnet/code/main.py` defines `LeNet5`, `VGGBlock`, `MiniVGG`, `BasicBlock`, and `TinyResNet`, with a `summary` helper and `per_group_params`. `BasicBlock` is the residual idea [3]: the block computes a residual and adds the input back through a skip connection, so gradients have a short path through deep stacks. Older plain stacks such as `MiniVGG` must learn the identity mapping from scratch, which gets harder as depth grows.

### Convolution data flow from scratch

```mermaid
flowchart LR
    IMG["Input tensor (C, H, W)"] --> PAD["pad2d (border padding)"]
    PAD --> PATCH["Slide kernel (K, K) with stride"]
    PATCH --> IM2COL["im2col (patches to columns)"]
    IM2COL --> MATMUL["w_flat @ cols (matrix multiply)"]
    MATMUL --> OUT["Output feature map (C_out, H_out, W_out)"]
    OUT --> RF["receptive_field grows with depth"]
```

*Figure 2: The from-scratch convolution pipeline in `02-convolutions-from-scratch/code/main.py`: padding, kernel sliding, `im2col` rearrangement, BLAS-friendly matrix multiplication, and receptive-field growth with depth [2].*

**Bad:** use a fully connected layer on a 224x224 RGB image first and treat every pixel position as independent; the parameter count explodes and translation invariance is lost.

**Good:** use stacked local convolutions, pooling or strided sampling, and skip connections, so spatial structure survives and depth remains trainable.

> [!question]- Think first: Why does `im2col` plus a matrix multiply produce the same result as the nested loops in `conv2d_naive`?
> **Solution:** `im2col` copies each local receptive patch into a column, and multiplying the flattened kernel matrix by those columns computes the same dot product for every output position. It is an exact rearrangement of the same sums, not an approximation.

## 2. Detection, segmentation, and 3D vision

Image classification answers "what is in this image", but detection must answer "what and where" with boxes, segmentation must answer "which pixels", and 3D methods must answer "what shape and from which viewpoint".

Detection models predict a dense grid of box parameters, an objectness score, and class logits. `phases/04-computer-vision/06-object-detection-yolo/code/main.py` defines `sigmoid`, `box_iou`, `nms`, `encode`, `decode`, `YOLOHead`, `assign_targets`, `yolo_loss`, and `postprocess`. Boxes are encoded relative to a grid cell and anchor shape; `decode` and `postprocess` undo that encoding, threshold on objectness times class probability, and apply non-maximum suppression with `nms` to remove overlapping duplicates. `yolo_loss` sums a coordinate regression term over positive cells with separate positive and negative objectness BCE terms plus classification loss, weighted by `lambda_coord`, `lambda_obj`, `lambda_noobj`, and `lambda_cls`. The negative-objectness weight matters because most grid cells contain background, so unweighted background loss would dominate.

Semantic segmentation assigns a class to every pixel. `phases/04-computer-vision/07-semantic-segmentation-unet/code/main.py` implements `DoubleConv`, `Down`, `Up`, and `UNet`, with an encoder path of downsampling blocks and a decoder path of upsampling blocks. Each `Up` concatenates the upsampled features with the matching encoder skip feature, recovering fine spatial detail lost during downsampling. `dice_loss` measures overlap, `combined_loss` adds cross-entropy plus dice, and `iou_per_class` evaluates intersection over union per class.

Instance segmentation distinguishes individual objects. `phases/04-computer-vision/08-instance-segmentation-mask-rcnn/code/main.py` implements `roi_align_single(feature, box, output_size=7, spatial_scale=1/16.0)` and helpers `compare_with_torchvision_roi_align`, `load_pretrained_maskrcnn`, `build_custom_maskrcnn`, and `freeze_backbone`. ROI align samples the feature map at box coordinates with bilinear interpolation so boxes of different sizes produce fixed-size features without quantization error.

Video and 3D extend the same ideas. `phases/04-computer-vision/28-world-models-video-diffusion/code/main.py` defines `VideoPatch3D`, `DividedAttentionBlock`, `TinyVideoDiT`, and `count_tokens(T, H, W, p_t, p_h, p_w)`. The block separates spatial attention within a frame from temporal attention across frames, which keeps attention cost manageable as frame count grows. `phases/04-computer-vision/22-3d-gaussian-splatting/code/main.py` represents a scene as learnable 2D or 3D Gaussians: `Splats2D` holds parameters for means, log scale, rotation, color logits, opacity logits, and depth; `covs` builds each covariance from `R @ S @ R^T`; `rasterise_2d` composites splats by depth; and `sh_degree_3_basis` plus `eval_sh_degree_3` evaluate spherical harmonics for view-dependent color.

| Task | Output | Representative repo file | Key loss or metric |
| --- | --- | --- | --- |
| Classification | One label per image | `phases/04-computer-vision/03-cnns-lenet-to-resnet/code/main.py` | Cross-entropy |
| Detection | Boxes, classes, scores | `phases/04-computer-vision/06-object-detection-yolo/code/main.py` | `yolo_loss`, IoU, NMS |
| Semantic segmentation | One label per pixel | `phases/04-computer-vision/07-semantic-segmentation-unet/code/main.py` | `combined_loss`, `iou_per_class` |
| Instance segmentation | Mask per object | `phases/04-computer-vision/08-instance-segmentation-mask-rcnn/code/main.py` | Mask loss plus box and class loss |
| 3D scene | Gaussians or depth | `phases/04-computer-vision/22-3d-gaussian-splatting/code/main.py` | Rasterization reconstruction error |

*Table 1: Comparative map of vision tasks, their output granularity, representative Phase 04 files, and the key loss or metric used to evaluate each.*

**Bad:** compare raw box coordinates from `decode` without clamping the exponential width and height terms; a wild prediction sends `exp()` to infinity.

**Good:** clamp the encoded terms before `exp()`, apply `nms`, and report per-class metrics alongside aggregate metrics.

> [!warning] Technical rigor note — aggregate mAP hides rare-object failures
> A detector that looks good on average mAP can still fail badly on small or rare objects because the grid-cell assignment and objectness balance favor large, frequent objects. Always inspect per-class and per-scale results, not only a single summary number. The same caution applies to segmentation, where mean IoU can mask a collapsed minority class, and to 3D rasterization, where depth sorting and view-dependent color need separate checks.

## 3. Vision transformers, CLIP, OCR, and open-vocabulary segmentation

A Vision Transformer turns an image into a sequence of patch tokens [4]. `phases/04-computer-vision/14-vision-transformers/code/main.py` defines `PatchEmbedding(in_channels=3, patch_size=16, dim=192, image_size=64)`, `Block(dim, num_heads, mlp_ratio=4, dropout=0.0)`, and `ViT(...)`. `PatchEmbedding` uses a convolution with `kernel_size=patch_size` and `stride=patch_size` to split the image into non-overlapping patches, then flattens and transposes them into tokens. `ViT.forward` prepends a learnable `cls_token`, adds the learned `pos_embed`, runs the transformer blocks, and classifies from the normalized class token. The trade-off is explicit: ViT discards the strong local prior of convolution and needs more data or pretraining to compete, but at scale it captures long-range dependencies cleanly.

Contrastive language-image pretraining aligns two towers in a shared embedding space [5]. `phases/04-computer-vision/18-open-vocab-clip/code/main.py` defines `TwoTower`, `clip_loss`, and `zero_shot_classify`. `TwoTower` projects image features and text features into a shared space and L2-normalizes them, with a learnable `logit_scale`. `clip_loss(i, t, logit_scale)` computes scaled similarity `logit_scale * i @ t.T` and applies symmetric cross-entropy with the diagonal as the positive pair, so matching image-text pairs are pulled together and all off-diagonal pairs are pushed apart. `zero_shot_classify` encodes class-name text and selects the most similar class embedding; no classifier head needs retraining for new labels.

OCR combines convolutional feature extraction with sequence decoding. `phases/04-computer-vision/19-ocr-document-understanding/code/main.py` defines `ctc_loss`, `greedy_ctc_decode`, and `TinyCRNN`. `TinyCRNN` runs a CNN stack, collapses the height dimension, feeds a bidirectional LSTM, and outputs per-timestep log probabilities. `greedy_ctc_decode` takes the argmax per timestep, collapses repeated symbols, and removes the blank token, so a single character repeated across consecutive frames is not duplicated in the output.

Open-vocabulary segmentation lets a user name arbitrary concepts. `phases/04-computer-vision/24-sam3-open-vocab-segmentation/code/main.py` defines `ConceptDetection`, `split_concepts`, `rle_encode`, `rle_decode`, `OpenVocabSeg`, `StubOpenVocabSeg`, and `run_multi_concept`. `split_concepts` breaks a user utterance on separators such as `" and "`, `" or "`, `"&"`, and `";"`, then `run_multi_concept` calls `detect` for each concept and merges detections. Masks serialize compactly as run-length encoding with `rle_encode` and `rle_decode`. The stub exists so the surrounding pipeline, deduplication, and serialization can be tested without loading a large model.

World models predict future video frames from context. In `phases/04-computer-vision/28-world-models-video-diffusion/code/main.py`, `TinyVideoDiT` uses `VideoPatch3D` to tokenize a video patch grid and `DividedAttentionBlock` to alternate spatial and temporal attention, then predicts output patch parameters. `count_tokens` makes the cost visible: a 5-second 360p clip at 150 frames and 480x360 with 2x8x8 patches becomes a large token sequence before attention even runs.

**Bad:** fine-tune a ViT from random initialization on a tiny dataset and expect it to beat a ResNet trained with augmentation.

**Good:** start from a pretrained backbone or use a smaller convolutional model when data is limited; for open-vocabulary tasks, align image and text embeddings with a contrastive objective such as `clip_loss`.

> [!question]- Think first: Why does CLIP's `clip_loss` average cross-entropy over rows and columns instead of using only image-to-text targets?
> **Solution:** Each image should match its own text, and each text should match its own image. Using both directions makes every off-diagonal pair a negative in both towers and produces a more balanced contrastive signal.

## 4. Audio fundamentals and Mel features

Sound is a time series of pressure samples. A pure tone at frequency `f` sampled at rate `sr` is `amp * sin(2 * pi * f * i / sr)`. Lower sample rates reduce storage but break Nyquist: if a signal contains frequencies above `sr / 2`, sampling folds them down into lower false frequencies, which is aliasing.

`phases/06-speech-and-audio/01-audio-fundamentals/code/main.py` demonstrates the fundamentals with only the standard library: `sine`, `mix`, `write_wav`, `read_wav`, `dft`, `magnitudes`, `peak_freq`, and `downsample_naive`. The DFT computes complex frequency bins, `magnitudes` takes their amplitudes, and `peak_freq` finds the dominant bin. `downsample_naive` keeps every factor-th sample without filtering first, which is exactly how aliasing happens.

The Discrete Fourier Transform over a whole clip loses time information. The Short-Time Fourier Transform fixes that by framing the signal, applying a window, and computing the spectrum per frame. `phases/06-speech-and-audio/02-spectrograms-mel-features/code/main.py` defines `hann`, `frame_signal`, `stft_magnitude`, `hz_to_mel`, `mel_to_hz`, `mel_filterbank`, `apply_filterbank`, `log_transform`, and `dct_ii`. `stft_magnitude` frames the signal and multiplies each frame by the Hann window before computing magnitude; `mel_filterbank` spaces triangular filters evenly on the perceptual Mel scale, giving more resolution at low frequencies where human hearing is more sensitive. The pipeline is STFT, then Mel filterbank, then log, then optionally DCT to produce MFCCs.

### Audio pipeline from waveform to features

```mermaid
flowchart LR
    WAV["Waveform samples (sr)"] --> FRAME["Frame and Hann window"]
    FRAME --> STFT["STFT magnitude per frame"]
    STFT --> MEL["Mel filterbank (perceptual spacing)"]
    MEL --> LOG["Log compression"]
    LOG --> FEAT["Log-Mel spectrogram (time x mel bins)"]
    LOG --> MFCC["DCT-II (MFCC features)"]
    FEAT --> MODEL["Audio classifier or speech model"]
```

*Figure 3: The waveform-to-feature pipeline in `02-spectrograms-mel-features/code/main.py`, where each live signal segment is framed, windowed, transformed to the frequency domain, warped by Mel filters, and log-compressed [1].*

**Bad:** downsample by simple decimation to save compute; high-frequency content folds into low-frequency bins and corrupts the signal.

**Good:** apply an anti-aliasing low-pass filter before downsampling, then compute a framed STFT and a Mel filterbank.

> [!question]- Think first: Why does `mel_filterbank` use narrower filters at low frequencies and wider filters at high frequencies?
> **Solution:** Human pitch perception is roughly logarithmic: we distinguish small frequency differences much better at low frequencies than at high ones. Mel spacing allocates more bins where perception is more sensitive, instead of wasting resolution on high frequencies.

## 5. Speech recognition, TTS, codecs, and real-time voice

Automatic speech recognition maps audio frames to text. The connectionist temporal classification (CTC) objective handles the alignment problem between variable-length audio and variable-length text by introducing a blank symbol.

`phases/06-speech-and-audio/04-speech-recognition-asr/code/main.py` defines `ctc_greedy`, `ctc_beam(frame_probs, beam_width=8)`, `wer`, `one_hot_like`, `build_frame_probs`, and `corrupt`. `ctc_greedy` takes the most likely symbol per frame, collapses repeats, and drops blanks. `ctc_beam` keeps multiple hypotheses with log-probability accumulation and a beam width, which can recover paths that greedy decoding loses when a frame is noisy. `wer` computes word error rate via edit distance over reference and hypothesis tokens.

Whisper is an encoder-decoder sequence model over log-Mel frames. `phases/06-speech-and-audio/05-whisper-architecture-finetuning/code/main.py` provides practical helpers that make its architecture concrete: `build_prompt(language, task="transcribe", timestamps=False)` assembles special-token prompts, `chunk_schedule(total_seconds, chunk_s=30.0, stride_s=5.0)` explains why long audio is cut into 30-second windows with overlap, `encoder_frames(seconds, sr=16000, hop=160)` computes frame counts, `transformer_params(...)` estimates encoder, decoder, and embedding parameter counts, and `lora_params(...)` estimates low-rank adapter cost for fine-tuning.

Text-to-speech runs the reverse direction. `phases/06-speech-and-audio/07-text-to-speech/code/main.py` defines `phonemize`, `duration`, and `mel_schedule`. Text is converted to phonemes, a duration model predicts how long each phone lasts, and `mel_schedule` expands those durations into a frame-level target schedule for a neural vocoder or acoustic model.

Neural audio codecs compress continuous audio into discrete tokens that a language model can predict. `phases/06-speech-and-audio/13-neural-audio-codecs/code/main.py` implements residual vector quantization with `learn_codebook`, `quantize_with_codebook`, `rvq_encode`, `rvq_decode`, and `mse`. `rvq_encode` learns a codebook for the signal, quantizes it, computes residuals, and repeats for several codebooks; later codebooks refine what earlier ones missed. `rvq_decode` sums the selected codebook vectors back together. Discrete tokens from this process are what make speech-language models and streaming speech-to-speech systems possible.

Real-time voice assistants cannot wait for a full transcript. They need voice activity detection and turn taking. `phases/06-speech-and-audio/14-voice-activity-detection-turn-taking/code/main.py` defines `synth_chunk`, `energy_vad`, `fake_silero_vad`, and `class TurnDetector`. `energy_vad` compares RMS level in dBFS against a threshold; `fake_silero_vad` adds a transient-shape check so a brief loud cough does not trigger speech. `TurnDetector` separates `speaking` from `idle` states using `min_speech_ms` and a `silence_hangover_ms` so short pauses inside a sentence do not end the turn.

Streaming speech-to-speech models such as Moshi and Hibiki predict audio tokens and text in parallel. `phases/06-speech-and-audio/15-streaming-speech-to-speech-moshi-hibiki/code/main.py` outlines the stepped loop with `fake_mimi_encode`, `fake_mimi_decode`, `depth_transformer`, `inner_monologue_next_token`, and `simulate_user_speech`. The depth transformer predicts the residual codebook tokens for one time step, while the inner monologue produces text tokens alongside the audio stream.

Audio anti-spoofing and watermarking guard against synthetic or cloned speech. `phases/06-speech-and-audio/16-anti-spoofing-audio-watermarking/code/main.py` implements a toy detector and payload watermark with `synth_real_speech`, `synth_fake_speech`, `magnitude_spectrum`, `toy_detector_score`, `toy_watermark_embed`, and `toy_watermark_detect`. The detector inspects spectral-band energy proportions, which can separate synthetic from real speech in a toy setting, while the watermark embedder perturbs selected samples to carry payload bits and the detector recovers bits by comparing against a reference.

| Component | Input | Output | Repo lesson |
| --- | --- | --- | --- |
| CTC ASR | Frame probabilities | Text sequence | `phases/06-speech-and-audio/04-speech-recognition-asr/code/main.py` |
| Whisper prompting and chunking | Audio duration and task | 30-second windows, prompt tokens | `phases/06-speech-and-audio/05-whisper-architecture-finetuning/code/main.py` |
| TTS | Text | Phoneme and frame schedule | `phases/06-speech-and-audio/07-text-to-speech/code/main.py` |
| RVQ codec | Waveform or feature vector | Discrete codebook indices | `phases/06-speech-and-audio/13-neural-audio-codecs/code/main.py` |
| VAD and turn detection | 20 ms chunks | Speech start and end events | `phases/06-speech-and-audio/14-voice-activity-detection-turn-taking/code/main.py` |
| Anti-spoofing and watermarking | Audio and payload bits | Score and recovered bits | `phases/06-speech-and-audio/16-anti-spoofing-audio-watermarking/code/main.py` |

*Table 2: Comparative summary of the speech and audio system components implemented in Phase 06, with each component's input, output, and source lesson.*

**Bad:** feed a 10-minute recording into a Whisper-style encoder as one pass without chunking; positional context overflows and memory grows with input length.

**Good:** chunk long audio with overlap using a schedule like `chunk_schedule`, deduplicate boundary text, and keep a streaming VAD and turn detector in front of the recognizer.

> [!tip] Expert corner
> In CTC decoding, the blank symbol is not noise. It separates repeated characters: without blanks, the two adjacent `l` labels in "hello" would collapse into one. `ctc_greedy` handles this by appending a symbol only when it differs from the previous frame and is not blank.

The same compression principle applies to deeper audio pipelines: once audio is tokenized, the rest of the system can use discrete sequence models instead of raw waveforms.

> [!question]- Think first: Why does residual vector quantization use multiple codebooks instead of one large codebook?
> **Solution:** A single fine-grained codebook needs a huge number of entries to capture small residual differences. Successive codebooks each quantize the residual of the previous one, so a small codebook per stage achieves fine reconstruction while keeping each stage's search space small.

## 6. Repo runbook: run and modify the vision and audio labs

The first demos in each phase are dependency-light and run from the repository root. The later lessons use NumPy or PyTorch; install those before running the full sequence.

```bash
# Vision foundations
python3 phases/04-computer-vision/02-convolutions-from-scratch/code/main.py
python3 phases/04-computer-vision/03-cnns-lenet-to-resnet/code/main.py
python3 phases/04-computer-vision/06-object-detection-yolo/code/main.py
python3 phases/04-computer-vision/07-semantic-segmentation-unet/code/main.py
python3 phases/04-computer-vision/08-instance-segmentation-mask-rcnn/code/main.py

# Transformers, CLIP, OCR, 3D, open-vocabulary segmentation, world models
python3 phases/04-computer-vision/14-vision-transformers/code/main.py
python3 phases/04-computer-vision/18-open-vocab-clip/code/main.py
python3 phases/04-computer-vision/19-ocr-document-understanding/code/main.py
python3 phases/04-computer-vision/22-3d-gaussian-splatting/code/main.py
python3 phases/04-computer-vision/24-sam3-open-vocab-segmentation/code/main.py
python3 phases/04-computer-vision/28-world-models-video-diffusion/code/main.py

# Audio and speech
python3 phases/06-speech-and-audio/01-audio-fundamentals/code/main.py
python3 phases/06-speech-and-audio/02-spectrograms-mel-features/code/main.py
python3 phases/06-speech-and-audio/04-speech-recognition-asr/code/main.py
python3 phases/06-speech-and-audio/05-whisper-architecture-finetuning/code/main.py
python3 phases/06-speech-and-audio/07-text-to-speech/code/main.py
python3 phases/06-speech-and-audio/13-neural-audio-codecs/code/main.py
python3 phases/06-speech-and-audio/14-voice-activity-detection-turn-taking/code/main.py
python3 phases/06-speech-and-audio/15-streaming-speech-to-speech-moshi-hibiki/code/main.py
python3 phases/06-speech-and-audio/16-anti-spoofing-audio-watermarking/code/main.py
```

To modify an experiment safely, change a single coefficient or constant and predict the output before running. In `02-convolutions-from-scratch/code/main.py`, change `(k, p, s)` tuples in the output-size cheatsheet and verify `output_size` against the formula. In `06-object-detection-yolo/code/main.py`, lower `conf_threshold` in `postprocess` and inspect how many boxes survive `nms`. In `02-spectrograms-mel-features/code/main.py`, change `n_mels` in `mel_filterbank` and compare the resolution trade-off. In `13-neural-audio-codecs/code/main.py`, raise `n_codebooks` in `rvq_encode` and watch reconstruction `mse` fall.

| If you want to understand... | Read this file | Why it helps |
| --- | --- | --- |
| How convolution maps to matrix math | `phases/04-computer-vision/02-convolutions-from-scratch/code/main.py` | `conv2d_naive` and `conv2d_im2col` are checked for equivalence |
| Why residuals help depth | `phases/04-computer-vision/03-cnns-lenet-to-resnet/code/main.py` | `BasicBlock` and `TinyResNet` are small and runnable |
| How boxes become final detections | `phases/04-computer-vision/06-object-detection-yolo/code/main.py` | `encode`, `decode`, `yolo_loss`, `postprocess`, `nms` |
| How vision becomes a token sequence | `phases/04-computer-vision/14-vision-transformers/code/main.py` | `PatchEmbedding`, `Block`, `ViT` |
| How sound becomes features | `phases/06-speech-and-audio/02-spectrograms-mel-features/code/main.py` | `stft_magnitude`, `mel_filterbank`, `log_transform` |
| How ASR alignment works | `phases/06-speech-and-audio/04-speech-recognition-asr/code/main.py` | `ctc_greedy`, `ctc_beam`, `wer` |
| How discrete audio tokens work | `phases/06-speech-and-audio/13-neural-audio-codecs/code/main.py` | `rvq_encode`, `rvq_decode` |

*Table 3: Guided reading map for the Phase 04 and Phase 06 lessons, pairing each concept with the file and symbols that implement it.*

## Build and experiment task

Goal: measure how a convolution and a Mel filterbank each reshape information, using the repo's own functions.

1. Run `python3 phases/04-computer-vision/02-convolutions-from-scratch/code/main.py` and record the `conv equivalence` error and the `output_size` cheatsheet.
2. In a temporary script, import or copy `conv2d_naive`, `pad2d`, `output_size`, and `KERNELS` from `phases/04-computer-vision/02-convolutions-from-scratch/code/main.py`. Apply `sobel_x` and `sobel_y` to `synthetic_step_image` and check that one responds on vertical edges and the other on horizontal edges.
3. Change `padding` from 1 to 0 and `stride` from 1 to 2. Verify the output shape matches `output_size` and inspect how the edge response changes.
4. Run `python3 phases/06-speech-and-audio/02-spectrograms-mel-features/code/main.py` and record the Mel spectrogram shape and pitch results.
5. In a temporary script, change `n_mels` from the default to 16 and then to 64 using `mel_filterbank`. Compare the number of output bins and how energy is grouped, and explain which setting preserves low-frequency detail.
6. Finally, run `python3 phases/06-speech-and-audio/04-speech-recognition-asr/code/main.py` and compare `ctc_greedy` and `ctc_beam` outputs on the corrupted inputs; note where beam search recovers a character that greedy decoding loses.

**Verification criteria:** convolution shapes match the size formula for every padding and stride combination you try, Sobel X and Y respond to orthogonal edges, Mel bin counts match `n_mels`, and you can explain at least one case where beam CTC disagrees with greedy CTC.

## Key takeaways

- Convolution replaces full connectivity with local weight sharing; padding, stride, and kernel size control spatial size, and im2col turns convolution into a matrix multiply.
- Residual skip connections make deep convolutional stacks trainable by giving gradients a direct path.
- Detection adds box regression, objectness, and non-maximum suppression; segmentation adds per-pixel prediction; UNet skips recover spatial detail.
- Vision transformers patchify images into tokens and rely on large-scale pretraining because they drop the convolutional locality prior.
- CLIP aligns image and text embeddings with symmetric contrastive loss, enabling zero-shot classification by similarity.
- Audio pipelines convert waveforms through framing, STFT, Mel filterbanks, and log compression; aliasing is prevented by filtering before downsampling.
- CTC solves speech-to-text alignment with a blank symbol; RVQ turns audio into discrete tokens; VAD and turn detection make streaming voice interaction possible.
- Always validate at the right granularity: per-class IoU and per-scale detection metrics for vision, WER and per-utterance errors for speech.

## Chapter exam

Pass bar: score at least 6 of 8 before moving on, and mark any misses against [[AI/01_Courses/AI_From_Scratch/00_Study_Plan|00_Study_Plan]]. Answer each question before opening the solution.

### Question 1

In `phases/04-computer-vision/02-convolutions-from-scratch/code/main.py`, what does `conv2d_im2col` compute and why do real libraries prefer it over `conv2d_naive`?

> [!success]- Show solution
> **Answer:** `im2col` extracts every receptive patch into a column of a matrix, then `conv2d_im2col` computes `w_flat @ cols` and reshapes to `(c_out, h_out, w_out)`. It is mathematically identical to `conv2d_naive`, verified by `test_against_naive`, but it expresses the loop as a dense matrix multiply that accelerators and BLAS libraries optimize heavily.
>
> **Why:** The cost is extra memory for the column matrix; the gain is hardware-efficient compute.

### Question 2

Why does `UNet` in `phases/04-computer-vision/07-semantic-segmentation-unet/code/main.py` concatenate encoder features in each `Up` block?

> [!success]- Show solution
> **Answer:** Downsampling loses spatial detail and precise boundaries. The skip concatenation passes high-resolution encoder features to the decoder, so it can combine global context from the bottleneck with local edge information.
>
> **Why:** Segmentation is a dense prediction task where pixel alignment matters; the skips are what restore localization accuracy.

### Question 3

YOLO training uses a negative-objectness loss term with a separate weight `lambda_noobj`. Why is that term necessary?

> [!success]- Show solution
> **Answer:** Most grid cells contain no object, so positive objectness cells are rare. Without a weighted negative term, the loss would ignore the majority background cells or let them dominate; `loss_obj_neg` with `lambda_noobj` teaches the model to suppress background cells while `loss_obj_pos` trains true object cells.
>
> **Why:** Class imbalance in dense prediction requires explicit loss weighting to keep gradients representative.

### Question 4

Why does `ViT` in `phases/04-computer-vision/14-vision-transformers/code/main.py` prepend a `cls_token` and add `pos_embed` before the transformer blocks?

> [!success]- Show solution
> **Answer:** Without positional information, self-attention is permutation-invariant and cannot tell patches apart spatially. `pos_embed` injects location. The learnable `cls_token` provides a single global token whose final state is used for classification, aggregating information from all patches.
>
> **Why:** Attention has no built-in notion of order or adjacency; position must be added explicitly.

### Question 5

How does `zero_shot_classify` in `phases/04-computer-vision/18-open-vocab-clip/code/main.py` classify an image into a class it was never explicitly trained as a classifier head?

> [!success]- Show solution
> **Answer:** It encodes the image and the text of each class name into the same normalized embedding space and picks the class with the highest dot-product similarity (`sim.argmax(dim=-1)`). Training taught the two towers to place matching image-text pairs close together.
>
> **Why:** The classifier is implicit in the shared embedding space, so new labels work by encoding new text prompts.

### Question 6

Explain why `ctc_greedy` collapses consecutive identical symbols in `phases/06-speech-and-audio/04-speech-recognition-asr/code/main.py`.

> [!success]- Show solution
> **Answer:** The model emits a symbol on every frame, and the same character is often the argmax for several consecutive frames. Collapsing adjacent repeats makes a character that stays the argmax across several frames count once; genuinely repeated letters such as "ll" are separated by a blank symbol so they do not collapse.
>
> **Why:** CTC is alignment-free, so decoding must map a many-frames-to-few-symbols path back to a compact sequence.

### Question 7

Why does `rvq_encode` quantize the residual at each codebook instead of encoding the original signal independently in every codebook?

> [!success]- Show solution
> **Answer:** The first codebook captures the coarse signal. Each later codebook quantizes the error left over by the previous stages, so the sum of codewords reconstructs the signal with increasing precision. Independent encoding would duplicate coarse information.
>
> **Why:** Residual quantization trades a single huge codebook for several small ones and improves reconstruction for the same per-stage search cost.

### Question 8

In `phases/06-speech-and-audio/01-audio-fundamentals/code/main.py`, why does `downsample_naive` produce an aliased result, and what must happen before decimation?

> [!success]- Show solution
> **Answer:** Keeping every factor-th sample lowers the sample rate below twice the highest signal frequency, so high-frequency components fold into lower false frequencies. You must apply a low-pass anti-aliasing filter with cutoff below the new Nyquist frequency before discarding samples.
>
> **Why:** The sampling theorem requires the signal bandwidth to stay below half the sample rate; filtering enforces that condition.

## References

[1] Prince, S. J. D. (2023/2026). *Understanding Deep Learning.* MIT Press, ISBN 978-0-262-04864-4. — Textbook companion for convolution, residual networks, vision transformers, and the representation learning behind the vision lessons.

[2] LeCun, Y., Bottou, L., Bengio, Y., & Haffner, P. (1998). *Gradient-Based Learning Applied to Document Recognition.* Proceedings of the IEEE, 86(11), 2278–2324. — Foundational CNN paper behind LeNet and the local weight-sharing argument in `03-cnns-lenet-to-resnet`.

[3] He, K., Zhang, X., Ren, S., & Sun, J. (2015). *Deep Residual Learning for Image Recognition.* arXiv:1512.03385. https://arxiv.org/abs/1512.03385 — Introduces residual skip connections implemented in `BasicBlock` and `TinyResNet`.

[4] Dosovitskiy, A., Beyer, L., Kolesnikov, A., et al. (2020). *An Image is Worth 16x16 Words: Transformers for Image Recognition at Scale.* arXiv:2010.11929. https://arxiv.org/abs/2010.11929 — Introduces the Vision Transformer patch-token architecture built in `14-vision-transformers`.

[5] Radford, A., Kim, J. W., Hallacy, C., et al. (2021). *Learning Transferable Visual Models From Natural Language Supervision.* arXiv:2103.00020. https://arxiv.org/abs/2103.00020 — Introduces CLIP contrastive image-text pretraining and zero-shot classification implemented in `18-open-vocab-clip`.

[6] Krizhevsky, A., Sutskever, I., & Hinton, G. E. (2012). *ImageNet Classification with Deep Convolutional Neural Networks.* NeurIPS 2012. — Landmark demonstration that deep convolutional networks scale with data and compute, motivating the backbone progression.

[7] Shannon, C. E. (1948). *A Mathematical Theory of Communication.* Bell System Technical Journal, 27(3), 379–423. DOI: 10.1002/j.1538-7305.1948.tb01338.x. — Information-theoretic foundation for sampling, coding, and the compression view of neural audio codecs.

---

**Next chapter:** [[AI/01_Courses/AI_From_Scratch/02_Neural_Networks_And_Modalities/03_NLP_Tokenization_And_PreTransformer_Models|03 — NLP, tokenization, and pre-transformer models]] turns the same representational lens to text, tokens, embeddings, and retrieval.
