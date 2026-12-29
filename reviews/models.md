# 🧬 Open models reviews · Best of Open-Source AI

Repositories of open-weight models with the code to run them: LLMs, vision, speech and embedding models. Back to the [leaderboard](../README.md#-open-models).

<sub>🌐 Also on the web: [Open models on archestack.com](https://archestack.com/best-of-ai/models/), each project on its own page.</sub>

<a name="ruview"></a>
### 🥇 [ruview](https://github.com/ruvnet/ruview) <sub>score [93](../README.md#-how-we-rank "Score 93/100. Adoption: widely used (100) · Freshness: active (100) · Maintenance: healthy (83) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 111k · MIT · Dec 2026</sub>

**WiFi CSI sensing on ESP32 for presence, breathing, heart rate and pose.**

RuView reads Channel State Information from ESP32-S3/C6 nodes and derives presence, person count, breathing (6–30 BPM), heart rate (40–120 BPM), falls and 17-keypoint pose without cameras. It is written in Rust, with pretrained models on Hugging Face, Home Assistant, Matter and HomeKit integration, and an npm MCP toolkit for AI-guided setup. Several accuracy figures are self-reported, and the README says the on-device pose model is a first cut.

- **+** Runs on roughly $9 ESP32 nodes; the pretrained encoder fits in 8 KB at 4-bit
- **+** Publishes 21 Home Assistant MQTT entities per node, plus Matter and Apple Home bridges
- **+** Pretrained weights on Hugging Face, plus a phase-variance presence fallback needing no model
- **+** README retracts an earlier accuracy claim and flags unvalidated vitals and synthetic RF accuracy
- **−** Live sensing needs ESP32-S3/C6 CSI firmware; the Docker image runs simulated data
- **−** Committed on-device pose model scores PCK@20 of 3.0% and its runtime path is a stub
- **−** Through-wall range is about 5 m and signal-dependent
- **−** Very large README and feature surface; hard to tell which parts are production-ready

<sub>GPU optional · Docker + Compose · Needs ESP32-S3 or ESP32-C6 boards, Cognitum Seed (optional), Home Assistant / MQTT (optional) · Models: safetensors, RVF, Candle · port 3000 · [Repo](https://github.com/ruvnet/ruview) · [📖 Docs ↗](https://github.com/ruvnet/RuView/blob/main/docs/user-guide.md) · [🌐 Site ↗](https://cognitum.one/seed) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/ruview/)</sub>

<a name="laya"></a>
### 🥈 [laya](https://github.com/nandhakishorm/laya) <sub>score [89](../README.md#-how-we-rank "Score 89/100. Adoption: widely used (96) · Freshness: active (100) · Maintenance: healthy (92) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 37k · Apache-2.0 · Dec 2026</sub>

**Single-pass multilingual classifier returning typed decisions with calibrated odds.**

Laya answers structured questions (choice, score, yes/no) about text in one non-autoregressive forward pass, using ModernBERT-based checkpoints of about 150M to 421M parameters, or a 0.8B reader via the vegaml option. Each answer carries probabilities, a conformal prediction set, an abstain flag and an auto/review route. It can fit small heads and calibrate on your own labels (35 rows minimum in the example) without changing the base model.

- **+** Answers carry conformal prediction sets, abstain and out-of-distribution flags, and a route field
- **+** Reports 33 ms per decision on a T4 with the English checkpoint
- **+** Covers 100+ languages; vegaml mode takes images, audio, video and 73,728-token documents
- **+** Fits heads on your labels in seconds without gradient updates to the reader
- **−** Returns typed decisions only; it does not generate free text
- **−** In the 40-row fit example, all 20 held-out rows routed to review
- **−** Long-document accuracy on laya-multilingual varies beyond about 4,000 tokens
- **−** Base English checkpoint scored 0.362 on typed-decisions; fine-tuning needed for domain accuracy

<sub>GPU optional · Docker + Compose · Needs PyTorch, Hugging Face Hub, ffmpeg (video input) · Models: laya (English), laya-multilingual, laya-typed-decisions, vega-U 0.8B, Qwen3.5-4B reader · [Repo](https://github.com/nandhakishorm/laya) · [▶️ Demo ↗](https://huggingface.co/spaces/convaiinnovations/laya-demo) · [📖 Docs ↗](https://nandhakishorm.github.io/laya/) · [🌐 Site ↗](https://huggingface.co/convaiinnovations/laya) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/laya/)</sub>

<a name="rf-detr"></a>
### 🥉 [rf-detr](https://github.com/roboflow/rf-detr) <sub>score [87](../README.md#-how-we-rank "Score 87/100. Adoption: popular (80) · Freshness: active (100) · Maintenance: healthy (87) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 10k · Apache-2.0 · Dec 2026</sub>

**Real-time transformer models for object detection, segmentation and keypoints.**

RF-DETR is a Python package (`pip install rfdetr`, Python 3.10+) from Roboflow that provides pretrained DINOv2-based transformer models for object detection, instance segmentation and keypoint detection (preview). Models come in sizes from Nano to 2XLarge, run through one API via classes like `RFDETRMedium`, and can be fine-tuned on custom datasets. Some sizes (Atto, Femto, Pico, XL, 2XL) are under the PML 1.0 license rather than Apache 2.0.

- **+** Detection, segmentation and keypoints share one Python API across Nano to 2XLarge sizes
- **+** Apache 2.0 for the package and N/S/M/L detection and all segmentation models
- **+** README benchmarks on COCO and RF100-VL, with T4 TensorRT FP16 latency per size
- **+** Fine-tuning supported, with Colab notebook and Hugging Face Space provided
- **−** Atto, Femto, Pico, XL and 2XL detection models use PML 1.0, not Apache 2.0
- **−** Keypoint detection is labeled preview
- **−** Latency figures are T4 TensorRT only; CPU and edge numbers not given in the visible README
- **−** NAS for your own dataset requires the Roboflow platform

<sub>GPU optional · Needs PyTorch, supervision · Models: RF-DETR detection (Atto to 2XL), RF-DETR instance segmentation (Seg-N to Seg-2XL), RF-DETR keypoint (preview), DINOv2 backbone, COCO and custom datasets · [Repo](https://github.com/roboflow/rf-detr) · [▶️ Demo ↗](https://huggingface.co/spaces/SkalskiP/RF-DETR) · [🌐 Site ↗](https://blog.roboflow.com/rf-detr) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/rf-detr/)</sub>

<a name="open-clip"></a>
### #&#8288;4 [open_clip](https://github.com/mlfoundations/open_clip) <sub>score [85](../README.md#-how-we-rank "Score 85/100. Adoption: widely used (85) · Freshness: active (100) · Maintenance: healthy (98) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 14k · custom license · Dec 2026</sub>

**PyTorch library for training and running CLIP, CLAP and related contrastive models.**

OpenCLIP is an open implementation of OpenAI's CLIP in PyTorch, with pretrained image-text weights trained on LAION-2B, DataComp-1B and other datasets. Models load by name through create_model_and_transforms, and a training module supports webdataset input, FSDP2, torch.compile and SLURM. It also covers CLAP 2 audio-text models plus SigLIP, DFN and PE-Core checkpoints.

- **+** Large catalog of pretrained CLIP, SigLIP, DFN and PE-Core weights loadable by name
- **+** Training code tested up to 1024 A100s, with SLURM and webdataset support
- **+** Zero-shot results published for 38 datasets, plus an ImageNet accuracy table
- **+** Also covers audio-text (CLAP 2) and captioning models such as CoCa and MaMMUT
- **−** Requires PyTorch 2.6+; 4.x changes training scripts and defaults versus 3.x
- **−** Not a classification fine-tuning toolkit; README points to the separate WiSE-FT repo
- **−** Older checkpoints need -quickgelu model names or accuracy drops
- **−** Library only, with no server or UI; bulk embedding relies on clip-retrieval

<sub>GPU optional · Needs PyTorch 2.6+, torchvision, timm, transformers, webdataset · Models: CLIP, SigLIP, SigLIP2, DFN, PE-Core · [Repo](https://github.com/mlfoundations/open_clip) · [📖 Docs ↗](https://github.com/mlfoundations/open_clip/blob/main/docs/PRETRAINED.md) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/open-clip/)</sub>

<a name="speech"></a>
### #&#8288;5 [speech](https://github.com/nvidia-nemo/speech) <sub>score [83](../README.md#-how-we-rank "Score 83/100. Adoption: widely used (89) · Freshness: active (100) · Maintenance: fair (58) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 19k · Apache-2.0 · Dec 2026</sub>

**PyTorch toolkit for training and running ASR, TTS and speech LLM models.**

NVIDIA NeMo Speech is a Python/PyTorch library for building, fine-tuning and deploying speech recognition, text-to-speech and speech LLM models. It ships with pretrained open-weight checkpoints on Hugging Face, including Parakeet, Canary, Nemotron streaming ASR, MagpieTTS and Nemotron 3.5 Transcribe. The repo was split from the main NeMo project and now covers only audio and multimodal LLMs.

- **+** Covers ASR, TTS and speech LLMs in one codebase with pretrained checkpoints
- **+** Streaming ASR with controllable latency, 80ms to 1s in Nemotron-3.5-ASR-Streaming
- **+** Installs over an existing PyTorch 2.7+ build via pip without replacing it
- **+** Apache-2.0 licensed, with prebuilt NGC container and a locked uv environment
- **−** NVIDIA GPU with CUDA is required for training and recommended for inference
- **−** Requires Python 3.12 or newer
- **−** Library for researchers, not a ready-to-run speech server or desktop app
- **−** Tested stack is pinned to specific PyTorch and CUDA versions (2.11/12.9, 2.12/13.2)

<sub>GPU required · Docker · Needs PyTorch 2.7+, CUDA, Python 3.12+ · Models: Parakeet, Canary, Nemotron Speech Streaming, MagpieTTS, Nemotron 3.5 Transcribe · [Repo](https://github.com/nvidia-nemo/speech) · [▶️ Demo ↗](https://huggingface.co/spaces/nvidia/nemotron-transcribe) · [📖 Docs ↗](https://docs.nvidia.com/nemo/speech/nightly/) · [🌐 Site ↗](https://huggingface.co/collections/nvidia/nemotron-speech) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/speech/)</sub>

<a name="cosmos"></a>
### #&#8288;6 [cosmos](https://github.com/nvidia/cosmos) <sub>score [81](../README.md#-how-we-rank "Score 81/100. Adoption: widely used (84) · Freshness: active (97) · Maintenance: fair (61) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 13k · custom license · Dec 2026</sub>

**Open world foundation models and recipes for robotics and driving video generation.**

Landing repo for NVIDIA Cosmos 3, an omnimodal world model family with a Reasoner tower (text and vision to text) and a Generator tower (text, vision, audio, action to vision, audio, action). It ships three base sizes (Super 64B, Nano 16B, Edge 4B), post-trained example checkpoints for driving simulation and robot policies, and a cookbook of notebooks. Inference runs through Diffusers, Transformers, vLLM, SGLang, TensorRT-LLM or NIM.

- **+** Three sizes (64B, 16B, 4B); Edge targets Jetson AGX Orin and Thor
- **+** Example checkpoints for driving simulation, transfer and DROID robot policies
- **+** Many backends: Diffusers, vLLM, vLLM-Omni, SGLang, TensorRT-LLM, NIM
- **+** Companion projects for data curation, evaluation and post-training (SFT, LoRA, RL, distillation)
- **−** Listed tiers target high-end NVIDIA GPUs (RTX Pro 6000, H100 class, Jetson)
- **−** Quickstart needs gated access to the Cosmos-1.0-Guardrail repo on Hugging Face
- **−** Training code lives in the separate Cosmos Framework repo, not here
- **−** README warns of morphing objects and implausible dynamics in long or complex outputs

<sub>GPU required · Needs Hugging Face account and token, Cosmos-1.0-Guardrail access, PyTorch, Diffusers · Models: Cosmos3-Super 64B, Cosmos3-Nano 16B, Cosmos3-Edge 4B, FP8 checkpoints, Hugging Face checkpoints · [Repo](https://github.com/nvidia/cosmos) · [▶️ Demo ↗](https://build.nvidia.com/nvidia/cosmos3-nano-reasoner) · [📖 Docs ↗](https://github.com/NVIDIA/cosmos/blob/main/COOKBOOK.md) · [🌐 Site ↗](https://research.nvidia.com/labs/cosmos-lab/cosmos3/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/cosmos/)</sub>

<a name="timesfm"></a>
### #&#8288;7 [timesfm](https://github.com/google-research/timesfm) <sub>score [77](../README.md#-how-we-rank "Score 77/100. Adoption: widely used (96) · Freshness: active (100) · Maintenance: patchy (49) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 37k · Apache-2.0 · Dec 2026</sub>

**Pretrained time-series foundation model for zero-shot forecasting from Google Research.**

TimesFM is a pretrained decoder-only model for time-series forecasting, installed as a Python package with PyTorch or MLX (Apple silicon) backends. Version 3.0 forecasts univariate and multivariate series with past-only and past-and-future covariates, returning point forecasts plus nine quantiles (0.1 to 0.9). The code is Apache-2.0, but 3.0 weights carry a non-commercial license.

- **+** Zero-shot forecasting of univariate and multivariate series with past-only and future covariates
- **+** Returns point forecast plus 9 quantiles (0.1 to 0.9) per step
- **+** MLX backend runs 3.0 on Apple silicon without PyTorch, numerically matched to PyTorch
- **+** Includes LoRA fine-tuning example (HF Transformers + PEFT), unit tests and an agent SKILL.md
- **−** TimesFM 3.0 weights are non-commercial and non-production; commercial use only via Google Cloud services
- **−** Not an officially supported Google product
- **−** Forecasting only; contexts beyond 15,360 points are truncated to the most recent
- **−** README code imports differ between 3.0 examples and the PyPI 2.0.2 note, which is unclear

<sub>GPU optional · Needs PyTorch or MLX, Hugging Face checkpoints · Models: TimesFM 3.0 (PyTorch checkpoint), TimesFM 2.5 (200M params, 16k context), TimesFM 1.0 and 2.0 (v1 archive) · [Repo](https://github.com/google-research/timesfm) · [🌐 Site ↗](https://research.google/blog/timesfm-3-a-zero-shot-foundation-model-for-multivariate-forecasting/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/timesfm/)</sub>

<a name="kev"></a>
### #&#8288;8 [kev](https://github.com/jaredpalmer/kev) <sub>score [77](../README.md#-how-we-rank "Score 77/100. Adoption: widely used (81) · Freshness: active (100) · Maintenance: fair (67) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 11k · Apache-2.0 · Dec 2026</sub>

**Small decision models that answer yes/no, choice and score questions with probabilities.**

Kev is a family of four decision models (0.8B, 4B, 9B, 27B) built on Qwen bases. Each request carries a text plus yes/no, multiple-choice or rating questions, and the server returns calibrated probabilities. The API matches TypeSafe's System One, so the TypeSafe Python SDK works against a local server. Weights, training code, eval suites and a Modal deploy script are included.

- **+** API matches TypeSafe System One, so the existing Python SDK points at a local server
- **+** Returns per-question probabilities, with a fitted temperature shipped in each checkpoint
- **+** Fine-tune from a released checkpoint with --init_from; a Kev-4B run costs about $1 on an H100
- **+** Runs on CUDA, ROCm and Apple Silicon (MLX); accepts states up to 65,536 tokens
- **−** Not on PyPI; install from source with uv on Python 3.12 or 3.13
- **−** Kev-27B trails Jev on harder knowledge tasks (MMLU-Pro 0.675 vs 0.840)
- **−** Kev-0.8B scores 0.648 on new-source dev accuracy and automates few decisions
- **−** Validated context is only 8,192 tokens for 0.8B, 4B and 9B

<sub>GPU optional · Needs uv, Hugging Face Hub, Modal (optional, for deploy and fine-tune skill) · Models: Kev-0.8B, Kev-4B, Kev-9B, Kev-27B, Qwen3.5 base · port 8009 · [Repo](https://github.com/jaredpalmer/kev) · [▶️ Demo ↗](https://huggingface.co/spaces/jaredpalmer/kev) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/kev/)</sub>

<a name="gliner"></a>
### #&#8288;9 [gliner](https://github.com/urchade/gliner) <sub>score [77](../README.md#-how-we-rank "Score 77/100. Adoption: popular (62) · Freshness: active (100) · Maintenance: healthy (95) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.4k · Apache-2.0 · Dec 2026</sub>

**Small zero-shot named entity recognition models with training and serving code.**

GLiNER is a Python framework for training and running small transformer models that extract entities of any user-supplied label from text, without task-specific training. Variants cover bi-encoder label scaling, joint entity and relation extraction, streaming NER and PII detection. It runs on CPU, supports FP16/INT8 quantization, torch.compile and ONNX export, and includes a Ray Serve HTTP server.

- **+** Arbitrary entity labels at inference time, no labeled data needed
- **+** Runs on CPU; FP16, INT8, torch.compile and ONNX export available
- **+** Several architectures: uni-encoder, bi-encoder, relation extraction, decoder, streaming
- **+** Includes fine-tuning script and Ray Serve server with dynamic batching
- **−** Uni-encoder handles only about 50 entity types; more needs the bi-encoder
- **−** INT8 accuracy requires models trained with quantization-aware training
- **−** Classification, entity linking and schema extraction live in separate projects
- **−** Serving layer depends on Ray Serve, an extra install

<sub>GPU optional · Compose · Needs PyTorch, Ray Serve (optional, for serving) · Models: GLiNER uni-encoder, GLiNER bi-encoder, GLiNER RelEx, GLiNER Decoder, StreamingSpan · port 8000 · [Repo](https://github.com/urchade/gliner) · [▶️ Demo ↗](https://huggingface.co/spaces/urchade/gliner_mediumv2.1) · [📖 Docs ↗](https://urchade.github.io/GLiNER) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/gliner/)</sub>

<a name="yolov5"></a>
### #&#8288;10 [yolov5](https://github.com/ultralytics/yolov5) <sub>score [73](../README.md#-how-we-rank "Score 73/100. Adoption: widely used (98) · Freshness: recent (70) · Maintenance: fair (66) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 58k · AGPL-3.0 · Dec 2026</sub>

**PyTorch YOLOv5 object detection, segmentation and classification models with training code.**

YOLOv5 provides pretrained COCO checkpoints (n/s/m/l/x, plus 1280px P6 variants) and PyTorch scripts for detection, instance segmentation and classification. detect.py runs on webcams, files, folders, screen capture, YouTube and RTSP/RTMP/HTTP streams, train.py trains on custom data, and models can be exported to ONNX, TensorRT, CoreML and TFLite. The README points newer work to the separate ultralytics package.

- **+** Five model sizes, from 1.9M to 86.7M params, with published CPU and V100 latency
- **+** detect.py accepts webcam, video, screen, YouTube and RTSP/RTMP/HTTP sources
- **+** Export to ONNX, TensorRT, CoreML and TFLite, with a Jetson deployment guide
- **+** Training extras: AutoBatch, multi-GPU, hyperparameter evolution, frozen layers, ClearML and Comet logging
- **−** Last tagged release is v7.0 from 2022-11-22
- **−** AGPL-3.0 license; commercial use needs a paid Enterprise License
- **−** No pose estimation or oriented boxes (OBB); README directs those to the ultralytics package
- **−** COCO training takes about 1 to 8 days per model on one V100

<sub>GPU optional · Needs Python>=3.8, PyTorch>=1.8 · Models: PyTorch .pt, ONNX, TensorRT, CoreML, TFLite · [Repo](https://github.com/ultralytics/yolov5) · [📖 Docs ↗](https://docs.ultralytics.com/yolov5) · [🌐 Site ↗](https://www.ultralytics.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/yolov5/)</sub>

<a name="alphafold3"></a>
### #&#8288;11 [alphafold3](https://github.com/google-deepmind/alphafold3) <sub>score [73](../README.md#-how-we-rank "Score 73/100. Adoption: popular (77) · Freshness: active (100) · Maintenance: fair (67) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 8.9k · Apache-2.0 · Dec 2026</sub>

**Inference pipeline for AlphaFold 3 biomolecular structure prediction.**

Runs the AlphaFold 3 inference pipeline, predicting structures of proteins, nucleic acids, ligands and their complexes from a JSON input. The pipeline has a CPU-only genetic and template search stage and a GPU inference stage, which can be run separately. Model parameters are not included and must be requested from Google under separate terms of use.

- **+** Code is Apache-2.0 and covers the full inference path from JSON input to structure output
- **+** Data pipeline and inference can run separately via --run_data_pipeline and --run_inference
- **+** Alternative weights offered: SynthID Bio watermarked and Leaving Atom fine-tuned variants
- **+** Built on JAX and Haiku, with separate input, output and performance docs
- **−** Weights are not open: use only if received directly from Google, under terms of use
- **−** Requires separate genetic databases to be downloaded; sizes not stated in the README
- **−** Inference needs a GPU; the README gives no VRAM or RAM figures
- **−** Only the inference pipeline is included, no training code

<sub>GPU required · Docker · Needs Docker, Model parameters from Google, Genetic sequence databases (BFD, MGnify, UniRef90, UniProt, PDB, NT, RFam, RNACentral), HMMER · Models: AlphaFold 3, AlphaFold 3 SynthID Bio, AlphaFold 3 Leaving Atom · [Repo](https://github.com/google-deepmind/alphafold3) · [▶️ Demo ↗](https://alphafoldserver.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/alphafold3/)</sub>

<a name="sensenova-u1"></a>
### #&#8288;12 [sensenova-u1](https://github.com/opensensenova/sensenova-u1) <sub>score [73](../README.md#-how-we-rank "Score 73/100. Adoption: popular (74) · Freshness: active (100) · Maintenance: fair (59) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 7.2k · Apache-2.0 · Dec 2026</sub>

**Open 8B multimodal model for image generation, editing and visual Q&A.**

SenseNova-U1 and U1.5 are open-weight native multimodal models (8B-MoT, plus an A3B variant) that handle text-to-image, image editing, interleaved image-text generation and visual question answering in one model. The repo ships Python inference scripts for Transformers, optional GGUF checkpoint loading, 8-step LoRA checkpoints, a ComfyUI workflow and full-parameter fine-tuning code. Production serving is documented separately with LightLLM and LightX2V.

- **+** One checkpoint covers text-to-image, editing, interleaved generation and VQA
- **+** Native 4K generation and bounding-box or reference-based visual control in U1.5
- **+** 8-step LoRA and GGUF checkpoints reduce latency and VRAM use
- **+** Training code, technical reports and a ComfyUI workflow are included
- **−** README admits dense text, hands, small faces and multi-turn edits can still fail
- **−** Official GGUF weights for U1.5 are not out yet; current GGUFs are community-made
- **−** No tagged release; weights are distributed via Hugging Face and ModelScope

<sub>Needs PyTorch, Transformers, LightLLM (production serving), LightX2V (production serving), gguf and diffusers (optional GGUF) · Models: SenseNova-U1.5-8B-MoT, SenseNova-U1-8B-MoT, SenseNova-U1-A3B-MoT, safetensors LoRA, GGUF Q8 · [Repo](https://github.com/opensensenova/sensenova-u1) · [▶️ Demo ↗](https://unify.light-ai.top/) · [📖 Docs ↗](https://github.com/OpenSenseNova/SenseNova-U1/blob/main/docs/deployment.md) · [🌐 Site ↗](https://huggingface.co/blog/sensenova/neo-unify) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/sensenova-u1/)</sub>

<a name="chronos-forecasting"></a>
### #&#8288;13 [chronos-forecasting](https://github.com/amazon-science/chronos-forecasting) <sub>score [73](../README.md#-how-we-rank "Score 73/100. Adoption: popular (72) · Freshness: active (100) · Maintenance: fair (70) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 6.6k · Apache-2.0 · Dec 2026</sub>

**Pretrained zero-shot time series forecasting models with a Python pipeline.**

Python package that loads the Chronos family of pretrained time series models (Chronos-2, Chronos-Bolt, original T5-based Chronos) from Hugging Face and produces probabilistic quantile forecasts. Chronos-2 handles univariate, multivariate and covariate-informed forecasting zero-shot and takes pandas DataFrames through predict_df. Model sizes range from 8M to 710M parameters.

- **+** Zero-shot forecasting with covariates and multivariate series in Chronos-2 (120M parameters)
- **+** Size range of 8M to 710M parameters across three model generations
- **+** DataFrame-based predict_df API returns quantile forecasts; installs with pip
- **+** Apache-2.0, with notebooks and AWS deployment guides (SageMaker JumpStart, AutoGluon-Cloud)
- **−** README gives no RAM or VRAM requirements
- **−** Production deployment guidance centers on AWS
- **−** No hosted demo; quick start runs in Colab or SageMaker Studio Lab notebooks

<sub>GPU optional · Needs Hugging Face model hub, pandas[pyarrow] · Models: Chronos-2, Chronos-Bolt, Chronos-T5 · [Repo](https://github.com/amazon-science/chronos-forecasting) · [📖 Docs ↗](https://auto.gluon.ai/cloud/stable/tutorials/foundation-model-timeseries.html) · [🌐 Site ↗](https://huggingface.co/collections/amazon/chronos-models-65f1791d630a8d57cb718444) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/chronos-forecasting/)</sub>

<a name="birdnet-go"></a>
### #&#8288;14 [birdnet-go](https://github.com/tphakala/birdnet-go) <sub>score [73](../README.md#-how-we-rank "Score 73/100. Adoption: known (45) · Freshness: active (100) · Maintenance: healthy (82) · Agent-ready: minimal (45) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.6k · custom license · Dec 2026</sub>

**Realtime bird, wildlife and bat sound classifier with a web dashboard.**

BirdNET-Go ingests soundcard input or RTSP streams and classifies audio continuously with BirdNET v2.4, plus optional Google Perch v2 and BattyBirdNET bat models via ONNX Runtime. Detections appear in a Svelte web UI with live spectrograms and can be routed through an alert rules engine to Discord, MQTT, BirdWeather and others. It ships as a single Go binary with the BirdNET TFLite model embedded.

- **+** Multiple models run in parallel on separate audio sources, with cross-model agreement boosting confidence
- **+** Alerts to Discord, Slack, Telegram, ntfy, MQTT with Home Assistant discovery, webhooks and BirdWeather
- **+** Single static binary with BirdNET model embedded; runs on a Raspberry Pi 4
- **+** SQLite by default, optional MySQL/MariaDB; OIDC/SSO, Prometheus metrics and hot-reload settings
- **−** CC BY-NC-SA 4.0 license forbids commercial use
- **−** Perch, BattyBirdNET and Geomodel need a separate ONNX Runtime install
- **−** Bat classifiers need Linux and an ultrasonic-capable audio device
- **−** Only tested LTS MySQL and MariaDB releases are supported; Unraid template untested

<sub>no GPU · Docker · Needs ONNX Runtime (optional, for Perch, BattyBirdNET, Geomodel), MySQL/MariaDB (optional), RTSP audio source or soundcard · Models: BirdNET v2.4 (TFLite), Google Perch v2 (ONNX), BattyBirdNET (ONNX), BirdNET Geomodel v3.0, custom TFLite classifiers · [Repo](https://github.com/tphakala/birdnet-go) · [📖 Docs ↗](https://github.com/tphakala/birdnet-go/wiki/BirdNET-Go-Guide) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/birdnet-go/)</sub>

<a name="fairchem"></a>
### #&#8288;15 [fairchem](https://github.com/facebookresearch/fairchem) <sub>score [73](../README.md#-how-we-rank "Score 73/100. Adoption: known (42) · Freshness: active (100) · Maintenance: healthy (89) · Agent-ready: minimal (40) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.4k · custom license · Dec 2026</sub>

**Pretrained UMA atomistic models and ASE calculator for materials and chemistry.**

fairchem is Meta FAIR Chemistry's repository of data, models and demos for materials science and quantum chemistry. Its main use is the UMA machine-learned interatomic potentials, run through an ASE FAIRChemCalculator for relaxation, molecular dynamics and spin-gap calculations. Task heads cover catalysis, inorganic materials, molecules, MOFs and molecular crystals, with multi-GPU and LAMMPS support.

- **+** One UMA model covers catalysts, materials, molecules, MOFs and molecular crystals via task names
- **+** Drop-in ASE calculator; install with pip install fairchem-core
- **+** Multi-GPU and multi-node inference with LAMMPS integration, set with workers=N
- **+** GPU-accelerated DFT-D3(BJ) dispersion correction usable with any ASE calculator
- **−** UMA checkpoints are gated on Hugging Face; access request and login required
- **−** Model and checkpoint licenses vary by application area, separate from the MIT code
- **−** Nitro mode needs Nvidia Ampere or newer and is single-GPU only
- **−** OMat24 energies are not compatible with Materials Project references without corrections

<sub>GPU optional · Needs ASE, Hugging Face account and UMA model access, Ray (extras, multi-GPU), LAMMPS (optional) · Models: UMA-S 1.2.1, UMA-M 1.1, uma-s-1p2p1-ft-d4rev, uma-s-1p2p1-ft-r2scan · [Repo](https://github.com/facebookresearch/fairchem) · [▶️ Demo ↗](https://aidemos.atmeta.com/uma) · [📖 Docs ↗](https://facebookresearch.github.io/fairchem/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/fairchem/)</sub>

<a name="limix"></a>
### #&#8288;16 [limix](https://github.com/limix-ldm-ai/limix) <sub>score [72](../README.md#-how-we-rank "Score 72/100. Adoption: popular (62) · Freshness: active (100) · Maintenance: fair (79) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.4k · custom license · Nov 2026</sub>

**Pretrained models for prediction and missing values in tabular data.**

LimiX runs classification, regression, and missing-value imputation on tabular data. The 400M-parameter LimiX-2 performs each task in one forward pass without updating model weights. The Python 3.12+ package provides a NumPy-based predictor and a CLI for running inference on CSV datasets.

- **+** The same checkpoint handles classification, regression, and missing-value imputation.
- **+** The 2M checkpoint reduces GPU memory use compared with the 16M checkpoint.
- **+** The CLI selects a packaged default config for the task and checkpoint version.
- **−** The LimiX-2 checkpoint is licensed for noncommercial use.
- **−** The CLI requires named train and test CSVs with the target in the last column.

<sub>GPU optional · Docker · Needs Python >= 3.12, PyTorch (2.9.1 recommended), NumPy · Models: LimiX-2-1016 (400M, .ckpt), LimiX-2 (400M, .ckpt), LimiX-2M (2M, .ckpt), LimiX-16M (16M, .ckpt) · [Repo](https://github.com/limix-ldm-ai/limix) · [🌐 Site ↗](https://www.limix.ai/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/limix/)</sub>

<a name="birdnet-analyzer"></a>
### #&#8288;17 [birdnet-analyzer](https://github.com/birdnet-team/birdnet-analyzer) <sub>score [70](../README.md#-how-we-rank "Score 70/100. Adoption: niche (29) · Freshness: active (100) · Maintenance: healthy (82) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.8k · MIT · Dec 2026</sub>

**Bird species identification from audio recordings, with CLI and GUI.**

BirdNET-Analyzer runs a deep-learning classifier over single audio files or large batches and reports detected bird species. It ships command line tools for analysis, segment extraction, species lists, custom classifier training, evaluation, embeddings and similarity search, plus an optional GUI. Installs from PyPI (Python 3.11 to 3.13), as standalone installers, or as a Docker image.

- **+** Separate CLI tools for analysis, segments, species lists, training and evaluation
- **+** Trains custom classifiers; optional embedding extraction and similarity search
- **+** Installers for Windows, macOS and Linux (AppImage, .deb), plus pip and winget
- **+** Source code is MIT licensed, and the README lists 6512 supported species
- **−** Most BirdNET models are CC BY-NC-SA 4.0, which restricts commercial use
- **−** Only BirdNET 3.0 model is Apache 2.0, with an acceptable use policy
- **−** Limited to bird sound classification, not a general audio or speech tool
- **−** Model files are downloaded separately from Zenodo

<sub>Docker · Models: BirdNET acoustic models, custom classifiers · [Repo](https://github.com/birdnet-team/birdnet-analyzer) · [📖 Docs ↗](https://birdnet-team.github.io/BirdNET-Analyzer/) · [🌐 Site ↗](https://birdnet.cornell.edu) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/birdnet-analyzer/)</sub>

<a name="unlimited-ocr"></a>
### #&#8288;18 [unlimited-ocr](https://github.com/baidu/unlimited-ocr) <sub>score [69](../README.md#-how-we-rank "Score 69/100. Adoption: widely used (95) · Freshness: active (100) · Maintenance: patchy (35) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 34k · MIT · Dec 2026</sub>

**OCR model that parses multi-page PDFs and long documents in one request.**

Unlimited OCR 2 is Baidu's vision-language OCR model, building on DeepSeek-OCR. It uses Sparse Reference Sliding Window Attention to keep decoding latency and memory roughly constant as documents grow. It runs via Transformers for quick tests, or a customized SGLang server with an OpenAI-compatible API for serving.

- **+** Parses all pages of a document in one request, keeping cross-page context
- **+** SR-SWA keeps per-step decoding memory near constant regardless of document length
- **+** SGLang server exposes an OpenAI-compatible chat completions endpoint with streaming
- **+** Ships a batch eval client for MPDocBench and MarathonDocBench; MIT license
- **−** Serving needs a customized SGLang wheel pinned to one dev build
- **−** Many SGLang memory settings need manual tuning to avoid OOM
- **−** Smaller page windows lower memory but hurt merging of blocks across windows
- **−** Tested only on an A800-80GB; no guidance for smaller GPUs

<sub>GPU required · Needs PyTorch 2.13.0, transformers 4.52.1, SGLang (custom wheel), PyMuPDF · Models: baidu/Unlimited-OCR-2, baidu/Unlimited-OCR · port 10000 · [Repo](https://github.com/baidu/unlimited-ocr) · [▶️ Demo ↗](https://huggingface.co/spaces/baidu/Unlimited-OCR-2) · [🌐 Site ↗](https://console.bce.baidu.com/textmind/application/textParser) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/unlimited-ocr/)</sub>

<a name="lingbot-map"></a>
### #&#8288;19 [lingbot-map](https://github.com/robbyant/lingbot-map) <sub>score [68](../README.md#-how-we-rank "Score 68/100. Adoption: widely used (90) · Freshness: active (100) · Maintenance: patchy (38) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 20k · Apache-2.0 · Dec 2026</sub>

**Feed-forward streaming 3D reconstruction model from video or image sequences.**

LingBot-Map is a Geometric Context Transformer that predicts camera poses and dense point clouds from a video or image folder in a streaming, feed-forward pass. It uses paged KV cache attention (FlashInfer, with an SDPA fallback) and reports about 20 FPS at 518×378 on sequences over 10,000 frames. The repo includes a viser browser viewer, a windowed mode for long inputs, an offline MP4 flythrough renderer, and evaluation scripts.

- **+** Streaming inference with paged KV cache; README reports ~20 FPS at 518×378 on 10,000+ frames
- **+** Windowed mode and keyframe interval handle sequences up to ~25,000 frames
- **+** Includes viser browser viewer, offline MP4 renderer and benchmark scripts
- **+** Apache-2.0 code with checkpoints on Hugging Face and ModelScope
- **−** Trained with RoPE on 320 views; longer sequences need keyframes or windowed mode
- **−** Pose collapse is possible beyond the training distance range without state resets
- **−** Offline renderer needs Kaolin, ffmpeg and hand-built CUDA extensions
- **−** README points to LingBot-Map 2.0 as the newer model in a separate repo

<sub>GPU required · Needs PyTorch 2.8.0 (CUDA 12.8), FlashInfer, onnxruntime, viser, Kaolin (offline renderer), ffmpeg (offline renderer), open3d (offline renderer) · Models: lingbot-map checkpoint (.pt), lingbot-map-stage1 checkpoint · port 8080 · [Repo](https://github.com/robbyant/lingbot-map) · [🌐 Site ↗](https://technology.robbyant.com/lingbot-map) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/lingbot-map/)</sub>

<a name="yolov3"></a>
### #&#8288;20 [yolov3](https://github.com/ultralytics/yolov3) <sub>score [68](../README.md#-how-we-rank "Score 68/100. Adoption: widely used (80) · Freshness: recent (70) · Maintenance: fair (67) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 11k · AGPL-3.0 · Dec 2026</sub>

**PyTorch implementation of YOLOv3, YOLOv3-SPP and YOLOv3-tiny object detectors.**

PyTorch code for the three classic YOLOv3 object detection models, with scripts for training, validation, inference and export. Pretrained COCO checkpoints (80 classes) download automatically, and models can be exported to TorchScript, ONNX, OpenVINO, TensorRT, CoreML and PaddlePaddle. It reuses shared utilities from the ultralytics package.

- **+** Three variants (YOLOv3, SPP, tiny) with COCO-pretrained weights that download automatically
- **+** Export to ONNX, TensorRT, OpenVINO, CoreML, TorchScript and PaddlePaddle via export.py
- **+** detect.py accepts webcam, video, screenshot, glob and RTSP/RTMP/HTTP stream sources
- **+** Models defined in YAML files, so architectures can be edited without Python changes
- **−** AGPL-3.0; commercial use without AGPL obligations needs a paid Enterprise License
- **−** Last release was 2021-11-14, though commits continue
- **−** Covers only the 2018-era YOLOv3 architecture; newer Ultralytics models live in a separate repo
- **−** README gives no VRAM or RAM figures and no benchmark numbers

<sub>GPU optional · Needs Python>=3.8, PyTorch>=1.8 · Models: YOLOv3, YOLOv3-SPP, YOLOv3-tiny, COCO, ONNX · [Repo](https://github.com/ultralytics/yolov3) · [📖 Docs ↗](https://docs.ultralytics.com/models/yolov3) · [🌐 Site ↗](https://www.ultralytics.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/yolov3/)</sub>

<a name="ace-step-1-5"></a>
### #&#8288;21 [ace-step-1.5](https://github.com/ace-step/ace-step-1.5) <sub>score [67](../README.md#-how-we-rank "Score 67/100. Adoption: widely used (87) · Freshness: active (96) · Maintenance: weak (24) · Agent-ready: minimal (45) (each out of 100, weighted). Click for how we rank.") · ⭐ 17k · MIT · Dec 2026</sub>

**Text-to-music model with LM planner, DiT decoder, Gradio UI and REST API.**

ACE-Step 1.5 generates full songs from text prompts and lyrics using a Qwen3-based language model that plans the song and a diffusion transformer (2B or 4B XL) that renders audio. It also does cover generation, repainting, stem separation, vocal-to-accompaniment and LoRA training. It ships a Gradio UI on port 7860, a REST API on port 8001, a CLI and a Python API.

- **+** Runs locally with under 4GB VRAM using the DiT-only turbo model; README claims under 10s per song on RTX 3090
- **+** Covers text-to-music, cover, repaint, stem separation, and vocal-to-BGM in one model family
- **+** LoRA training from a few songs: 8 songs in about 1 hour on a 12GB 3090, from the Gradio UI
- **+** Several interfaces: Gradio UI, REST API, CLI, Python API, and a separate VST3 plugin
- **−** XL 4B models need at least 12GB VRAM with offload and quantization, 20GB for comfortable use
- **−** Low-VRAM setups (6GB or less) run without the LM, losing planning and query rewriting
- **−** Quality claims (between Suno v4.5 and v5) are the authors' own, with no numbers in the README
- **−** Python 3.11-3.12 only; CUDA recommended, other backends (MPS, ROCm, XPU, CPU) are secondary

<sub>GPU optional · Docker + Compose · Needs uv, Python 3.11-3.12, Gradio · Models: ACE-Step DiT 2B (base, sft, turbo), ACE-Step XL DiT 4B (base, sft, turbo), acestep-5Hz-lm 0.6B/1.7B/4B (Qwen3-based), LoRA adapters · port 7860 · [Repo](https://github.com/ace-step/ace-step-1.5) · [▶️ Demo ↗](https://huggingface.co/spaces/ACE-Step/Ace-Step-v1.5) · [📖 Docs ↗](https://github.com/ace-step/ACE-Step-1.5/blob/main/docs/en/INSTALL.md) · [🌐 Site ↗](https://ace-step.github.io/ace-step-v1.5.github.io/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/ace-step-1-5/)</sub>

<a name="yue"></a>
### #&#8288;22 [yue](https://github.com/multimodal-art-projection/yue) <sub>score [67](../README.md#-how-we-rank "Score 67/100. Adoption: widely used (85) · Freshness: active (100) · Maintenance: patchy (39) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 14k · Apache-2.0 · Nov 2026</sub>

**Song generation model that plans an editable score, then renders vocals.**

YuE2 generates full songs with vocals from lyrics and a style prompt. It first writes a melody-and-chord plan in ABC notation, then renders 48 kHz stereo audio with an AR–NAR Mixture-of-Transformers, flow matching and a VAE. The plan can be edited, or taken from a SheetSage2 transcription for zero-shot covers.

- **+** Editable ABC score between lyrics and audio lets you change melody, chords, tempo or form
- **+** Zero-shot covers via SheetSage2 transcription, no cover-specific fine-tuning
- **+** Staged Python API (plan, generate_semantic, synthesize, decode) and saved artifacts per run
- **+** Reports WildSongBench results against Suno and others, with a reproduction path
- **−** Needs a Linux NVIDIA GPU with BF16 and 24 GB VRAM; other platforms are experimental
- **−** Model weights are CC BY-NC 4.0; companies need a separate commercial license
- **−** Editing re-renders the whole song; it does not preserve the original waveform
- **−** SheetSage2 for covers runs in a separate environment, adding setup steps

<sub>GPU required · Needs Python 3.12, Hugging Face model downloads, SheetSage2 (covers) · Models: YuE2-3B, YuE2-Vae, YuE2-Vae-legacy, SheetSage2, MERT-v2 · [Repo](https://github.com/multimodal-art-projection/yue) · [▶️ Demo ↗](https://yue.noizai.net/) · [📖 Docs ↗](https://github.com/multimodal-art-projection/YuE/blob/main/docs/generation.md) · [🌐 Site ↗](https://map-yue2.github.io/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/yue/)</sub>

<a name="minicpm"></a>
### #&#8288;23 [minicpm](https://github.com/openbmb/minicpm) <sub>score [67](../README.md#-how-we-rank "Score 67/100. Adoption: widely used (82) · Freshness: active (97) · Maintenance: patchy (45) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 12k · Apache-2.0 · Dec 2026</sub>

**Small open-weight LLM family for on-device use, currently MiniCPM5-2B and 1B.**

MiniCPM is OpenBMB's family of small dense LLMs. The current release, MiniCPM5-2B, is a 2.5B-parameter LlamaForCausalLM model with a 131,072-token context. It ships in BF16, GGUF, MLX and GPTQ builds, plus a DSpark draft model for speculative decoding in SGLang. The repo also links the UltraData training datasets and deployment and fine-tuning Agent Skills.

- **+** Standard Llama architecture, so it runs in vLLM, SGLang, llama.cpp and Transformers
- **+** Ships GGUF, MLX and GPTQ variants plus a DSpark speculative-decoding draft model
- **+** 131,072-token context at 2B scale
- **+** Training datasets (UltraData SFT, RL, code, math) are released alongside the weights
- **−** Benchmark claims come from the authors' own comparison set, not independent evaluation
- **−** Wiki docs are in Chinese; the English README is the main reference
- **−** Repo is a model index and notebooks, not an installable runtime
- **−** llama.cpp default min_p=0.05 can cause repetitive output; sampling needs tuning

<sub>GPU optional · Needs vLLM >=0.21, SGLang >=0.5.16, transformers >=5.6, llama.cpp · Models: BF16, GGUF, MLX, GPTQ, Hugging Face Transformers · [Repo](https://github.com/openbmb/minicpm) · [▶️ Demo ↗](https://huggingface.co/spaces/openbmb/MiniCPM5-2B-Demo) · [📖 Docs ↗](https://openbmb.cn/docs/) · [🌐 Site ↗](https://ultradata.openbmb.cn/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/minicpm/)</sub>

<a name="glm-5"></a>
### #&#8288;24 [glm-5](https://github.com/zai-org/glm-5) <sub>score [67](../README.md#-how-we-rank "Score 67/100. Adoption: popular (74) · Freshness: active (100) · Maintenance: fair (50) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 7.6k · Apache-2.0 · Dec 2026</sub>

**Open-weight GLM-5 series LLMs for coding and long-horizon agent tasks.**

Release repository for the GLM-5, 5.1, 5.2 and 5.3 model families from Z.ai, with Hugging Face and ModelScope links in FP8 and BF16. The large models are 744B parameters (40B active); GLM-5.3-Flash is 320B (18B active) with hybrid sparse and linear attention. The README covers serving through SGLang, vLLM, Transformers, KTransformers and Unsloth, and fine-tuning with Slime and ms-swift.

- **+** Apache-2.0 repo; weights offered in both FP8 and BF16 for each release
- **+** Serving guides for SGLang, vLLM, Transformers, KTransformers, Unsloth and Ascend NPU
- **+** GLM-5.2 documented with a 1M-token context
- **+** Adjustable reasoning_effort (low, high, max) on GLM-5.3 models
- **−** 744B-parameter models need multi-GPU servers; README gives no hardware requirements
- **−** Repo holds docs and links only; weights live on Hugging Face and ModelScope
- **−** Benchmark claims are Z.ai's own, including its in-house Code Bench
- **−** reasoning_effort defaults to max; clear_thinking must be set explicitly for chat

<sub>GPU required · Needs SGLang, vLLM, Transformers, KTransformers, Unsloth · Models: GLM-5, GLM-5.1, GLM-5.2, GLM-5.3, GLM-5.3-Flash · [Repo](https://github.com/zai-org/glm-5) · [▶️ Demo ↗](https://z.ai) · [📖 Docs ↗](https://docs.z.ai/guides/llm/glm-5.3) · [🌐 Site ↗](https://z.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/glm-5/)</sub>

<a name="alphagenome"></a>
### #&#8288;25 [alphagenome](https://github.com/google-deepmind/alphagenome) <sub>score [67](../README.md#-how-we-rank "Score 67/100. Adoption: known (40) · Freshness: active (100) · Maintenance: healthy (83) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.3k · Apache-2.0 · Dec 2026</sub>

**Python client for DeepMind's AlphaGenome DNA models and variant Atlas.**

The `alphagenome` package is a Python client for the hosted AlphaGenome API; no model weights run locally. It predicts regulatory effects from DNA sequence over 1 Mb intervals and scores variants per cell-type condition. It also queries the AlphaGenome Atlas, which holds pre-computed scores for 9 billion human variants. The API is free for non-commercial use only.

- **+** Variant scoring with cell-type conditions in a few lines of Python
- **+** Pre-computed Atlas lookups cover 9 billion human variants, also on a no-code website
- **+** Colab tutorials, user guides, vignettes and API reference are published
- **+** Client code is Apache-2.0 and backed by a peer-reviewed Nature paper
- **−** Needs an API key and network access; inference runs on Google's servers
- **−** Free use is non-commercial only; commercial use goes through Google Cloud
- **−** Live predictions are rate-limited and unsuited to genome-wide analyses
- **−** Outputs may not be used to train other ML models or for clinical decisions

<sub>no GPU · Needs AlphaGenome API key, gRPC, pandas, anndata · Models: AlphaGenome 2, AlphaGenome 1 · [Repo](https://github.com/google-deepmind/alphagenome) · [▶️ Demo ↗](https://alphagenome.google/atlas) · [📖 Docs ↗](https://www.alphagenomedocs.com/) · [🌐 Site ↗](https://alphagenome.google/api) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/alphagenome/)</sub>

<a name="weathernext"></a>
### #&#8288;26 [weathernext](https://github.com/google-deepmind/weathernext) <sub>score [66](../README.md#-how-we-rank "Score 66/100. Adoption: popular (75) · Freshness: active (100) · Maintenance: patchy (44) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 7.8k · Apache-2.0 · Dec 2026</sub>

**JAX code and weights for DeepMind's WeatherNext 2 and cyclone forecast models.**

Research code to run WeatherNext 2, WeatherNext Cyclones, and the earlier GraphCast and GenCast models for global medium-range weather and tropical cyclone forecasting. Pretrained weights are in a Google Cloud bucket, and a Colab notebook covers loading weights, autoregressive rollouts, plotting and the cyclone tracker. Full-size 0.25° models need an H100 or TPU; the 1° Mini models are meant for smaller hardware.

- **+** Includes weights for operational 0.25° models and checkpoints that reproduce the Nature cyclone paper
- **+** Colab notebook defaults to the 1° Mini model on a free v5e-1 TPU runtime
- **+** Also contains GraphCast and GenCast code plus shared rollout and loss utilities
- **+** Includes training loss and gradient-step code, not just inference
- **−** README calls it research code with no API stability guarantees; pinning a release is advised
- **−** Non-Mini models need an H100 or TPU v5p; Mini models run on a P100
- **−** Optimised for TPU; GPU use requires switching the attention implementation
- **−** Non-code materials are CC BY 4.0; only code and notebooks are Apache 2.0

<sub>GPU required · Needs JAX, Google Cloud Storage (weights), ERA5 (training), ECMWF HRES (initial conditions), WeatherBench2 · Models: WeatherNext 2, WeatherNext Cyclones, WeatherNext Cyclones Mini, GraphCast, GenCast · [Repo](https://github.com/google-deepmind/weathernext) · [▶️ Demo ↗](https://colab.research.google.com/github/google-deepmind/weathernext/blob/master/docs/weathernext2/wn2_demo.ipynb) · [📖 Docs ↗](https://developers.google.com/weathernext/guides/models) · [🌐 Site ↗](https://deepmind.google.com/science/weatherlab) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/weathernext/)</sub>

<a name="esm"></a>
### #&#8288;27 [esm](https://github.com/biohub/esm) <sub>score [66](../README.md#-how-we-rank "Score 66/100. Adoption: popular (51) · Freshness: active (100) · Maintenance: fair (69) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.1k · custom license · Dec 2026</sub>

**Protein language model and structure predictor with SAE interpretability tools.**

Python package for running ESMC, a protein language model, and ESMFold2, an all-atom structure predictor built on ESMC 6B that accepts protein, DNA and ligand inputs. It also ships sparse autoencoders trained on ESMC hidden states. Models run locally from Hugging Face weights or through the hosted Biohub Platform API, with notebooks for binder design.

- **+** Local inference of ESMC 6B and ESMFold2 from Hugging Face weights via pip install esm
- **+** ESMFold2 takes protein, DNA, modified residues and ligands; single-sequence mode is faster
- **+** Includes ESMC sparse autoencoders across layers and a binder design notebook
- **+** Hosted Sync and Batch APIs (Batch folds up to 4096 tokens) as an alternative to local GPUs
- **−** pip install is about 5.6 GB, mostly the CUDA build of torch
- **−** flash-attn and transformer-engine are not on PyPI; separate wheels are needed
- **−** Hosted platform restricts controlled pathogen and toxin sequences unless elevated access is granted
- **−** License detected as NOASSERTION; terms need checking per model and weights

<sub>GPU optional · Needs PyTorch 2.11+, Hugging Face Hub, Triton (Linux x86-64) · Models: ESMC, ESMFold2, ESMC SAEs, ESM3 · [Repo](https://github.com/biohub/esm) · [▶️ Demo ↗](https://biohub.ai/esm/protein/atlas) · [📖 Docs ↗](https://github.com/Biohub/esm/tree/main/cookbook/tutorials) · [🌐 Site ↗](https://biohub.ai/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/esm/)</sub>

<a name="ai-hub-models"></a>
### #&#8288;28 [ai-hub-models](https://github.com/qualcomm/ai-hub-models) <sub>score [66](../README.md#-how-we-rank "Score 66/100. Adoption: niche (13) · Freshness: active (100) · Maintenance: healthy (88) · Agent-ready: partly (55) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.3k · BSD-3-Clause · Dec 2026</sub>

**Qualcomm-optimized model zoo with export, profiling and demos for Snapdragon devices.**

Python package and CLI (qai-hub-models) that catalogs vision, speech and generative models prepared for Qualcomm devices. It exports models to LiteRT, ONNX or Qualcomm AI Engine Direct, with optional quantization such as w8a8. Compiling, profiling and evaluation run on cloud-hosted Qualcomm devices through AI Hub Workbench, and PyTorch demos run locally on CPU or GPU.

- **+** CLI downloads prebuilt deployable assets by runtime and precision, plus perf and numerics reports
- **+** Covers LLMs, VLMs, Stable Diffusion and many vision models for Snapdragon targets
- **+** Export flow quantizes, compiles and profiles on real hosted devices, such as the Galaxy S25
- **+** Per-model PyTorch demos run end-to-end locally on CPU or GPU without a Qualcomm device
- **−** Export, evaluate and on-device demos need a Qualcomm ID and an AI Hub Workbench API token
- **−** Local demos use PyTorch only and cannot exercise the NPU
- **−** Snapdragon X Elite users on Windows need x64 Python, as ARM64 Python fails to install
- **−** Targets Qualcomm chipsets only; the NPU path does not help on other hardware

<sub>GPU optional · Needs Qualcomm AI Hub Workbench account and API token, PyTorch · Models: LiteRT (TFLite), ONNX, Qualcomm AI Engine Direct, PyTorch · [Repo](https://github.com/qualcomm/ai-hub-models) · [📖 Docs ↗](https://workbench.aihub.qualcomm.com/docs/hub/compile_examples.html) · [🌐 Site ↗](https://aihub.qualcomm.com/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/ai-hub-models/)</sub>

<a name="fun-asr"></a>
### #&#8288;29 [fun-asr](https://github.com/qwenaudio/fun-asr) <sub>score [64](../README.md#-how-we-rank "Score 64/100. Adoption: niche (24) · Freshness: active (100) · Maintenance: healthy (90) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.6k · Apache-2.0 · Dec 2026</sub>

**Open speech recognition models for Chinese, English, Japanese and 31 languages.**

Fun-ASR is a family of 800M-parameter end-to-end speech recognition models from Tongyi Lab. Fun-ASR-Nano covers Chinese (7 dialects, 26 accents), English and Japanese; Fun-ASR-MLT-Nano covers 31 languages. Inference runs through FunASR, Transformers, vLLM (batch, streaming, WebSocket on port 10095), or a llama.cpp/GGUF binary for CPU.

- **+** Several runtimes: Transformers, FunASR, vLLM batch/streaming, and a GGUF CLI needing no Python
- **+** vLLM path transcribed 184 files in 34s versus 550s for PyTorch, with similar CER
- **+** Covers Chinese dialects and accents plus hotwords, ITN and lyric recognition
- **+** Includes finetuning docs and composable VAD, speaker diarization and punctuation models
- **−** Nano checkpoint is limited to Chinese, English and Japanese; 31 languages need the separate MLT model
- **−** No native speaker diarization; requires separate fsmn-vad and cam++ models
- **−** Character timestamps depend on hub: the Hugging Face checkpoint lacks CTC tensors
- **−** AutoModelVLLM decodes in a single pass, so long audio can be truncated without VAD

<sub>GPU optional · Needs funasr, transformers, torch, vllm, llama.cpp · Models: Fun-ASR-Nano-2512, Fun-ASR-MLT-Nano-2512, GGUF, safetensors via Transformers · port 10095 · [Repo](https://github.com/qwenaudio/fun-asr) · [▶️ Demo ↗](https://huggingface.co/spaces/FunAudioLLM/Fun-ASR-Nano) · [📖 Docs ↗](https://www.funasr.com/en/docs/native-transformers.html) · [🌐 Site ↗](https://www.funasr.com/en/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/fun-asr/)</sub>

<a name="longlive"></a>
### #&#8288;30 [longlive](https://github.com/nvlabs/longlive) <sub>score [63](../README.md#-how-we-rank "Score 63/100. Adoption: known (49) · Freshness: active (100) · Maintenance: fair (61) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.0k · Apache-2.0 · Dec 2026</sub>

**NVIDIA research code for long video generation and robot world-action models.**

A monorepo of four NVIDIA research projects: Long-WAM (long-context robot policies), LongLive-Plug (once-for-all distillation), LongLive 2.0 (NVFP4 training and inference with sequence parallelism) and LongLive 1.0 (real-time interactive long video). Each directory has its own code and docs, with weights on Hugging Face under Efficient-Large-Model. The README reports 45.7 FPS for LongLive-2.0-5B NVFP4 2-step on one GB200.

- **+** Four self-contained projects; sparse checkout lets you download only one directory
- **+** Released checkpoints on Hugging Face, including 1.3B and 5B video models
- **+** LongLive 2.0 supports NVFP4 W4A4, NVFP4 KV cache, FP8 PTQ and sequence-parallel inference
- **+** Covers training and distillation code, not just inference
- **−** Research code with no Docker setup and no tagged release
- **−** Reported speeds were measured on GB200 and H100; NVFP4 targets recent GPUs
- **−** Long-WAM 19.2 s RoboCasa checkpoint is under investigation, update pending
- **−** Setup is split across four subdirectories; root README has no single quick start

<sub>GPU required · Needs PyTorch, Hugging Face checkpoints · Models: LongLive-1.3B, LongLive-2.0-5B, Wan2.1-T2V-14B, Wan2.2-TI2V-5B, MiniMax-H3 · [Repo](https://github.com/nvlabs/longlive) · [▶️ Demo ↗](https://nvlabs.github.io/LongLive/) · [🌐 Site ↗](https://nvlabs.github.io/LongLive/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/longlive/)</sub>

<a name="cellpose"></a>
### #&#8288;31 [cellpose](https://github.com/mouseland/cellpose) <sub>score [63](../README.md#-how-we-rank "Score 63/100. Adoption: known (44) · Freshness: active (100) · Maintenance: fair (65) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.5k · BSD-3-Clause · Dec 2026</sub>

**Cell and nucleus segmentation for microscopy images in 2D and 3D.**

Cellpose segments cells and nuclei in 2D and 3D microscopy images with PyTorch models, including Cellpose-SAM (cpsam_v2) and DINOv3-based cpdino models. It provides a PyQt GUI, a CLI and a Python API, and models can be fine-tuned on your own labels, including human-in-the-loop training. Image restoration and distributed processing for large volumes are included.

- **+** GUI, CLI and Python API cover 2D and 3D segmentation
- **+** Fine-tune on your own labels, including human-in-the-loop training in the GUI
- **+** Colab notebooks and a Hugging Face Space allow trying it without a local install
- **+** Distributed processing for big volumes and GPU-accelerated mask creation
- **−** All pretrained models are trained on CC-BY-NC data, which may limit commercial use
- **−** cpdino models need a separate DINOv3 install from GitHub
- **−** Less tested on Mac; GPU mask creation not yet supported there
- **−** Narrow domain: cellular segmentation only

<sub>RAM ≥ 8 GB · GPU optional · Needs PyTorch, PyQt6 or PySide, pyqtgraph, numpy, scipy, tifffile, DINOv3 (for cpdino models) · Models: cpsam_v2, cpdino, cpdino-vitb, cyto3, cyto · [Repo](https://github.com/mouseland/cellpose) · [▶️ Demo ↗](https://huggingface.co/spaces/mouseland/cellpose) · [📖 Docs ↗](https://cellpose.readthedocs.io/en/latest/) · [🌐 Site ↗](https://www.cellpose.org) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/cellpose/)</sub>

<a name="minicpm-v"></a>
### #&#8288;32 [minicpm-v](https://github.com/openbmb/minicpm-v) <sub>score [62](../README.md#-how-we-rank "Score 62/100. Adoption: widely used (93) · Freshness: recent (70) · Maintenance: patchy (43) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 27k · Apache-2.0 · Dec 2026</sub>

**Open-weight vision and omnimodal models for on-device image, video and speech.**

Repository for MiniCPM-V 4.7 (35B-A3B MoE and 1B vision-language models) and MiniCPM-o 4.5, a 9B omnimodal model that takes live video and audio and outputs speech and text. Weights come in BF16, FP8, int4, AWQ, GPTQ and GGUF, with guides for transformers, vLLM, SGLang, Ollama and llama.cpp. DSpark speculative decoding heads and fine-tuning docs are included.

- **+** Multiple quantizations per model, including GGUF for CPU inference and W4A16 AWQ/GPTQ
- **+** Documented deployment paths for HF, vLLM, SGLang, Ollama and llama.cpp
- **+** Targets phones (iOS, Android, HarmonyOS) and Intel, AMD, Arm and Rockchip chips
- **+** MiniCPM-o 4.5 handles full-duplex video and audio input with speech output
- **−** Repo is mostly docs and links; weights and deployment guides live on Hugging Face and a cookbook
- **−** Last tagged release is 2025-05-27, while newer models appear only in the README
- **−** Model weights carry a separate model license from the Apache-2.0 code
- **−** No Docker or compose files in the repo

<sub>RAM ≥ 3 GB · GPU optional · Needs Hugging Face, vLLM, SGLang, Ollama, llama.cpp · Models: MiniCPM-V 4.7 35B-A3B, MiniCPM-V 4.7 1B, MiniCPM-o 4.5 9B, GGUF, AWQ · [Repo](https://github.com/openbmb/minicpm-v) · [▶️ Demo ↗](https://huggingface.co/spaces/openbmb/MiniCPM-V-4.7-Demo) · [📖 Docs ↗](https://minicpm-o.readthedocs.io/en/latest/index.html) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/minicpm-v/)</sub>

<a name="ailia-models"></a>
### #&#8288;33 [ailia-models](https://github.com/ailia-ai/ailia-models) <sub>score [62](../README.md#-how-we-rank "Score 62/100. Adoption: known (42) · Freshness: active (100) · Maintenance: fair (50) · Agent-ready: minimal (40) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.4k · custom license · Dec 2026</sub>

**427 pre-trained vision, audio and NLP models with runnable ailia scripts.**

A repository of per-model sample scripts for 427 pre-trained models covering detection, segmentation, depth estimation, speech recognition, text to speech, diffusion, embeddings and more. Each script downloads its weights automatically and runs through the ailia inference SDK installed from PyPI. It targets Python 3.9 to 3.12 on Windows, macOS, Linux, iOS, Android, Jetson and Raspberry Pi.

- **+** Every model runs the same way: no arguments, weights download automatically
- **+** Wide coverage across vision, audio, diffusion, NLP and embeddings in one repo
- **+** Lists mobile and edge targets such as Jetson and Raspberry Pi
- **+** Includes recent models such as Qwen3-TTS, SAM 3.1 and Depth Anything v3
- **−** Requires the ailia SDK, a separate runtime from the sample scripts
- **−** License is reported as NOASSERTION, so terms are unclear from repo metadata
- **−** No release tags, so versions are tied to commits
- **−** Standalone per-model scripts, not a served API or unified library

<sub>Needs ailia (PyPI), Python 3.9-3.12 · [Repo](https://github.com/ailia-ai/ailia-models) · [▶️ Demo ↗](https://www.ailia.ai/launch_to_colab) · [📖 Docs ↗](https://docs.ailia.ai/en/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/ailia-models/)</sub>

<a name="strands-decider"></a>
### #&#8288;34 [strands-decider](https://github.com/strands-labs/strands-decider) <sub>score [62](../README.md#-how-we-rank "Score 62/100. Adoption: niche (17) · Freshness: active (100) · Maintenance: healthy (89) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.4k · Apache-2.0 · Dec 2026</sub>

**Small classification and scoring model for decisions inside agent workflows.**

Strands Decider is a family of fine-tuned Qwen3.5-2B and Gemma 4 models whose language-modelling head is replaced by a pointer head. It answers yes/no, pick-one and rubric-score questions in a single forward pass, with a confidence per answer. It ships a Python CLI (ask, serve) and an HTTP endpoint at /v1/systemone, intended for routing, triage, guardrails and tool-call checks in Strands Agents.

- **+** Returns calibrated confidence; README reports about 95% accuracy at confidence 0.9 or above
- **+** Many questions about one text share a single read of the state
- **+** Median 115 ms per question on RTX 3090; also runs on Apple silicon (MLX, MPS) and CPU
- **+** Label sets are set per request, with no fixed options baked into the weights
- **−** Cannot generate text; limited to choice, yes/no and score questions
- **−** Gemma 4 models are not in the PyPI package yet; install from git
- **−** JevBench accuracy of 0.779 for the 2B model; hard tier is 0.586
- **−** Vision works only on the Qwen3.5 model and needs transformers 5.18 or later

<sub>GPU optional · Docker · Needs Hugging Face model weights, PyTorch/transformers, MLX (optional, Apple silicon) · Models: Qwen3.5-2B, Gemma 4 E2B, Gemma 4 E4B, Gemma 4 12B, Gemma 4 26B-A4B · port 8000 · [Repo](https://github.com/strands-labs/strands-decider) · [🌐 Site ↗](https://strandsagents.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/strands-decider/)</sub>

<a name="csghub-server"></a>
### #&#8288;35 [csghub-server](https://github.com/opencsgs/csghub-server) <sub>score [62](../README.md#-how-we-rank "Score 62/100. Adoption: niche (4) · Freshness: active (100) · Maintenance: fair (80) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.0k · Apache-2.0 · Dec 2026</sub>

**Go REST API server for hosting and managing models and datasets.**

CSGHub Server is the backend of the CSGHub asset platform. It exposes a REST API for users, organizations, models and datasets, with Git-based repositories (Gitea supported), Git LFS, S3-compatible storage such as MinIO, auto-tagging, search and optional content moderation. It also integrates with OpenCSG llm-inference for one-click model deployment.

- **+** Git LFS support, including downloads of individual LFS files
- **+** LFS storage can be local or any S3-compatible service
- **+** Git server is pluggable; Gitea is supported, GitLab is a stated target
- **+** Online preview of dataset files such as .parquet, plus auto-tagging
- **−** Backend only; the web UI lives in the separate CSGHub repository
- **−** Model format conversion is still unchecked on the roadmap
- **−** Quick start needs a manually set API token of at least 128 characters
- **−** One-click deploy depends on OpenCSG llm-inference, a separate component

<sub>RAM ≥ 8 GB · no GPU · Docker + Compose · Needs Gitea, MinIO, Docker Compose · [Repo](https://github.com/opencsgs/csghub-server) · [🌐 Site ↗](https://github.com/OpenCSGs/CSGHub/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/csghub-server/)</sub>

<a name="insightface"></a>
### #&#8288;36 [insightface](https://github.com/deepinsight/insightface) <sub>score [61](../README.md#-how-we-rank "Score 61/100. Adoption: widely used (94) · Freshness: active (100) · Maintenance: patchy (41) · Agent-ready: none (0) (each out of 100, weighted). Penalty: no license. Click for how we rank.") · ⭐ 30k · no license · Dec 2026</sub>

**Face detection, recognition and alignment toolbox with ArcFace and RetinaFace models.**

InsightFace is a 2D and 3D face analysis toolbox built on PyTorch and MXNet. It includes training code, datasets and pretrained models for recognition (ArcFace, PartialFC), detection (RetinaFace, SCRFD) and alignment, plus a Python package, a desktop GUI and a self-hosted server with REST API. Code is MIT, but training data and the models trained on it are non-commercial research only.

- **+** Covers recognition, detection and alignment with training code, datasets and IJB/Megaface evaluation scripts
- **+** Python package runs inference with automatic CoreML, CUDA or CPU provider selection
- **+** InsightFace Server offers a Web UI, REST API and SQLite storage in one Linux x86_64 container
- **+** PrivateFrame blurs or mosaics faces in local video and can redact selectively from reference photos
- **−** Models and training data are non-commercial research only; commercial use needs separate licensing
- **−** Inswapper and buffalo_l models require contacting the maintainers for a license
- **−** Repository mixes many research subprojects on PyTorch and MXNet, so setup differs per module
- **−** Server runs on Linux x86_64 only and needs operator-supplied, manifest-verified models

<sub>GPU optional · Needs PyTorch, MXNet, ONNX Runtime, SQLite · Models: ONNX, PyTorch, MXNet · [Repo](https://github.com/deepinsight/insightface) · [📖 Docs ↗](https://github.com/deepinsight/insightface/blob/master/python-package/README.md) · [🌐 Site ↗](https://www.insightface.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/insightface/)</sub>

<a name="trellis"></a>
### #&#8288;37 [microsoft/trellis](https://github.com/microsoft/trellis) <sub>score [60](../README.md#-how-we-rank "Score 60/100. Adoption: widely used (86) · Freshness: active (100) · Maintenance: weak (13) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 15k · MIT · Oct 2026</sub>

**Image- and text-to-3D asset generation model from Microsoft Research.**

TRELLIS generates 3D assets from an image or text prompt using a structured latent (SLat) representation and rectified flow transformers. One latent decodes to 3D Gaussians, radiance fields or meshes, with GLB and PLY export. Pretrained models range from 342M to 2.0B parameters, and the repo includes training code and TRELLIS-500K dataset tooling.

- **+** One latent decodes to Gaussians, radiance fields or meshes; GLB and PLY export
- **+** Training code, configs and TRELLIS-500K dataset tooling are included
- **+** Supports variant generation, local editing and multi-image conditioning
- **+** MIT license, weights on Hugging Face, hosted live demo
- **−** Requires an NVIDIA GPU with at least 16GB memory
- **−** Tested only on Linux; Windows setup is not fully tested
- **−** Install compiles several CUDA submodules and needs a CUDA Toolkit
- **−** Text-conditioned models are less detailed than the image-conditioned model

<sub>GPU required · Needs CUDA Toolkit 11.8 or 12.2, Conda, PyTorch 2.4.0, flash-attn or xformers, spconv, kaolin, nvdiffrast, Gradio (demo) · Models: TRELLIS-image-large (1.2B), TRELLIS-text-base (342M), TRELLIS-text-large (1.1B), TRELLIS-text-xlarge (2.0B) · [Repo](https://github.com/microsoft/trellis) · [▶️ Demo ↗](https://huggingface.co/spaces/Microsoft/TRELLIS) · [🌐 Site ↗](https://microsoft.github.io/TRELLIS/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/trellis/)</sub>

<a name="tabfm"></a>
### #&#8288;38 [tabfm](https://github.com/google-research/tabfm) <sub>score [60](../README.md#-how-we-rank "Score 60/100. Adoption: known (48) · Freshness: active (100) · Maintenance: fair (52) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.9k · Apache-2.0 · Dec 2026</sub>

**Scikit-learn style pretrained model for zero-shot tabular prediction.**

TabFM is a tabular foundation model that predicts on new rows by reading your training table as in-context examples, so no parameters are trained on your data. It provides TabFMClassifier and TabFMRegressor with fit, predict and predict_proba, handles mixed numeric and categorical columns, and runs on a JAX or PyTorch backend. Default weights download from Hugging Face under a non-commercial license.

- **+** Scikit-learn style estimators taking pandas DataFrames
- **+** No per-dataset training; predictions come from in-context learning
- **+** Handles mixed numeric and categorical columns, classification and regression
- **+** JAX (CPU/GPU) or PyTorch backend
- **−** Default pretrained weights are non-commercial, non-production use only
- **−** Default context is limited to 100 rows and 500 features
- **−** No technical report or paper in the repository
- **−** Installed from a git clone with pinned JAX, Flax or PyTorch versions

<sub>GPU optional · Needs Hugging Face Hub, JAX 0.10.1 and Flax 0.12.7, or PyTorch 2.12.1, Python >= 3.11 · Models: TabFM v1.0.0 classification, TabFM v1.0.0 regression · [Repo](https://github.com/google-research/tabfm) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/tabfm/)</sub>

<a name="retinaface"></a>
### #&#8288;39 [retinaface](https://github.com/serengil/retinaface) <sub>score [60](../README.md#-how-we-rank "Score 60/100. Adoption: known (35) · Freshness: active (100) · Maintenance: fair (66) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.1k · MIT · Oct 2026</sub>

**Python face detector with five-point landmarks and alignment, as a pip package.**

Pip-installable re-implementation of the RetinaFace face detector from insightface, based on Stanislas Bertrand's TensorFlow port, using the same model structure and pre-trained weights. detect_faces returns bounding boxes, confidence scores and five landmarks (eyes, nose, mouth corners), and extract_faces crops faces with optional alignment. It runs on ONNX Runtime by default, with TensorFlow or PyTorch as optional extras.

- **+** Works after a plain pip install, since ONNX Runtime ships in the base package
- **+** Selectable backend: ONNX Runtime, TensorFlow or PyTorch
- **+** Returns box, score and five landmarks; extract_faces can align crops
- **+** Used as the retinaface detector backend in the deepface library
- **−** Detection only; recognition requires a separate library such as deepface
- **−** No benchmarks, speed figures or hardware guidance in the README
- **−** Weights are the upstream ones; no training or fine-tuning code

<sub>Needs onnxruntime, tensorflow (optional), pytorch (optional) · Models: ONNX Runtime, TensorFlow, PyTorch · [Repo](https://github.com/serengil/retinaface) · [▶️ Demo ↗](https://youtu.be/Wm1DucuQk70) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/retinaface/)</sub>

<a name="flagembedding"></a>
### #&#8288;40 [flagembedding](https://github.com/flagopen/flagembedding) <sub>score [59](../README.md#-how-we-rank "Score 59/100. Adoption: widely used (83) · Freshness: active (100) · Maintenance: weak (15) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 12k · MIT · Oct 2026</sub>

**BGE embedding and reranker models with inference, fine-tuning and evaluation code.**

FlagEmbedding is the Python package and code repository for BAAI's BGE embedding and reranker models. It covers inference, fine-tuning and evaluation for dense, sparse and multi-vector retrieval. The model list includes BGE-M3 (100+ languages, 8192 tokens), bge-en-icl and several cross-encoder rerankers. Tutorials and research code are included.

- **+** Embedders and rerankers with inference, fine-tuning and evaluation scripts in one package
- **+** BGE-M3 supports dense, sparse and multi-vector retrieval, 100+ languages, 8192-token input
- **+** MIT license; models published on Hugging Face and package installable via pip
- **+** Includes hard-negative mining, fine-tune scripts and retrieval/RAG tutorials
- **−** Library only: no server, UI or vector store, so retrieval pipeline is yours to wire
- **−** README is a long news log; some research code lives in separate repos
- **−** Fine-tuning needs the extra [finetune] install; hardware requirements are unknown
- **−** Query instructions differ per model and must be set correctly

<sub>GPU optional · Models: BGE embedding models (Hugging Face), BGE rerankers, BGE-M3, bge-en-icl, bge-multilingual-gemma2 · [Repo](https://github.com/flagopen/flagembedding) · [📖 Docs ↗](https://www.bge-model.com) · [🌐 Site ↗](https://flagopen.baai.ac.cn/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/flagembedding/)</sub>

<a name="gemma"></a>
### #&#8288;41 [gemma](https://github.com/google-deepmind/gemma) <sub>score [59](../README.md#-how-we-rank "Score 59/100. Adoption: popular (69) · Freshness: active (96) · Maintenance: weak (29) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 6.0k · Apache-2.0 · Dec 2026</sub>

**JAX library for running and fine-tuning Google's Gemma open-weight models.**

The gemma PyPI package is a JAX implementation for sampling from and fine-tuning Gemma models, covering versions 2, 3, 3n and 4. A ChatSampler API handles multi-turn, multi-modal chats with images, and the docs include Colabs for sampling, fine-tuning and LoRA. It runs on CPU, GPU or TPU through JAX.

- **+** Same ChatSampler API across Gemma 2, 3, 3n and 4
- **+** Maintained by Google DeepMind, with Colabs for sampling, LoRA and fine-tuning
- **+** Supports multi-modal prompts with images
- **+** Runs on CPU, GPU or TPU via JAX
- **−** Requires installing JAX separately for your hardware before pip install gemma
- **−** Python library only; no server, HTTP API or UI
- **−** Covers Gemma models only, not other model families
- **−** README says it is not an official Google product

<sub>RAM ≥ 8 GB · GPU optional · Needs JAX · Models: Gemma 2, Gemma 3, Gemma 3n, Gemma 4 · [Repo](https://github.com/google-deepmind/gemma) · [📖 Docs ↗](https://gemma-llm.readthedocs.io/) · [🌐 Site ↗](https://ai.google.dev/gemma) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/gemma/)</sub>

<a name="lc0"></a>
### #&#8288;42 [lc0](https://github.com/leelachesszero/lc0) <sub>score [58](../README.md#-how-we-rank "Score 58/100. Adoption: popular (54) · Freshness: active (82) · Maintenance: fair (56) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.4k · GPL-3.0 · Dec 2026</sub>

**UCI chess engine that evaluates positions with LeelaChessZero neural networks.**

Lc0 is a C++20 chess engine that speaks the UCI protocol and plays using neural networks trained by the LeelaChessZero project. It is built with Meson and supports CUDA/cuDNN, HIP/ROCm, onnxruntime, Apple Metal, BLAS/DNNL on CPU, and experimental SYCL backends. Python bindings (lczero-bindings) expose position evaluation.

- **+** Many backends: CUDA, HIP/ROCm, ONNX (cpu, cuda, trt, rocm, dml), Metal, BLAS, SYCL
- **+** Standard UCI interface for chess GUIs
- **+** Builds on Linux, Windows and macOS; precompiled macOS builds since v0.32.0
- **+** Python bindings expose position evaluation
- **−** Must build from source with Meson, Ninja and a backend library on most platforms
- **−** SYCL support for Intel and AMD GPUs is experimental
- **−** CPU-only BLAS backend is described as a bit slow
- **−** Network weights must be downloaded separately from lczero.org

<sub>GPU optional · Needs Meson, Ninja, Python, C++20 compiler, CUDA, ROCm, onnxruntime, OpenBLAS, oneDNN · Models: LeelaChessZero networks · [Repo](https://github.com/leelachesszero/lc0) · [🌐 Site ↗](https://lczero.org) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/lc0/)</sub>

<a name="rwkv-lm"></a>
### #&#8288;43 [rwkv-lm](https://github.com/blinkdl/rwkv-lm) <sub>score [57](../README.md#-how-we-rank "Score 57/100. Adoption: widely used (86) · Freshness: recent (70) · Maintenance: patchy (34) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 15k · Apache-2.0 · Dec 2026</sub>

**Reference code to train and run RWKV, an attention-free RNN language model.**

Reference implementation of RWKV (v5/v6/v7), an RNN that trains in parallel like a GPT and runs with constant-size state and no kv-cache. The repo holds PyTorch/DeepSpeed training code with CUDA kernels, MiniPile and Pile training scripts, state-tuning, and demo inference in GPT and RNN modes. Weights are on Hugging Face; faster inference and fine-tuning live in linked sibling repos.

- **+** Constant-size state and no kv-cache; RWKV-7 L24-D1024 state is about 1.6M params
- **+** RWKV-7 reference train_temp runs on one GPU with about 7 GB VRAM by default
- **+** Same model runs in parallel GPT mode or sequential RNN mode
- **+** Covers RWKV-5/6/7 with init recipes, state-tuning and data prep scripts
- **−** No packaged RWKV-7 layer; correct init, weight decay and lr per parameter must be copied
- **−** FLA RWKV-7 implementation is not aligned with reference and performs worse, per README
- **−** README is a link hub; inference, PEFT and RLHF live in separate repos
- **−** Training needs pinned pytorch-lightning==1.9.5, CUDA and DeepSpeed; last tagged release is 2023

<sub>GPU required · Needs PyTorch, pytorch-lightning==1.9.5, DeepSpeed, CUDA, wandb, ninja · Models: RWKV-7, RWKV-6, RWKV-5, RWKV-4, GGUF (linked) · [Repo](https://github.com/blinkdl/rwkv-lm) · [▶️ Demo ↗](https://huggingface.co/spaces/BlinkDL/RWKV-Gradio-1) · [📖 Docs ↗](https://wiki.rwkv.com) · [🌐 Site ↗](https://rwkv.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/rwkv-lm/)</sub>

<a name="deepanalyze"></a>
### #&#8288;44 [deepanalyze](https://github.com/ruc-datalab/deepanalyze) <sub>score [57](../README.md#-how-we-rank "Score 57/100. Adoption: popular (66) · Freshness: active (100) · Maintenance: weak (25) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.9k · MIT · Nov 2026</sub>

**8B agentic LLM that runs data science tasks and writes analyst-style reports.**

DeepAnalyze is an 8B model (DeepAnalyze-8B, on Hugging Face and ModelScope) trained to plan, write and execute code for data preparation, analysis, modeling, visualization and report generation. It takes CSV, Excel, JSON, XML, YAML, TXT, Markdown and database sources and produces a research report. The repo includes a vLLM-based Python API, an HTTP API server, two web UIs, a Jupyter UI, a CLI, training code and the 500K-sample training dataset.

- **+** Weights, training data (DataScience-Instruct-500K) and training code are all published
- **+** Handles structured, semi-structured and unstructured inputs in one open-ended run
- **+** README gives vLLM settings per GPU size, including 4-bit and 8-bit variants
- **+** Multiple frontends: web UI, Jupyter, CLI, and a Python API
- **−** No Docker or compose setup for the main demo; needs npm, vLLM and shell scripts
- **−** README labels the demo UI an initial version
- **−** Needs a GPU of 16GB or more for local inference, with reduced context on smaller cards
- **−** Quick-start example uses hardcoded author-specific paths that must be replaced

<sub>GPU required · Docker + Compose · Needs vLLM >=0.8.5, PyTorch, Transformers, Node.js/npm (web UI), Python 3.12 · Models: DeepAnalyze-8B, 4-bit quantized, 8-bit quantized, OpenAI-style API endpoints · port 4000 · [Repo](https://github.com/ruc-datalab/deepanalyze) · [▶️ Demo ↗](https://deepanalyze.net) · [📖 Docs ↗](https://github.com/ruc-datalab/DeepAnalyze/blob/main/docs/DeepAnalyze_API_Key_Usage_Guide.md) · [🌐 Site ↗](https://ruc-deepanalyze.github.io/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/deepanalyze/)</sub>

<a name="eagle"></a>
### #&#8288;45 [eagle](https://github.com/nvlabs/eagle) <sub>score [57](../README.md#-how-we-rank "Score 57/100. Adoption: popular (59) · Freshness: active (100) · Maintenance: patchy (30) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.9k · Apache-2.0 · Nov 2026</sub>

**Vision-language model family from NVIDIA: Eagle, Eagle 2.5, LocateAnything.**

Code and checkpoints for NVIDIA's Eagle vision-language models: Eagle, Eagle 2, Eagle 2.5 (long-context image and video understanding), LocateAnything (grounding and detection), and VFlash (visual planning for robotics). Weights are on Hugging Face, built on Qwen2.5 or Llama-3 backbones with SigLIP, ConvNeXt or MoonViT encoders. The code is Apache-2.0, while the model weights use a separate NVIDIA license.

- **+** Several model generations in one repo, from Eagle2-1B to Eagle2.5-8B
- **+** Eagle2.5-8B lists a 128K max length for long video and multi-image input
- **+** LocateAnything batch inference runs on FlashAttention, including A100 and RTX 4090
- **+** LoRA fine-tuning script provided for LocateAnything visual prompts
- **−** Model weights use the NVIDIA license, not Apache-2.0, which may limit use
- **−** Research repo with no Docker files and no tagged release
- **−** Setup and docs are split across separate subfolders per model
- **−** Top-level README gives no RAM or VRAM requirements

<sub>Needs Hugging Face model hub · Models: Eagle, Eagle 2, Eagle 2.5, LocateAnything-3B, VFlash · [Repo](https://github.com/nvlabs/eagle) · [▶️ Demo ↗](https://huggingface.co/spaces/nvidia/LocateAnything) · [🌐 Site ↗](https://nvlabs.github.io/Eagle/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/eagle/)</sub>

<a name="mace"></a>
### #&#8288;46 [mace](https://github.com/acesuit/mace) <sub>score [57](../README.md#-how-we-rank "Score 57/100. Adoption: niche (19) · Freshness: active (100) · Maintenance: fair (72) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.5k · custom license · Dec 2026</sub>

**PyTorch library for training equivariant machine-learning interatomic potentials.**

MACE is the reference implementation of higher-order equivariant message-passing neural networks for interatomic potentials. It provides CLI tools (mace_run_train, mace_eval_configs) to train on XYZ or HDF5 data, plus pretrained foundation models for materials (MACE-MP, MACE-MPA, MACE-OMAT) and organic chemistry (MACE-OFF23), usable through ASE. A rewrite toward v1.0 is under way; v0.3.x remains the supported line.

- **+** Pretrained foundation models for materials, molecules and surfaces, for direct use or fine-tuning
- **+** Training CLI supports multi-GPU DDP, Apple Silicon (mps), YAML configs and on-line HDF5 loading
- **+** Optional cuEquivariance CUDA acceleration and Weights and Biases logging
- **+** Colab tutorials cover training, fine-tuning and active learning
- **−** v1.0 rewrite will break code compatibility; checkpoints need an explicit converter
- **−** Several foundation models carry the ASL license rather than MIT
- **−** Documentation is described as partial
- **−** Requires Python 3.11+ and PyTorch 2.5+, installed separately

<sub>GPU optional · Needs PyTorch >= 2.5, Python >= 3.11, ASE, cuEquivariance (optional), torch-dftd (optional), Weights and Biases (optional) · Models: MACE-MP-0a, MACE-MP-0b3, MACE-MPA-0, MACE-OMAT-0, MACE-OFF23 · [Repo](https://github.com/acesuit/mace) · [📖 Docs ↗](https://mace-docs.readthedocs.io) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/mace/)</sub>

<a name="gpt-oss"></a>
### #&#8288;47 [gpt-oss](https://github.com/openai/gpt-oss) <sub>score [56](../README.md#-how-we-rank "Score 56/100. Adoption: widely used (91) · Freshness: active (86) · Maintenance: weak (11) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 21k · Apache-2.0 · Oct 2026</sub>

**OpenAI's open-weight gpt-oss-120b and 20b models with reference inference code.**

Repository for OpenAI's gpt-oss-120b (117B parameters, 5.1B active) and gpt-oss-20b (21B, 3.6B active) open-weight MoE models, with reference PyTorch, Triton and Metal inference code. It also includes browser and python tool implementations, a terminal chat client and an example Responses API server. Weights are downloaded from Hugging Face, and the models require the harmony response format.

- **+** Apache-2.0 license with weights on Hugging Face for both model sizes
- **+** MXFP4 MoE weights: 120b fits one 80GB GPU, 20b runs within 16GB memory
- **+** Configurable reasoning effort (low, medium, high) and full chain-of-thought output
- **+** Runs via Transformers, vLLM, Ollama and LM Studio, plus native function calling
- **−** Torch, Triton and Metal implementations are reference code, not for production
- **−** Models only work correctly with the harmony response format
- **−** Torch reference needs at least 4x H100; Linux reference code requires CUDA
- **−** Browser tool is educational and needs a You.com or Exa API key

<sub>RAM ≥ 16 GB · GPU optional · Needs Hugging Face Hub, openai-harmony, You.com or Exa API (browser tool) · Models: gpt-oss-120b, gpt-oss-20b, MXFP4, SafeTensors · [Repo](https://github.com/openai/gpt-oss) · [▶️ Demo ↗](https://gpt-oss.com) · [📖 Docs ↗](https://cookbook.openai.com/topic/gpt-oss) · [🌐 Site ↗](https://openai.com/open-models/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/gpt-oss/)</sub>

<a name="onnx-models"></a>
### #&#8288;48 [onnx/models](https://github.com/onnx/models) <sub>score [56](../README.md#-how-we-rank "Score 56/100. Adoption: popular (78) · Freshness: active (100) · Maintenance: weak (7) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 9.9k · Apache-2.0 · Oct 2026</sub>

**Archived collection of pre-trained models exported to ONNX format.**

Git LFS repository of pre-trained ONNX models for image classification, object detection and segmentation, face analysis, style transfer, machine comprehension, translation and language modelling. Models come from timm, torchvision, torch_hub and transformers, exported with TurnkeyML, with INT8 variants from Intel Neural Compressor. The repo is deprecated: LFS downloads ended July 1, 2025, and the models are now at huggingface.co/onnxmodelzoo.

- **+** Per-model folders with .onnx files and test data (.pb, .npz) for validating outputs
- **+** Includes INT8 quantized variants generated by Intel Neural Compressor
- **+** Covers classic vision models (ResNet, YOLOv4, Mask-RCNN, ArcFace) with paper references
- **−** Deprecated and kept for historical purposes only
- **−** Git LFS model downloads ended July 1, 2025; files must come from Hugging Face
- **−** Mostly older CNN-era models; no current LLMs in the visible README
- **−** No releases published

<sub>GPU optional · Needs Git LFS · Models: ONNX, INT8 (QDQ) · [Repo](https://github.com/onnx/models) · [🌐 Site ↗](https://huggingface.co/onnxmodelzoo) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/onnx-models/)</sub>

<a name="index-translate"></a>
### #&#8288;49 [index-translate](https://github.com/bilibili/index-translate) <sub>score [56](../README.md#-how-we-rank "Score 56/100. Adoption: known (42) · Freshness: active (100) · Maintenance: patchy (47) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.4k · Apache-2.0 · Dec 2026</sub>

**Open translation models for text, images and speech across 150 languages.**

Index-Translate is a family of translation models built on Qwen3.5, in 2B, 9B and 35B-A3B sizes. It covers text and image translation, Chinese/English speech recognition and speech translation, syllable-budgeted dubbing, and long-document translation. Weights are on Hugging Face and ModelScope, with GGUF, FP8 and NVFP4 builds, plus a free OpenAI-compatible API and a Python client script.

- **+** Text models cover 150 languages and follow terminology and formatting instructions
- **+** Image translation is native to the model, with no separate OCR step
- **+** Quantized builds: GGUF for llama.cpp, FP8 and NVFP4 for vLLM
- **+** Free OpenAI-compatible API and call_api.py script let you try it without a GPU
- **−** Omni speech covers only Chinese and English; Echo S2ST scripts cover zh, en, es, ja
- **−** 35B-A3B text checkpoint is still labelled preview
- **−** Echo GGUF repos ship only the text backbone, not the full speech pipeline
- **−** Omni checkpoints require the native inference package, with its own guide

<sub>GPU optional · Needs Hugging Face or ModelScope weights, llama.cpp (GGUF), vLLM (FP8/NVFP4) · Models: Qwen3.5-based 2B/9B/35B-A3B, GGUF, FP8 (W8A8), NVFP4 (W4A4) · [Repo](https://github.com/bilibili/index-translate) · [▶️ Demo ↗](https://index-translate.bilibili.com/) · [📖 Docs ↗](https://github.com/bilibili/index-translate/blob/main/inference/llm/README.md) · [🌐 Site ↗](https://index-translate.bilibili.com/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/index-translate/)</sub>

<a name="vipe"></a>
### #&#8288;50 [vipe](https://github.com/nv-tlabs/vipe) <sub>score [56](../README.md#-how-we-rank "Score 56/100. Adoption: known (39) · Freshness: active (98) · Maintenance: fair (51) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.3k · custom license · Dec 2026</sub>

**Estimates camera pose, intrinsics and dense depth from raw video.**

ViPE is a Python pipeline from NVIDIA that estimates camera intrinsics, camera motion and near-metric dense depth from unconstrained video, including wide-angle and 360-degree panorama footage. It installs from PyPI (nvidia-vipe) and runs through a `vipe infer` CLI. Newer pipelines handle long videos with bounded memory (`pose_only_long`) and streaming metric reconstruction with loop closure and point cloud export (`metrictrail`).

- **+** Handles pinhole, wide-angle and 360-degree panorama video in one tool
- **+** `pose_only_long` keeps GPU and CPU memory roughly constant regardless of video length
- **+** Outputs pose, intrinsics and depth per video; MetricTrail adds PLY point cloud export
- **+** Release 1.2.0 reports a 2.7x speed-up from CUDA fused kernels and caching
- **−** Mixed licensing: Apache 2.0 source, but Unik3D is BY-NC-SA 4.0 and MetricTrail weights are noncommercial
- **−** MetricTrail needs custom CUDA kernel builds, a pinned xformers and CUDA 12.8 toolchain
- **−** MetricTrail weights are obtained separately; the Hugging Face release is described as planned
- **−** Loop closure needs external SALAD candidates exported from a separate environment

<sub>GPU required · Needs CUDA 12.8, conda, uv, xformers 0.0.33.post1, PyPose (optional, loop closure), SALAD (optional, loop closure) · Models: MoGe v2 (moge2-l), Depth-Anything 3, DINO-DPVO, DINOv3 ViT-S/16, Unik3D · [Repo](https://github.com/nv-tlabs/vipe) · [📖 Docs ↗](https://nv-tlabs.github.io/vipe/) · [🌐 Site ↗](https://research.nvidia.com/labs/toronto-ai/vipe) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/vipe/)</sub>

<a name="coreml-models"></a>
### #&#8288;51 [coreml-models](https://github.com/john-rocky/coreml-models) <sub>score [56](../README.md#-how-we-rank "Score 56/100. Adoption: known (32) · Freshness: active (97) · Maintenance: patchy (33) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.9k · Apache-2.0 · Dec 2026</sub>

**Converted Core ML models for iOS and macOS, with sample apps.**

A model zoo of pre-converted Core ML (.mlpackage) models covering image classification, object detection (YOLO, D-FINE, RF-DETR), segmentation, super resolution, depth, Stable Diffusion, TTS, source separation and small LLMs such as Gemma 4 and Qwen3.5. Models are downloaded from Google Drive or GitHub releases and bundled into an Xcode project, and some link to Swift sample apps. Each model keeps the license of its original project.

- **+** Wide coverage: vision, audio, diffusion and LLMs in one catalog of Core ML models
- **+** Detector entries document input size, output shape and whether NMS is included
- **+** Some models have Swift sample apps or Colab conversion scripts
- **+** Used by xLights on macOS for HTDemucs stem separation
- **−** No repository license; each model follows its upstream license, including GPL and AGPL
- **−** Many downloads are Google Drive links, which are hard to script or pin
- **−** Apple platforms only; .mlpackage format, not the newer .aimodel format
- **−** Sample apps cover only some models; many entries are download-only

<sub>Needs Xcode, Core ML · Models: Core ML .mlpackage · [Repo](https://github.com/john-rocky/coreml-models) · [📖 Docs ↗](https://john-rocky.github.io/core-ai/) · [🌐 Site ↗](https://john-rocky.github.io/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/coreml-models/)</sub>

<a name="omniparser"></a>
### #&#8288;52 [omniparser](https://github.com/microsoft/omniparser) <sub>score [55](../README.md#-how-we-rank "Score 55/100. Adoption: widely used (92) · Freshness: recent (76) · Maintenance: weak (16) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 26k · CC-BY-4.0 · Nov 2026</sub>

**Screenshot parser that turns GUI screens into structured elements for vision LLMs.**

OmniParser detects interactable regions in UI screenshots with a YOLOv9-E model and captions each icon with a Florence-based model, returning structured elements an LLM can ground actions on. The repo includes a demo notebook and a Gradio demo, and the README references OmniTool for driving a Windows 11 VM with OpenAI, DeepSeek, Qwen 2.5VL or Anthropic Computer Use. Weights are hosted on Hugging Face.

- **+** Separates region detection from icon captioning, so any vision LLM can plan actions
- **+** Weights published on Hugging Face; V2 reports 39.5% on ScreenSpot Pro
- **+** Current icon detector and caption models are MIT-licensed
- **+** Includes demo.ipynb and a Gradio demo for quick testing
- **−** Install needs a manual Hugging Face PR download for the detector weights
- **−** Earlier Ultralytics-based icon detectors remain AGPL, complicating older checkpoints
- **−** No Docker setup; requires a conda environment on Python 3.12
- **−** OmniTool trajectory logging documentation is marked work in progress

<sub>Needs Python 3.12, conda, Hugging Face model weights · Models: YOLOv9-E icon detector, Florence icon captioner, OpenAI 4o/o1/o3-mini, DeepSeek R1, Qwen 2.5VL · [Repo](https://github.com/microsoft/omniparser) · [▶️ Demo ↗](https://huggingface.co/spaces/microsoft/OmniParser-v2) · [🌐 Site ↗](https://microsoft.github.io/OmniParser/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/omniparser/)</sub>

<a name="open-model-zoo"></a>
### #&#8288;53 [open_model_zoo](https://github.com/openvinotoolkit/open_model_zoo) <sub>score [55](../README.md#-how-we-rank "Score 55/100. Adoption: popular (63) · Freshness: active (100) · Maintenance: weak (20) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.5k · Apache-2.0 · Dec 2026</sub>

**Pre-trained OpenVINO vision models with demos, downloader and accuracy checker.**

Repository of Intel and public pre-trained deep learning models prepared for OpenVINO inference, plus demo applications showing how to run them. It also ships a Model Downloader and other automation tools, and an Accuracy Checker for validating model accuracy. The README states the project is in maintenance mode as a source of models and points to OpenVINO Jupyter notebooks instead.

- **+** Includes both Intel-trained and public pre-trained model collections with indexed documentation
- **+** Model Downloader tool automates fetching models
- **+** Accuracy Checker validates model accuracy
- **+** Demos show end-to-end inference usage with OpenVINO
- **−** In maintenance mode as a source of models; README redirects to notebooks
- **−** Documentation links point to the 2023.0 OpenVINO docs
- **−** No tagged release published
- **−** Tied to the OpenVINO runtime; not a general-purpose model hub

<sub>Needs OpenVINO Toolkit · Models: OpenVINO · [Repo](https://github.com/openvinotoolkit/open_model_zoo) · [📖 Docs ↗](https://docs.openvino.ai/2023.0/model_zoo.html) · [🌐 Site ↗](https://docs.openvino.ai/2023.0/index.html) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/open-model-zoo/)</sub>

<a name="matrix-game"></a>
### #&#8288;54 [matrix-game](https://github.com/skyworkai/matrix-game) <sub>score [55](../README.md#-how-we-rank "Score 55/100. Adoption: popular (51) · Freshness: active (100) · Maintenance: patchy (31) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.1k · MIT · Oct 2026</sub>

**Interactive world models that neural-render playable game scenes from an engine.**

Matrix-Game is Skywork AI's series of interactive world models. Version 4.0 keeps gameplay, physics and input in an executable game engine, while a causal few-step video model turns low-poly RGB frames and text prompts into detailed frames in streaming chunks. It ships weights for three scenes (Medieval Castle, Ancient Egypt, City Racing), game source and a browser demo.

- **+** Engine keeps game logic and physics separate from the neural renderer
- **+** Single-GPU inference paths for A100, RTX 5090, 5080 and 5070 Ti
- **+** Reports up to 67 FPS on RTX 5080 at 864x480, excluding video I/O
- **+** Weights, game assets and configs for three scenes on Hugging Face
- **−** Only three scenes: two third-person shooters and one racing game
- **−** Mixed licensing: v4 is Apache-2.0, older versions MIT, third-party assets differ
- **−** Real-time speeds are reported only on recent high-end NVIDIA GPUs
- **−** No Docker setup; install steps live in a subdirectory README

<sub>GPU required · Needs Hugging Face model weights and game assets, SageAttention (optional) · Models: Matrix-Game 4.0 fps-castle, Matrix-Game 4.0 fps-egypt, Matrix-Game 4.0 driving_game · [Repo](https://github.com/skyworkai/matrix-game) · [🌐 Site ↗](https://matrix-game-v4-0.github.io/page/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/matrix-game/)</sub>

<a name="spleeter"></a>
### #&#8288;55 [spleeter](https://github.com/deezer/spleeter) <sub>score [54](../README.md#-how-we-rank "Score 54/100. Adoption: widely used (94) · Freshness: recent (70) · Maintenance: weak (18) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 29k · MIT · Oct 2026</sub>

**Pretrained TensorFlow models that split music into vocals, drums, bass and other stems.**

Spleeter is Deezer's music source separation library, usable as a CLI (`spleeter separate`) or a Python API. It ships pretrained 2-stem (vocals/accompaniment), 4-stem and 5-stem (adds piano) models, and includes training code if you have a dataset of isolated sources. The README claims 4-stem separation about 100x faster than real-time on a GPU.

- **+** Pretrained 2, 4 and 5-stem models work out of the box from one CLI command
- **+** Usable as a CLI, a Python library or a Docker image
- **+** Trainable on your own isolated-source dataset
- **+** Stated 100x faster than real-time for 4 stems on GPU; GPU is optional
- **−** Last release was 2021-09-03 and it depends on TensorFlow
- **−** Known Apple M1 issues needing a workaround; Windows `spleeter` shortcut can fail
- **−** Needs ffmpeg and libsndfile installed separately; conda no longer recommended
- **−** Faster, higher-quality processing is sold as the separate Spleeter Pro

<sub>GPU optional · Docker · Needs ffmpeg, libsndfile, TensorFlow · Models: spleeter:2stems, spleeter:4stems, spleeter:5stems · [Repo](https://github.com/deezer/spleeter) · [▶️ Demo ↗](https://colab.research.google.com/github/deezer/spleeter/blob/master/spleeter.ipynb) · [📖 Docs ↗](https://github.com/deezer/spleeter/wiki/1.-Installation) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/spleeter/)</sub>

<a name="unilm"></a>
### #&#8288;56 [unilm](https://github.com/microsoft/unilm) <sub>score [54](../README.md#-how-we-rank "Score 54/100. Adoption: widely used (91) · Freshness: recent (70) · Maintenance: weak (20) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 22k · MIT · Dec 2026</sub>

**Microsoft research code and weights for pre-trained text, vision, speech and document AI.**

A monorepo of Microsoft Research projects on large-scale self-supervised pre-training across languages, vision, speech and multimodal tasks. Each subdirectory holds code and checkpoints for a separate model family, including UniLM, MiniLM, BEiT, LayoutLM, WavLM, TrOCR, VALL-E, Kosmos and E5. It is a research collection, not a single installable tool.

- **+** Covers text, vision, speech and document models in one repo, from UniLM to Kosmos-2.5
- **+** Document AI line (LayoutLM v1-v3, LayoutXLM, DiT, TrOCR) has pretrained models and code
- **+** MIT license
- **+** Some models have hosted demos, such as TextDiffuser-2 and DiT on Hugging Face Spaces
- **−** Not one library: each subfolder has its own setup, dependencies and README
- **−** Last tagged release is May 2024, and most listed model releases date from 2021-2023
- **−** Top-level README is a news and paper index with little install or usage guidance

<sub>Models: PyTorch, Hugging Face Transformers · [Repo](https://github.com/microsoft/unilm) · [▶️ Demo ↗](https://huggingface.co/spaces/JingyeChen22/TextDiffuser-2) · [🌐 Site ↗](https://aka.ms/GeneralAI) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/unilm/)</sub>

<a name="map-anything"></a>
### #&#8288;57 [map-anything](https://github.com/facebookresearch/map-anything) <sub>score [54](../README.md#-how-we-rank "Score 54/100. Adoption: popular (61) · Freshness: active (100) · Maintenance: weak (18) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.3k · Apache-2.0 · Dec 2026</sub>

**Feed-forward transformer for metric 3D reconstruction from images and optional geometry.**

MapAnything is a Meta and CMU research framework whose single transformer regresses metric 3D geometry, camera poses and intrinsics from images, with optional calibration, depth or poses as extra inputs. One model covers over 12 tasks, including multi-view stereo, monocular depth and depth completion. The repo also has data processing, training, benchmarking and profiling code, plus wrappers for VGGT, DUSt3R, MASt3R and Pi3.

- **+** Accepts any mix of images, intrinsics, depth and poses per view in one model
- **+** Unified wrappers run VGGT, DUSt3R, MASt3R, Pi3 and DA3 through one interface
- **+** Exports to COLMAP format; Gradio and Rerun demos included
- **+** Includes training and benchmarking code; an Apache 2.0 weights variant exists
- **−** Default facebook/map-anything weights are not the Apache 2.0 variant
- **−** Memory-efficient mode is quoted at up to 2000 views on 140 GB
- **−** Weights download from Hugging Face on first run, needing internet or a warm cache
- **−** PyTorch and CUDA versions are not pinned, so setup is left to the user

<sub>GPU optional · Needs PyTorch, Hugging Face Hub, conda, Hydra, Rerun, Gradio · Models: facebook/map-anything, facebook/map-anything-apache, VGGT, DUSt3R, MASt3R · [Repo](https://github.com/facebookresearch/map-anything) · [▶️ Demo ↗](https://huggingface.co/spaces/facebook/map-anything) · [🌐 Site ↗](https://map-anything.github.io/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/map-anything/)</sub>

<a name="glm-v"></a>
### #&#8288;58 [glm-v](https://github.com/zai-org/glm-v) <sub>score [54](../README.md#-how-we-rank "Score 54/100. Adoption: known (43) · Freshness: active (100) · Maintenance: patchy (37) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.4k · Apache-2.0 · Nov 2026</sub>

**Open-weight GLM-4.6V, 4.5V and 4.1V vision-language models with examples.**

Repository for Zhipu/Z.ai's GLM-4.6V, GLM-4.5V and GLM-4.1V vision-language models, linking weights on Hugging Face and ModelScope (including FP8 and GGUF variants). It adds example code for GUI agents, a desktop chat helper, a VLM reward system, and LLaMA-Factory fine-tuning notes. The maintainers state the repo is no longer maintained as of 2026/09/02.

- **+** Covers 106B GLM-4.6V, 9B GLM-4.6V-Flash and 9B GLM-4.1V-9B-Thinking checkpoints
- **+** GLM-4.6V offers native multimodal function calling and 128K context
- **+** Serving supported in SGLang, vLLM and Transformers; GGUF and FP8 weights available
- **+** Includes bounding-box grounding, GUI agent examples and Midscene.js demos
- **−** Repository declared unmaintained as of 2026/09/02; newer work moved to the GLM-5 repo
- **−** No tagged releases; weights live on external hosts
- **−** Known issues: repetitive thinking, weak text-only QA, counting errors

<sub>Needs SGLang, vLLM, Transformers, LLaMA-Factory · Models: GLM-4.6V, GLM-4.6V-FP8, GLM-4.6V-Flash, GLM-4.5V, GLM-4.5V-FP8 · [Repo](https://github.com/zai-org/glm-v) · [▶️ Demo ↗](https://huggingface.co/spaces/zai-org/GLM-4.5V-Demo-App) · [📖 Docs ↗](https://arxiv.org/abs/2507.01006) · [🌐 Site ↗](https://z.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/glm-v/)</sub>

<a name="d-fine"></a>
### #&#8288;59 [d-fine](https://github.com/peterande/d-fine) <sub>score [53](../README.md#-how-we-rank "Score 53/100. Adoption: popular (55) · Freshness: active (100) · Maintenance: weak (23) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.5k · Apache-2.0 · Dec 2026</sub>

**Real-time DETR object detector with COCO and Objects365 checkpoints.**

Official PyTorch implementation of D-FINE, a real-time DETR-style object detector that treats box regression as fine-grained distribution refinement with self-distillation. It ships five sizes (N to X, 4M to 62M parameters) with training, testing and fine-tuning configs for COCO, Objects365 and custom COCO-format datasets. The N model reports 42.8 AP on COCO and the X model 55.8 AP, or 59.3 AP with Objects365 pretraining.

- **+** Five model sizes, N to X, with COCO AP from 42.8 to 55.8
- **+** Latency listed per model on a T4 with TensorRT 10.4.0, fp16
- **+** Configs and commands for fine-tuning on custom COCO-format datasets
- **+** Checkpoints and training logs published for every listed model
- **−** Objects365-trained checkpoints may not be cleared for commercial use
- **−** Training commands assume a 4-GPU torchrun setup
- **−** Object detection only, no segmentation or language features
- **−** Objects365 data prep needs several manual remap and resize steps

<sub>GPU required · Docker · Needs PyTorch, conda, Python 3.11.9, TensorRT (for latency benchmarks) · Models: D-FINE N/S/M/L/X (HGNetv2), COCO, Objects365, custom COCO-format datasets · [Repo](https://github.com/peterande/d-fine) · [▶️ Demo ↗](https://huggingface.co/spaces/developer0hye/D-FINE) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/d-fine/)</sub>

<a name="luka0x12-lyra"></a>
### #&#8288;60 [luka0x12/lyra](https://github.com/luka0x12/lyra) <sub>score [53](../README.md#-how-we-rank "Score 53/100. Adoption: known (35) · Freshness: active (100) · Maintenance: patchy (42) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.1k · Apache-2.0 · Dec 2026</sub>

**326M-parameter language model with a training pipeline.**

Lyra is a decoder-only Transformer pretrained on 6.4 billion tokens using one NVIDIA RTX 3060 Ti with 8 GB VRAM and 32 GB system RAM. The Python repo includes streaming data preparation, pretraining, supervised fine-tuning, and a terminal chat client for the instruction-tuned weights.

- **+** Base and instruction-tuned weights are available separately on Hugging Face.
- **+** The pretraining data builder streams data into crash-safe memory maps.
- **+** Supervised fine-tuning uses length-bucketed batches and assistant-only loss masking.
- **−** The CC BY-NC 4.0 weights cannot be used in commercial products.
- **−** The supplied interactive chat client runs only in a terminal.

<sub>Needs torch, sentencepiece, safetensors, numpy · Models: Lyra-326M-base, Lyra-326M-Instruct · [Repo](https://github.com/luka0x12/lyra) · [📖 Docs ↗](https://github.com/luka0x12/lyra/blob/d59f7deba59ae251f1dc306d4053166761fab1fa/docs/architecture.md) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/luka0x12-lyra/)</sub>

<a name="tabicl"></a>
### #&#8288;61 [tabicl](https://github.com/soda-inria/tabicl) <sub>score [53](../README.md#-how-we-rank "Score 53/100. Adoption: niche (21) · Freshness: active (100) · Maintenance: fair (54) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.6k · custom license · Dec 2026</sub>

**Pretrained transformer for tabular classification and regression.**

TabICLv2 uses labeled rows as context for classification and regression through a scikit-learn interface, without hyperparameter tuning. The README reports fitting and predicting on 50,000 samples with 100 features in under 10 seconds on an NVIDIA H100. The repository includes multi-GPU fine-tuning and three-stage pre-training recipes.

- **+** Built-in preprocessing encodes categorical columns and imputes missing numeric values.
- **+** CPU and disk offloading let inference handle datasets with hundreds of thousands of rows.
- **+** KV caching speeds up repeated predictions on the same training data.
- **−** Runtime grows quadratically with the number of training rows at fixed feature count.
- **−** Accuracy can degrade on datasets with far more than 100 features.
- **−** KV caching increases memory use.

<sub>GPU optional · Needs PyTorch · Models: TabICLv2 (.ckpt), TabICLv1.1 (.ckpt, classification only), TabICLv1 (.ckpt, classification only) · [Repo](https://github.com/soda-inria/tabicl) · [📖 Docs ↗](https://tabicl.readthedocs.io/en/latest/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/tabicl/)</sub>

<a name="moss"></a>
### #&#8288;62 [moss](https://github.com/openmoss/moss) <sub>score [52](../README.md#-how-we-rank "Score 52/100. Adoption: widely used (83) · Freshness: active (91) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 12k · Apache-2.0 · Sep 2026</sub>

**Bilingual Chinese-English 16B chat model with plugins, data and fine-tuning code.**

MOSS-003 is a 16B-parameter Chinese/English conversational language model from Fudan University, released as base, SFT and plugin-tuned checkpoints on Hugging Face. The repo includes the roughly 1.1M-dialogue SFT data, Transformers inference examples, GPTQ int4/int8 variants and fine-tuning code. The plugin variant calls web search, calculator, equation solver and text-to-image through a text command format.

- **+** Int4 checkpoints run on one GPU at about 12GB VRAM for a single turn
- **+** Releases SFT conversation data, including about 300k plugin-augmented dialogues
- **+** Plugin model emits explicit Search/Calculate/Solve/Text2Image commands you wire up yourself
- **+** Includes both single-GPU and multi-GPU (accelerate) inference examples
- **−** Model weights are AGPL-3.0 and data is CC BY-NC 4.0, unlike the Apache-2.0 code
- **−** FP16 needs about 31GB to load and 81GB at the 2048-token maximum
- **−** Quantized models run on a single card only and need triton, so Linux or WSL only
- **−** Preference-tuned moss-moon-003 models are listed as coming soon, not released

<sub>GPU required · Needs PyTorch, transformers, accelerate, triton (quantized models), conda · Models: moss-moon-003-base, moss-moon-003-sft, moss-moon-003-sft-plugin, GPTQ int4, GPTQ int8 · [Repo](https://github.com/openmoss/moss) · [🌐 Site ↗](https://txsun1997.github.io/blogs/moss.html) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/moss/)</sub>

<a name="moss-tts"></a>
### #&#8288;63 [moss-tts](https://github.com/openmoss/moss-tts) <sub>score [52](../README.md#-how-we-rank "Score 52/100. Adoption: popular (63) · Freshness: active (100) · Maintenance: weak (11) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.5k · Apache-2.0 · Nov 2026</sub>

**Open-weight TTS model family for cloning, dialogue, realtime speech and sound effects.**

MOSS-TTS is a family of open-weight speech and sound generation models from MOSI.AI and OpenMOSS, built on the MossTTSDelay, MossTTSLocal and MossTTSRealtime architectures. It covers long-form multilingual TTS with voice cloning (31 languages in v1.5), multi-speaker dialogue, voice design from text prompts, realtime synthesis at 180 ms TTFB, and sound effects. The repo has inference code, fine-tuning tutorials, and llama.cpp/ONNX, SGLang-Omni and vLLM-Omni backends.

- **+** Covers cloning, dialogue, voice design, realtime and sound effects, from ~100M to 8B parameters
- **+** Torch-free path via llama.cpp GGUF weights plus ONNX codec; 8B fits on 8 GB GPUs
- **+** Serving via SGLang-Omni (OpenAI-compatible /v1/audio/speech), vLLM-Omni and mlx-audio
- **+** Fine-tuning tutorials for the Delay, Local and Realtime architectures
- **−** Separate checkpoints on different architectures; no single unified entry point
- **−** 8B flagship models need a sizable GPU; CPU use means the separate MOSS-TTS-Nano
- **−** No release tags and no Docker or compose files in the repo
- **−** Several components live in other repos (TTSD, Nano, llama.cpp fork, tokenizer)

<sub>GPU optional · Needs PyTorch, Hugging Face Transformers, FlashAttention 2 (optional), llama.cpp (optional), ONNX Runtime (optional) · Models: MOSS-TTS-v1.5 (8B), MOSS-TTS-Local-Transformer-v1.5 (4B), MOSS-TTSD-v1.0, MOSS-VoiceGenerator, MOSS-TTS-Realtime · [Repo](https://github.com/openmoss/moss-tts) · [▶️ Demo ↗](https://huggingface.co/spaces/OpenMOSS-Team/MOSS-TTS) · [🌐 Site ↗](https://mosi.cn/#models) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/moss-tts/)</sub>

<a name="hunyuan3d-1"></a>
### #&#8288;64 [hunyuan3d-1](https://github.com/tencent-hunyuan/hunyuan3d-1) <sub>score [52](../README.md#-how-we-rank "Score 52/100. Adoption: popular (56) · Freshness: active (100) · Maintenance: weak (16) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.5k · custom license · Nov 2026</sub>

**Text-to-3D and image-to-3D mesh generation from multi-view diffusion.**

Hunyuan3D-1.0 generates textured 3D meshes from a text prompt or a single image. It runs a multi-view diffusion model, then a sparse-view reconstruction model, with Hunyuan-DiT handling text-to-image. Lite and standard variants ship with a CLI and a Gradio demo; the README cites about 10 s (lite) and 25 s (standard) per mesh.

- **+** Accepts text or image input, with bilingual Chinese and English prompts
- **+** Lite and standard variants; split-module scripts fit 10-16 GB GPUs
- **+** Includes CLI, Gradio demo, texture mapping and optional texture baking
- **+** Checkpoints on Hugging Face plus a hosted demo space
- **−** Needs 30 GB VRAM for standard, 22 GB for lite; --save_memory slows inference
- **−** Heavy install: CUDA 12.1 PyTorch, pytorch3d, nvdiffrast and a dust3r checkout
- **−** Baking depends on DUSt3R under CC BY-NC-SA 4.0, so non-commercial only
- **−** Gradio demo has no auth; pinned torch 2.6.0 has a known CVE

<sub>GPU required · Needs PyTorch (CUDA 12.1), pytorch3d, nvdiffrast, DUSt3R, Hunyuan-DiT weights, huggingface-cli · Models: Hunyuan3D-1 lite, Hunyuan3D-1 std, Hunyuan3D-1 svrm, HunyuanDiT-v1.1-Diffusers-Distilled · port 8080 · [Repo](https://github.com/tencent-hunyuan/hunyuan3d-1) · [▶️ Demo ↗](https://huggingface.co/spaces/Tencent/Hunyuan3D-1) · [🌐 Site ↗](http://3d-models.hunyuan.tencent.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/hunyuan3d-1/)</sub>

<a name="volotat-mini-agi"></a>
### #&#8288;65 [volotat/mini-agi](https://github.com/volotat/mini-agi) <sub>score [52](../README.md#-how-we-rank "Score 52/100. Adoption: niche (15) · Freshness: active (100) · Maintenance: fair (58) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.4k · MIT · Dec 2026</sub>

**Byte-level language model that trains continually on one consumer GPU.**

mini-AGI is an experimental byte-level language model that trains from scratch and keeps learning from a single data stream. Expert weights live as files on disk and are paged onto the GPU, so parameter count is bounded by disk rather than VRAM. The architecture is two dense prelude blocks plus one recurrent mixture-of-experts block applied up to 24 times with learned halting. The author describes it as toy-level.

- **+** Trains end to end on one 8 GB GPU; README targets 6 GB minimum
- **+** Byte-level input of 256 values, so no tokenizer is needed
- **+** Experts stored on disk and paged in, so size is limited by free disk
- **+** Undertrained weights on Hugging Face and full sample history in the repo
- **−** Toy-level quality: samples show repetition loops and incoherent code and chat output
- **−** Final weights not published; first corpus pass needs weeks more
- **−** Writes about 28.6 characters per second in the sample log
- **−** No Docker setup or packaged serving API mentioned

<sub>GPU required · Models: byte-level (256 values), mixture of experts, 32 resident, top-8 routing · [Repo](https://github.com/volotat/mini-agi) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/volotat-mini-agi/)</sub>

<a name="mamba"></a>
### #&#8288;66 [mamba](https://github.com/state-spaces/mamba) <sub>score [51](../README.md#-how-we-rank "Score 51/100. Adoption: widely used (89) · Freshness: recent (78) · Maintenance: weak (4) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 19k · Apache-2.0 · Jul 2026</sub>

**Reference PyTorch code for Mamba, Mamba-2 and Mamba-3 state space models.**

Official implementation of the Mamba selective state space architecture, with Mamba, Mamba-2 and Mamba-3 blocks as PyTorch modules and CUDA kernels for the selective scan. It includes a sample language model backbone, generation and benchmark scripts, and pointers to pretrained 130M to 2.8B checkpoints on Hugging Face.

- **+** Official code from the authors for Mamba, Mamba-2 and Mamba-3 blocks
- **+** Pretrained checkpoints from 130M to 2.8B, auto-downloaded by the generation script
- **+** Includes lm-evaluation-harness commands to reproduce paper zero-shot results
- **+** Drop-in Mamba, Mamba2 and Mamba3 modules for your own PyTorch networks
- **−** Linux only; GPU use needs NVIDIA with CUDA 11.6+, AMD needs extra setup
- **−** Pretrained models are base models only, no instruction tuning
- **−** CUDA selective scan is opt-in and may compile locally with --no-build-isolation
- **−** Research code: no model server or chat interface included

<sub>GPU required · Needs PyTorch 1.12+, Python 3.10+, CUDA 11.6+, causal-conv1d (optional), lm-evaluation-harness (for evals) · Models: Mamba, Mamba-2, Mamba-3, Hugging Face checkpoints (state-spaces) · [Repo](https://github.com/state-spaces/mamba) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/mamba/)</sub>

<a name="totalsegmentator"></a>
### #&#8288;67 [totalsegmentator](https://github.com/wasserth/totalsegmentator) <sub>score [51](../README.md#-how-we-rank "Score 51/100. Adoption: popular (53) · Freshness: recent (70) · Maintenance: patchy (37) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.3k · Apache-2.0 · Nov 2026</sub>

**nnU-Net based segmentation of anatomical structures in CT and MR images.**

TotalSegmentator is a Python command-line tool and package that segments anatomical structures in CT and MR volumes, built on nnU-Net. The default `total` task covers 117 classes on CT and `total_mr` covers 50 on MR, with many additional subtasks. It accepts NIfTI files or DICOM folders and can output DICOM-SEG or RTSTRUCT.

- **+** 117 CT classes and 50 MR classes in default tasks, plus dozens of subtasks
- **+** Runs on CPU, CUDA GPU or Apple MPS, with --fast and --roi_subset to cut cost
- **+** Accepts NIfTI or DICOM input; outputs NIfTI, DICOM-SEG or RTSTRUCT, plus volume statistics
- **+** Training data partly public: 1228 CT and 616 MR subjects on Zenodo
- **−** Not a medical device and not intended for clinical use
- **−** Many tasks (heart chambers, tissue types, appendicular bones) need a license; commercial use is paid
- **−** Several subtasks trained on small datasets and flagged as less robust
- **−** CPU runs are slow without --fast or --roi_subset

<sub>GPU optional · Docker · Needs Python >= 3.10, PyTorch >= 2.0.0, nnU-Net · Models: nnU-Net, CT, MR, NIfTI, DICOM · [Repo](https://github.com/wasserth/totalsegmentator) · [▶️ Demo ↗](https://totalsegmentator.com/) · [🌐 Site ↗](https://totalsegmentator.com/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/totalsegmentator/)</sub>

<a name="magenta-realtime"></a>
### #&#8288;68 [magenta-realtime](https://github.com/magenta/magenta-realtime) <sub>score [51](../README.md#-how-we-rank "Score 51/100. Adoption: known (40) · Freshness: active (100) · Maintenance: patchy (31) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.3k · Apache-2.0 · Dec 2026</sub>

**Open-weights real-time music generation model with Python and C++ inference.**

Magenta RealTime 2 is an open-weights music generation model that streams audio from text prompts. It ships a Python library (JAX and MLX backends), a C++ inference engine for Apple Silicon, and example apps including an AUv3 DAW plugin and a standalone macOS app. Two sizes are provided: mrt2_small (230M parameters) and mrt2_base (2.4B).

- **+** mrt2_small streams in real time on any Apple Silicon Mac, including M1 Air
- **+** Includes AUv3 plugin, standalone macOS app and C++ engine, not only weights
- **+** Two model sizes: 230M and 2.4B parameters
- **+** Python CLI (mrt) handles model download and generation
- **−** Real-time streaming is Apple Silicon only; NVIDIA GPUs run offline inference only
- **−** mrt2_base real-time needs a Pro Max-class chip; M2 Pro and M1 Pro fall short
- **−** Fine-tuning is not yet supported; listed as a future update
- **−** Prebuilt apps and plugins are hosted outside the repo

<sub>GPU optional · Needs uv, Python 3.12, CMake <3.28 (C++ build), MLX or JAX · Models: mrt2_small (230M), mrt2_base (2.4B), MLX, JAX · [Repo](https://github.com/magenta/magenta-realtime) · [📖 Docs ↗](https://magenta.github.io/magenta-realtime/) · [🌐 Site ↗](https://magenta.withgoogle.com/mrt2) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/magenta-realtime/)</sub>

<a name="wemm-embedding"></a>
### #&#8288;69 [wemm-embedding](https://github.com/tencent/wemm-embedding) <sub>score [51](../README.md#-how-we-rank "Score 51/100. Adoption: known (34) · Freshness: active (100) · Maintenance: patchy (36) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.0k · custom license · Dec 2026</sub>

**Multimodal embedding models for text, images, video and documents.**

WeMM-Embedding is a family of 2B, 4B and 9B embedding models from Tencent's WeChat Vision team. They map text, images, video, visual documents and interleaved inputs into one vector space, taken from the last hidden state at an `<embedding>` token and L2-normalized. The repo has Transformers and Sentence Transformers examples, vLLM and SGLang serving scripts, and MMEB-v3 evaluation code.

- **+** Matryoshka dimensions from 64 up to 2048, 2560 or 4096; 2B at 256 dims keeps 98.7% of score
- **+** One vector space for text, image, video, visual documents and interleaved inputs
- **+** Reports MMEB-v2 average of 77.9 (2B) to 80.6 (9B), above the listed baselines
- **+** Serving via vLLM 0.27.0 or SGLang 0.5.9, plus Sentence Transformers support
- **−** No audio input; audio tasks score 0.0 in the MMEB-v3 table
- **−** Pinned to transformers==5.2.0; newer versions may preprocess differently
- **−** SGLang serving needs a video patch script run before launch
- **−** Benchmark numbers are self-reported from the tech report; no independent results shown

<sub>GPU required · Docker + Compose · Needs PyTorch, transformers==5.2.0, qwen-vl-utils 0.0.14, vLLM 0.27.0 or SGLang 0.5.9 (serving) · Models: WeMM-Embedding-2B, WeMM-Embedding-4B, WeMM-Embedding-9B, Hugging Face Transformers · [Repo](https://github.com/tencent/wemm-embedding) · [🌐 Site ↗](https://tencent.github.io/WeMM-Embedding/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/wemm-embedding/)</sub>

<a name="medgemma"></a>
### #&#8288;70 [medgemma](https://github.com/google-health/medgemma) <sub>score [51](../README.md#-how-we-rank "Score 51/100. Adoption: niche (28) · Freshness: active (100) · Maintenance: patchy (42) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.8k · Apache-2.0 · Dec 2026</sub>

**Notebooks for running Google's MedGemma medical text and image models.**

Companion repository for MedGemma, Gemma 3 variants trained on medical text and images, in a 4B multimodal and a 27B text-only size. The 4B model uses a SigLIP image encoder pre-trained on de-identified chest X-rays, dermatology, ophthalmology and histopathology images. The repository holds example notebooks; weights are distributed through Hugging Face and Vertex AI Model Garden.

- **+** Covers both multimodal (4B) and text-only (27B) medical variants
- **+** Image encoder pre-trained on chest X-ray, dermatology, ophthalmology and histopathology data
- **+** Repository code is Apache-2.0, with notebooks, model card and developer docs
- **+** Weights available on Hugging Face and Vertex AI Model Garden
- **−** Model weights use the Health AI Developer Foundations License, not Apache-2.0
- **−** Repository is mostly notebooks; no server, API or packaged runtime
- **−** No releases published; the manuscript link is still marked as coming
- **−** Benchmarks are described only in general terms, with no numbers

<sub>Needs Hugging Face, Vertex AI Model Garden · Models: MedGemma 4B multimodal, MedGemma 27B text-only · [Repo](https://github.com/google-health/medgemma) · [📖 Docs ↗](https://developers.google.com/health-ai-developer-foundations/medgemma/get-started) · [🌐 Site ↗](https://huggingface.co/collections/google/medgemma-release) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/medgemma/)</sub>

<a name="ernie"></a>
### #&#8288;71 [ernie](https://github.com/paddlepaddle/ernie) <sub>score [50](../README.md#-how-we-rank "Score 50/100. Adoption: popular (75) · Freshness: recent (70) · Maintenance: weak (22) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 7.7k · Apache-2.0 · Nov 2026</sub>

**Open-weight ERNIE 4.5 multimodal MoE models with ERNIEKit fine-tuning tools.**

Baidu's ERNIE 4.5 repository covers ten open-weight models: MoE LLMs (300B-A47B, 21B-A3B), vision-language MoE models (424B-A47B, 28B-A3B) and a 0.3B dense model. It ships ERNIEKit, a PaddlePaddle toolkit for SFT, DPO, LoRA and QAT with CLI and WebUI. Inference is handled by the separate FastDeploy project, which provides an OpenAI-compatible server.

- **+** Apache-2.0 weights across 10 variants, from 0.3B dense to 424B MoE
- **+** ERNIEKit covers SFT, DPO, LoRA variants and QAT with CLI and WebUI
- **+** VL models support thinking and non-thinking modes; 128K context window
- **+** Cookbook notebooks with Gradio demos for chat, search, RAG, OCR and fine-tuning
- **−** Training and inference depend on PaddlePaddle rather than PyTorch-native tooling
- **−** Inference lives in a separate project, FastDeploy, so setup spans two repos
- **−** Training for the ERNIE-4.5-VL base and 424B models was listed as coming soon
- **−** Post-training quantization (PTQ) is marked work in progress; last release was June 2025

<sub>GPU required · Docker · Needs PaddlePaddle, FastDeploy, Hugging Face CLI · Models: ERNIE-4.5-300B-A47B, ERNIE-4.5-21B-A3B, ERNIE-4.5-VL-424B-A47B, ERNIE-4.5-VL-28B-A3B, ERNIE-4.5-0.3B · port 9904 · [Repo](https://github.com/paddlepaddle/ernie) · [📖 Docs ↗](https://github.com/PaddlePaddle/ERNIE/blob/HEAD/docs/erniekit.md) · [🌐 Site ↗](https://ernie.baidu.com/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/ernie/)</sub>

<a name="detoxify"></a>
### #&#8288;72 [detoxify](https://github.com/unitaryai/detoxify) <sub>score [50](../README.md#-how-we-rank "Score 50/100. Adoption: niche (15) · Freshness: active (100) · Maintenance: fair (53) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.3k · Apache-2.0 · Dec 2026</sub>

**Pretrained BERT, RoBERTa and XLM-R classifiers that score comment toxicity.**

Python package with trained models and training code for the three Jigsaw toxic comment challenges. Detoxify("original"), "unbiased" or "multilingual" takes a string or list of strings and returns per-label toxicity scores. Models are fine-tuned bert-base-uncased, roberta-base and xlm-roberta-base, with smaller Albert variants for original and unbiased.

- **+** Three models for different needs: original, bias-minimised unbiased, and multilingual across 7 languages
- **+** Small Albert variants (original-small, unbiased-small) with a modest AUC drop, e.g. 98.28 vs 98.64
- **+** Installs with pip and predicts in two lines; device selectable, defaults to CPU
- **+** Includes training configs, evaluation scripts and bias metric for retraining on Jigsaw data
- **−** Profanity alone tends to trigger a toxic label regardless of intent, per the README's own caveat
- **−** Scores trail Kaggle top ensembles, e.g. multilingual 92.11 vs 95.36
- **−** Multilingual model only supports English, French, Spanish, Italian, Portuguese, Turkish and Russian
- **−** Library only, no server or API; you wrap it yourself for deployment

<sub>GPU optional · Needs PyTorch, PyTorch Lightning, Hugging Face Transformers, Kaggle API (training only) · Models: bert-base-uncased, roberta-base, xlm-roberta-base, Albert (small variants) · [Repo](https://github.com/unitaryai/detoxify) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/detoxify/)</sub>

<a name="biodiversity"></a>
### #&#8288;73 [biodiversity](https://github.com/microsoft/biodiversity) <sub>score [49](../README.md#-how-we-rank "Score 49/100. Adoption: niche (6) · Freshness: active (94) · Maintenance: fair (63) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.1k · MIT · Nov 2026</sub>

**Index of Microsoft's SPARROW wildlife detection models, software and field hardware.**

Index repository for Microsoft AI for Good Lab's SPARROW ecosystem: MegaDetector camera-trap models, bioacoustic and aerial-imagery models, the Sparrow Engine inference runtime, and field hardware. It holds no runnable code of its own and links to separate repositories. PyTorch-Wildlife is now SPARROW Playground, and inference runs on Sparrow Engine (Rust, ONNX Runtime).

- **+** Covers camera-trap, bioacoustic and drone imagery models in one linked catalogue
- **+** Sparrow Engine ships a Python package, spe CLI, HTTP server and C library
- **+** Includes edge hardware (SPARROW, SPARROWmini) and receivers for Reconyx, e-mail and FTPS cameras
- **+** Project catalogue page maps common tasks to the right repository
- **−** Hub only; code, models and installs live in separate repositories
- **−** PytorchWildlife PyPI package ends at 1.3.1 and is unmaintained
- **−** MegaDetector-Sonar is listed as coming soon
- **−** Sparrow Comm is at v0.1.0 and Sparrow Engine at v0.1.32, so both are early

<sub>Models: ONNX Runtime · [Repo](https://github.com/microsoft/biodiversity) · [📖 Docs ↗](https://microsoft.github.io/Biodiversity/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/biodiversity/)</sub>

<a name="glm-4"></a>
### #&#8288;74 [glm-4](https://github.com/zai-org/glm-4) <sub>score [48](../README.md#-how-we-rank "Score 48/100. Adoption: popular (73) · Freshness: recent (80) · Maintenance: weak (8) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 7.1k · Apache-2.0 · Aug 2026</sub>

**Open-weight GLM-4 9B and 32B chat and reasoning models.**

Repository for the GLM-4-0414 model family from Z.ai (Zhipu): 9B and 32B chat, base and reasoning (GLM-Z1, Z1-Rumination) models, plus the earlier GLM-4-9B series. Weights are on Hugging Face and ModelScope, and the repo adds inference code and LoRA fine-tuning scripts. Support is merged upstream in vLLM, transformers and llama.cpp.

- **+** Chat, base and reasoning variants at 9B and 32B, Apache-2.0 licensed
- **+** Implementations merged upstream in vLLM, transformers and llama.cpp
- **+** Includes a single-GPU LoRA fine-tuning example for GLM-4-9B-0414
- **+** Native 32K context, extendable to 128K via documented YaRN rope_scaling config
- **−** GLM-4-9B-0414 lacks the agent tuning applied to the 32B model
- **−** Inputs beyond 32K need manual YaRN edits to config.json
- **−** SWE-bench Verified scores of 27-34% vary with the agent framework used
- **−** Repo holds model cards and scripts, not a ready serving stack

<sub>GPU required · Needs PyTorch, transformers, vLLM or llama.cpp (optional) · Models: GLM-4-9B-0414, GLM-Z1-9B-0414, GLM-4-32B-0414, GLM-4-32B-Base-0414, GLM-Z1-32B-0414 · [Repo](https://github.com/zai-org/glm-4) · [▶️ Demo ↗](https://chat.z.ai) · [🌐 Site ↗](https://bigmodel.cn) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/glm-4/)</sub>

<a name="pinto-model-zoo"></a>
### #&#8288;75 [pinto_model_zoo](https://github.com/pinto0309/pinto_model_zoo) <sub>score [48](../README.md#-how-we-rank "Score 48/100. Adoption: popular (64) · Freshness: recent (70) · Maintenance: weak (25) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.7k · MIT · Nov 2026</sub>

**Pre-converted vision models across TFLite, ONNX, OpenVINO, CoreML and more.**

A repository of models converted between frameworks, mostly image classification and other vision models such as face, person re-identification, gaze and attribute recognition. Formats include TensorFlow, TFLite (FP32/FP16/INT8), EdgeTPU, OpenVINO IR, CoreML, TF.js, TF-TRT and ONNX. The README links to the author's conversion tools, such as onnx2tf, and ONNX processing utilities.

- **+** Same model offered in many formats: TFLite, EdgeTPU, OpenVINO, CoreML, TF.js, TF-TRT, ONNX
- **+** Table lists per-model quantization variants (FP16, INT8, dynamic range, weight) and input sizes
- **+** Links to the author's conversion tools like onnx2tf and ONNX editing utilities
- **+** Edge-oriented models, including EdgeTPU and Raspberry Pi targets
- **−** Each model folder has its own license; source model terms apply, not MIT
- **−** Author states sample code to verify operation is largely skipped
- **−** Last release is 2023-11-30; repo has no tagged releases since
- **−** Early notes say MobileNetV3 and full integer quantization models do not return correctly

<sub>Models: TensorFlow, TFLite, EdgeTPU, OpenVINO, CoreML · [Repo](https://github.com/pinto0309/pinto_model_zoo) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/pinto-model-zoo/)</sub>

<a name="nba-machine-learning-sports-betting"></a>
### #&#8288;76 [nba-machine-learning-sports-betting](https://github.com/kyleskom/nba-machine-learning-sports-betting) <sub>score [47](../README.md#-how-we-rank "Score 47/100. Adoption: niche (30) · Freshness: active (100) · Maintenance: fair (61) · Agent-ready: none (0) (each out of 100, weighted). Penalty: no license. Click for how we rank.") · ⭐ 1.8k · no license · Nov 2026</sub>

**NBA game winner and over/under predictor using XGBoost and neural nets.**

Predicts NBA moneyline and totals outcomes from team stats (2007-08 onward) and sportsbook odds scraped from SBR, storing data in SQLite. It trains XGBoost, neural network and logistic regression models, then prints win probabilities, expected value and optional Kelly Criterion stake sizing for today's games. A small Flask app browses outputs.

- **+** Full pipeline in one repo: data pull, feature build, training and daily prediction
- **+** Fetches live odds from seven named sportsbooks, with manual odds entry as fallback
- **+** Outputs expected value and Kelly Criterion fractions, not just win probabilities
- **+** Backfill flags fill missing stats and odds by date or season
- **−** No license file, so reuse terms are unclear
- **−** NN training scripts use hard-coded dataset and model paths
- **−** Depends on scraped NBA endpoints and SBR odds, which can change or break
- **−** No Docker setup; requires Python 3.11 with TensorFlow installed manually

<sub>Needs Python 3.11, TensorFlow, XGBoost, SQLite, Flask, NBA stats endpoints, SBR odds data · Models: XGBoost, TensorFlow neural network, Logistic regression · [Repo](https://github.com/kyleskom/nba-machine-learning-sports-betting) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/nba-machine-learning-sports-betting/)</sub>

<a name="chinese-bert-wwm"></a>
### #&#8288;77 [chinese-bert-wwm](https://github.com/ymcui/chinese-bert-wwm) <sub>score [46](../README.md#-how-we-rank "Score 46/100. Adoption: popular (79) · Freshness: slowing (40) · Maintenance: patchy (33) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 10k · Apache-2.0 · Apr 2026</sub>

**Chinese BERT and RoBERTa checkpoints pre-trained with whole word masking.**

Pre-trained Chinese BERT-wwm, BERT-wwm-ext, RoBERTa-wwm-ext (base and large), RBT3 and RBTL3 checkpoints from HFL. Whole word masking uses LTP word segmentation so all characters of a word are masked together. Weights are TensorFlow checkpoints (Baidu Netdisk) and PyTorch weights on Hugging Face, loadable with BertTokenizer/BertModel; the README includes benchmark tables on CMRC 2018, DRCD, XNLI and others.

- **+** Hugging Face and PaddleHub loading, via BertTokenizer/BertModel with hfl/ model names
- **+** Includes 3-layer RBT3 (38M) and RBTL3 (61M) models for lower-cost inference
- **+** Benchmark tables report max and mean over 10 seeds on eight Chinese datasets
- **+** Same vocab and config as Google's Chinese BERT, so existing BERT code works unchanged
- **−** Pre-training code is not provided; the FAQ points to issue threads only
- **−** Released weights omit the MLM head, so masked-LM use needs further pre-training
- **−** Original checkpoints are TensorFlow; PyTorch needs conversion or the HF download
- **−** README is mostly Chinese, and the repo is a 2019-era encoder line, with a banner promoting newer LLM projects

<sub>GPU optional · Needs transformers, TensorFlow or PyTorch, PaddleHub (optional) · Models: BERT-wwm, BERT-wwm-ext, RoBERTa-wwm-ext, RoBERTa-wwm-ext-large, RBT3 · [Repo](https://github.com/ymcui/chinese-bert-wwm) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/chinese-bert-wwm/)</sub>

<a name="moondream"></a>
### #&#8288;78 [moondream](https://github.com/m87-labs/moondream) <sub>score [46](../README.md#-how-we-rank "Score 46/100. Adoption: popular (79) · Freshness: slowing (41) · Maintenance: patchy (33) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 10k · Apache-2.0 · Apr 2026</sub>

**Small vision language model for captioning, visual Q&A and object detection.**

Moondream is an open-weight vision language model that answers questions about images, writes captions and detects objects. It comes in two sizes: a 2B-parameter general model and a 0.5B model meant as a distillation target for edge devices. It can be run locally or through a hosted cloud service, with setup covered in the external quickstart docs.

- **+** Two sizes: 2B for general use, 0.5B for resource-constrained edge devices
- **+** Covers captioning, visual question answering and object detection in one model
- **+** Apache-2.0 license, with a hosted playground for trying it before installing
- **−** README gives no RAM, VRAM or latency figures
- **−** README has no install or run steps; it points to external docs
- **−** No Docker setup or tagged release in the repository
- **−** No benchmark results in the README

<sub>Models: Moondream 2B, Moondream 0.5B · [Repo](https://github.com/m87-labs/moondream) · [▶️ Demo ↗](https://moondream.ai/playground) · [📖 Docs ↗](https://moondream.ai/c/docs/quickstart) · [🌐 Site ↗](https://moondream.ai/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/moondream/)</sub>

<a name="deimv2"></a>
### #&#8288;79 [deimv2](https://github.com/intellindust-ai-lab/deimv2) <sub>score [46](../README.md#-how-we-rank "Score 46/100. Adoption: known (37) · Freshness: active (100) · Maintenance: weak (16) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.1k · custom license · Dec 2026</sub>

**Real-time object detector family built on DINOv3 and HGNetv2 backbones.**

DEIMv2 is a PyTorch object detection codebase with eight COCO-trained variants, from Atto (0.5M params, 23.8 AP) to X (50.3M params, 57.8 AP). The S, M, L and X models use DINOv3-derived backbones; the smaller ones use HGNetv2. It includes training, testing and fine-tuning via torchrun, custom COCO-format datasets, ONNX and TensorRT deployment tools, and Hugging Face checkpoints.

- **+** Eight sizes, from Atto at 0.8 GFLOPs to X at 57.8 COCO AP
- **+** S model reaches 50.9 AP with 9.7M params and 5.78 ms latency
- **+** Checkpoints, configs and logs published, plus Hugging Face weights
- **+** Custom datasets supported in COCO format via YAML config
- **−** Custom DEIMv2 License, not a standard OSI license
- **−** Object detection only; pose and segmentation are in EdgeCrafter
- **−** DINOv3 and distilled ViT backbones must be downloaded manually into ckpts/
- **−** No Docker setup; documented training uses multi-GPU torchrun

<sub>GPU required · Needs PyTorch 2.5.1 or 2.4.1, Python 3.11, DINOv3 checkpoints, onnx, onnxsim, TensorRT >= 10.6 for FP16 · Models: DEIMv2 Atto/Femto/Pico/N (HGNetv2), DEIMv2 S/M/L/X (DINOv3), COCO-format datasets, ONNX, TensorRT · [Repo](https://github.com/intellindust-ai-lab/deimv2) · [🌐 Site ↗](https://intellindust-ai-lab.github.io/projects/DEIMv2/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/deimv2/)</sub>

<a name="mage"></a>
### #&#8288;80 [mage](https://github.com/microsoft/mage) <sub>score [46](../README.md#-how-we-rank "Score 46/100. Adoption: niche (30) · Freshness: active (100) · Maintenance: weak (22) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.8k · MIT · Nov 2026</sub>

**Microsoft's 4B models for video understanding, image generation and computer use.**

Mage is a family of three 4B-parameter models: Mage-VL for image and video understanding with a proactive streaming gate, Mage-Flow for text-to-image generation and instruction-based editing, and Mage-VL-Cowork for GUI, code and terminal computer use. Weights are on Hugging Face, with code, a Python API, a CLI and a Gradio app in per-model directories. The README says the models are for research use only.

- **+** Three task-specific 4B models in one repo: understanding, generation/editing, computer use
- **+** Mage-Flow generates 512 to 2048 px at any aspect ratio, with 4-step Turbo variants
- **+** Mage-VL cuts visual tokens by over 75%, reporting up to 3.5x inference speedup
- **+** Mage-VL-Cowork reports 66.0% on OSWorld-Verified under a 50-step budget
- **−** Responsible AI section says research only, not for product or service deployment
- **−** Licenses differ per model: Apache-2.0 for VL and Cowork, MIT for Flow and ViT
- **−** Root README has no install steps; setup is split across three sub-READMEs
- **−** No Docker setup and no tagged release in the repository

<sub>Needs Hugging Face model weights, Qwen3-4B decoder (Mage-VL) · Models: Mage-VL 4B, Mage-ViT, Mage-VL-Cowork 4B, Mage-Flow 4B (Base, RL-aligned, Turbo), Mage-Flow-Edit 4B (Base, RL-aligned, Turbo) · [Repo](https://github.com/microsoft/mage) · [🌐 Site ↗](https://microsoft.github.io/Mage) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/mage/)</sub>

<a name="gamer"></a>
### #&#8288;81 [gamer](https://github.com/rainbowluocs/gamer) <sub>score [46](../README.md#-how-we-rank "Score 46/100. Adoption: niche (27) · Freshness: active (100) · Maintenance: weak (25) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.7k · Apache-2.0 · Nov 2026</sub>

**Vision-language-action model that plays games from screen input via keyboard and mouse.**

Gamer is a research release from miHoYo's Honkai AI team and university partners. It is a vision-language-action model that reads game screens and emits keyboard and mouse actions in 200 ms chunks, trained with continued pre-training, sparse-reasoning SFT and Temporal-Aware GRPO. The repository holds the paper summary, system prompt template, action format spec and demos; the Streaming-vLLM serving engine is not yet released.

- **+** Same screen-in, keyboard/mouse-out interface across games, with a documented 74-token action vocabulary
- **+** Reports Honkai: Star Rail results: 80.0% and 83.6% on side quests, 49.7% on minigames
- **+** Sparse reasoning and memory summaries let it run beyond a single context window
- **+** Apache-2.0 code and docs; model weights collected on Hugging Face
- **−** Streaming-vLLM serving engine is marked coming soon; its TODO item is unchecked
- **−** Repo has no runnable code, only prompt template, action format spec and docs
- **−** Quantitative results cover Honkai: Star Rail; other games are described only qualitatively
- **−** Third-party game assets are excluded from the Apache-2.0 license

<sub>Needs Streaming-vLLM (unreleased), GameScaling repo · Models: Qwen3-VL, Qwen3.5 dense and MoE · [Repo](https://github.com/rainbowluocs/gamer) · [🌐 Site ↗](https://mihoyo-gamer.github.io/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/gamer/)</sub>

<a name="trellis-2"></a>
### #&#8288;82 [trellis.2](https://github.com/microsoft/trellis.2) <sub>score [45](../README.md#-how-we-rank "Score 45/100. Adoption: widely used (85) · Freshness: recent (57) · Maintenance: weak (6) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 14k · MIT · Jun 2026</sub>

**Image-to-3D generator producing PBR-textured meshes from a 4B-parameter model.**

TRELLIS.2 is Microsoft's 4B-parameter image-to-3D model built on a sparse voxel representation called O-Voxel. It generates textured assets at 512³ to 1536³ resolution with base color, roughness, metallic and opacity, and exports GLB. The repo includes inference scripts, a web demo, shape-conditioned texturing, and full training code.

- **+** Handles open surfaces, non-manifold geometry and internal structures without iso-surface conversion
- **+** Reported H100 times: about 3s at 512³, 17s at 1024³, 60s at 1536³
- **+** Full training code and data toolkit included, plus shape-conditioned PBR texturing
- **+** MIT license for code and model; weights on Hugging Face with a hosted demo
- **−** Needs an NVIDIA GPU with at least 24GB memory; tested only on A100 and H100
- **−** Tested only on Linux; setup compiles CUDA packages and may be slow
- **−** GLB exports as OPAQUE; transparency must be wired up manually in 3D software
- **−** nvdiffrast and nvdiffrec dependencies carry separate license terms

<sub>GPU required · Needs CUDA Toolkit 12.4, PyTorch 2.6.0, Conda, flash-attn, nvdiffrast, nvdiffrec, CuMesh, FlexGEMM · Models: TRELLIS.2-4B · [Repo](https://github.com/microsoft/trellis.2) · [▶️ Demo ↗](https://huggingface.co/spaces/microsoft/TRELLIS.2) · [🌐 Site ↗](https://microsoft.github.io/TRELLIS.2) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/trellis-2/)</sub>

<a name="hrm"></a>
### #&#8288;83 [hrm](https://github.com/sapientinc/hrm) <sub>score [45](../README.md#-how-we-rank "Score 45/100. Adoption: widely used (83) · Freshness: slowing (33) · Maintenance: patchy (33) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 13k · Apache-2.0 · Mar 2026</sub>

**Reference code for a 27M-parameter recurrent reasoning model for puzzles and ARC.**

Training and evaluation code for the Hierarchical Reasoning Model, a recurrent architecture with a slow high-level module and a fast low-level module. It solves Sudoku-Extreme, 30x30 mazes and ARC-AGI tasks in a single forward pass, trained from scratch on about 1000 examples without pre-training or chain-of-thought data. Checkpoints for ARC-2, Sudoku and Maze are on Hugging Face.

- **+** 27M parameters, trained on about 1000 examples per task with no pre-training or CoT data
- **+** Published checkpoints for ARC-AGI-2, Sudoku 9x9 Extreme and Maze 30x30 Hard
- **+** Dataset builders and training commands included for ARC-1, ARC-2, Sudoku and Maze
- **+** Sudoku demo trains on one laptop GPU in about 10 hours (RTX 4070)
- **−** Task-specific puzzle solver, not a general-purpose language model or chat model
- **−** Needs CUDA 12.6 toolchain and FlashAttention built from source
- **−** Full ARC experiments assume 8 GPUs and about 24 hours of training
- **−** Experiment tracking assumes a Weights & Biases login; no Docker setup

<sub>GPU required · Needs PyTorch, CUDA 12.6, FlashAttention, Weights & Biases · Models: HRM 27M checkpoints (ARC-AGI-2, Sudoku-Extreme, Maze 30x30 Hard) · [Repo](https://github.com/sapientinc/hrm) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/hrm/)</sub>

<a name="uform"></a>
### #&#8288;84 [uform](https://github.com/unum-cloud/uform) <sub>score [45](../README.md#-how-we-rank "Score 45/100. Adoption: niche (12) · Freshness: recent (80) · Maintenance: fair (60) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.3k · Apache-2.0 · Dec 2026</sub>

**Byte-level multimodal embedding and reranker models with a PyTorch-free CUDA stack.**

UForm 4 is a family of tokenization-free encoders that map text, images, audio, video and code into shared embeddings, with truncatable vectors from 64 to 1024 dimensions and ColBERT-style late-interaction rerankers. The repository holds the full stack: custom CUDA kernels, a C++ trainer, GPU data loaders, and bindings for C, Python, Rust, JavaScript and Swift. It targets NVIDIA Hopper and Blackwell and uses no PyTorch, JAX or NCCL.

- **+** Training and inference carry no PyTorch, JAX or NCCL dependency
- **+** Truncatable embeddings at 64, 128, 256, 512 and 1024 dimensions
- **+** Byte-level input needs no tokenizer for text, images, video or audio
- **+** Bindings for C, Python, Rust, JavaScript and Swift
- **−** Training stack is tuned for Hopper and Blackwell; multi-GPU path relies on NVLink multimem
- **−** Reranker stores one vector per byte, about 1 MB per 4000-byte passage
- **−** Inputs are bounded to a 4096-element window
- **−** Last release is 2025-10-30, older than recent commits

<sub>GPU optional · Needs CUDA, cuDF, GPUDirect Storage · Models: Float8 E4M3, BFloat16, Float32 · [Repo](https://github.com/unum-cloud/uform) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/uform/)</sub>

<a name="mst"></a>
### #&#8288;85 [mst](https://github.com/caiyuanhao1998/mst) <sub>score [45](../README.md#-how-we-rank "Score 45/100. Adoption: niche (8) · Freshness: active (100) · Maintenance: patchy (44) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.1k · MIT · Dec 2026</sub>

**Toolbox for reconstructing hyperspectral images from compressed measurements.**

MST reconstructs hyperspectral images from compressed measurements using 12 learning-based algorithms and 3 model-based methods. The Python toolbox publishes pretrained weights and reconstruction results for simulated and real scenes. Separate Hugging Face demos cover compressed measurements and RGB-to-hyperspectral conversion.

- **+** Pretrained weights are available for MST, MST++, and CST.
- **+** Simulation benchmarks report PSNR, SSIM, parameter counts, and FLOPs.
- **+** Downloadable reconstructions cover simulated and real scenes.
- **−** Switching between compressed measurements and RGB inputs requires opening a separate hosted demo.
- **−** BIRNAT requires 2,122.66 GFLOPs per reconstruction in the simulation benchmark.

<sub>Needs Gradio (local demo) · Models: MST, MST++, CST, DAUHST, BiSRNet · [Repo](https://github.com/caiyuanhao1998/mst) · [▶️ Demo ↗](https://huggingface.co/spaces/CaiYuanhao/MST) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/mst/)</sub>

<a name="superpoint-transformer"></a>
### #&#8288;86 [superpoint_transformer](https://github.com/drprojects/superpoint_transformer) <sub>score [45](../README.md#-how-we-rank "Score 45/100. Adoption: niche (6) · Freshness: active (100) · Maintenance: patchy (45) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.1k · MIT · Nov 2026</sub>

**Models for segmenting large 3D point clouds.**

Superpoint Transformer groups 3D points into a hierarchy of regions and uses attention across scales to assign semantic labels. SuperCluster clusters those regions into object instances for panoptic segmentation, while EZ-SP uses a learned GPU partitioner to speed up semantic segmentation.

- **+** The 212k-parameter SPT reaches 76.0 mIoU on S3DIS 6-Fold.
- **+** SuperCluster segments an 18-million-point tile in 10.1 seconds on one GPU.
- **+** Pretrained SPT and SPT-nano weights cover S3DIS, KITTI-360 and DALES.
- **−** EZ-SP evaluation requires a separate partition checkpoint.
- **−** The November 2025 update introduced breaking changes that require migration from older versions.

<sub>GPU required · Needs Python 3.8+, PyTorch 2.2+, Lightning 2.2+, Hydra 1.3, Conda, CUDA 11.8 or 12.1 (tested), TorchSparse (optional) · Models: SPT, SPT-nano, SuperCluster, EZ-SP, .ckpt checkpoints · [Repo](https://github.com/drprojects/superpoint_transformer) · [📖 Docs ↗](https://github.com/drprojects/superpoint_transformer/blob/60ebf6eabe7b1b1fd0337277bbf2527ab3c7f7cc/docs/datasets.md) · [🌐 Site ↗](https://drprojects.github.io/superpoint-transformer-site) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/superpoint-transformer/)</sub>

<a name="deepresearch"></a>
### #&#8288;87 [deepresearch](https://github.com/alibaba-nlp/deepresearch) <sub>score [44](../README.md#-how-we-rank "Score 44/100. Adoption: widely used (90) · Freshness: quiet (22) · Maintenance: patchy (33) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 20k · Apache-2.0 · Feb 2026</sub>

**Open 30B-A3B web research agent model with ReAct inference scripts.**

Tongyi DeepResearch is a 30.5B-parameter mixture-of-experts model (3.3B active per token, 128K context) trained for long-horizon web information seeking. The repo provides inference scripts that run it in ReAct or an IterResearch-based Heavy mode, plus benchmark evaluation scripts. Weights are on HuggingFace and ModelScope, and the model is also on OpenRouter.

- **+** Open weights on HuggingFace and ModelScope, 128K context, 3.3B parameters active per token
- **+** Two inference modes: ReAct and a test-time-scaling Heavy mode
- **+** Includes evaluation scripts for agentic benchmarks such as BrowseComp and HLE
- **+** Can be called through OpenRouter without a local GPU
- **−** Needs several external API keys: Serper, Jina, an OpenAI-compatible endpoint, DashScope
- **−** Python interpreter tool requires a separate SandboxFusion endpoint
- **−** Research scripts, not a packaged app; no Docker or web UI
- **−** OpenRouter use requires editing react_agent.py; README gives no hardware requirements

<sub>GPU optional · Needs Serper, Jina, OpenAI-compatible API, DashScope, SandboxFusion · Models: Tongyi-DeepResearch-30B-A3B, OpenRouter · [Repo](https://github.com/alibaba-nlp/deepresearch) · [▶️ Demo ↗](https://huggingface.co/spaces/Alibaba-NLP/Tongyi-DeepResearch) · [🌐 Site ↗](https://tongyi-agent.github.io/blog/introducing-tongyi-deep-research/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/deepresearch/)</sub>

<a name="fara"></a>
### #&#8288;88 [fara](https://github.com/microsoft/fara) <sub>score [44](../README.md#-how-we-rank "Score 44/100. Adoption: popular (70) · Freshness: recent (75) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 6.3k · MIT · Jul 2026</sub>

**Open-weight models that operate web browsers from screenshots.**

Fara1.5 includes 4B, 9B, and 27B Qwen3.5-based models that use browser screenshots and conversation history to choose where to click, scroll, or type. The Python CLI drives a Playwright browser and connects to Microsoft Foundry or a self-hosted vLLM endpoint.

- **+** All three Fara1.5 sizes have downloadable weights on Hugging Face.
- **+** Run logs include per-step screenshots, actions, observations, and the outcome.
- **+** Models can ask for missing information and pause for approval before irreversible actions.
- **−** Fara1.5-27B achieved 40.2% outcome success on WebTailBench v1.5.
- **−** The benchmark reproduction guide covers the previous-generation Fara-7B evaluation pipeline.
- **−** A graphical interface requires a separate Magentic-UI setup.

<sub>GPU optional · Needs Python 3, Playwright, Microsoft Foundry or vLLM for model hosting · Models: Fara1.5-4B, Fara1.5-9B, Fara1.5-27B, Fara-7B (including GGUF variants) · [Repo](https://github.com/microsoft/fara) · [📖 Docs ↗](https://github.com/microsoft/fara/blob/676fe48d9813395e28d354bbcde42b9166437475/docs/eval_reproducibility.md) · [🌐 Site ↗](https://www.microsoft.com/en-us/research/articles/fara1-5-computer-use-agent/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/fara/)</sub>

<a name="sketch-code"></a>
### #&#8288;89 [sketch-code](https://github.com/ashnkumar/sketch-code) <sub>score [44](../README.md#-how-we-rank "Score 44/100. Adoption: popular (67) · Freshness: active (80) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 5.1k · MIT · Aug 2026</sub>

**CNN-LSTM model that turns hand-drawn wireframe images into HTML.**

SketchCode is a 2018 proof-of-concept that treats HTML as the caption of a wireframe image, using a CNN encoder and LSTM decoder trained on a 1,700-image synthetic dataset derived from pix2code. The repo has Python scripts to convert single images or folders to HTML, train from scratch or from pretrained weights, and score output with BLEU. The README says the code targets TensorFlow 1.x and Keras and is no longer maintained.

- **+** Ships pretrained weights and a download script for the 1,700-image dataset (342 MB)
- **+** CLI scripts cover single and batch conversion, training, and BLEU evaluation
- **+** Training can start from scratch or from pretrained weights, with optional Keras augmentation
- **+** MIT licensed, with a linked write-up of the approach
- **−** No longer maintained; targets TensorFlow 1.x and Keras of 2018
- **−** Only works on wireframes resembling the synthetic training set
- **−** No accuracy figures given; evaluation is a BLEU script only
- **−** Portions derive from Apache-2.0 pix2code, adding attribution terms beyond MIT

<sub>Needs Python 3, TensorFlow 1.x, Keras · Models: CNN encoder + LSTM decoder (Keras JSON + H5 weights) · [Repo](https://github.com/ashnkumar/sketch-code) · [📖 Docs ↗](https://medium.com/insight-data/automated-front-end-development-using-deep-learning-3169dd086e82) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/sketch-code/)</sub>

<a name="openseeface"></a>
### #&#8288;90 [openseeface](https://github.com/emilianavt/openseeface) <sub>score [44](../README.md#-how-we-rank "Score 44/100. Adoption: known (37) · Freshness: active (97) · Maintenance: weak (13) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.1k · BSD-2-Clause · Sep 2026</sub>

**Facial landmark tracking for avatar animation.**

OpenSeeFace uses MobileNetV3 models and ONNX Runtime to track 66 facial landmarks from a webcam or video file. It reports 30–60 fps for a single face on CPU and streams tracking data over UDP to Unity or another application.

- **+** UDP lets the tracker run on a separate PC without sending camera footage.
- **+** Windows release includes a tracker executable that runs without Python.
- **+** Unity components receive tracking data and visualize facial landmarks.
- **−** Expression detection requires collecting and calibrating examples for each user.
- **−** Higher frame rates can consume a full CPU core.
- **−** The tracker needs a separate application to render an avatar.

<sub>no GPU · Needs Python 3.6–3.9 for script use, ONNX Runtime, OpenCV, Pillow, NumPy · Models: ONNX · [Repo](https://github.com/emilianavt/openseeface) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/openseeface/)</sub>

<a name="hy-worldplay"></a>
### #&#8288;91 [hy-worldplay](https://github.com/tencent-hunyuan/hy-worldplay) <sub>score [44](../README.md#-how-we-rank "Score 44/100. Adoption: niche (24) · Freshness: active (100) · Maintenance: weak (23) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.6k · custom license · Nov 2026</sub>

**Streaming video world model controlled by keyboard and mouse camera actions.**

WorldPlay (HY-World 1.5) generates streaming 480P video from an image or text prompt. It predicts 16-frame chunks conditioned on camera actions (w/a/s/d, pitch and yaw) and rebuilds context memory from past chunks for geometric consistency. A distilled 4-step model reports 24 FPS. The repo has inference scripts, Hugging Face checkpoints on HunyuanVideo-1.5 (8B) and WAN (5B) backbones, training code and RL post-training.

- **+** Releases bidirectional, autoregressive, RL and 4-step distilled checkpoints plus training code
- **+** Pose-string camera control (w-3, right-1, d-4) or custom JSON trajectories
- **+** Lighter WAN-5B pipeline available for smaller-VRAM GPUs
- **+** Reports metrics against Gen3C, Matrix-Game-2.0 and GameCraft on short and long videos
- **−** Distilled inference needs 28 GB per GPU on 8 GPUs, or 72 GB on one
- **−** HunyuanVideo pipeline needs gated FLUX.1-Redux-dev access and several encoder downloads
- **−** WAN pipeline compromises action control and long-term memory
- **−** RL-plus-distilled checkpoint is still listed as to be released

<sub>GPU required · Needs HunyuanVideo-1.5 480P-I2V, Qwen2.5-VL-7B-Instruct, byt5-small, Glyph-SDXL-v2, FLUX.1-Redux-dev, SageAttention, Flash Attention (optional), AngelSlim and DeepGEMM (optional), vLLM server (optional) · Models: HunyuanVideo-1.5 8B, WAN 5B, safetensors · [Repo](https://github.com/tencent-hunyuan/hy-worldplay) · [▶️ Demo ↗](https://3d.hunyuan.tencent.com/sceneTo3D) · [🌐 Site ↗](https://3d-models.hunyuan.tencent.com/world/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/hy-worldplay/)</sub>

<a name="promptenhancer"></a>
### #&#8288;92 [promptenhancer](https://github.com/hunyuan-promptenhancer/promptenhancer) <sub>score [43](../README.md#-how-we-rank "Score 43/100. Adoption: popular (57) · Freshness: active (84) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.8k · custom license · Aug 2026</sub>

**Prompt-rewriting LLMs that expand short prompts for text-to-image and image editing.**

Tencent Hunyuan's PromptEnhancer rewrites short or vague image prompts into structured, detailed ones while keeping the original intent, using chain-of-thought rewriting. It ships 7B and 32B Transformers models, an Img2Img editing variant built on Qwen2.5-VL that reads the input image, and quantized 32B GGUF files that run through llama.cpp. Python classes expose a predict() call for each mode.

- **+** Covers both text-to-image prompts and image-editing instructions that use the input image as context
- **+** Offers 7B, 32B and GGUF Q8_0, Q6_K and Q4_K_M, with a stated memory figure for each
- **+** Includes the T2I-Keypoints-Eval dataset and evaluation script, plus a technical report on arXiv
- **+** Small Python API: one predict() call with temperature, top_p and max_new_tokens
- **−** License is not detected by GitHub (NOASSERTION), so reuse terms need checking before adoption
- **−** 32B models need 20-64GB of memory; only the 7B fits typical consumer GPUs
- **−** Library only: no HTTP server, UI or Docker setup, so serving must be built separately
- **−** GGUF path handles text prompts only; image editing needs the 32B Transformers model

<sub>RAM ≥ 8 GB · GPU optional · Needs PyTorch/Transformers, llama.cpp (GGUF), Hugging Face CLI · Models: PromptEnhancer-7B, PromptEnhancer-32B, PromptEnhancer-Img2Img-Edit (Qwen2.5-VL), GGUF Q8_0/Q6_K/Q4_K_M · [Repo](https://github.com/hunyuan-promptenhancer/promptenhancer) · [▶️ Demo ↗](https://huggingface.co/spaces/PromptEnhancer/PromptEnhancer_32B) · [🌐 Site ↗](https://hunyuan-promptenhancer.github.io/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/promptenhancer/)</sub>

<a name="hy-world-2-0"></a>
### #&#8288;93 [hy-world-2.0](https://github.com/tencent-hunyuan/hy-world-2.0) <sub>score [43](../README.md#-how-we-rank "Score 43/100. Adoption: popular (50) · Freshness: active (82) · Maintenance: weak (11) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.0k · custom license · Aug 2026</sub>

**Generates and reconstructs 3D worlds (meshes, Gaussian splats) from text, images or video.**

HY-World 2.0 is Tencent Hunyuan's PyTorch code and weights for two jobs: reconstructing 3D from multi-view images or video with WorldMirror 2.0 (~1.2B), and generating navigable 3DGS or mesh worlds from text or one image. Generation chains panorama synthesis (HY-Pano 2.0), trajectory planning, WorldStereo 2.0 expansion and 3DGS training. It includes a Gradio demo for reconstruction.

- **+** Outputs editable 3DGS, meshes and point clouds that can be imported into Blender, Unity or Unreal
- **+** WorldMirror 2.0 predicts depth, normals, cameras, point clouds and 3DGS in one forward pass
- **+** Optional camera and depth priors can be injected to improve reconstruction accuracy
- **+** Diffusers-like Python API, multi-GPU CLI, and Gradio app for reconstruction
- **−** Heavy install: CUDA 12.8, FlashAttention build, custom gsplat, git submodule and navmesh extension
- **−** HY-Pano-2 is ~80B and WorldStereo-2 ~17B, so generation needs large multi-GPU hardware
- **−** World generation is a five-script pipeline, not a single command
- **−** License is not identified (NOASSERTION), so usage terms need manual review

<sub>GPU required · Needs CUDA 12.8, Python 3.11+, PyTorch, FlashAttention, gsplat, recastnavigation · Models: WorldMirror 2.0 (~1.2B), HY-Pano 2.0 (~80B), HY-Pano-2-Qwen LoRA (~425M), WorldStereo 2.0 (~17B), Hugging Face safetensors · [Repo](https://github.com/tencent-hunyuan/hy-world-2.0) · [▶️ Demo ↗](https://3d.hunyuan.tencent.com/sceneTo3D) · [📖 Docs ↗](https://arxiv.org/abs/2604.14268) · [🌐 Site ↗](https://3d-models.hunyuan.tencent.com/world/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/hy-world-2-0/)</sub>

<a name="monkeyocrv2"></a>
### #&#8288;94 [monkeyocrv2](https://github.com/yuliang-liu/monkeyocrv2) <sub>score [43](../README.md#-how-we-rank "Score 43/100. Adoption: niche (26) · Freshness: active (100) · Maintenance: weak (16) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.7k · custom license · Dec 2026</sub>

**Document-native vision encoder and OCR models for parsing and document QA.**

MonkeyOCRv2 releases a ViT document encoder (28M to 113M params) plus 0.7B multilingual parsing models and 1.8B document-understanding models built on it. Parsing models are served through vLLM, with a CLI, a Gradio demo and a FastAPI /parse endpoint that returns Markdown and JSON. The repo also holds training and evaluation code for text recognition, detection, formula recognition and tampering detection.

- **+** B-Parsing scores 83.3 overall on MDPBench across 17 languages, including photographed documents
- **+** Parsing model is 0.7B params, with an optional DFlash draft model for up to 2x faster vLLM inference
- **+** Ships fine-tuning instructions for parsing and understanding, plus recognition, detection and formula tasks
- **+** Supported as a PDF parser in RAGFlow; CPU inference documented
- **−** Pinned stack: torch 2.8, transformers 4.57.1, flash-attn; DFlash needs vLLM 0.25.1 and CUDA 12.9
- **−** Requires trust_remote_code=True to load the encoder
- **−** Full MonkeyDoc v2 pretraining dataset download needs about 10 TB of disk
- **−** No Docker image or release tags; license is not detected, so terms need checking

<sub>GPU optional · Needs vLLM, PyTorch, transformers, flash-attn, Gradio, FastAPI · Models: MonkeyOCRv2-S/B encoder, MonkeyOCRv2-S/B-Parsing, MonkeyOCRv2-S/B-Und, MonkeyOCRv2-AS, Hugging Face / ModelScope weights · port 8891 · [Repo](https://github.com/yuliang-liu/monkeyocrv2) · [▶️ Demo ↗](http://vlrlabmonkey.xyz:8891/) · [🌐 Site ↗](https://yuliang-liu.github.io/MonkeyOCRv2/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/monkeyocrv2/)</sub>

<a name="hunyuanworld-voyager"></a>
### #&#8288;95 [hunyuanworld-voyager](https://github.com/tencent-hunyuan/hunyuanworld-voyager) <sub>score [43](../README.md#-how-we-rank "Score 43/100. Adoption: niche (24) · Freshness: active (100) · Maintenance: weak (20) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.6k · custom license · Nov 2026</sub>

**Video diffusion model that turns one image and a camera path into RGB-D video.**

HunyuanWorld-Voyager generates world-consistent RGB and depth video from a single image and a user-defined camera trajectory, built on HunyuanVideo-I2V. The aligned RGB-D output can be exported as a PLY point cloud for 3D reconstruction. The repo includes inference scripts, xDiT multi-GPU parallelism, a Gradio demo and the data engine used to build training data.

- **+** Outputs aligned RGB and depth video, exportable to PLY point clouds
- **+** Preset camera paths: forward, backward, left, right, turn_left, turn_right
- **+** xDiT parallel inference: 1925 s on 1 H20 down to 288 s on 8
- **+** Releases weights, a Gradio app and the video reconstruction data engine
- **−** Needs an NVIDIA GPU with at least 60GB memory for 540p
- **−** Tested only on Linux with a pinned PyTorch 2.4 and CUDA stack
- **−** License is not identified (NOASSERTION); terms must be checked manually
- **−** Slow: 1925 s for 49 frames at 512x768 on one H20

<sub>GPU required · Needs PyTorch 2.4.0, CUDA 12.4 or 11.8, flash-attn, xfuser 0.4.2, MoGe, Hugging Face checkpoints · Models: HYVideo-T/2, tencent/HunyuanWorld-Voyager · [Repo](https://github.com/tencent-hunyuan/hunyuanworld-voyager) · [🌐 Site ↗](https://3d-models.hunyuan.tencent.com/world/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/hunyuanworld-voyager/)</sub>

<a name="decider"></a>
### #&#8288;96 [decider](https://github.com/mapika/decider) <sub>score [43](../README.md#-how-we-rank "Score 43/100. Adoption: niche (4) · Freshness: active (100) · Maintenance: patchy (40) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.1k · Apache-2.0 · Oct 2026</sub>

**Models that return calibrated probabilities for typed questions in one forward pass.**

decider is a Python package and set of fine-tuned models (0.8B to 35B) that read a state plus typed questions (Choice over 2 to 255 options, Score, or yes/no) and return calibrated probabilities from a single forward pass, with no text decoding. It ships a Python API, an HTTP server, GGUF loading through llama.cpp and a vLLM server for the larger models. It is an open reproduction of TypeSafe AI's Jev model class.

- **+** Output is limited to the options you define, so no parsing or free-text decoding
- **+** Runs on CPU, CUDA, Apple MPS and llama.cpp; 2B Q4_K_M is 1.3 GB
- **+** Per-model benchmarks and calibration (ECE) reported, with third-party leaderboard positions listed
- **+** Wide size range, 0.8B to 35B-A3B, plus image-capable variants
- **−** Trails Jev on knowledge tasks (GPQA, GSM8K, MMLU) and on hard long-policy items
- **−** HTTP server does not serve GGUF files; GGUF only via the Decider class
- **−** Mixture-v2 training builders are not yet in the package
- **−** The 31B model with the highest Decision Index score needs a Blackwell GPU, NVFP4 and vLLM

<sub>GPU optional · Needs PyTorch, llama-cpp-python (GGUF), vLLM (31B, vision models) · Models: Hugging Face safetensors, GGUF (Q4_K_M, Q8_0, BF16), NVFP4, Qwen3.5, Gemma-4 · [Repo](https://github.com/mapika/decider) · [📖 Docs ↗](https://github.com/Mapika/decider/blob/main/docs/RESULTS.md) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/decider/)</sub>

<a name="kronos"></a>
### #&#8288;97 [kronos](https://github.com/shiyu-coder/kronos) <sub>score [42](../README.md#-how-we-rank "Score 42/100. Adoption: widely used (98) · Freshness: slowing (38) · Maintenance: weak (4) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 51k · MIT · Apr 2026</sub>

**Pretrained decoder-only models that forecast financial candlestick (K-line) series.**

Kronos is a family of decoder-only Transformers pretrained on OHLCV candlestick data from over 45 exchanges. A tokenizer quantizes K-lines into hierarchical discrete tokens, and the model forecasts future bars through a KronosPredictor class with temperature and top-p sampling. Weights for mini, small and base are on Hugging Face, and the repo includes a Qlib-based fine-tuning and backtest pipeline.

- **+** Open weights at 4.1M, 24.7M and 102.3M params on Hugging Face
- **+** Few-line predict and predict_batch API returning pandas DataFrames
- **+** Includes tokenizer and predictor fine-tuning scripts with a Qlib backtest example
- **+** MIT license; paper accepted at AAAI 2026
- **−** Kronos-large (499.2M) weights are not released
- **−** Context limited to 512 tokens, except 2048 for Kronos-mini
- **−** Batch prediction requires identical lookback and pred_len across all series
- **−** Fine-tuning example is a demo, not a production trading system; no releases tagged

<sub>GPU optional · Needs PyTorch, Hugging Face Hub, pyqlib (fine-tuning only), Comet.ml (optional) · Models: Kronos-mini, Kronos-small, Kronos-base, Hugging Face · [Repo](https://github.com/shiyu-coder/kronos) · [▶️ Demo ↗](https://shiyu-coder.github.io/Kronos-demo/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/kronos/)</sub>

<a name="qwen"></a>
### #&#8288;98 [qwen](https://github.com/qwenlm/qwen) <sub>score [42](../README.md#-how-we-rank "Score 42/100. Adoption: widely used (91) · Freshness: quiet (24) · Maintenance: weak (24) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 22k · Apache-2.0 · Mar 2026</sub>

**First-generation Qwen open-weight LLMs, 1.8B to 72B, with inference and finetuning code.**

Repository for the original Qwen base and chat models at 1.8B, 7B, 14B and 72B, with Int4 and Int8 quantized chat variants on Hugging Face and ModelScope. It includes Transformers inference examples, LoRA and Q-LoRA finetuning, vLLM and FastChat deployment, and a web demo. The repo is no longer actively maintained; development moved to QwenLM/Qwen2.

- **+** Four sizes (1.8B, 7B, 14B, 72B) with base, chat, Int4 and Int8 checkpoints
- **+** Context up to 32K on 1.8B, 7B and 72B; Q-LoRA finetune of 1.8B needs 5.8GB
- **+** Includes finetuning scripts: full-parameter, LoRA and Q-LoRA
- **+** Chat models support tool use, agent and code interpreter modes
- **−** No longer actively maintained; README points to QwenLM/Qwen2
- **−** Requires trust_remote_code=True to load models
- **−** Qwen-14B context is 8K; Qwen-72B Int4 generation needs 48.9GB GPU memory
- **−** No tagged releases; README says RLHF chat models not released yet

<sub>GPU optional · Docker · Needs PyTorch, Transformers, flash-attention (optional), vLLM (optional), FastChat (optional) · Models: Qwen-1.8B, Qwen-7B, Qwen-14B, Qwen-72B, Qwen-Chat · [Repo](https://github.com/qwenlm/qwen) · [▶️ Demo ↗](https://modelscope.cn/studios/qwen/Qwen-72B-Chat-Demo/summary) · [📖 Docs ↗](https://arxiv.org/abs/2309.16609) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/qwen/)</sub>

<a name="aurora"></a>
### #&#8288;99 [aurora](https://github.com/microsoft/aurora) <sub>score [42](../README.md#-how-we-rank "Score 42/100. Adoption: niche (5) · Freshness: active (100) · Maintenance: patchy (36) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.1k · custom license · Dec 2026</sub>

**Pretrained foundation model for weather, air pollution and ocean wave forecasting.**

Aurora is Microsoft's implementation of a pretrained Earth-system forecasting model, published alongside a Nature paper. It predicts atmospheric variables such as temperature, and ships four fine-tuned variants: medium-resolution weather, high-resolution weather, air pollution and ocean waves. It installs via pip or conda and downloads checkpoints on first use.

- **+** Four specialised checkpoints: medium- and high-resolution weather, air pollution, ocean waves
- **+** Backed by a Nature paper, with documentation and a full ERA5 example
- **+** Installs with pip or conda; small pretrained model runs from a short Python snippet
- **−** README says code is not tested for non-academic use or operational decisions
- **−** Published models are streamlined versions and may deviate from the paper's models
- **−** License not identified by tooling (NOASSERTION); commercial use requires contacting Microsoft
- **−** Inputs must be built as Batch tensors from datasets such as ERA5

<sub>Needs PyTorch · Models: AuroraSmallPretrained, medium-resolution weather, high-resolution weather, air pollution, ocean waves · [Repo](https://github.com/microsoft/aurora) · [📖 Docs ↗](https://microsoft.github.io/aurora) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/aurora/)</sub>

<a name="colpali"></a>
### #&#8288;100 [colpali](https://github.com/illuin-tech/colpali) <sub>score [41](../README.md#-how-we-rank "Score 41/100. Adoption: known (47) · Freshness: active (91) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.9k · MIT · Aug 2026</sub>

**Training and inference code for ColPali visual document retrieval models.**

colpali-engine is a Python library for training and running multi-vector (ColBERT-style) retrievers that embed document page images with vision language models, so PDFs can be searched without OCR or layout parsing. It covers ColPali, ColQwen2/2.5, ColSmol and other ColVision variants, with late-interaction scoring, token pooling, similarity-map interpretability and optional fast-plaid indexing. The package is deprecated in favor of Sentence Transformers v6, and kept for research and reproducibility.

- **+** Embeds page images directly, removing OCR and layout-recognition pipelines
- **+** Supports many backbones: PaliGemma, Qwen2/2.5/3-VL, SmolVLM, Gemma 3, with ViDoRe scores listed
- **+** Token pooling at factor 3 cuts vectors 66.7% while keeping 97.8% of performance
- **+** Optional fused Triton MaxSim kernel raised max ColQwen2 LoRA batch from 64 to 128 on an H100
- **−** Deprecated; README recommends Sentence Transformers v6 for new and production projects
- **−** Library only: no server, UI or vector database; indexing needs fast-plaid or your own store
- **−** Multi-vector embeddings take more storage than single-vector ones, hence the pooling step
- **−** Original vidore/colpali checkpoint is marked as no longer supported; ColPali models use the Gemma license

<sub>GPU optional · Needs PyTorch, Hugging Face Transformers, fast-plaid (optional), late-interaction-kernels (optional) · Models: ColPali, ColQwen2, ColQwen2.5, ColQwen3, ColSmol · [Repo](https://github.com/illuin-tech/colpali) · [▶️ Demo ↗](https://huggingface.co/spaces/manu/ColPali-demo) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/colpali/)</sub>

<a name="graphormer"></a>
### #&#8288;101 [graphormer](https://github.com/microsoft/graphormer) <sub>score [41](../README.md#-how-we-rank "Score 41/100. Adoption: known (44) · Freshness: recent (70) · Maintenance: weak (23) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.5k · MIT · Nov 2026</sub>

**Graph Transformer toolkit for training molecule property models on Fairseq.**

Graphormer is a PyTorch package, built on a pinned Fairseq revision, for training graph Transformer models on molecular data. It includes the code used for the Open Catalyst Challenge, pre-trained models for PCQM4M and PCQM4Mv2, and data interfaces for PyG, DGL, OGB and OCP. The README recommends a Docker image pinning Python 3.9, PyTorch 1.9.1 and CUDA 11.1.

- **+** Includes Open Catalyst Challenge model, code and scripts
- **+** Reads PyG, DGL, OGB and OCP datasets
- **+** Pre-trained PCQM4M and PCQM4Mv2 checkpoints available
- **+** Documentation on Read the Docs plus command-line examples
- **−** Pinned to legacy Python 3.9, PyTorch 1.9.1 and CUDA 11.1
- **−** Advanced pre-trained versions only on Azure Quantum Elements
- **−** Docker setup does not cover multi-node training
- **−** Last release is 2024-04-03; README news stops at 2022

<sub>GPU optional · Docker · Needs Fairseq (pinned submodule), PyTorch 1.9.1, CUDA 11.1, Docker, NVIDIA Container Toolkit (for GPU) · Models: Graphormer, PyG, DGL, OGB, OCP · [Repo](https://github.com/microsoft/graphormer) · [📖 Docs ↗](https://graphormer.readthedocs.io/) · [🌐 Site ↗](https://www.microsoft.com/en-us/research/project/graphormer/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/graphormer/)</sub>

<a name="mattergen"></a>
### #&#8288;102 [mattergen](https://github.com/microsoft/mattergen) <sub>score [41](../README.md#-how-we-rank "Score 41/100. Adoption: known (31) · Freshness: recent (71) · Maintenance: patchy (33) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.9k · MIT · Dec 2026</sub>

**Diffusion model for generating inorganic crystals with property conditioning.**

MatterGen is Microsoft's diffusion model for generating inorganic crystal structures across the periodic table. It ships pretrained checkpoints, including models fine-tuned on chemical system, space group, band gap, magnetic density and bulk modulus. The repo has CLI tools for generation, evaluation with the MatterSim force field, and training or fine-tuning on the MP-20 and Alex-MP-20 datasets.

- **+** Pretrained base and property-conditioned checkpoints, fetched from Hugging Face or Git LFS
- **+** Supports joint conditioning, e.g. chemical system plus energy above hull
- **+** CLI commands for generation, evaluation, training and fine-tuning
- **+** Includes datasets and benchmark metrics against DiffCSP, CDVAE and other baselines
- **−** Install instructions assume Linux with a CUDA GPU; Apple Silicon is experimental
- **−** Built-in evaluation uses MatterSim energies, which can differ from DFT results
- **−** Released checkpoints were re-trained and differ slightly from the paper's
- **−** Checkpoints and datasets live in Git LFS, adding setup steps

<sub>GPU required · Needs PyTorch, PyTorch Geometric, Git LFS, MatterSim, Hydra, uv · Models: mattergen_base, mp_20_base, property-conditioned fine-tuned checkpoints, MatterSim-v1 1M and 5M · [Repo](https://github.com/microsoft/mattergen) · [📖 Docs ↗](https://www.nature.com/articles/s41586-025-08628-5) · [🌐 Site ↗](https://huggingface.co/microsoft/mattergen) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/mattergen/)</sub>

<a name="healthgpt"></a>
### #&#8288;103 [healthgpt](https://github.com/zju4healthcare/healthgpt) <sub>score [41](../README.md#-how-we-rank "Score 41/100. Adoption: niche (26) · Freshness: active (100) · Maintenance: weak (10) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.7k · Apache-2.0 · Dec 2026</sub>

**Open-weight medical multimodal LLMs for text, 2D images and 3D volumes.**

Code and weights for two medical multimodal LLMs. HealthGPT-Pro is built on Qwen3-VL (4B, 8B, 27B) for understanding medical text, 2D images and 3D volumes across 14 modalities. HealthGPT is an earlier unified model that does both medical image comprehension and generation using H-LoRA adapters.

- **+** Three Pro sizes (4B, 8B, 27B) on Hugging Face, 4B and 8B also on ModelScope
- **+** Covers 14 modalities including CT, MRI, histopathology and medical text, plus 3D volumes
- **+** Reports benchmark tables against Lingshu, Hulu-Med and HuatuoGPT-V on text and multimodal tasks
- **+** Apache-2.0, with the VL-Health dataset and ICML 2025 paper for the original HealthGPT
- **−** Research models for medical QA; the README gives no clinical validation or usage caveats
- **−** Setup and inference steps live in subrepo READMEs, not the top-level one
- **−** No Docker image or serving API is mentioned at the top level
- **−** Benchmark numbers are self-reported; the 27B model is the only one that leads the tables

<sub>Models: HealthGPT-Pro-4B, HealthGPT-Pro-8B, HealthGPT-Pro-27B, HealthGPT-M3, HealthGPT-XL32 · [Repo](https://github.com/zju4healthcare/healthgpt) · [🌐 Site ↗](https://lin-tianwei.github.io/healthgpt-pro.github.io/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/healthgpt/)</sub>

<a name="damo-convai"></a>
### #&#8288;104 [damo-convai](https://github.com/alibabaresearch/damo-convai) <sub>score [41](../README.md#-how-we-rank "Score 41/100. Adoption: niche (23) · Freshness: active (100) · Maintenance: weak (13) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.6k · MIT · Oct 2026</sub>

**Alibaba DAMO research code for conversational AI and text-to-SQL papers.**

Official code repository from Alibaba DAMO's conversational AI group, collecting implementations behind their published papers. The README names work such as SPACE (dialogue pre-training), R²SQL, S²SQL and BIRD-SQL for text-to-SQL, and a DSTC11 track result. It is a research code collection, not a packaged tool or service.

- **+** Official code from the authors of SPACE, R²SQL, S²SQL and BIRD-SQL
- **+** MIT license permits reuse and modification of the research code
- **+** Covers dialogue systems and text-to-SQL, with Spider, SparC and CoSQL leaderboard results
- **−** README has no install, usage or per-project setup instructions
- **−** Research code per paper, not a unified library or runnable application
- **−** No tagged releases, so no versioned snapshots to pin

<sub>[Repo](https://github.com/alibabaresearch/damo-convai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/damo-convai/)</sub>

<a name="huatuo-llama-med-chinese"></a>
### #&#8288;105 [huatuo-llama-med-chinese](https://github.com/scir-hi/huatuo-llama-med-chinese) <sub>score [40](../README.md#-how-we-rank "Score 40/100. Adoption: popular (67) · Freshness: recent (68) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 5.0k · Apache-2.0 · Jul 2026</sub>

**LoRA-tuned Chinese medical Q&A models on LLaMA, Alpaca, Bloom and Huozi.**

BenTsao (formerly HuaTuo) releases LoRA adapters that instruction-tune 7B base models (LLaMA, Alpaca-Chinese, Bloom, Huozi) for Chinese medical question answering. Training data is about 8,000 Q&A pairs generated with the GPT-3.5 API from the cMeKG knowledge base, plus 1k multi-turn liver cancer samples from literature. The repo includes inference and fine-tuning scripts and a knowledge-tuning method.

- **+** Ships LoRA adapters for four base models, on Hugging Face and Baidu Netdisk
- **+** Includes infer and finetune shell scripts plus the dataset format for custom data
- **+** Documents training cost: one A100 80GB, 10 epochs, about 2h17m, around 40GB VRAM
- **+** Knowledge-tuning method is described in an ACM TKDD paper
- **−** Training data is mostly GPT-generated and the authors admit it contains errors
- **−** Literature model covers only liver cancer; other diseases are planned, not released
- **−** Resources are for academic use only; the disclaimer prohibits commercial use
- **−** Base models are 2023-era 7B; authors say LLaMA-based results are limited

<sub>GPU required · Needs PyTorch, Hugging Face Transformers, PEFT, CUDA · Models: LLaMA-7B, Alpaca-Chinese-7B, Bloom-7B, Huozi 1.0 · [Repo](https://github.com/scir-hi/huatuo-llama-med-chinese) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/huatuo-llama-med-chinese/)</sub>

<a name="lingbot-world"></a>
### #&#8288;106 [lingbot-world](https://github.com/robbyant/lingbot-world) <sub>score [40](../README.md#-how-we-rank "Score 40/100. Adoption: popular (64) · Freshness: recent (70) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.6k · Apache-2.0 · Jul 2026</sub>

**Image-to-video world model with camera or action control, built on Wan2.2.**

LingBot-World generates interactive video from an input image and text prompt, steered by camera poses or action inputs, with minute-level horizons. Weights are released for Base (Cam), Base (Act) and Fast variants at 480P and 720P, run through torchrun scripts on top of Wan2.2. The README states this repository is no longer maintained and points to lingbot-world-v2.

- **+** Three open-weight variants: Base (Cam), Base (Act) and Fast, at 480P and 720P
- **+** Fast variant uses chunked causal inference with KV caching; README claims under 1 s latency at 16 FPS
- **+** Camera control accepts poses.npy and intrinsics.npy, which can be estimated from video with ViPE
- **+** Community 4-bit NF4 quantized checkpoint exists for limited GPU memory, inference only
- **−** Repository is marked no longer maintained; development moved to lingbot-world-v2
- **−** Reference commands assume 8 GPUs with FSDP and Ulysses parallelism
- **−** Setup defers to Wan2.2 docs and needs flash-attn built from source
- **−** Quantized variant shows minor loss in visual fidelity and temporal consistency

<sub>GPU required · Needs PyTorch >= 2.4.0, flash-attn, Wan2.2 codebase, ViPE (optional, for camera poses) · Models: LingBot-World-Base (Cam), LingBot-World-Base (Act), LingBot-World-Fast, NF4 4-bit quantized Base (Cam), community · [Repo](https://github.com/robbyant/lingbot-world) · [▶️ Demo ↗](https://www.reactor.inc/) · [🌐 Site ↗](https://technology.robbyant.com/lingbot-world) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/lingbot-world/)</sub>

<a name="unetplusplus"></a>
### #&#8288;107 [unetplusplus](https://github.com/mrgiovanni/unetplusplus) <sub>score [40](../README.md#-how-we-rank "Score 40/100. Adoption: known (46) · Freshness: active (87) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.7k · custom license · Aug 2026</sub>

**Official Keras and PyTorch code for the UNet++ segmentation model.**

Reference implementation of UNet++, a nested U-Net for medical image segmentation. It stacks U-Nets of varying depths and connects their decoders densely at each resolution through redesigned skip pathways. The repository has keras/ and pytorch/ directories and links to the two papers (DLMIA 2018, IEEE TMI 2020).

- **+** Official code from the paper authors, in both Keras and PyTorch
- **+** Architecture is described in peer-reviewed papers (IEEE TMI 2020, DLMIA 2018)
- **+** README links several third-party PyTorch and Keras implementations for comparison
- **−** README has no install, training or inference instructions
- **−** License is not recognized (NOASSERTION) and README says the technology is patent-pending
- **−** No releases or pretrained weights are listed
- **−** Covers one architecture, not a general segmentation toolkit

<sub>Needs Keras, PyTorch · Models: UNet++ (nested U-Net) · [Repo](https://github.com/mrgiovanni/unetplusplus) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/unetplusplus/)</sub>

<a name="nimble"></a>
### #&#8288;108 [nimble](https://github.com/bespokelabsai/nimble) <sub>score [40](../README.md#-how-we-rank "Score 40/100. Adoption: known (41) · Freshness: active (100) · Maintenance: weak (26) · Agent-ready: none (0) (each out of 100, weighted). Penalty: no license. Click for how we rank.") · ⭐ 2.4k · no license · Dec 2026</sub>

**Training recipe and scorer for single-token typed decisions over text.**

Nimble takes a text and a flat schema of enum or boolean fields, and returns the chosen answer plus per-choice probabilities by reading logits for one-token answer codes, with no generated JSON. The repo holds the contrastive data curation method, a LoRA fine-tune of Qwen3.5-9B, and MLX and CUDA scorers. Larger Nimble-v4 models are served through a hosted API.

- **+** Returns probabilities for every allowed answer from one forward pass, no JSON parsing
- **+** MLX scorer processes shared context once and scores all fields in parallel
- **+** Publishes training data, held-out set, training recipe and a public benchmark suite against Jev
- **+** Runs locally on Apple Silicon or an NVIDIA BF16 GPU without any API key
- **−** Text input only; schema must be flat, with enum (1-255 choices) or boolean fields
- **−** Cannot generate explanations, nested JSON or extracted text spans
- **−** Setup needs a manual download-and-merge script; no Docker, no license file detected
- **−** CUDA scorer re-processes the full prompt per field; MLX runner rejects quantized weights

<sub>GPU required · Needs Python 3.12, PyTorch 2.8.0, Hugging Face Hub, MLX (Apple Silicon) · Models: Bespoke-Nimble-9B (Qwen3.5-9B LoRA), Bespoke-Nimble-9B-v2, Nimble-v4-max (27B), PEFT LoRA adapters · [Repo](https://github.com/bespokelabsai/nimble) · [📖 Docs ↗](https://github.com/bespokelabsai/nimble/blob/main/docs/PARALLEL_SCORING.md) · [🌐 Site ↗](https://huggingface.co/bespokelabs/Bespoke-Nimble-9B) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/nimble/)</sub>

<a name="hunyuanocr"></a>
### #&#8288;109 [hunyuanocr](https://github.com/tencent-hunyuan/hunyuanocr) <sub>score [40](../README.md#-how-we-rank "Score 40/100. Adoption: known (36) · Freshness: active (98) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.1k · custom license · Sep 2026</sub>

**Lightweight OCR vision-language model with training and inference code.**

HunyuanOCR-1.5 is an end-to-end OCR vision-language model covering document parsing, text spotting, information extraction and text-image translation. The repo includes SFT and DFlash draft-model training scripts, plus inference through vLLM, DFlash speculative decoding, transformers, and llama.cpp with GGUF conversion. Weights are on Hugging Face.

- **+** One model handles parsing, spotting, extraction and translation, with 12 built-in task-type prompts
- **+** DFlash speculative decoding speeds long outputs while keeping the target model's output distribution
- **+** Serves via vLLM OpenAI-compatible API or llama.cpp GGUF for CPU and consumer GPUs
- **+** Includes SFT, DFlash training and packing scripts, plus a verl RL stack
- **−** Unified inference environment requires CUDA 13 and a manual flash-attn build
- **−** License is not identified (NOASSERTION), so terms need manual checking
- **−** No Docker image or compose file provided
- **−** Training examples assume 8 GPUs per node; VRAM figures are not given

<sub>GPU optional · Needs PyTorch 2.1+, transformers 4.57+, vLLM >=0.25.1, flash-attn 2.8.3, DeepSpeed 0.14+, llama.cpp, uv, CUDA 13 (unified inference env) · Models: HunyuanOCR-1.5, DFlash draft model, GGUF, Hugging Face transformers · port 8000 · [Repo](https://github.com/tencent-hunyuan/hunyuanocr) · [▶️ Demo ↗](https://hunyuan.tencent.com/chat/HunyuanDefault?modelId=HY-OCR-1.0&mid=308&from=vision-zh) · [🌐 Site ↗](https://huggingface.co/tencent/HunyuanOCR) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/hunyuanocr/)</sub>

<a name="evo2"></a>
### #&#8288;110 [evo2](https://github.com/arcinstitute/evo2) <sub>score [39](../README.md#-how-we-rank "Score 39/100. Adoption: popular (61) · Freshness: recent (63) · Maintenance: weak (6) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.4k · Apache-2.0 · Jun 2026</sub>

**DNA language model for scoring, embedding and generating sequences up to 1M bp.**

Evo 2 is a DNA language model trained on OpenGenome2 (8.8 trillion tokens across all domains of life) using the StripedHyena 2 architecture at single-nucleotide resolution. This repo runs inference through Vortex: scoring sequence likelihoods, extracting intermediate-layer embeddings and generating DNA from prompts, with checkpoints from 1B to 40B parameters on HuggingFace. Example notebooks cover BRCA1 variant effect prediction, exon classification and sparse autoencoder features.

- **+** Context up to 1M base pairs on the 7B, 20B and 40B checkpoints
- **+** 7B models run in bfloat16 without Transformer Engine or FP8 hardware
- **+** Notebooks for BRCA1 zero-shot variant scoring, exon classification, generation and SAE features
- **+** Open training data (OpenGenome2) and training path via Savanna or BioNeMo
- **−** 20B, 40B and 1B models need FP8 via Transformer Engine on Hopper GPUs
- **−** 40B model needs multiple H100 GPUs
- **−** Linux only officially; WSL2 limited, requires CUDA 12.1+ and Flash Attention build
- **−** Forward passes on very long sequences may be slow in Vortex

<sub>GPU required · Docker · Needs Vortex, PyTorch, Flash Attention 2.8.0.post2, Transformer Engine 2.3.0 (20B, 40B, 1B), CUDA 12.1+, cuDNN 9.3+ · Models: evo2_40b, evo2_20b, evo2_7b, evo2_40b_base, evo2_7b_base · [Repo](https://github.com/arcinstitute/evo2) · [▶️ Demo ↗](https://build.nvidia.com/arc/evo2-40b) · [📖 Docs ↗](https://docs.nvidia.com/nim/bionemo/evo2/latest/overview.html) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/evo2/)</sub>

<a name="deepvariant"></a>
### #&#8288;111 [deepvariant](https://github.com/google/deepvariant) <sub>score [39](../README.md#-how-we-rank "Score 39/100. Adoption: popular (58) · Freshness: slowing (40) · Maintenance: patchy (31) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.9k · BSD-3-Clause · Mar 2026</sub>

**CNN-based germline variant caller that turns BAM/CRAM reads into VCF/gVCF.**

DeepVariant builds pileup image tensors from aligned reads (BAM or CRAM), classifies each with a convolutional neural network, and writes VCF or gVCF. Pretrained models cover Illumina/Element WGS and WES, PacBio HiFi, ONT R10.4.1 and hybrid PacBio+Illumina, all trained on human data. It also includes DeepTrio for trio and duo calling. It is research code, not intended for clinical use.

- **+** Model types for WGS, WES, PACBIO, ONT_R104 and HYBRID_PACBIO_ILLUMINA via one run_deepvariant command
- **+** Documented case studies per sequencing platform, plus pangenome-aware and RNA-seq modes
- **+** Won 2020 PrecisionFDA Truth Challenge V2 in several categories, per the README
- **+** Official Docker image; GPU optional, with an experimental CPU/GPU pipelined mode
- **−** Diploid organisms only; genotypes limited to hom-ref, het and hom-alt
- **−** Bundled models trained on human data only; other species need extra care
- **−** Germline only; somatic calling lives in the separate DeepSomatic repo
- **−** Unix-like systems only; source build scripts target Ubuntu 20.04; external PRs not merged directly

<sub>GPU optional · Docker · Needs Docker, TensorFlow, Nucleus, GLnexus (DeepTrio merging) · Models: BAM, CRAM, VCF, gVCF, WGS · [Repo](https://github.com/google/deepvariant) · [🌐 Site ↗](https://goo.gl/deepvariant) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/deepvariant/)</sub>

<a name="skywork-r1v"></a>
### #&#8288;112 [skywork-r1v](https://github.com/skyworkai/skywork-r1v) <sub>score [39](../README.md#-how-we-rank "Score 39/100. Adoption: popular (52) · Freshness: recent (77) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.2k · MIT · Jul 2026</sub>

**Open-weight 38B multimodal reasoning model with inference and eval code.**

Skywork-R1V3 is a 38B vision-language reasoning model post-trained mainly with reinforcement learning on top of InternVL3-38B. The repository holds inference scripts for Transformers and vLLM, plus evaluation code for reproducing the reported benchmarks. The README reports 76.0 on MMMU (val), and weights are hosted on Hugging Face.

- **+** Reports 76.0 MMMU and tops MathVista, MathVerse and MMK12 in its own comparison table
- **+** Includes eval code to reproduce the benchmark results
- **+** Inference scripts for both Transformers and vLLM with tensor parallelism
- **+** MIT-licensed code on an MIT-licensed InternVL3-38B base
- **−** Benchmark numbers are self-reported; some baseline scores come from the authors' own framework
- **−** 38B size needs multiple GPUs for the full model
- **−** Trails Claude 3.7 on EMMA, MathVision and SeePhys in the README table
- **−** No Docker image or packaged server; setup is conda plus shell scripts

<sub>GPU required · Needs conda, Python 3.10, Transformers, vLLM · Models: Skywork-R1V3-38B, Skywork-R1V2-38B, Skywork-R1V2-38B-AWQ, Skywork-R1V-38B, Skywork-R1V-38B-AWQ · [Repo](https://github.com/skyworkai/skywork-r1v) · [📖 Docs ↗](https://arxiv.org/abs/2507.06167) · [🌐 Site ↗](https://huggingface.co/Skywork/Skywork-R1V3-38B) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/skywork-r1v/)</sub>

<a name="protenix"></a>
### #&#8288;113 [protenix](https://github.com/bytedance/protenix) <sub>score [39](../README.md#-how-we-rank "Score 39/100. Adoption: known (37) · Freshness: active (91) · Maintenance: weak (2) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.1k · Apache-2.0 · Sep 2026</sub>

**AlphaFold3-style biomolecular structure prediction models with inference and training code.**

Protenix reproduces AlphaFold3-class models in Python. It predicts structures of proteins, RNA, ligands and complexes from JSON input through a `protenix pred` CLI. It ships v0.5.0 and v1.0.0 checkpoints (368M parameters) and open training data and MSA pipelines. The newer protenix-v2 (464M) weights are described as proprietary and not open-source.

- **+** Training data and MSA pipelines are open-sourced, not only inference code
- **+** v1.0.0 supports MSA, RNA MSA and templates at 368M parameters, close to AlphaFold3 scale
- **+** Supports atom-level contact and pocket constraints and local ColabFold-compatible MSA search
- **+** Installs from PyPI and runs through a single `protenix pred` command
- **−** protenix-v2 weights are described as proprietary, conflicting with the Apache-2.0 license claim
- **−** Antibody-antigen accuracy gains rely on many sampling seeds, which raises inference cost
- **−** PXDesign binder design is offered only through the hosted server

<sub>Docker · Models: protenix_base_default_v1.0.0, protenix_base_20250630_v1.0.0, protenix_base_default_v0.5.0, Protenix-Mini, protenix-v2 (proprietary weights) · [Repo](https://github.com/bytedance/protenix) · [▶️ Demo ↗](https://protenix-server.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/protenix/)</sub>

<a name="mars"></a>
### #&#8288;114 [microsoft/mars](https://github.com/microsoft/mars) <sub>score [39](../README.md#-how-we-rank "Score 39/100. Adoption: known (32) · Freshness: active (98) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.9k · MIT · Sep 2026</sub>

**Financial market order-level simulator built on a generative order model.**

MarS simulates financial markets by generating individual orders (price, volume, direction) with a LLaMA-based order model served through Ray Serve. Prices and trends emerge from the simulated order flow. The repo includes examples for stylized-facts evaluation, simulation-based forecasting and market impact analysis with a TWAP agent, plus a Streamlit demo.

- **+** Released 2M, 5M and 10M order models on Hugging Face, with a download script
- **+** Runnable examples: stylized facts report, forecasting, market impact analysis
- **+** Streamlit demo app for exploring the analyses without editing scripts
- **+** Counterfactual impact runs compare a baseline against a TWAP agent
- **−** Larger models (19M to 1.02B) are not released; approval is pending
- **−** Install without Docker is unsupported; CUDA and system dependencies required
- **−** Linux only; paper runs used 128 GPUs and the Ray inference path is unoptimized
- **−** Demos use noise agents; real use needs your own order-level historical data

<sub>GPU required · Needs Ray Serve, Streamlit, Hugging Face, CUDA, Docker · Models: MarS order models 2M/5M/10M (LLaMA-based, Hugging Face) · [Repo](https://github.com/microsoft/mars) · [🌐 Site ↗](https://mars-lmm.github.io/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/mars/)</sub>

<a name="salmonn"></a>
### #&#8288;115 [salmonn](https://github.com/bytedance/salmonn) <sub>score [39](../README.md#-how-we-rank "Score 39/100. Adoption: niche (22) · Freshness: active (100) · Maintenance: weak (7) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.6k · Apache-2.0 · Oct 2026</sub>

**Speech, audio and video LLM checkpoints and code from ByteDance and Tsinghua.**

SALMONN is an index repo for a family of multi-modal LLMs that take speech, audio and video as input. Each model (SALMONN, video-SALMONN, video-SALMONN 2, ELLSA, speech quality assessment) lives on its own branch or repo with inference code and checkpoints. The original SALMONN also has training code and annotations, plus a 7B checkpoint and a Gradio demo on Hugging Face Spaces.

- **+** Covers audio, video, speech and action input across several released model variants
- **+** Original SALMONN ships training code plus 600k SQA/AQA and 50k storytelling annotations
- **+** SALMONN checkpoints at 13B and 7B on Hugging Face, with a 7B Gradio demo
- **+** Apache-2.0 license
- **−** Main branch is only a link index; setup differs per branch
- **−** No Docker image, server or OpenAI-compatible API provided
- **−** Research code tied to papers, not packaged for production use
- **−** No tagged releases

<sub>Needs Hugging Face · Models: SALMONN-13B, SALMONN-7B, video-SALMONN, video-SALMONN 2, ELLSA · [Repo](https://github.com/bytedance/salmonn) · [▶️ Demo ↗](https://huggingface.co/spaces/tsinghua-ee/SALMONN-7B-gradio) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/salmonn/)</sub>

<a name="motus"></a>
### #&#8288;116 [motus](https://github.com/thu-ml/motus) <sub>score [39](../README.md#-how-we-rank "Score 39/100. Adoption: niche (14) · Freshness: active (100) · Maintenance: weak (16) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.3k · Apache-2.0 · Oct 2026</sub>

**Latent action world model for robot control, built on Wan2.2 and Qwen3-VL.**

Motus is an ~8B-parameter latent action world model for robot manipulation. It uses a Mixture-of-Transformers joining a Wan2.2-5B video model, a Qwen3-VL-2B understanding expert and an action expert, with a UniDiffuser-style scheduler that switches between VLA, world model, inverse dynamics and video generation modes. The repo has checkpoints on Hugging Face, inference code and training code for a three-stage pipeline.

- **+** Three released checkpoints: Wan2.2 pretrain, latent-action pretrain, and RoboTwin2 fine-tuned
- **+** One model covers VLA, inverse dynamics, video generation and joint video-action prediction
- **+** Reports 87.02% average success on RoboTwin 2.0 simulation, multi-task training
- **+** Training code plus LeRobotDataset and MultiLeRobotDataset support
- **−** Training needs more than 80 GB VRAM (A100 80GB, H100 or B200)
- **−** Inference needs over 24 GB VRAM, about 41 GB without pre-encoded T5
- **−** Needs flash-attn and PyTorch 2.7.1 with CUDA 12.8; no Docker setup
- **−** Real-world inference is minimal and without a robot environment

<sub>GPU required · Needs PyTorch 2.7.1 (CUDA 12.8), flash-attn, Wan2.2-TI2V-5B, Qwen3-VL-2B-Instruct, lerobot 0.3.2 (optional) · Models: Wan2.2-5B, Qwen3-VL-2B, LeRobotDataset, RoboTwin 2.0 · [Repo](https://github.com/thu-ml/motus) · [📖 Docs ↗](https://arxiv.org/abs/2512.13030) · [🌐 Site ↗](https://motus-robotics.github.io/motus) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/motus/)</sub>

<a name="clip"></a>
### #&#8288;117 [clip](https://github.com/openai/clip) <sub>score [38](../README.md#-how-we-rank "Score 38/100. Adoption: widely used (95) · Freshness: slowing (31) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 35k · MIT · Mar 2026</sub>

**OpenAI's reference PyTorch code and weights for contrastive image-text embeddings.**

CLIP is a Python package that loads OpenAI's pretrained image-text models and exposes encode_image, encode_text and a similarity forward pass. It supports zero-shot image classification from natural-language labels and feature extraction for linear-probe training. The README targets PyTorch 1.7.1 or later on CUDA or CPU, with weights downloaded on demand.

- **+** Small API: clip.load, clip.tokenize, encode_image, encode_text
- **+** Zero-shot classification from text labels without task-specific training
- **+** MIT license; runs on CPU or CUDA GPU
- **+** README has runnable zero-shot and linear-probe examples on CIFAR-100
- **−** Inference and evaluation only; no training code in this repo
- **−** Installed from git via pip; no tagged releases
- **−** Text context length defaults to 77 tokens
- **−** Larger independently trained models are in OpenCLIP, not here

<sub>GPU optional · Needs PyTorch 1.7.1+, torchvision, ftfy, regex, tqdm · Models: CLIP ViT-B/32, other names via clip.available_models() · [Repo](https://github.com/openai/clip) · [▶️ Demo ↗](https://colab.research.google.com/github/openai/clip/blob/master/notebooks/Interacting_with_CLIP.ipynb) · [🌐 Site ↗](https://openai.com/blog/clip/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/clip/)</sub>

<a name="ask-anything"></a>
### #&#8288;118 [ask-anything](https://github.com/opengvlab/ask-anything) <sub>score [38](../README.md#-how-we-rank "Score 38/100. Adoption: popular (54) · Freshness: recent (73) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.4k · MIT · Jul 2026</sub>

**Video chat models and code for asking questions about video and images.**

Ask-Anything is OpenGVLab's VideoChat family: code, checkpoints and demos for chatting about video and images. It includes end-to-end VideoChat, VideoChat2 (UMT plus Vicuna, Mistral, Phi3 and HD variants), and text-bridged versions using ChatGPT, StableLM, MOSS and MiniGPT-4. It also hosts the MVBench benchmark and 2M instruction-tuning samples.

- **+** Multiple variants: VideoChat2 on Mistral, Phi3 and HD, plus ChatGPT-based pipelines
- **+** Releases MVBench benchmark and 2M instruction-tuning samples alongside the models
- **+** Hosted demos on Hugging Face Spaces, OpenXLab and vchat.opengvlab.com
- **+** Reports scores such as 60.4% on MVBench and 54.8% on Video-MME (HD)
- **−** Research code split across subfolders and branches, with no single install path
- **−** Newer work moved to separate repos (VideoChat-Flash, VideoChat3), so this repo acts as an index
- **−** No releases, Docker setup or packaged server in the repo
- **−** Text-based variant depends on external ChatGPT access

<sub>Needs ChatGPT (text-based variant) · Models: VideoChat, VideoChat2, Vicuna, Mistral, Phi3 · [Repo](https://github.com/opengvlab/ask-anything) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/ask-anything/)</sub>

<a name="hle"></a>
### #&#8288;119 [hle](https://github.com/centerforaisafety/hle) <sub>score [38](../README.md#-how-we-rank "Score 38/100. Adoption: niche (28) · Freshness: active (97) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.8k · MIT · Sep 2026</sub>

**Benchmark of 2,500 expert-written questions with an OpenAI-API evaluation script.**

Humanity's Last Exam (HLE) is a multi-modal benchmark of 2,500 multiple-choice and short-answer questions across dozens of subjects, written by subject-matter experts. The repo links the Hugging Face dataset (cais/hle) and includes scripts that query a model through the openai-python interface and then grade the answers with a judge model, reporting accuracy and calibration error.

- **+** Questions are closed-ended, so grading is automated by a judge script
- **+** Dataset loads with one datasets.load_dataset call from Hugging Face
- **+** Includes a canary string to help filter the data out of training corpora
- **+** Evaluation reports accuracy with confidence interval and calibration error
- **−** Evaluation scripts only support OpenAI-style APIs; other providers need an compatible endpoint
- **−** Judge step needs a hosted model, adding API cost and a dependency
- **−** Not a model or runtime; it only measures models
- **−** Dataset questions have known errors; feedback is collected through an external form

<sub>no GPU · Needs openai-python, Hugging Face datasets, OpenAI-compatible API · Models: OpenAI-compatible chat API models · [Repo](https://github.com/centerforaisafety/hle) · [🌐 Site ↗](https://lastexam.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/hle/)</sub>

<a name="ovis"></a>
### #&#8288;120 [ath-maas/ovis](https://github.com/ath-maas/ovis) <sub>score [38](../README.md#-how-we-rank "Score 38/100. Adoption: niche (21) · Freshness: recent (72) · Maintenance: patchy (33) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.5k · Apache-2.0 · Jul 2026</sub>

**Multimodal LLM family aligning visual and text embeddings.**

Ovis (Open VISion) is a multimodal LLM architecture that structurally aligns visual and textual embeddings. The repo covers Ovis2.5-2B and 9B (siglip2-so400m ViT with Qwen3-1.7B or Qwen3-8B) plus earlier versions. It includes transformers and vLLM inference examples, a Gradio demo UI, and DeepSpeed-based SFT scripts.

- **+** Ovis2.5 has an optional thinking mode with a configurable thinking budget
- **+** Serves via vLLM with an OpenAI-compatible API and image pixel limits
- **+** Handles single-image, multi-image, video and text-only inputs
- **+** In-repo SFT scripts, with ms-swift as an alternative for fine-tuning
- **−** Only two current model sizes: Ovis2.5 2B and 9B
- **−** No Docker image or compose file provided
- **−** Tested only on Python 3.10, Torch 2.4.0, Transformers 4.51.3
- **−** Gradio web UI is a demo script, not a full chat front-end

<sub>Needs PyTorch, Transformers, DeepSpeed, vLLM · Models: Ovis2.5-2B, Ovis2.5-9B, Ovis2, Ovis1.6, GPTQ-Int4 · port 8001 · [Repo](https://github.com/ath-maas/ovis) · [▶️ Demo ↗](https://huggingface.co/spaces/AIDC-AI/Ovis2.5-9B) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/ovis/)</sub>

<a name="omdet"></a>
### #&#8288;121 [omdet](https://github.com/om-ai-lab/omdet) <sub>score [38](../README.md#-how-we-rank "Score 38/100. Adoption: niche (17) · Freshness: active (100) · Maintenance: weak (10) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.4k · Apache-2.0 · Dec 2026</sub>

**Real-time open-vocabulary object detector driven by text prompts.**

Official PyTorch implementation of OmDet-Turbo, a transformer-based open-vocabulary detector that finds objects from class names given as text. It uses an Efficient Fusion Head to reduce multimodal fusion cost. The repo provides a Tiny Swin-T model, a demo script, an API server on port 8000, and ONNX export, with zero-shot scores of 42.5 AP on COCO and 30.3 on LVIS.

- **+** Tiny model reports 21.5 FPS in PyTorch and 140.0 FPS with TensorRT
- **+** Detects arbitrary text-prompted classes zero-shot (COCO 42.5, LVIS 30.3 AP)
- **+** Ships demo script, HTTP API server with /docs page, and ONNX export
- **+** Integrated into Hugging Face Transformers 4.45.0; weights also on ModelScope
- **−** Model zoo lists only the Tiny Swin-T weights; Base weights are not linked
- **−** ONNX export has fixed input sizes and no post-processing by default
- **−** No training instructions, inference and export only
- **−** Model and CLIP checkpoints must be downloaded manually into a resources folder

<sub>Needs PyTorch, CLIP ViT-B-16 checkpoint · Models: OmDet-Turbo-Tiny (Swin-T), ONNX export · port 8000 · [Repo](https://github.com/om-ai-lab/omdet) · [🌐 Site ↗](https://arxiv.org/abs/2403.06892) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/omdet/)</sub>

<a name="lyra"></a>
### #&#8288;122 [nv-tlabs/lyra](https://github.com/nv-tlabs/lyra) <sub>score [37](../README.md#-how-we-rank "Score 37/100. Adoption: popular (50) · Freshness: recent (74) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.0k · Apache-2.0 · Jul 2026</sub>

**NVIDIA research code for generating explorable 3D worlds from images.**

Official implementations of NVIDIA's Lyra 1.0 and Lyra 2.0 generative 3D world models. Lyra 1.0 produces feed-forward 3D and 4D scenes from a single image or video via video diffusion self-distillation. Lyra 2.0 targets long-horizon, 3D-consistent explorable worlds and ships a GUI plus training code. Weights are on Hugging Face.

- **+** Covers two model generations, each with a paper and Hugging Face weights
- **+** Lyra 2.0 includes a GUI and training code, not only inference
- **+** Source code under Apache-2.0; model licenses are stated per version
- **−** Top-level README has no install or usage steps; details live in Lyra-1 and Lyra-2 folders
- **−** Model weights carry separate licenses that must be checked per version
- **−** No Docker setup and no tagged releases
- **−** Research code; hardware requirements are not given at the top level

<sub>Models: Lyra 1.0, Lyra 2.0 · [Repo](https://github.com/nv-tlabs/lyra) · [🌐 Site ↗](https://research.nvidia.com/labs/sil/projects/lyra2/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/lyra/)</sub>

<a name="internvideo"></a>
### #&#8288;123 [internvideo](https://github.com/opengvlab/internvideo) <sub>score [37](../README.md#-how-we-rank "Score 37/100. Adoption: known (43) · Freshness: recent (67) · Maintenance: weak (0) · Agent-ready: minimal (40) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.4k · Apache-2.0 · Jul 2026</sub>

**Video foundation models, checkpoints and datasets from Shanghai AI Lab.**

Research repository for the InternVideo model series (InternVideo, InternVideo2, 2.5, 3 and Next), covering video encoders and video-language chat models. It also hosts InternVid, a video-text dataset with 230M annotated pairs in its full version, plus video instruction data. Code and Hugging Face checkpoints are provided per sub-project, including distilled InternVideo2-S/B/L models.

- **+** Covers several model generations, including an 8B InternVideo3 instruct model and InternVideo2-1B
- **+** Releases large datasets: InternVid full (230M video-text pairs) and InternVideo3 long-video SFT data
- **+** Distilled InternVideo2-S/B/L and a MobileCLIP-based VideoCLIP for smaller hardware
- **+** Apache-2.0 license with checkpoints published on Hugging Face
- **−** Research code split across sub-folders, each with its own setup and model zoo
- **−** Top-level README has no install, usage or hardware instructions
- **−** No Docker image or packaged inference server
- **−** No tagged releases; versions are tracked only through README updates

<sub>Models: InternVideo, InternVideo2, InternVideo2.5, InternVideo3, InternVideo-Next · [Repo](https://github.com/opengvlab/internvideo) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/internvideo/)</sub>

<a name="yolov13"></a>
### #&#8288;124 [yolov13](https://github.com/imoonlab/yolov13) <sub>score [37](../README.md#-how-we-rank "Score 37/100. Adoption: niche (27) · Freshness: recent (70) · Maintenance: weak (26) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.7k · AGPL-3.0 · Dec 2026</sub>

**YOLOv13 real-time object detection models built on the Ultralytics codebase.**

YOLOv13 is a research implementation of a real-time object detector, forked from Ultralytics, with Nano, Small, Large and X-Large variants. It adds hypergraph-based feature correlation (HyperACE), a full-pipeline feature distribution scheme (FullPAD) and depthwise-separable blocks. Training, validation, prediction and export to ONNX or TensorRT go through the Ultralytics YOLO Python API, with pretrained COCO weights on the releases page.

- **+** Reported COCO AP50:95 of 41.6 (N), 48.0 (S), 53.4 (L), 54.8 (X), above YOLOv12 at each size
- **+** Pretrained weights for four sizes, usable through the familiar Ultralytics YOLO API
- **+** Exports to ONNX and TensorRT; community ports to Ascend, RKNN and Android are linked
- **+** Includes a FastAPI REST example and public demos on Hugging Face Spaces and HyperAI
- **−** Latency in the README table is higher than YOLOv12 at every size, e.g. 14.67 ms vs 12.46 ms for X
- **−** AGPL-3.0 license restricts closed-source and network-service use
- **−** Install instructions pin a Flash Attention wheel for Python 3.11, CUDA 11 and Linux
- **−** Last release was 2025-06-22; the README gives no versioned release notes

<sub>GPU optional · Docker · Needs Ultralytics, PyTorch, Flash Attention, Python 3.11 · Models: YOLOv13 N/S/L/X .pt weights, ONNX export, TensorRT export · [Repo](https://github.com/imoonlab/yolov13) · [▶️ Demo ↗](https://huggingface.co/spaces/atalaydenknalbant/Yolov13) · [📖 Docs ↗](https://arxiv.org/abs/2506.17733) · [🌐 Site ↗](https://github.com/iMoonLab) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/yolov13/)</sub>

<a name="neohorse"></a>
### #&#8288;125 [neohorse](https://github.com/tokenrhythm/neohorse) <sub>score [37](../README.md#-how-we-rank "Score 37/100. Adoption: niche (25) · Freshness: active (99) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.7k · Apache-2.0 · Sep 2026</sub>

**Open-weight 4B and 9B agent LLMs, plus a 4B decision model.**

NeoHorse is a family of open-weight models post-trained from Qwen3.5 for tool use, coding and instruction following, released at 4B and 9B. NeoHorse-Jev-4B builds on the 4B model and uses prefill-only inference to return structured decisions and probabilities (Choice, Noul, Score) for routing or workflow control. Weights are on Hugging Face and ModelScope, with GGUF and MLX variants.

- **+** Apache-2.0 weights at 4B and 9B, with GGUF (BF16, 8/5/4-bit) and MLX builds
- **+** Native context of 262,144 tokens, per the model details table
- **+** Jev-4B reports 77.70 average over six decision benchmarks, top among four models with full results
- **+** Technical report on arXiv describes the routing harness and post-training method
- **−** Repo is mostly documentation; no serving code or runtime visible in the provided README
- **−** Jev needs its full model bundle and a matching runtime or backend adapter
- **−** NeoHorse-1-4B trails Nanbeige-4.2-3B on BFCL v4 and HumanEval in its own tables
- **−** No tagged releases; benchmark results are self-reported

<sub>Models: Safetensors BF16, GGUF, MLX, Qwen3.5-4B base, Qwen3.5-9B base · [Repo](https://github.com/tokenrhythm/neohorse) · [📖 Docs ↗](https://arxiv.org/abs/2609.08183) · [🌐 Site ↗](https://tokenrhythm.ai/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/neohorse/)</sub>

<a name="wall-x"></a>
### #&#8288;126 [wall-x](https://github.com/x-square-robot/wall-x) <sub>score [37](../README.md#-how-we-rank "Score 37/100. Adoption: niche (16) · Freshness: active (100) · Maintenance: weak (7) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.4k · Apache-2.0 · Dec 2026</sub>

**Training and inference code for Wall-OSS vision-language-action robot models.**

Wall-X is the training and inference codebase for the WALL-OSS embodied foundation models, which output robot action chunks from vision and language input. It covers LeRobot dataset fine-tuning with an FSDP trainer, flow-matching and FAST action branches, a WebSocket serving script, and LIBERO and open-loop evaluation. CUDA operators compile at install time.

- **+** Includes fine-tuning (FSDP trainer, LeRobot data) and inference serving in one repo
- **+** Ships WebSocket server plus open-loop and LIBERO simulator evaluation scripts
- **+** Four checkpoints on Hugging Face, including WALL-OSS-0.5, FLOW and FAST variants
- **+** Apache-2.0 license
- **−** Heavy setup: conda, flash-attn 2.8.3 source build, DMuon, LeRobot, CUDA extensions
- **−** Documented only for Ubuntu 22.04, Python 3.10 and CUDA 12.x
- **−** No Docker image or tagged release; install is editable from source
- **−** Real use needs a robot or simulator setup beyond open-loop checks

<sub>GPU required · Needs PyTorch, flash-attn 2.8.3, LeRobot, DMuon, CUDA 12.x, conda · Models: WALL-OSS-0.5, WALL-OSS-FLOW-0.1, WALL-OSS-FLOW, WALL-OSS-FAST · port 32195 · [Repo](https://github.com/x-square-robot/wall-x) · [🌐 Site ↗](https://x2robot.com/en/research/68bc2cde8497d7f238dde690) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/wall-x/)</sub>

<a name="ml-simplefold"></a>
### #&#8288;127 [ml-simplefold](https://github.com/apple-aiml-research/ml-simplefold) <sub>score [37](../README.md#-how-we-rank "Score 37/100. Adoption: niche (8) · Freshness: active (100) · Maintenance: weak (16) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.1k · MIT · Dec 2026</sub>

**Flow-matching protein structure predictor built from plain transformer layers.**

Reference code for the SimpleFold paper: a protein folding model that predicts 3D structure from FASTA input using general-purpose transformers and a flow-matching objective, without triangle attention or pair representations. Checkpoints range from 100M to 3B parameters, with inference on PyTorch or MLX for Apple silicon. The repo also includes evaluation scripts for CASP14, CAMEO22, Apo and CoDNaS, plus Hydra-configured training with an FSDP option.

- **+** Six model sizes (100M to 3B) selectable with one CLI flag
- **+** Inference backends for both PyTorch and MLX on Apple silicon
- **+** Samples multiple conformers per target and can output pLDDT
- **+** Includes data processing, training and FSDP configs, plus published benchmark predictions
- **−** Example inference uses 500 steps, which is likely slow for larger models
- **−** Evaluation needs the OpenStructure docker image and a compiled TMscore binary
- **−** Training data prep needs a Redis server and large dataset downloads
- **−** Code and model weights are under separate licenses (LICENSE and LICENSE_MODEL)

<sub>Needs PyTorch, MLX (optional, Apple silicon), Redis (training data prep), OpenStructure docker (evaluation), TMscore (evaluation) · Models: SimpleFold 100M, SimpleFold 360M, SimpleFold 700M, SimpleFold 1.1B, SimpleFold 1.6B · [Repo](https://github.com/apple-aiml-research/ml-simplefold) · [📖 Docs ↗](https://arxiv.org/abs/2509.18480) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/ml-simplefold/)</sub>

<a name="mimo-audio"></a>
### #&#8288;128 [mimo-audio](https://github.com/xiaomimimo/mimo-audio) <sub>score [37](../README.md#-how-we-rank "Score 37/100. Adoption: niche (6) · Freshness: active (100) · Maintenance: weak (16) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.1k · Apache-2.0 · Dec 2026</sub>

**7B audio language model for speech understanding, TTS and voice conversion.**

MiMo-Audio is Xiaomi's audio language model family: a 1.2B-parameter tokenizer (25 Hz, 8-layer RVQ) plus 7B Base and Instruct models pretrained on over 100 million hours of audio. The repo provides a Gradio demo app and example inference scripts for few-shot tasks such as voice conversion, style transfer and speech editing, and for instruction-following dialogue and TTS. Weights are on Hugging Face.

- **+** Base model shows few-shot in-context learning on audio tasks like voice conversion and speech editing
- **+** Ships tokenizer, Base and Instruct weights plus a local Gradio demo and example scripts
- **+** Separate MiMo-Audio-Eval toolkit covers the benchmarks reported in the paper
- **+** Apache-2.0 license; hosted Hugging Face Space to try it without installing
- **−** Linux only with CUDA >= 12.0 and Python 3.12; no CPU or macOS path documented
- **−** Requires flash-attn 2.7.4.post1, which may need a long compile or a prebuilt wheel
- **−** No OpenAI-compatible server or API; inference is via Gradio app and example scripts
- **−** No tagged releases and no Docker image provided

<sub>GPU required · Needs Python 3.12, CUDA >= 12.0, flash-attn 2.7.4.post1, Gradio · Models: MiMo-Audio-Tokenizer, MiMo-Audio-7B-Base, MiMo-Audio-7B-Instruct · [Repo](https://github.com/xiaomimimo/mimo-audio) · [▶️ Demo ↗](https://huggingface.co/spaces/XiaomiMiMo/mimo_audio_chat) · [🌐 Site ↗](https://xiaomimimo.github.io/MiMo-Audio-Demo) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/mimo-audio/)</sub>

<a name="alphafold"></a>
### #&#8288;129 [alphafold](https://github.com/google-deepmind/alphafold) <sub>score [36](../README.md#-how-we-rank "Score 36/100. Adoption: widely used (86) · Freshness: quiet (29) · Maintenance: weak (4) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 15k · Apache-2.0 · Apr 2026</sub>

**Protein structure prediction inference pipeline from AlphaFold v2, including Multimer.**

Runs the AlphaFold v2 inference pipeline: takes FASTA sequences, searches genetic databases for MSAs and templates, and predicts 3D structures with monomer, pTM and Multimer model presets. It is driven by a Docker wrapper (run_docker.py) and requires a Linux machine with an NVIDIA GPU. Code is Apache-2.0; the model parameters are CC BY 4.0.

- **+** Presets for monomer, CASP14 ensemble, pTM and AlphaFold-Multimer complexes
- **+** Reduced_dbs preset runs with 8 CPU cores, 8 GB RAM and 600 GB disk
- **+** Download scripts fetch databases and parameters; MSAs can be reused via --use_precomputed_msas
- **+** README publishes A100 runtimes by residue count, from 4.9 s at 100 to 18,824 s at 5,000
- **−** Full databases need about 556 GB download and 2.62 TB unpacked
- **−** Linux only; requires a modern NVIDIA GPU and the NVIDIA Container Toolkit
- **−** Last release was 2023-04-05; Multimer described as work in progress
- **−** Model parameters are CC BY 4.0, separate from the Apache-2.0 code

<sub>RAM ≥ 8 GB · GPU required · Docker · Needs Docker, NVIDIA Container Toolkit, aria2c, rsync, BFD, MGnify, PDB70, PDB mmCIF, UniRef30, UniRef90, UniProt · Models: AlphaFold v2 monomer, monomer_casp14, monomer_ptm, AlphaFold-Multimer · [Repo](https://github.com/google-deepmind/alphafold) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/alphafold/)</sub>

<a name="magi-1"></a>
### #&#8288;130 [magi-1](https://github.com/sandai-org/magi-1) <sub>score [36](../README.md#-how-we-rank "Score 36/100. Adoption: popular (58) · Freshness: recent (62) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.8k · Apache-2.0 · Jun 2026</sub>

**Autoregressive video generation model with open weights and inference code.**

MAGI-1 generates video chunk by chunk (24 frames per chunk), with up to four chunks denoised concurrently. The repo has inference code and weights for 24B and 4.5B models, plus distilled and fp8-quantized variants. It supports text-to-video, image-to-video and video-to-video, driven by run.sh scripts and JSON configs.

- **+** 4.5B models run on one RTX 4090; distill+fp8 needs 12GB with window_size 1
- **+** Supports t2v, i2v and v2v, so existing video can be continued
- **+** Distilled and fp8-quantized checkpoints lower hardware needs for the 24B model
- **+** Apache-2.0 code, with base, distill and quant weights on Hugging Face
- **−** 24B models need 8x H100/H800; quantized needs 4x H100 or 8x RTX 4090
- **−** No web UI or API server; inference runs through run.sh scripts
- **−** Source install pins Python 3.10, PyTorch 2.4 and CUDA 12.4
- **−** No tagged releases; the Docker command uses --privileged and host networking

<sub>GPU required · Needs PyTorch 2.4.0, CUDA 12.4, ffmpeg 4.4, MagiAttention (optional, Hopper GPUs), T5 and VAE weights from Hugging Face · Models: MAGI-1 24B, MAGI-1 4.5B, MAGI-1.1 24B, distill, distill+fp8_quant · [Repo](https://github.com/sandai-org/magi-1) · [▶️ Demo ↗](https://magi.sand.ai) · [📖 Docs ↗](https://arxiv.org/abs/2505.13211) · [🌐 Site ↗](https://sand.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/magi-1/)</sub>

<a name="tribev2"></a>
### #&#8288;131 [tribev2](https://github.com/facebookresearch/tribev2) <sub>score [36](../README.md#-how-we-rank "Score 36/100. Adoption: popular (55) · Freshness: recent (64) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.4k · custom license · Jun 2026</sub>

**Pretrained model predicting fMRI brain responses to video, audio and text.**

TRIBE v2 is a multimodal Transformer that predicts fMRI responses on the fsaverage5 cortical mesh (~20k vertices) from video, audio or text input, for an "average" subject. Pretrained weights load from Hugging Face, and the repo includes a PyTorch Lightning training pipeline with Slurm grid configs. Text input is converted to speech and transcribed for word-level timings.

- **+** Pretrained weights on Hugging Face load in a few lines of Python
- **+** Accepts video, audio or text and returns per-timestep vertex predictions
- **+** Includes training code, study definitions and Slurm grid scripts
- **+** Colab notebook and hosted demo with brain visualizations
- **−** CC BY-NC 4.0 license forbids commercial use
- **−** Predicts only an average subject, not individual brains
- **−** Research code for neuroscience; no serving API or UI
- **−** Training needs external fMRI datasets and Slurm for grid runs

<sub>Needs Python 3.11+, PyTorch Lightning (training), Weights & Biases (training), Slurm (grid search) · Models: facebook/tribev2 (Hugging Face), fsaverage5 cortical mesh · [Repo](https://github.com/facebookresearch/tribev2) · [▶️ Demo ↗](https://aidemos.atmeta.com/tribev2/) · [📖 Docs ↗](https://arxiv.org/abs/2605.04326) · [🌐 Site ↗](https://huggingface.co/facebook/tribev2) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/tribev2/)</sub>

<a name="cogagent"></a>
### #&#8288;132 [cogagent](https://github.com/zai-org/cogagent) <sub>score [36](../README.md#-how-we-rank "Score 36/100. Adoption: niche (10) · Freshness: active (100) · Maintenance: weak (10) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.2k · Apache-2.0 · Oct 2026</sub>

**Open 9B vision-language model that reads screenshots and outputs GUI actions.**

CogAgent-9B-20241220 is a GLM-4V-9B-based vision-language model that takes a screenshot, a task and step history, and returns a grounded GUI operation such as CLICK with a bounding box. It supports Windows, macOS and Android screens in Chinese and English. The repo provides transformers inference scripts, a Gradio-style web demo, and SFT/LoRA fine-tuning code.

- **+** Returns grounded actions with box coordinates for Windows, macOS and Android screenshots
- **+** Selectable output formats, e.g. Action-Operation-Sensitive flags sensitive operations
- **+** Includes SFT and LoRA fine-tuning code plus INT4/INT8 inference options
- **+** Weights on HuggingFace, ModelScope, WiseModel and Ascend-targeted Modelers
- **−** Needs about 29GB VRAM at BF16; INT4 (about 8GB) is discouraged for quality loss
- **−** Not conversational: no continuous dialogue, caller must build the history string
- **−** Output is a strict-format string, not JSON, so callers must parse it themselves
- **−** Online demo cannot control a computer; LoRA fine-tuning needs 70GB on one GPU

<sub>GPU required · Needs PyTorch, transformers · Models: cogagent-9b-20241220, GLM-4V-9B base, BF16, INT8, INT4 · port 7860 · [Repo](https://github.com/zai-org/cogagent) · [▶️ Demo ↗](https://huggingface.co/spaces/THUDM-HF-SPACE/CogAgent-Demo) · [📖 Docs ↗](https://cogagent.aminer.cn/blog#/articles/cogagent-9b-20241220-technical-report) · [🌐 Site ↗](https://cogagent.aminer.cn/home) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/cogagent/)</sub>

<a name="chinese-llama-alpaca"></a>
### #&#8288;133 [chinese-llama-alpaca](https://github.com/ymcui/chinese-llama-alpaca) <sub>score [35](../README.md#-how-we-rank "Score 35/100. Adoption: widely used (89) · Freshness: quiet (28) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 19k · Apache-2.0 · Apr 2026</sub>

**Chinese-vocabulary LLaMA and Alpaca LoRA weights with pretraining and tuning scripts.**

Releases LoRA weights that extend LLaMA with a Chinese vocabulary (49,953 tokens) and add Chinese pretraining and instruction tuning, in 7B, 13B and 33B sizes. The LoRA files must be merged with the original LLaMA weights, which are not distributed. Includes merge, quantization, inference and training scripts. The authors recommend moving to their later Llama-3-based project.

- **+** Extended Chinese vocabulary improves Chinese encoding efficiency over the original LLaMA tokenizer
- **+** Pretraining and instruction-tuning scripts are published, so models can be trained further
- **+** Works with llama.cpp, transformers, text-generation-webui, LlamaChat, LangChain and privateGPT
- **+** Weights on Hugging Face and ModelScope, with SHA256 checksums listed
- **−** Original LLaMA weights are required and not provided; LoRA merge is a manual step
- **−** Built on first-generation LLaMA, whose license forbids commercial use
- **−** Superseded by the authors' Alpaca-2 and Alpaca-3 projects; last release July 2023
- **−** README is Chinese-first; C-Eval scores for the 7B models are low

<sub>GPU optional · Needs Original LLaMA weights, transformers, PEFT, llama.cpp · Models: LLaMA 7B/13B/33B LoRA, Alpaca Plus/Pro, HF transformers, llama.cpp 8-bit and 4-bit quantized · [Repo](https://github.com/ymcui/chinese-llama-alpaca) · [▶️ Demo ↗](http://llm-arena.ymcui.com/) · [📖 Docs ↗](https://github.com/ymcui/Chinese-LLaMA-Alpaca/wiki) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/chinese-llama-alpaca/)</sub>

<a name="bagel"></a>
### #&#8288;134 [bytedance-seed/bagel](https://github.com/bytedance-seed/bagel) <sub>score [35](../README.md#-how-we-rank "Score 35/100. Adoption: popular (70) · Freshness: slowing (46) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 6.2k · Apache-2.0 · May 2026</sub>

**Open multimodal model for image understanding, text-to-image and image editing.**

BAGEL is a 7B-active (14B total) Mixture-of-Transformer-Experts model that handles visual understanding, text-to-image generation and image editing in one checkpoint. The repo provides inference code, a Gradio web app with NF4 and INT8 quantization modes, and training and evaluation scripts. Weights are on Hugging Face as BAGEL-7B-MoT.

- **+** One checkpoint covers understanding, generation and editing; reports GenEval 0.82 and MMBench 85.0
- **+** Includes training (scripts/train.sh) and evaluation scripts for VLM, T2I and editing benchmarks
- **+** Gradio app offers an NF4 mode for 12-32GB VRAM GPUs
- **+** Apache-2.0; community ComfyUI node, Dockerfiles and DF11/INT8 weights exist
- **−** Full-precision app needs a 32GB+ VRAM GPU or multiple GPUs
- **−** Requires flash_attn==2.5.8, which complicates setup
- **−** README advises against the INT8 mode; quantized inference is community-contributed
- **−** No tagged release; Dockerfiles are linked from issues, not shipped in the repo

<sub>GPU required · Needs Python 3.10, conda, flash_attn 2.5.8, Hugging Face Hub · Models: BAGEL-7B-MoT safetensors, NF4, INT8, DF11 · [Repo](https://github.com/bytedance-seed/bagel) · [▶️ Demo ↗](https://demo.bagel-ai.org/) · [🌐 Site ↗](https://bagel-ai.org/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/bagel/)</sub>

<a name="boltz"></a>
### #&#8288;135 [boltz](https://github.com/jwohlwend/boltz) <sub>score [35](../README.md#-how-we-rank "Score 35/100. Adoption: popular (61) · Freshness: slowing (44) · Maintenance: weak (12) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.4k · MIT · May 2026</sub>

**Open biomolecular structure and binding affinity prediction models.**

Boltz is a family of open biomolecular interaction models, Boltz-1 and Boltz-2, run through a `boltz predict` CLI that reads YAML inputs. Boltz-2 predicts complex structures and ligand binding affinity, reporting a binder probability and a log10(IC50) value. Code and weights are MIT licensed and install from PyPI.

- **+** Code and weights both MIT-licensed, usable commercially
- **+** Boltz-2 outputs affinity: binder probability and log10(IC50) value
- **+** Batch prediction from a directory of YAML files with one CLI command
- **+** Uses NVIDIA cuEquivariance kernels on recent GPUs; Tenstorrent via a fork
- **−** Boltz-2 training code and evaluation scripts are not yet released
- **−** CPU mode works but is significantly slower than GPU
- **−** The --use_msa_server option sends sequences to a remote MSA server
- **−** No Docker image or compose file provided

<sub>GPU optional · Needs Python, MSA server (via --use_msa_server), NVIDIA cuEquivariance (optional) · Models: Boltz-1, Boltz-2 · [Repo](https://github.com/jwohlwend/boltz) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/boltz/)</sub>

<a name="hunyuanimage-3-0"></a>
### #&#8288;136 [hunyuanimage-3.0](https://github.com/tencent-hunyuan/hunyuanimage-3.0) <sub>score [35](../README.md#-how-we-rank "Score 35/100. Adoption: popular (54) · Freshness: recent (64) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.3k · custom license · Jun 2026</sub>

**80B-parameter MoE model for text-to-image generation and image editing.**

Inference code and weights for HunyuanImage-3.0, an autoregressive multimodal model (80B total, 13B active parameters, 64 experts) that generates images from text. The Instruct variants add image-to-image editing, multi-image fusion and a reasoning step that rewrites prompts. Runs through Transformers or a CLI script, with optional FlashInfer MoE kernels and vLLM support.

- **+** Instruct checkpoint supports image editing, multi-image fusion and prompt rewriting with reasoning
- **+** Distilled checkpoint recommends 8 sampling steps instead of 50
- **+** FlashInfer MoE kernels and vLLM support for faster inference
- **+** Weights on HuggingFace with a Transformers example and CLI demo scripts
- **−** Recommended VRAM is at least 3 x 80 GB for base, 8 x 80 GB for Instruct
- **−** License is reported as NOASSERTION, not a standard SPDX identifier; check terms
- **−** Base model prompt enhancement needs a Tencent Cloud API key
- **−** First run with FlashInfer takes about 10 minutes for kernel compilation

<sub>GPU required · Docker · Needs PyTorch 2.8.0 (CUDA 12.8), Transformers, FlashInfer 0.5.0 (optional), Gradio (optional), tencentcloud-sdk-python (base model prompt enhancement) · Models: HunyuanImage-3.0, HunyuanImage-3.0-Instruct, HunyuanImage-3.0-Instruct-Distil · port 443 · [Repo](https://github.com/tencent-hunyuan/hunyuanimage-3.0) · [▶️ Demo ↗](https://hunyuan.tencent.com/chat/HunyuanDefault?from=modelSquare&modelId=Hunyuan-Image-3.0-Instruct) · [🌐 Site ↗](https://hunyuan.tencent.com/image) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/hunyuanimage-3-0/)</sub>

<a name="deepdanbooru"></a>
### #&#8288;137 [deepdanbooru](https://github.com/kichangkim/deepdanbooru) <sub>score [35](../README.md#-how-we-rank "Score 35/100. Adoption: known (49) · Freshness: recent (68) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.0k · MIT · Jul 2026</sub>

**TensorFlow tagger that predicts Danbooru tags for anime-style images.**

DeepDanbooru is a Python CLI that trains and runs a TensorFlow multi-label classifier to estimate Danbooru-style tags for anime-style images. It has commands to create a project, download the tag list, build a filtered training database from a SQLite dataset, train, and evaluate images or folders. A hosted web demo is linked for trying it without installing.

- **+** CLI covers the full loop: create-project, train-project, evaluate
- **+** Trains on your own images using a simple SQLite plus folder dataset layout
- **+** Tag list is a plain newline-separated tags.txt you can edit or replace
- **+** Hosted web demo available for trying tagging without installing
- **−** Targets anime-style images and Danbooru tags only
- **−** Downloading the latest tags needs a Danbooru account and API key
- **−** README gives no pretrained model download or link
- **−** Requires Python 3.11 and TensorFlow 2.17+; no Docker image provided

<sub>Needs Python 3.11, tensorflow>=2.17.0, tensorflow-io, scikit-image, SQLite dataset · Models: TensorFlow · [Repo](https://github.com/kichangkim/deepdanbooru) · [▶️ Demo ↗](https://apps.kanotype.net/deepdanbooru/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/deepdanbooru/)</sub>

<a name="joyai-image"></a>
### #&#8288;138 [joyai-image](https://github.com/jd-opensource/joyai-image) <sub>score [35](../README.md#-how-we-rank "Score 35/100. Adoption: known (38) · Freshness: recent (80) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.2k · Apache-2.0 · Aug 2026</sub>

**Open image editing and generation model with spatial editing and camera control.**

JoyAI-Image pairs an 8B multimodal LLM with a 16B MMDiT for image understanding, text-to-image generation and instruction-based editing. The repo provides CLI inference scripts, Diffusers and ComfyUI checkpoints, and prompt templates for object move, object rotation and camera control. An Edit-Plus variant handles multi-image editing.

- **+** Spatial editing prompts for object move, rotation and camera yaw/pitch/zoom
- **+** Checkpoints for Diffusers and ComfyUI; Diffusers has JoyImageEditPipeline
- **+** Apache-2.0 with weights on Hugging Face and ModelScope
- **+** Edit-Plus variant supports multi-image composition and editing
- **−** Requires a CUDA GPU, torch >= 2.8 and Flash Attention 3 kernels
- **−** Distilled faster variant is listed as to be released
- **−** Diffusers pipeline needs a source install until a release after 0.38.0
- **−** Prompt rewriting option defaults to gpt-5, an external API

<sub>GPU required · Needs PyTorch >= 2.8, transformers >= 4.57.0, < 4.58.0, diffusers >= 0.34.0, kernels (Flash Attention 3) · Models: JoyAI-Image-Edit, JoyAI-Image-Edit-Plus, JoyAI-Image-Und, Diffusers, ComfyUI · [Repo](https://github.com/jd-opensource/joyai-image) · [▶️ Demo ↗](https://huggingface.co/spaces/stevengrove/JoyAI-Image-Edit) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/joyai-image/)</sub>

<a name="chai-lab"></a>
### #&#8288;139 [chai-lab](https://github.com/chaidiscovery/chai-lab) <sub>score [35](../README.md#-how-we-rank "Score 35/100. Adoption: known (34) · Freshness: recent (70) · Maintenance: weak (11) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.0k · Apache-2.0 · Nov 2026</sub>

**Molecular structure prediction for protein, ligand, DNA and RNA complexes.**

Chai-1 is a foundation model that predicts 3D structures of biomolecular complexes, covering proteins, small molecules, DNA, RNA and glycosylations. It runs from a `chai-lab fold` CLI or a Python API, optionally with MSAs, templates and user-specified contact or covalent-bond restraints. Code and weights are both Apache 2.0.

- **+** Code and model weights both Apache 2.0, with commercial use allowed
- **+** Accepts inter-chain contact and covalent bond restraints to guide folding
- **+** Proteins, ligands as SMILES, DNA, RNA and modified residues in one FASTA input
- **+** CLI and Python API; built-in flags for MSA and template servers
- **−** Requires Linux and a CUDA GPU with bfloat16; no CPU or macOS path
- **−** Auto MSA uses the shared ColabFold server, not the paper's search strategy
- **−** Default run uses no MSAs or templates; README recommends MSAs for better results
- **−** Newest features only come from git main; PyPI release is 0.6.1

<sub>GPU required · Docker · Needs CUDA, ColabFold MMseqs2 server (optional), RCSB (template download) · Models: Chai-1, FASTA input, aligned.pqt MSAs, m8 templates · [Repo](https://github.com/chaidiscovery/chai-lab) · [▶️ Demo ↗](https://lab.chaidiscovery.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/chai-lab/)</sub>

<a name="zdtaichu5-0-9b"></a>
### #&#8288;140 [zdtaichu5.0-9b](https://github.com/taichu-ai/zdtaichu5.0-9b) <sub>score [35](../README.md#-how-we-rank "Score 35/100. Adoption: niche (23) · Freshness: active (95) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.6k · Apache-2.0 · Sep 2026</sub>

**9B multimodal model for visual understanding, spatial reasoning and tool use.**

ZDTaichu5.0-9B is an open-weight vision-language model built on a Qwen3.5-9B backbone with a C-RADIOv4-H vision encoder. It accepts text, multiple images and video at any resolution, and targets spatial reasoning, embodied-AI research and multi-step tool use. Weights ship in BF16, FP8, NVFP4 and DSpark variants, served through a patched vLLM v0.26.0 fork with an OpenAI-compatible API on port 18050.

- **+** Reported lead on spatial benchmarks among compared 10B VLMs: ViewSpatial 62.5, MindCube-tiny 78.3
- **+** Reports TAU2-Bench 87.7 and IFEval 93.7 for agentic and instruction tasks
- **+** FP8, NVFP4 and DSpark variants published alongside the BF16 weights
- **+** Serve example sets a 220k-token context on a single GPU
- **−** Serving needs a custom vLLM fork or a Docker image from a non-Docker-Hub registry
- **−** Trails Qwen3.5-9B on OCRBench, MMStar, MMLU-Pro and RealWorldQA in its own tables
- **−** Agent scores use a DeepSeek model as simulated user and judge, and are self-reported
- **−** Install command has a typo ('tranformer') and pins exact torch and transformers versions

<sub>GPU required · Needs vLLM fork (Taichu-AI/vllm, branch v0.26.0-zdtaichu), Hugging Face Transformers 5.3.0, PyTorch 2.10.0, CUDA >= 12.9 · Models: BF16, FP8, NVFP4, DSpark, Hugging Face Transformers · port 18050 · [Repo](https://github.com/taichu-ai/zdtaichu5.0-9b) · [🌐 Site ↗](https://taichu-ai.github.io/ZDTaichu5.0-9B/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/zdtaichu5-0-9b/)</sub>

<a name="needle"></a>
### #&#8288;141 [needle](https://github.com/cactus-compute/needle) <sub>score [35](../README.md#-how-we-rank "Score 35/100. Adoption: niche (0) · Freshness: active (100) · Maintenance: weak (16) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 20 · Apache-2.0 · Dec 2026</sub>

**Moved-repository stub pointing to the main Cactus repo.**

The README only states that Cactus Needle has moved to cactus-compute/cactus, where code, documentation, releases and issues now live. This repository holds no description of the project itself, so its function cannot be determined from here.

- **+** README clearly points to the new repository, cactus-compute/cactus
- **+** Apache-2.0 license
- **−** Repository is a redirect stub; the README describes no code or features
- **−** No releases published from this repository
- **−** Issues and development have moved elsewhere

<sub>[Repo](https://github.com/cactus-compute/needle) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/needle/)</sub>

<a name="wan2-1"></a>
### #&#8288;142 [wan2.1](https://github.com/wan-video/wan2.1) <sub>score [34](../README.md#-how-we-rank "Score 34/100. Adoption: widely used (88) · Freshness: quiet (24) · Maintenance: weak (2) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 18k · Apache-2.0 · Mar 2026</sub>

**Open-weight video generation models with PyTorch inference code for text and image input.**

Wan2.1 is a set of open-weight video diffusion models (T2V 1.3B and 14B, I2V 14B, first-last-frame 14B, VACE 1.3B and 14B) with a generate.py CLI, Gradio demos and multi-GPU inference via FSDP and xDiT. The T2V-1.3B model needs 8.19 GB VRAM and makes a 5-second 480P clip on an RTX 4090 in about 4 minutes. Weights are on Hugging Face and ModelScope, and Diffusers and ComfyUI integrations exist.

- **+** T2V-1.3B runs in 8.19 GB VRAM on consumer GPUs, 480P
- **+** Covers text-to-video, image-to-video, first-last-frame, and VACE editing in one repo
- **+** Multi-GPU inference with FSDP and xDiT Ulysses/Ring parallelism
- **+** Diffusers and ComfyUI integrations; Apache-2.0 weights on Hugging Face and ModelScope
- **−** 14B models need far more VRAM; the README gives no figure
- **−** 1.3B model is less stable at 720P; 480P recommended
- **−** Prompt extension needs a Dashscope API key or a local Qwen model
- **−** Diffusers multi-GPU and FLF2V Diffusers/ComfyUI support are unchecked in the todo list

<sub>GPU required · Needs PyTorch >= 2.4.0, Hugging Face Hub or ModelScope for weights, xfuser >= 0.4.1 for multi-GPU, Dashscope API or local Qwen (optional, prompt extension) · Models: Wan2.1-T2V-1.3B, Wan2.1-T2V-14B, Wan2.1-I2V-14B-480P/720P, Wan2.1-FLF2V-14B-720P, Wan2.1-VACE-1.3B/14B · [Repo](https://github.com/wan-video/wan2.1) · [🌐 Site ↗](https://wan.video) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/wan2-1/)</sub>

<a name="pixiu"></a>
### #&#8288;143 [pixiu](https://github.com/the-finai/pixiu) <sub>score [34](../README.md#-how-we-rank "Score 34/100. Adoption: niche (2) · Freshness: active (100) · Maintenance: weak (11) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 898 · MIT · Oct 2026</sub>

**Financial LLM, instruction dataset and benchmark for finance NLP.**

PIXIU bundles FinBen, an evaluation benchmark covering sentiment, classification, extraction, numeric QA, summarization, credit scoring and stock movement prediction. It also includes FIT, a financial instruction dataset, and FinMA, a 7B financial LLM fine-tuned on FIT. Datasets and models are hosted on Hugging Face, and evaluation runs through eval.py with task names such as flare_fpb.

- **+** Benchmark covers about 35 datasets, including credit scoring and stock movement prediction
- **+** Models, instruction data and eval datasets are all released on Hugging Face
- **+** Chinese (ICE-PIXIU) and Spanish (FLARE-ES) evaluation collections exist
- **+** Public leaderboard compares FinMA against other models
- **−** FinMA is v0.1 at 7B only; no newer model versions listed
- **−** Several evaluation datasets carry non-commercial licenses (CC BY-NC variants)
- **−** No tagged release; research code, mostly Jupyter Notebook

<sub>Docker · Needs Hugging Face · Models: FinMA 7B (finma-7b-nlp, finma-7b-full) · [Repo](https://github.com/the-finai/pixiu) · [▶️ Demo ↗](https://huggingface.co/spaces/TheFinAI/Open-FinLLM-Leaderboard) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/pixiu/)</sub>

<a name="showui"></a>
### #&#8288;144 [showui](https://github.com/showlab/showui) <sub>score [33](../README.md#-how-we-rank "Score 33/100. Adoption: known (33) · Freshness: slowing (42) · Maintenance: patchy (33) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.9k · Apache-2.0 · Apr 2026</sub>

**Open-weight model that locates interface elements in screenshots.**

ShowUI-2B takes a screenshot and a text query to locate GUI elements and supports navigation tasks. It runs locally with vLLM or through a hosted Gradio API, and its training code supports fine-tuning Qwen2.5-VL.

- **+** Supports int8 quantization and multi-GPU inference with vLLM.
- **+** Supports grounding and navigation training on Mind2Web, AITW and Miniwob.
- **+** Supports QLoRA and mixed-dataset training.
- **−** Desktop control uses the separate Computer Use OOTB project.
- **−** The GPU-free API path relies on a hosted Gradio endpoint.

<sub>GPU optional · Needs vLLM, Gradio Client · Models: ShowUI-2B, Qwen2-VL, Qwen2.5-VL · [Repo](https://github.com/showlab/showui) · [▶️ Demo ↗](https://huggingface.co/spaces/showlab/ShowUI) · [📖 Docs ↗](https://github.com/showlab/showui/blob/a9543af69392f2710f44be6f588e60daad5034ff/QUICK_START.md) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/showui/)</sub>

<a name="video-chatgpt"></a>
### #&#8288;145 [video-chatgpt](https://github.com/mbzuai-oryx/video-chatgpt) <sub>score [33](../README.md#-how-we-rank "Score 33/100. Adoption: niche (20) · Freshness: active (91) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.5k · CC-BY-4.0 · Sep 2026</sub>

**Video conversation model built on LLaVA and Vicuna, with training code.**

Research code for Video-ChatGPT, an ACL 2024 model that pairs an LLM with a pretrained visual encoder adapted for spatiotemporal video features, so it can answer questions about videos. The repo includes training instructions, an offline demo, the VideoInstruct-100K dataset and a quantitative evaluation framework. Setup is a conda environment on Python 3.10, with FlashAttention for training.

- **+** Releases training code, offline demo and the 100K video-instruction dataset
- **+** Evaluation framework with zero-shot QA results on MSVD, MSRVTT, TGIF and ActivityNet
- **+** Hosted online demo accepts uploaded videos without local setup
- **+** Benchmarks compared against Video Chat, LLaMA Adapter and Video LLaMA
- **−** CC BY-NC-SA 4.0 license in the README bars commercial use
- **−** Research code with no release and no Docker setup
- **−** LLaMA/Vicuna-era base; authors point to newer VideoGPT+ and Mobile-VideoGPT
- **−** Training needs FlashAttention v1.0.7 built from source

<sub>Needs conda, Python 3.10, FlashAttention v1.0.7 (training) · Models: LLaMA, Vicuna, LLaVA-based architecture · [Repo](https://github.com/mbzuai-oryx/video-chatgpt) · [▶️ Demo ↗](https://www.ival-mbzuai.com/video-chatgpt) · [🌐 Site ↗](https://mbzuai-oryx.github.io/Video-ChatGPT) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/video-chatgpt/)</sub>

<a name="ml-aim"></a>
### #&#8288;146 [ml-aim](https://github.com/apple-aiml-research/ml-aim) <sub>score [33](../README.md#-how-we-rank "Score 33/100. Adoption: niche (18) · Freshness: active (93) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.4k · custom license · Sep 2026</sub>

**Pretrained vision encoders for image features and zero-shot recognition.**

Apple’s AIM repository provides pretrained AIMv1 and AIMv2 models, with Python examples for extracting AIMv2 image features in PyTorch, JAX, and MLX. AIMv2 checkpoints range from 0.3B to 2.7B parameters and include a distilled ViT-Large for multimodal tasks and a LiT-tuned vision and text encoder pair for zero-shot recognition.

- **+** AIMv2-3B at 448px reaches 89.5% on ImageNet with a frozen encoder.
- **+** Native-resolution AIMv2-L handles variable aspect ratios across 112 to 4,096 image patches.
- **+** Hugging Face hosts direct safetensors downloads for AIMv2 checkpoints.
- **−** Distilled AIMv2 checkpoints are available only at 224px and 336px.
- **−** The Hugging Face loading example enables execution of remote model code.

<sub>Needs PyTorch, Pillow, JAX (optional backend), MLX (optional backend), Transformers (Hugging Face example) · Models: AIMv1, AIMv2, AIMv2 distilled ViT-Large, LiT-tuned AIMv2-L, safetensors · [Repo](https://github.com/apple-aiml-research/ml-aim) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/ml-aim/)</sub>

<a name="gorilla"></a>
### #&#8288;147 [gorilla](https://github.com/shishirpatil/gorilla) <sub>score [32](../README.md#-how-we-rank "Score 32/100. Adoption: widely used (84) · Freshness: quiet (22) · Maintenance: weak (2) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 13k · Apache-2.0 · Mar 2026</sub>

**Function-calling LLMs, API dataset, and the Berkeley Function Calling Leaderboard.**

Gorilla is a Berkeley research project on getting LLMs to call APIs correctly. The repo holds fine-tuned Gorilla and OpenFunctions models, the APIBench dataset (1,600+ APIs), and the Berkeley Function Calling Leaderboard (BFCL) evaluation code. It also includes GoEx, a runtime for LLM-generated actions, RAFT fine-tuning recipes, and Agent Arena.

- **+** Apache 2.0 models, including OpenFunctions-V2 with an OpenAI-compatible function-calling interface
- **+** BFCL covers single-turn, multi-turn and agentic (V4) function calling, with cost and latency metrics
- **+** Includes APIBench dataset and paper evaluation code for reproducing results
- **+** GoEx adds post-facto validation, undo and damage confinement for LLM actions
- **−** Several unrelated sub-projects in one repo; each has its own setup and README
- **−** Original Gorilla models date from 2023 and may trail newer function-calling models
- **−** Last tagged release is 2025-07-17; roadmap items such as OpenFunctions-v3 remain unchecked
- **−** README gives no RAM or VRAM requirements for running models locally

<sub>Models: Gorilla 7B (Hugging Face), Gorilla OpenFunctions-V2, OpenAI-compatible endpoints · [Repo](https://github.com/shishirpatil/gorilla) · [▶️ Demo ↗](https://huggingface.co/spaces/gorilla-llm/gorilla-demo/) · [🌐 Site ↗](https://gorilla.cs.berkeley.edu/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/gorilla/)</sub>

<a name="rfdiffusion"></a>
### #&#8288;148 [rfdiffusion](https://github.com/rosettacommons/rfdiffusion) <sub>score [32](../README.md#-how-we-rank "Score 32/100. Adoption: popular (52) · Freshness: recent (50) · Maintenance: weak (3) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.2k · custom license · Jul 2026</sub>

**Diffusion model for generating protein backbones, binders and scaffolds.**

RFdiffusion generates protein structures with a diffusion model, either unconditionally or conditioned on a motif or target. It is run through scripts/run_inference.py with Hydra configs and contig strings, and covers motif scaffolding, binder design with hotspot residues, symmetric oligomers, partial diffusion and RFpeptides macrocycle design. Checkpoints are downloaded separately from files.ipd.uw.edu.

- **+** Motif scaffolding, binder design, symmetric oligomers and partial diffusion run from one script
- **+** Checkpoint-specific defaults are read from the model, so inference matches training
- **+** Default 50 timesteps; about 20 reported to give similar in silico quality
- **+** Colab notebook and official Rosetta Commons Docker image available for quick trials
- **−** Provided conda env targets CUDA 11.1 only; other GPUs need manual edits
- **−** Needs NVIDIA SE(3)-Transformer installed from the repo and weights downloaded by hand
- **−** Large targets make binder design slow unless cropped and given hotspot residues
- **−** Last tagged release is 2023-04; license is not a recognized SPDX identifier

<sub>GPU required · Docker · Needs conda, PyTorch, NVIDIA SE(3)-Transformer, Hydra · Models: Base_ckpt.pt, Complex_base_ckpt.pt, Complex_Fold_base_ckpt.pt, InpaintSeq_ckpt.pt, ActiveSite_ckpt.pt · [Repo](https://github.com/rosettacommons/rfdiffusion) · [▶️ Demo ↗](https://colab.research.google.com/github/sokrypton/ColabDesign/blob/v1.1.1/rf/examples/diffusion.ipynb) · [📖 Docs ↗](https://sites.google.com/omsf.io/rfdiffusion/overview) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/rfdiffusion/)</sub>

<a name="uni2ts"></a>
### #&#8288;149 [uni2ts](https://github.com/salesforceairesearch/uni2ts) <sub>score [32](../README.md#-how-we-rank "Score 32/100. Adoption: niche (24) · Freshness: slowing (49) · Maintenance: patchy (33) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.6k · Apache-2.0 · Jun 2026</sub>

**PyTorch library for training and evaluating Moirai time series forecasting models.**

Uni2TS is the PyTorch codebase behind Salesforce's Moirai, Moirai-MoE and Moirai-2.0 time series foundation models. It supports zero-shot forecasting from Hugging Face weights, fine-tuning on custom datasets, evaluation (MSE, MASE, CRPS) and pre-training on the LOTSA archive. Configuration uses Hydra, and inference goes through GluonTS.

- **+** Covers zero-shot inference, fine-tuning, evaluation and pre-training in one codebase
- **+** Moirai 1.x, Moirai-MoE and Moirai-2.0 weights are published on Hugging Face
- **+** Hydra-configured CLI plus notebook examples; installable with pip install uni2ts
- **+** Includes evaluation code for TimesFM, Chronos and VisionTS on Monash, LSF and PF
- **−** README says the release is for research only and not evaluated for all downstream uses
- **−** Custom data must first be converted to the Uni2TS format before fine-tuning
- **−** Getting Started snippet omits the Moirai2 imports, so it does not run as written
- **−** No Docker image or serving API; use is through Python scripts and notebooks

<sub>Needs PyTorch, GluonTS, Hugging Face datasets, Hydra · Models: Moirai-1.0-R, Moirai-1.1-R, Moirai-MoE-1.0-R, Moirai-2.0-R-small · [Repo](https://github.com/salesforceairesearch/uni2ts) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/uni2ts/)</sub>

<a name="chinese-clip"></a>
### #&#8288;150 [chinese-clip](https://github.com/ofa-sys/chinese-clip) <sub>score [31](../README.md#-how-we-rank "Score 31/100. Adoption: popular (70) · Freshness: slowing (33) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 6.1k · MIT · Mar 2026</sub>

**Chinese-language CLIP models for image-text embedding and cross-modal retrieval.**

Chinese-CLIP provides CLIP models trained on about 200M Chinese image-text pairs, in five sizes from RN50 (77M parameters) to ViT-H/14 (958M). It offers a Python API for image and text features and similarity, plus scripts for finetuning, feature extraction, KNN retrieval and zero-shot classification. Code is built on open_clip.

- **+** Five model sizes, RN50 to ViT-H/14, on Hugging Face and ModelScope
- **+** Reports zero-shot and finetuned results on MUGE, Flickr30K-CN and COCO-CN
- **+** Finetune options include FlashAttention, gradient accumulation, FLIP masking and gradient checkpointing
- **+** ONNX, TensorRT and Core ML conversion scripts for deployment
- **−** Datasets must be converted to base64 TSV, JSONL and LMDB before training
- **−** Feature extraction script supports a single GPU only
- **−** No packaged retrieval server; the demo relies on external clip-retrieval
- **−** Stated requirements list CUDA 10.2 or later; no Docker image

<sub>GPU optional · Needs PyTorch >= 1.8.0, torchvision >= 0.9.0, modelscope (optional, for model download) · Models: ViT-B/16, ViT-L/14, ViT-L/14-336, ViT-H/14, RN50 · [Repo](https://github.com/ofa-sys/chinese-clip) · [▶️ Demo ↗](https://www.modelscope.cn/studios/damo/chinese_clip_applications/summary) · [📖 Docs ↗](https://arxiv.org/abs/2211.01335) · [🌐 Site ↗](https://qwenlm.github.io/zh/blog/chinese-clip/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/chinese-clip/)</sub>

<a name="simplehtr"></a>
### #&#8288;151 [simplehtr](https://github.com/githubharald/simplehtr) <sub>score [31](../README.md#-how-we-rank "Score 31/100. Adoption: known (38) · Freshness: recent (65) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.2k · MIT · Jun 2026</sub>

**TensorFlow handwritten text recognition for word and line images, trained on IAM.**

Handwritten text recognition model in TensorFlow (TF2-compatible) that takes an image of a single word or a text line and outputs the recognized text with a probability. The network has 5 CNN layers, 2 LSTM layers and CTC loss and decoding, with pretrained word and line models and training scripts for the IAM dataset. The README reports about 75% of validation words correct and a character error rate near 10%.

- **+** Small model (5 CNN, 2 LSTM layers) that is easy to read and modify
- **+** Pretrained word and line models; inference is one `python main.py` command
- **+** Offers bestpath, beamsearch and dictionary-based wordbeamsearch CTC decoders
- **+** Training on IAM words takes about 3h on a GTX 1050 Ti with LMDB loading
- **−** Reads single words or single lines only; full pages need the separate HTRPipeline
- **−** Trained on IAM only; accuracy on other handwriting is not documented
- **−** Pretrained models are hosted on Dropbox and must be copied into `model` manually
- **−** Word beam search needs a separate repo compiled and installed

<sub>GPU optional · Needs TensorFlow, IAM dataset (training only), LMDB (optional, faster loading), CTCWordBeamSearch (optional) · Models: TensorFlow checkpoints, CNN+LSTM+CTC · [Repo](https://github.com/githubharald/simplehtr) · [▶️ Demo ↗](https://githubharald.github.io/text_reader.html) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/simplehtr/)</sub>

<a name="vibethinker"></a>
### #&#8288;152 [vibethinker](https://github.com/weiboai/vibethinker) <sub>score [31](../README.md#-how-we-rank "Score 31/100. Adoption: niche (22) · Freshness: active (83) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.6k · MIT · Aug 2026</sub>

**Open-weight reasoning models for math and competitive programming.**

VibeThinker offers 1.5B- and 3B-parameter dense models for competitive math and coding. The 3B model builds on Qwen2.5-Coder-3B and also targets STEM reasoning and instruction-following with explicit constraints. The Python quick start runs inference with Transformers.

- **+** Both checkpoints are available on Hugging Face and ModelScope.
- **+** The 3B model reports 94.3 on AIME26 and 80.2 Pass@1 on LiveCodeBench v6.
- **+** The 1.5B model includes math and coding evaluation scripts.
- **−** The 3B model is specialized for verifiable tasks and less suited to broad open-domain knowledge.
- **−** The 1.5B evaluation scripts lack LLM-based equivalent-answer grading for benchmarks such as IMO-AnswerBench.

<sub>Needs transformers>=4.54.0, vLLM==0.10.1 or SGLang>=0.4.9.post6 (recommended) · Models: VibeThinker-3B, VibeThinker-1.5B · [Repo](https://github.com/weiboai/vibethinker) · [📖 Docs ↗](https://github.com/WeiboAI/VibeThinker/blob/a22d515cbb633af2bda74d1b49cb7c8a865ed638/eval/math/README.md) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/vibethinker/)</sub>

<a name="bytedance-lance"></a>
### #&#8288;153 [bytedance/lance](https://github.com/bytedance/lance) <sub>score [31](../README.md#-how-we-rank "Score 31/100. Adoption: niche (16) · Freshness: recent (72) · Maintenance: weak (17) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.4k · Apache-2.0 · Jul 2026</sub>

**3B unified model for image and video understanding, generation and editing.**

Lance is a ByteDance research model with 3B active parameters that handles text-to-image, text-to-video, image-to-video, image and video editing, and image and video understanding in one network. The repo ships inference scripts, a local Gradio demo, fine-tuning code, and weights on Hugging Face. The authors describe it as a research artifact trained up to 768x768 images and 480p, 12 FPS video.

- **+** One 3B model covers t2i, t2v, i2v, image/video editing and image/video understanding
- **+** Includes fine-tuning code and a local Gradio UI alongside inference scripts
- **+** Supported in vLLM-Omni and has a hosted Hugging Face Space demo
- **+** Apache-2.0 license with weights published on Hugging Face
- **−** Needs a GPU with at least 40GB VRAM and CUDA 12.4+ for inference
- **−** Authors call it a research project; quality varies by prompt, duration and motion
- **−** Trained only up to 768x768 images and 480p, 12 FPS video, max 121 frames
- **−** Setup needs a flash-attn build or matching prebuilt wheel; no Docker image

<sub>GPU required · Needs PyTorch 2.8.0 (cu126), flash-attn 2.8.3, CUDA 12.4+, Python 3.10+, OpenAI-compatible API (optional, prompt rewrite) · Models: Lance_3B, Lance_3B_Video, safetensors · port 7860 · [Repo](https://github.com/bytedance/lance) · [▶️ Demo ↗](https://huggingface.co/spaces/bytedance-research/Lance) · [🌐 Site ↗](https://lance-project.github.io/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/bytedance-lance/)</sub>

<a name="bindcraft"></a>
### #&#8288;154 [bindcraft](https://github.com/martinpacesa/bindcraft) <sub>score [31](../README.md#-how-we-rank "Score 31/100. Adoption: niche (12) · Freshness: active (91) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.3k · MIT · Sep 2026</sub>

**Protein binder design with AlphaFold2 backpropagation, ProteinMPNN and PyRosetta.**

BindCraft designs de novo protein binders for a target PDB. It runs AlphaFold2 backpropagation to generate binder trajectories, optimizes sequences with ProteinMPNN, then re-predicts and filters complexes with AF2 and PyRosetta scoring until the requested number of designs pass. It runs via SLURM or directly with Python in a conda environment, and a Colab notebook is provided for testing.

- **+** Configurable JSON filters covering ipTM, pAE, Rosetta dG, shape complementarity and H-bonds
- **+** Five design algorithms (2stage, 3stage, 4stage, greedy, mcmc) trade speed against memory
- **+** Stops at a set count of passing designs, with acceptance-rate monitoring
- **+** Colab notebook available for trying it before a local install
- **−** Requires a CUDA Nvidia GPU; at least 32 GB GPU memory advised for larger complexes
- **−** PyRosetta needs a license for commercial use
- **−** Low yield: a few hundred to thousands of trajectories may be needed for accepted binders
- **−** ipTM ranking predicts binding but not affinity; settings may need tuning per target

<sub>GPU required · Needs CUDA, conda or mamba, PyRosetta, AlphaFold2 weights (about 5.3 GB), ColabDesign, ProteinMPNN · Models: AlphaFold2 (ptm and multimer), ProteinMPNN · [Repo](https://github.com/martinpacesa/bindcraft) · [▶️ Demo ↗](https://colab.research.google.com/github/martinpacesa/BindCraft/blob/main/notebooks/BindCraft.ipynb) · [📖 Docs ↗](https://github.com/martinpacesa/BindCraft/wiki/De-novo-binder-design-with-BindCraft) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/bindcraft/)</sub>

<a name="z-image"></a>
### #&#8288;155 [z-image](https://github.com/tongyi-mai/z-image) <sub>score [30](../README.md#-how-we-rank "Score 30/100. Adoption: widely used (82) · Freshness: quiet (15) · Maintenance: weak (3) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 12k · Apache-2.0 · Feb 2026</sub>

**6B-parameter text-to-image diffusion model family with an 8-step Turbo variant.**

Z-Image is a family of 6B-parameter image generation models built on a single-stream diffusion transformer (S3-DiT), with PyTorch and diffusers inference code. Z-Image-Turbo is a distilled variant that runs in 8 function evaluations and fits in 16 GB VRAM, while Z-Image is the 50-step base model with CFG and negative prompts. Omni-Base and Edit variants are listed as not yet released.

- **+** Turbo variant needs 8 NFEs and fits in 16 GB VRAM consumer GPUs
- **+** Base Z-Image supports CFG and negative prompts, and is aimed at fine-tuning
- **+** Renders English and Chinese text in images
- **+** Community ports: stable-diffusion.cpp runs it on 4 GB VRAM, plus vllm-omni and SGLang support
- **−** Omni-Base and Edit checkpoints are marked 'To be released' in the model zoo
- **−** Turbo has low output diversity and no CFG, per the README table
- **−** Diffusers support requires installing from source per the README
- **−** No release tags; inference is a script plus library, not a server or UI

<sub>GPU required · Needs PyTorch, diffusers · Models: Z-Image, Z-Image-Turbo, Hugging Face safetensors checkpoints, diffusers ZImagePipeline · [Repo](https://github.com/tongyi-mai/z-image) · [▶️ Demo ↗](https://huggingface.co/spaces/Tongyi-MAI/Z-Image-Turbo) · [🌐 Site ↗](https://tongyi-mai.github.io/Z-Image-blog/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/z-image/)</sub>

<a name="qwen-image"></a>
### #&#8288;156 [qwen-image](https://github.com/qwenlm/qwen-image) <sub>score [30](../README.md#-how-we-rank "Score 30/100. Adoption: popular (77) · Freshness: quiet (16) · Maintenance: weak (8) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 8.6k · Apache-2.0 · Feb 2026</sub>

**20B MMDiT image generation and editing model with strong text rendering.**

Qwen-Image is a 20B MMDiT image foundation model from the Qwen team, covering text-to-image, single and multi-image editing, and layered output. The repo holds diffusers quick-start code, prompt-enhancement helpers that call DashScope, and a Gradio demo server that spreads work across multiple GPUs. Weights are on Hugging Face and ModelScope.

- **+** Text-to-image and editing variants (2512, Edit-2511, Layered) published as open weights
- **+** Strong text rendering, with Chinese called out specifically
- **+** Runs through diffusers pipelines; ComfyUI, vLLM-Omni and SGLang-Diffusion support noted
- **+** Gradio server with multi-GPU workers and a task queue, set by env vars
- **−** Needs diffusers installed from git main and transformers>=4.51.3
- **−** Prompt enhancement needs a DashScope API key, an external paid service
- **−** Qwen-Image-2.0 is announced for Qwen Chat; README does not link open weights

<sub>GPU optional · Needs diffusers, transformers>=4.51.3, PyTorch, DashScope API (optional, prompt enhancement) · Models: Qwen-Image, Qwen-Image-2512, Qwen-Image-Edit, Qwen-Image-Edit-2509, Qwen-Image-Edit-2511 · [Repo](https://github.com/qwenlm/qwen-image) · [▶️ Demo ↗](https://huggingface.co/spaces/Qwen/Qwen-Image) · [📖 Docs ↗](https://arxiv.org/abs/2508.02324) · [🌐 Site ↗](https://qwenlm.github.io/blog/qwen-image/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/qwen-image/)</sub>

<a name="chinese-llama-alpaca-2"></a>
### #&#8288;157 [chinese-llama-alpaca-2](https://github.com/ymcui/chinese-llama-alpaca-2) <sub>score [30](../README.md#-how-we-rank "Score 30/100. Adoption: popular (73) · Freshness: quiet (28) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 7.1k · Apache-2.0 · Apr 2026</sub>

**Llama-2 models with extended Chinese vocabulary, plus training scripts.**

Releases Chinese-LLaMA-2 base and Chinese-Alpaca-2 instruction models (1.3B, 7B, 13B) built on Llama-2, with a 55,296-token Chinese vocabulary and incremental pretraining on 120 GB of Chinese text. Long-context variants reach 16K (PI) and 64K (YaRN), and RLHF versions exist for 1.3B and 7B. Includes pretraining and fine-tuning scripts and guides for llama.cpp, transformers, vLLM and LangChain.

- **+** Full, LoRA, GGUF and AWQ weights published on Hugging Face and ModelScope
- **+** Context options of 4K, 16K and 64K, with NTK extension beyond that
- **+** Pretraining and instruction-tuning scripts included, with FlashAttention-2 support
- **+** Documented paths for llama.cpp, transformers, vLLM, text-generation-webui and LangChain
- **−** Superseded: README recommends upgrading to the Llama-3-based Chinese-LLaMA-Alpaca-3
- **−** Last release was 2024-01-23 (v4.1)
- **−** LoRA weights cannot be used alone and must be merged with original Llama-2
- **−** Vocabulary differs from first-generation models, so the two cannot be mixed

<sub>GPU optional · Needs Llama-2 base weights (for LoRA merge), transformers, llama.cpp · Models: Chinese-LLaMA-2, Chinese-Alpaca-2, GGUF, AWQ, LoRA · [Repo](https://github.com/ymcui/chinese-llama-alpaca-2) · [▶️ Demo ↗](http://llm-arena.ymcui.com/) · [📖 Docs ↗](https://github.com/ymcui/Chinese-LLaMA-Alpaca-2/wiki) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/chinese-llama-alpaca-2/)</sub>

<a name="thinksound"></a>
### #&#8288;158 [thinksound](https://github.com/qwenaudio/thinksound) <sub>score [30](../README.md#-how-we-rank "Score 30/100. Adoption: niche (16) · Freshness: active (100) · Maintenance: weak (16) · Agent-ready: none (0) (each out of 100, weighted). Penalty: no license. Click for how we rank.") · ⭐ 1.4k · no license · Dec 2026</sub>

**PyTorch model that generates and edits audio from video, text or audio.**

ThinkSound is a PyTorch implementation of a NeurIPS 2025 paper on video-to-audio generation using flow matching guided by chain-of-thought reasoning from multimodal LLMs. It works in three stages: Foley generation from video, object-centric refinement via clicks or regions, and text-instructed editing. The repo includes inference scripts, batch evaluation, a Gradio app and training code.

- **+** Covers generation, object-level refinement and text-based editing in one model
- **+** Includes training and finetuning code plus the AudioCoT dataset on Hugging Face
- **+** Demo shell scripts, batch CSV inference and a Gradio app, with Windows .bat setup
- **+** Hosted demos on Hugging Face Spaces and ModelScope for trying it first
- **−** Research and educational use only; commercial use is not permitted despite Apache 2.0 text
- **−** Bundled Stable Audio Open VAE carries the Stability AI Community License
- **−** Batch mode needs all videos to be the same duration

<sub>Needs conda, ffmpeg<7, git-lfs, Hugging Face ckpts download, optional FlashAttention · Models: ThinkSound checkpoints (Hugging Face, ModelScope), Stable Audio Open VAE, MM-DiT backbone · [Repo](https://github.com/qwenaudio/thinksound) · [▶️ Demo ↗](https://huggingface.co/spaces/FunAudioLLM/ThinkSound) · [🌐 Site ↗](https://thinksound-project.github.io/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/thinksound/)</sub>

<a name="deepsvg"></a>
### #&#8288;159 [deepsvg](https://github.com/alexandre01/deepsvg) <sub>score [30](../README.md#-how-we-rank "Score 30/100. Adoption: niche (9) · Freshness: active (91) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.2k · MIT · Sep 2026</sub>

**Generative model for SVG icons, fonts, and animations.**

DeepSVG trains a hierarchical model that interpolates between SVG icons and generates font glyphs. Its library converts SVG paths to differentiable PyTorch tensors, and an experimental Kivy editor creates keyframe animations and exports them as GIFs.

- **+** Provides two 41 MB pretrained checkpoints for icons and fonts.
- **+** Ships 100,000 pre-augmented icons as PyTorch tensors.
- **+** Includes notebooks for icon interpolation and gradient-based shape optimization.
- **−** The documented setup uses Python 3.7, and both tested environments list CUDA 10.1.
- **−** The experimental editor lacks rescaling.
- **−** Downloading the original Icons8 SVGs requires a paid plan.

<sub>Needs Python 3.7, PyTorch, CairoSVG, Kivy (GUI) · Models: DeepSVG icon checkpoint (.pth.tar), DeepSVG font checkpoint (.pth.tar) · [Repo](https://github.com/alexandre01/deepsvg) · [🌐 Site ↗](https://alexandre01.github.io/deepsvg/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/deepsvg/)</sub>

<a name="detikzify"></a>
### #&#8288;160 [detikzify](https://github.com/potamides/detikzify) <sub>score [29](../README.md#-how-we-rank "Score 29/100. Adoption: known (30) · Freshness: recent (67) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.8k · Apache-2.0 · Sep 2026</sub>

**Multimodal model that converts sketches and figures into editable TikZ code.**

DeTikZify is a multimodal language model, built on Idefics3 for v2, that generates TikZ graphics programs from sketches or existing scientific figures. An MCTS-based inference loop refines outputs without extra training, and TikZero adapters add text-conditioned generation. It ships as a Python package with a web UI, and weights and datasets are on Hugging Face.

- **+** MCTS inference refines TikZ output for a set timeout, with no retraining
- **+** Output is a compilable TikZ program, so figures stay editable instead of raster
- **+** Weights, datasets and training/evaluation examples are published, plus a Hugging Face Space and Colab demo
- **+** Includes a local web UI started with python -m detikzify.webui
- **−** Requires a full TeX Live 2023, ghostscript and poppler installed separately
- **−** Text-conditioned generation (TikZero) works only through the Python API, not the web UI
- **−** Public DaTikZ v2 and v3 datasets omit arXiv-sourced drawings due to licensing
- **−** Installed from git via pip; last tagged release is from July 2025

<sub>GPU optional · Needs TeX Live 2023, ghostscript, poppler · Models: detikzify-v2.5-8b, detikzify-v2-8b, DeTikZify v1 (legacy extra), tikzero-adapter, tikzero-plus-10b · [Repo](https://github.com/potamides/detikzify) · [▶️ Demo ↗](https://huggingface.co/spaces/nllg/DeTikZify) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/detikzify/)</sub>

<a name="mai-ui"></a>
### #&#8288;161 [mai-ui](https://github.com/tongyi-mai/mai-ui) <sub>score [28](../README.md#-how-we-rank "Score 28/100. Adoption: known (43) · Freshness: active (85) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Penalty: no license. Click for how we rank.") · ⭐ 2.5k · no license · Aug 2026</sub>

**GUI agent model for phones, desktops and browsers, with benchmark results.**

Research repository for Qwen-UI-Agent, the successor to MAI-UI: one GUI agent model covering mobile, computer, browser and DeepSearch tasks. It combines GUI actions with Bash commands and batched actions per turn, and was trained with online RL on real phones and parallel environments. The README mainly presents results, demos and citations; setup and inference instructions are not in it.

- **+** One model spans mobile, computer-use, web and DeepSearch tasks
- **+** Action space mixes GUI operations with Bash commands and batched actions
- **+** Reports 79.5% OSWorld-Verified, 82.1% MobileWorld and 73.6% WebArena
- **+** Earlier MAI-UI-8B and MAI-UI-2B weights are on Hugging Face
- **−** README has no install, inference or serving instructions
- **−** No Qwen-UI-Agent weights are linked in the README
- **−** Benchmark figures are self-reported in the README
- **−** No license file detected, though README text cites Apache 2.0

<sub>Models: MAI-UI-8B, MAI-UI-2B · [Repo](https://github.com/tongyi-mai/mai-ui) · [▶️ Demo ↗](https://tongyi-mai.github.io/Qwen-UI-Agent/#demos) · [🌐 Site ↗](https://tongyi-mai.github.io/Qwen-UI-Agent) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/mai-ui/)</sub>

<a name="hunyuanworld-1-0"></a>
### #&#8288;162 [hunyuanworld-1.0](https://github.com/tencent-hunyuan/hunyuanworld-1.0) <sub>score [27](../README.md#-how-we-rank "Score 27/100. Adoption: popular (51) · Freshness: slowing (39) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.1k · custom license · Apr 2026</sub>

**Generates explorable 360° 3D mesh worlds from text or a single image.**

HunyuanWorld 1.0 builds a 3D scene in two steps: a Flux-based diffusion model generates a panorama from a text prompt or image, then a second script decomposes it into semantically layered meshes with separable foreground objects. Meshes can be exported (Draco is supported) and viewed in a bundled browser viewer. Checkpoints are on Hugging Face, with fp8 quantization and caching options.

- **+** Exports layered meshes for existing graphics pipelines, with foreground objects separable by label
- **+** Takes text or image input via demo_panogen.py and demo_scenegen.py
- **+** fp8 quantization and cache flags; a lite version runs on consumer GPUs such as the 4090
- **+** Bundled modelviewer.html previews generated scenes in the browser
- **−** Manual setup: conda env, Real-ESRGAN, ZIM checkpoints, Draco build and Hugging Face login
- **−** License is NOASSERTION, not a standard identified license; check terms before commercial use
- **−** Command-line two-stage workflow with no packaged API or server
- **−** Newer Tencent releases (HY-World-2.0, WorldPlay) are listed as successors in the news

<sub>GPU required · Needs Python 3.10, PyTorch 2.5.0+cu124, conda, Real-ESRGAN, ZIM, Draco, Hugging Face account · Models: HunyuanWorld-PanoDiT-Text, HunyuanWorld-PanoDiT-Image, HunyuanWorld-PanoInpaint-Scene, HunyuanWorld-PanoInpaint-Sky · [Repo](https://github.com/tencent-hunyuan/hunyuanworld-1.0) · [🌐 Site ↗](https://3d.hunyuan.tencent.com/sceneTo3D) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/hunyuanworld-1-0/)</sub>

<a name="brain2qwerty"></a>
### #&#8288;163 [brain2qwerty](https://github.com/facebookresearch/brain2qwerty) <sub>score [27](../README.md#-how-we-rank "Score 27/100. Adoption: niche (14) · Freshness: recent (77) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.3k · custom license · Jul 2026</sub>

**Research code for decoding typed sentences from non-invasive brain recordings.**

Meta FAIR research code for Brain2Qwerty, which reconstructs sentences a participant types from non-invasive brain recordings (MEG in the demo). The repo has v1 and v2 code directories tied to a Nature Neuroscience 2026 paper and a preprint. It builds on the NeuralSet and NeuralTrain libraries, and the v1 dataset is on Hugging Face.

- **+** Backed by a Nature Neuroscience 2026 paper and a preprint
- **+** v1 dataset (SpanishBCBL) is public on Hugging Face
- **+** Separate v1 and v2 code directories for each paper version
- **+** Built on Meta's NeuralSet and NeuralTrain libraries
- **−** Non-commercial CC BY-NC 4.0 license; detected license is NOASSERTION
- **−** v2 dataset is under embargo until paper acceptance
- **−** Requires brain recordings such as MEG, so it is hard to try without the data
- **−** Root README has no install, usage or hardware instructions

<sub>Needs NeuralSet, NeuralTrain, SpanishBCBL dataset (Hugging Face) · [Repo](https://github.com/facebookresearch/brain2qwerty) · [🌐 Site ↗](https://facebookresearch.github.io/brain2qwerty/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/brain2qwerty/)</sub>

<a name="hulu-med"></a>
### #&#8288;164 [hulu-med](https://github.com/zjui-ai4h/hulu-med) <sub>score [27](../README.md#-how-we-rank "Score 27/100. Adoption: niche (3) · Freshness: active (89) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.0k · Apache-2.0 · Aug 2026</sub>

**Open medical vision-language models for text, 2D/3D images and video.**

Hulu-Med is a family of medical vision-language models (4B to 235B parameters) built on Qwen2.5, Qwen3 and Qwen3-VL bases. They take medical text, 2D images, 3D NIfTI volumes and video, and run through HuggingFace Transformers or a forked vLLM with tensor parallelism. The repo also ships inference code and MedUniEval, an evaluation harness for medical VLMs.

- **+** Handles text, 2D images, 3D CT volumes (NIfTI) and surgical video in one model
- **+** Seven sizes from 4B to 235B, with weights on HuggingFace and ModelScope
- **+** Apache-2.0 license; README says training used only public data
- **+** Loads via AutoModelForCausalLM; vLLM fork adds tensor parallel inference
- **−** vLLM support needs a personal fork of vLLM, not upstream
- **−** Pinned stack: torch 2.4.0, CUDA 11.8, flash-attn 2.7.3, transformers 4.51.2
- **−** Requires trust_remote_code=True to load models
- **−** Benchmark claims come from the authors' own tables; no clinical validation stated

<sub>GPU required · Needs PyTorch 2.4.0, flash-attn 2.7.3, transformers 4.51.2, nibabel, decord, vLLM fork (optional) · Models: Hulu-Med 4B, Hulu-Med 7B, Hulu-Med 14B, Hulu-Med 30A3, Hulu-Med 32B · [Repo](https://github.com/zjui-ai4h/hulu-med) · [▶️ Demo ↗](https://79aafa693c9637a31d.gradio.live) · [📖 Docs ↗](https://arxiv.org/abs/2510.08668) · [🌐 Site ↗](https://huggingface.co/collections/ZJU-AI4H/hulu-med) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/hulu-med/)</sub>

<a name="glm-4-5"></a>
### #&#8288;165 [glm-4.5](https://github.com/zai-org/glm-4.5) <sub>score [26](../README.md#-how-we-rank "Score 26/100. Adoption: popular (62) · Freshness: quiet (12) · Maintenance: weak (11) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.4k · Apache-2.0 · Feb 2026</sub>

**Open-weight language models for coding, reasoning, and tool calling.**

The GLM-4.5 through GLM-4.7 family runs with Transformers, vLLM, or SGLang and uses OpenAI-style tool definitions in vLLM and SGLang. GLM-4.7 supports per-turn control over reasoning, and its smaller Flash variant has 30B total parameters with 3B active.

- **+** BF16 and FP8 weights are available for the full GLM-4.5, GLM-4.6, and GLM-4.7 models.
- **+** GLM-4.6 supports a 200K-token context window.
- **+** The documented BF16 configuration runs GLM-4.7-Flash on one H100.
- **−** The documented full-featured Nvidia setup requires more than 1 TB of system RAM.
- **−** Full 128K context on GLM-4.5 BF16 uses 32 H100 GPUs in the documented setup.
- **−** Preserving GLM-4.7 reasoning across turns requires SGLang in the documented setup.

<sub>GPU required · Needs Transformers, vLLM, SGLang, xLLM (Ascend A3) · Models: GLM-4.7, GLM-4.7-FP8, GLM-4.7-Flash, GLM-4.6, GLM-4.6-FP8 · port 8000 · [Repo](https://github.com/zai-org/glm-4.5) · [▶️ Demo ↗](https://chat.z.ai) · [📖 Docs ↗](https://docs.z.ai/guides/llm/glm-4.7) · [🌐 Site ↗](https://z.ai/blog/glm-4.7) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/glm-4-5/)</sub>

<a name="flownet2-pytorch"></a>
### #&#8288;166 [flownet2-pytorch](https://github.com/nvidia/flownet2-pytorch) <sub>score [26](../README.md#-how-we-rank "Score 26/100. Adoption: popular (53) · Freshness: slowing (33) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.3k · custom license · Mar 2026</sub>

**PyTorch implementation of FlowNet 2.0 optical flow estimation networks.**

PyTorch port of the FlowNet 2.0 optical flow networks (FlowNet2, S, C, CS, CSS, SD) with CUDA kernels for the Resample2d and Correlation layers. It includes training and inference scripts for MPI-Sintel and FlyingChairs-style datasets, multi-GPU training, and converted Caffe pre-trained weights. It is pinned to PyTorch 0.4.1.

- **+** Covers six FlowNet2 variants, each with a batchnorm version
- **+** Converted Caffe weights provided, from 148MB (S) to 620MB (full FlowNet2)
- **+** Multi-GPU training and fp16 inference supported
- **+** Includes multi-scale L1/L2 losses and loaders for FlyingChairs, FlyingThings, ChairsSDHom
- **−** Requires PyTorch 0.4.1, so it is hard to run on current setups
- **−** No fp16 kernels for the Resample2d and Correlation custom layers
- **−** Pre-trained weights are on Google Drive under a separate license agreement
- **−** License is not identified by the detector (NOASSERTION)

<sub>GPU required · Docker · Needs PyTorch 0.4.1, numpy, scipy, scikit-image, tensorboardX, colorama, tqdm, setproctitle · Models: FlowNet2, FlowNet2-C, FlowNet2-CS, FlowNet2-CSS, FlowNet2-CSS-ft-sd · [Repo](https://github.com/nvidia/flownet2-pytorch) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/flownet2-pytorch/)</sub>

<a name="ultravox"></a>
### #&#8288;167 [ultravox](https://github.com/fixie-ai/ultravox) <sub>score [25](../README.md#-how-we-rank "Score 25/100. Adoption: popular (64) · Freshness: quiet (4) · Maintenance: weak (17) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.6k · MIT · Dec 2025</sub>

**Speech and text model that streams text replies.**

Ultravox 0.7 accepts speech and text and streams text replies without a separate speech recognition stage. The default model uses Llama 3.3 70B, and an 8B variant is available on Hugging Face. Training freezes the audio encoder and language model and updates only the adapter that connects them.

- **+** Processes speech directly without a separate transcription stage.
- **+** Offers downloadable 8B weights alongside the default Llama 3.3 70B model.
- **+** Provides training and evaluation configs for custom backbones and audio datasets.
- **−** Spoken replies require a separate speech synthesis component.
- **−** Changing the language model or audio encoder backbone requires retraining the adapter.

<sub>Docker · Needs Python 3.11, Poetry, Just · Models: Llama 3 (including Llama 3.3 70B), Mistral, Gemma · [Repo](https://github.com/fixie-ai/ultravox) · [▶️ Demo ↗](https://demo.ultravox.ai) · [📖 Docs ↗](https://docs.ultravox.ai) · [🌐 Site ↗](https://ultravox.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/ultravox/)</sub>

<a name="partcrafter"></a>
### #&#8288;168 [partcrafter](https://github.com/wgsxm/partcrafter) <sub>score [25](../README.md#-how-we-rank "Score 25/100. Adoption: known (45) · Freshness: slowing (39) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.6k · MIT · Apr 2026</sub>

**Image-to-3D generator that outputs separate meshes for each object part.**

PartCrafter is the NeurIPS 2025 reference implementation of a compositional latent diffusion transformer that generates a part-decomposed 3D mesh from a single RGB image. It ships inference scripts for objects and for 3D-Front-style scenes, plus training and preprocessing code that fine-tunes the TripoSG DiT. Optional Gemini calls can suggest the part count or restyle real photos.

- **+** Generates multiple separate part meshes from one image in a single pass
- **+** Separate object and scene checkpoints on Hugging Face, weights auto-download
- **+** Includes training configs and preprocessing scripts, not just inference
- **+** Part count and tokens per part can be reduced to fit 8GB VRAM
- **−** Part count is set by hand unless a Gemini API key is used
- **−** Trained on rendered Objaverse images; real photos need Gemini style transfer
- **−** Training scripts target 8 H20 GPUs with 96GB VRAM each
- **−** Preprocessed dataset not released; Windows support only via community fork

<sub>GPU required · Needs PyTorch 2.5.1 (CUDA 12.4), Python 3.11, Hugging Face weights (PartCrafter, RMBG-1.4, TripoSG for training), Gemini API (optional) · Models: PartCrafter, PartCrafter-Scene, TripoSG, RMBG-1.4 · [Repo](https://github.com/wgsxm/partcrafter) · [▶️ Demo ↗](https://huggingface.co/spaces/alexnasa/PartCrafter) · [🌐 Site ↗](https://wgsxm.github.io/projects/partcrafter) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/partcrafter/)</sub>

<a name="advancedliteratemachinery"></a>
### #&#8288;169 [advancedliteratemachinery](https://github.com/alibabaresearch/advancedliteratemachinery) <sub>score [25](../README.md#-how-we-rank "Score 25/100. Adoption: known (31) · Freshness: quiet (20) · Maintenance: patchy (33) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.8k · Apache-2.0 · Mar 2026</sub>

**Alibaba research code for OCR, document parsing and layout models.**

A collection of research projects from Alibaba's Du Guang OCR team, each in its own folder: scene text recognition (MGP-STR, LISTER, Platypus), document layout and table models (VGT, LORE-TSR, GeoLayoutLM) and the CC-OCR benchmark. DocXChain is the applied piece, a toolchain for text detection, recognition, table structure, layout analysis and PDF-to-JSON conversion, built mostly on ModelScope models.

- **+** Covers text recognition, layout analysis, table structure and key information extraction in one repo
- **+** Each model ties to a peer-reviewed paper (CVPR, ECCV, ICCV, EMNLP, AAAI)
- **+** DocXChain offers ready pipelines including PDF to JSON and formula recognition
- **+** CC-OCR benchmark has 39 subsets and 7,058 annotated images for evaluating multimodal models
- **−** Umbrella repo of separate projects; setup and dependencies differ per subfolder
- **−** Last tagged release is April 2024, and the latest listed model release is December 2024
- **−** Research code, not a packaged service or a single installable library

<sub>Needs ModelScope, RapidLatexOCR · Models: OCR models, document layout models, multimodal LLM benchmark · [Repo](https://github.com/alibabaresearch/advancedliteratemachinery) · [▶️ Demo ↗](https://www.modelscope.cn/studios/damo/DocMaster/summary) · [🌐 Site ↗](https://duguang.aliyun.com/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/advancedliteratemachinery/)</sub>

<a name="llama3-chinese-chat"></a>
### #&#8288;170 [llama3-chinese-chat](https://github.com/crazyboym/llama3-chinese-chat) <sub>score [24](../README.md#-how-we-rank "Score 24/100. Adoption: popular (60) · Freshness: quiet (20) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.1k · MIT · Feb 2026</sub>

**Curated Llama 3 Chinese fine-tunes with training data and deployment guides.**

A Chinese-language index of Llama 3 and 3.1 fine-tunes (SFT, DPO, ORPO, MoE, long-context, multimodal), plus the author's own 8B Chinese weights and datasets. It includes deployment notes for vLLM, Ollama, LM Studio, a hand-written API and Streamlit demos, and a Transformers inference script with optional 4-bit loading. Most entries are links to models hosted on ModelScope, Hugging Face and OpenCSG.

- **+** Links many community Llama 3 Chinese variants: SFT, DPO, ORPO, MoE, long-context, multimodal
- **+** Publishes training data and DPO settings (beta 0.5, LoRA rank 128) for its own models
- **+** Covers vLLM (OpenAI format), Ollama, LM Studio, Streamlit and plain Transformers
- **+** GGUF build of the 3.1 DPO model runs with one ollama command
- **−** Mostly a link list; model weights are hosted elsewhere, not in the repo
- **−** README is in Chinese only, with no English documentation
- **−** Base+SFT model trained on common dialogue only and can answer off-target
- **−** Several listed items (70B, Chinese 262k, music, novel writing) are only marked as planned

<sub>GPU optional · Needs transformers 4.40.1, streamlit, peft, bitsandbytes, Ollama, vLLM, LM Studio · Models: Llama 3 8B, Llama 3.1 8B, GGUF, Hugging Face Transformers, LoRA adapters · [Repo](https://github.com/crazyboym/llama3-chinese-chat) · [▶️ Demo ↗](https://openbayes.com/console/hyperai-tutorials/containers/EzsoQaZB8LA) · [📖 Docs ↗](https://github.com/CrazyBoyM/llama3-Chinese-chat/tree/main/deploy/vLLM) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/llama3-chinese-chat/)</sub>

<a name="rex-omni"></a>
### #&#8288;171 [rex-omni](https://github.com/idea-research/rex-omni) <sub>score [24](../README.md#-how-we-rank "Score 24/100. Adoption: niche (25) · Freshness: quiet (20) · Maintenance: patchy (33) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.7k · custom license · Feb 2026</sub>

**3B multimodal model for detection, pointing, OCR and keypoints.**

Rex-Omni is a 3B-parameter multimodal LLM, based on Qwen2.5-VL, that emits boxes, points, polygons and keypoints as text tokens. The repo provides a Python wrapper with transformers and vLLM backends, tutorials for each task, a Gradio demo, evaluation code, and SFT/GRPO fine-tuning for pointing. An AWQ-quantized checkpoint is also published.

- **+** One model covers detection, pointing, visual prompting, OCR boxes/polygons, keypoints and GUI grounding
- **+** Two backends: transformers for simplicity, vLLM for batch throughput
- **+** AWQ checkpoint published, which the README says halves storage
- **+** Includes evaluation code, fine-tuning code, and a SAM pairing for masks
- **−** Custom IDEA License 1.0 on a Qwen research-licensed base; not a standard OSI license
- **−** Install pins torch 2.7.0 with CUDA 12.8 wheels, so it targets NVIDIA GPUs
- **−** Gradio demo default server_name is a hardcoded private IP and needs overriding
- **−** No release tags and no Docker setup

<sub>GPU required · Needs PyTorch 2.7.0, CUDA 12.8, transformers, vLLM (optional), Gradio · Models: Rex-Omni 3B, Rex-Omni-AWQ, Hugging Face checkpoints · port 5211 · [Repo](https://github.com/idea-research/rex-omni) · [▶️ Demo ↗](https://huggingface.co/spaces/Mountchicken/Rex-Omni) · [🌐 Site ↗](https://rex-omni.github.io/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/rex-omni/)</sub>

<a name="text2vec"></a>
### #&#8288;172 [text2vec](https://github.com/shibing624/text2vec) <sub>score [23](../README.md#-how-we-rank "Score 23/100. Adoption: popular (66) · Freshness: quiet (12) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 5.0k · Apache-2.0 · Feb 2026</sub>

**Python library for sentence embeddings and Chinese text similarity models.**

text2vec is a PyTorch-based Python library that encodes words, sentences and paragraphs into vectors. It implements Word2Vec, SBERT, CoSENT and BGE training and inference, and links pretrained Chinese and multilingual CoSENT models on Hugging Face, benchmarked with Spearman scores on ATEC, BQ, LCQMC, PAWSX and STS-B. It also supports multi-GPU/CPU inference and a CLI for batch encoding.

- **+** Pretrained Chinese and multilingual CoSENT models, with published Spearman scores on seven test sets
- **+** Covers training and inference for SBERT, CoSENT and BGE in one package
- **+** Multi-GPU and multi-CPU inference, plus a CLI for batch encoding
- **+** Models also load via plain transformers or sentence-transformers, so the library is optional
- **−** Last release v1.2.9 is from September 2023; newer embedding models are not covered
- **−** README and docs are mostly in Chinese; English version is a separate file
- **−** Word2Vec vector file link points to Baidu Pan, awkward outside China
- **−** Released models are 2023-era BERT-base size, except one bge-large variant

<sub>GPU optional · Needs PyTorch, transformers, gensim · Models: Word2Vec, SBERT, CoSENT, BGE, Hugging Face transformers models · [Repo](https://github.com/shibing624/text2vec) · [▶️ Demo ↗](https://huggingface.co/spaces/shibing624/text2vec) · [📖 Docs ↗](https://github.com/shibing624/text2vec/wiki) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/text2vec/)</sub>

<a name="deepjazz"></a>
### #&#8288;173 [deepjazz](https://github.com/jisungk/deepjazz) <sub>score [23](../README.md#-how-we-rank "Score 23/100. Adoption: known (48) · Freshness: quiet (29) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.9k · Apache-2.0 · Mar 2026</sub>

**Generates jazz melodies from a MIDI file with a two-layer LSTM.**

deepjazz trains a two-layer LSTM in Keras and Theano on a single MIDI file, then generates new jazz-style music from it. It was written in 36 hours at a hackathon and runs as a Python script on CPU or an NVIDIA GPU. The author states it is no longer actively developed.

- **+** Small codebase: one generator script plus MIDI preprocessing, easy to read end to end
- **+** Runs on CPU, with an optional Theano GPU mode for NVIDIA cards
- **+** Code is Apache-2.0 licensed
- **−** No longer actively developed, per the README
- **−** Needs bleeding-edge Theano from GitHub, an obsolete backend
- **−** Other MIDI files require editing preprocess.py to select the melody part
- **−** Images and media are copyrighted separately from the Apache-2.0 code

<sub>GPU optional · Needs Keras, Theano, music21 · Models: MIDI input, two-layer LSTM · [Repo](https://github.com/jisungk/deepjazz) · [🌐 Site ↗](https://deepjazz.io) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/deepjazz/)</sub>

<a name="scgpt"></a>
### #&#8288;174 [scgpt](https://github.com/bowang-lab/scgpt) <sub>score [22](../README.md#-how-we-rank "Score 22/100. Adoption: niche (27) · Freshness: slowing (30) · Maintenance: weak (17) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.7k · MIT · Apr 2026</sub>

**Pretrained transformer models for single-cell RNA-seq and multi-omics analysis.**

scGPT is the official codebase for a generative transformer pretrained on up to 33 million human cells. It ships checkpoints, a fine-tuning script for scRNA-seq integration, faiss-based reference mapping and gene regulatory network examples. Checkpoints cover whole-human, organ-specific (brain, blood, heart, lung, kidney) and pan-cancer data.

- **+** Eight pretrained checkpoints, from whole-human (33M cells) to organ-specific and pan-cancer
- **+** Reference mapping indexes 33M cells in under 1GB; 10,000 queries take under 1 second on GPU
- **+** Same load_pretrained call works on PyTorch CPU, GPU and flash-attn backends
- **+** Installable from PyPI, with readthedocs documentation and zero-shot tutorials
- **−** Pretraining code with generative attention masking is still unchecked on the to-do list
- **−** Fine-tuning examples for multi-omics, annotation, perturbation and generation are not done
- **−** Checkpoints are distributed via Google Drive folders, not the HuggingFace model hub
- **−** flash-attn is pinned below 1.0.5 and tied to CUDA 11.7; Poetry install is out of sync

<sub>GPU optional · Needs Python >= 3.7.13, R >= 3.6.1, PyTorch, flash-attn (optional), faiss, wandb (optional) · Models: scGPT whole-human, scGPT continual pretrained, scGPT organ-specific (brain, blood, heart, lung, kidney), scGPT pan-cancer · [Repo](https://github.com/bowang-lab/scgpt) · [▶️ Demo ↗](https://app.superbio.ai/apps/299?id=6548f339a9ed6f6e5560b07d) · [📖 Docs ↗](https://scgpt.readthedocs.io/en/latest/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/scgpt/)</sub>

<a name="basic-pitch"></a>
### #&#8288;175 [basic-pitch](https://github.com/spotify/basic-pitch) <sub>score [21](../README.md#-how-we-rank "Score 21/100. Adoption: popular (71) · Freshness: quiet (0) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 6.3k · Apache-2.0 · Nov 2025</sub>

**Python library that transcribes audio to MIDI with pitch bends.**

Basic Pitch is a Spotify Audio Intelligence Lab library for automatic music transcription. It runs a lightweight neural network that turns an audio file into polyphonic MIDI with pitch bends, without being tied to one instrument. It ships as a pip package with a CLI and a Python API, and includes TensorFlow, CoreML, TFLite and ONNX versions of the model.

- **+** Instrument-agnostic polyphonic transcription to MIDI, including pitch bends
- **+** Model ships in TensorFlow, CoreML, TensorFlowLite and ONNX formats
- **+** CLI can also save a WAV rendering, raw NPZ outputs and CSV note events
- **+** Installs with pip and does not require TensorFlow by default
- **−** Meant for one instrument at a time; multi-instrument mixes are not the target
- **−** Stereo input is down-mixed to mono and resampled to 22050 Hz
- **−** Mac M1 supported only on Python 3.10; README lists Python up to 3.11
- **−** Last release was August 2024

<sub>Docker · Needs librosa, TensorFlow (optional) · Models: TensorFlow, CoreML, TensorFlow Lite, ONNX · [Repo](https://github.com/spotify/basic-pitch) · [▶️ Demo ↗](https://basicpitch.io) · [🌐 Site ↗](https://basicpitch.io) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/basic-pitch/)</sub>

<a name="alphageometry"></a>
### #&#8288;176 [alphageometry](https://github.com/google-deepmind/alphageometry) <sub>score [21](../README.md#-how-we-rank "Score 21/100. Adoption: popular (66) · Freshness: quiet (3) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.9k · Apache-2.0 · Jan 2026</sub>

**Research code for DDAR and AlphaGeometry olympiad geometry theorem provers.**

Reproduces the two geometry provers from the 2024 Nature paper: DDAR, a symbolic deduction engine (DD plus algebraic reasoning), and AlphaGeometry, which adds a 150M-parameter transformer that proposes auxiliary constructions via beam search in JAX. It prints numbered, fully justified proofs and ships the IMO-AG-30 and JGEX-AG-231 problem sets. DDAR solves 14 of 30 IMO-AG-30 problems and AlphaGeometry solves 25.

- **+** DDAR runs standalone without meliad or sentencepiece, so no checkpoint is needed
- **+** Proofs are printed step by step with numbered, traceable predicates
- **+** Includes benchmark problem files and a test suite for checking reproduced results
- **+** Checkpoint and vocabulary are provided via download.sh under CC BY 4.0
- **−** Paper-scale results need 4 V100 GPUs and 250 CPU workers; parallelism code was removed
- **−** Meliad must be cloned manually because it is not on pip
- **−** Issue #14 reports LM scores differ between users, though top beams match
- **−** README says Google will not maintain or support the code

<sub>GPU optional · Needs meliad, JAX, Flax, TensorFlow, gin-config, SentencePiece, Python 3.10 · Models: AlphaGeometry 150M transformer checkpoint · [Repo](https://github.com/google-deepmind/alphageometry) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/alphageometry/)</sub>

<a name="cube"></a>
### #&#8288;177 [cube](https://github.com/roblox/cube) <sub>score [21](../README.md#-how-we-rank "Score 21/100. Adoption: niche (17) · Freshness: recent (55) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.4k · custom license · May 2026</sub>

**Text-to-3D mesh generation models and inference code from Roblox.**

Cube releases weights and PyTorch inference code for an auto-regressive text-to-shape model that tokenizes 3D geometry with a VQ-VAE and writes .obj meshes. Version 0.5 adds bounding box conditioning, and CubePart generates one mesh per element of a user-defined parts schema from an input mesh. It runs as a CLI or a Python library (Engine, EngineFast).

- **+** Weights on Hugging Face, with a CLI and a Python API (Engine, EngineFast)
- **+** Bounding box conditioning in v0.5 controls the aspect ratio of generated shapes
- **+** CubePart outputs one mesh per schema element for animation and scripting
- **+** Runs on CUDA GPUs and on Apple Silicon via MPS
- **−** Geometry only; texture and scene layout generation are listed as upcoming
- **−** Extreme bounding boxes can give disconnected parts or diagonal shapes
- **−** --fast-inference wants 24GB VRAM and does not work on macOS
- **−** License is not identified (NOASSERTION) and there are no tagged releases

<sub>GPU required · Needs PyTorch, Hugging Face model weights, Blender >= 4.3 (optional, for turntable GIF), MeshLab (optional, for mesh simplification) · Models: cube3d-v0.5, CubePart · [Repo](https://github.com/roblox/cube) · [▶️ Demo ↗](https://huggingface.co/spaces/Roblox/cube3d-interactive) · [🌐 Site ↗](https://cubepart.github.io/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/cube/)</sub>

<a name="glm-image"></a>
### #&#8288;178 [glm-image](https://github.com/zai-org/glm-image) <sub>score [21](../README.md#-how-we-rank "Score 21/100. Adoption: niche (7) · Freshness: quiet (29) · Maintenance: patchy (33) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.1k · Apache-2.0 · Mar 2026</sub>

**Image generation model pairing a 9B autoregressive part with a 7B diffusion decoder.**

GLM-Image generates images with a 9B autoregressive model, initialized from GLM-4-9B-0414, feeding a 7B single-stream DiT decoder with a Glyph Encoder for text rendering. One model does text-to-image and image-to-image tasks such as editing, style transfer and identity-preserving generation. It runs through diffusers or transformers, or is served with SGLang using OpenAI-style image endpoints.

- **+** Reports the top CVTG-2K word accuracy (0.9116) among the models in its text-rendering table
- **+** One model covers text-to-image, editing, style transfer and multi-subject consistency
- **+** Integrated in diffusers and transformers; SGLang serves /v1/images/generations and /v1/images/edits
- **+** Weights on Hugging Face and ModelScope under Apache-2.0
- **−** README says it needs one GPU with over 80GB memory, or multiple GPUs
- **−** Slow: 64s for a 1024x1024 image on an H100, 252s at 2048x2048
- **−** Needs transformers and diffusers installed from git source, not released packages
- **−** Width and height must be divisible by 32 and must be set even for edits

<sub>GPU required · Needs PyTorch, transformers, diffusers, SGLang (optional) · Models: GLM-Image (Hugging Face), text-to-image, image-to-image · port 30000 · [Repo](https://github.com/zai-org/glm-image) · [📖 Docs ↗](https://docs.z.ai/guides/image/glm-image) · [🌐 Site ↗](https://z.ai/blog/glm-image) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/glm-image/)</sub>

<a name="lumina-dimoo"></a>
### #&#8288;179 [lumina-dimoo](https://github.com/alpha-vllm/lumina-dimoo) <sub>score [21](../README.md#-how-we-rank "Score 21/100. Adoption: niche (3) · Freshness: recent (51) · Maintenance: weak (17) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.0k · Apache-2.0 · May 2026</sub>

**Discrete diffusion model for text-to-image, image editing and image understanding.**

Lumina-DiMOO is an open-weight diffusion language model that handles text-to-image, image-to-image (editing, subject-driven, inpainting, outpainting, dense prediction) and image understanding with one discrete diffusion architecture. The repo ships inference scripts, a max-logit cache for faster sampling, fine-tuning code and VLMEvalKit evaluation. Checkpoints are on Hugging Face, with Diffusers and ComfyUI ports linked.

- **+** One model covers generation, editing, inpainting, dense prediction and image understanding
- **+** ML-Cache option cuts 1536x768 sampling from 58.2s to 32.2s on one A800
- **+** Training and pre-tokenizer scripts included for fine-tuning on own data
- **+** Diffusers and ComfyUI integrations linked; multi-GPU DDP sampling script provided
- **−** Reference run uses 38.9 GB GPU memory; cache raises it to 45.9 GB
- **−** Script-based CLI only; no bundled web UI or server API
- **−** Test-time scaling code still unchecked in the open-source plan
- **−** No tagged releases; setup is a conda env with pip requirements

<sub>GPU required · Needs conda, PyTorch, VLMEvalKit (evaluation only), OpenAI-compatible API for evaluation judge · Models: Lumina-DiMOO (Hugging Face), Diffusers, ComfyUI · [Repo](https://github.com/alpha-vllm/lumina-dimoo) · [▶️ Demo ↗](https://synbol.github.io/Lumina-DiMOO/) · [📖 Docs ↗](http://arxiv.org/abs/2510.06308) · [🌐 Site ↗](https://synbol.github.io/Lumina-DiMOO/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/lumina-dimoo/)</sub>

<a name="qwen3"></a>
### #&#8288;180 [qwen3](https://github.com/qwenlm/qwen3) <sub>score [20](../README.md#-how-we-rank "Score 20/100. Adoption: widely used (93) · Freshness: quiet (4) · Maintenance: weak (4) · Agent-ready: none (0) (each out of 100, weighted). Penalty: no license. Click for how we rank.") · ⭐ 28k · no license · Jan 2026</sub>

**Open-weight Qwen3 LLM family with dense and MoE models, 0.6B to 235B.**

Qwen3 is Alibaba's open-weight LLM series, with dense models from 0.6B to 32B and MoE models at 30B-A3B and 235B-A22B. The repo is mainly a README that links to checkpoints on Hugging Face and ModelScope, plus run and deploy instructions for Transformers, llama.cpp, Ollama, vLLM, SGLang and TensorRT-LLM. The 2507 update splits the line into Instruct and Thinking variants with 256K context, extendable to 1M tokens.

- **+** Wide size range: 0.6B, 1.7B, 4B, 8B, 14B, 32B, 30B-A3B, 235B-A22B
- **+** Run guides for llama.cpp, Ollama, LM Studio, MLX, OpenVINO, ExecuTorch and MNN
- **+** Serving examples for vLLM, SGLang and TensorRT-LLM expose an OpenAI-compatible API
- **+** 256K native context in 2507 models, extendable to 1M tokens
- **−** No license detected in the repo; terms must be checked on each model card
- **−** Repo holds docs and snippets, not the training code or data
- **−** Multi-step tool use with thinking models may degrade in vLLM and SGLang
- **−** Qwen3-2507 evaluation blog is listed as coming soon

<sub>GPU optional · Needs transformers>=4.51.0, llama.cpp>=b5401, vllm>=0.9.0, sglang>=0.4.6.post1 · Models: Transformers, GGUF, GPTQ, AWQ, MLX · [Repo](https://github.com/qwenlm/qwen3) · [▶️ Demo ↗](https://huggingface.co/spaces/Qwen/Qwen3-Demo) · [📖 Docs ↗](https://qwen.readthedocs.io/) · [🌐 Site ↗](https://chat.qwen.ai/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/qwen3/)</sub>

<a name="star-vector"></a>
### #&#8288;181 [star-vector](https://github.com/joanrod/star-vector) <sub>score [19](../README.md#-how-we-rank "Score 19/100. Adoption: popular (65) · Freshness: quiet (0) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.7k · Apache-2.0 · Nov 2025</sub>

**Vision-language model that converts images and text into SVG code.**

StarVector is a multimodal model built on StarCoder that generates SVG code directly from an image (image2SVG) or a text prompt (text2SVG). The repo has inference code, 1B and 8B checkpoints on Hugging Face, training scripts (DeepSpeed for 1B, FSDP for 8B), the SVG-Stack dataset and the SVG-Bench evaluation suite. A Gradio demo runs on the HF backend or a vLLM fork.

- **+** Outputs SVG code using primitives like ellipses, polygons and text, not only path curves
- **+** Ships 1B and 8B checkpoints plus SVG-Stack (2.1M train) and SVG-Bench datasets
- **+** Includes training and evaluation scripts, with HF and vLLM generation backends
- **+** 8B has the highest listed DinoScore on all five SVG-Bench sets in the README table
- **−** Not trained on natural images or illustrations; suited to icons, logos, diagrams, charts
- **−** vLLM backend needs a separate StarVector fork of vLLM
- **−** Demo needs three processes (controller, web server, worker) started by hand
- **−** Reference training commands assume 8 GPUs

<sub>GPU required · Docker · Needs PyTorch, Hugging Face Transformers, Gradio, vLLM fork (optional), DeepSpeed and Accelerate (training) · Models: starvector-1b-im2svg, starvector-8b-im2svg, Hugging Face Transformers, vLLM · port 7000 · [Repo](https://github.com/joanrod/star-vector) · [🌐 Site ↗](https://starvector.github.io/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/star-vector/)</sub>

<a name="chinese-xlnet"></a>
### #&#8288;182 [chinese-xlnet](https://github.com/ymcui/chinese-xlnet) <sub>score [19](../README.md#-how-we-rank "Score 19/100. Adoption: niche (24) · Freshness: slowing (40) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.6k · Apache-2.0 · Apr 2026</sub>

**Pretrained Chinese XLNet-base and XLNet-mid checkpoints with fine-tuning scripts.**

Releases two Chinese XLNet checkpoints, XLNet-base (12 layers, 117M parameters) and XLNet-mid (24 layers, 209M), trained on Chinese Wikipedia plus 5.4B words of encyclopedia, news and Q&A data. Weights are on Hugging Face (PyTorch) and Baidu Netdisk (TensorFlow). The repo documents the TPU pretraining commands and fine-tuning scripts for CMRC 2018, DRCD and ChnSentiCorp.

- **+** Loads via Transformers as hfl/chinese-xlnet-base or hfl/chinese-xlnet-mid
- **+** Reports max and mean over 10 seeds against BERT-wwm-ext on three Chinese tasks
- **+** Full pretraining recipe included: SentencePiece 32000 vocab, tf_records generation, TPU train command
- **+** XLNet-mid beats BERT-wwm-ext on CMRC 2018 F1 and on DRCD
- **−** Encoder-only 2019-era models, not generative LLMs; no chat or instruction use
- **−** Pretraining corpus is not released because of copyright
- **−** Fine-tuning code targets TensorFlow and Cloud TPU; GPU needs parameter changes
- **−** XLNet-base ChnSentiCorp results are blank in the results table

<sub>GPU optional · Needs TensorFlow, Hugging Face Transformers, SentencePiece, Cloud TPU (for pretraining and fine-tuning) · Models: XLNet-base, XLNet-mid, TensorFlow checkpoints, PyTorch weights · [Repo](https://github.com/ymcui/chinese-xlnet) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/chinese-xlnet/)</sub>

<a name="mmaudio"></a>
### #&#8288;183 [mmaudio](https://github.com/hkchengrex/mmaudio) <sub>score [18](../README.md#-how-we-rank "Score 18/100. Adoption: known (45) · Freshness: quiet (14) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.5k · MIT · Feb 2026</sub>

**Video-to-audio and text-to-audio synthesis model with frame-level synchronization.**

MMAudio generates audio synchronized to an input video, a text prompt, or both, using a model jointly trained on audio-visual and audio-text datasets. A Synchformer-based synchronization module aligns the output to video frames. The repo provides a command-line demo, a Gradio app, training and evaluation scripts, and downloads pretrained checkpoints automatically (CVPR 2025 paper).

- **+** Inference needs about 6GB GPU memory in 16-bit mode with the default large_44k_v2 model
- **+** Handles video-to-audio and text-to-audio; omitting --video switches to text-only
- **+** Includes training and batch evaluation scripts, not just inference
- **+** Code is MIT licensed; Hugging Face, Colab and Replicate demos are available
- **−** Pretrained checkpoints are CC-BY-NC 4.0, so non-commercial use only
- **−** Tested only on Ubuntu; requires PyTorch 2.5.1+ with a CUDA setup
- **−** Sometimes produces unintelligible speech-like sounds and low-quality background music
- **−** Struggles with unfamiliar concepts; quality drops when duration strays far from 8 seconds

<sub>GPU required · Needs Python 3.9+, PyTorch 2.5.1+, torchvision, torchaudio, PyAV · Models: large_44k_v2, MMAudio checkpoints (Hugging Face) · port 7860 · [Repo](https://github.com/hkchengrex/mmaudio) · [▶️ Demo ↗](https://huggingface.co/spaces/hkchengrex/MMAudio) · [🌐 Site ↗](https://hkchengrex.github.io/MMAudio) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/mmaudio/)</sub>

<a name="mambavision"></a>
### #&#8288;184 [mambavision](https://github.com/nvlabs/mambavision) <sub>score [18](../README.md#-how-we-rank "Score 18/100. Adoption: known (39) · Freshness: quiet (20) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.3k · custom license · Mar 2026</sub>

**Hybrid Mamba-Transformer vision backbone with pretrained ImageNet checkpoints.**

Official PyTorch implementation of MambaVision, a hierarchical vision backbone that mixes Mamba-style mixer blocks with self-attention. It ships ImageNet-1K and 21K classification checkpoints from 31.8M to 739.6M parameters, loadable via the `mambavision` pip package or Hugging Face with `trust_remote_code`. Code and models for COCO detection (Cascade Mask R-CNN) and ADE20K segmentation (UPerNet) are included.

- **+** Checkpoints from 31.8M to 739.6M params; L3-512-21K reports 88.1% ImageNet top-1
- **+** Accepts any input resolution; returns 4-stage multi-scale features for downstream tasks
- **+** Loads via pip package or Hugging Face; Colab notebook provided
- **+** Includes detection and segmentation configs, logs and checkpoints
- **−** Vision backbone only; no chat, serving API or UI
- **−** License is not a standard SPDX identifier; business use goes through NVIDIA licensing
- **−** Examples assume CUDA; CPU or Apple Silicon use is not documented
- **−** Detection and segmentation live in separate subfolders with their own setup

<sub>GPU required · Docker · Needs PyTorch, timm, transformers · Models: PyTorch .pth.tar checkpoints, Hugging Face transformers · [Repo](https://github.com/nvlabs/mambavision) · [▶️ Demo ↗](https://colab.research.google.com/drive/1WR8LAzRMoK19RiFA-Br0Xxir_Htb3pLf) · [📖 Docs ↗](https://arxiv.org/abs/2407.08083) · [🌐 Site ↗](https://huggingface.co/collections/nvidia/mambavision-66943871a6b36c9e78b327d3) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/mambavision/)</sub>

<a name="chinese-llama-alpaca-3"></a>
### #&#8288;185 [chinese-llama-alpaca-3](https://github.com/ymcui/chinese-llama-alpaca-3) <sub>score [18](../README.md#-how-we-rank "Score 18/100. Adoption: known (33) · Freshness: quiet (28) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.0k · Apache-2.0 · Apr 2026</sub>

**Llama-3 8B base and instruct models continued-trained on Chinese data.**

Releases Llama-3-Chinese-8B base and Llama-3-Chinese-8B-Instruct (v1, v2, v3) built on Meta Llama-3 with LoRA plus full embedding/lm-head training on about 120GB of Chinese text and about 5M instructions. Weights ship as full, LoRA and GGUF files, with pretraining and instruction fine-tuning scripts, instruction datasets, and guides for llama.cpp, transformers, vLLM, Ollama, LM Studio and text-generation-webui.

- **+** Weights in full, LoRA and GGUF formats, with importance-matrix quantized GGUF variants
- **+** Includes pretraining and instruction fine-tuning scripts plus released instruction datasets
- **+** Benchmarks reported on C-Eval, CMMLU, MMLU, LongBench and Open LLM Leaderboard against Llama-3 baselines
- **+** Keeps the original 128K Llama-3 vocabulary, so it stays compatible with the Llama-3 ecosystem
- **−** Only 8B size; no larger or smaller variants listed
- **−** Context window is 8K native; longer needs PI, NTK or YaRN extension
- **−** Last release was 2024-05-30, based on Llama-3 rather than newer model generations
- **−** v3 long-text score (40.5) is below v2 (46.4) on LongBench

<sub>GPU optional · Needs llama.cpp, transformers, vLLM, Ollama, LM Studio, text-generation-webui · Models: Llama-3-Chinese-8B, Llama-3-Chinese-8B-Instruct v1/v2/v3, GGUF, LoRA · [Repo](https://github.com/ymcui/chinese-llama-alpaca-3) · [▶️ Demo ↗](https://huggingface.co/spaces/hfl-rc/llama-3-chinese-8b-instruct-demo) · [📖 Docs ↗](https://github.com/ymcui/Chinese-LLaMA-Alpaca-3/wiki) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/chinese-llama-alpaca-3/)</sub>

<a name="chinese-electra"></a>
### #&#8288;186 [chinese-electra](https://github.com/ymcui/chinese-electra) <sub>score [18](../README.md#-how-we-rank "Score 18/100. Adoption: niche (18) · Freshness: slowing (40) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.4k · Apache-2.0 · Apr 2026</sub>

**Pretrained Chinese ELECTRA encoders with fine-tuning scripts for six tasks.**

Releases Chinese ELECTRA discriminator and generator checkpoints in small, small-ex, base and large sizes (12M to 324M parameters), trained by HFL on 20G and 180G corpora, plus legal-domain variants. Includes TensorFlow fine-tuning code adapted from Google's ELECTRA for CMRC 2018, DRCD, XNLI, ChnSentiCorp, LCQMC and BQ Corpus. Weights load through Hugging Face Transformers or PaddleHub.

- **+** ELECTRA-small has 12M parameters, about 1/10 of BERT-base's 102M
- **+** Benchmark tables on six Chinese tasks, with max and mean over 10 seeds
- **+** Weights on Hugging Face Hub, plus TensorFlow checkpoints and PaddleHub modules
- **+** Legal-domain variants in small, base and large sizes
- **−** Encoder-only models for classification and QA, not text generation
- **−** Small variants score below BERT-base and RoBERTa-wwm-ext on most listed tasks
- **−** Fine-tuning scripts are TensorFlow-based and follow the original ELECTRA code
- **−** Pretraining data is not shared and the repo has no tagged releases

<sub>Needs TensorFlow, Hugging Face Transformers, PaddleHub · Models: ELECTRA-small, ELECTRA-small-ex, ELECTRA-base, ELECTRA-large, ELECTRA-180g variants · [Repo](https://github.com/ymcui/chinese-electra) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/chinese-electra/)</sub>

<a name="openfold"></a>
### #&#8288;187 [openfold](https://github.com/aqlaboratory/openfold) <sub>score [17](../README.md#-how-we-rank "Score 17/100. Adoption: popular (56) · Freshness: quiet (0) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.5k · Apache-2.0 · Dec 2025</sub>

**Trainable PyTorch reproduction of DeepMind's AlphaFold 2.**

OpenFold reimplements AlphaFold 2 in PyTorch so the model can be run for protein structure prediction and also retrained. The README defers installation, inference and training instructions to a ReadTheDocs site. Code is Apache-2.0, while DeepMind's pretrained parameters are under CC BY 4.0.

- **+** Trainable, not inference-only, so AlphaFold 2 can be retrained on new data
- **+** Code is Apache-2.0; pretrained parameters are CC BY 4.0
- **+** Separate docs site covers installation, inference and training
- **+** Backed by a paper and the OpenProteinSet training data
- **−** README has no install steps, hardware requirements or usage examples
- **−** Pretrained weights come from DeepMind and have a different license than the code
- **−** Narrow scope: protein structure prediction, not a general model library
- **−** Last release (April 2025) is older than the latest commit (December 2025)

<sub>Docker · Models: AlphaFold 2 parameters, AlphaFold-Multimer · [Repo](https://github.com/aqlaboratory/openfold) · [📖 Docs ↗](https://openfold.readthedocs.io/en/latest/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/openfold/)</sub>

<a name="objectron"></a>
### #&#8288;188 [objectron](https://github.com/google-research-datasets/objectron) <sub>score [17](../README.md#-how-we-rank "Score 17/100. Adoption: known (41) · Freshness: quiet (17) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.4k · custom license · Mar 2026</sub>

**Dataset of object-centric videos with 3D bounding box and camera pose annotations.**

Objectron is a dataset of 15K short object-centric video clips and over 4M annotated images across nine categories (bike, book, bottle, camera, cereal box, chair, cup, laptop, shoe). Each sample has manually annotated 3D bounding boxes plus AR metadata: camera poses, sparse point clouds and planar surfaces. The repo supplies protobuf schemas, tf.record loaders, 3D IoU evaluation and notebooks for TensorFlow, PyTorch and JAX.

- **+** Manual 3D box labels with camera pose, point clouds and surface planes per video
- **+** Covers 9 object categories, collected in 10 countries across five continents
- **+** Notebooks for TensorFlow, PyTorch, 3D IoU evaluation and NeRF training
- **+** Ships tf.Example and tf.SequenceExample shards plus train/test split indexes
- **−** Full dataset is 4.4TB (1.9TB raw), so downloading needs substantial storage
- **−** Released under C-UDA-1.0, a data-use agreement rather than a standard open-source license
- **−** Only nine fixed object categories
- **−** Last release was April 2021; the README says it is not officially supported

<sub>GPU optional · Needs Google Cloud Storage bucket, TensorFlow, PyTorch, Apache Beam · Models: tf.Example, tf.SequenceExample, protobuf · [Repo](https://github.com/google-research-datasets/objectron) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/objectron/)</sub>

<a name="vitpose"></a>
### #&#8288;189 [vitpose](https://github.com/vitae-transformer/vitpose) <sub>score [17](../README.md#-how-we-rank "Score 17/100. Adoption: known (39) · Freshness: quiet (0) · Maintenance: weak (17) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.2k · Apache-2.0 · Dec 2025</sub>

**PyTorch ViT models for human and animal pose estimation on COCO.**

Official PyTorch implementation of ViTPose (NeurIPS 2022) and ViTPose++ (TPAMI 2023), plain Vision Transformer top-down heatmap models for keypoint estimation. Configs for training and evaluation cover S/B/L/H sizes with MAE pretraining. Multi-task ViTPose++ checkpoints span COCO, AIC, MPII, AP10K, APT36K and WholeBody. The README reports 81.1 AP on COCO test-dev.

- **+** Reports 81.1 AP on COCO test-dev, with AP/AR tables for COCO, MPII, OCHuman and AP-10K
- **+** Configs for training and evaluation, plus logs for the single-task runs
- **+** ViTPose++ multi-task checkpoints cover human, animal and whole-body keypoints
- **+** Hugging Face Spaces demos for image and video input
- **−** Weights are hosted on OneDrive links, not a model hub
- **−** ViTPose-G rows list no config or weight link
- **−** CrowdPose training data may overlap other validation sets, per the README note
- **−** Top-down approach: needs a separate person detector for bounding boxes

<sub>Docker · Needs PyTorch, MAE pretrained weights · Models: ViTPose-S/B/L/H/G, ViTPose++-S/B/L/H, PyTorch checkpoints · [Repo](https://github.com/vitae-transformer/vitpose) · [▶️ Demo ↗](https://huggingface.co/spaces/hysts/ViTPose_video) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/vitpose/)</sub>

<a name="materials-discovery"></a>
### #&#8288;190 [materials_discovery](https://github.com/google-deepmind/materials_discovery) <sub>score [17](../README.md#-how-we-rank "Score 17/100. Adoption: niche (12) · Freshness: slowing (44) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.3k · Apache-2.0 · Apr 2026</sub>

**GNoME dataset of stable crystals plus JAX model definitions for materials discovery.**

Google DeepMind's release of the GNoME materials dataset: over 520,000 inorganic crystals within 1 meV/atom of the convex hull, including 381,000 newly found stable materials. It ships CSV summaries of DFT energies, compressed structure files, r²SCAN data, and model definitions for GNoME and a JAX NequIP implementation. Colab notebooks cover exploring chemical systems and computing decomposition energies.

- **+** Large DFT-derived dataset: over 520,000 materials with formation and decomposition energies
- **+** Includes r²SCAN energy summaries for binaries and ternaries alongside PBE baseline
- **+** Provides GNoME and JAX NequIP model definitions with basic configs
- **+** Colabs for structure visualization and decomposition energy calculation
- **−** Data is CC BY-NC 4.0, so commercial use is excluded; only code is Apache-2.0
- **−** Model training colabs and configs are listed as upcoming, not released
- **−** Structures sit in a cloud bucket as compressed ZIPs, so loading is awkward
- **−** Research code that the authors say may have bugs and sharp edges

<sub>Needs Google Colab, Cloud bucket for structure data · Models: GNoME (message passing GNN), NequIP (JAX) · [Repo](https://github.com/google-deepmind/materials_discovery) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/materials-discovery/)</sub>

<a name="uni-moe"></a>
### #&#8288;191 [uni-moe](https://github.com/hitsz-tmg/uni-moe) <sub>score [16](../README.md#-how-we-rank "Score 16/100. Adoption: niche (7) · Freshness: active (80) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Penalty: no license. Click for how we rank.") · ⭐ 1.1k · no license · Aug 2026</sub>

**Mixture-of-experts omnimodal LLM family for text, image, speech and audio.**

Uni-MoE is a research codebase and set of released checkpoints from HITsz-TMG for omnimodal large models using mixture-of-experts. Uni-MoE-2.0-Omni is built on Qwen2.5-7B and handles understanding across text, images, video and speech, and generates images, text and speech. UniMoE-Audio covers voice cloning, TTS, text-to-music and video-to-music. Earlier 1.0 releases include an 8-expert checkpoint and multi-node fine-tuning scripts.

- **+** Covers understanding and generation across images, text, speech and music in one model family
- **+** Uni-MoE-2.0-Omni is integrated into the lmms-eval evaluation framework
- **+** Weights published on Hugging Face and ModelScope, with papers (TPAMI, arXiv) for each release
- **+** Includes multi-node, multi-GPU fine-tuning scripts and expert-parallel MoE training for v1.0
- **−** No license stated in the repository
- **−** No Docker image or serving API; usage is through research scripts
- **−** Top-level README has no install steps or hardware requirements; details sit in subfolders
- **−** Demo badges link back to the repo, not a hosted playground

<sub>Models: Uni-MoE-2.0-Omni (Qwen2.5-7B base), UniMoE-Audio, Uni-MoE 1.0 (8 experts), Uni-MoE v1.5 · [Repo](https://github.com/hitsz-tmg/uni-moe) · [📖 Docs ↗](https://github.com/HITsz-TMG/Uni-MoE/tree/master/Uni-MoE-2) · [🌐 Site ↗](https://idealistxy.github.io/Uni-MoE-v2.github.io/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/uni-moe/)</sub>

<a name="molmoact"></a>
### #&#8288;192 [molmoact](https://github.com/allenai/molmoact) <sub>score [15](../README.md#-how-we-rank "Score 15/100. Adoption: niche (0) · Freshness: slowing (48) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 397 · Apache-2.0 · May 2026</sub>

**Training and inference code for Ai2's MolmoAct robot action reasoning models.**

MolmoAct is Ai2's repository for training, fine-tuning and running 7B vision-language-action models that predict depth tokens, a 2D visual trace and robot actions from images and an instruction. It includes preprocessing of LeRobot datasets, LoRA fine-tuning, Hugging Face and vLLM inference scripts, and pre-training, mid-training and LIBERO replication recipes. The README notes a successor, MolmoAct2, is released separately.

- **+** Full pipeline open: datasets, checkpoints, pre-, mid- and post-training scripts
- **+** LoRA fine-tuning on LeRobot-format data, documented for 8 A100/H100 GPUs
- **+** Inference via Hugging Face transformers or vLLM 0.8.5
- **+** Evaluation code for SimplerEnv and LIBERO, plus depth and trace visualization
- **−** Superseded by MolmoAct2, which has its own repository
- **−** Pre-training recipe uses 32 nodes of 8 GPUs; mid-training uses 16 nodes
- **−** Inference pinned to vllm==0.8.5 and transformers==4.52
- **−** Data processing needs Depth Anything V2, a VQVAE checkpoint and lerobot 0.3.3

<sub>GPU required · Docker · Needs PyTorch, Hugging Face, vLLM, LeRobot, Depth-Anything-V2, Weights & Biases · Models: MolmoAct-7B-D, MolmoAct-7B-O, MolmoAct-7B-D-Pretrain, MolmoAct-7B-D-Pretrain-RT-1 · [Repo](https://github.com/allenai/molmoact) · [🌐 Site ↗](https://allenai.org/blog/molmoact) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/molmoact/)</sub>

<a name="audiox"></a>
### #&#8288;193 [audiox](https://github.com/zeyuet/audiox) <sub>score [14](../README.md#-how-we-rank "Score 14/100. Adoption: niche (21) · Freshness: quiet (26) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.6k · custom license · Mar 2026</sub>

**Diffusion transformer generating audio and music from text, video or audio input.**

AudioX is the research code for an ICLR 2026 paper on a diffusion transformer that generates audio and music from text, video and audio conditions. It ships three checkpoints (AudioX, AudioX-MAF, AudioX-MAF-MMDiT) on Hugging Face, a Gradio demo script, and a Python inference API for text-to-audio, text-to-music, video-to-audio and video-to-music. Weights are watermarked and restricted to non-commercial use.

- **+** One model covers text-to-audio, text-to-music, video-to-audio and video-to-music
- **+** Three checkpoints on Hugging Face; run_gradio.py --model downloads the chosen one
- **+** Python API exposes steps, cfg_scale and sampler type for generation
- **+** Official code from the paper authors, with a hosted Hugging Face demo
- **−** CC-BY-NC license; models are watermarked and non-commercial only
- **−** Pins Python 3.8.20 with a conda setup, which is dated
- **−** Research code: no Docker, release tags or packaged server API
- **−** Example inference uses 250 diffusion steps, slow without a GPU

<sub>GPU optional · Needs PyTorch, FFmpeg, libsndfile, Gradio, Hugging Face checkpoints · Models: AudioX, AudioX-MAF, AudioX-MAF-MMDiT · port 7860 · [Repo](https://github.com/zeyuet/audiox) · [▶️ Demo ↗](https://huggingface.co/spaces/Zeyue7/AudioX) · [🌐 Site ↗](https://zeyuet.github.io/AudioX/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/audiox/)</sub>

<a name="medicalnet"></a>
### #&#8288;194 [medicalnet](https://github.com/tencent/medicalnet) <sub>score [12](../README.md#-how-we-rank "Score 12/100. Adoption: known (40) · Freshness: quiet (0) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.3k · custom license · Nov 2025</sub>

**Pretrained 3D-ResNet models and PyTorch transfer-learning code for medical imaging.**

PyTorch implementation of Med3D: 3D-ResNet weights (depths 10 to 200) pretrained on aggregated medical datasets, plus training and testing scripts for fine-tuning on other 3D volumes. The demo transfers the weights to MRBrainS18 segmentation and supports multi-GPU training. The README reports lung segmentation Dice rising from roughly 70% from scratch to 87-96% with pretraining.

- **+** Seven 3D-ResNet depths (10 to 200) with documented shortcut settings
- **+** Four checkpoints trained on 23 datasets, released 2019/07/30
- **+** Reports Dice and accuracy against from-scratch baselines for each depth
- **+** Training script supports multi-GPU via --gpu_id
- **−** Pinned to PyTorch 0.4.1, Python 3.7 and CUDA 9.0, so very old
- **−** Weights and demo data are on Google Drive or Weiyun, not in the repo
- **−** Only ResNet backbones; 3D-MobileNet, ShuffleNet and 2D models remain unchecked TODOs
- **−** Demo is wired to MRBrainS18; other datasets need a custom preprocessing script

<sub>GPU required · Needs PyTorch 0.4.1, Python 3.7.0, CUDA 9.0, cuDNN 7.0.5 · Models: 3D-ResNet 10/18/34/50/101/152/200, PyTorch .pth checkpoints · [Repo](https://github.com/tencent/medicalnet) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/medicalnet/)</sub>

<a name="openresearcher"></a>
### #&#8288;195 [openresearcher](https://github.com/tiger-ai-lab/openresearcher) <sub>score [12](../README.md#-how-we-rank "Score 12/100. Adoption: niche (13) · Freshness: recent (59) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Penalty: no license. Click for how we rank.") · ⭐ 1.3k · no license · Jun 2026</sub>

**Open 30B-A3B deep-research model with trajectory dataset and evaluation harness.**

OpenResearcher releases a 30B-A3B agentic LLM for long-horizon web research, plus a 96K-trajectory training dataset, an ~11B-token retrieval corpus and a Python harness to run and score it. The model is served with vLLM and searches through a local BM25/dense retriever (BrowseComp-Plus) or the Serper API. Training uses a Megatron-LM branch. The README reports 54.8% on BrowseComp-Plus.

- **+** Model, 96K-trajectory dataset, corpus, training branch and eval logs are all published
- **+** Local BM25 or dense retriever for BrowseComp-Plus avoids paid search APIs
- **+** Eval scripts cover BrowseComp-Plus, BrowseComp, GAIA-text and xbench-DeepResearch
- **+** Served via vLLM behind an OpenAI-style endpoint; Gradio demo on Hugging Face
- **−** No license detected in the repository
- **−** Reference setup is 8x A100 80GB; examples use 4 GPUs
- **−** Serper and OpenAI API keys needed for web search and scoring outside BrowseComp-Plus
- **−** Research harness, not a packaged app; no Docker or Compose files

<sub>GPU required · Needs vLLM, Serper API, OpenAI API, OpenJDK 21, uv, Tevatron, Megatron-LM (training) · Models: OpenResearcher-30B-A3B, Qwen3-Embedding-8B (dense retrieval), GPT-OSS-120B (data generation) · port 8001 · [Repo](https://github.com/tiger-ai-lab/openresearcher) · [▶️ Demo ↗](https://huggingface.co/spaces/OpenResearcher/OpenResearcher) · [📖 Docs ↗](https://arxiv.org/abs/2603.20278) · [🌐 Site ↗](https://github.com/TIGER-AI-Lab/OpenResearcher) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/openresearcher/)</sub>

<a name="show-o"></a>
### #&#8288;196 [show-o](https://github.com/showlab/show-o) <sub>score [11](../README.md#-how-we-rank "Score 11/100. Adoption: known (34) · Freshness: quiet (4) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.0k · Apache-2.0 · Jan 2026</sub>

**Unified transformer for multimodal understanding and image generation.**

Show-o and Show-o2 are research models from NUS Show Lab and ByteDance that use one transformer for multimodal understanding and generation. Show-o (1.3B) handles captioning, VQA, text-to-image, inpainting and extrapolation, mixing autoregressive text with discrete diffusion on image tokens. Show-o2 (1.5B and 7B) works in a 3D causal VAE space, adds video understanding, and uses autoregressive and flow-matching heads.

- **+** One model covers VQA, captioning, text-to-image, inpainting and extrapolation
- **+** Checkpoints on Hugging Face for Show-o (256 and 512 res) and Show-o2 (1.5B, 7B)
- **+** Training code for pre-training and instruction tuning, with accelerate and DeepSpeed configs
- **+** Hugging Face Space demo available; Apache-2.0 license
- **−** Research code driven by CLI scripts and YAML configs; no server or UI
- **−** Stage 1 training needs manual edits because RefinedWeb loading uses internal packages
- **−** Inference demos log results to wandb, which requires a login
- **−** Mixed-modal generation and visual tokenizer training are listed as pending features

<sub>Needs PyTorch, wandb, accelerate, Hugging Face Hub · Models: Show-o 1.3B, Show-o2 1.5B, Show-o2 7B · [Repo](https://github.com/showlab/show-o) · [▶️ Demo ↗](https://huggingface.co/spaces/showlab/Show-o) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/show-o/)</sub>

<a name="pointcnn"></a>
### #&#8288;197 [pointcnn](https://github.com/yangyanli/pointcnn) <sub>score [11](../README.md#-how-we-rank "Score 11/100. Adoption: niche (19) · Freshness: quiet (19) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.4k · custom license · Mar 2026</sub>

**TensorFlow implementation of PointCNN for point cloud classification and segmentation.**

Research code for PointCNN (NeurIPS 2018), which learns features from point clouds using X-Conv layers. The repo has training and evaluation scripts for classification on ModelNet40, ScanNet, MNIST and CIFAR-10, and for segmentation on ShapeNet Parts, S3DIS, ScanNet and Semantic3D. The authors point to a successor, PointCNN++, for ongoing development.

- **+** Per-dataset shell scripts cover download, preprocessing, training and evaluation for many benchmarks
- **+** X-Conv and X-DeConv layer settings are plain Python config files
- **+** Pretrained models are linked, and PyTorch, MXNet and Jittor ports are listed
- **+** Reports 91.7% ModelNet40 accuracy with 1024 input points
- **−** Tested only with TensorFlow 1.6, an outdated stack
- **−** Last release was 2018; the authors direct users to PointCNN++
- **−** Segmentation requires compiling a custom farthest point sampling op
- **−** Semantic3D needs about 900 GB of disk; quick_draw needs large RAM

<sub>Needs TensorFlow 1.6, transforms3d, h5py, plyfile, TensorBoard · Models: PointCNN (X-Conv) · [Repo](https://github.com/yangyanli/pointcnn) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/pointcnn/)</sub>

<a name="joycaption"></a>
### #&#8288;198 [joycaption](https://github.com/fpgaminer/joycaption) <sub>score [11](../README.md#-how-we-rank "Score 11/100. Adoption: niche (14) · Freshness: quiet (21) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.3k · Apache-2.0 · Feb 2026</sub>

**Llama 3.1-based image captioning VLM for building diffusion training datasets.**

JoyCaption is an open-weight vision-language model built on Llama 3.1 that writes captions for images, aimed at preparing diffusion model training data. It supports prompt modes such as descriptive, straightforward, Stable Diffusion and MidJourney prompts, and Danbooru, e621 and Rule34 tag lists. The repo holds usage examples (Transformers, vLLM) and finetuning scripts; the current model is Beta One.

- **+** Covers SFW and NSFW content, unlike the censored captioners it is compared against
- **+** Eleven prompt modes, including booru tag lists and Stable Diffusion prompt styles
- **+** Serves through vLLM with an OpenAI-compatible API
- **+** Includes finetuning scripts and a ComfyUI node with 8-bit and 4-bit support
- **−** Needs about 17GB VRAM at bfloat16; lower memory requires quantization
- **−** Glitches on 1.5 to 3% of outputs, such as repetition loops
- **−** Tag-list modes (Danbooru, e621, Rule34) have lower accuracy than caption modes
- **−** Not a general instruction follower; left/right and OCR errors are expected

<sub>GPU required · Needs PyTorch, Hugging Face Transformers, vLLM (optional) · Models: Llama 3.1 LLaVA-style HF checkpoint (bfloat16), 8-bit and 4-bit quantization · [Repo](https://github.com/fpgaminer/joycaption) · [▶️ Demo ↗](https://huggingface.co/spaces/fancyfeast/joy-caption-beta-one) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/joycaption/)</sub>

<a name="dreamdojo"></a>
### #&#8288;199 [dreamdojo](https://github.com/nvidia/dreamdojo) <sub>score [11](../README.md#-how-we-rank "Score 11/100. Adoption: niche (8) · Freshness: quiet (30) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.1k · Apache-2.0 · Mar 2026</sub>

**Robot world model trained on 44k hours of human egocentric video.**

DreamDojo is NVIDIA's interactive world model for robots, pretrained on 44k hours of human egocentric video and post-trained on robot data. The repo has code for latent action model training, pretraining, post-training, distillation and evaluation. Distilled models are reported to generate autoregressively at 10 FPS for over 1 minute. 2B and 14B checkpoints and GR-1 datasets are on Hugging Face.

- **+** Covers the full pipeline: latent action model, pretraining, post-training, distillation, evaluation
- **+** Releases 2B and 14B pretrained and post-trained checkpoints
- **+** Includes GR-1 post-training datasets and evaluation sets
- **+** Apache-2.0 source code with paper and project website
- **−** README gives no hardware requirements; setup details are only in linked docs
- **−** Research code for robotics, not a general-purpose video generation tool
- **−** No tagged releases
- **−** Pretraining on 44k hours of video implies heavy compute, but no figures are given

<sub>Docker · Needs Hugging Face · Models: DreamDojo 2B, DreamDojo 14B · [Repo](https://github.com/nvidia/dreamdojo) · [📖 Docs ↗](https://github.com/NVIDIA/DreamDojo/blob/main/docs/SETUP.md) · [🌐 Site ↗](https://dreamdojo-world.github.io/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/dreamdojo/)</sub>

<a name="emu"></a>
### #&#8288;200 [emu](https://github.com/baaivision/emu) <sub>score [10](../README.md#-how-we-rank "Score 10/100. Adoption: niche (29) · Freshness: quiet (5) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.8k · Apache-2.0 · Jan 2026</sub>

**Multimodal models for generating images and text.**

BAAI's Emu models generate images and text from multimodal context. The repository provides inference code for Emu1 and Emu2 and links to Emu3, a separate suite trained with next-token prediction.

- **+** Emu1 and Emu2 both ship with inference code.
- **+** Emu2 supports in-context learning for multimodal understanding and generation.
- **−** Emu3 is maintained in a separate repository.
- **−** The linked Emu2 demo uses plain HTTP.

<sub>Models: Emu1, Emu2 · [Repo](https://github.com/baaivision/emu) · [▶️ Demo ↗](http://218.91.113.230:9002/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/emu/)</sub>

<a name="large-time-series-model"></a>
### #&#8288;201 [large-time-series-model](https://github.com/thuml/large-time-series-model) <sub>score [10](../README.md#-how-we-rank "Score 10/100. Adoption: niche (4) · Freshness: slowing (30) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.0k · MIT · Mar 2026</sub>

**Pretrained Transformers for time series forecasting.**

Timer and Sundial forecast time series in Python without task-specific training or a GPU. Sundial generates multiple plausible forecasts for estimating quantiles and confidence intervals. The repository also provides the UTSD dataset and scripts for imputation and anomaly detection.

- **+** Hugging Face hosts the 84M Timer and 128M Sundial checkpoints.
- **+** Sundial supports variable lookback and forecast lengths.
- **+** UTSD is available in Hugging Face and NumPy formats.
- **−** Both Hugging Face examples enable remote model code execution.
- **−** The Timer quickstart references two undefined variables.
- **−** Fine-tuning or pretraining on custom data uses the separate OpenLTM repository.

<sub>no GPU · Needs PyTorch, Hugging Face Transformers · Models: thuml/timer-base-84m, thuml/sundial-base-128m · [Repo](https://github.com/thuml/large-time-series-model) · [📖 Docs ↗](https://cloud.tsinghua.edu.cn/f/c5fca76d6fa54f1d891a/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/large-time-series-model/)</sub>

<a name="paddlehelix"></a>
### #&#8288;202 [paddlehelix](https://github.com/paddlepaddle/paddlehelix) <sub>score [9](../README.md#-how-we-rank "Score 9/100. Adoption: niche (7) · Freshness: quiet (23) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.1k · custom license · Mar 2026</sub>

**Bio-computing models for drug discovery and protein structure prediction.**

PaddleHelix is a PaddlePaddle-based repository of machine learning code for drug discovery, vaccine design and precision medicine. It includes pretrained compound and protein models, molecular property and drug-target affinity prediction, molecular generation, LinearRNA, and the HelixFold family of AlphaFold-style structure predictors, up to HelixFold3.2. Tutorials, example apps and competition solutions are included.

- **+** Covers protein folding (HelixFold, HelixFold-Single, HelixFold3) plus molecular property and drug-target tasks
- **+** Ships Jupyter tutorials and per-application example directories
- **+** HelixFold-Single predicts structures from the primary sequence alone, without MSA
- **+** Several methods tied to published papers and OGB leaderboard results
- **−** CC BY-NC-SA 4.0 license: non-commercial use only
- **−** Built on PaddlePaddle, not PyTorch, which limits reuse with the common ecosystem
- **−** Last tagged release is 2023-08-01 despite later commits
- **−** Commercial or high-throughput HelixFold3 access goes through a paid API

<sub>Needs PaddlePaddle · Models: HelixFold, HelixFold-Single, HelixFold3, HelixDock, GEM · [Repo](https://github.com/paddlepaddle/paddlehelix) · [📖 Docs ↗](https://paddlehelix.readthedocs.io/en/dev/) · [🌐 Site ↗](https://paddlehelix.baidu.com/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/paddlehelix/)</sub>

<a name="z80ai"></a>
### #&#8288;203 [z80ai](https://github.com/harryr/z80ai) <sub>score [7](../README.md#-how-we-rank "Score 7/100. Adoption: niche (9) · Freshness: slowing (47) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Penalty: no license. Click for how we rank.") · ⭐ 1.1k · no license · Apr 2026</sub>

**Tiny character-level chat model that runs on a 4MHz Z80 in 40KB.**

Z80-μLM is a quantization-aware-trained micro language model that generates short replies character by character on a Z80 CPU with 64KB RAM. It ships as a ~40KB CP/M .COM binary or ZX Spectrum .TAP containing inference, 2-bit weights and a chat UI. Input is hashed into 128 trigram buckets, and inference uses 16-bit integer math only. Two examples are included: tinychat and a 20-questions game called guess.

- **+** Full inference, weights and chat UI fit in a ~40KB .COM file
- **+** Integer-only 16-bit math with 2-bit packed weights, no floating point
- **+** Builds for CP/M and ZX Spectrum 48K, runs in emulators
- **+** Trigram hashing tolerates typos and word-order changes in short inputs
- **−** Replies are one or two words; it does not generate novel sentences
- **−** Longer or order-dependent inputs blur together in the 128 hash buckets
- **−** Little multi-turn context tracking
- **−** Training and building from source require separate Python tooling documented in TRAINING.md

<sub>no GPU · Needs CP/M emulator (iz-cpm) or ZX Spectrum emulator (Fuse), Ollama or Claude API (optional, for generating training data) · Models: Custom 2-bit quantized MLP (trigram hash input, character output) · [Repo](https://github.com/harryr/z80ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/z80ai/)</sub>

<a name="videoworld"></a>
### #&#8288;204 [videoworld](https://github.com/bytedance-seed/videoworld) <sub>score [7](../README.md#-how-we-rank "Score 7/100. Adoption: niche (2) · Freshness: quiet (21) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 811 · Apache-2.0 · Feb 2026</sub>

**Research code for learning world models from unlabeled video.**

Research repository from ByteDance Seed holding code for two papers: VideoWorld (CVPR 2025) and VideoWorld 2 (CVPR 2026). Both train video generation models with a latent dynamics model to learn task knowledge, such as Go play and robot control on CALVIN, from video without reward signals. Each paper sits in its own subfolder with a separate conda environment (Python 3.10 and 3.11).

- **+** Two papers in one repo, each with its own subfolder and environment
- **+** README reports 5-dan Go level and CALVIN robot control results for VideoWorld
- **+** VideoWorld 2 separates action dynamics from appearance with a disentangled latent dynamics model
- **+** Apache-2.0 license
- **−** Research code; install and run steps are only in subfolder READMEs
- **−** Requires an NVIDIA GPU with CUDA; VRAM and RAM needs are not given
- **−** No Docker setup and no tagged releases
- **−** License line links only to the file in the VideoWorld subfolder

<sub>GPU required · Needs Anaconda or Miniconda, NVIDIA CUDA · [Repo](https://github.com/bytedance-seed/videoworld) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/videoworld/)</sub>

<a name="spacy-models"></a>
### #&#8288;205 [spacy-models](https://github.com/explosion/spacy-models) <sub>score [6](../README.md#-how-we-rank "Score 6/100. Adoption: known (32) · Freshness: quiet (21) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Penalty: no license. Click for how we rank.") · ⭐ 1.9k · no license · Mar 2026</sub>

**Pretrained spaCy NLP pipelines, published as pip packages in GitHub releases.**

Release repository for the pretrained statistical pipelines used by the spaCy NLP library, such as en_core_web_sm. Models are attached to GitHub releases as .whl and .tar.gz files and install with `python -m spacy download [model]` or pip. Pipelines cover tagging, parsing, lemmatization, named entity recognition and sentence segmentation. The md and lg sizes add word vectors.

- **+** Consistent naming: [lang]_[type]_[genre]_[size], e.g. en_core_web_md
- **+** Version number encodes spaCy compatibility; compatibility.json drives the download check
- **+** Installs through spacy download or pip from release wheels and tarballs
- **+** Size tiers: sm without vectors, md with 20k vectors, lg with ~500k entries
- **−** Model files live only as release assets, not in the repository
- **−** Only usable with spaCy; not a standalone model server
- **−** No repository license detected; v1.x models list CC BY-SA or CC BY-NC
- **−** Statistical models make errors; issues go to the spaCy tracker

<sub>Needs spaCy, Python, pip · Models: spaCy pipelines (.whl, .tar.gz) · [Repo](https://github.com/explosion/spacy-models) · [📖 Docs ↗](https://spacy.io/usage/models) · [🌐 Site ↗](https://spacy.io/models) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/spacy-models/)</sub>

<a name="pointllm"></a>
### #&#8288;206 [pointllm](https://github.com/sage-physicalai/pointllm) <sub>score [6](../README.md#-how-we-rank "Score 6/100. Adoption: niche (5) · Freshness: slowing (50) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Penalty: no license. Click for how we rank.") · ⭐ 1.1k · no license · May 2026</sub>

**Multimodal LLM that answers questions about colored 3D point clouds of objects.**

PointLLM (ECCV 2024) pairs a point cloud encoder with a Vicuna-based LLM so it can describe and classify colored 3D objects from 8192-point (xyz+rgb) inputs. The repo includes inference and chat scripts, a local Gradio demo, two-stage training scripts, and evaluation for 3D object captioning and classification on Objaverse and ModelNet40. Checkpoints for 7B and 13B models and the 660K/70K instruction datasets are hosted on Hugging Face.

- **+** Releases 7B and 13B checkpoints, plus 660K simple and 70K complex instruction pairs
- **+** Includes full two-stage training scripts and evaluation code, so paper results are reproducible
- **+** Evaluation covers GPT-4 scoring and traditional metrics, with caveats about BLEU and ROUGE
- **+** Local Gradio demo with 3D visualization ships in the repo
- **−** License link points to CC BY-NC-SA, which bars commercial use
- **−** Pinned to old stack: CUDA 11.7, PyTorch 2.0.1, Transformers 4.28 dev
- **−** Hosted online demo was closed in April 2025; only local running remains
- **−** Inputs limited to object-level colored point clouds; PointLLM-V2 model release is still unchecked

<sub>GPU required · Needs CUDA 11.7, PyTorch 2.0.1, Transformers 4.28.0.dev, flash-attn (training), OpenAI API key (GPT-based evaluation only) · Models: PointLLM-7B, PointLLM-13B, Vicuna-v1.1 backbone, Hugging Face checkpoints · [Repo](https://github.com/sage-physicalai/pointllm) · [🌐 Site ↗](https://runsenxu.com/projects/PointLLM) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/pointllm/)</sub>

<a name="worldmem"></a>
### #&#8288;207 [worldmem](https://github.com/xizaoqu/worldmem) <sub>score [6](../README.md#-how-we-rank "Score 6/100. Adoption: niche (1) · Freshness: quiet (20) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 406 · custom license · Feb 2026</sub>

**Minecraft world-simulation video diffusion model with long-term memory.**

Research code for WorldMem (NeurIPS), a diffusion-based world simulator that generates Minecraft video and keeps scenes consistent over long horizons by drawing on a memory of past frames. Built on Open-Oasis and Diffusion Forcing, it ships training scripts, inference, evaluation (PSNR, LPIPS, FID), a Hugging Face dataset and a MineDojo data generator.

- **+** Full pipeline released: weights, three-stage training scripts, dataset, evaluation and data generator
- **+** Reproducible evaluation: PSNR 24.01, LPIPS 0.1667, FID 15.13 over 5000 frames
- **+** Hugging Face Space demo and project page available
- **+** Starts from Open-Oasis pretrained VAE and DiT weights
- **−** Trained and evaluated on Minecraft only; other domains are not covered
- **−** Training converges after about 500K steps on 4 H100 GPUs
- **−** License is NOASSERTION, so reuse terms are unclear
- **−** No Docker image or release; setup is manual conda plus ffmpeg

<sub>GPU required · Needs conda, Python 3.10, ffmpeg 4.3.2, Weights & Biases (optional), MineDojo (data generation) · Models: Open-Oasis DiT, Diffusion Forcing, Minecraft video diffusion · [Repo](https://github.com/xizaoqu/worldmem) · [▶️ Demo ↗](https://huggingface.co/spaces/yslan/worldmem) · [🌐 Site ↗](https://xizaoqu.github.io/worldmem/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/worldmem/)</sub>

<a name="cluecorpus2020"></a>
### #&#8288;208 [cluecorpus2020](https://github.com/cluebenchmark/cluecorpus2020) <sub>score [5](../README.md#-how-we-rank "Score 5/100. Adoption: niche (3) · Freshness: quiet (14) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.0k · MIT · Feb 2026</sub>

**Cleaned 100GB Chinese pretraining corpus from Common Crawl, with a small vocabulary.**

CLUECorpus2020 is a Chinese pretraining dataset made by cleaning the Chinese portion of Common Crawl into about 100GB of text. It also publishes an 8,021-token simplified-Chinese vocabulary, compared against Google's 21,128-token BERT vocabulary. The README reports BERT-base results on AFQMC, TNEWS', IFLYTEK' and CMNLI, and distributes the 14GB CLUECorpusSmall subset through Baidu Pan links.

- **+** Large Chinese corpus: about 100GB cleaned Common Crawl text, plus a 14GB small subset
- **+** Vocabulary of 8,021 tokens versus Google's 21,128, aimed at simplified Chinese
- **+** Small corpus is in pretraining format: one sentence per line, blank line between documents
- **+** Technical report (arXiv 2003.01355) and BERT-base benchmark tables included
- **−** Full corpus requires an emailed application and a promise not to share with third parties
- **−** Small corpus downloads sit on Baidu Pan with passwords, awkward outside China
- **−** No code or runnable pipeline in the repo, only documentation and data links
- **−** Vocabulary drops traditional Chinese, Japanese, Korean and emoji tokens

<sub>Needs Baidu Pan (small corpus download) · Models: BERT · [Repo](https://github.com/cluebenchmark/cluecorpus2020) · [📖 Docs ↗](https://arxiv.org/pdf/2003.01355) · [🌐 Site ↗](https://www.superclueai.com/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/cluecorpus2020/)</sub>

<a name="audio-flamingo"></a>
### #&#8288;209 [audio-flamingo](https://github.com/nvidia/audio-flamingo) <sub>score [0](../README.md#-how-we-rank "Score 0/100. Adoption: niche (11) · Freshness: quiet (0) · Maintenance: weak (11) · Agent-ready: none (0) (each out of 100, weighted). Penalty: no license. Click for how we rank.") · ⭐ 1.2k · no license · Dec 2025</sub>

**NVIDIA audio-language models for understanding sound, music and speech.**

Research code and checkpoints for the Audio Flamingo series: Audio Flamingo 1 (1.3B), 2 (0.5B to 3B), 3 (7B, LLaVA-style with an AF-Whisper encoder) and Music Flamingo. The models do captioning, classification and question answering over sound, music and speech, with up to 10 minutes of audio input in AF3. Each model has its own branch with training and inference code, plus Hugging Face checkpoints, datasets and Gradio demos.

- **+** Covers sound, music and speech understanding in one model family (AF3)
- **+** Training and inference code per branch, with released datasets like AudioSkills and AF-Chat
- **+** AF2 ships in 0.5B, 1.5B and 3B sizes for lighter hardware
- **+** Hosted Gradio demos on Hugging Face for AF2, AF3 and Music Flamingo
- **−** Checkpoints are non-commercial only under the NVIDIA OneWay Noncommercial License
- **−** Code is split across branches; the main README has no runnable instructions
- **−** Built on Qwen-2.5 and OPT-IML, so their license terms also apply
- **−** Research release with no packaged server, API or Docker setup

<sub>Needs Hugging Face checkpoints · Models: Audio Flamingo 1.3B, Audio Flamingo 2 0.5B/1.5B/3B, Audio Flamingo 3 7B, Music Flamingo 7B · [Repo](https://github.com/nvidia/audio-flamingo) · [▶️ Demo ↗](https://huggingface.co/spaces/nvidia/audio_flamingo_3) · [🌐 Site ↗](https://research.nvidia.com/labs/adlr/AF3/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/audio-flamingo/)</sub>

<sub>Written from each project README and checked facts; see [how this works](../README.md#-how-this-works). Wrong? [Tell us](https://github.com/archestack/best-of-ai/issues/new/choose).</sub>
