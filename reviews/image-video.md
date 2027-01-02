# 🎨 Image and video reviews · Best of Open-Source AI

Generation UIs and pipelines for images and video, usually around diffusion models. Back to the [leaderboard](../README.md#-image-and-video).

<sub>🌐 Also on the web: [Image and video on archestack.com](https://archestack.com/best-of-ai/image-video/), each project on its own page.</sub>

<a name="frigate"></a>
### 🥇 [frigate](https://github.com/blakeblackshear/frigate) <sub>score [94](../README.md#-how-we-rank "Score 94/100. Adoption: widely used (96) · Freshness: active (100) · Maintenance: healthy (93) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 39k · MIT · Jan 2027</sub>

**Local NVR with realtime object detection for IP cameras.**

Frigate is a network video recorder that runs object detection locally on IP camera streams using OpenCV and TensorFlow. It uses low-overhead motion detection to decide where to run detection, records video with retention based on detected objects, and re-streams over RTSP. It integrates with Home Assistant through a custom component and publishes events over MQTT.

- **+** Runs detection only where motion is found, which limits CPU use
- **+** Retention rules based on detected objects, plus 24/7 recording
- **+** RTSP re-streaming, plus WebRTC and MSE for low-latency live view
- **+** MQTT and a Home Assistant custom component for integration
- **−** README strongly recommends a GPU or AI accelerator for detection
- **−** Tightly oriented to Home Assistant; other setups rely on MQTT
- **−** Frigate name and logo are trademarks excluded from the MIT license

<sub>GPU optional · Docker + Compose · Needs MQTT, Home Assistant (optional), IP cameras (RTSP) · Models: TensorFlow · [Repo](https://github.com/blakeblackshear/frigate) · [📖 Docs ↗](https://docs.frigate.video) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/frigate/)</sub>

<a name="autoclip"></a>
### 🥈 [autoclip](https://github.com/zhouxiaoka/autoclip) <sub>score [94](../README.md#-how-we-rank "Score 94/100. Adoption: widely used (92) · Freshness: active (100) · Maintenance: healthy (98) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 26k · MIT · Jan 2027</sub>

**Turns a video link into short clips with covers and captions.**

AutoClip takes a video URL or local file, transcribes it (author subtitles, local Whisper/SenseVoice, or cloud ASR), and has an LLM pick up to 10 clips per target platform. It renders them locally with FFmpeg, following the speaker in portrait layouts, and adds covers, titles and publish copy. It ships as a desktop app, a Docker web service, and a CLI/MCP server.

- **+** Editing and rendering run locally; cloud is used only for chosen analysis, transcription or image steps
- **+** Same pipeline from desktop, CLI and MCP server, so agents can drive it
- **+** Works with Ollama and LM Studio for local analysis, plus OpenAI-compatible APIs
- **+** README gives measured runs: 1h43m source to 10 clips in 7.5 minutes on Apple Silicon
- **−** Desktop installers only for macOS Apple Silicon and Windows x64; Intel Mac and Linux need Docker or CLI
- **−** Tuned for interviews, podcasts and talking-head video; screen recordings need vision models and manual checks
- **−** Branded end card is on by default and must be turned off in settings
- **−** Cloud analysis and transcription are billed by the provider and need your own API keys

<sub>GPU optional · Docker + Compose · Needs FFmpeg, Python 3.10+, Docker Compose v2, Ollama or LM Studio (optional), Cloud LLM API key (optional) · Models: OpenAI-compatible APIs, Ollama, LM Studio, Whisper, SenseVoice · port 3000 · [Repo](https://github.com/zhouxiaoka/autoclip) · [📖 Docs ↗](https://github.com/zhouxiaoka/autoclip/blob/main/docs/USER_INSTALLATION_GUIDE.md) · [🌐 Site ↗](https://zhouxiaoka.github.io/autoclip_intro/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/autoclip/)</sub>

<a name="kohya-ss"></a>
### 🥉 [Kohya's GUI](https://github.com/bmaltais/kohya_ss) <sub>score [93](../README.md#-how-we-rank "Score 93/100. Adoption: widely used (81) · Freshness: active (100) · Maintenance: healthy (100) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 13k · Apache-2.0 · Jan 2027</sub>

**Gradio GUI and CLI for Kohya diffusion training scripts.**

Wraps kohya-ss/sd-scripts in a Gradio UI that builds the training command for LoRA, LoHa, LoKr, DreamBooth, full fine-tuning, Textual Inversion and LECO concept erasure. Base models include SD 1.5/2.x, SDXL, SD3, Flux.1, Lumina Image 2.0, Anima and HunyuanImage-2.1. Installs with uv or pip, runs headless over SSH on a port such as 7860, ships Docker, Runpod and Colab paths, and suits people training their own LoRAs.

- **+** Covers LoRA, LoHa, LoKr, DreamBooth, fine-tune, Textual Inversion and LECO
- **+** GUI shell runs offline after install; no CDN assets or analytics by default
- **+** config.toml presets default paths and Gradio allowed_paths
- **+** Sample image generation during training with per-prompt seed, size and CFG flags
- **−** Needs a GPU-equipped machine; README gives no VRAM figures per model
- **−** Without --headless, OS file dialogs on the server can block training over SSH
- **−** macOS support is community-maintained and may vary
- **−** Last commit July 2026; sd-scripts submodule pinned to v0.11.1

<sub>GPU required · Docker + Compose · Needs uv or pip, Python 3.10 with tkinter · Models: SD 1.5/2.x, SDXL, SD3, Flux.1, Lumina Image 2.0 · port 7860 · [Repo](https://github.com/bmaltais/kohya_ss) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/kohya-ss/)</sub>

<a name="moneyprinterturbo"></a>
### #&#8288;4 [MoneyPrinterTurbo](https://github.com/harry0703/moneyprinterturbo) <sub>score [90](../README.md#-how-we-rank "Score 90/100. Adoption: widely used (99) · Freshness: active (100) · Maintenance: healthy (92) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 152k · MIT · Jan 2027</sub>

**Generates short videos from a topic, with script, footage, voiceover and subtitles.**

MoneyPrinterTurbo takes a topic or keywords and produces a finished short video. It writes the script with a configurable LLM, pulls footage from Pexels, Pixabay or Coverr (or generates clips through video APIs), then adds TTS voiceover, subtitles and background music. Output is 9:16, 16:9 or 1:1, driven from a WebUI, API, CLI or AI agent.

- **+** Covers the full pipeline: script, footage, voiceover, subtitles, music and render
- **+** Many LLM providers, including OpenAI, Claude, Gemini, DeepSeek and local Ollama
- **+** Edge TTS voiceover needs no API key; GPU is not required
- **+** WebUI, API and CLI, plus batch generation of multiple videos
- **−** Stock footage sources and AI video generators need their own API keys
- **−** Main README is Chinese-first and carries many sponsor promotions
- **−** Footage is matched by keyword, so clips may not fit the script closely
- **−** Local faster-whisper transcription is slow without a GPU

<sub>RAM ≥ 4 GB · GPU optional · Docker + Compose · Needs Python 3.11+, LLM API or Ollama, Pexels/Pixabay/Coverr API key, Edge TTS or other TTS service · Models: OpenAI, Anthropic Claude, Google Gemini, DeepSeek, Kimi · [Repo](https://github.com/harry0703/moneyprinterturbo) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/moneyprinterturbo/)</sub>

<a name="toonflow-app"></a>
### #&#8288;5 [toonflow-app](https://github.com/hbai-ltd/toonflow-app) <sub>score [90](../README.md#-how-we-rank "Score 90/100. Adoption: widely used (92) · Freshness: active (100) · Maintenance: healthy (99) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 26k · MIT · Dec 2026</sub>

**AI short-drama and comic video studio with infinite canvas and 3D previs.**

Toonflow is a TypeScript and Vue 3 app for producing AI short dramas and comic videos. It combines an infinite canvas for scripts, characters, scenes and clips with 3D blockout previsualization, then generates video per shot from referenced assets. It runs as a desktop client, Android app, or Docker deployment, and connects to online providers, third-party APIs, local models and ComfyUI.

- **+** 3D blockout previsualization from a pasted script, with auto shot splitting and blocking
- **+** Infinite canvas links scripts, characters, scenes and clips for reuse across shots
- **+** Accepts online providers, third-party APIs, local models and ComfyUI
- **+** Installers for Windows, macOS, Linux and Android, plus Docker Compose with FFmpeg bundled
- **−** README is primarily Chinese; tutorials and developer docs are hosted on Feishu
- **−** Video generation relies on external model APIs, which may be paid
- **−** macOS install may need quarantine removal commands

<sub>GPU optional · Docker + Compose · Needs Docker, Bun 1.4.3, FFmpeg, ComfyUI (optional) · Models: Seedance, Seedream, MiniMax, Wan, third-party APIs · [Repo](https://github.com/hbai-ltd/toonflow-app) · [📖 Docs ↗](https://qcn7xdsqgc4z.feishu.cn/docx/RXFqdgR2Xo0dXZxGfd0cZCGgnwf) · [🌐 Site ↗](https://api.toonflow.net/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/toonflow-app/)</sub>

<a name="arcreel"></a>
### #&#8288;6 [arcreel](https://github.com/arcreel/arcreel) <sub>score [90](../README.md#-how-we-rank "Score 90/100. Adoption: popular (72) · Freshness: active (100) · Maintenance: healthy (99) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 7.9k · AGPL-3.0 · Jan 2027</sub>

**Self-hosted workbench that turns novels or scripts into short videos.**

ArcReel runs a pipeline from novel, finished script or product material through content analysis, character/scene/prop assets, storyboards, video clips and narration to a final cut. Generation uses text, image, video and TTS providers configured in Settings, with cost tracking before and after each run. Output can be composed directly or exported as a Jianying draft for further editing.

- **+** Reuses asset reference images across storyboards to keep characters consistent
- **+** Stages can be confirmed, single assets regenerated, and versions rolled back
- **+** Shows estimated and actual cost per generation
- **+** Exports Jianying drafts; supports SQLite or PostgreSQL
- **−** Generation depends on external provider APIs that you configure and pay for
- **−** Jianying export targets the mainland China version; CapCut compatibility not verified
- **−** AGPL-3.0; white-label or non-AGPL commercial use needs a separate agreement
- **−** Default Compose publishes port 1241 on all interfaces; add auth and HTTPS for remote use

<sub>no GPU · Docker + Compose · Needs Docker, Docker Compose, text/image/video/TTS provider APIs, SQLite or PostgreSQL · Models: text LLM providers, image generation providers, video generation providers, TTS providers · port 1241 · [Repo](https://github.com/arcreel/arcreel) · [📖 Docs ↗](https://docs.arc-reel.com/guide/getting-started) · [🌐 Site ↗](https://docs.arc-reel.com/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/arcreel/)</sub>

<a name="invokeai"></a>
### #&#8288;7 [InvokeAI](https://github.com/invoke-ai/invokeai) <sub>score [89](../README.md#-how-we-rank "Score 89/100. Adoption: widely used (93) · Freshness: active (100) · Maintenance: healthy (93) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 30k · Apache-2.0 · Jan 2027</sub>

**Web UI for diffusion image generation with inpainting canvas and node workflows.**

Invoke runs a local web server with a React UI for generating and editing images with diffusion models. It includes a Unified Canvas for in/out-painting, a node-based workflow editor, a gallery with prompt metadata recall, and a model manager. It loads ckpt, diffusers and some GGUF models, covering SD 1.5, SDXL, SD 3.5, Flux.1/Flux.2, Qwen Image and Z-Image.

- **+** Unified Canvas with in/out-painting and brush tools for iterative editing
- **+** Node-based workflow editor for building and sharing generation pipelines
- **+** Broad model list: SD 1.5 through Flux.2, Qwen Image, Z-Image, SAM/SAM2 segmentation
- **+** Gallery stores prompt and settings metadata in images for recall
- **−** README gives no RAM, VRAM or GPU requirements
- **−** Nano Banana, GPT Image and Wan are API-only, not local
- **−** GGUF support is partial, described only as 'some gguf models'
- **−** README points to a separate Launcher app for install, with no manual or Docker steps

<sub>Docker + Compose · Needs Invoke Launcher · Models: SD 1.5, SD 2.0, SDXL, SD 3.5, CogView 4 · [Repo](https://github.com/invoke-ai/invokeai) · [📖 Docs ↗](https://invoke.ai/start-here/installation/) · [🌐 Site ↗](https://invoke.ai/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/invokeai/)</sub>

<a name="stable-diffusion-cpp"></a>
### #&#8288;8 [stable-diffusion.cpp](https://github.com/leejet/stable-diffusion.cpp) <sub>score [88](../README.md#-how-we-rank "Score 88/100. Adoption: popular (74) · Freshness: active (100) · Maintenance: healthy (94) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 8.6k · MIT · Jan 2027</sub>

**Diffusion image and video model inference in plain C/C++ on ggml.**

stable-diffusion.cpp runs diffusion models (SD1.x/2.x, SDXL, SD3, FLUX, Qwen Image, Z-Image, Wan and LTX video, and many others) in C/C++ on ggml, the same base as llama.cpp. It ships a CLI (sd-cli) and an HTTP server (sd-server) with an embedded web UI on port 1234. Backends include CPU, CUDA, Vulkan, Metal, OpenCL and SYCL, and weights load from ckpt, safetensors or GGUF.

- **+** Wide model coverage: SD, SDXL, FLUX, Qwen Image, Wan, LTX, HunyuanVideo, plus editing and upscaling
- **+** Runs on CPU, CUDA, Vulkan, Metal, OpenCL and SYCL across Linux, macOS, Windows and Android
- **+** Reads ckpt, safetensors and GGUF, and converts weights to GGUF or safetensors
- **+** Built-in web UI and CLI, no external dependencies; pre-built binaries on the releases page
- **−** README warns API and command-line options may change frequently
- **−** Web UI is a generator front-end, not a node-graph tool like ComfyUI
- **−** ControlNet support is listed for SD 1.5 only
- **−** Each model needs separate weight and component downloads, set up per model guide

<sub>GPU optional · Docker · Models: SD1.x/2.x, SDXL, SD3/3.5, FLUX.1/2/3, Qwen Image · port 1234 · [Repo](https://github.com/leejet/stable-diffusion.cpp) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/stable-diffusion-cpp/)</sub>

<a name="civitai"></a>
### #&#8288;9 [civitai](https://github.com/civitai/civitai) <sub>score [88](../README.md#-how-we-rank "Score 88/100. Adoption: popular (70) · Freshness: active (100) · Maintenance: healthy (96) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 7.3k · Apache-2.0 · Jan 2027</sub>

**Source of the Civitai site for sharing Stable Diffusion models.**

Next.js, tRPC and Prisma/Postgres application behind civitai.com, where users upload and browse Stable Diffusion models (textual inversions, hypernetworks, VAEs and similar), and comment on them. The repo is a web platform for hosting and discussing models, not a generation tool. Local development runs Postgres, Redis, MinIO, Meilisearch, ClickHouse and a mail catcher via Docker Compose.

- **+** Full production site source under Apache-2.0, including Prisma schema and migrations
- **+** Compose file starts all local dependencies; seed script populates an empty database
- **+** Nix flake option bootstraps the toolchain and dev server in one command
- **−** Generation, training, chat, notifications and Buzz do not work locally
- **−** Signals and buzz containers come from private ghcr.io images, internal members only
- **−** Requires exact Node 24 and pnpm; wrong Node version only warns, then fails oddly
- **−** Manual setup: MinIO access keys and env edits, plus slow destructive migrate and reseed steps

<sub>no GPU · Docker + Compose · Needs Docker Compose v2, Node.js 24, pnpm, PostgreSQL, Redis, MinIO, Meilisearch, ClickHouse, Mailpit · Models: Stable Diffusion checkpoints, textual inversions, hypernetworks, VAEs · port 3000 · [Repo](https://github.com/civitai/civitai) · [▶️ Demo ↗](https://civitai.com/) · [🌐 Site ↗](https://civitai.com/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/civitai/)</sub>

<a name="comfyui"></a>
### #&#8288;10 [ComfyUI](https://github.com/comfy-org/comfyui) <sub>score [85](../README.md#-how-we-rank "Score 85/100. Adoption: widely used (100) · Freshness: active (100) · Maintenance: fair (74) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 154k · GPL-3.0 · Jan 2027</sub>

**Node-graph engine for generating images, video, audio and 3D.**

ComfyUI runs diffusion and other generative models through a visual node graph, covering image, video, audio, 3D and text workflows. It supports many model families (SD 1.5, SDXL, Flux, Wan, LTX-Video, Hunyuan3D, ACE-Step) with VRAM management, offloading and quantized weights. Workflows save as JSON, can be recovered from generated media, and can be called through a local API.

- **+** Native support for a wide model list across image, video, audio and 3D
- **+** README claims 4GB VRAM + 8GB RAM can run large models via weight streaming
- **+** Dragging generated media onto the canvas restores the full workflow, seeds included
- **+** Runs offline; --offline disables the optional paid API nodes
- **−** Node graph has a learning curve compared with prompt-box UIs
- **−** Much extra functionality relies on third-party custom nodes via ComfyUI-Manager
- **−** Manual installs need a matching PyTorch build (cu130 or above on recent Nvidia)
- **−** Some partner/API nodes for closed models are paid

<sub>RAM ≥ 8 GB · GPU optional · Needs PyTorch, Python 3.12-3.14 · Models: Stable Diffusion 1.5, SDXL, SD3.5, Flux, Qwen Image · [Repo](https://github.com/comfy-org/comfyui) · [📖 Docs ↗](https://docs.comfy.org) · [🌐 Site ↗](https://www.comfy.org/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/comfyui/)</sub>

<a name="openmotion"></a>
### #&#8288;11 [openmotion](https://github.com/nexu-io/openmotion) <sub>score [85](../README.md#-how-we-rank "Score 85/100. Adoption: widely used (90) · Freshness: active (100) · Maintenance: fair (71) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 22k · Apache-2.0 · Dec 2026</sub>

**Agent-driven studio that recreates reference videos as editable HTML projects.**

OpenMotion is a local video studio where a coding agent breaks down a reference video or social link, rebuilds its shots and transitions as HTML, and generates missing assets. Timing is edited on a Studio timeline and the project renders to MP4. It also defines Motion.md, a Markdown format for shot order, timing and transitions.

- **+** Works with 22 local agents including Claude Code, Codex and OpenCode, using your own keys
- **+** Same project is edited on a Studio timeline and rendered to MP4
- **+** Imports HyperFrames project ZIPs and ships a template library of reference remakes
- **+** Motion.md makes shot order and timing shareable as plain Markdown
- **−** Needs a separate local agent and API keys; no built-in model
- **−** Source install asks for Node.js 26.11.1 while the badge says 22.18+
- **−** No Docker or compose setup, and no tagged release
- **−** Published npm app can lag behind the repository checkout

<sub>Docker + Compose · Needs Node.js 26.11.1, npm, Git, a local coding agent (Claude Code, Codex, etc.), provider API keys · Models: GPT Image 2.6, Seedance 2.5, Suno, Eleven v4 · [Repo](https://github.com/nexu-io/openmotion) · [📖 Docs ↗](https://github.com/nexu-io/openmotion/blob/main/install.md) · [🌐 Site ↗](https://open-design.ai/motion/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/openmotion/)</sub>

<a name="infinite-canvas"></a>
### #&#8288;12 [infinite-canvas](https://github.com/basketikun/infinite-canvas) <sub>score [85](../README.md#-how-we-rank "Score 85/100. Adoption: popular (80) · Freshness: active (100) · Maintenance: healthy (95) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 12k · MIT · Dec 2026</sub>

**Node-based infinite canvas for AI image and video generation and editing.**

Image-focused workbench that combines a multi-canvas node editor with text-to-image, reference-image editing, video and audio generation through user-configured OpenAI-compatible endpoints. It ships as an npx CLI local edition with MCP tools for Codex and Claude Code, a static web edition, and an Electron desktop build. It also includes a prompt library, a plugin marketplace and a canvas chat assistant.

- **+** Runs with one npx command on Node 22+; data stays in ~/.infinite-canvas/workspace
- **+** CLI edition exposes canvas operations to external agents over MCP
- **+** Custom image/video call scripts adapt to non-OpenAI relay APIs
- **+** Plugin system with marketplace, plus a minimal plugin template
- **−** CLI local edition has no login; README says not to expose it to others
- **−** Project is in development; local storage formats may change without migration
- **−** No models bundled; needs an external image/video API and key
- **−** No prebuilt desktop installers; the desktop app must be built from source

<sub>no GPU · Docker + Compose · Needs Node.js 22+, OpenAI-compatible image/video API endpoint and key · Models: OpenAI-compatible APIs, custom image/video API scripts · port 17371 · [Repo](https://github.com/basketikun/infinite-canvas) · [📖 Docs ↗](https://github.com/basketikun/infinite-canvas/blob/main/docs/content/docs/overview/quick-start.mdx) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/infinite-canvas/)</sub>

<a name="krita-ai-diffusion"></a>
### #&#8288;13 [krita-ai-diffusion](https://github.com/acly/krita-ai-diffusion) <sub>score [85](../README.md#-how-we-rank "Score 85/100. Adoption: popular (79) · Freshness: active (100) · Maintenance: healthy (94) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 11k · GPL-3.0 · Dec 2026</sub>

**Krita plugin for inpainting, live painting and upscaling with diffusion models.**

A Krita plugin that adds generative image tools to the painting canvas: selection-based inpainting and expand, live painting, upscaling, and text-instruction edit models. It uses ComfyUI as the backend, either installed automatically from the plugin, pointed at an existing local or remote server, or via cloud generation. Supports Flux 2, Z-Image, Stable Diffusion 1.5, SDXL and Illustrious, with ControlNet, IP-Adapter and per-region prompts.

- **+** Works on Krita selections and layers, with per-region prompts defined by layers
- **+** ControlNet and IP-Adapter support: scribble, line art, depth, pose, style and face reference
- **+** Can install a local ComfyUI server or connect to an existing or remote one
- **+** Custom presets for checkpoints, LoRA and samplers; runs on NVIDIA, AMD, Intel and Apple Silicon
- **−** Requires Krita 5.2.0 or newer; unusable outside Krita
- **−** CPU generation is supported but described as very slow
- **−** Object selection and segmentation need a separate plugin (krita-ai-tools)
- **−** Custom ComfyUI setups need specific extensions and models installed manually

<sub>GPU optional · Needs Krita 5.2.0+, ComfyUI · Models: Flux 2, Z-Image, Stable Diffusion 1.5, SDXL, Illustrious · [Repo](https://github.com/acly/krita-ai-diffusion) · [▶️ Demo ↗](https://youtu.be/Ly6USRwTHe0) · [📖 Docs ↗](https://docs.interstice.cloud) · [🌐 Site ↗](https://www.interstice.cloud) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/krita-ai-diffusion/)</sub>

<a name="mochidiffusion"></a>
### #&#8288;14 [mochidiffusion](https://github.com/mochidiffusion/mochidiffusion) <sub>score [85](../README.md#-how-we-rank "Score 85/100. Adoption: popular (73) · Freshness: active (100) · Maintenance: healthy (100) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 8.0k · GPL-3.0 · Nov 2026</sub>

**Native macOS app for generating images offline with Stable Diffusion and FLUX.2 Klein.**

Mochi Diffusion is a SwiftUI macOS app that generates images locally using Apple's Core ML Stable Diffusion, with optional ControlNet and image-to-image, and the Iris pipeline for FLUX.2 Klein models on Metal. Output is saved as PNG with generation settings embedded, and a built-in gallery handles import, save and sync. It collects no telemetry and sends nothing to the cloud.

- **+** Runs fully offline; README states no data or telemetry is collected
- **+** Uses Neural Engine via Core ML for low memory use on Apple Silicon
- **+** Supports FLUX.2 Klein 4B and 9B without model conversion, with up to 4 input images
- **+** PNG output embeds settings readable by AUTOMATIC1111-compatible tools and Civitai
- **−** macOS only: requires Apple Silicon and macOS 15.6 or later
- **−** Core ML Stable Diffusion models have a fixed image size set at conversion
- **−** Models must be downloaded or converted and placed manually in a model folder
- **−** First use of a model can take up to 2 minutes to compile for the Neural Engine

<sub>GPU required · Needs Apple Core ML Stable Diffusion, iris.c, Xcode 26.0 or later (to build) · Models: Core ML Stable Diffusion (split_einsum, original), ControlNet (Core ML), FLUX.2 Klein 4B, FLUX.2 Klein 9B · [Repo](https://github.com/mochidiffusion/mochidiffusion) · [📖 Docs ↗](https://github.com/MochiDiffusion/MochiDiffusion/wiki/How-to-convert-Stable-Diffusion-models-to-Core-ML) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/mochidiffusion/)</sub>

<a name="banana-slides"></a>
### #&#8288;15 [banana-slides](https://github.com/anionex/banana-slides) <sub>score [84](../README.md#-how-we-rank "Score 84/100. Adoption: widely used (86) · Freshness: active (88) · Maintenance: healthy (95) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 16k · AGPL-3.0 · Dec 2026</sub>

**AI slide generator that renders pages with image models and exports PPTX.**

Banana Slides turns a topic, outline, or uploaded documents (PDF, Docx, MD, Txt) into a slide deck, with each page rendered by an image generation model such as nano banana pro or gpt-image-2. Pages can be revised in natural language or by box-selecting a region. It exports PPTX, PDF, a beta editable PPTX, and narrated MP4 videos. It is a TypeScript web app with Docker Compose and desktop builds.

- **+** Natural-language and box-select edits on individual slides after generation
- **+** Exports PPTX, PDF, editable PPTX, and MP4 narrated video with subtitles
- **+** Parses PDF/Docx/MD/Txt uploads and adds extracted images to a project asset library
- **+** Per-page template mode, plus a CLI and agent skills
- **−** Editable PPTX export is labelled Beta and still being iterated
- **−** AGPL-3.0 license restricts use in closed-source network services
- **−** Web search and agent mode are listed as in progress
- **−** Latest version is a 0.9.0 release candidate; last tagged release is dated 2026-02-09

<sub>Docker + Compose · Needs Docker Compose, Image generation model API (e.g. Gemini, gpt-image-2), MinerU (editable PPTX) · Models: nano banana pro, gpt-image-2, OpenAI Codex via OAuth, LazyLLM providers (qwen, doubao, deepseek, glm, kimi, minimax, siliconflow), APIMart OpenAI-compatible · port 3011 · [Repo](https://github.com/anionex/banana-slides) · [▶️ Demo ↗](https://bananaslides.online/) · [📖 Docs ↗](https://docs.bananaslides.online/) · [🌐 Site ↗](https://bananaslides.online/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/banana-slides/)</sub>

<a name="openfilm"></a>
### #&#8288;16 [openfilm](https://github.com/openfilm/openfilm) <sub>score [84](../README.md#-how-we-rank "Score 84/100. Adoption: widely used (83) · Freshness: active (100) · Maintenance: healthy (96) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 13k · MIT · Jan 2027</sub>

**Video editor and CLI that lets coding agents write films as HTML pages.**

OpenFilm represents a film as a folder with a film.html, where each track is a section of clips (pages, video, images, audio). Each shot is a web page that draws any moment through a frame(t) function. A coding agent such as Claude Code or Codex writes the film, and Studio, a browser-based editor, lets you change it by hand. The CLI renders MP4, GIF, alpha video and timelines for Final Cut Pro, Premiere Pro and DaVinci Resolve.

- **+** Deterministic frame(t) contract; look renders frames twice in shuffled order and flags any that differ
- **+** Studio edits are saved to the film files, so the agent sees and keeps them
- **+** Exports MP4, GIF, stems, subtitles, transparent video and NLE timelines for Premiere, Resolve and FCP
- **+** Works with any coding agent via skills; no account needed to make and render films
- **−** Studio should be used in a Chromium browser so the preview matches the export
- **−** Generated voice, music, images and video need third-party service keys or an OpenFilm sign-in
- **−** Desktop app is only offered for macOS and Windows
- **−** Shots must be pure functions of t; Python, Blender or video-model output has to come in as media files

<sub>Needs Node 22.2+, ffmpeg, git, headless Chromium (about 100 MB, downloaded on first run) · Models: ElevenLabs, OpenAI, Google, OpenRouter, fal · [Repo](https://github.com/openfilm/openfilm) · [🌐 Site ↗](https://openfilm.dev) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/openfilm/)</sub>

<a name="jellyfish"></a>
### #&#8288;17 [jellyfish](https://github.com/forget-c/jellyfish) <sub>score [84](../README.md#-how-we-rank "Score 84/100. Adoption: popular (71) · Freshness: active (100) · Maintenance: healthy (100) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 7.9k · Apache-2.0 · Jan 2027</sub>

**Storyboard canvas for turning short-drama scripts into shots, frames and video.**

Jellyfish is a web workspace for short-drama production. It splits a chapter into scenes, keeps a shared library of actors, locations, props and costumes, and lets you wire shot descriptions and reference images into image models on a storyboard canvas. It also has a canvas assistant, image-to-video chat and a Canvas MCP interface. The backend is FastAPI and the frontend is React with Vite.

- **+** Script breakdown traces each scene back to its source passage in the chapter
- **+** Shared asset library reuses actors, locations, props and costumes across projects
- **+** Canvas can be read, edited and run from an external MCP client
- **+** Compose files provided; UI available in Chinese and English
- **−** Generates nothing until an image or video model is configured separately
- **−** Some docs, including the MCP connection guide, appear to be in Chinese
- **−** Targets short-drama workflows only, not a general image generation UI

<sub>Docker + Compose · Needs Docker Compose, image model, video model · port 7788 · [Repo](https://github.com/forget-c/jellyfish) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/jellyfish/)</sub>

<a name="open-generative-ai"></a>
### #&#8288;18 [open-generative-ai](https://github.com/anil-matcha/open-generative-ai) <sub>score [83](../README.md#-how-we-rank "Score 83/100. Adoption: widely used (96) · Freshness: active (100) · Maintenance: healthy (82) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 41k · MIT · Jan 2027</sub>

**Image, video and lip-sync studio app that calls hosted models through MuAPI.**

Generative media studio with separate Image, Video, Audio, Lip Sync and Cinema workspaces. Most generation goes through the MuAPI cloud service, with the README claiming 200+ models (the headline says 600+). The desktop app can also run local models: bundled stable-diffusion.cpp for SD 1.5, SDXL and Z-Image, or a user-installed Wan2GP for video.

- **+** Local inference in desktop app via bundled sd.cpp (Metal, CUDA, Vulkan, ROCm) with no API key
- **+** Wan2GP integration for local video, including a remote MCP server so Macs can offload to a GPU box
- **+** Accepts up to 14 reference images on compatible edit models
- **+** Installers for macOS, Windows and Linux (AppImage, deb) plus a hosted version
- **−** Cloud generation depends on MuAPI, a paid third-party service, not self-hosted models
- **−** Local inference is desktop-only; the web version always uses cloud APIs
- **−** Installers are unsigned: macOS needs xattr workaround, Windows shows SmartScreen warning
- **−** Model count is inconsistent in the README (600+ vs 200+), and README promotes a paid white-label plan

<sub>RAM ≥ 16 GB · GPU optional · Docker + Compose · Needs MuAPI API key (cloud models), Wan2GP (optional, local video; CUDA/ROCm GPU), Node.js (build from source) · Models: MuAPI hosted models (Flux, Kling, Veo, Sora, Wan 2.2), sd.cpp: SD 1.5, SDXL, Z-Image, Wan2GP: Wan 2.1/2.2, Hunyuan Video 1.5, LTX-2, Flux.1 Dev, Qwen Image · README: alternative to Manus · [Repo](https://github.com/anil-matcha/open-generative-ai) · [▶️ Demo ↗](https://muapi.ai/open-generative-ai?utm_source=github&utm_medium=readme&utm_campaign=open-generative-ai) · [🌐 Site ↗](https://muapi.ai?utm_source=github&utm_medium=readme&utm_campaign=open-generative-ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/open-generative-ai/)</sub>

<a name="forge-neo-remi"></a>
### #&#8288;19 [forge-neo-remi](https://github.com/beautifulrem/forge-neo-remi) <sub>score [83](../README.md#-how-we-rank "Score 83/100. Adoption: popular (66) · Freshness: active (100) · Maintenance: healthy (100) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 5.8k · AGPL-3.0 · Dec 2026</sub>

**React web UI for Forge Neo image generation with a persistent job queue.**

Downstream branch of Forge Neo that replaces the Gradio interface with a FastAPI server and a React app, keeping the generation engine, model folders and /sdapi/v1 API. Jobs run through an on-disk queue, so history and pending work survive restarts. It supports recent DiT families such as Anima, Qwen-Image, FLUX.2/3, Z-Image and Wan 2.2 14B, and adds a gallery, an img2img editor and a versioned extension API.

- **+** Queue is stored on disk; job history and pending work survive a restart
- **+** Covers many current DiT families plus GGUF, FP8, NVFP4 and SVDQuant formats
- **+** Keeps Forge Neo's /sdapi/v1 API and adds documented REST/WebSocket /api/v2
- **+** Gallery with boards, lineage, side-by-side comparison and a layered img2img editor
- **−** Third-party extensions that build a Gradio UI do not load until ported
- **−** Alpha release series (0.0.x); independent of official Forge Neo
- **−** Needs Python 3.13 and Node.js 22.18+ or 24.11+ to build the UI on first launch
- **−** Several supported weights are non-commercial (Bria Fibo CC BY-NC 4.0, FLUX.1 dev)

<sub>GPU required · Docker · Needs Git, Python 3.13, Node.js 22.18+ or 24.11+ · Models: Anima, Qwen-Image, FLUX.1/2/3, Z-Image, SD 1.x/SDXL/SD3.5 · port 7860 · [Repo](https://github.com/beautifulrem/forge-neo-remi) · [📖 Docs ↗](https://github.com/beautifulrem/forge-neo-remi/blob/stable/docs/remi-webui/usage.md) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/forge-neo-remi/)</sub>

<a name="vimax"></a>
### #&#8288;20 [vimax](https://github.com/hkuds/vimax) <sub>score [82](../README.md#-how-we-rank "Score 82/100. Adoption: widely used (84) · Freshness: active (100) · Maintenance: healthy (89) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 14k · MIT · Dec 2026</sub>

**Agent pipeline that turns ideas, scripts or novels into multi-shot videos.**

ViMax chains LLM, image and video generation APIs to turn a short idea, a screenplay or a novel into a multi-scene video. It handles scriptwriting, character references, storyboards, shot design and final assembly. It ships a TUI, a local Web UI with named projects and render previews, and direct Python entrypoints (Idea2Video, Script2Video, Novel2Video, AutoCameo).

- **+** Covers script, storyboard, shot design and assembly in one pipeline, not just clip generation
- **+** Separate entrypoints for idea, screenplay and novel input, plus reference-photo cameo
- **+** Generates 2 keyframe candidates and picks one with a vision chat model; configurable
- **+** Local Web UI and TUI with session resume; MIT licensed
- **−** Needs external LLM, image and video API keys; no local model path documented
- **−** API cost rises with image selection, which generates 2 candidates per keyframe by default
- **−** No Docker or compose files; setup is uv sync plus Node.js 18+ for the Web UI
- **−** README lists Linux and Windows only; hardware requirements and output length limits are unknown

<sub>no GPU · Needs uv, Python 3.12, Node.js 18+ (Web UI), LLM API key, image generation API key, video generation API key · Models: OpenAI-compatible chat APIs, OpenRouter, Google Gemini / Nano Banana, Google Veo, Seedance 2.0 Fast · port 4173 · [Repo](https://github.com/hkuds/vimax) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/vimax/)</sub>

<a name="remove-ai-watermarks"></a>
### #&#8288;21 [remove-ai-watermarks](https://github.com/wiltodelta/remove-ai-watermarks) <sub>score [82](../README.md#-how-we-rank "Score 82/100. Adoption: popular (69) · Freshness: active (100) · Maintenance: healthy (88) · Agent-ready: partly (55) (each out of 100, weighted). Click for how we rank.") · ⭐ 7.0k · Apache-2.0 · Jan 2027</sub>

**CLI that strips visible AI marks, metadata and invisible watermarks from images and video.**

Python CLI and library that finds and removes AI provenance marks from your own images, video and text. It covers visible labels (Gemini sparkle, Veo, Sora, Doubao, Kling and others), C2PA/EXIF/XMP metadata, and invisible pixel watermarks via diffusion regeneration. Visible and metadata paths run without a GPU; invisible image removal needs CUDA.

- **+** Visible and metadata removal run on CPU with OpenCV, MI-GAN or LaMa fill backends
- **+** Handles images, video (MP4, MOV, WebM, MKV) and text provenance from one CLI
- **+** Video path scans all frames for a stable mark and copies audio without re-encoding
- **+** Installable by feature extras, so metadata-only use pulls no torch
- **−** Invisible image removal is CUDA-only, with no CPU or MPS fallback
- **−** No local SynthID pixel detector; detection relies on signed provenance
- **−** qwen21-zimage profile is restricted to non-commercial use by the Qwen Research License
- **−** Some jurisdictions, including China, restrict removing AI labels; legal risk falls on the user

<sub>GPU optional · Needs ffmpeg, NVIDIA CUDA (invisible removal), PyTorch (diffusion extras) · Models: Qwen-Image-2512 Lightning, SDXL, Chroma1, Z-Image, MI-GAN · [Repo](https://github.com/wiltodelta/remove-ai-watermarks) · [📖 Docs ↗](https://github.com/wiltodelta/remove-ai-watermarks/blob/main/docs/cli.md) · [🌐 Site ↗](https://raiw.cc) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/remove-ai-watermarks/)</sub>

<a name="fastvideo"></a>
### #&#8288;22 [fastvideo](https://github.com/hao-ai-lab/fastvideo) <sub>score [81](../README.md#-how-we-rank "Score 81/100. Adoption: popular (61) · Freshness: active (100) · Maintenance: healthy (82) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.9k · Apache-2.0 · Jan 2027</sub>

**Post-training and inference framework for accelerated video diffusion models.**

FastVideo is a Python framework for fine-tuning, distilling and running open video diffusion transformers. It covers full and LoRA finetuning, DMD2 and sparse distillation with Video Sparse Attention (claimed >50x denoising speedup), and inference through a CLI and a VideoGenerator Python API with sequence parallelism. It also ships Dreamverse, a realtime video generation web app, and supports NVIDIA, Apple Silicon (MLX), and AMD ROCm.

- **+** Covers training and inference: LoRA, full finetune, DMD2, Self-Forcing, FSDP2, sequence parallelism
- **+** Runs on NVIDIA CUDA 12/13, DGX Spark, Apple Silicon via MLX, and AMD ROCm
- **+** Publishes distilled checkpoints (FastWan, FastH3) on Hugging Face with cookbook recipes
- **+** Installs with uv pip; includes Dreamverse realtime app with a live demo
- **−** Sparse-attention speedups depend on VSA kernels, which need a separate install step
- **−** Multi-GPU use on low-RAM hosts like Colab risks OOM; README advises num_gpus=1
- **−** Model and hardware support varies; readers must check the support matrix
- **−** No Docker or compose files detected for the core framework

<sub>GPU required · Docker · Needs PyTorch, uv, VSA attention kernels · Models: Wan2.1, FastWan, FastH3 (MiniMax-H3), Kandinsky 6, PAN 2 · [Repo](https://github.com/hao-ai-lab/fastvideo) · [▶️ Demo ↗](https://dreamverse.fastvideo.org/) · [📖 Docs ↗](https://haoailab.com/FastVideo/inference/inference_quick_start/) · [🌐 Site ↗](https://haoailab.com/FastVideo) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/fastvideo/)</sub>

<a name="claude-code-video-toolkit"></a>
### #&#8288;23 [claude-code-video-toolkit](https://github.com/digitalsamba/claude-code-video-toolkit) <sub>score [81](../README.md#-how-we-rank "Score 81/100. Adoption: known (45) · Freshness: active (100) · Maintenance: healthy (96) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.2k · MIT · Dec 2026</sub>

**Claude Code skills and templates that script, voice, score and render videos.**

A workspace of Claude Code skills, slash commands, Remotion and moviepy templates, and Python tools that take a video from prompt to rendered MP4. Voiceover, images, music, and video clips come from open models (Qwen3-TTS, FLUX.2, ACE-Step, LTX-2.3) deployed to your own Modal or RunPod account, with ElevenLabs as an alternative. Includes brand profiles, project state tracking across sessions, and a transitions library.

- **+** Covers the full pipeline: script, voiceover, music, image and video clips, Remotion render
- **+** Open models run on your own Modal or RunPod account; README quotes about $0.01 per voiceover
- **+** Hello-world example renders an MP4 locally with no API keys
- **+** Many finished example projects with source, plus brand profiles and project.json session tracking
- **−** Requires Claude Code; it is the driver, not a standalone tool
- **−** AI generation needs a cloud GPU account (Modal or RunPod) set up via /setup
- **−** Author states the main use case is narrow: sprint-review style explainer videos
- **−** Blender skill is experimental and needs a separate Blender install

<sub>GPU optional · Docker · Needs Claude Code, Node.js 22+, uv (Python 3.10+), Modal or RunPod, Cloudflare R2, ElevenLabs (optional), FFmpeg (optional) · Models: Qwen3-TTS, FLUX.2, ACE-Step, LTX-2.3, Qwen-Image · [Repo](https://github.com/digitalsamba/claude-code-video-toolkit) · [▶️ Demo ↗](https://www.youtube.com/watch?v=3HjPatdeal4) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/claude-code-video-toolkit/)</sub>

<a name="ltx-2"></a>
### #&#8288;24 [ltx-2](https://github.com/lightricks/ltx-2) <sub>score [80](../README.md#-how-we-rank "Score 80/100. Adoption: popular (78) · Freshness: active (100) · Maintenance: healthy (85) · Agent-ready: none (15) (each out of 100, weighted). Click for how we rank.") · ⭐ 11k · Apache-2.0 · Nov 2026</sub>

**Pipelines for generating video with synchronized audio from LTX-2.5 models.**

Reference code for running Lightricks' LTX-2.x diffusion-transformer models, which generate video with synchronized audio from text, images, audio or existing video. The repo ships CLI pipelines for distilled, guided two-stage, DFR high-quality, retake, IC-LoRA, HDR/EXR and dubbing workflows. Weights are downloaded separately from Hugging Face (about 66 GiB for the quick-start set) under their own community license.

- **+** Generates audio and video in one model, including speech described in the prompt
- **+** Many pipelines: distilled (8+4 steps), DFR, keyframes, audio-to-video, retake, dubbing, HDR
- **+** Memory options: fp8-cast quantization and CPU or disk offload
- **+** EXR input and output with BT.2020/HLG masters for grading workflows
- **−** Quick-start weights are about 66 GiB, and the Hugging Face repo is gated
- **−** Model weights use the LTX community license, not Apache-2.0
- **−** DFR mode needs more VRAM and runtime than the distilled pipeline
- **−** natten VAE backend is Linux and CUDA only; FlashAttention 3/4 need Hopper or Blackwell

<sub>GPU required · Needs uv, Hugging Face account and CLI, PyTorch · Models: LTX-2.5 22B (dev and distilled), LTX-2.3, safetensors, Gemma 4 12B text encoder · [Repo](https://github.com/lightricks/ltx-2) · [▶️ Demo ↗](https://console.ltx.video/playground) · [🌐 Site ↗](https://ltx.io) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/ltx-2/)</sub>

<a name="sana"></a>
### #&#8288;25 [sana](https://github.com/nvlabs/sana) <sub>score [79](../README.md#-how-we-rank "Score 79/100. Adoption: popular (77) · Freshness: active (100) · Maintenance: healthy (86) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 10k · Apache-2.0 · Dec 2026</sub>

**Efficient diffusion models and training code for high-resolution image and video.**

SANA is NVIDIA's research codebase for linear-attention diffusion models, covering text-to-image up to 4K, one/few-step SANA-Sprint, and video models (SANA-Video, SANA-Video 2.0, SANA-WM, SANA-Streaming). It includes training and inference pipelines, DDP/FSDP, LoRA, ControlNet, and RL post-training recipes. Weights are on Hugging Face, with diffusers, ComfyUI and SGLang integrations.

- **+** Full training and inference code, not only weights, including DDP/FSDP and RL post-training
- **+** Runs in diffusers, ComfyUI and SGLang (OpenAI-compatible serving)
- **+** 4-bit and 8-bit variants; README says SANA runs within 8GB VRAM
- **+** Public demos for image, ControlNet, Sprint and SANA-Video 2.0
- **−** Research repo with many sub-projects; no single UI or one-command install
- **−** Some newer pieces (Sol-Engine, H3) live on a separate branch
- **−** Large video and world models need high-end GPUs; exact VRAM is not stated
- **−** Docs are spread across project pages and a separate docs site

<sub>GPU required · Docker · Needs PyTorch, diffusers, Hugging Face weights · Models: SANA, SANA-1.5, SANA-Sprint, SANA-Video, SANA-Video 2.0 · [Repo](https://github.com/nvlabs/sana) · [📖 Docs ↗](https://nvlabs.github.io/Sana/docs/) · [🌐 Site ↗](https://nvlabs.github.io/Sana/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/sana/)</sub>

<a name="stabilitymatrix"></a>
### #&#8288;26 [stabilitymatrix](https://github.com/lykosai/stabilitymatrix) <sub>score [79](../README.md#-how-we-rank "Score 79/100. Adoption: popular (76) · Freshness: active (100) · Maintenance: healthy (89) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 9.2k · AGPL-3.0 · Dec 2026</sub>

**Desktop package manager and built-in inference UI for Stable Diffusion tools.**

Stability Matrix is a C# desktop app for Windows, Linux and Apple Silicon macOS that installs and updates Stable Diffusion front-ends such as ComfyUI, Forge, SD.Next, Fooocus, InvokeAI and trainers like Kohya's GUI. It bundles Git and Python, shares one model directory across packages, and includes its own tabbed Inference UI for image generation.

- **+** One-click install and update for many SD front-ends, including ComfyUI, Forge, SD.Next and InvokeAI
- **+** Embedded Git and Python, so neither needs a global install
- **+** Shared checkpoint directory across packages, with CivitAI and HuggingFace model browser
- **+** Portable data directory; downloads can pause and resume after closing the app
- **−** Binaries are under a separate EULA, while source is AGPL-3.0
- **−** Plugin and extension management covers only A1111, ComfyUI, SD Web UI-UX and SD.Next
- **−** No Docker or server deployment; desktop install only

<sub>Models: CivitAI, HuggingFace, Stable Diffusion checkpoints · [Repo](https://github.com/lykosai/stabilitymatrix) · [🌐 Site ↗](https://lykos.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/stabilitymatrix/)</sub>

<a name="dramaclaw"></a>
### #&#8288;27 [dramaclaw](https://github.com/dramaclaw/dramaclaw) <sub>score [79](../README.md#-how-we-rank "Score 79/100. Adoption: popular (63) · Freshness: active (100) · Maintenance: healthy (85) · Agent-ready: minimal (45) (each out of 100, weighted). Click for how we rank.") · ⭐ 5.3k · custom license · Dec 2026</sub>

**Node-canvas and pipeline for producing AI short dramas from script to final cut.**

DramaClaw is a source-available production line for AI short drama. It pairs a node-based canvas (XiaHua) with a series pipeline (XiaJi) that takes a manuscript or screenplay through episode planning, scripts, storyboards, voice-over and video export. A built-in agent, Xia Director, plans and runs canvas workflows. Inference goes through an OpenAI-compatible gateway, not local models.

- **+** Covers the whole chain: ingest, episode planning, storyboards, voice-over, subtitles and video export
- **+** Canvas with 18 node types plus an agent that builds and runs graphs after confirmation
- **+** Light local footprint: 2 vCPU / 4 GB recommended, GPU only for the optional world extra
- **+** Agent Kit exposes workflows to Codex, Claude Code, OpenClaw and other MCP clients
- **−** Elastic License 2.0 with a Powered by DramaClaw notice; hosted SaaS use not permitted
- **−** Previz 3D stage and interactive stories are closed beta, not in the main branch
- **−** Needs an external OpenAI-compatible gateway; no models run locally
- **−** Tuned for drama and short-form video; sample works are in Chinese

<sub>RAM ≥ 4 GB · GPU optional · Docker + Compose · Needs OpenAI-compatible gateway (RelayClaw or dramaclaw-gateway), Docker · Models: OpenAI-compatible API, Seedance 2.5, open-weight models via gateway · [Repo](https://github.com/dramaclaw/dramaclaw) · [📖 Docs ↗](https://github.com/dramaclaw/dramaclaw/blob/main/docs/en/README.md) · [🌐 Site ↗](https://dramaclaw.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/dramaclaw/)</sub>

<a name="modly"></a>
### #&#8288;28 [modly](https://github.com/lightningpixel/modly) <sub>score [78](../README.md#-how-we-rank "Score 78/100. Adoption: popular (76) · Freshness: active (100) · Maintenance: healthy (85) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 9.3k · MIT · Dec 2026</sub>

**Desktop app that generates 3D meshes from photos using local models.**

Modly is an Electron and TypeScript desktop app with a Python FastAPI backend that turns an image into a 3D mesh using open models on your own GPU. Models such as Hunyuan3D 2 Mini, TripoSG and Trellis2 GGUF are installed as extensions from GitHub repositories. It has a node-based workflow editor, in-app mesh smoothing and decimation, and a CLI for scripts and agents.

- **+** Model extensions install from a GitHub URL; official ones cover Hunyuan3D 2 Mini, TripoSG, Trellis2 GGUF
- **+** Runs on Windows, Linux and Apple Silicon macOS; AMD GPUs supported via ROCm
- **+** Node-based workflows are validated before run; meshes can be smoothed and decimated in-app
- **+** Stdlib-only CLI exposes generate, workflow-run and model commands for scripts and agents
- **−** Focused on image-to-3D; no general image or video generation described
- **−** Hugging Face is the only supported model weight provider
- **−** Detected license is NOASSERTION; README says MIT with a required attribution credit for forks

<sub>GPU required · Needs Node.js, Python, Hugging Face (model weights) · Models: Hunyuan3D 2 Mini, Hunyuan3D 2 Mini Turbo, Hunyuan3D 2 Mini Fast, TripoSG, Trellis2 GGUF · [Repo](https://github.com/lightningpixel/modly) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/modly/)</sub>

<a name="lichtfeld-studio"></a>
### #&#8288;29 [lichtfeld-studio](https://github.com/mrnerf/lichtfeld-studio) <sub>score [77](../README.md#-how-we-rank "Score 77/100. Adoption: popular (56) · Freshness: active (100) · Maintenance: healthy (90) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.3k · GPL-3.0 · Jan 2027</sub>

**Native desktop app for training and editing 3D Gaussian Splatting scenes.**

LichtFeld Studio is a C++23/CUDA application that trains 3D Gaussian Splatting scenes from COLMAP datasets, resumes checkpoints, and shows the reconstruction in a real-time viewer. It supports editing gaussian selections with undo/redo and exports to PLY, SOG, SPZ or a standalone HTML viewer. Python plugins, embedded Python and MCP resources and tools allow automation, and it can also run headless.

- **+** Training, live viewer, gaussian editing and export in one application
- **+** Exports PLY, SOG, SPZ and a standalone HTML viewer
- **+** Python plugin system plus MCP tools for scripting and agent control
- **+** Includes MCMC, bilateral grid, 3DGUT and optional POPSpa sparsification
- **−** Requires an NVIDIA GPU with compute capability 7.5+; AMD, Intel and older NVIDIA unsupported
- **−** Prebuilt Windows binaries need a paid donation via the Portal, not GitHub Releases
- **−** Needs NVIDIA driver 570+ and CUDA 12.8+; source builds need a C++23 toolchain
- **−** No Docker or compose setup provided

<sub>GPU required · Docker + Compose · Needs NVIDIA driver 570+, CUDA 12.8+, COLMAP dataset input · Models: 3D Gaussian Splatting, PLY, SOG, SPZ · [Repo](https://github.com/mrnerf/lichtfeld-studio) · [📖 Docs ↗](https://github.com/MrNeRF/LichtFeld-Studio/wiki/) · [🌐 Site ↗](https://lichtfeld.io) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/lichtfeld-studio/)</sub>

<a name="beeftv"></a>
### #&#8288;30 [beeftv](https://github.com/glanderness/beeftv) <sub>score [76](../README.md#-how-we-rank "Score 76/100. Adoption: known (44) · Freshness: active (100) · Maintenance: healthy (99) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.1k · custom license · Jan 2027</sub>

**Desktop canvas for AI video production with a built-in agent and workflows.**

BeefTV is a local-first desktop app (React, Go, Wails) for macOS and Windows that lays out video projects on a node canvas. Text, image, video and audio generation run through user-configured model channels. A built-in agent based on Pi can build storyboards and nodes, and Claude Code or Codex can drive it over MCP. Reusable workflows and installable Skills cover repeated steps.

- **+** Node canvas links scripts, storyboards, images, video and audio in one project
- **+** Built-in agent plus MCP page to connect Claude Code, Codex, Cursor, Claude Desktop
- **+** Model channels are configurable per modality, not tied to a single provider
- **+** Saved workflow templates can be rebound to new input video or images
- **−** Source-available license; resale, paid deployment and hosting need written authorization
- **−** Licensing is mixed: older history is MIT, newer original content is not
- **−** Generation depends on external model channels, billed per channel
- **−** README is mainly in Chinese; the English README is a separate file

<sub>Docker + Compose · Needs Third-party or BeefTV account model channels, ComfyUI or AutoDL (optional, via plugins) · Models: Seedance 2.0 Fast, Claude, GPT, Gemini, DeepSeek · [Repo](https://github.com/glanderness/beeftv) · [🌐 Site ↗](https://beeftv.app/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/beeftv/)</sub>

<a name="mflux"></a>
### #&#8288;31 [mflux](https://github.com/mflux-community/mflux) <sub>score [76](../README.md#-how-we-rank "Score 76/100. Adoption: known (40) · Freshness: active (100) · Maintenance: healthy (98) · Agent-ready: minimal (45) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.8k · MIT · Jan 2027</sub>

**MLX port of open image generation models for Apple Silicon Macs.**

MFLUX reimplements diffusion image models from Diffusers and Transformers in native MLX, exposing them as per-model CLI commands and a Python API. It covers Z-Image, FLUX.1, FLUX.2, Qwen Image, FIBO, SeedVR2 upscaling and Depth Pro, among others. Features include quantization, LoRA loading and finetuning, ControlNet, inpainting and multi-image editing.

- **+** Supports about 20 model families, from Z-Image and FLUX.2 to Qwen Image and SeedVR2
- **+** Quantization (e.g. -q 8) and float16 compute for Apple M1-family GPUs
- **+** LoRA loading and finetuning, ControlNet, inpainting and multi-image editing on several models
- **+** Installs with one uv command; offers both CLI and Python API
- **−** Built around MLX on Macs; NVIDIA/DGX support appears only as a brief install note
- **−** No bundled web UI; UIs are separate mflux.web packages or community apps
- **−** Many separate CLI commands and per-model READMEs make options hard to navigate
- **−** Some models are large (Qwen Image 20B) or have non-commercial weights (DreamLite)

<sub>GPU required · Needs uv, MLX, Hugging Face model downloads · Models: Z-Image, FLUX.1, FLUX.2, FLUX 3 Image Klein, Qwen Image · [Repo](https://github.com/mflux-community/mflux) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/mflux/)</sub>

<a name="comfyui-manager"></a>
### #&#8288;32 [comfyui-manager](https://github.com/comfy-org/comfyui-manager) <sub>score [75](../README.md#-how-we-rank "Score 75/100. Adoption: widely used (87) · Freshness: active (100) · Maintenance: fair (64) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 17k · GPL-3.0 · Jan 2027</sub>

**Manager menu for installing and updating ComfyUI custom nodes and models.**

ComfyUI-Manager is a custom node for ComfyUI that adds a Manager menu to install, remove, disable and enable custom nodes and download models. It reads a channel-based node database and the registry at registry.comfy.org, and also provides snapshots, missing-node detection and a cm-cli tool that runs without starting ComfyUI.

- **+** Installs, updates, disables and removes custom nodes from a menu inside ComfyUI
- **+** Snapshots save the installed state and restore it on the next startup
- **+** Install Missing Custom Nodes finds extensions needed by the loaded workflow
- **+** cm-cli runs manager functions without ComfyUI; config supports uv, pip overrides and offline mode
- **−** Only works with ComfyUI; not usable standalone
- **−** Snapshot restore is incomplete for custom nodes not managed by Git
- **−** Install outside ComfyUI/custom_nodes/comfyui-manager breaks recognition and updates
- **−** No tagged release; installed by git clone or comfy-cli

<sub>no GPU · Needs ComfyUI, git, Python 3 · [Repo](https://github.com/comfy-org/comfyui-manager) · [📖 Docs ↗](https://docs.comfy.org/registry/overview) · [🌐 Site ↗](https://ltdrdata.github.io/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/comfyui-manager/)</sub>

<a name="posewear"></a>
### #&#8288;33 [posewear](https://github.com/atuizz/posewear) <sub>score [75](../README.md#-how-we-rank "Score 75/100. Adoption: known (41) · Freshness: active (100) · Maintenance: healthy (98) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.9k · MIT · Dec 2026</sub>

**Browser reference library and canvas for pose, outfit and AI image prompts.**

PoseWear is a static web app with 12 reference libraries (5,700+ entries: poses with line art and depth maps, portraits, clothing, scenes, lighting) and bilingual prompts. An infinite canvas combines references and notes into image-generation prompts. Generation goes to cloud APIs (OpenAI, Gemini, Seedream), local ComfyUI or stable-diffusion.cpp, or an included read-only stdio MCP server.

- **+** Runs with npm ci and npm start on Node 22.12+, no database or bundler
- **+** Keys, plans and canvas layout stay in browser storage, with no account
- **+** Generates through cloud APIs or local ComfyUI and stable-diffusion.cpp, with workflow templates included
- **+** Bundled MCP server lets agents search the libraries and build prompts with image links
- **−** Image licenses vary; some upstream galleries disallow commercial use or redistribution
- **−** Many images are hot-linked from upstream sites, so the app depends on those hosts
- **−** Primary README is Chinese; other languages are in separate files
- **−** No bundled model; generation needs an API key or a separately set-up local engine

<sub>GPU optional · Needs Node.js 22.12+, ComfyUI (optional), stable-diffusion.cpp sd-server (optional) · Models: OpenAI gpt-image, Gemini image models, Doubao Seedream, xAI Grok, FLUX.2 · port 8787 · [Repo](https://github.com/atuizz/posewear) · [▶️ Demo ↗](https://posewear.pages.dev/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/posewear/)</sub>

<a name="openchatcut"></a>
### #&#8288;34 [openchatcut](https://github.com/0xsline/openchatcut) <sub>score [74](../README.md#-how-we-rank "Score 74/100. Adoption: popular (53) · Freshness: active (100) · Maintenance: healthy (93) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.0k · AGPL-3.0 · Jan 2027</sub>

**Local video editor with AI agents and a multitrack timeline.**

OpenChatCut lets its built-in agent, Codex, and Claude Code edit local video projects. Agent edits land on the multitrack timeline as clips, captions, and transitions you can adjust or undo. You can cut footage from a word-level transcript and export MP4, audio, SRT captions, or FCPXML.

- **+** Codex and Claude Code share editing tools with the built-in agent through MCP.
- **+** Word-level transcript editing supports pause compression and linked captions.
- **+** Exports FCPXML for handoff and complete project data for further editing.
- **−** Early macOS installers are unsigned and unnotarized, so first launch may require manual approval.
- **−** The browser editor requires localhost or HTTPS. Plain HTTP over LAN blocks editing.
- **−** Agent imports from local paths in the browser require a directory allowlist.

<sub>GPU optional · Docker + Compose · Needs Node.js 24.x and npm for source installs, Docker with Compose v2.24 or newer for container installs · port 5199 · [Repo](https://github.com/0xsline/openchatcut) · [🌐 Site ↗](https://openchatcut.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/openchatcut/)</sub>

<a name="lightx2v"></a>
### #&#8288;35 [lightx2v](https://github.com/modeltc/lightx2v) <sub>score [74](../README.md#-how-we-rank "Score 74/100. Adoption: known (44) · Freshness: active (100) · Maintenance: healthy (91) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.1k · Apache-2.0 · Dec 2026</sub>

**Inference framework for video and image diffusion models.**

LightX2V runs text-to-video, image-to-video, text-to-image and image-editing models (Wan2.1/2.2, HunyuanVideo-1.5, LTX-2, Qwen-Image, MiniMax-H3 and others) behind an HTTP service that listens on port 8000 by default. It adds FP8/NVFP4 quantization, step-distilled weights, CFG/Ulysses parallelism, CPU offload and disaggregated deployment, and it supports several non-NVIDIA accelerators.

- **+** Wide model coverage: Wan, HunyuanVideo-1.5, LTX-2, Qwen-Image, MiniMax-H3, Self-Forcing
- **+** Ships FP8/NVFP4 quantized and 4-8 step distilled weights on HuggingFace
- **+** CFG and Ulysses parallelism plus offload; HunyuanVideo-1.5 runs on 24GB RTX 4090
- **+** Also supports AMD ROCm, Ascend 910B, Hygon DCU, MUSA and Intel
- **−** Setup is script-driven per model; weights and caches are prepared manually
- **−** Attention and quantization kernels need separate installation steps
- **−** No Dockerfile or compose file detected in the repo; README links a Docker Hub image
- **−** Per-model guides vary, with new models added every few weeks

<sub>GPU required · Docker · Needs PyTorch, HuggingFace model weights, ComfyUI (optional) · Models: Wan2.1, Wan2.2, HunyuanVideo-1.5, LTX-2, MiniMax-H3 · port 8000 · [Repo](https://github.com/modeltc/lightx2v) · [▶️ Demo ↗](https://x2v.light-ai.top/) · [📖 Docs ↗](https://lightx2v-en.readthedocs.io/en/latest) · [🌐 Site ↗](https://light-ai.top/LightX2V-BLOG/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/lightx2v/)</sub>

<a name="sdnext"></a>
### #&#8288;36 [sdnext](https://github.com/vladmandic/sdnext) <sub>score [73](../README.md#-how-we-rank "Score 73/100. Adoption: popular (70) · Freshness: active (100) · Maintenance: fair (64) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 7.4k · Apache-2.0 · Dec 2026</sub>

**Web UI for generating and editing images and video with diffusion models.**

SD.Next is a Python web interface, forked from AUTOMATIC1111's Stable Diffusion WebUI, for text-to-image, image-to-image, text-to-video and image-to-video generation. It adds editing, inpainting, outpainting, LoRA, ControlNet, IP-Adapters, captioning and upscaling. It runs on NVIDIA, AMD, Intel Arc, Apple Silicon, OpenVINO devices or CPU, and a built-in installer handles dependencies and updates.

- **+** Covers NVIDIA CUDA, AMD ROCm/ZLUDA, Intel XPU, OpenVINO, Apple MPS and CPU-only
- **+** Handles image and video generation, plus captioning, tagging, upscaling and interpolation
- **+** SDNQ quantization and CPU/GPU offloading help fit models into limited memory
- **+** Built-in installer and updater; Windows launcher exe and Docker recipes available
- **−** README gives no RAM or VRAM minimums
- **−** No tagged release; the quick start installs by cloning the repo
- **−** First launch installs dependencies, which can take a while
- **−** Supported model list lives in external docs, not the README

<sub>GPU optional · Needs Python, Git · Models: Diffusion models, LoRA, ControlNet, IP-Adapter · [Repo](https://github.com/vladmandic/sdnext) · [📖 Docs ↗](https://vladmandic.github.io/sdnext-docs/) · [🌐 Site ↗](https://vladmandic.github.io/sdnext/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/sdnext/)</sub>

<a name="infinigen"></a>
### #&#8288;37 [infinigen](https://github.com/princeton-vl/infinigen) <sub>score [72](../README.md#-how-we-rank "Score 72/100. Adoption: popular (73) · Freshness: active (100) · Maintenance: fair (67) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 8.1k · BSD-3-Clause · Dec 2026</sub>

**Procedural 3D scene generator on Blender with ground-truth renders.**

Infinigen generates 3D scenes procedurally in Python on top of Blender, covering outdoor nature, indoor rooms and articulated simulation assets. It renders images with ground-truth annotations such as depth, surface normals and instance segmentation. Scenes can be exported to formats like OBJ and OpenUSD, or to physics simulators.

- **+** Renders depth, surface normals and instance segmentation alongside RGB images
- **+** Covers nature, indoor scenes and articulated sim assets in one codebase
- **+** Exports to OBJ, OpenUSD and physics simulators
- **+** Scenes are generated procedurally, so output varies by seed instead of fixed assets
- **−** Install and usage steps are split across several version branches and docs pages
- **−** Not a diffusion-model tool; it needs a Blender-based setup and config tuning
- **−** Contributor tutorials and guidelines are marked as coming soon
- **−** Pre-generated data repository is announced but not yet available

<sub>Docker · Needs Blender · [Repo](https://github.com/princeton-vl/infinigen) · [📖 Docs ↗](https://infinigen.cs.princeton.edu/docs/latest/index.html) · [🌐 Site ↗](https://infinigen.org/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/infinigen/)</sub>

<a name="ai-toolkit"></a>
### #&#8288;38 [AI Toolkit](https://github.com/ostris/ai-toolkit) <sub>score [71](../README.md#-how-we-rank "Score 71/100. Adoption: widely used (82) · Freshness: active (100) · Maintenance: fair (54) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 13k · MIT · Jan 2027</sub>

**LoRA and LoKr training suite for image, video and audio diffusion models.**

AI Toolkit trains LoRA and LoKr adapters for diffusion models, including FLUX.1/2, Qwen-Image, Z-Image, SDXL, Wan 2.1/2.2 and LTX-2, plus audio models such as ACE-Step 1.5. It runs from YAML configs via `python run.py` or through a web UI on port 8675 that starts, stops and monitors jobs. Datasets are folders of images with caption files, bucketed and resized automatically.

- **+** Covers many image, edit, video and audio models in one tool, listed with Hugging Face repos
- **+** Both CLI with YAML configs and a web UI; jobs keep running if the UI is closed
- **+** Training resumes from the last checkpoint after stopping
- **+** Layer targeting via only_if_contains and ignore_if_contains; LoKr supported alongside LoRA
- **−** Manual install requires an Nvidia GPU; macOS support via the manager is experimental
- **−** The AI Toolkit Manager installer is marked experimental
- **−** Dataset images must be jpg, jpeg or png; webp has known issues
- **−** Ctrl+C during a checkpoint save will likely corrupt that checkpoint

<sub>GPU required · Docker + Compose · Needs Python 3.10+, PyTorch, Node.js 20+ (UI), git, Hugging Face access for gated models · Models: FLUX.1, FLUX.2, Qwen-Image, Z-Image, SDXL · port 8675 · [Repo](https://github.com/ostris/ai-toolkit) · [🌐 Site ↗](https://ostris.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/ai-toolkit/)</sub>

<a name="freevideo"></a>
### #&#8288;39 [freevideo](https://github.com/flashml-org/freevideo) <sub>score [71](../README.md#-how-we-rank "Score 71/100. Adoption: popular (68) · Freshness: active (100) · Maintenance: fair (69) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 6.9k · Apache-2.0 · Jan 2027</sub>

**Local MiniMax H3 video generation on consumer GPUs, run as a ComfyUI plugin.**

FreeVideo is a local inference engine for the MiniMax H3 video model, using the 8-step VDN-H3 weights from OpenVDN. It adapts weight format (int8 or FP8), memory streaming and attention kernels to the GPU, and runs inside ComfyUI with launchers for Windows, macOS and Linux. Inputs include text prompts, first and last frames, and image, video or audio references.

- **+** Runs MiniMax H3 with as little as 8 GB VRAM and 16 GB RAM
- **+** Picks int8 or FP8 weights per GPU and probes available attention kernels
- **+** Launchers for Windows, macOS and Linux install ComfyUI and models, with offline install
- **+** Supports text, first/last frame, and image, video and audio references plus community LoRAs
- **−** Model weights use the MiniMax H3 Community License with territorial and acceptable-use limits
- **−** macOS support is an Apple silicon preview, tested only on an M5 with 24 GB
- **−** Mac build is not notarized, so macOS blocks first launch until approved manually
- **−** Tied to ComfyUI and one model family (MiniMax H3 / VDN-H3)

<sub>RAM ≥ 16 GB · GPU required · Needs ComfyUI · Models: MiniMax H3, VDN-H3, MiniMax H3 LoRAs · [Repo](https://github.com/flashml-org/freevideo) · [📖 Docs ↗](https://github.com/FlashML-org/FreeVideo/blob/main/docs/execution-planning.md) · [🌐 Site ↗](https://freevideo-community.pages.dev/#gallery) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/freevideo/)</sub>

<a name="manga-translator-ui"></a>
### #&#8288;40 [manga-translator-ui](https://github.com/hgmzhn/manga-translator-ui) <sub>score [71](../README.md#-how-we-rank "Score 71/100. Adoption: known (49) · Freshness: active (100) · Maintenance: healthy (88) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.5k · GPL-3.0 · Dec 2026</sub>

**Manga image translator with a visual typesetting editor.**

Manga Translator UI detects and reads text in manga images, translates it with engines including OpenAI, Gemini, Vertex, and Sakura, then erases the original lettering and fits the translation into speech bubbles. The Qt editor lets users adjust masks, text boxes, and rich text, and the CLI can translate entire folders.

- **+** Exports layered PSDs with the original image, cleaned image, and editable text.
- **+** Supports horizontal and vertical text, including ruby annotations.
- **+** Previews batch text and style edits and supports backup and restore.
- **−** Online translation engines require API keys.
- **−** MangaJaNai and IllustrationJaNai upscaling weights are licensed for noncommercial use only.
- **−** Windows GPU release packages require CUDA 12.6 for GeForce 10 or CUDA 13.0 for RTX 50.

<sub>GPU optional · Needs Microsoft Visual C++ Runtime on Windows, API keys for online translators · Models: GPT-4o, Gemini, PaddleOCR, MangaOCR, PaddleOCR-VL-1.5 · port 8000 · [Repo](https://github.com/hgmzhn/manga-translator-ui) · [📖 Docs ↗](https://hgmzhn.github.io/manga-translator-ui/zh/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/manga-translator-ui/)</sub>

<a name="localminidrama"></a>
### #&#8288;41 [localminidrama](https://github.com/xuanyustudio/localminidrama) <sub>score [71](../README.md#-how-we-rank "Score 71/100. Adoption: known (39) · Freshness: active (100) · Maintenance: healthy (88) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.8k · MIT · Jan 2027</sub>

**Windows desktop app that turns a story idea into an AI short drama video.**

Electron app with a Vue 3 front end and a Node.js/Express/SQLite back end that runs the short-drama pipeline: script, characters, scenes, props, storyboard, per-shot images and video, then a merged episode file. It uses your own API keys for DashScope, Volcengine, Kling, Gemini, Vidu and others, and offers a list view plus a node canvas view. Projects and assets are stored locally.

- **+** Covers the whole pipeline from script to merged episode video in one app
- **+** Separate text, image and video model configs across nine listed provider types
- **+** Canvas view can re-run a selected group of shots for images, video or voice
- **+** Projects stored in SQLite and local files; ZIP export and import
- **−** Image and video generation need third-party cloud APIs; only text can use local Ollama
- **−** Packaged exe build targets Windows only
- **−** No Docker setup detected in the repo
- **−** README and UI are mainly Chinese; English docs are on a separate page

<sub>no GPU · Needs Cloud AI API keys (DashScope, Volcengine, Kling, Gemini, Vidu, etc.), ffmpeg, Node.js >= 18 (source builds) · Models: DashScope (Tongyi), Volcengine Doubao / Seedance 2.0, Kling AI, Google Gemini (Imagen / Veo), Vidu · port 3013 · [Repo](https://github.com/xuanyustudio/localminidrama) · [📖 Docs ↗](https://github.com/xuanyustudio/LocalMiniDrama/blob/main/docs/quickstart.md) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/localminidrama/)</sub>

<a name="livetalking"></a>
### #&#8288;42 [livetalking](https://github.com/lipku/livetalking) <sub>score [70](../README.md#-how-we-rank "Score 70/100. Adoption: widely used (81) · Freshness: active (100) · Maintenance: fair (52) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 12k · Apache-2.0 · Dec 2026</sub>

**Real-time lip-synced avatars driven by text or audio.**

LiveTalking streams talking avatars driven by text or audio, with optional LLM replies through integrations such as Qwen. It sends synchronized audio and video over WebRTC, RTMP, or a virtual camera. The README reports 60 inference FPS for wav2lip256 on an RTX 3060.

- **+** Viewers can interrupt an avatar mid-speech.
- **+** A browser page creates custom avatars from uploaded videos.
- **+** HTTP endpoints accept text or audio and control recording.
- **+** Supports voice cloning and custom idle videos.
- **−** MuseTalk recommends an RTX 3080 Ti or higher.
- **−** Each concurrent video stream adds CPU encoding load.
- **−** The Wav2Lip quickstart requires manual model and avatar downloads.
- **−** Performance acceleration and adaptive motion are reserved for the paid edition.

<sub>GPU required · Docker · Needs Python 3.10+, PyTorch 2.9.1 and CUDA 12.8 in the tested setup · Models: Wav2Lip, MuseTalk, Ultralight-Digital-Human · port 8010 · [Repo](https://github.com/lipku/livetalking) · [▶️ Demo ↗](https://www.livetalking.top) · [📖 Docs ↗](https://doc.livetalking.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/livetalking/)</sub>

<a name="printfilm"></a>
### #&#8288;43 [printfilm](https://github.com/yi1108/printfilm) <sub>score [70](../README.md#-how-we-rank "Score 70/100. Adoption: popular (69) · Freshness: active (100) · Maintenance: fair (50) · Agent-ready: minimal (40) (each out of 100, weighted). Click for how we rank.") · ⭐ 7.0k · MIT · Dec 2026</sub>

**Step-by-step AI short video and serial drama maker, from script to final cut.**

PRINTFILM is a FastAPI and React app that turns an idea or script into a finished short video through staged steps: script, storyboard, reference images, image-to-video, and composition. It also has a serialized-drama mode with episodes and a reusable library of characters, scenes and props. Text, image and video generation go through the TokenFree OpenAI-compatible API, so no local GPU is used.

- **+** Pipeline pauses after each stage so script and storyboard can be edited before continuing
- **+** Reusable character, scene and prop library keeps drama episodes consistent
- **+** Compose file pulls prebuilt public images; ARK_MOCK=true shows the UI without a key
- **+** Admin console covers users, task center and model routing; billing is optional and off by default
- **−** Real generation depends on a TokenFree API key and credits; otherwise only mock mode works
- **−** Needs PostgreSQL and Redis alongside the API, web and admin services
- **−** README and UI are mainly Chinese; contribution rules require Simplified Chinese copy
- **−** Static-image mode needs an external TTS service for narration

<sub>no GPU · Compose · Needs PostgreSQL, Redis, TokenFree API, FFmpeg, Docker · Models: kimi-k2.6, seedream-5-0-pro, seedance-2-5, OpenAI-compatible API · port 8080 · [Repo](https://github.com/yi1108/printfilm) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/printfilm/)</sub>

<a name="neonclipping"></a>
### #&#8288;44 [neonclipping](https://github.com/iamajmeena/neonclipping) <sub>score [70](../README.md#-how-we-rank "Score 70/100. Adoption: popular (54) · Freshness: active (100) · Maintenance: fair (79) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.0k · AGPL-3.0 · Dec 2026</sub>

**Local tool that cuts long videos and streams into captioned 9:16 clips.**

NeonClipping takes YouTube, Twitch or Kick links (or local MP4s) and produces vertical 1080x1920 clips with burned-in captions, a title and a hook. It ranks moments by loudness jumps, raised voices, optical-flow motion and transcript content, with an optional local Ollama LLM for scoring. It also clips live streams from chat spikes, and serves a FastAPI web UI on port 8770.

- **+** Audio-first fast mode: README reports an 85-minute stream clipped in 97 s on an RTX 2060
- **+** Uses YouTube's own word-timed captions when present, so no speech model is needed
- **+** 11 facecam/gameplay layouts and 5 caption styles; saved clips re-editable without re-downloading
- **+** Live clipping from Twitch/YouTube chat spikes, with a PIN-protected phone remote
- **−** AGPL-3.0 license restricts use inside closed network services
- **−** Mac/Linux installer not yet tested on a real Mac, per the README
- **−** Videos without YouTube captions need local Whisper, with rougher captions
- **−** Needs Python 3.10 to 3.13 and FFmpeg on PATH; no Docker image

<sub>GPU optional · Needs Python 3.10-3.13, FFmpeg, Ollama (optional), yt-dlp, Streamlink (live clipping) · Models: Ollama LLMs (llama3.2:3b suggested, Gemma 4 preferred), faster-whisper (large-v3), YuNet face model · port 8770 · [Repo](https://github.com/iamajmeena/neonclipping) · [🌐 Site ↗](https://iamajmeena.github.io/neonclipping/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/neonclipping/)</sub>

<a name="image-to-3dlab"></a>
### #&#8288;45 [image-to-3dlab](https://github.com/bingeljell/image-to-3dlab) <sub>score [70](../README.md#-how-we-rank "Score 70/100. Adoption: niche (19) · Freshness: active (100) · Maintenance: healthy (91) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.6k · Apache-2.0 · Dec 2026</sub>

**Local pipeline from text or image to rigged, animated 3D game characters.**

AssetFurnace is a browser studio that turns a sentence or picture into a textured 3D model, cleans it up for games, rigs it with SkinTokens and applies one of 21 animation presets, exporting GLB. It wraps Pixal3D, TRELLIS.2, Hunyuan3D and Stable Fast 3D on Apple Silicon, NVIDIA or AMD (ROCm), and ships an MCP server for agents. Source pictures come from FLUX.2 klein 4B or Qwen-Image run locally.

- **+** Full local pipeline: image, 3D model, rig, animation and GLB export in one studio
- **+** Pixel Match restores source-image pixels on low-poly models, keeping text and logos sharp
- **+** Runs on Apple Silicon, NVIDIA and AMD ROCm (Pixal3D only on AMD)
- **+** Built-in MCP server lets Claude Code, Codex and other agents drive it
- **−** Weights run roughly 8 to 20 GB per backend and are downloaded separately
- **−** TRELLIS.2 and Hunyuan3D-2.1 CUDA routes are Linux-only and untested on real hardware
- **−** Windows has limited testing; MCP agent use is untested there
- **−** Several backend weights carry non-OSI licences (Tencent, Stability, DINOv3)

<sub>GPU required · Needs Python 3.11, uv, Xcode (Metal builds on Mac), CUDA toolkit (some NVIDIA builds), ROCm HIP SDK (AMD), Hugging Face access for gated weights · Models: Pixal3D, TRELLIS.2, Hunyuan3D-2.1, Hunyuan3D-MLX, Stable Fast 3D · [Repo](https://github.com/bingeljell/image-to-3dlab) · [📖 Docs ↗](https://assetfurnace.com/blog/how-to-use-assetfurnace) · [🌐 Site ↗](https://assetfurnace.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/image-to-3dlab/)</sub>

<a name="local-dream"></a>
### #&#8288;46 [local-dream](https://github.com/xororz/local-dream) <sub>score [69](../README.md#-how-we-rank "Score 69/100. Adoption: popular (58) · Freshness: active (100) · Maintenance: fair (71) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.6k · custom license · Dec 2026</sub>

**Android app that runs Stable Diffusion on-device, with Snapdragon NPU acceleration.**

Local Dream is a Kotlin Android app that generates images with Stable Diffusion 1.5 and SDXL entirely on the phone. It uses the Qualcomm QNN SDK for Snapdragon NPU inference and MNN for CPU/GPU fallback, and includes Real-ESRGAN and UltraSharpV2 upscalers plus an NSFW filter. Guides and documentation live on a separate site.

- **+** NPU inference on Snapdragon: SD1.5 on Hexagon V68 or newer, SDXL on 8 Gen 3+
- **+** CPU/GPU fallback through MNN for devices without a supported NPU
- **+** Built-in upscaling with Real-ESRGAN and UltraSharpV2
- **+** Runs fully on device, no server required
- **−** NPU path limited to Snapdragon; other SoCs only get CPU/GPU
- **−** SDXL needs substantially more memory than SD1.5
- **−** Only SD1.5 and SDXL are supported; SD2.1 is no longer maintained
- **−** License is not a recognized standard identifier (NOASSERTION); check before reuse

<sub>GPU optional · Needs Qualcomm QNN SDK, MNN · Models: SD1.5, SDXL · [Repo](https://github.com/xororz/local-dream) · [📖 Docs ↗](https://ld-guide.chino.icu) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/local-dream/)</sub>

<a name="dsh-image-gen"></a>
### #&#8288;47 [dsh-image-gen](https://github.com/shanliuling/dsh-image-gen) <sub>score [69](../README.md#-how-we-rank "Score 69/100. Adoption: known (31) · Freshness: active (100) · Maintenance: healthy (98) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.3k · Apache-2.0 · Jan 2027</sub>

**Image generation plugin for DeepSeek Harness with batch, canvas editing and GIF output.**

A plugin for DeepSeek Harness (DSH) that lets the chat agent generate images through Gemini, OpenAI and compatible relays, Seedream, DashScope, Grok Imagine, GLM-Image or a local ComfyUI. It supports batches of up to 10 images per call, canvas sketch and region edits, GIF and SVG output, a Studio workbench, multi-model comparison, and 500+ reusable prompt templates. ChatGPT, Grok and Google subscriptions can log in instead of using API keys.

- **+** Agent plans and generates up to 10 images per message; one failure does not stop the rest
- **+** Many providers, including subscription login for ChatGPT, Grok and Google without an API key
- **+** Agent reads canvas sketches and circled regions for targeted edits
- **+** Local ComfyUI workflows with {{prompt}}, {{seed}}, {{width}}, {{image}} placeholders
- **−** Works only inside DeepSeek Harness; Node.js ^22.19.0 or >=24 required
- **−** README states no full SSRF target restriction for upstream image downloads by default
- **−** ComfyUI is not available in Studio or multi-model comparison
- **−** GIF output only via OpenAI and compatible relays, and depends on relay support

<sub>GPU optional · Needs DeepSeek Harness, Node.js ^22.19.0 or >=24, pnpm, ComfyUI (optional) · Models: Google Gemini, OpenAI Images, OpenAI-compatible relays, ByteDance Seedream, Aliyun DashScope / Qwen Image · [Repo](https://github.com/shanliuling/dsh-image-gen) · [📖 Docs ↗](https://github.com/shanliuling/dsh-image-gen/blob/main/docs/providers.md) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/dsh-image-gen/)</sub>

<a name="clearcam"></a>
### #&#8288;48 [clearcam](https://github.com/roryclear/clearcam) <sub>score [68](../README.md#-how-we-rank "Score 68/100. Adoption: known (43) · Freshness: active (100) · Maintenance: healthy (83) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.0k · GPL-3.0 · Dec 2026</sub>

**Self-hosted NVR adding object detection and phone alerts to RTSP cameras.**

Clearcam is a Python network video recorder that runs object detection and tracking on RTSP camera streams, records events, and serves a web UI on port 8080. Alerts can go to its iOS and Android apps or to a custom URL, such as Home Assistant, Pushover or n8n. Notification summaries use Qwen3 VL. Remote viewing and push alerts through its own service need a paid premium account.

- **+** Notification URL is configurable, so alerts can go to Home Assistant, Pushover or n8n
- **+** Web UI on localhost:8080 for live view, events and recording playback
- **+** Runs from source with pip install and one command; AMD and NVIDIA selectable via DEV
- **+** Sample Pushover notification server included in utils/sample_server.py
- **−** Windows is not supported; the README says an ffmpeg fix is needed
- **−** Remote streams and app push notifications require a paid premium account
- **−** No Docker image or compose file in the repository
- **−** Requires Python 3.11 or later and ffmpeg installed on the host

<sub>GPU optional · Needs ffmpeg, python3.11+ · Models: Qwen3 VL · port 8080 · [Repo](https://github.com/roryclear/clearcam) · [🌐 Site ↗](https://www.clearcam.org) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/clearcam/)</sub>

<a name="comfyui-impact-pack"></a>
### #&#8288;49 [comfyui-impact-pack](https://github.com/ltdrdata/comfyui-impact-pack) <sub>score [67](../README.md#-how-we-rank "Score 67/100. Adoption: known (48) · Freshness: active (100) · Maintenance: fair (66) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.4k · GPL-3.0 · Jan 2027</sub>

**ComfyUI nodes for detecting and re-detailing regions of generated images.**

A custom node pack for ComfyUI that adds detector nodes (SAM, SAM2, ONNX, bbox/segm), SEGS mask manipulation, and Detailer nodes such as FaceDetailer that re-sample detected regions and paste them back. It also includes pipe bundles, iterative and tiled upscalers with schedule hooks, and video-oriented SEGS nodes. Install via ComfyUI-Manager or clone into custom_nodes and install requirements.txt.

- **+** FaceDetailer and Detailer (SEGS) re-sample detected regions and paste them back
- **+** Large SEGS toolkit: filters, merge, pixelwise mask ops, tile SEGS, element decomposition
- **+** Supports SAM and SAM2, including SAM2 video tracking for per-frame masks
- **+** Iterative and tiled upscalers with denoise, cfg and step schedule hooks
- **−** UltralyticsDetectorProvider (YOLO) needs the separate ComfyUI-Impact-Subpack
- **−** Frequent breaking changes across versions, with minimum ComfyUI versions and changed parameters
- **−** Legacy mmdet nodes were removed in V8.19
- **−** Some nodes need other extensions, such as Inspire Pack, ComfyUI_Noise or controlnet_aux

<sub>Needs ComfyUI (0.3.63 or higher for V8.24), ComfyUI-Manager (recommended), ComfyUI-Impact-Subpack (for Ultralytics detectors) · Models: SAM, SAM2, ONNX detectors, CLIPSeg, FLUX.1 · [Repo](https://github.com/ltdrdata/comfyui-impact-pack) · [📖 Docs ↗](https://github.com/ltdrdata/ComfyUI-extension-tutorials/blob/Main/ComfyUI-Impact-Pack/tutorial/detectors.md) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/comfyui-impact-pack/)</sub>

<a name="stablegen"></a>
### #&#8288;50 [stablegen](https://github.com/sakalond/stablegen) <sub>score [67](../README.md#-how-we-rank "Score 67/100. Adoption: niche (27) · Freshness: active (100) · Maintenance: healthy (96) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.0k · GPL-3.0 · Nov 2026</sub>

**Blender add-on that textures, generates and rigs 3D assets via ComfyUI.**

StableGen is a Blender add-on that textures meshes and whole scenes by projecting diffusion-generated views from scene cameras. It sends the model work to a ComfyUI server, local or on the network, and can also generate meshes with TRELLIS.2, rig them with SkinTokens and estimate PBR maps with Marigold. Results can be baked and exported as glTF or FBX for game engines.

- **+** Covers the full path: mesh, texture, PBR maps, rig, retargeted animation, glTF/FBX export
- **+** Masked Edit regenerates only a painted region across every view that sees it
- **+** ComfyUI can be installed by the add-on, reused, or run on another machine
- **+** Each step can be run manually: camera order, per-view prompts, blending, reprojection
- **−** Blender 5.0 is not supported; only 4.2 to 4.5 and 5.1+
- **−** Built-in ComfyUI install is tested on Windows only so far
- **−** Needs 10 to over 50 GB of disk for models, plus about 5 GB for ComfyUI
- **−** Qwen Image texturing needs 16 GB or more VRAM; NVIDIA GPU preferred

<sub>GPU required · Needs Blender 4.2-4.5 or 5.1+, ComfyUI · Models: SDXL, Qwen Image, TRELLIS.2, SkinTokens, Marigold · [Repo](https://github.com/sakalond/stablegen) · [📖 Docs ↗](https://github.com/sakalond/StableGen/wiki) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/stablegen/)</sub>

<a name="explainroo"></a>
### #&#8288;51 [explainroo](https://github.com/vincentsch/explainroo) <sub>score [67](../README.md#-how-we-rank "Score 67/100. Adoption: niche (23) · Freshness: active (100) · Maintenance: fair (78) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.8k · MIT · Nov 2026</sub>

**Explainer video renderer that coding agents drive with a script and JS scenes.**

explainroo is a Node.js CLI that turns a script.md and a scenes.js file, written by a coding agent such as Claude Code or Codex, into an MP4. Narration uses Kokoro locally, word timing uses Whisper, frames are drawn in headless Chrome, and ffmpeg assembles the output with subtitles and a cover image. Paid services (ElevenLabs, Cartesia, OpenRouter, Blotato) are optional and use your own keys.

- **+** Voice, timing and rendering run locally with no account or API key
- **+** Runs via npx; no GPU needed, Node 20.11+, ffmpeg and Chrome required
- **+** Check commands (layout, speech, blank frames) let an agent verify video it cannot watch
- **+** Outputs 16:9, 9:16, 4:5 and square, plus SRT/VTT, GIF and posting packages
- **−** First run downloads about 860 MB of voice and timing models
- **−** Kokoro has no German voice; German needs a paid voice or own recording
- **−** Recommended agent is Claude Code with Opus 5.5; Codex and Pi also listed
- **−** Hosted share service and AI presenters are not available yet

<sub>no GPU · Needs Node.js 20.11+, ffmpeg, Chrome or Chromium, espeak-ng (Spanish, French, Italian, Portuguese, Hindi), Python with misaki (Japanese, Chinese) · Models: Kokoro, Whisper, ElevenLabs, Cartesia, OpenRouter · [Repo](https://github.com/vincentsch/explainroo) · [▶️ Demo ↗](https://www.explainroo.com/videos/) · [📖 Docs ↗](https://www.explainroo.com/docs/) · [🌐 Site ↗](https://www.explainroo.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/explainroo/)</sub>

<a name="swarmui"></a>
### #&#8288;52 [swarmui](https://github.com/mcmonkeyprojects/swarmui) <sub>score [66](../README.md#-how-we-rank "Score 66/100. Adoption: popular (61) · Freshness: active (87) · Maintenance: fair (61) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 5.0k · MIT · Dec 2026</sub>

**Web UI for image, video and audio generation with a ComfyUI backend.**

SwarmUI is a C# web interface for generating images, video and some audio with diffusion models. It auto-installs ComfyUI as the default backend and can also use AUTOMATIC1111. It has a simple Generate tab, a raw Comfy Workflow tab and tools such as a Grid Generator, and it can spread jobs across multiple GPUs.

- **+** Generate tab for simple use, plus raw ComfyUI graph tab for advanced workflows
- **+** Multi-GPU support for large grid generations, the origin of the Swarm name
- **+** Covers image, video and some audio models (Flux, Wan, LTX-2, ACE-Step)
- **+** Extension system and one-file installers for Windows and Linux
- **−** Still labeled Beta (Almost-Release); some areas are unfinished
- **−** LLM-assisted prompting is only an extension, not built in
- **−** Mac support limited to Apple silicon; Linux desktop app mode untested
- **−** Optional dependencies such as ultralytics (AGPL) can bring in GPL/AGPL terms

<sub>Needs git, Python 3.10-3.13, .NET 8 SDK, ComfyUI (auto-installed) · Models: Stable Diffusion, Flux, Wan, LTX-2, ACE-Step · port 7801 · [Repo](https://github.com/mcmonkeyprojects/swarmui) · [📖 Docs ↗](https://github.com/mcmonkeyprojects/SwarmUI/blob/master/docs/README.md) · [🌐 Site ↗](https://swarmui.net/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/swarmui/)</sub>

<a name="fastsdcpu"></a>
### #&#8288;53 [fastsdcpu](https://github.com/rupeshs/fastsdcpu) <sub>score [66](../README.md#-how-we-rank "Score 66/100. Adoption: known (30) · Freshness: active (100) · Maintenance: healthy (91) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.3k · MIT · Dec 2026</sub>

**Few-step Stable Diffusion and FLUX image generation tuned for CPUs.**

FastSD CPU runs few-step diffusion models (LCM, LCM-LoRA, SD/SDXL Turbo, SDXS, Hyper-SD, FLUX.2/3 Klein) on CPUs, using OpenVINO and tiny autoencoders for speed. It ships a Qt desktop GUI, a web UI with LoRA and ControlNet, a CLI, a REST API and an MCP server. The README reports 0.82 s for a 512x512 image with SDXS-512 on a Core i7-12700.

- **+** Runs on CPU, iGPU and Intel NPU through OpenVINO, no discrete GPU needed
- **+** Low floor: 2 GB RAM for LCM mode, with Core i7-12700 benchmarks
- **+** Desktop GUI, web UI, CLI, REST API and MCP server share one engine
- **+** Supports LoRA, ControlNet, upscalers, image editing and GGUF Flux models
- **−** FLUX.1-schnell at 512x512 needs about 30 GB RAM and 4.5 minutes on CPU
- **−** Newer models are slow on CPU: Fibo 2.0 edit takes about 146 s
- **−** Several models are text-to-image only; Iris ignores guidance, LoRA and ControlNet
- **−** Some weights are non-commercial (Fibo CC BY-NC) or under the FLUX Kommunity License

<sub>RAM ≥ 2 GB · GPU optional · Docker + Compose · Needs Python 3.10+, uv, OpenVINO · Models: LCM, LCM-LoRA, SD Turbo, SDXL Turbo, SDXS-512 · [Repo](https://github.com/rupeshs/fastsdcpu) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/fastsdcpu/)</sub>

<a name="h3-ncnn-vulkan"></a>
### #&#8288;54 [h3-ncnn-vulkan](https://github.com/nihui/h3-ncnn-vulkan) <sub>score [65](../README.md#-how-we-rank "Score 65/100. Adoption: known (47) · Freshness: active (100) · Maintenance: fair (70) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.3k · Apache-2.0 · Dec 2026</sub>

**MiniMax-H3 command-line generator for video with stereo audio.**

This ncnn executable runs MiniMax-H3 locally with Vulkan to generate video and stereo audio from text, keyframes, or image, video, and audio references. Disk weight streaming and tiled video decoding help fit generation into configurable RAM and VRAM budgets. It exports lossy WebM or lossless Matroska.

- **+** Standalone binaries for Linux, macOS, and Windows require no CUDA, PyTorch, Python, or FFmpeg.
- **+** Estimates RAM and VRAM needs without loading model weights.
- **+** Joins segments across intermediate keyframes and accepts a separate prompt for each segment.
- **+** Combines multiple SafeTensors LoRA adapters with individual strengths.
- **−** Text-to-video model files take about 128 GB, and the complete set takes about 206 GB.
- **−** Disk paging needs tens of GiB of additional free space.
- **−** Mapped weight pages can push process RAM above the planned budget.

<sub>GPU required · Needs Vulkan-capable GPU driver · Models: MiniMax-H3 in ncnn format, MiniMax-H3 LoRA adapters in SafeTensors format · [Repo](https://github.com/nihui/h3-ncnn-vulkan) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/h3-ncnn-vulkan/)</sub>

<a name="comfyui-h3-motion-context"></a>
### #&#8288;55 [comfyui-h3-motion-context](https://github.com/nikodemon80/comfyui-h3-motion-context) <sub>score [65](../README.md#-how-we-rank "Score 65/100. Adoption: niche (20) · Freshness: active (100) · Maintenance: healthy (98) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.7k · GPL-3.0 · Jan 2027</sub>

**ComfyUI nodes that chain MiniMax H3 clips with continuous motion and audio.**

Custom ComfyUI node pack that continues one MiniMax H3 clip into the next by slicing the previous clip's tail directly from its latent, avoiding a pixel decode and re-encode at each join. Pinned audio sits on the new clip's own timeline and ends at the join, so sound continues instead of restarting. Includes Save/Load Latent, Trim, Chain and a seam probe script, plus experimental drift-reduction nodes.

- **+** Pinned frames are sliced from the latent, so no decode/re-encode color drift at joins
- **+** Pinned audio window ends at the join, continuing the track instead of restarting it
- **+** Refuses to run if ComfyUI layout checks fail, rather than producing a bad render
- **+** tests/seam_probe.py measures join quality and audio lag in milliseconds
- **−** Audio gets duller and more muffled down a long chain; some treble loss at every length
- **−** Requires ComfyUI 0.34.0 or newer; older versions need pack version 0.3.1
- **−** Resolution cannot change mid-chain when using the latent path
- **−** Chain node only works if Load, Save and Chain share one canvas group

<sub>Needs ComfyUI 0.34.0+, MiniMax H3 nodes in ComfyUI · Models: MiniMax H3 · [Repo](https://github.com/nikodemon80/comfyui-h3-motion-context) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/comfyui-h3-motion-context/)</sub>

<a name="neuralscreen"></a>
### #&#8288;56 [neuralscreen](https://github.com/perseval-blr/neuralscreen) <sub>score [65](../README.md#-how-we-rank "Score 65/100. Adoption: niche (17) · Freshness: active (100) · Maintenance: healthy (100) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.6k · custom license · Dec 2026</sub>

**Real-time neural rendering overlay for the Windows desktop.**

NeuralScreen applies NVIDIA DLSS 5 neural rendering to the entire Windows desktop or a selected window. It also offers DLSS 4.5 frame generation with ×2–×6 multipliers and records processed video with audio at 60 fps via NVENC. The README reports validation of both rendering and frame generation on an RTX 5070 Ti.

- **+** Captures a single window and follows it when it moves or resizes.
- **+** Split-screen comparison shows the original and processed image side by side.
- **+** Sends processed frames to OBS through Spout2.
- **−** True fullscreen games require switching to borderless or windowed mode.
- **−** Neural processing is capped at 2560×1440.
- **−** Frame generation fails on RTX 20 and 30 cards and can distort text.
- **−** HDR support is experimental, and recordings and Spout exports stay SDR.

<sub>GPU required · Needs Windows 11, NVIDIA RTX GPU, Latest NVIDIA driver · Models: DLSS 5 Default, DLSS 5 Natural, DLSS 5 Cinematic · [Repo](https://github.com/perseval-blr/neuralscreen) · [📖 Docs ↗](https://github.com/perseval-BLR/NeuralScreen/blob/main/docs/HDR.md) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/neuralscreen/)</sub>

<a name="mochi"></a>
### #&#8288;57 [mochi](https://github.com/genmoai/mochi) <sub>score [64](../README.md#-how-we-rank "Score 64/100. Adoption: popular (50) · Freshness: active (100) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.8k · Apache-2.0 · Oct 2026</sub>

**10B-parameter text-to-video diffusion model with inference code and LoRA trainer.**

Mochi 1 is Genmo's open-weight text-to-video model, a 10B AsymmDiT diffusion transformer paired with a 362M AsymmVAE and a T5-XXL text encoder. The repo provides a Gradio UI, a CLI, a Python pipeline API, and a LoRA fine-tuning trainer. Output is 480p, and the native implementation needs about 60GB VRAM on a single GPU.

- **+** Apache-2.0 weights, with the 10B DiT and VAE both released
- **+** Ships Gradio UI, CLI and a composable Python pipeline API
- **+** LoRA fine-tuning on a single H100 or A100 80GB
- **+** Supports multi-GPU context parallel inference as well as single GPU
- **−** Needs about 60GB VRAM on one GPU; H100 recommended
- **−** Generates 480p only, with warping on extreme motion
- **−** Weak on animated content; tuned for photorealistic styles
- **−** README says GPU inference and fine-tuning still need qualification before deployment

<sub>GPU required · Needs FFmpeg, uv, Python 3.11, T5-XXL text encoder · Models: Mochi 1 preview (AsymmDiT 10B, safetensors), AsymmVAE, LoRA safetensors · [Repo](https://github.com/genmoai/mochi) · [▶️ Demo ↗](https://www.genmo.ai/play) · [🌐 Site ↗](https://www.genmo.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/mochi/)</sub>

<a name="dlss5-visual-enhancer"></a>
### #&#8288;58 [dlss5-visual-enhancer](https://github.com/merserk/dlss5-visual-enhancer) <sub>score [64](../README.md#-how-we-rank "Score 64/100. Adoption: known (32) · Freshness: active (100) · Maintenance: healthy (82) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.3k · custom license · Jan 2027</sub>

**Windows app for AI image and video enhancement with DLSS and upscaling.**

Visual Enhancer is a Windows desktop app with a reorderable pipeline for images and video: AI denoising, deblurring, DLSS Super Resolution, Ray Reconstruction, RTX Video, AI upscaling, ReShade presets, LUT grading, sharpening and grain. Video adds DLSS and FSR frame generation and SDR-to-HDR conversion. A VE_CLI.exe tool shares the same engines. Only selected source code is published, under a custom license.

- **+** Separate image and video pipelines with drag-to-reorder stages
- **+** AI upscaling runs on NVIDIA CUDA, Intel XPU or AMD ROCm/HIP GPUs
- **+** VE_CLI.exe supports batch and scripted use with JSON output and dry runs
- **+** Wide export support: JPEG XL, AV1, H.265, ProRes, 10-bit HDR
- **−** Windows 11 only; no Linux or macOS build
- **−** Only selected source is published; some build components are missing
- **−** Custom Merserk Source License restricts redistribution and modified builds
- **−** DLSS features need RTX hardware; DLSS frame generation needs RTX 40 or 50

<sub>GPU required · Needs Windows 11 64-bit, NVIDIA RTX GPU and driver for DLSS and RTX features, Vulkan-capable GPU driver, DirectX 12 GPU for FSR and ReShade AI depth · Models: VisionNext, RazorNext, PeakMagnetar, OptiPulsar, ClearMagnetar · [Repo](https://github.com/merserk/dlss5-visual-enhancer) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/dlss5-visual-enhancer/)</sub>

<a name="freefield"></a>
### #&#8288;59 [freefield](https://github.com/neuregex/freefield) <sub>score [63](../README.md#-how-we-rank "Score 63/100. Adoption: known (37) · Freshness: active (100) · Maintenance: fair (74) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.6k · MIT · Dec 2026</sub>

**Higgsfield-style image, video and audio studio built on ComfyUI workflows.**

Freefield is a web studio that rebuilds Higgsfield's image, video, VFX and audio apps as ComfyUI workflows on open-weight models. Each app is a folder with an app.json manifest and an API-format workflow, and the UI, runner, model downloads and VRAM map are generated from those manifests. It runs on Modal, a rented RunPod or Vast.ai GPU, or a local NVIDIA card.

- **+** No per-app code: UI, runner, downloads and tests derive from each app's app.json
- **+** Every model is a downloadable open-weights file, with repo, size and license listed
- **+** Examples come from real GPU lab runs, shown with time and peak VRAM
- **+** One-line launchers for Windows and Linux, plus RunPod and Vast.ai templates
- **−** Needs an NVIDIA GPU with CUDA 13; 24 GB VRAM for most apps
- **−** Several apps (cinema-video, h3-video, dub, reshoot) need Modal or a 48 GB card
- **−** Default packs download 22.9 GB; first run is slow with Docker's disk on a hard disk
- **−** Lab GPU runs were done on Modal (L40S, H100), not on consumer cards

<sub>GPU required · Docker · Needs ComfyUI, Docker, NVIDIA Container Toolkit, Modal, RunPod or Vast.ai (optional), Hugging Face token · Models: FLUX 3 Image Klein, LTX-2.5, Wan 2.1/2.2, Qwen Image Edit 2509, Krea 2 Turbo · [Repo](https://github.com/neuregex/freefield) · [▶️ Demo ↗](https://youtu.be/N7mv2v3Txeo) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/freefield/)</sub>

<a name="diffsynth-studio"></a>
### #&#8288;60 [diffsynth-studio](https://github.com/modelscope/diffsynth-studio) <sub>score [62](../README.md#-how-we-rank "Score 62/100. Adoption: widely used (84) · Freshness: active (81) · Maintenance: patchy (41) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 14k · Apache-2.0 · Dec 2026</sub>

**Python engine for running and training diffusion image, video and audio models.**

DiffSynth-Studio is a Python framework from the ModelScope community for inference and training of diffusion models covering image, video, audio and image-quality metric models. It schedules weights across disk, RAM and VRAM so large models fit on small GPUs, supports NF4/INT8 and EntroPack quantization, and covers LoRA, full and split training. Multi-GPU parallel inference works for most models.

- **+** Disk/RAM/VRAM scheduling lets low-VRAM consumer GPUs run large models
- **+** Most models that support inference also support LoRA or full training
- **+** Quantization via bitsandbytes, torchao, comfy-kitchen and EntroPack, with pre-quantized weights
- **+** Adds new open models quickly, with docs and example scripts for each
- **−** Library and scripts only; ComfyUI and WebUI front-ends are separate repos
- **−** Two main maintainers; README says issue responses and new features are slow
- **−** Major rewrite dropped some old features; users must pin an older commit
- **−** Last tagged release is 2025-11-18, while commits continue on master

<sub>GPU optional · Needs PyTorch · Models: Qwen-Image, Z-Image, FLUX, Wan, LTX-2 · [Repo](https://github.com/modelscope/diffsynth-studio) · [▶️ Demo ↗](https://modelscope.cn/studios/DiffSynth-Studio/Diffusion-Templates) · [📖 Docs ↗](https://diffsynth-studio-doc.readthedocs.io/en/latest/README.html) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/diffsynth-studio/)</sub>

<a name="cadam"></a>
### #&#8288;61 [cadam](https://github.com/adam-cad/cadam) <sub>score [62](../README.md#-how-we-rank "Score 62/100. Adoption: popular (64) · Freshness: active (98) · Maintenance: patchy (44) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 5.6k · GPL-3.0 · Dec 2026</sub>

**Text-to-CAD web app that generates parametric OpenSCAD models.**

CADAM turns plain-language descriptions or reference images into parametric OpenSCAD code, compiles it in the browser with OpenSCAD WebAssembly, and previews the result with Three.js. Extracted parameters appear as sliders, so dimensions can change without another AI call. Models export as STL, SCAD or DXF. Self-hosting uses the Supabase CLI and a TanStack Start dev server with provider API keys.

- **+** Compiles OpenSCAD in the browser via WebAssembly, so no local CAD install is needed
- **+** Parameter sliders adjust dimensions without re-running the model
- **+** Exports STL, SCAD and DXF; bundles BOSL, BOSL2 and MCAD libraries
- **+** Repo includes benchmarks/ with prompts and source for 13 sample models
- **−** Local setup needs Supabase CLI, ngrok for webhooks, and several provider API keys
- **−** No Docker or compose files; setup is manual via npm and Supabase
- **−** Only hosted LLM APIs are listed; no local model support is documented
- **−** GPL-3.0 license limits embedding in closed-source products

<sub>no GPU · Needs Node.js 20.19+ or 22.12+, Supabase CLI, ngrok, Anthropic API key, OpenRouter API key, OpenAI API key, Google API key, FAL API key · Models: Anthropic Claude, OpenRouter, OpenAI, Google · port 3000 · [Repo](https://github.com/adam-cad/cadam) · [▶️ Demo ↗](https://adam.new/cadam) · [🌐 Site ↗](https://adam.new) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/cadam/)</sub>

<a name="wunjo-wladradchenko-ru"></a>
### #&#8288;62 [wunjo.wladradchenko.ru](https://github.com/wladradchenko/wunjo.wladradchenko.ru) <sub>score [62](../README.md#-how-we-rank "Score 62/100. Adoption: niche (7) · Freshness: active (100) · Maintenance: healthy (100) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.2k · GPL-3.0 · Dec 2026</sub>

**Desktop video editor built on Kdenlive, with MCP server and Python plugins.**

Wunjo Make v3 is a C++/Qt 6 nonlinear video editor forked from Kdenlive, using MLT and FFmpeg. It ships an MCP server so external agents such as Claude Code, Cursor or Codex can drive the timeline. AI features (face swap, Live Portrait, voice cloning, voice separation, cut finding) are installable Python plugins; Whisper and SAM are built in.

- **+** Multi-track timeline, keyframes, colour correction and FFmpeg rendering inherited from Kdenlive
- **+** MCP server needs only Python; no local model required to drive the editor from an agent
- **+** AI tools are isolated Python plugins installed from archives; custom plugins are supported
- **+** Plugins can run on CPU without a GPU, or call remote APIs
- **−** No Docker; Linux build is a Flatpak compiled from source, needing about 30 GB scratch space
- **−** Windows and macOS installers are built with KDE Craft; signed installers are listed as coming soon
- **−** v3 has fewer features than v2; the Lip Sync plugin is marked soon
- **−** Local model plugin needs 8GB VRAM and CUDA 12.x; CPU runs are several times slower

<sub>GPU optional · Needs Qt 6, KDE Frameworks 6, MLT, FFmpeg, Flatpak (Linux build), Python (plugins, MCP server) · Models: Qwen 3.5 (local plugin), Whisper, SAM, LivePortrait · [Repo](https://github.com/wladradchenko/wunjo.wladradchenko.ru) · [📖 Docs ↗](https://docs.wunjo.online) · [🌐 Site ↗](https://wunjo.online) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/wunjo-wladradchenko-ru/)</sub>

<a name="manga-image-translator"></a>
### #&#8288;63 [manga-image-translator](https://github.com/zyddnys/manga-image-translator) <sub>score [61](../README.md#-how-we-rank "Score 61/100. Adoption: popular (78) · Freshness: recent (70) · Maintenance: fair (54) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 11k · GPL-3.0 · Dec 2026</sub>

**In-place text translation for manga and other images.**

Manga/Image Translator detects and reads text, removes it with inpainting, and typesets the translation in the original image. It focuses on Japanese and also supports Simplified and Traditional Chinese, English, and 20 other languages. Process files or folders through the batch CLI, web UI, or API.

- **+** Runs on CPU with optional CUDA or Apple Metal acceleration.
- **+** Supports offline translation with Sugoi for Japanese to English.
- **+** Exports inpainted images and original references for manual typesetting.
- **−** The Docker image is about 15 GB.
- **−** Command-line machine translation post-editing is Linux-only.
- **−** Pip installation requires Python 3.12 or later, Git, and a C++ compiler.

<sub>GPU optional · Docker + Compose · Needs Python 3.12+ (pip install), Git (pip install), C++ compiler (pip install), PyTorch · Models: Sugoi, Sakura, lama_large, mc2 · port 8000 · [Repo](https://github.com/zyddnys/manga-image-translator) · [▶️ Demo ↗](https://touhou.ai/imgtrans/) · [📖 Docs ↗](https://cfbed.1314883.xyz/file/1741386061808_FastAPI%20-%20Swagger%20UI.html) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/manga-image-translator/)</sub>

<a name="anr"></a>
### #&#8288;64 [anr](https://github.com/apex-compute/anr) <sub>score [61](../README.md#-how-we-rank "Score 61/100. Adoption: popular (52) · Freshness: active (100) · Maintenance: healthy (85) · Agent-ready: none (0) (each out of 100, weighted). Penalty: no license. Click for how we rank.") · ⭐ 3.9k · no license · Dec 2026</sub>

**Neural frame generation for games on NVIDIA, AMD and Intel GPUs.**

Apex Neural Rendering (ANR) is a frame generation mod for games, installed through OptiScaler on Windows, Linux and Steam Deck (Proton). The repository also holds nr-record, which losslessly records a game's frame generation inputs. You can replay a recording through ANR FG or DLSS-G and compare the results in a viewer. Upscaling and ray reconstruction are not yet in beta, and the ANR source is not published.

- **+** Supports GeForce RTX 20-50 and GTX 16, Radeon RX 5000-9000, Steam Deck and Intel Arc
- **+** Scripted installers and uninstallers for Windows (install.cmd) and Linux/Proton (install.sh)
- **+** nr-record replays the same game inputs through ANR FG and DLSS-G for side-by-side comparison
- **+** nr-record source is in the repo, with Bazel build commands
- **−** ANR FG source code is listed as coming soon; only binaries and nr-record are available
- **−** No license is declared in the repository
- **−** Frame generation is beta; super resolution and ray reconstruction are not yet released
- **−** Recordings are large: about 26 MB per frame at 3840x2160

<sub>GPU required · Needs OptiScaler, ffmpeg, ffprobe, Bazel (to build), Proton (Linux) · [Repo](https://github.com/apex-compute/anr) · [🌐 Site ↗](https://apexcompute.com/neural-rendering) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/anr/)</sub>

<a name="cinecode"></a>
### #&#8288;65 [cinecode](https://github.com/sarpstar/cinecode) <sub>score [61](../README.md#-how-we-rank "Score 61/100. Adoption: popular (52) · Freshness: active (100) · Maintenance: patchy (41) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.8k · MIT · Dec 2026</sub>

**Claude Code skill that makes finished MP4 films from code.**

cinecode is a skill kit for Claude Code or Cursor. The coding agent writes the script, builds each frame in code (Canvas 2D or three.js rendered in headless Chrome), designs audio with Web Audio and ffmpeg, and outputs an MP4. A quick mode makes single-file films up to about 3 minutes; a staged film mode handles longer work, alongside ad, explainer and music-video workflows.

- **+** Runs locally with no paid service; outside voiceover is optional (Gemini key, ElevenLabs, free Turkish voices)
- **+** Quick single-file mode, or approval-gated film mode for 10+ minute videos
- **+** Built-in checks and tools: -14 LUFS mastering, hook check, per-scene loudness, 9:16/1:1/16:9 exports
- **+** Supports music-video beat grids, footage editing from Whisper transcripts, and reference-style analysis
- **−** Requires Claude Code or Cursor; plain claude.ai chat cannot run it
- **−** Longer films take more time and usage; film mode needs several GB of disk per film
- **−** A full film on Windows has not been tested end to end, per the README
- **−** Main README is in Turkish; English, Chinese and Japanese versions are separate files

<sub>GPU required · Needs Claude Code or Cursor, Node.js 22+, Python 3.9+, ffmpeg, Google Chrome, Chromium or Edge, Gemini API key (optional), ElevenLabs (optional), Whisper (optional, footage editing) · Models: Claude Code, Cursor, Gemini TTS, ElevenLabs, EMA Lightning · [Repo](https://github.com/sarpstar/cinecode) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/cinecode/)</sub>

<a name="reelmimic"></a>
### #&#8288;66 [reelmimic](https://github.com/edenfunf/reelmimic) <sub>score [61](../README.md#-how-we-rank "Score 61/100. Adoption: niche (28) · Freshness: active (100) · Maintenance: patchy (45) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.2k · MIT · Dec 2026</sub>

**Turns a reference video into a new 2D animated video in the same style.**

ReelMimic analyzes a reference video (file, phone recording or YouTube link) for shot lengths, BPM, transitions, colors, framing and camera moves, then drafts a storyboard plan for approval. After approval, up to 6 Claude Code or Codex agents build the shots in parallel, and each shot is reviewed by a separate agent. It runs locally as a web app on port 4318 and renders 2D animation only.

- **+** Separate reviewer agent checks each shot; fixes require before/after screenshots
- **+** Plan, storyboard and style frames are shown for approval before rendering starts
- **+** Seven 2D engines, and new styles are added as one Markdown file each
- **+** Paused jobs after a usage limit can resume where they stopped
- **−** A 30–60 second video takes about 1–3.5 hours after plan approval
- **−** Consumes your Claude Code or Codex plan usage; no local model option
- **−** 2D animation only; no live-action or real people
- **−** Mostly tested on Windows; five of seven engines have had little real-world use

<sub>no GPU · Needs Node.js 22.18+, Python 3.10+, FFmpeg, Chrome, Claude Code or Codex CLI · Models: Claude Code, Codex CLI · port 4318 · [Repo](https://github.com/edenfunf/reelmimic) · [📖 Docs ↗](https://github.com/edenfunf/reelmimic/blob/main/docs/ARCHITECTURE.md) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/reelmimic/)</sub>

<a name="hunyuanvideo"></a>
### #&#8288;67 [hunyuanvideo](https://github.com/tencent-hunyuan/hunyuanvideo) <sub>score [60](../README.md#-how-we-rank "Score 60/100. Adoption: widely used (82) · Freshness: active (100) · Maintenance: weak (20) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 13k · custom license · Oct 2026</sub>

**Text-to-video diffusion model with PyTorch inference code and weights.**

Tencent's 13B-parameter text-to-video model, released with PyTorch model definitions, pretrained weights and inference code. It uses a dual-stream to single-stream transformer, an MLLM text encoder and a causal 3D VAE. The repo includes a Gradio demo, xDiT multi-GPU parallel inference, FP8 weights and a prompt-rewrite model.

- **+** Open weights plus inference code, with Diffusers and ComfyUI integrations
- **+** FP8 weights and xDiT sequence-parallel inference for multi-GPU speedup
- **+** Includes Gradio web demo and prompt-rewrite model with Normal and Master modes
- **+** Active ecosystem of community accelerators, GGUF quantizations and LoRAs
- **−** Needs 45GB GPU memory at 544x960, 60GB at 720x1280 for 129 frames
- **−** NVIDIA CUDA only; tested on Linux only
- **−** License is not a standard SPDX identifier (NOASSERTION); check terms before use
- **−** Tencent has since released HunyuanVideo-1.5, a newer successor model

<sub>GPU required · Needs PyTorch 2.7.1, CUDA 11.8 or 12.6, flash-attention 2.8.3, xfuser 0.4.0, conda · Models: HunyuanVideo T2V (13B), FP8 weights, Diffusers, HunyuanVideo-PromptRewrite · [Repo](https://github.com/tencent-hunyuan/hunyuanvideo) · [📖 Docs ↗](https://huggingface.co/docs/diffusers/main/api/pipelines/hunyuan_video) · [🌐 Site ↗](https://aivideo.hunyuan.tencent.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/hunyuanvideo/)</sub>

<a name="viseron"></a>
### #&#8288;68 [viseron](https://github.com/roflcoopter/viseron) <sub>score [59](../README.md#-how-we-rank "Score 59/100. Adoption: popular (51) · Freshness: active (100) · Maintenance: patchy (47) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.8k · MIT · Dec 2026</sub>

**Local-only NVR with object, motion and face detection for IP cameras.**

Viseron is a self-hosted network video recorder with computer vision features: object detection, motion detection and face recognition. It is configured through a built-in web interface, and its functionality is split into components listed in a Component Explorer. The README states it runs locally only and is started as a Docker container.

- **+** Runs locally only, so camera footage stays on your own host
- **+** Configuration file is editable from the built-in web interface
- **+** Modular components, with a searchable Component Explorer in the docs
- **+** MIT licensed Python project with an active Discord community
- **−** README gives no hardware, RAM or GPU guidance
- **−** README lists no supported detection models or camera protocols
- **−** Configuration is component-based and has a learning curve
- **−** Support is mainly handled through Discord rather than documented guides

<sub>Docker · Needs Docker · [Repo](https://github.com/roflcoopter/viseron) · [📖 Docs ↗](https://viseron.netlify.app) · [🌐 Site ↗](https://viseron.netlify.app) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/viseron/)</sub>

<a name="qualityscaler"></a>
### #&#8288;69 [qualityscaler](https://github.com/djdefrag/qualityscaler) <sub>score [59](../README.md#-how-we-rank "Score 59/100. Adoption: known (46) · Freshness: active (100) · Maintenance: fair (51) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.3k · MIT · Dec 2026</sub>

**Offline AI upscaler for images and video.**

QualityScaler upscales and denoises photos and videos on Windows 10 and 11. It runs ONNX models locally through DirectML, takes formats such as HEIC, WebP, MP4 and MKV, and supports hardware video encoding through NVENC, AMF and QSV.

- **+** Automatically tiles images to work within available VRAM.
- **+** Supports multiple GPUs and lets you stop and resume video upscaling.
- **+** Can blend the original with the upscaled result.
- **−** Runs only on Windows 10 and 11.
- **−** Requires a DirectX 12 GPU with at least 4 GB of VRAM.
- **−** Running from source requires separate downloads for model files and ffmpeg.exe.

<sub>RAM ≥ 8 GB · GPU required · Needs Python, FFmpeg · Models: ONNX, BSRGAN, SRVGGNetCompact · [Repo](https://github.com/djdefrag/qualityscaler) · [🌐 Site ↗](https://jangystudio.itch.io/qualityscaler) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/qualityscaler/)</sub>

<a name="comfyui-rmbg"></a>
### #&#8288;70 [comfyui-rmbg](https://github.com/1038lab/comfyui-rmbg) <sub>score [59](../README.md#-how-we-rank "Score 59/100. Adoption: known (33) · Freshness: active (100) · Maintenance: fair (63) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.3k · GPL-3.0 · Dec 2026</sub>

**ComfyUI custom nodes for background removal and prompt-based segmentation.**

ComfyUI-RMBG adds nodes to ComfyUI for background removal, matting and text-prompted segmentation of objects, faces, clothing and fashion items. It wraps models such as RMBG-2.0, BiRefNet, BEN2, INSPYRENET, SAM/SAM2/SAM3, Florence-2, YOLO and GroundingDINO, and also ships image and mask utility nodes. Most weights download to ComfyUI/models/RMBG on first use; some must be fetched manually.

- **+** Covers many matting and segmentation models behind one set of ComfyUI nodes
- **+** unload_model toggle on all nodes releases GPU VRAM immediately
- **+** Supports Apple Silicon (MPS) acceleration as of v3.2.0
- **+** Installable through ComfyUI-Manager, git clone or comfy-cli
- **−** VRMBG-3.0 and some models need manual download due to license terms
- **−** YOLO nodes need ultralytics installed separately with --no-deps
- **−** Requires a ComfyUI install; not usable standalone
- **−** GPL-3.0 license may constrain bundling into proprietary tools

<sub>GPU optional · Needs ComfyUI, PyTorch, transformers, ultralytics (optional, for YOLO) · Models: RMBG-2.0, VRMBG-3.0, BiRefNet, BEN, BEN2 · [Repo](https://github.com/1038lab/comfyui-rmbg) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/comfyui-rmbg/)</sub>

<a name="wan2-2"></a>
### #&#8288;71 [wan2.2](https://github.com/wan-video/wan2.2) <sub>score [57](../README.md#-how-we-rank "Score 57/100. Adoption: widely used (90) · Freshness: active (95) · Maintenance: weak (5) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 22k · Apache-2.0 · Sep 2026</sub>

**Open-weight video generation models for text, image, speech and animation.**

Wan2.2 is Alibaba's video diffusion model family with a generate.py CLI for text-to-video, image-to-video, speech-to-video and character animation. It ships a MoE A14B pair for 480P/720P and a 5B TI2V model at 720P/24fps with a 16x16x4 compression VAE. Weights are on Hugging Face and ModelScope, and multi-GPU inference uses FSDP with DeepSpeed Ulysses.

- **+** Covers T2V, I2V, TI2V, speech-to-video and character animation in one repo
- **+** TI2V-5B runs 720P at 24fps on a single 24GB GPU such as an RTX 4090
- **+** Multi-GPU inference with FSDP and DeepSpeed Ulysses is included
- **+** Integrated into ComfyUI and Diffusers, with weights on Hugging Face and ModelScope
- **−** A14B single-GPU inference needs at least 80GB VRAM
- **−** CLI scripts only; no built-in web UI or server
- **−** Prompt extension needs a Dashscope API key or a local Qwen model
- **−** Requires torch >= 2.4.0 and flash_attn, which can fail to install

<sub>GPU required · Needs PyTorch >= 2.4.0, flash_attn, Dashscope API (optional, prompt extension), CosyVoice (optional, speech-to-video TTS) · Models: Wan2.2-T2V-A14B, Wan2.2-I2V-A14B, Wan2.2-TI2V-5B, Wan2.2-S2V-14B, Wan2.2-Animate-14B · [Repo](https://github.com/wan-video/wan2.2) · [▶️ Demo ↗](https://huggingface.co/spaces/Wan-AI/Wan-2.2-5B) · [📖 Docs ↗](https://alidocs.dingtalk.com/i/nodes/EpGBa2Lm8aZxe5myC99MelA2WgN7R35y) · [🌐 Site ↗](https://wan.video) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/wan2-2/)</sub>

<a name="html-video"></a>
### #&#8288;72 [html-video](https://github.com/nexu-io/html-video) <sub>score [57](../README.md#-how-we-rank "Score 57/100. Adoption: popular (62) · Freshness: active (100) · Maintenance: weak (16) · Agent-ready: minimal (40) (each out of 100, weighted). Click for how we rank.") · ⭐ 5.1k · Apache-2.0 · Dec 2026</sub>

**Turns prompts, articles or repos into MP4 videos via a local coding agent.**

html-video has a local coding agent write a storyboard and one animated HTML frame per scene. Each frame is recorded in headless Chromium and the frames are concatenated into an MP4 with ffmpeg (libx264). It ships a browser studio on port 3071, a CLI, 21 license-tagged templates, and optional MiniMax music and narration. Only the Hyperframes engine is implemented; Remotion, Motion Canvas and Revideo adapters are planned.

- **+** Renders MP4 locally with headless Chromium and ffmpeg; no per-render fees
- **+** Supports 14 agent backends, auto-detected on PATH, plus the Anthropic API
- **+** Builds multi-scene videos from a URL or GitHub repo fetched server-side
- **+** Templates carry YAML manifests with SPDX license and attribution flags
- **−** Only the Hyperframes engine works; other engine adapters are roadmap items
- **−** Needs Node 20+, pnpm 9+, ffmpeg and Playwright Chromium installed manually
- **−** Soundtrack requires a MiniMax API key from a third-party service
- **−** No release published and no Docker setup; build from source with pnpm

<sub>no GPU · Needs Node.js 20+, pnpm 9+, ffmpeg, Chromium (Playwright), a coding agent CLI or Anthropic API key, MiniMax API key (optional) · Models: Claude Code, Codex CLI, Gemini CLI, Cursor Agent, Qwen Code · port 3071 · [Repo](https://github.com/nexu-io/html-video) · [🌐 Site ↗](https://open-design.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/html-video/)</sub>

<a name="vane-gpt-image-skills"></a>
### #&#8288;73 [vane-gpt-image-skills](https://github.com/vaneai888/vane-gpt-image-skills) <sub>score [57](../README.md#-how-we-rank "Score 57/100. Adoption: known (42) · Freshness: active (100) · Maintenance: fair (50) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.0k · MIT · Dec 2026</sub>

**Codex skills for making animated stickers, posters and covers.**

Seven Codex skills use GPT Image 2.6 to turn photos into animated GIF sticker packs and book scenes into movie posters. The collection also covers pet portraits, WeChat red packet covers and Xiaohongshu post graphics.

- **+** Sticker packs default to 16 images and offer 12 styles and 6 themes.
- **+** The movie poster skill includes 36 layouts with Chinese and English previews.
- **+** The photo cover skill offers 99 numbered styles.
- **−** Image workflows require a Codex environment that can read reference images and generate images.
- **−** The nine-image pet portrait preview requires a separate generation for each individual portrait.

<sub>Needs Codex, Python 3 · Models: GPT Image 2.6 · [Repo](https://github.com/vaneai888/vane-gpt-image-skills) · [📖 Docs ↗](https://github.com/VaneAi888/vane-gpt-image-skills/blob/309f86f58f6b953afda22650ed9726dc1a5344c5/docs/installation.md) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/vane-gpt-image-skills/)</sub>

<a name="fast-stable-diffusion"></a>
### #&#8288;74 [fast-stable-diffusion](https://github.com/thelastben/fast-stable-diffusion) <sub>score [56](../README.md#-how-we-rank "Score 56/100. Adoption: popular (72) · Freshness: active (100) · Maintenance: weak (15) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 7.9k · custom license · Dec 2026</sub>

**Google Colab notebooks for running ComfyUI, AUTOMATIC1111 and DreamBooth.**

Three Jupyter notebooks that launch ComfyUI, AUTOMATIC1111 and a DreamBooth fine-tuning workflow on Google Colab. The README is only badges and links, so it gives no setup steps, model list or requirements. The author also advertises a paid Flux and SDXL trainer via X.

- **+** Separate Colab notebooks for ComfyUI, AUTOMATIC1111 and DreamBooth
- **+** MIT license
- **+** No local GPU needed, since the notebooks target Google Colab
- **−** README has no usage instructions, requirements or supported model list
- **−** Tied to Google Colab; no local or Docker setup documented
- **−** No releases; last commit 2025-11-29
- **−** Advanced Flux and SDXL trainers are sold separately, not in this repo

<sub>Needs Google Colab · Models: Stable Diffusion · [Repo](https://github.com/thelastben/fast-stable-diffusion) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/fast-stable-diffusion/)</sub>

<a name="was-node-suite-comfyui"></a>
### #&#8288;75 [was-node-suite-comfyui](https://github.com/wasasquatch/was-node-suite-comfyui) <sub>score [56](../README.md#-how-we-rank "Score 56/100. Adoption: niche (26) · Freshness: active (100) · Maintenance: fair (61) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.0k · MIT · Dec 2026</sub>

**ComfyUI custom node pack with 723 nodes for images, masks, text and logic.**

WAS Node Suite v3 adds 723 nodes to ComfyUI covering image filters, colour and LUTs, masking, layers, text and prompts, logic and flow, audio, animation and Three.js scenes. An optional Llama-Index group exposes models, loaders, indexes, vector stores, retrievers and agents as nodes. The core pack installs no packages and makes no outbound requests by default.

- **+** Installs with a git clone; the core pack needs no pip packages
- **+** Outbound requests and weight downloads are off by default
- **+** 26 config.yaml feature groups switch node sets on or off
- **+** Optional Llama-Index nodes support LanceDB, FAISS, Postgres and Chroma stores
- **−** Should not be installed via ComfyUI Manager; it can silently downgrade the pack
- **−** Requires ComfyUI 0.14.0 or newer and Python 3.10+
- **−** v3 changes some node results and removes five v2 nodes with no replacement
- **−** 723 nodes across 72 categories makes the Add Node menu large to browse

<sub>GPU optional · Needs ComfyUI 0.14.0+, Python 3.10+ · Models: GGUF, Hugging Face folders, Ollama, hosted providers · [Repo](https://github.com/wasasquatch/was-node-suite-comfyui) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/was-node-suite-comfyui/)</sub>

<a name="watermark-removal"></a>
### #&#8288;76 [watermark-removal](https://github.com/zuruoke/watermark-removal) <sub>score [55](../README.md#-how-we-rank "Score 55/100. Adoption: popular (63) · Freshness: active (97) · Maintenance: weak (23) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 5.2k · MIT · Oct 2026</sub>

**Command-line watermark remover using TensorFlow image inpainting.**

Removes watermarks from single images with a deep inpainting model based on Contextual Attention and Gated Convolution. It runs as a Python CLI (main.py) or a Docker image, taking an input image, an output path, a checkpoint directory and a --watermark_type flag (the example uses istock). Pretrained weights are downloaded manually from Google Drive.

- **+** Dockerfile bundles the TensorFlow 1.15 environment, avoiding a manual legacy install
- **+** Built on published inpainting methods: Contextual Attention (CVPR 2018) and Gated Convolution (ICCV 2019)
- **+** Simple CLI: one image in, one image out, with a checkpoint directory flag
- **−** Pinned to TensorFlow 1.15.0 and neuralgym, which are long out of date
- **−** The Google Colab route is labelled broken in the README
- **−** Pretrained model must be fetched manually from a Google Drive folder
- **−** Only the istock watermark type is shown; other types are undocumented

<sub>Docker · Needs TensorFlow 1.15.0, neuralgym, Docker, Pretrained checkpoint (Google Drive) · Models: Contextual Attention inpainting, Gated Convolution inpainting · [Repo](https://github.com/zuruoke/watermark-removal) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/watermark-removal/)</sub>

<a name="openjutsu"></a>
### #&#8288;77 [openjutsu](https://github.com/d3voz/openjutsu) <sub>score [55](../README.md#-how-we-rank "Score 55/100. Adoption: known (43) · Freshness: active (100) · Maintenance: patchy (40) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.0k · MIT · Oct 2026</sub>

**Next.js front end for swapping characters and objects in video via ComfyUI.**

Openjutsu replaces the main person in a video with a character from a photo, or edits hair, clothes and objects, while keeping camera, cuts, motion and soundtrack. It is a small Next.js app over ComfyUI workflows that use MiniMax H3 for video, SAM 3.1 for tracking and Qwen3-VL 8B for describing frames. Modes include simple and multi-person swap, object change/remove/add, picture-based relighting, face fixing and colour grading.

- **+** Covers single and multi-person swap, object edit, face fix and colour grading in one UI
- **+** Check mask previews SAM tracking in about a minute before a full render
- **+** Pre-flight check lists missing custom nodes and model files with destinations
- **+** Runs on open weights locally; tested on a 16 GB RTX 4060 Ti
- **−** Needs about a dozen ComfyUI custom node packs plus many large model files
- **−** Slow: a 6 s clip at 480p takes about 6-13 minutes on a 4060 Ti
- **−** Mirrors and reflections do not work; the original person leaks into the result
- **−** Requires ComfyUI 0.41.2+, an NVIDIA GPU and 64 GB RAM in the tested setup

<sub>RAM ≥ 64 GB · GPU required · Needs ComfyUI 0.41.2+, comfy-api-proxy 0.1.6, Node.js 22.6+, Python, ComfyUI custom node packs (SolarRenderer, KJNodes, VideoHelperSuite, comfyui-h3-oneclick-swap and others) · Models: MiniMax H3, SAM 3.1, Qwen3-VL 8B INT8, Qwen3-VL 4B FP8, Gemma 4 E2B INT8 · port 3000 · [Repo](https://github.com/d3voz/openjutsu) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/openjutsu/)</sub>

<a name="moss-image"></a>
### #&#8288;78 [moss-image](https://github.com/openmoss/moss-image) <sub>score [54](../README.md#-how-we-rank "Score 54/100. Adoption: known (48) · Freshness: active (100) · Maintenance: patchy (33) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.4k · Apache-2.0 · Dec 2026</sub>

**5B text-to-image diffusion model with layout control and text rendering.**

MOSS-Image provides the Base and SFT text-to-image models plus a Diffusers pipeline, a Gradio app and a ComfyUI plugin. It accepts prompts up to 4K tokens and JSON layouts with bounding boxes to place text and objects. Memory modes allow generation with about 3.65 GiB of GPU memory at 1024×1024, at the cost of 14 GiB system RAM.

- **+** JSON layout input places text and objects by bounding box
- **+** Low-memory profile peaks at 3.65 GiB GPU for 1024×1024, 50 steps
- **+** Day-0 support in SGLang, vLLM-Omni and native ComfyUI
- **+** Community LoRA training, DMD distillation and a C++/CUDA engine exist
- **−** Low-memory mode needs about 14 GiB system RAM and an SSD
- **−** Default sampling is 50 steps; the 8-step distillation is community-made
- **−** Apple Silicon support has documented limitations, tested only on M1 Max 32GB
- **−** Compile DiT is unavailable in Sequential and Low memory modes

<sub>RAM ≥ 14 GB · GPU optional · Needs PyTorch, Diffusers, Gradio, ComfyUI · Models: MOSS-Image-Base, MOSS-Image-SFT, Diffusers, ComfyUI format · [Repo](https://github.com/openmoss/moss-image) · [▶️ Demo ↗](https://huggingface.co/spaces/OpenMOSS-Team/MOSS-Image) · [📖 Docs ↗](https://github.com/OpenMOSS/MOSS-Image/blob/main/USERGUIDE.md) · [🌐 Site ↗](https://openmoss.github.io/MOSS-Image/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/moss-image/)</sub>

<a name="digital-human-koubo"></a>
### #&#8288;79 [digital-human-koubo](https://github.com/andyhuo520/digital-human-koubo) <sub>score [54](../README.md#-how-we-rank "Score 54/100. Adoption: known (36) · Freshness: active (100) · Maintenance: patchy (44) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.5k · MIT · Oct 2026</sub>

**Agent skill that turns a photo and a prompt into a talking-head video.**

An Agent Skill (SKILL.md plus Python, shell and Remotion scripts) that drives an AI agent through script writing, lip-synced presenter clips via Renoise MCP (Grok Video 1.5), whisper QA, voice unification and Remotion editing. It ships five editing templates and 48 packaging components, and adds a cover as the first frame. Generation is paid through Renoise credits, and the agent quotes the cost before batching.

- **+** Cost quote and first-segment approval before batch generation
- **+** Whisper back-check and frame inspection catch wrong words and burned-in subtitles
- **+** Fixed presenter in persona.json keeps the same face across videos
- **+** Five Remotion style templates with 48 named packaging components, 9:16 adaptive
- **−** Video generation requires a Renoise account and paid credits
- **−** Text-behind-presenter effect needs macOS Apple Vision
- **−** Needs an agent that loads skills, connects MCP and runs local commands
- **−** Swapping in a different voice leaves about 100 ms lip offset

<sub>no GPU · Needs Renoise MCP (renoise.ai account, credits), ffmpeg, Python 3 with numpy and Pillow, Node.js 18+ (Remotion), whisper.cpp with ggml-medium-q5_0 model, Playwright + Chromium, Xiaomi MiMo TTS API (optional) · Models: Grok Video 1.5, Wan 3.0, OmniHuman, GPT Image 2.5, Xiaomi MiMo TTS · [Repo](https://github.com/andyhuo520/digital-human-koubo) · [▶️ Demo ↗](https://github.com/andyhuo520/digital-human-koubo/releases/download/v1.0.0/workbuddy-live-ad.mp4) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/digital-human-koubo/)</sub>

<a name="3d-ken-burns"></a>
### #&#8288;80 [3d-ken-burns](https://github.com/sniklaus/3d-ken-burns) <sub>score [53](../README.md#-how-we-rank "Score 53/100. Adoption: niche (17) · Freshness: active (100) · Maintenance: fair (58) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.6k · custom license · Nov 2026</sub>

**Turns a single still image into a 3D camera-move video via depth estimation.**

Reference PyTorch implementation of the paper "3D Ken Burns Effect from a Single Image" (Adobe Research). It estimates depth for one input image and renders a virtual camera scan and zoom with motion parallax, either automatically through autozoom.py or through a local web interface for editing the camera path. It also includes depth benchmark scripts (iBims, NYU) and a synthetic dataset with camera poses.

- **+** One CLI command turns an image into an mp4 automatically
- **+** Local web interface on port 8080 for adjusting the camera path
- **+** Standalone depth estimation script plus iBims and NYU benchmark scripts
- **+** Publishes a synthetic dataset (color, depth, normals) and recovered camera poses
- **−** CC BY-NC-SA 4.0 license: non-commercial use only
- **−** Needs CUDA and CuPy; custom CUDA kernels rule out CPU-only machines
- **−** Research reference code; depthestim.py output skips the depth adjustment step
- **−** Dataset has over- or under-exposed samples; not all poses recovered reliably

<sub>GPU required · Needs PyTorch, CuPy, CUDA_HOME, moviepy · Models: depth estimation network from the paper · port 8080 · [Repo](https://github.com/sniklaus/3d-ken-burns) · [▶️ Demo ↗](https://replicate.com/sniklaus/3d-ken-burns) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/3d-ken-burns/)</sub>

<a name="code2video"></a>
### #&#8288;81 [code2video](https://github.com/showlab/code2video) <sub>score [52](../README.md#-how-we-rank "Score 52/100. Adoption: known (39) · Freshness: active (100) · Maintenance: patchy (36) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.7k · MIT · Dec 2026</sub>

**Generates Manim educational videos from a topic using planner, coder and critic agents.**

Code2Video takes a knowledge point such as "Linear transformations and matrices" and produces an explainer video by having LLM agents write executable Manim code. A Planner expands the storyboard, a Coder synthesizes and debugs the code, and a Critic uses a vision-language model to refine layout. It ships with the MMMC benchmark of 117 topics and evaluation scripts.

- **+** Renders from Manim code, so output is editable and reproducible rather than pixel-generated
- **+** Separate Planner, Coder and Critic agents, with a VLM layout critique step
- **+** Includes MMMC benchmark (117 topics) with eval_TQ.py and eval_AES.py scripts
- **+** Single-topic and batch modes via run_agent_single.sh and run_agent.sh
- **−** Requires paid external LLM and Gemini API keys; no local model path is described
- **−** Needs a separate Manim Community v0.19.0 install
- **−** Icon enrichment depends on IconFinder, which had API issues; a temporary icon set is provided
- **−** Shell scripts and JSON config only; no web UI, Docker image or tagged release

<sub>Needs Manim Community v0.19.0, LLM API (Claude-4-Opus recommended), Gemini API key (VLM critic), IconFinder API key (optional) · Models: Claude-4-Opus, gemini-2.5-pro-preview-05-06 · [Repo](https://github.com/showlab/code2video) · [🌐 Site ↗](https://showlab.github.io/Code2Video/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/code2video/)</sub>

<a name="hunyuandit"></a>
### #&#8288;82 [hunyuandit](https://github.com/tencent-hunyuan/hunyuandit) <sub>score [51](../README.md#-how-we-rank "Score 51/100. Adoption: popular (55) · Freshness: active (100) · Maintenance: weak (16) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.3k · custom license · Oct 2026</sub>

**Bilingual Chinese-English text-to-image diffusion transformer with training and ControlNet.**

PyTorch model definitions, pre-trained weights and inference code for Hunyuan-DiT, a latent diffusion transformer that uses a bilingual CLIP and multilingual T5 text encoder. The repo also covers full-parameter and LoRA training, ControlNet (canny, pose, depth), IP-Adapter, a captioner, and a DialogGen-based multi-turn Gradio demo. Diffusers, ComfyUI and Kohya integrations are provided.

- **+** Handles Chinese and English prompts via bilingual CLIP plus mT5 encoders
- **+** Ships training code: full-parameter and LoRA, plus ControlNet and IP-Adapter
- **+** Integrations for Diffusers, ComfyUI and Kohya; Gradio and CLI demos
- **+** Distillation and TensorRT versions reported at 50% and 47% faster; 6GB VRAM scripts
- **−** Requires an NVIDIA CUDA GPU; minimum 11GB peak memory for the standard pipeline
- **−** Tested only on Linux with V100 and A100 GPUs
- **−** Docker images are tar downloads, not a published registry image or compose file
- **−** Hunyuan-DiT-S checkpoints and a WebUI are still unchecked in the plan

<sub>GPU required · Needs PyTorch, CUDA, Conda, flash-attention, huggingface-cli · Models: Hunyuan-DiT v1.1, Hunyuan-DiT v1.2, Distillation, ControlNet, LoRA · [Repo](https://github.com/tencent-hunyuan/hunyuandit) · [▶️ Demo ↗](https://hunyuan.tencent.com/bot/chat) · [🌐 Site ↗](https://dit.hunyuan.tencent.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/hunyuandit/)</sub>

<a name="turbodiffusion"></a>
### #&#8288;83 [turbodiffusion](https://github.com/thu-ml/turbodiffusion) <sub>score [51](../README.md#-how-we-rank "Score 51/100. Adoption: popular (52) · Freshness: active (100) · Maintenance: weak (17) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.9k · Apache-2.0 · Nov 2026</sub>

**Speeds up Wan video diffusion models with distilled 4-step sampling.**

TurboDiffusion accelerates text-to-video and image-to-video generation for Wan2.1 and Wan2.2 models. It combines SageAttention and Sparse-Linear Attention (SageSLA), W8A8 quantized linear layers, and rCM timestep distillation to sample in 1-4 steps. The README reports a 5-second 480p clip in 1.9s versus 184s originally, and a 720p I2V run in 38s versus 4549s, both on one RTX 5090.

- **+** Reported 100-200x end-to-end speedup on one RTX 5090, excluding text encoding and VAE decoding
- **+** Quantized checkpoints for RTX 5090/4090 and unquantized ones for 40GB+ GPUs like H100
- **+** Covers Wan2.1 T2V (1.3B, 14B) and Wan2.2 I2V A14B at 480p and 720p
- **+** Terminal interactive mode allows multi-turn generation without reloading the model
- **−** Models trained only on long English prompts; other prompts need augmentation
- **−** README says checkpoints and paper are not finalized and will be updated
- **−** Builds with pip --no-build-isolation; torch 2.8.0 recommended, newer versions may OOM
- **−** H3 model license excludes the US, EU, UK and Republic of Korea

<sub>GPU required · Needs PyTorch >=2.7.0 (2.8.0 recommended), Python >=3.9, SageAttention, SpargeAttn (optional, for SageSLA), Wan2.1 VAE and umT5 text encoder checkpoints · Models: Wan2.1-T2V-1.3B-480P, Wan2.1-T2V-14B-480P, Wan2.1-T2V-14B-720P, Wan2.2-I2V-A14B-720P, TurboH3-FL2VA-I2VA · [Repo](https://github.com/thu-ml/turbodiffusion) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/turbodiffusion/)</sub>

<a name="faceswap"></a>
### #&#8288;84 [faceswap](https://github.com/deepfakes/faceswap) <sub>score [50](../README.md#-how-we-rank "Score 50/100. Adoption: widely used (98) · Freshness: recent (68) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 58k · GPL-3.0 · Aug 2026</sub>

**Python tool that trains neural models to swap faces in images and video.**

FaceSwap is a Python program with three stages run through `faceswap.py`: extract faces from photos or video frames, train a model on two sets of faces, and convert source media with the trained model. It ships a Tkinter-style GUI (`faceswap.py gui`) alongside the CLI, and includes models such as Villain and Phaze-A. It runs on Windows, Linux and macOS, with CUDA GPUs recommended and some AMD support via ROCm on Linux.

- **+** Covers the full workflow: extract, train and convert, via CLI or GUI
- **+** Multiple model architectures named in the README, including Villain, Phaze-A, DFL-H128 and DFaker
- **+** Runs on Windows, Linux and macOS; AMD GPUs supported via ROCm on Linux
- **+** Existing models can be reused to shorten training on new faces
- **−** Training requires a modern CUDA GPU for acceptable speed; exact VRAM needs are unknown
- **−** No Docker or compose setup in the repo
- **−** Setup problems are directed to the forum and Discord, not GitHub issues
- **−** Manual workflow: gathering and curating face data is left to the user

<sub>GPU required · Needs CUDA, ROCm (AMD, Linux), ffmpeg (optional) · Models: Villain, Phaze-A, DFL-H128, DFaker, Unbalanced · [Repo](https://github.com/deepfakes/faceswap) · [📖 Docs ↗](https://faceswap.readthedocs.io/en/latest/) · [🌐 Site ↗](https://faceswap.dev) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/faceswap/)</sub>

<a name="hivisionidphotos"></a>
### #&#8288;85 [hivisionidphotos](https://github.com/zeyi-lin/hivisionidphotos) <sub>score [50](../README.md#-how-we-rank "Score 50/100. Adoption: widely used (90) · Freshness: recent (70) · Maintenance: weak (7) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 22k · Apache-2.0 · Dec 2026</sub>

**Offline ID photo maker: portrait matting, background swap, sizing and print layouts.**

HivisionIDPhotos cuts out the person with ONNX matting models (MODNet, hivision_modnet, RMBG-1.4, BiRefNet-v1-lite), detects the face, then crops and resizes to standard ID photo sizes with a chosen background color. It also produces print layout sheets (6-inch, 5-inch, A4, 3R, 4R). It runs as a Gradio demo, a CLI script, or a REST API, and the default models run on CPU.

- **+** Default MODNet + MTCNN runs on CPU: about 410MB RAM and 0.2s per image on an M1 Max
- **+** Gradio UI, inference.py CLI and deploy_api.py REST API all included
- **+** Fully offline; Face++ cloud face detection is optional
- **+** Preset sizes and colors editable through CSV files
- **−** BiRefNet-v1-lite, the most accurate matting option, needs about 6GB RAM and ~16GB VRAM on GPU
- **−** Model weights must be downloaded separately before running
- **−** README and docs are mainly Chinese; English is in a separate file
- **−** Last release is 2025-01-21; the smart outfit-change feature is still marked waiting

<sub>GPU optional · Docker + Compose · Needs onnxruntime, Face++ API (optional) · Models: MODNet, hivision_modnet, RMBG-1.4, BiRefNet-v1-lite, MTCNN · port 7860 · [Repo](https://github.com/zeyi-lin/hivisionidphotos) · [▶️ Demo ↗](https://huggingface.co/spaces/TheEeeeLin/HivisionIDPhotos) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/hivisionidphotos/)</sub>

<a name="autofigure-edit"></a>
### #&#8288;86 [autofigure-edit](https://github.com/researai/autofigure-edit) <sub>score [50](../README.md#-how-we-rank "Score 50/100. Adoption: popular (58) · Freshness: active (94) · Maintenance: weak (15) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.5k · MIT · Nov 2026</sub>

**Turns paper method text into editable SVG figures with a browser editor.**

AutoFigure-Edit generates a raster draft figure from method-section text with an image model. It then segments icons with SAM3, removes backgrounds with RMBG-2.0, and has an LLM write a placeholder SVG that is filled with the cropped icons. The result opens in an embedded SVG-Edit canvas, and an existing stage-1 figure can be imported to skip generation.

- **+** Outputs editable SVG with separate text, shapes and icon crops, not a flat raster
- **+** SAM3 can run through Roboflow or fal.ai, so no local GPU install is needed
- **+** Supports OpenRouter, Gemini, OpenAI Responses and any OpenAI-compatible /v1 endpoint
- **+** Accepts a reference image for style transfer and an existing figure to skip step 1
- **−** Requires paid LLM API keys plus a Hugging Face token with access to RMBG-2.0
- **−** Local SAM3 is not vendored and targets Python 3.12+, PyTorch 2.7+, CUDA 12.6
- **−** Icons are cropped raster images, so only layout and text are fully vector
- **−** Quality depends on the chosen image and SVG models; no offline model path is documented

<sub>GPU optional · Docker + Compose · Needs Hugging Face token (briaai/RMBG-2.0), LLM provider API key (OpenRouter, Gemini, OpenAI, Bianxie or custom), SAM3 locally, or Roboflow / fal.ai API, Docker Compose (optional) · Models: OpenRouter, Google Gemini, OpenAI Responses (gpt-5.5, gpt-image-2), OpenAI-compatible custom endpoints, SAM3 · port 8000 · [Repo](https://github.com/researai/autofigure-edit) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/autofigure-edit/)</sub>

<a name="personalive"></a>
### #&#8288;87 [personalive](https://github.com/gvclab/personalive) <sub>score [50](../README.md#-how-we-rank "Score 50/100. Adoption: popular (57) · Freshness: active (100) · Maintenance: weak (10) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.5k · Apache-2.0 · Dec 2026</sub>

**Real-time diffusion portrait animation driven by a webcam or video.**

PersonaLive animates a single reference portrait image from a driving video or webcam, using a streaming diffusion pipeline that can produce arbitrarily long output. It ships a web UI on port 7860, an offline inference script, optional TensorRT acceleration and three-stage training code. It is CVPR 2026 research code, and the README limits use to academic research.

- **+** Streaming generation produces long videos on 12GB VRAM in offline mode
- **+** Web UI for live animation; optional TensorRT build gives about 2x speedup
- **+** Includes three-stage training code and weights on Hugging Face and ModelScope
- **+** ComfyUI integration exists as a community project
- **−** README states academic research use only, limiting practical deployment
- **−** TensorRT engine should be rebuilt locally (~20 minutes); shipped one is from an H100
- **−** xformers is incompatible with RTX 50-series; acceleration must be disabled there
- **−** No Docker files; manual conda, Node.js 18+ and weight download setup

<sub>GPU required · Needs conda, Python 3.10, Node.js 18+, xformers or TensorRT (optional) · Models: sd-image-variations-diffusers, sd-vae-ft-mse, PersonaLive .pth weights, ONNX, TensorRT · port 7860 · [Repo](https://github.com/gvclab/personalive) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/personalive/)</sub>

<a name="rgthree-comfy"></a>
### #&#8288;88 [rgthree-comfy](https://github.com/rgthree/rgthree-comfy) <sub>score [49](../README.md#-how-we-rank "Score 49/100. Adoption: popular (51) · Freshness: recent (70) · Maintenance: patchy (43) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.8k · MIT · Dec 2026</sub>

**Custom nodes that tidy and speed up ComfyUI workflows.**

rgthree-comfy is a ComfyUI custom node pack for workflow organization: Seed control, Reroute, Context and Context Switch, Power Lora Loader, Power Prompt, Image Comparer, and Fast Muter/Bypasser nodes. Power Puter evaluates code expressions to compute outputs. The author says the nodes were built for personal use cases.

- **+** Power Lora Loader handles any number of Loras with per-row toggles in one node
- **+** Fast Groups Muter toggles whole groups, with filters by color, title and sort order
- **+** Context Switch picks the first non-empty input, so muted branches skip their work
- **+** Install is a git clone into custom_nodes; settings live in rgthree_config.json
- **−** Author says nodes were made for own use cases, so fit for others varies
- **−** Last tagged release is 2023-09-12, though commits continue
- **−** Requires a working ComfyUI install; not usable standalone
- **−** Muting and switch behavior needs learning; README devotes a section to explaining it

<sub>Needs ComfyUI · Models: SDXL prompt nodes, Loras, embeddings · [Repo](https://github.com/rgthree/rgthree-comfy) · [📖 Docs ↗](https://github.com/rgthree/rgthree-comfy/wiki/Node:-Power-Puter) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/rgthree-comfy/)</sub>

<a name="4danyone"></a>
### #&#8288;89 [4danyone](https://github.com/ant-research/4danyone) <sub>score [49](../README.md#-how-we-rank "Score 49/100. Adoption: niche (22) · Freshness: active (100) · Maintenance: patchy (43) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.7k · Apache-2.0 · Dec 2026</sub>

**Generates multiview videos of a person from one monocular video, for 4DGS.**

4DAnyone takes a casual single-camera video of one person and generates synchronized videos from many target camera views, with no camera parameters needed. It recovers motion with GVHMR and offers a Base model and a four-step distilled Turbo model. It also includes a Gradio and Rerun GUI and a compact 4DGS training and web viewer.

- **+** Flexible camera layouts: view count, pitch layers and yaw span set by CLI flags
- **+** Peaks at 22 GB CUDA memory; about 27 s per 121-frame clip on an RTX 4090
- **+** Includes 4DGS reconstruction and an interactive viewer, so the pipeline runs end to end
- **+** Accepts 1-4 extra synchronized reference videos as appearance constraints
- **−** Input limited to a single person, ideally 1080p+ 9:16 portrait, at least 121 frames
- **−** Needs a CUDA GPU; no CPU or Apple Silicon path described
- **−** Research code: no Docker setup and no tagged release
- **−** Depends on a GVHMR git submodule and SMPL-X model downloads

<sub>GPU required · Needs GVHMR (git submodule), SMPL-X models, Gradio, Rerun, conda (Python 3.11) · Models: 4DAnyone-Base, 4DAnyone-Turbo · port 7860 · [Repo](https://github.com/ant-research/4danyone) · [🌐 Site ↗](https://4danyone.github.io/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/4danyone/)</sub>

<a name="pixelle-video"></a>
### #&#8288;90 [Pixelle-Video](https://github.com/ath-maas/pixelle-video) <sub>score [48](../README.md#-how-we-rank "Score 48/100. Adoption: widely used (94) · Freshness: recent (58) · Maintenance: weak (6) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 31k · Apache-2.0 · Jun 2026</sub>

**Topic-to-short-video pipeline built on ComfyUI workflows and TTS.**

Turns a topic into a short video: an LLM (GPT, Qwen, DeepSeek, Ollama) writes the script, ComfyUI or RunningHub workflows or direct APIs (DashScope Wan, GPT Image, Seedream, Seedance, Kling) produce per-sentence images or clips, Edge-TTS or Index-TTS voices it, and HTML templates lay out each frame. Streamlit UI on port 8501, plus digital-human and image-to-video modules. For creators already running ComfyUI.

- **+** Zero-cost path: Ollama for the LLM plus a local ComfyUI instance
- **+** Image, video, TTS and VLM steps are swappable ComfyUI workflows or direct APIs
- **+** Custom HTML templates for static, image-backed and video-backed layouts
- **+** Windows one-click package bundles Python, uv and ffmpeg
- **−** README and docs are Chinese first; an English README exists separately
- **−** Local image or video generation needs a running ComfyUI server (default port 8188)
- **−** Last commit June 2026; update log stops at 2026-06-01
- **−** Heavy local footprint: ComfyUI plus diffusion and TTS models

<sub>Docker + Compose · Needs uv, ffmpeg, ComfyUI or RunningHub (workflow-based generation), LLM API or Ollama · Models: OpenAI GPT, Qwen (DashScope), DeepSeek, Ollama, Flux via ComfyUI (default image_flux.json) · port 8501 · [Repo](https://github.com/ath-maas/pixelle-video) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/pixelle-video/)</sub>

<a name="open-sora-plan"></a>
### #&#8288;91 [open-sora-plan](https://github.com/pku-yuangroup/open-sora-plan) <sub>score [48](../README.md#-how-we-rank "Score 48/100. Adoption: widely used (81) · Freshness: recent (70) · Maintenance: weak (10) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 12k · MIT · Nov 2026</sub>

**Open text-to-video and image-to-video diffusion models with a video VAE.**

Open-Sora Plan is a PKU-Yuan Group project to reproduce Sora-style video generation. It publishes 3D diffusion transformer weights, WF-VAE video autoencoders and technical reports for versions 1.0 to 1.5. Version 1.5.0 uses a sparse DiT (SUV) and is trained and run only on Ascend NPUs with MindSpeed-MM; the GPU version is listed as coming soon.

- **+** Weights, VAE checkpoints and reports published for each version from v1.0.0 to v1.5.0
- **+** WF-VAE uses 8x8x8 downsampling; README claims higher PSNR than the Wan2.1 VAE
- **+** v1.3.0 supports 93x480p in 24G VRAM and has image-to-video checkpoints
- **+** SUV sparse attention claims over 35% speedup with quality close to dense DiT
- **−** v1.5.0 weights only work on Ascend NPU with MindSpeed-MM; GPU version not released
- **−** Main branch has no GPU quickstart; NPU code lives on the mindspeed_mmdit branch
- **−** v1.2.0 29x720p and 93x480p weights may produce watermarks (trained on Panda70M)
- **−** v1.3.0 inference needs resolutions in multiples of 32 and frame counts of 4n+1

<sub>GPU required · Needs Ascend NPU (v1.5.0), MindSpeed-MM · Models: text-to-video, image-to-video, WF-VAE, Skiparse 3D DiT, SUV sparse DiT · [Repo](https://github.com/pku-yuangroup/open-sora-plan) · [▶️ Demo ↗](https://modelers.cn/spaces/MindSpore-Lab/Open_Sora_Plan) · [📖 Docs ↗](https://github.com/PKU-YuanGroup/Open-Sora-Plan/blob/main/docs/Report-v1.5.0.md) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/open-sora-plan/)</sub>

<a name="opensplat"></a>
### #&#8288;92 [opensplat](https://github.com/webodm/opensplat) <sub>score [48](../README.md#-how-we-rank "Score 48/100. Adoption: known (32) · Freshness: active (100) · Maintenance: weak (19) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.3k · AGPL-3.0 · Nov 2026</sub>

**C++ trainer that turns COLMAP or OpenSfM camera poses into 3D gaussian splats.**

OpenSplat is a command-line C++ implementation of 3D gaussian splatting. It reads camera poses and sparse points from ODX, OpenSfM, COLMAP, OpenMVG or nerfstudio projects and writes a scene as .ply, .splat, .spz or .rad. It trains on NVIDIA (CUDA), AMD (ROCm/HIP) and Apple (Metal) GPUs, or on CPU at roughly 100x slower.

- **+** Runs on CUDA, ROCm/HIP, Metal and plain CPU from one codebase
- **+** Reads ODX, OpenSfM, COLMAP, OpenMVG and nerfstudio projects directly
- **+** Supports image masks, resuming from a .ply and compressed .splat output
- **+** Documents GPU memory use: about 2 GB per million gaussians
- **−** Requires sparse points in the input; random initialization is not supported
- **−** Source build needs OpenCV and a matching libtorch, which takes manual setup
- **−** Pre-built Windows binary is sold; free route is building from source
- **−** AGPL-3.0 license constrains use in closed-source products

<sub>GPU optional · Docker · Needs libtorch, OpenCV, CUDA, ROCm, Xcode Metal toolchain, CMake · Models: COLMAP, OpenSfM, ODX, OpenMVG, nerfstudio · [Repo](https://github.com/webodm/opensplat) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/opensplat/)</sub>

<a name="qwen-image-2-1"></a>
### #&#8288;93 [qwen-image-2.1](https://github.com/qwenlm/qwen-image-2.1) <sub>score [46](../README.md#-how-we-rank "Score 46/100. Adoption: known (34) · Freshness: active (100) · Maintenance: weak (20) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.4k · custom license · Dec 2026</sub>

**Text-to-image and image-editing model with native transparency, 7B generation component.**

Qwen-Image-2.1 is a unified text-to-image and image-editing model whose visual generation component has 7B parameters (32 single-stream DiT layers). It generates regular or transparent RGBA images and edits with up to 10 reference images or local masks. The repo documents Diffusers usage (QwenImage21Pipeline) for the base checkpoint and an 8-step Turbo checkpoint.

- **+** Generation and editing in one model, including RGBA output and subject extraction
- **+** Edits accept up to 10 reference images plus circles, painted annotations or masks
- **+** Turbo checkpoint runs in 8 denoising steps with the sampling schedule saved
- **+** Day-0 support in Diffusers, ComfyUI, vLLM-Omni, SGLang, LightX2V and OpenVINO
- **−** License is reported as NOASSERTION, so reuse terms need checking on the model card
- **−** Quick start needs Diffusers installed from git source and transformers>=5.17
- **−** Examples target CUDA with bfloat16; VRAM requirements are not given
- **−** The Pro model is only available through the hosted Alibaba Cloud Model Studio API

<sub>GPU required · Needs PyTorch >=2.4.0, transformers >=5.17, diffusers (git source), accelerate, pillow · Models: Qwen-Image-2.1, Qwen-Image-2.1-Turbo, Diffusers safetensors, ComfyUI weights · [Repo](https://github.com/qwenlm/qwen-image-2.1) · [▶️ Demo ↗](https://huggingface.co/spaces/Qwen/Qwen-Image-2.1) · [🌐 Site ↗](https://qwen.ai/blog?id=qwen-image-2.1) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/qwen-image-2-1/)</sub>

<a name="qwen-image-layered"></a>
### #&#8288;94 [qwen-image-layered](https://github.com/qwenlm/qwen-image-layered) <sub>score [45](../README.md#-how-we-rank "Score 45/100. Adoption: known (30) · Freshness: active (100) · Maintenance: weak (20) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.3k · Apache-2.0 · Dec 2026</sub>

**Diffusion model that splits an image into editable RGBA layers.**

Qwen-Image-Layered decomposes a single image into multiple RGBA layers, so each element can be recolored, resized, moved or deleted without touching the rest. The repo has a diffusers pipeline example, a Gradio app that exports layers to PPTX, ZIP and PSD, and helper scripts for editing layers with Qwen-Image-Edit and recombining them. Weights are on Hugging Face and ModelScope.

- **+** Variable layer count (README shows 3 or 8) and recursive decomposition of any layer
- **+** Gradio app exports layers to PPTX, ZIP and PSD for editing in other tools
- **+** Includes scripts for per-layer RGBA editing and recombining layers into one image
- **+** Apache-2.0 license; also supported in vLLM-Omni
- **−** Weights are tuned for image-to-RGBA decomposition; text-to-layers generation is limited
- **−** Prompt describes the whole image and cannot control content of individual layers
- **−** Needs diffusers installed from git main plus transformers>=4.51.3
- **−** No Docker setup or tagged release; memory requirements are not documented

<sub>GPU required · Needs diffusers (git main), transformers>=4.51.3, python-pptx, psd-tools, Gradio · Models: Qwen-Image-Layered (Hugging Face / ModelScope weights), Qwen-Image-Edit (layer editing) · [Repo](https://github.com/qwenlm/qwen-image-layered) · [▶️ Demo ↗](https://huggingface.co/spaces/Qwen/Qwen-Image-Layered) · [🌐 Site ↗](https://qwen.ai/blog?id=qwen-image-layered) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/qwen-image-layered/)</sub>

<a name="pallaidium"></a>
### #&#8288;95 [pallaidium](https://github.com/tin2tin/pallaidium) <sub>score [45](../README.md#-how-we-rank "Score 45/100. Adoption: niche (17) · Freshness: active (100) · Maintenance: patchy (32) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.6k · GPL-3.0 · Dec 2026</sub>

**Blender add-on for generating images, video, audio and text in the Video Editor.**

Pallaidium is a Blender 5.2+ add-on that adds a Generative AI panel to the Video Sequence Editor. It runs local image, video, speech, music, Foley and captioning models on an Nvidia GPU and places results on the timeline as strips. It can also drive remote backends (ComfyUI, fal.ai, or any OpenAI /v1-style server) through a documented Backend Contract.

- **+** Text, image and video inputs map to image, video, audio, music, speech and text outputs
- **+** Results land as strips in Blender's VSE, with batch processing and an async render queue
- **+** Optional remote backends: ComfyUI workflow import, fal.ai, or any OpenAI-style server
- **+** Frequent model additions in the changelog, e.g. MiniMax H3, Qwen-Image 2.1, ControlFoley
- **−** Local models need an Nvidia CUDA GPU with 6-16 GB VRAM
- **−** Windows is the main target; Linux support is limited and contributor-driven
- **−** Each model downloads 6+ GB; some need 20-40 GB
- **−** Some model weights are non-commercial or region-restricted, e.g. MiniMax H3 Image excludes the USA and EU

<sub>GPU required · Needs Blender 5.2+, git, CUDA 12.8, Hugging Face model downloads · Models: Hugging Face diffusers models, SDNQ quantized weights, MiniMax H3, Qwen-Image, ComfyUI workflows · [Repo](https://github.com/tin2tin/pallaidium) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/pallaidium/)</sub>

<a name="liveportrait"></a>
### #&#8288;96 [liveportrait](https://github.com/klingairesearch/liveportrait) <sub>score [44](../README.md#-how-we-rank "Score 44/100. Adoption: widely used (89) · Freshness: recent (55) · Maintenance: weak (4) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 20k · custom license · Jun 2026</sub>

**Animates a still portrait from a driving video, with stitching and retargeting.**

Official PyTorch implementation of the LivePortrait paper. It animates a source image or video of a human, cat or dog using motion from a driving video or a precomputed .pkl motion template. It ships CLI scripts (inference.py, inference_animals.py) and a Gradio app with pose and regional editing, and pretrained weights are hosted on Hugging Face.

- **+** Accepts image or video sources, including portrait video editing and image-driven mode
- **+** Motion templates (.pkl) speed up inference and avoid sharing the driving video
- **+** Gradio UI, Windows one-click installer and a Hugging Face Space demo are provided
- **+** Optional torch.compile gives 20-30% faster inference per the README (not on Windows or macOS)
- **−** Animals mode needs X-Pose and a compiled CUDA op; tested only with NVIDIA GPUs
- **−** Apple Silicon is not supported for Animals mode and is about 20x slower than an RTX 4090
- **−** Needs conda, FFmpeg and a manual weight download; no Docker setup
- **−** License is not detected automatically (NOASSERTION); check the repo before commercial use

<sub>GPU optional · Needs conda, FFmpeg, PyTorch, Gradio, huggingface_hub, X-Pose (Animals mode) · Models: LivePortrait Humans model, LivePortrait Animals model, KlingTeam/LivePortrait weights on Hugging Face · [Repo](https://github.com/klingairesearch/liveportrait) · [▶️ Demo ↗](https://huggingface.co/spaces/KlingTeam/LivePortrait) · [🌐 Site ↗](https://liveportrait.github.io) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/liveportrait/)</sub>

<a name="open-higgsfield"></a>
### #&#8288;97 [open-higgsfield](https://github.com/wide-trace/open-higgsfield) <sub>score [44](../README.md#-how-we-rank "Score 44/100. Adoption: widely used (84) · Freshness: active (94) · Maintenance: weak (1) · Agent-ready: none (0) (each out of 100, weighted). Penalty: no license. Click for how we rank.") · ⭐ 14k · no license · Sep 2026</sub>

**Next.js studio for generating images and video with 38 hosted models.**

A Next.js 16 web studio with one prompt bar that drives 8 image and 30 video models (Soul, Seedance, Kling, Wan, Flux and others) through a remote generation API. Server actions call that API with your own platform key, and results go into a gallery with reuse, favorites, bulk download and undo. History is kept in browser IndexedDB, and uploads go to Vercel Blob.

- **+** Catalog-driven: a new model entry brings its own settings and media roles without studio changes
- **+** Gallery reuse restores model, settings and prompt, so runs can be re-rendered
- **+** Batch up to 4 results per press, with polling every 4s and a 10-minute deadline
- **+** Hosted version available, so no install is needed to try it
- **−** No local inference: every generation goes to an external API and needs a platform key
- **−** Needs a Vercel Blob token for uploads and a generation API origin to self-host
- **−** No license file detected, so reuse terms are unclear
- **−** History is stored only in one browser, capped at 60 records, and old result URLs can expire

<sub>no GPU · Needs Generation API (HF_API_BASE_URL) and platform key, Vercel Blob, Node.js and pnpm · Models: Soul 2, Seedance, Kling 3, Wan, Flux · port 3000 · [Repo](https://github.com/wide-trace/open-higgsfield) · [▶️ Demo ↗](https://openhiggsfield.ai) · [🌐 Site ↗](https://openhiggsfield.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/open-higgsfield/)</sub>

<a name="comfyui-docker"></a>
### #&#8288;98 [comfyui-docker](https://github.com/yanwenkun/comfyui-docker) <sub>score [44](../README.md#-how-we-rank "Score 44/100. Adoption: niche (22) · Freshness: recent (78) · Maintenance: patchy (47) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.7k · custom license · Dec 2026</sub>

**Prebuilt ComfyUI images for NVIDIA, AMD, Intel and CPU, in slim and bundled variants.**

Dockerfiles and published images (yanwk/comfyui-boot on Docker Hub) that run ComfyUI, the node-based diffusion workflow GUI, on port 8188. Tags cover CUDA 12.6 and 13.0, ROCm 6 and 7, Intel XPU and CPU. Slim images ship only ComfyUI and ComfyUI-Manager, while megapak images add dev tools and dozens of custom nodes.

- **+** Tags for CUDA 12.6/13.0, ROCm 6/7, Intel XPU and CPU
- **+** Slim image for a minimal start, megapak with dozens of custom nodes
- **+** Quick start mounts separate volumes for models, custom nodes, cache and user data
- **+** README includes a GPU architecture to CUDA version compatibility table
- **−** Quick start runs as root with many bind mounts to create first
- **−** CUDA 13 tags exclude Volta, Pascal and Maxwell GPUs; cu126 excludes Blackwell and Hopper
- **−** Per-tag details are in sub-READMEs, not the main README
- **−** License is Mulan PSL v2, detected as NOASSERTION, which is less familiar than MIT or Apache

<sub>GPU optional · Needs Docker, NVIDIA Container Toolkit (for NVIDIA GPUs) · Models: ComfyUI custom nodes, Hugging Face hub cache, PyTorch · port 8188 · [Repo](https://github.com/yanwenkun/comfyui-docker) · [🌐 Site ↗](https://hub.docker.com/r/yanwk/comfyui-boot) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/comfyui-docker/)</sub>

<a name="ai-moive-studio"></a>
### #&#8288;99 [ai-moive-studio](https://github.com/869413421/ai-moive-studio) <sub>score [44](../README.md#-how-we-rank "Score 44/100. Adoption: niche (21) · Freshness: active (84) · Maintenance: weak (27) · Agent-ready: minimal (40) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.7k · Apache-2.0 · Dec 2026</sub>

**Infinite-canvas workspace for turning scripts into storyboards and AI-generated video.**

AICON is a web app that breaks novels or scripts into characters, scenes and shots, then generates reference images, keyframes and transition videos on an infinite node canvas. A natural-language assistant creates and wires text, image and video nodes, while generation jobs are triggered manually. It calls external OpenAI-compatible model services configured by the user, and can also produce narrated videos and publish to Bilibili.

- **+** Node canvas with an assistant that builds editable text, image and video workflows
- **+** Covers script breakdown, keyframes, voice-over, subtitles and video composition in one app
- **+** Works with any OpenAI-compatible endpoint; the author's relay service is optional
- **+** Compose-based deployment with a documented production guide
- **−** Generation relies on paid external model APIs; no local model inference is described
- **−** Needs Postgres-style database, Redis and MinIO configured before first start
- **−** Documentation and UI are mainly in Chinese
- **−** Assistant only creates nodes and links; every generation must be started by hand

<sub>no GPU · Compose · Needs Docker Compose v2, database, Redis, MinIO, external model API provider · Models: OpenAI-compatible APIs, custom compatible gateways, MiniMax H3 video API · port 80 · [Repo](https://github.com/869413421/ai-moive-studio) · [▶️ Demo ↗](https://aicon-studio.com/?utm_source=github&utm_medium=readme&utm_campaign=aicon) · [📖 Docs ↗](https://github.com/869413421/ai-moive-studio/blob/main/docs/user-guide.md) · [🌐 Site ↗](https://aicon-studio.com/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/ai-moive-studio/)</sub>

<a name="prism"></a>
### #&#8288;100 [prism](https://github.com/tencent-hunyuan/prism) <sub>score [44](../README.md#-how-we-rank "Score 44/100. Adoption: niche (11) · Freshness: active (100) · Maintenance: patchy (35) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.3k · custom license · Oct 2026</sub>

**Dynamic sparse attention for training joint video-audio models at 720p to 2K.**

Prism is a research codebase that trains and runs joint video-audio generation models using dynamic block sparse attention. It fine-tunes the MOVA-360p base model with FSDP and sequence parallelism at 720p, 1080p and 2K, and the paper reports 2.5x training speedup over full attention. The repo includes latent extraction, bucketed dataset tooling, training and inference scripts, and two preview checkpoints on Hugging Face.

- **+** Covers the full pipeline: latent extraction, bucketing, training, and inference scripts
- **+** Native generation and training at 720p, 1080p and 2K with sparse attention
- **+** Preview checkpoints (alpha, beta) and ready-to-run example cases are provided
- **+** Inference supports FSDP sharding and VAE tiling to fit high resolutions
- **−** 1080p/2K inference recommends 4+ GPUs; 720p targets a single 80 GB GPU
- **−** Requires a separate MOVA-360p base model and a CUDA 12.4 plus flash-attn build
- **−** Training launches through pdsh and torchrun, assuming a multi-node cluster
- **−** Only preview checkpoints released; Prism-pro is still unchecked on the to-do list

<sub>GPU required · Needs Python >= 3.10, CUDA >= 12.4, PyTorch 2.7.1, flash-attn, ffmpeg, MOVA-360p base model, pdsh (multi-node training) · Models: MOVA-360p, Prism-preview-alpha, Prism-preview-beta, WAN VAE latents · [Repo](https://github.com/tencent-hunyuan/prism) · [🌐 Site ↗](https://francis-rings.github.io/Prism) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/prism/)</sub>

<a name="open-genjutsu"></a>
### #&#8288;101 [open-genjutsu](https://github.com/anil-matcha/open-genjutsu) <sub>score [44](../README.md#-how-we-rank "Score 44/100. Adoption: niche (8) · Freshness: active (100) · Maintenance: patchy (38) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.2k · MIT · Nov 2026</sub>

**Local web app that recasts a performer in a short video via Muapi.**

Genjutsu is a FastAPI app that replaces the performer in a 4–15 second clip with up to eight character images. It prepares depth, environment and prompt references through Muapi, then renders with Seedance 2.5 or Wan 3.0. The result is downloaded and the source soundtrack is restored locally with FFmpeg.

- **+** Two render options (Seedance 2.5, Wan 3.0) share one preparation pipeline and API key
- **+** Restores the source soundtrack into the exported MP4 locally with FFmpeg
- **+** Plain pip install and uvicorn start on 127.0.0.1:8770, no Docker needed
- **+** Adapter calls in app.py can be replaced to use a different service
- **−** Every generation stage runs on Muapi hosted models and spends account credits
- **−** No authentication; README says to keep it bound to 127.0.0.1
- **−** Job state is in memory and is lost on server restart
- **−** Source limited to 4–15 s and 50 MB; Wan output may not match source frame for frame

<sub>no GPU · Needs Python 3.10+, FFmpeg, ffprobe, Muapi API key and credits · Models: Seedance 2.5 Omni Reference, Wan 3.0 Reference to Video, Depth Anything, Gemini Video Vision, Gemini 2.5 Flash · port 8770 · [Repo](https://github.com/anil-matcha/open-genjutsu) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/open-genjutsu/)</sub>

<a name="nunchaku"></a>
### #&#8288;102 [nunchaku](https://github.com/nunchux-ai/nunchaku) <sub>score [43](../README.md#-how-we-rank "Score 43/100. Adoption: popular (53) · Freshness: recent (79) · Maintenance: weak (11) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.0k · Apache-2.0 · Sep 2026</sub>

**4-bit SVDQuant inference engine for FLUX, Qwen-Image and SANA diffusion models.**

Nunchaku is a Python inference engine that runs diffusion models quantized to 4-bit weights and activations using SVDQuant, with fused kernels for the low-rank branch. The README reports a 3.6x memory reduction on 12B FLUX.1-dev and about 3x speedup over an NF4 W4A16 baseline on RTX 4090. It supports INT4 and NVFP4 (RTX 5090), LoRA, ControlNet, CPU offloading, and a ComfyUI plugin.

- **+** Reported 3.6x memory reduction and about 3x speedup over NF4 on FLUX.1-dev
- **+** Supports INT4 and NVFP4 precision, including 20-series and RTX 5090 GPUs
- **+** Offloading cuts Qwen-Image VRAM to about 3 GiB and FLUX to 4 GiB
- **+** ComfyUI plugin, Gradio demo apps and Python examples for many models
- **−** Needs NVIDIA GPU; no CPU-only or non-NVIDIA backend is described
- **−** Models must be pre-quantized, or quantized separately with DeepCompressor
- **−** Covers diffusion models only; no LLM serving or HTTP API
- **−** Last tagged release is January 2026, while main has later commits

<sub>GPU required · Needs PyTorch, ComfyUI (optional plugin), DeepCompressor (optional, for quantization) · Models: FLUX.1-dev, FLUX.1-Kontext, FLUX.1-Krea-dev, FLUX.1-tools, Qwen-Image · [Repo](https://github.com/nunchux-ai/nunchaku) · [▶️ Demo ↗](https://nunchux.ai/) · [📖 Docs ↗](https://nunchaku.tech/docs/nunchaku/) · [🌐 Site ↗](https://hanlab.mit.edu/projects/svdquant) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/nunchaku/)</sub>

<a name="helios"></a>
### #&#8288;103 [helios](https://github.com/pku-yuangroup/helios) <sub>score [43](../README.md#-how-we-rank "Score 43/100. Adoption: known (33) · Freshness: active (100) · Maintenance: weak (11) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.3k · Apache-2.0 · Dec 2026</sub>

**14B video model generating minute-long clips from text, images or video.**

Helios is the official code and weights for a 14B video diffusion model that generates video autoregressively in 33-frame chunks, up to minute-scale clips. It ships three checkpoints (Base, Mid, Distilled) covering T2V, I2V and V2V, with inference scripts, training code, and Diffusers, SGLang-Diffusion and vLLM-Omni support. The README reports 19.5 FPS on a single H100 and about 10 FPS on an Ascend NPU.

- **+** Reported 19.5 FPS on one H100 without KV-cache, quantization or sparse attention
- **+** Group offloading brings VRAM down to about 6 GB
- **+** Context parallelism across GPUs: Ulysses, Ring, Unified, Ulysses Anything
- **+** Diffusers, SGLang-Diffusion, vLLM-Omni and Ascend NPU support
- **−** Interactive mode is marked as still under development
- **−** I2V and V2V are weaker than T2V since training was T2V-based
- **−** Helios-Mid is an intermediate checkpoint and may not meet expected quality
- **−** Frame counts round up to multiples of 33; speed depends on CPU and driver

<sub>GPU required · Needs PyTorch 2.10.0, Python 3.11.2, conda, Diffusers · Models: Helios-Base, Helios-Mid, Helios-Distilled, T2V, I2V · [Repo](https://github.com/pku-yuangroup/helios) · [▶️ Demo ↗](https://huggingface.co/spaces/BestWishYsh/Helios-14B-RealTime) · [🌐 Site ↗](https://pku-yuangroup.github.io/Helios-Page) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/helios/)</sub>

<a name="upscayl"></a>
### #&#8288;104 [upscayl](https://github.com/upscayl/upscayl) <sub>score [42](../README.md#-how-we-rank "Score 42/100. Adoption: widely used (97) · Freshness: quiet (21) · Maintenance: weak (20) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 55k · AGPL-3.0 · Mar 2026</sub>

**Desktop image upscaler using Real-ESRGAN models over Vulkan.**

Upscayl is an Electron desktop app that enlarges low-resolution images with Real-ESRGAN-based models run through an NCNN Vulkan backend. It supports batch upscaling, GPU selection by ID, and custom models converted from other formats. Installers cover Windows 10+, macOS 12+ and Linux (AppImage, Flatpak, Snap, deb, rpm).

- **+** Native installers for Windows, macOS and Linux, including Flatpak, Snap, AUR and Homebrew
- **+** Batch upscaling and selectable GPU ID in the GUI
- **+** Custom models can be added; a separate repo of extra models and a conversion guide exist
- **+** Separate upscayl-ncnn CLI backend is open source under AGPLv3
- **−** Requires a Vulkan-compatible GPU; many integrated GPUs do not work
- **−** Cannot de-blur or fix focus; it only enhances low-resolution or pixelated images
- **−** Last tagged release is 2024-12-25, though commits continue into 2026
- **−** Image upscaling only; no video or generation features described

<sub>GPU required · Needs Vulkan-compatible GPU, upscayl-ncnn backend · Models: Real-ESRGAN, NCNN, custom converted models, HFA2k, Remacri · [Repo](https://github.com/upscayl/upscayl) · [📖 Docs ↗](https://docs.upscayl.org/) · [🌐 Site ↗](https://upscayl.org) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/upscayl/)</sub>

<a name="open-sora"></a>
### #&#8288;105 [open-sora](https://github.com/hpcaitech/open-sora) <sub>score [42](../README.md#-how-we-rank "Score 42/100. Adoption: widely used (94) · Freshness: quiet (25) · Maintenance: weak (22) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 30k · Apache-2.0 · Apr 2026</sub>

**Open video generation models with training and inference code.**

Open-Sora is a text-to-video and image-to-video generation project that publishes model checkpoints, inference scripts and training code. The latest release, Open-Sora 2.0, has 11B parameters, and the README reports a training cost of about $200K and VBench results comparable to HunyuanVideo (11B) and Step-Video (30B). Earlier versions (1.0 to 1.3) are kept on separate branches, and a Hugging Face Spaces Gradio demo is linked.

- **+** Checkpoints and training code released together, with a stated ~$200K training cost for 2.0
- **+** Supports text-to-video, image-to-video and video-to-video in earlier versions (1.1 documented)
- **+** Includes a video data processing pipeline and technical reports for each version
- **+** Apache-2.0 license; Hugging Face Spaces demo and sample gallery available
- **−** Last tagged release is 2025-02-21, before the 2.0 announcement in March 2025
- **−** No Docker or compose files detected
- **−** Hardware requirements are not stated in the visible README; 11B model likely needs a large GPU
- **−** Older versions live on separate branches with different checkpoints and instructions

<sub>GPU required · Needs ColossalAI · Models: Open-Sora 2.0 (11B), Open-Sora 1.3 (1B), Open-Sora 1.2, Open-Sora 1.1, Open-Sora 1.0 · [Repo](https://github.com/hpcaitech/open-sora) · [▶️ Demo ↗](https://huggingface.co/spaces/hpcai-tech/open-sora) · [🌐 Site ↗](https://hpcaitech.github.io/Open-Sora/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/open-sora/)</sub>

<a name="dream-textures"></a>
### #&#8288;106 [dream-textures](https://github.com/carson-katri/dream-textures) <sub>score [42](../README.md#-how-we-rank "Score 42/100. Adoption: popular (74) · Freshness: recent (66) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 8.4k · GPL-3.0 · Sep 2026</sub>

**Blender add-on that generates textures and images with Stable Diffusion.**

Dream Textures is a Blender add-on that runs Stable Diffusion locally to generate textures, concept art and background assets from text prompts. It adds tileable texture output, depth-to-image texture projection onto scenes, inpaint/outpaint, 4x upscaling, and a render-engine node system for re-styling animations. Tested on CUDA and Apple Silicon GPUs; DreamStudio is available as a cloud fallback.

- **+** Works inside Blender: tileable textures, depth-based texture projection and a Cycles render pass option
- **+** Includes inpaint, outpaint and 4x AI upscaling
- **+** Runs models locally, with DreamStudio as a cloud option for unsupported hardware
- **+** Generation history can be recalled, exported and imported
- **−** Last release was 2024-08-26
- **−** Tested only on CUDA and Apple Silicon GPUs
- **−** Requires Blender; not usable as a standalone tool
- **−** macOS may need a manual quarantine workaround for bundled dependencies

<sub>GPU optional · Needs Blender, PyTorch, DreamStudio (optional cloud) · Models: Stable Diffusion · [Repo](https://github.com/carson-katri/dream-textures) · [📖 Docs ↗](https://github.com/carson-katri/dream-textures/wiki) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/dream-textures/)</sub>

<a name="heliosgen"></a>
### #&#8288;107 [heliosgen](https://github.com/segfault42/heliosgen) <sub>score [42](../README.md#-how-we-rank "Score 42/100. Adoption: known (48) · Freshness: active (96) · Maintenance: weak (0) · Agent-ready: ready (85) (each out of 100, weighted). Penalty: no license. Click for how we rank.") · ⭐ 3.5k · no license · Sep 2026</sub>

**Node-based desktop canvas for chaining image and video generation models.**

HeliosGen is a Tauri 2 desktop app with a Next.js UI that lets you wire prompts, reference images and models into pipelines on an infinite canvas. Generation is sent to the kie.ai API (GPT Image 2, Nano Banana, Seedream, Veo 3.1, Kling 3.0, Seedance 2.0 and others) using your own key. History, workflows and settings are stored in local SQLite, and media is saved to a local folder.

- **+** Parallel and sequential node pipelines with reference images on an infinite canvas
- **+** Covers many hosted image and video models through one kie.ai key
- **+** Workflows, history and settings kept in local SQLite, no account needed
- **+** Optional Codex CLI backend for GPT Image 2 using a ChatGPT subscription
- **−** Generation runs on kie.ai, so it needs paid credits and network access
- **−** Prebuilt release is macOS Apple Silicon only; Windows and Linux need self-build
- **−** App is not code-signed; macOS Gatekeeper and Windows SmartScreen warnings appear
- **−** No support for local diffusion models or other API providers

<sub>no GPU · Needs kie.ai API key, Codex CLI and uv (optional, for GPT Image 2 via Codex), Node 22+ and Rust (build from source only) · Models: GPT Image 2, Nano Banana, Seedream 5.0, Z-Image, Grok Imagine · [Repo](https://github.com/segfault42/heliosgen) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/heliosgen/)</sub>

<a name="biniou"></a>
### #&#8288;108 [biniou](https://github.com/woolverine94/biniou) <sub>score [42](../README.md#-how-we-rank "Score 42/100. Adoption: niche (5) · Freshness: active (100) · Maintenance: patchy (33) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.2k · GPL-3.0 · Jan 2027</sub>

**Gradio web UI for local text, image, audio, video and 3D generation.**

biniou is a self-hosted Gradio web UI that bundles dozens of Hugging Face based modules: a llama-cpp chatbot for GGUF models, Whisper speech-to-text, Stable Diffusion and Flux image generation, MusicGen audio, video modules and Shap-E 3D. It runs on CPU from 8GB RAM, with optional CUDA or experimental ROCm, and can work offline once models are downloaded. Install is via one-click scripts for several Linux distributions, a Windows installer, or a Dockerfile.

- **+** Covers text, image, audio, video and 3D generation in one UI
- **+** Runs on CPU only, from 8GB RAM; CUDA and experimental ROCm optional
- **+** Output of one module can be sent as input to another
- **+** Built-in model manager, LoRA and textual inversion support, and offline use after downloads
- **−** AMD64 CPUs only; macOS support is untested and experimental
- **−** Python 3.10 or 3.11 required; Windows install pulls in many system components
- **−** Many modules need 16GB+ RAM; about 200GB disk with default models
- **−** No release tags; updates are weekly commits, mostly new model entries

<sub>RAM ≥ 8 GB · GPU optional · Docker · Needs Python 3.10/3.11, git, ffmpeg, openssl, gcc, Hugging Face model downloads · Models: GGUF, Stable Diffusion, SDXL, Flux, LoRA · [Repo](https://github.com/woolverine94/biniou) · [📖 Docs ↗](https://github.com/Woolverine94/biniou/wiki) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/biniou/)</sub>

<a name="llmsresearch-paperbanana"></a>
### #&#8288;109 [llmsresearch/paperbanana](https://github.com/llmsresearch/paperbanana) <sub>score [41](../README.md#-how-we-rank "Score 41/100. Adoption: known (37) · Freshness: active (94) · Maintenance: weak (0) · Agent-ready: none (15) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.6k · MIT · Sep 2026</sub>

**Generates academic paper diagrams and plots from method text via a multi-agent pipeline.**

Unofficial implementation of the PaperBanana paper. It turns methodology text or PDFs plus a caption into publication-style diagrams using a retriever, planner, stylist, visualizer and critic loop. Statistical plots are rendered from CSV/JSON via VLM-generated matplotlib code. It ships a CLI, Python API, MCP server, Claude Code skills and a local Gradio UI.

- **+** Supports OpenAI, Azure, Gemini, Atlas Cloud and OpenRouter providers, selectable per run
- **+** Batch manifests (YAML/JSON) with composite multi-panel figures and Markdown/HTML reports
- **+** Accepts PDF input with page selection and reference sketch images to guide the planner
- **+** Plots need only a VLM, no image-generation provider; venue style packs are customizable
- **−** Requires a cloud API key; no local model path is described
- **−** README states it may differ from the original paper's system
- **−** Gemini image model is listed at $0.134 per 1K image, so runs cost money
- **−** Reference retrieval draws on a curated set of only 13 example diagrams

<sub>no GPU · Docker · Needs OpenAI, Azure OpenAI, Google Gemini, Atlas Cloud or OpenRouter API key, PyMuPDF (optional, for PDF input), Gradio (optional, for Studio) · Models: gpt-5.2, gpt-image-1.5, gemini-2.5-flash, gemini-3-pro-image-preview, DeepSeek-V3-0324 (Atlas Cloud) · port 7860 · [Repo](https://github.com/llmsresearch/paperbanana) · [▶️ Demo ↗](https://huggingface.co/spaces/llmsresearch/paperbanana) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/llmsresearch-paperbanana/)</sub>

<a name="comfyui-copilot"></a>
### #&#8288;110 [comfyui-copilot](https://github.com/ath-maas/comfyui-copilot) <sub>score [40](../README.md#-how-we-rank "Score 40/100. Adoption: popular (65) · Freshness: recent (67) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 5.6k · MIT · Sep 2026</sub>

**ComfyUI custom node that generates, debugs and rewrites workflows from chat.**

A ComfyUI custom node that adds a chat panel for building workflows from text, debugging broken ones, rewriting the current canvas, and recommending nodes and models. It also includes GenLab, which batch-runs parameter ranges and shows comparison results. Chat and workflow-generation models are configured separately, with OpenAI and LM Studio named as options.

- **+** Debug button finds parameter and connection errors and prompts download of missing models
- **+** GenLab batch-runs parameter ranges and renders visual comparisons
- **+** Chat and workflow-generation models are set separately; OpenAI and LM Studio supported
- **+** Installs as a custom_nodes git clone plus pip requirements
- **−** Hosted API suspended; users must supply their own API key and base URL
- **−** Node info query, job recommendations and workflow generation are being withdrawn
- **−** Models released after May 2025 (e.g. wan2.2) can break workflow rewriting
- **−** Long rewrite contexts interrupt; user must clear context manually

<sub>Needs ComfyUI, Python 3.10+, OpenAI-compatible LLM API key and base URL · Models: OpenAI, LM Studio · [Repo](https://github.com/ath-maas/comfyui-copilot) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/comfyui-copilot/)</sub>

<a name="comfyui-nunchaku"></a>
### #&#8288;111 [comfyui-nunchaku](https://github.com/nunchux-ai/comfyui-nunchaku) <sub>score [40](../README.md#-how-we-rank "Score 40/100. Adoption: known (41) · Freshness: recent (79) · Maintenance: weak (11) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.9k · Apache-2.0 · Sep 2026</sub>

**ComfyUI nodes for running 4-bit SVDQuant diffusion models with Nunchaku.**

ComfyUI plugin that loads 4-bit SVDQuant-quantized diffusion models through the Nunchaku inference engine. It covers FLUX.1, FLUX.1-Kontext-dev, Qwen-Image, Qwen-Image-Edit and Z-Image-Turbo, with LoRA, ControlNet-Union-Pro and a 4-bit T5 encoder. The README says async offloading can bring Qwen-Image transformer VRAM down to about 3 GiB.

- **+** Pre-quantized 4-bit models published on Hugging Face and ModelScope, with example workflows
- **+** Qwen-Image async offloading cuts transformer VRAM to as little as 3 GiB
- **+** Supports multi-LoRA, ControlNet-Union-Pro, FB Cache and FP16 attention
- **+** Wheel installer node, and DeepCompressor for quantizing custom models
- **−** Needs the separate Nunchaku engine wheel installed alongside ComfyUI
- **−** Only works with models quantized for Nunchaku, not arbitrary checkpoints
- **−** Last tagged release is January 2026, while the main branch is newer
- **−** Supported models are limited to the families the maintainers have quantized

<sub>GPU required · Needs ComfyUI, Nunchaku · Models: FLUX.1-dev, FLUX.1-Kontext-dev, Qwen-Image, Qwen-Image-Edit-2509, Z-Image-Turbo · [Repo](https://github.com/nunchux-ai/comfyui-nunchaku) · [▶️ Demo ↗](https://nunchux.ai/) · [📖 Docs ↗](https://nunchaku.tech/docs/ComfyUI-nunchaku/) · [🌐 Site ↗](https://hanlab.mit.edu/projects/svdquant) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/comfyui-nunchaku/)</sub>

<a name="sd-ppp"></a>
### #&#8288;112 [sd-ppp](https://github.com/zombieyang/sd-ppp) <sub>score [40](../README.md#-how-we-rank "Score 40/100. Adoption: niche (30) · Freshness: active (87) · Maintenance: weak (16) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.2k · BSD-3-Clause · Nov 2026</sub>

**Photoshop plugin that sends layers to ComfyUI or cloud image APIs.**

SD-PPP is an unofficial Adobe Photoshop plugin that sends selections, layers or documents to an image-generation backend and returns the results into Photoshop. The 2.0 Beta works with ComfyUI without custom nodes, and with models and apps from replicate.com and runninghub.ai. It requires Photoshop 2025 (PS 26.0) or newer.

- **+** Runs inside Photoshop, so results come back to layers and documents
- **+** 2.0 Beta needs no custom nodes when using ComfyUI
- **+** Reaches hosted models via Replicate and RunningHUB, including Nano-banana and Flux-Kontext
- **+** Keyboard shortcuts and quick selection of areas, layers or documents
- **−** 2.0 Beta requires Photoshop 26.0 (2025) or newer
- **−** Requires an Adobe Photoshop installation
- **−** Source code lives in a separate monorepo; this repo has only the README and assets
- **−** README says GPL-3.0 but detected license is BSD-3-Clause

<sub>Needs Adobe Photoshop 2025 (26.0+), ComfyUI, Replicate or RunningHUB backend · Models: ComfyUI workflows, Replicate models, RunningHUB AI apps, Nano-banana, Flux-Kontext-Pro/Max · [Repo](https://github.com/zombieyang/sd-ppp) · [🌐 Site ↗](https://sdppp.zombee.tech/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/sd-ppp/)</sub>

<a name="movie-narrator"></a>
### #&#8288;113 [movie-narrator](https://github.com/zcbacxc/movie-narrator) <sub>score [40](../README.md#-how-we-rank "Score 40/100. Adoption: niche (6) · Freshness: active (100) · Maintenance: weak (28) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.2k · AGPL-3.0 · Dec 2026</sub>

**CLI that turns a movie title into a narrated recap video with subtitles.**

Movie Narrator is a Python CLI (`mn create`) that runs a 16-step pipeline. It researches the plot via TMDB, writes a recap script with an OpenAI-compatible LLM, synthesizes narration with Edge-TTS, generates SRT subtitles and renders final.mp4. It defaults to a local Ollama LLM and can match scenes from a supplied video, translate subtitles and mix background music.

- **+** One `mn create` command produces narration audio, SRT, script.md, clips and final.mp4
- **+** Works with any OpenAI-compatible LLM; defaults to local Ollama, with provider guides
- **+** Soft steps degrade gracefully when optional deps are missing; `--strict` aborts instead
- **+** Pluggable TTS backends, including built-in openai and mimo for commercial use
- **−** Default Edge-TTS uses an unofficial interface, personal and non-commercial use only
- **−** AGPL-3.0-or-later license restricts closed-source network deployments
- **−** Web UI ships as a separate package, movie-narrator-web
- **−** ML extra (WhisperX, FunASR) is skipped on Python 3.14+

<sub>Docker + Compose · Needs Ollama or OpenAI-compatible LLM API, Edge-TTS, TMDB · Models: OpenAI-compatible LLM APIs, Ollama (qwen2.5:7b in example config), WhisperX, faster-whisper, FunASR · [Repo](https://github.com/zcbacxc/movie-narrator) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/movie-narrator/)</sub>

<a name="stable-video-infinity"></a>
### #&#8288;114 [stable-video-infinity](https://github.com/vita-epfl/stable-video-infinity) <sub>score [39](../README.md#-how-we-rank "Score 39/100. Adoption: known (38) · Freshness: active (94) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.6k · MIT · Sep 2026</sub>

**LoRA adapters for Wan video models that generate arbitrarily long videos clip by clip.**

Stable Video Infinity provides LoRA adapters, training and evaluation scripts for Wan 2.1 I2V 14B (and Wan 2.2 on a separate branch). They extend image-to-video generation to long videos by continuing clip by clip, using error recycling to limit drift. Variants cover single-scene (SVI-Shot, SVI-2.0), multi-scene (SVI-Film) and cartoon use, with an official ComfyUI workflow.

- **+** Only LoRA adapters are tuned, so custom SVI training needs little data
- **+** Training and evaluation scripts, datasets and weights are published, on Hugging Face and ModelScope
- **+** Official ComfyUI workflow supports a separate prompt for each clip
- **+** Community reports and demos of 1 to 14 minute videos without color drift
- **−** Tested on an A100 80G; needs the 14B Wan base weights
- **−** Wan 2.2 support lives on a separate branch; main branch is Wan 2.1
- **−** Wrong workflow use causes degradation; each clip needs a different seed
- **−** Official ComfyUI release covers only SVI-Shot; SVI-Film workflow is not published

<sub>GPU required · Needs Wan2.1-I2V-14B-480P weights, PyTorch, flash-attn, ffmpeg, ComfyUI (optional) · Models: Wan 2.1 I2V 14B, Wan 2.2, safetensors LoRA · [Repo](https://github.com/vita-epfl/stable-video-infinity) · [📖 Docs ↗](https://arxiv.org/abs/2510.09212) · [🌐 Site ↗](https://stable-video-infinity.github.io/homepage/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/stable-video-infinity/)</sub>

<a name="boogu-image"></a>
### #&#8288;115 [boogu-image](https://github.com/boogu-project/boogu-image) <sub>score [39](../README.md#-how-we-rank "Score 39/100. Adoption: niche (2) · Freshness: active (100) · Maintenance: weak (27) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.0k · Apache-2.0 · Oct 2026</sub>

**10B image generation and editing model family with bilingual text rendering.**

Boogu-Image-0.1 is a family of 10B-parameter text-to-image and image-editing checkpoints (Base, Turbo, Edit, Edit-Turbo, plus fp8 variants) with PyTorch inference scripts. Turbo variants are distilled to 4 steps; Base and Edit use 25 to 50 steps and support 1K to 2K output. It targets Chinese and English text rendering, posters and photography, and is also reachable through ComfyUI and vLLM-Omni.

- **+** Four-step Turbo and Edit-Turbo variants for fast generation
- **+** fp8 checkpoints available for Base, Edit and Turbo
- **+** Chinese and English text rendering, including in-image text editing
- **+** ComfyUI nodes and vLLM-Omni recipe exist; several public online demos
- **−** Edit models accept only one reference image
- **−** Turbo supports 1K resolution only; Edit results are more stable at 1K than 2K
- **−** Described as a research project, not an official model release
- **−** CUDA with flash-attn on Linux x86_64 expected; NPU support is on a separate branch

<sub>GPU required · Needs PyTorch, flash-attn, Hugging Face CLI, Qwen3-VL-32B-Instruct (optional prompt rewriter) · Models: Boogu-Image-0.1-Base, Boogu-Image-0.1-Turbo, Boogu-Image-0.1-Edit, Boogu-Image-0.1-Edit-Turbo, fp8 variants · [Repo](https://github.com/boogu-project/boogu-image) · [▶️ Demo ↗](http://demo-base.boogu.org/) · [🌐 Site ↗](https://boogu.org) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/boogu-image/)</sub>

<a name="duix-avatar"></a>
### #&#8288;116 [duix-avatar](https://github.com/duixcom/duix-avatar) <sub>score [37](../README.md#-how-we-rank "Score 37/100. Adoption: widely used (87) · Freshness: slowing (34) · Maintenance: weak (3) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 17k · custom license · Apr 2026</sub>

**Offline talking-avatar video generator with voice cloning and lip-sync.**

Duix.Avatar clones a person's face and voice from a short video, then renders lip-synced videos driven by text or audio. It runs as an Electron client plus Docker services for ASR (fun-asr), TTS (fish-speech-ziming) and video synthesis, all on a local NVIDIA GPU. The services expose local HTTP endpoints for voice synthesis (port 18180) and video synthesis (port 8383).

- **+** Runs fully offline; all compute is local, so no footage leaves the machine
- **+** Exposes local HTTP APIs for audio synthesis (18180) and video synthesis (8383)
- **+** Scripts supported in eight languages, including English, Chinese, Japanese and Spanish
- **+** Clients for Windows (installer) and Ubuntu 22.04 (AppImage); lite compose file available
- **−** Requires an NVIDIA GPU; services will not start without one
- **−** Heavy setup: about 70GB of image downloads and 100GB free disk recommended
- **−** Non-real-time only; interactive avatars are routed to the paid duix.com service
- **−** Custom license: enterprises above 100,000 users or 10M USD revenue need a commercial agreement

<sub>RAM ≥ 32 GB · GPU required · Compose · Needs Docker, NVIDIA Container Toolkit, Node.js 18, guiji2025/fun-asr, guiji2025/fish-speech-ziming, guiji2025/duix.avatar · Models: fun-asr, fish-speech-ziming · [Repo](https://github.com/duixcom/duix-avatar) · [🌐 Site ↗](http://www.duix.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/duix-avatar/)</sub>

<a name="fluxgym"></a>
### #&#8288;117 [FluxGym](https://github.com/cocktailpeanut/fluxgym) <sub>score [36](../README.md#-how-we-rank "Score 36/100. Adoption: known (46) · Freshness: recent (75) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.3k · MIT · Jul 2026</sub>

**Web UI for training FLUX LoRAs on 12 to 20 GB GPUs.**

Gradio front end (forked from AI-Toolkit) over Kohya sd-scripts that trains FLUX.1-dev LoRAs with 12 GB, 16 GB or 20 GB VRAM presets. Upload images, caption them with a trigger word and press start; base models download automatically and an Advanced tab exposes every sd-scripts flag. Runs via Pinokio, a manual venv or docker compose on port 7860, for hobbyists training FLUX LoRAs on consumer GPUs.

- **+** VRAM presets for 12, 16 and 20 GB cards
- **+** Advanced tab is generated from sd-scripts flags, so every option is reachable
- **+** Sample images every N steps with fixed seeds to watch the LoRA evolve
- **+** Publish trained LoRAs to Hugging Face from the UI
- **−** FLUX.1 only (dev, dev2pro, schnell); schnell results are called not recommended
- **−** Manual install clones sd-scripts separately and uses PyTorch nightly builds
- **−** Docker image must be built locally; PUID and PGID must match your user
- **−** Last commit July 2026

<sub>GPU required · Docker + Compose · Needs kohya-ss/sd-scripts (sd3 branch) · Models: Flux1-dev, Flux1-dev2pro, Flux1-schnell, custom bases via models.yaml · port 7860 · [Repo](https://github.com/cocktailpeanut/fluxgym) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/fluxgym/)</sub>

<a name="video2x"></a>
### #&#8288;118 [video2x](https://github.com/k4yt3x/video2x) <sub>score [35](../README.md#-how-we-rank "Score 35/100. Adoption: widely used (91) · Freshness: quiet (16) · Maintenance: weak (9) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 23k · AGPL-3.0 · Mar 2026</sub>

**Video upscaler and frame interpolator using Real-ESRGAN, Real-CUGAN, RIFE and Anime4K.**

Video2X is a C/C++ tool that upscales video and interpolates frames using Anime4K v4, Real-ESRGAN, Real-CUGAN and RIFE, running through ncnn and Vulkan. It ships a Qt6 GUI and installer for Windows, plus AUR packages and an AppImage for Linux. The README states it needs no extra disk space during processing beyond the final output.

- **+** Runs on any Vulkan GPU from NVIDIA, AMD or Intel, not just CUDA cards
- **+** Supports upscaling and frame interpolation, plus custom MPV-compatible GLSL shaders
- **+** Windows GUI installer, Linux AppImage and AUR packages, and a container image
- **+** Temporary files are not written during processing, per the README
- **−** Precompiled binaries require a CPU with AVX2 support
- **−** Last tagged release is 2025-01-24, older than recent commits
- **−** AGPL-3.0 license may constrain use in hosted services
- **−** Bundled demo videos are marked outdated in the README

<sub>GPU required · Needs Vulkan, FFmpeg, ncnn · Models: Real-ESRGAN, Real-CUGAN, RIFE, Anime4K v4, MPV GLSL shaders · [Repo](https://github.com/k4yt3x/video2x) · [▶️ Demo ↗](https://colab.research.google.com/drive/1gWEwcA9y57EsxwOjmLNmNMXPsafw0kGo) · [📖 Docs ↗](https://docs.video2x.org/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/video2x/)</sub>

<a name="causal-forcing"></a>
### #&#8288;119 [causal-forcing](https://github.com/thu-ml/causal-forcing) <sub>score [35](../README.md#-how-we-rank "Score 35/100. Adoption: niche (3) · Freshness: active (100) · Maintenance: weak (13) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.1k · Apache-2.0 · Nov 2026</sub>

**Distillation recipe and checkpoints for real-time autoregressive video generation.**

Causal Forcing is a training and inference codebase from Tsinghua that distills bidirectional Wan2.1 video diffusion models into autoregressive few-step generators. It initializes asymmetric DMD with causal ODE or, in Causal Forcing++, causal consistency distillation, and releases chunk-wise 4-step and frame-wise 1/2/4-step checkpoints. Frame-wise models support T2V and I2V; a Rolling Forcing extension covers minute-long video.

- **+** Released 1-, 2- and 4-step frame-wise checkpoints plus chunk-wise 4-step on Hugging Face
- **+** Frame-wise models handle T2V and I2V by conditioning the first latent frame
- **+** Causal CD option removes the need to generate ODE paired data
- **+** Full three-stage training pipeline with configs, plus inference CLI and a long-video extension
- **−** Research code: CLI scripts only, no web UI or server; ComfyUI node is a third-party repo
- **−** Training examples use 8 nodes x 8 GPUs; the ODE dataset is about 300 GB
- **−** Base models do not natively exceed 81 frames; long video needs a separate extension
- **−** BF16 training can collapse in the CD/DMD stages; FP32 is suggested

<sub>GPU required · Needs PyTorch, flash-attn, OpenAI CLIP, Hugging Face CLI, Wan2.1-T2V-1.3B weights · Models: Wan2.1-T2V-1.3B, Wan2.1-T2V-14B, HY1.5-TI2V-8B · [Repo](https://github.com/thu-ml/causal-forcing) · [📖 Docs ↗](https://my.feishu.cn/wiki/AjBSwcjpqiN0ECkodIWcGDcMn4e?from=from_copylink) · [🌐 Site ↗](https://thu-ml.github.io/CausalForcing.github.io) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/causal-forcing/)</sub>

<a name="videoclaw"></a>
### #&#8288;120 [videoclaw](https://github.com/hitsz-tmg/videoclaw) <sub>score [34](../README.md#-how-we-rank "Score 34/100. Adoption: niche (26) · Freshness: active (86) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.0k · MIT · Aug 2026</sub>

**Staged pipeline that turns a story idea into an edited AI video.**

VideoClaw runs a six-stage workflow: script, character and scene design, storyboard, reference images, video clips, and final edit. Each stage's output can be reviewed, edited and regenerated in a web UI (backend on port 8000, frontend on 3000), or driven from OpenClaw, WeChat and Feishu. It calls hosted APIs such as Qwen, Seedream, Wan and Kling rather than running models locally.

- **+** Every stage output is editable and regenerable, so no restart from scratch
- **+** Three video modes: first frame, first-last frame, reference images
- **+** Also includes story continuation, narration video, motion transfer and digital-human pipelines
- **+** Providers and default models set in a settings page or config.yaml
- **−** Needs third-party API keys; no local model inference described
- **−** Requires Python, Node.js 18+, npm and ffmpeg; no Docker setup
- **−** Only first-frame mode is described as well tested
- **−** README and UI are primarily Chinese; English README is separate

<sub>no GPU · Needs Python 3.9+, Node.js 18+, npm 9+, ffmpeg, uv, Hosted model API keys · Models: OpenAI, Gemini, DeepSeek, DashScope (Qwen, Wan), Volcengine ARK (Seedream) · port 3000 · [Repo](https://github.com/hitsz-tmg/videoclaw) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/videoclaw/)</sub>

<a name="comfyui-mixlab-nodes"></a>
### #&#8288;121 [comfyui-mixlab-nodes](https://github.com/mixlabpro/comfyui-mixlab-nodes) <sub>score [34](../README.md#-how-we-rank "Score 34/100. Adoption: niche (24) · Freshness: recent (70) · Maintenance: weak (19) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.9k · MIT · Nov 2026</sub>

**ComfyUI custom node pack for prompts, layers, LLM calls and web-app export.**

A ComfyUI custom node collection that adds LLM nodes (OpenAI-compatible endpoints, Siliconflow, local servers), prompt tools, image layer compositing, background removal, TripoSR 3D, and speech nodes. Its AppInfo node turns a workflow into a web app with chosen input and output nodes. It also adds screen-share input and fal.ai video generation nodes (Kling, RunwayGen3, LumaDreamMachine).

- **+** AppInfo node publishes a workflow as a web app with selectable input and output nodes
- **+** LLM nodes accept any OpenAI-compatible URL, including local servers and Azure OpenAI
- **+** Includes rembg, TripoSR, LaMa inpainting and MiniCPM-V 2.6 int4 (about 7GB GPU memory)
- **+** MIT licensed; installs by cloning into custom_nodes and running pip requirements
- **−** Last tagged release is 2024-10-14, though commits continue
- **−** Requires a running ComfyUI install; not usable standalone
- **−** Several models must be downloaded manually into specific models/ subfolders
- **−** README mixes Chinese and English and has no structured docs; LaMa needs manual install

<sub>GPU optional · Needs ComfyUI, Python 3.11, PyTorch 2.3.1+cu121, fal.ai API (video nodes), Siliconflow API (optional) · Models: OpenAI-compatible LLM APIs, MiniCPM-V 2.6 int4, TripoSR, rembg models, LaMa · port 8189 · [Repo](https://github.com/mixlabpro/comfyui-mixlab-nodes) · [🌐 Site ↗](https://www.mixcomfy.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/comfyui-mixlab-nodes/)</sub>

<a name="mova"></a>
### #&#8288;122 [mova](https://github.com/openmoss/mova) <sub>score [34](../README.md#-how-we-rank "Score 34/100. Adoption: niche (5) · Freshness: active (100) · Maintenance: weak (7) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.2k · Apache-2.0 · Nov 2026</sub>

**Open video and synchronized audio generation model with LoRA training code.**

MOVA is a foundation model that generates video and synchronized audio, including lip-synced speech and sound effects, in a single inference pass. It pairs pre-trained video and audio towers through bidirectional cross-attention. The repo provides 360p and 720p weights, torchrun inference, LoRA training configs, evaluation code, SGLang serving and a Streamlit workflow.

- **+** Generates video and audio in one pass instead of a cascaded pipeline
- **+** Weights, inference, LoRA training and evaluation code are all released
- **+** SGLang multi-GPU serving exposes a /v1/videos HTTP endpoint
- **+** Group offload brings 8-second 360p inference down to 12 GB VRAM
- **−** Offloaded inference needs 66.7 to 76.7 GB of host RAM
- **−** Group offload takes 22.8 s per step on H100, 42.3 s on RTX 4090
- **−** LoRA training on a 4090 needs about 80 GB host RAM, 600 s per step
- **−** Diffusers integration is still unchecked on the TODO list

<sub>RAM ≥ 66.7 GB · GPU required · Needs PyTorch, conda, Hugging Face CLI, SGLang (optional), ComfyUI (optional) · Models: MOVA-360p, MOVA-720p, LoRA fine-tuning, Ascend NPU · port 30002 · [Repo](https://github.com/openmoss/mova) · [🌐 Site ↗](https://www.moss-ai.com/models/mova) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/mova/)</sub>

<a name="bernini"></a>
### #&#8288;123 [bernini](https://github.com/bytedance/bernini) <sub>score [33](../README.md#-how-we-rank "Score 33/100. Adoption: niche (12) · Freshness: active (81) · Maintenance: weak (17) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.4k · Apache-2.0 · Aug 2026</sub>

**Video generation and editing with an MLLM planner and Wan-based DiT renderer.**

Bernini is a ByteDance research codebase for video and image generation and editing. It pairs a Qwen2.5-VL-7B semantic planner with a Wan-based DiT renderer, and also ships Bernini-R, a renderer-only variant in 14B and 1.3B sizes. Tasks (t2i, i2i, t2v, v2v, rv2v, r2v) run from JSON case files or a Gradio demo, and training code is released for Bernini-R.

- **+** Weights on Hugging Face for full Bernini (7+14B) and Bernini-R (14B, 1.3B)
- **+** Six tasks share one interface: t2i, i2i, t2v, v2v, rv2v, r2v
- **+** Bernini-R training code and guide are released
- **+** Includes a Gradio UI and JSON case files for reproducible runs
- **−** Requires a CUDA GPU; H100-class recommended for FlashAttention-3
- **−** Pinned to torch 2.7.1+cu126 and Python 3.11.2, plus Open-VeOmni from git
- **−** 1.3B variant lags the 14B on complex tasks such as human generation
- **−** Recommended prompt enhancer needs an external OpenAI-compatible endpoint

<sub>GPU required · Needs PyTorch 2.7.1+cu126, diffusers 0.35.2, Open-VeOmni, FlashAttention-2/3 (optional), OpenAI-compatible endpoint (optional, prompt enhancer) · Models: Bernini-Diffusers, Bernini-Diffusers-v2, Bernini-R 14B, Bernini-R 1.3B, Wan2.2-T2V-A14B · [Repo](https://github.com/bytedance/bernini) · [🌐 Site ↗](https://bernini-ai.github.io/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/bernini/)</sub>

<a name="stable-diffusion-videos"></a>
### #&#8288;124 [stable-diffusion-videos](https://github.com/nateraw/stable-diffusion-videos) <sub>score [32](../README.md#-how-we-rank "Score 32/100. Adoption: popular (59) · Freshness: quiet (13) · Maintenance: patchy (33) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.7k · Apache-2.0 · Dec 2025</sub>

**Python library that morphs between Stable Diffusion prompts to make videos.**

Provides a StableDiffusionWalkPipeline that interpolates between prompt and seed pairs in latent space and renders the frames into a video. It can take an audio file so the interpolation rate follows the music, and includes an Interface class that launches a web UI. Installed with pip, with a Colab notebook and example scripts.

- **+** Audio-driven interpolation lets videos move to the beat of a supplied track
- **+** Short API: one walk() call takes prompts, seeds, fps and step counts
- **+** Installs with pip; Colab notebook available for trying it without local setup
- **+** Built-in Interface class launches a UI from an existing pipeline
- **−** README examples use Stable Diffusion v1-4 only; newer model families are not documented
- **−** Real-ESRGAN upsampling is commented out because of package issues
- **−** Apple M1 requires float32 on MPS, since float16 is unavailable
- **−** Documentation is limited to the README and an examples folder

<sub>GPU optional · Needs PyTorch · Models: Stable Diffusion v1-4 (CompVis) · [Repo](https://github.com/nateraw/stable-diffusion-videos) · [▶️ Demo ↗](https://colab.research.google.com/github/nateraw/stable-diffusion-videos/blob/main/stable_diffusion_videos.ipynb) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/stable-diffusion-videos/)</sub>

<a name="latte"></a>
### #&#8288;125 [latte](https://github.com/vchitect/latte) <sub>score [32](../README.md#-how-we-rank "Score 32/100. Adoption: niche (26) · Freshness: active (80) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.9k · Apache-2.0 · Aug 2026</sub>

**PyTorch latent diffusion transformer for text-to-video and class-conditional video.**

Official PyTorch implementation of Latte, a latent diffusion transformer for video generation. It ships pre-trained weights for FaceForensics, SkyTimelapse, Taichi-HD and UCF101 (256x256), plus Latte-1 for text-to-video and text-to-image. Latte-1 also runs through the diffusers LattePipeline, where 4/8-bit quantization cuts GPU memory from 17 GB to 9 GB.

- **+** Includes training code: torchrun DDP, Slurm scripts and PyTorch Lightning variants
- **+** Latte-1 runs via diffusers LattePipeline (diffusers 0.30.0 or newer)
- **+** 4/8-bit quantization reduces inference GPU memory from 17 GB to 9 GB
- **+** Supports both text-to-video and text-to-image, with checkpoints on Hugging Face
- **−** Research code driven by shell scripts and YAML configs; no web UI or API server
- **−** Dataset-specific checkpoints are class-conditional, not text-prompted
- **−** No Docker image; setup relies on a Conda environment file
- **−** No tagged releases

<sub>GPU optional · Needs PyTorch, Conda, diffusers>=0.30.0 (for LattePipeline) · Models: Latte-1 (T2V, T2I), FaceForensics, SkyTimelapse, Taichi-HD, UCF101 · [Repo](https://github.com/vchitect/latte) · [▶️ Demo ↗](https://huggingface.co/spaces/maxin-cn/Latte-1) · [🌐 Site ↗](https://maxin-cn.github.io/latte_project/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/latte/)</sub>

<a name="stableavatar"></a>
### #&#8288;126 [stableavatar](https://github.com/francis-rings/stableavatar) <sub>score [32](../README.md#-how-we-rank "Score 32/100. Adoption: niche (9) · Freshness: active (97) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.3k · MIT · Sep 2026</sub>

**Audio-driven talking-avatar video generation from one image, built on Wan2.1-1.3B.**

StableAvatar is a video diffusion transformer that generates talking-avatar videos from a reference image, an audio file and a text prompt. It uses a time-step-aware audio adapter and sliding-window latent fusion to keep identity and lip sync stable over long clips. The repo ships inference scripts, a Gradio app, multi-GPU inference, and full-finetune, LoRA and training code.

- **+** Generates long videos at 512x512, 480x832 or 832x480 from the 1.3B checkpoint
- **+** GPU memory modes reach about 3 GB with sequential CPU offload
- **+** Includes training, full finetuning, LoRA and audio, vocal and lip-mask preprocessing
- **+** Multi-GPU inference via Ulysses/ring degrees and optional FSDP; Gradio app included
- **−** Audio Native Guidance inference code and StableAvatar-pro are not yet released
- **−** Only the 1.3B basic checkpoint is available, limited to three resolutions
- **−** Output video has no audio track; ffmpeg is needed to merge it
- **−** Hosted Hugging Face demo is Pro-only; no Docker setup

<sub>GPU required · Needs PyTorch 2.6 (CUDA 12.4) or 2.7 (CUDA 12.8, Blackwell), Wan2.1-Fun-V1.1-1.3B-InP weights, wav2vec2-base-960h, ffmpeg, flash_attn (optional) · Models: StableAvatar-1.3B, Wan2.1-1.3B, wav2vec2-base-960h, Kim_Vocal_2.onnx · [Repo](https://github.com/francis-rings/stableavatar) · [▶️ Demo ↗](https://huggingface.co/spaces/YinmingHuang/StableAvatar) · [🌐 Site ↗](https://francis-rings.github.io/StableAvatar) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/stableavatar/)</sub>

<a name="youtube-shorts-pipeline"></a>
### #&#8288;127 [youtube-shorts-pipeline](https://github.com/rushindrasinha/youtube-shorts-pipeline) <sub>score [31](../README.md#-how-we-rank "Score 31/100. Adoption: known (36) · Freshness: recent (68) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.5k · MIT · Jun 2026</sub>

**CLI that turns a topic into a captioned, voiced YouTube Short.**

Verticals v3 is a Python CLI that runs a pipeline from topic to uploaded YouTube Short: DuckDuckGo research, LLM script, Gemini Imagen b-roll, TTS voiceover, Whisper captions, and ffmpeg assembly with music. YAML niche profiles (15 built in) set tone, visuals, caption style and music per stage. Stages are resumable, and the README puts cost at roughly $0.04 to $0.11 per video.

- **+** YAML niche profiles shape script, visuals, captions and music; 15 ship built in
- **+** Supports Claude, Gemini, GPT, Ollama, MiniMax and Claude CLI for script generation
- **+** Resumable stages plus draft-only and dry-run modes for reviewing scripts before spending
- **+** Edge TTS voiceover is free; README lists ~$0.04 budget and ~$0.11 premium per video
- **−** Only YouTube upload is implemented; TikTok, Reels and X upload are not shipped
- **−** No Docker, web UI or Colab; CLI only
- **−** B-roll depends on Gemini Imagen, falling back to solid-color frames on failure
- **−** README says it is unsuited to cinematic or live-footage videos

<sub>GPU optional · Needs ffmpeg, Whisper, Gemini API key (Imagen), YouTube OAuth, Ollama (optional), Edge TTS · Models: Claude, Gemini, GPT, Ollama, MiniMax · [Repo](https://github.com/rushindrasinha/youtube-shorts-pipeline) · [🌐 Site ↗](https://verticals.gg) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/youtube-shorts-pipeline/)</sub>

<a name="generative-models"></a>
### #&#8288;128 [generative-models](https://github.com/stability-ai/generative-models) <sub>score [30](../README.md#-how-we-rank "Score 30/100. Adoption: widely used (93) · Freshness: quiet (0) · Maintenance: weak (8) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 27k · MIT · Dec 2025</sub>

**Stability AI reference code for SDXL, Stable Video Diffusion, SV3D and SV4D.**

Config-driven PyTorch codebase (the `sgm` package) from Stability AI for sampling and training diffusion models: SDXL 0.9/1.0, SDXL-Turbo, Stable Video Diffusion, SV3D and SV4D 2.0. It ships Streamlit and Gradio demos plus standalone sampling scripts, with PyTorch Lightning training configs. Weights are downloaded separately from Hugging Face into `checkpoints/`.

- **+** Covers text-to-image, image-to-video, multi-view (SV3D) and video-to-4D (SV4D 2.0) in one repo
- **+** Config-driven modules via YAML and instantiate_from_config, with example training configs
- **+** Streamlit and Gradio demos plus simple CLI sampling scripts
- **+** Low-VRAM flags such as --encoding_t, --decoding_t and --img_size for video models
- **−** Last release was 2023-07-27; newer models are announced only in the README
- **−** Weights not bundled; several have research-only or RAIL++-M licenses separate from the MIT code
- **−** Tested on Python 3.10 only; package does not declare dependencies
- **−** Manual install of PyTorch, requirements and sdata; no Docker image

<sub>GPU required · Needs PyTorch 2.0, PyTorch Lightning, Streamlit, Hugging Face model weights, Stability-AI/datapipelines (sdata), rembg (optional) · Models: SDXL-base-1.0, SDXL-refiner-1.0, SDXL-Turbo, Stable Video Diffusion (SVD, SVD-XT), SV3D_u · [Repo](https://github.com/stability-ai/generative-models) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/generative-models/)</sub>

<a name="hunyuan3d-2"></a>
### #&#8288;129 [hunyuan3d-2](https://github.com/tencent-hunyuan/hunyuan3d-2) <sub>score [30](../README.md#-how-we-rank "Score 30/100. Adoption: widely used (86) · Freshness: quiet (0) · Maintenance: weak (12) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 16k · custom license · Oct 2025</sub>

**Image-to-3D mesh and texture generation models from Tencent.**

Hunyuan3D 2.0 generates textured 3D assets in two stages: a flow-based diffusion transformer (Hunyuan3D-DiT) produces a mesh from an image, then Hunyuan3D-Paint creates a texture map. It ships a diffusers-style Python API, a Gradio app, an HTTP API server and a Blender addon, with multiview, mini and turbo variants of the shape model. Shape generation needs about 6 GB VRAM, and shape plus texture about 16 GB.

- **+** Two-stage pipeline lets Paint texture handcrafted meshes as well as generated ones
- **+** Variants cover multiview input, 0.6B mini, and turbo/fast distilled models
- **+** Several interfaces: Python API, Gradio app, HTTP API server, Blender addon
- **+** Shape-only generation runs in about 6 GB VRAM
- **−** Texture generation needs custom_rasterizer and differentiable_renderer built from source
- **−** Full shape plus texture generation needs about 16 GB VRAM
- **−** License is reported as NOASSERTION; terms must be checked in the repo
- **−** No Docker image or tagged release; TensorRT version still unchecked in the plan

<sub>GPU required · Needs PyTorch, Gradio, trimesh, Hugging Face model weights · Models: Hunyuan3D-DiT, Hunyuan3D-Paint, Hunyuan3D-2mini, Hunyuan3D-2mv, Hunyuan3D-Delight · port 8080 · [Repo](https://github.com/tencent-hunyuan/hunyuan3d-2) · [▶️ Demo ↗](https://huggingface.co/spaces/tencent/Hunyuan3D-2) · [📖 Docs ↗](https://3d-models.hunyuan.tencent.com/) · [🌐 Site ↗](https://3d.hunyuan.tencent.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/hunyuan3d-2/)</sub>

<a name="gbro-collage-broll"></a>
### #&#8288;130 [gbro-collage-broll](https://github.com/pyang5166/gbro-collage-broll) <sub>score [30](../README.md#-how-we-rank "Score 30/100. Adoption: niche (29) · Freshness: recent (71) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.2k · MIT · Jul 2026</sub>

**Agent skill that turns a voiceover line into a paper-collage B-roll clip.**

An agent skill for Codex or Claude-style skill directories that converts a roughly 5-second voiceover line into a halftone paper-collage assemble-from-empty video. It runs a three-gate approval flow (metaphor, still frame, video) and renders the clip with gemini-omni-flash-preview first/last-frame generation. Output is a silent 9:16, 720x1280, 24fps, 5-second MP4.

- **+** Metaphor and still-frame gates run before any video spend, so bad ideas cost little
- **+** Includes QA: per-second frame extraction, empty first-frame check, last-frame comparison
- **+** Batch mode lets only approved items move on to the next stage
- **+** Bundled generation scripts and a setup self-check script
- **−** Gate 2 stills depend on Codex's built-in image_gen tool
- **−** Video generation needs a Gemini API key and is billed per use
- **−** Defaults to a preview model; other models only when explicitly requested
- **−** First frame may show slight paper edges; strict empty start needs another editor

<sub>no GPU · Needs GEMINI_API_KEY, Codex image_gen tool, Python >= 3.10, google-genai >= 2.10.0, ffmpeg, ffprobe · Models: gemini-omni-flash-preview · [Repo](https://github.com/pyang5166/gbro-collage-broll) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/gbro-collage-broll/)</sub>

<a name="citygaussian"></a>
### #&#8288;131 [citygaussian](https://github.com/linketic/citygaussian) <sub>score [30](../README.md#-how-we-rank "Score 30/100. Adoption: niche (10) · Freshness: recent (58) · Maintenance: patchy (33) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.3k · custom license · Aug 2026</sub>

**Gaussian splatting for large-scale 3D scene reconstruction.**

CityGaussian reconstructs large scenes from posed images using 3D Gaussian splatting across multiple GPUs. It extracts meshes, renders videos along camera trajectories, and jointly refines camera poses and Gaussians when COLMAP poses are imprecise.

- **+** Splits reconstruction across multiple GPUs with adjustable memory use.
- **+** Provides V2 checkpoints for five benchmark scenes.
- **+** Includes a web viewer through Gaussian Lightning v0.10.1.
- **−** Skips training blocks with fewer than 50 assigned images.
- **−** Reducing depth_ratio to 0.0 improves road continuity but worsens surface reconstruction.
- **−** V1-style level of detail remains unimplemented on the main branch.

<sub>Needs Gaussian Lightning v0.10.1 · Models: 3D Gaussian Splatting · [Repo](https://github.com/linketic/citygaussian) · [📖 Docs ↗](https://github.com/linketic/citygaussian/blob/120cab417a7c1516bb6aa9752067b81b2011e5b3/doc/installation.md) · [🌐 Site ↗](https://dekuliutesla.github.io/CityGaussianV2/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/citygaussian/)</sub>

<a name="instant-ngp"></a>
### #&#8288;132 [instant-ngp](https://github.com/nvlabs/instant-ngp) <sub>score [29](../README.md#-how-we-rank "Score 29/100. Adoption: widely used (88) · Freshness: quiet (8) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 18k · custom license · Feb 2026</sub>

**Interactive training and rendering for NeRFs and other neural graphics.**

Instant-NGP trains and renders neural radiance fields (NeRFs), signed distance functions, neural images, and neural volumes. It uses tiny-cuda-nn to train a neural network with multiresolution hash encoding. The GUI lets users explore scenes in OpenXR and render keyframed camera paths to MP4.

- **+** Converts trained NeRFs and signed distance functions to meshes.
- **+** Saves and reloads trained models as snapshots from the GUI or Python.
- **+** Runs headlessly through the command line or Python.
- **+** Optimizes camera poses and lens parameters during NeRF training.
- **−** Requires an NVIDIA GPU.
- **−** Linux users and anyone using the Python bindings must build from source.
- **−** Only VR rendering can use multiple GPUs, with one GPU per eye.

<sub>GPU required · Needs CUDA 11.5+ on Windows or 10.2+ on Linux (recommended for source builds), CMake 3.21+ (source builds), C++14 compiler (source builds), Python 3.8+ (optional bindings), OptiX 7.6+ (optional for faster mesh SDF training), Vulkan SDK (optional for DLSS), OpenXR-compatible runtime (for VR) · Models: Neural radiance fields (NeRF), Signed distance functions (SDF), Neural images, Neural volumes · [Repo](https://github.com/nvlabs/instant-ngp) · [📖 Docs ↗](https://github.com/NVlabs/instant-ngp/blob/master/docs/nerf_dataset_tips.md) · [🌐 Site ↗](https://nvlabs.github.io/instant-ngp) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/instant-ngp/)</sub>

<a name="jaaz"></a>
### #&#8288;133 [jaaz](https://github.com/11cafe/jaaz) <sub>score [29](../README.md#-how-we-rank "Score 29/100. Adoption: popular (68) · Freshness: quiet (17) · Maintenance: weak (11) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 6.8k · custom license · Mar 2026</sub>

**Infinite-canvas agent for generating images and video from prompts or sketches.**

Jaaz is a desktop app (Windows, macOS) with an infinite canvas and a chat agent that generates images and video. It calls cloud models such as GPT-4o, Midjourney, VEO3 and Kling, or local ones through ComfyUI and Ollama. The server is Python 3.12+ and the front end is React, so it can also be built manually on Linux.

- **+** Works with both cloud video/image APIs and local ComfyUI models
- **+** Sketch and arrow input on the canvas, so prompts are optional
- **+** Manual build path from source: React front end plus Python server
- **+** Prebuilt Windows and macOS releases on GitHub
- **−** License is not identified (NOASSERTION); commercial terms unclear, with a separate paid enterprise edition
- **−** README gives no RAM, VRAM or hardware requirements
- **−** No Docker image in the repo; Docker is only offered with the paid edition
- **−** Last release is 2025-08-09; manual install steps clone a different repo name (localart)

<sub>GPU optional · Needs Python >=3.12, Node.js/npm, ComfyUI (optional), Ollama (optional) · Models: GPT-4o, Midjourney, VEO3, Kling, Seedance · [Repo](https://github.com/11cafe/jaaz) · [📖 Docs ↗](https://mxnpt25l6k.feishu.cn/docx/LvcTdlVbFoRAZWxnhBYcqVydnpc) · [🌐 Site ↗](https://jaaz.app) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/jaaz/)</sub>

<a name="magic123"></a>
### #&#8288;134 [magic123](https://github.com/guochengqian/magic123) <sub>score [29](../README.md#-how-we-rank "Score 29/100. Adoption: niche (19) · Freshness: recent (77) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.6k · Apache-2.0 · Jul 2026</sub>

**Image-to-3D object generation using combined 2D and 3D diffusion priors.**

Official PyTorch implementation of the ICLR 2024 Magic123 paper. It turns a single image into a textured 3D mesh in two stages: a coarse NeRF, then DMTet refinement, guided by Stable Diffusion 1.5 (2D prior) and Zero-1-to-3 (3D prior). Built on Stable-DreamFusion, it exports .obj meshes with materials and textures.

- **+** Combines SD 1.5 and Zero-1-to-3 guidance, with a weight to trade detail against 3D consistency
- **+** Two-stage NeRF then DMTet pipeline exports textured .obj meshes usable in Blender or MeshLab
- **+** Preprocessed demo and RealFusion examples are included, plus scripts for 2D-only and 3D-only ablations
- **+** Includes metric utilities and a 10-step smoke-test script for checking the CUDA build
- **−** Research code driven by shell scripts; no web UI or API
- **−** Tested only on Ubuntu; CUDA extensions must be compiled locally against matching toolchain
- **−** Slow: about 40 min coarse plus 20 min fine on a 32G V100 per object
- **−** Textual inversion takes about 2 hours per image; skipping it may degrade results

<sub>GPU required · Docker · Needs PyTorch, CUDA toolkit with nvcc, Zero-1-to-3 105000.ckpt, MiDaS dpt_beit_large_512.pt, Stable Diffusion 1.5 · Models: Stable Diffusion 1.5, Zero-1-to-3, MiDaS · [Repo](https://github.com/guochengqian/magic123) · [🌐 Site ↗](https://guochengqian.github.io/project/magic123/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/magic123/)</sub>

<a name="terrain-diffusion"></a>
### #&#8288;135 [terrain-diffusion](https://github.com/xandergos/terrain-diffusion) <sub>score [29](../README.md#-how-we-rank "Score 29/100. Adoption: niche (16) · Freshness: active (81) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.6k · MIT · Aug 2026</sub>

**Diffusion-based infinite terrain generator with deterministic, randomly accessible output.**

Terrain Diffusion generates heightmaps and climate data (temperature, precipitation) from a coarse map, using InfiniteDiffusion, a lazy variant of MultiDiffusion with O(1) random access and seed-consistent output. It ships an explore GUI, a query API, and CLI tools to convert Azgaar Fantasy Map exports to GeoTIFF and refine them 256x. Pretrained 30 m and 90 m models are on Hugging Face.

- **+** Deterministic, seed-consistent generation with random access to any region of an unbounded world
- **+** Two pretrained models: 30 m/px for games, 90 m/px for large-scale realism
- **+** Accepts hand-drawn or Azgaar-derived coarse maps, with per-input refinement strength via --snr
- **+** Includes training guide and a standalone annotated InfiniteDiffusion demo using Stable Diffusion 1.5
- **−** CPU-only on Mac, and CPU runs are described as much slower
- **−** Output is heightmaps and climate data only, with no ready-made game integration here
- **−** Minecraft integration lives in a separate mod repository
- **−** Training from scratch needs ETOPO and WorldClim downloads and is described as lengthy

<sub>GPU optional · Needs PyTorch, infinite-tensor, Hugging Face model weights · Models: xandergos/terrain-diffusion-30m, xandergos/terrain-diffusion-90m · [Repo](https://github.com/xandergos/terrain-diffusion) · [🌐 Site ↗](https://xandergos.github.io/terrain-diffusion/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/terrain-diffusion/)</sub>

<a name="ace-step-ui"></a>
### #&#8288;136 [ace-step-ui](https://github.com/fspecii/ace-step-ui) <sub>score [28](../README.md#-how-we-rank "Score 28/100. Adoption: popular (64) · Freshness: recent (64) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Penalty: no license. Click for how we rank.") · ⭐ 5.4k · no license · Jun 2026</sub>

**Web UI for generating music locally with the ACE-Step 1.5 model.**

React and Express front-end that talks to a locally running ACE-Step 1.5 Gradio API to generate songs from style tags and lyrics. It stores tracks, likes and playlists in SQLite and includes a player, stem extraction with Demucs, an AudioMass editor and a Pexels-based video generator. ACE-Step itself is a separate install.

- **+** Covers custom mode, reference audio, cover, repainting, seed control and batch size
- **+** Local SQLite library with playlists, likes and search, no cloud account
- **+** Bundles stem separation (Demucs) and an in-browser audio editor
- **+** Runs on 4GB VRAM GPUs with LLM features off
- **−** Requires a separate ACE-Step 1.5 install and running Gradio server with --enable-api
- **−** NVIDIA GPU expected; LLM Thinking Mode needs about 12GB VRAM
- **−** No Docker or Compose setup; relies on shell scripts and Node plus Python
- **−** Only supports ACE-Step as the generation backend

<sub>GPU required · Needs ACE-Step 1.5, Node.js 18+, Python 3.10+, FFmpeg, uv, Demucs, Pexels API (optional) · Models: ACE-Step 1.5 · port 3000 · README: alternative to Suno · [Repo](https://github.com/fspecii/ace-step-ui) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/ace-step-ui/)</sub>

<a name="hunyuanvideo-1-5"></a>
### #&#8288;137 [hunyuanvideo-1.5](https://github.com/tencent-hunyuan/hunyuanvideo-1.5) <sub>score [28](../README.md#-how-we-rank "Score 28/100. Adoption: popular (59) · Freshness: slowing (36) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.7k · custom license · Apr 2026</sub>

**8.3B text-to-video and image-to-video diffusion model with training code.**

HunyuanVideo-1.5 is Tencent's video generation model: an 8.3B-parameter DiT with a 3D causal VAE, producing text-to-video and image-to-video at 480p and 720p, with super-resolution models to 1080p. The repo includes generate.py inference (multi-GPU via torchrun), step- and CFG-distilled checkpoints, caching options, and a train.py with FSDP and LoRA support using the Muon optimizer.

- **+** Runs with as little as 14 GB GPU memory when model offloading is enabled
- **+** Distilled variants: 480p I2V step-distilled in 8 or 12 steps, plus CFG-distilled checkpoints
- **+** Includes training code (FSDP, context parallel) and LoRA tuning, not just inference
- **+** Integrates with ComfyUI, Diffusers and LightX2V
- **−** Requires an NVIDIA CUDA GPU on Linux; no CPU or Mac path described
- **−** Some checkpoints still marked coming soon, e.g. 720p T2V CFG-distill and sparse T2V
- **−** Prompt rewriting expects a separate vLLM endpoint serving a large Qwen3 model
- **−** Optional speedups need extra builds: Flash Attention, SageAttention, flex-block-attn, sgl-kernel

<sub>GPU required · Needs PyTorch, CUDA, Flash Attention, SageAttention, flex-block-attn, sgl-kernel, vLLM (optional, prompt rewrite) · Models: HunyuanVideo-1.5 480p/720p T2V, HunyuanVideo-1.5 480p/720p I2V, 720p and 1080p super-resolution, Diffusers · [Repo](https://github.com/tencent-hunyuan/hunyuanvideo-1.5) · [▶️ Demo ↗](https://hunyuan.tencent.com/video/zh?tabIndex=0) · [📖 Docs ↗](https://github.com/Tencent-Hunyuan/HunyuanVideo-1.5/blob/main/assets/HunyuanVideo_1_5_Prompt_Handbook_EN.md) · [🌐 Site ↗](https://hunyuan.tencent.com/video/zh?tabIndex=0) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/hunyuanvideo-1-5/)</sub>

<a name="cogvideo"></a>
### #&#8288;138 [cogvideo](https://github.com/zai-org/cogvideo) <sub>score [27](../README.md#-how-we-rank "Score 27/100. Adoption: widely used (83) · Freshness: quiet (0) · Maintenance: weak (8) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 13k · Apache-2.0 · Nov 2025</sub>

**Open-weight text-to-video and image-to-video diffusion models with inference and LoRA code.**

CogVideoX is a family of open text-to-video and image-to-video transformer models (2B and 5B, plus 1.5 versions) from Zhipu AI/THUDM, with inference scripts for diffusers and SAT. The repo also includes LoRA fine-tuning code, a 3D causal VAE and prompt-optimization examples. Diffusers inference runs from about 4GB (2B) or 5GB (5B) VRAM with offloading enabled.

- **+** Low VRAM paths: 2B from 4GB, 5B from 5GB with diffusers offloading, INT8 via torchao
- **+** Covers text-to-video, image-to-video and video continuation; 1.5 adds 10-second clips
- **+** Includes inference, LoRA fine-tuning and DDIM inversion code in one repo
- **+** Two inference stacks: diffusers and SAT, with weights on HuggingFace and ModelScope
- **−** Prompts must be English and long; README recommends LLM rewriting, with a 224-226 token limit
- **−** Slow: CogVideoX1.5-5B takes about 1000 seconds for 5 seconds of video on one A100
- **−** Memory figures only tested on A100/H100; peak is about 3x without offloading
- **−** Last release was 2024-11-08; newer work is moving to the separate CogKit repo

<sub>GPU required · Needs PyTorch, diffusers, SwissArmyTransformer, torchao · Models: CogVideoX-2B, CogVideoX-5B, CogVideoX-5B-I2V, CogVideoX1.5-5B, CogVideoX1.5-5B-I2V · [Repo](https://github.com/zai-org/cogvideo) · [▶️ Demo ↗](https://huggingface.co/spaces/THUDM/CogVideoX-5B) · [📖 Docs ↗](https://zhipu-ai.feishu.cn/wiki/DHCjw1TrJiTyeukfc9RceoSRnCh) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/cogvideo/)</sub>

<a name="skyreels-v2"></a>
### #&#8288;139 [skyreels-v2](https://github.com/skyworkai/skyreels-v2) <sub>score [27](../README.md#-how-we-rank "Score 27/100. Adoption: popular (72) · Freshness: quiet (10) · Maintenance: weak (7) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 7.9k · custom license · Jan 2026</sub>

**Open-weight video diffusion models for long text- and image-to-video generation.**

SkyReels V2 provides weights and Python inference scripts for autoregressive diffusion-forcing video models at 1.3B and 14B parameters, at 540P and 720P. It supports text-to-video, image-to-video, video extension and start/end frame control, with clips generated in chunks to reach 30 to 60 seconds. Models are on Hugging Face and ModelScope, and Diffusers pipelines are included.

- **+** Diffusion-forcing models extend length by chunking; README gives frame counts for 10s to 60s clips
- **+** Covers T2V, I2V, video extension and start/end frame control from one script
- **+** Diffusers pipelines provided alongside native scripts
- **+** Peak VRAM documented: about 14.7GB for 1.3B at 540P
- **−** 14B at 540P needs about 43 to 51GB peak VRAM, per the README
- **−** 5B checkpoints and Camera Director models are still listed as coming soon
- **−** Async mode needs frame counts divisible by causal_block_size, and is slower than sync
- **−** No web UI or API server; inference runs through command-line scripts

<sub>GPU required · Needs PyTorch, Hugging Face model weights, diffusers (optional) · Models: SkyReels-V2-DF 1.3B/14B, SkyReels-V2-T2V 14B, SkyReels-V2-I2V 1.3B/14B, SkyCaptioner-V1 · [Repo](https://github.com/skyworkai/skyreels-v2) · [▶️ Demo ↗](https://www.skyreels.ai/home?utm_campaign=github_SkyReels_V2) · [📖 Docs ↗](https://arxiv.org/pdf/2504.13074) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/skyreels-v2/)</sub>

<a name="echomimic"></a>
### #&#8288;140 [echomimic](https://github.com/antgroup/echomimic) <sub>score [27](../README.md#-how-we-rank "Score 27/100. Adoption: popular (56) · Freshness: slowing (35) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.4k · Apache-2.0 · Apr 2026</sub>

**Audio-driven talking-head video from a portrait, with editable landmarks.**

EchoMimic is the research code and checkpoints for an AAAI 2025 paper on animating a still portrait from audio, facial landmarks, or both. It is a diffusion pipeline built on Stable Diffusion components (sd-vae-ft-mse, sd-image-variations-diffusers) with Whisper tiny for audio features. Inference runs through Python scripts or a Gradio UI; weights are on Hugging Face and ModelScope.

- **+** Supports audio-only, landmark-only and audio plus selected-landmark driving modes
- **+** Accelerated pipelines cut 240 frames from about 7 minutes to about 50 seconds on a V100
- **+** Hosted Hugging Face and ModelScope demos plus a local Gradio UI (webgui.py)
- **+** Tested on 16 GB V100, 24 GB RTX 4090D and 80 GB A100 cards
- **−** Needs manual download of several checkpoints and a static ffmpeg build with FFMPEG_PATH set
- **−** Stated as academic research only; no Docker image or packaged installer
- **−** Portrait-only; semi-body animation is in the separate EchoMimicV2 repo
- **−** Better singing model and Chinese talking-head dataset are still listed as TBD

<sub>GPU required · Needs CUDA >= 11.7, ffmpeg 4.4 static build, git-lfs, conda · Models: EchoMimic checkpoints (denoising_unet, reference_unet, motion_module, face_locator), sd-vae-ft-mse, sd-image-variations-diffusers, Whisper tiny · port 3000 · [Repo](https://github.com/antgroup/echomimic) · [▶️ Demo ↗](https://huggingface.co/spaces/BadToBest/EchoMimic) · [🌐 Site ↗](https://antgroup.github.io/ai/echomimic/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/echomimic/)</sub>

<a name="paper2video"></a>
### #&#8288;141 [paper2video](https://github.com/showlab/paper2video) <sub>score [27](../README.md#-how-we-rank "Score 27/100. Adoption: known (35) · Freshness: quiet (23) · Maintenance: patchy (33) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.4k · MIT · Mar 2026</sub>

**Generates narrated presentation videos from LaTeX paper sources.**

PaperTalker is a Python pipeline that takes a paper's LaTeX project plus a reference image and audio clip. It produces slides, subtitles, cloned-voice speech, cursor movement and an optional Hallo2 talking-head video. The repo also ships the Paper2Video benchmark and evaluation scripts (Meta Similarity, PresentArena, PresentQuiz, IP Memory). LLM and VLM calls default to gpt-4.1 through API keys.

- **+** End-to-end pipeline: slides, subtitles, speech, cursor and talking head from one command
- **+** pipeline_light.py skips talking-head rendering for faster generation
- **+** Includes a benchmark dataset and four evaluation metrics with runnable scripts
- **+** Supports locally deployed open models such as Qwen, via Paper2Poster instructions
- **−** Needs LaTeX sources as input, not a PDF
- **−** Talking head supports only Hallo2 and needs a separate conda environment
- **−** Recommended GPU is an NVIDIA A6000 with 48 GB
- **−** README recommends GPT-4.1 or Gemini 2.5 Pro, which require paid API keys

<sub>GPU required · Needs conda, tectonic, Hallo2, OpenAI or Gemini API key · Models: gpt-4.1, Gemini 2.5 Pro, Qwen, Hallo2 · [Repo](https://github.com/showlab/paper2video) · [🌐 Site ↗](https://showlab.github.io/Paper2Video/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/paper2video/)</sub>

<a name="luciddreamer"></a>
### #&#8288;142 [luciddreamer](https://github.com/luciddreamer-cvlab/luciddreamer) <sub>score [26](../README.md#-how-we-rank "Score 26/100. Adoption: niche (15) · Freshness: recent (73) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.5k · custom license · Jul 2026</sub>

**Generates explorable 3D Gaussian Splatting scenes from an image and text prompt.**

Research code for the TVCG 2025 paper that builds a 3D Gaussian Splatting scene from one input image and a text prompt. It uses Stable Diffusion inpainting (SD 1.5 by default) and ZoeDepth to extend the scene along a chosen camera path, and outputs a .ply file and a rendered video. It runs through a CLI (run.py) or a local Gradio app.

- **+** Outputs standard Gaussian splat .ply files that open in SuperSplat, MeshLab and web viewers
- **+** Configurable camera paths for generation (lookdown, lookaround, rotate360) and for video rendering
- **+** HuggingFace Spaces and Colab demos allow trying it without a local install
- **+** CLI options for seed, negative prompt, diffusion steps and custom inpainting model
- **−** Pinned to Python 3.9, torch 2.0.1 and CUDA 11.4+, with CUDA submodules built by hand
- **−** Windows support is marked experimental and needs manual glm and build steps
- **−** License badge says CC-BY-NC-SA-4.0, which restricts commercial use
- **−** Research code with no tagged release; full Gradio app needs about 15GB of model downloads

<sub>GPU required · Needs CUDA>=11.4, Python 3.9, PyTorch 2.0.1, open3d, diffusers, ZoeDepth, Gradio · Models: Stable Diffusion 1.5, custom Stable Diffusion checkpoints, ZoeDepth · [Repo](https://github.com/luciddreamer-cvlab/luciddreamer) · [▶️ Demo ↗](https://huggingface.co/spaces/ironjr/LucidDreamer) · [🌐 Site ↗](https://luciddreamer-cvlab.github.io/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/luciddreamer/)</sub>

<a name="omnigen2"></a>
### #&#8288;143 [omnigen2](https://github.com/vectorspacelab/omnigen2) <sub>score [25](../README.md#-how-we-rank "Score 25/100. Adoption: popular (54) · Freshness: quiet (28) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.1k · Apache-2.0 · Mar 2026</sub>

**Multimodal model for image generation, editing and in-context composition.**

OmniGen2 is a multimodal generation model built on a Qwen-VL-2.5 foundation, with separate decoding pathways for text and images. The repo provides PyTorch inference scripts, Gradio demos (image-only and chat), fine-tuning code and the OmniContext benchmark. It covers visual understanding, text-to-image, instruction-guided editing and in-context generation from reference images.

- **+** One model covers understanding, text-to-image, editing and in-context generation
- **+** Model CPU offload cuts VRAM by about half; sequential offload goes under 3GB
- **+** TeaCache (~30% speedup) and TaylorSeer (up to 2X) for faster inference
- **+** Ships fine-tuning code, X2I2 training dataset and OmniContext benchmark
- **−** Needs about 17GB VRAM (RTX 3090 class) without offloading
- **−** Sometimes ignores instructions; README suggests generating several images and picking one
- **−** In-context generation can alter reference objects; README admits a gap versus GPT-4o
- **−** Output size defaults to 1024x1024; English prompts are recommended

<sub>GPU required · Needs PyTorch 2.6.0, Python 3.11, flash-attn (optional), Gradio · Models: OmniGen2 (Hugging Face), OmniGen2-EditScore7B LoRA, Qwen-VL-2.5 base · [Repo](https://github.com/vectorspacelab/omnigen2) · [▶️ Demo ↗](https://huggingface.co/spaces/OmniGen2/OmniGen2) · [🌐 Site ↗](https://vectorspacelab.github.io/OmniGen2) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/omnigen2/)</sub>

<a name="waifu2x-ncnn-vulkan"></a>
### #&#8288;144 [waifu2x-ncnn-vulkan](https://github.com/nihui/waifu2x-ncnn-vulkan) <sub>score [25](../README.md#-how-we-rank "Score 25/100. Adoption: known (49) · Freshness: quiet (16) · Maintenance: weak (17) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.5k · MIT · Feb 2026</sub>

**Command-line waifu2x image upscaler and denoiser using ncnn and Vulkan.**

Upscales and denoises anime-style images with the waifu2x models, running inference through ncnn on any Vulkan-capable GPU (Intel, AMD, NVIDIA, Apple Silicon). Ships as a portable Windows/Linux/macOS executable with models bundled, so no CUDA or Caffe install is needed. It takes jpg/png/webp files or directories and supports tiling, multi-GPU and TTA mode.

- **+** Portable binary with models included; no CUDA or Caffe runtime required
- **+** Runs on Intel, AMD, NVIDIA and Apple Silicon GPUs through Vulkan
- **+** README benchmarks show faster times than waifu2x-caffe-cui on images up to 2000x2000
- **+** Tile size and load:proc:save thread counts can be tuned to limit GPU memory
- **−** CLI only; no GUI or web interface
- **−** Slower than waifu2x-caffe-cui at 4000x4000 input in the README benchmarks
- **−** Scope is waifu2x models only; no other upscalers or video pipeline
- **−** Driver crashes are possible; README advises updating the GPU driver

<sub>GPU optional · Needs Vulkan driver, ncnn, libwebp, libjpeg-turbo, libpng · Models: waifu2x cunet, upconv_7_anime_style_art_rgb, jpg, png, webp · [Repo](https://github.com/nihui/waifu2x-ncnn-vulkan) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/waifu2x-ncnn-vulkan/)</sub>

<a name="tora"></a>
### #&#8288;145 [tora](https://github.com/alibaba/tora) <sub>score [25](../README.md#-how-we-rank "Score 25/100. Adoption: niche (8) · Freshness: recent (75) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.3k · Apache-2.0 · Jul 2026</sub>

**Trajectory-controlled text and image to video generation on CogVideoX-5B.**

Official code for the CVPR 2025 paper Tora, a diffusion transformer that generates video following user-drawn motion trajectories together with text or a first-frame image. It is built on CogVideoX-5B and ships SAT inference, two-stage text-to-video training code, a Gradio demo, and a diffusers port that brings inference VRAM down to around 5 GiB.

- **+** Controls motion with trajectories drawn on a 256x256 canvas, plus text or first-frame image
- **+** Includes two-stage T2V training code, not just inference and weights
- **+** Diffusers version needs about 5 GiB VRAM; SageAttention2 and compilation supported
- **+** English and Chinese ModelScope demos; weights on HuggingFace and ModelScope
- **−** SAT inference needs about 30 GiB GPU memory; training about 60 GiB on A100
- **−** Weights fall under the CogVideoX License; the CogVideoX version is academic-research only
- **−** Short prompts degrade quality and motion control; README recommends GPT-4 prompt expansion
- **−** Manual setup: conda, PyTorch 2.4.0, bundled SwissArmyTransformer, large checkpoints

<sub>GPU required · Needs PyTorch 2.4.0, SwissArmyTransformer, CUDA 12.1, T5-v1.1-xxl, CogVideoX 3D VAE · Models: Tora T2V (SAT), Tora I2V (SAT), Tora T2V (diffusers), CogVideoX-5B base · [Repo](https://github.com/alibaba/tora) · [▶️ Demo ↗](https://www.modelscope.cn/studios/Alibaba_Research_Intelligence_Computing/Tora_En) · [🌐 Site ↗](https://ali-videoai.github.io/tora_video/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/tora/)</sub>

<a name="echomimic-v2"></a>
### #&#8288;146 [echomimic_v2](https://github.com/antgroup/echomimic_v2) <sub>score [24](../README.md#-how-we-rank "Score 24/100. Adoption: popular (60) · Freshness: quiet (19) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.7k · Apache-2.0 · Feb 2026</sub>

**Audio-driven half-body human animation from a reference image and pose sequence.**

EchoMimicV2 generates talking half-body human videos from a reference image, an audio clip and a pose sequence. It is the CVPR 2025 research code from Ant Group, with pretrained English and Mandarin checkpoints on Hugging Face and ModelScope. It ships a Gradio app, inference scripts, an accelerated variant and the EMTD dataset processing scripts.

- **+** Accelerated inference script cuts 120 frames from ~7 min to ~50 s on an A100
- **+** Gradio UI (app.py, app_acc.py) plus a ComfyUI node contributed by the community
- **+** Pretrained checkpoints cover English and Mandarin audio, hosted on Hugging Face and ModelScope
- **+** Apache-2.0 code with a published paper and dataset processing scripts
- **−** Requires an NVIDIA GPU with CUDA >= 11.7; tested only on 16 GB to 80 GB cards
- **−** Setup is manual: conda, pinned torch 2.5.1, static ffmpeg and separate weight downloads
- **−** Stated as academic research only; no hosted demo, the online demos are still TBD
- **−** No Docker image and no tagged releases

<sub>GPU required · Needs CUDA >= 11.7, Python 3.10, PyTorch 2.5.1, xformers, ffmpeg-static 4.4, git-lfs, Whisper tiny audio processor, sd-vae-ft-mse · Models: EchoMimicV2 checkpoints (denoising_unet, reference_unet, motion_module, pose_encoder), sd-vae-ft-mse, Whisper tiny · [Repo](https://github.com/antgroup/echomimic_v2) · [📖 Docs ↗](https://github.com/antgroup/echomimic_v2/discussions/53) · [🌐 Site ↗](https://antgroup.github.io/ai/echomimic_v2/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/echomimic-v2/)</sub>

<a name="comfyui-to-python-extension"></a>
### #&#8288;147 [comfyui-to-python-extension](https://github.com/pydn/comfyui-to-python-extension) <sub>score [24](../README.md#-how-we-rank "Score 24/100. Adoption: known (34) · Freshness: slowing (47) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.4k · MIT · Apr 2026</sub>

**Exports ComfyUI node workflows as standalone runnable Python scripts.**

A ComfyUI custom node that adds File -> Save As Script to the web UI, downloading the current workflow as a .py file. A CLI (python -m comfyui_to_python) also converts workflows saved in API-format JSON, with a configurable queue size. Generated scripts still need a working ComfyUI install and accept ComfyUI memory flags such as --lowvram and --cpu.

- **+** Adds Save As Script to the ComfyUI File menu, plus a CLI for API-format JSON
- **+** Generated scripts accept ComfyUI flags like --highvram, --lowvram, --cpu and --disable-smart-memory
- **+** Images saved by UI-exported scripts reopen in ComfyUI with the original workflow metadata
- **+** Cleans up models and cache after each run; optional unload via COMFYUI_TOPYTHON_UNLOAD_MODELS=1
- **−** Generated scripts need a full ComfyUI runtime, including torch, to run
- **−** Requires Python 3.12 or newer, installed into the interpreter that launches ComfyUI
- **−** Workflow inputs are not exposed as command-line arguments in the exported script
- **−** Scripts are single-shot runners with no prompt or result caching across repeated calls

<sub>GPU optional · Needs ComfyUI, Python 3.12+, uv, torch · [Repo](https://github.com/pydn/comfyui-to-python-extension) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/comfyui-to-python-extension/)</sub>

<a name="comfyui-ultimatesdupscale"></a>
### #&#8288;148 [comfyui_ultimatesdupscale](https://github.com/ssitu/comfyui_ultimatesdupscale) <sub>score [24](../README.md#-how-we-rank "Score 24/100. Adoption: niche (18) · Freshness: recent (62) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.6k · GPL-3.0 · Jun 2026</sub>

**ComfyUI custom nodes for tiled image-to-image upscaling with diffusion.**

ComfyUI custom nodes that run the image-to-image diffusion process on large images in tiles. Tiling adds detail to upscaled images, lowers hardware requirements, and keeps each tile at a size the model was trained on. Example workflows and in-app node docs are included, and the README credits the Automatic1111 upscale script as a reference.

- **+** Tiled processing keeps tile size within the model's trained resolution and lowers hardware needs
- **+** Installs via git, ComfyUI Manager, comfy-cli or manual zip
- **+** Ships example workflows and per-node docs viewable inside ComfyUI
- **+** Nodes sit under image/upscaling in the node menu
- **−** Requires ComfyUI; cannot run standalone
- **−** GPL-3.0 license may restrict use in proprietary bundles
- **−** No tagged releases; installs track the nightly branch unless a registry version is chosen
- **−** Parameter details are documented in an external A1111 wiki

<sub>Needs ComfyUI · Models: Stable Diffusion image-to-image models · [Repo](https://github.com/ssitu/comfyui_ultimatesdupscale) · [📖 Docs ↗](https://github.com/Coyote-A/ultimate-upscale-for-automatic1111/wiki/FAQ#parameters-descriptions) · [🌐 Site ↗](https://registry.comfy.org/nodes/comfyui_ultimatesdupscale) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/comfyui-ultimatesdupscale/)</sub>

<a name="vrt"></a>
### #&#8288;149 [vrt](https://github.com/jingyunliang/vrt) <sub>score [24](../README.md#-how-we-rank "Score 24/100. Adoption: niche (16) · Freshness: recent (63) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.6k · custom license · Sep 2026</sub>

**PyTorch transformer for video restoration and frame interpolation.**

VRT uses neighboring frames to upscale video, remove blur and noise, and interpolate missing frames. Its Python script runs pretrained models on frame folders, with configurable tiling to reduce memory use.

- **+** Automatically downloads pretrained checkpoints and most benchmark test sets.
- **+** Provides deblurring checkpoints trained on DVD, GoPro, and REDS.
- **+** Combines Vimeo-trained checkpoints to increase resolution and frame rate together.
- **−** The documented workflow takes folders of extracted frames as input.
- **−** Reducing tile size to avoid out-of-memory errors can slightly reduce restoration quality.
- **−** The Vimeo90K test set must be prepared separately.

<sub>GPU required · Needs Python 3.8, PyTorch >= 1.9.1, CUDA 11.1 · Models: VRT super-resolution checkpoints for REDS and Vimeo90K, VRT deblurring checkpoints for DVD, GoPro, and REDS, VRT denoising checkpoint for DAVIS, VRT frame interpolation checkpoint for Vimeo90K · [Repo](https://github.com/jingyunliang/vrt) · [▶️ Demo ↗](https://colab.research.google.com/gist/JingyunLiang/deb335792768ad9eb73854a8efca4fe0#file-vrt-demo-on-video-restoration-ipynb) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/vrt/)</sub>

<a name="videocrafter"></a>
### #&#8288;150 [videocrafter](https://github.com/ailab-cvc/videocrafter) <sub>score [23](../README.md#-how-we-rank "Score 23/100. Adoption: popular (62) · Freshness: quiet (2) · Maintenance: weak (11) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 5.1k · custom license · Jan 2026</sub>

**Text-to-video and image-to-video diffusion models with inference scripts.**

VideoCrafter is a research toolbox of video diffusion models built on Stable Diffusion code. It provides VideoCrafter2 and VideoCrafter1 text-to-video checkpoints (320x512, 576x1024) and image-to-video checkpoints (320x512, 640x1024), with shell inference scripts and a local Gradio app. Use is restricted to personal, research and non-commercial purposes.

- **+** Ships both text-to-video and image-to-video checkpoints on Hugging Face
- **+** Includes a local Gradio app via python gradio_app.py
- **+** Tech reports on arXiv for VideoCrafter1 and VideoCrafter2
- **+** Plain scripts (run_text2video.sh, run_image2video.sh) for inference
- **−** Non-commercial research-only disclaimer; license is not a standard open-source one
- **−** Last release January 2024; newer I2V work moved to DynamiCrafter
- **−** VideoCrafter2 checkpoint is only 320x512
- **−** Manual checkpoint download and placement; Python 3.8.5 conda environment, no Docker

<sub>Needs conda, Hugging Face checkpoints · Models: VideoCrafter2 T2V 320x512, VideoCrafter1 T2V 576x1024, VideoCrafter1 T2V 320x512, VideoCrafter1 I2V 640x1024, VideoCrafter1 I2V 320x512 · [Repo](https://github.com/ailab-cvc/videocrafter) · [▶️ Demo ↗](https://huggingface.co/spaces/VideoCrafter/VideoCrafter) · [🌐 Site ↗](https://ailab-cvc.github.io/videocrafter2/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/videocrafter/)</sub>

<a name="flux2"></a>
### #&#8288;151 [flux2](https://github.com/black-forest-labs/flux2) <sub>score [23](../README.md#-how-we-rank "Score 23/100. Adoption: known (42) · Freshness: quiet (25) · Maintenance: weak (11) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.0k · Apache-2.0 · Mar 2026</sub>

**Reference inference code for FLUX.2 image generation and editing models.**

Minimal Python inference code and an interactive CLI for Black Forest Labs' FLUX.2 open-weight models: text-to-image, single-reference and multi-reference editing. It covers the 32B FLUX.2 [dev] and the smaller [klein] 4B and 9B family, including distilled 4-step and 50-step base variants. Weights are fetched automatically or loaded from local paths set by environment variables.

- **+** Text-to-image, single-reference and multi-reference editing in one model family
- **+** Klein 4B is Apache-2.0 and fits in about 8GB VRAM
- **+** Base variants provided for LoRA training and fine-tuning
- **+** Optional prompt upsampling via local Mistral-Small-3.2-24B or OpenRouter
- **−** FLUX.2 [dev] and klein 9B models use a non-commercial license
- **−** FLUX.2 [dev] full script needs H100-class VRAM; quantized setup is in a separate guide
- **−** Only a CLI is provided; no web UI or server API
- **−** Tested only on GB200 with CUDA 12.9 and Python 3.12

<sub>GPU required · Needs PyTorch (CUDA 12.9), Hugging Face model weights, OpenRouter (optional, prompt upsampling) · Models: FLUX.2 [dev] 32B, FLUX.2 [klein] 4B, FLUX.2 [klein] 9B, FLUX.2 [klein] 9B KV, FLUX.2 [klein] 4B Base · [Repo](https://github.com/black-forest-labs/flux2) · [📖 Docs ↗](https://docs.bfl.ai) · [🌐 Site ↗](https://bfl.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/flux2/)</sub>

<a name="splatviz"></a>
### #&#8288;152 [splatviz](https://github.com/florian-barthel/splatviz) <sub>score [23](../README.md#-how-we-rank "Score 23/100. Adoption: niche (15) · Freshness: recent (61) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.6k · MIT · May 2026</sub>

**Desktop viewer and live editor for 3D Gaussian Splatting scenes.**

splatviz is a Python GUI built on imgui that loads 3D Gaussian Splatting scenes and renders them with a CUDA rasterizer. It supports side-by-side scene comparison, a widget that runs Python to modify the Gaussian object just before each render, and an evaluate widget for histograms of render variables. An attach mode connects to a running 3DGS training process, listening on 127.0.0.1:6007 by default.

- **+** Edit widget runs arbitrary Python on the Gaussians before each render
- **+** Attach mode inspects a running 3DGS training process
- **+** Multi-scene comparison and a video widget in version 1.3.0
- **+** Runs on Linux and Windows, installed with uv
- **−** Needs a CUDA Toolkit (11.8, 12.6, 12.8 or 13.0) matching the system
- **−** Rasterizer is built from source; Windows also needs Visual Studio C++ build tools
- **−** Live editing during training needs the separate splatviz_network package
- **−** Desktop GUI only; no browser or hosted version

<sub>GPU required · Needs uv, CUDA Toolkit, diff-gaussian-rasterization, OpenGL 3.3, Visual Studio 2022 C++ build tools (Windows) · Models: 3D Gaussian Splatting scenes · [Repo](https://github.com/florian-barthel/splatviz) · [▶️ Demo ↗](https://www.youtube.com/watch?v=AJGSa_wnZS8&ab_channel=FlorianBarthel) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/splatviz/)</sub>

<a name="omnigen"></a>
### #&#8288;153 [omnigen](https://github.com/vectorspacelab/omnigen) <sub>score [22](../README.md#-how-we-rank "Score 22/100. Adoption: popular (56) · Freshness: quiet (0) · Maintenance: weak (17) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.3k · MIT · Dec 2025</sub>

**Single model for text-to-image, subject-driven generation and image editing.**

OmniGen is an image generation model that takes interleaved text and image prompts and handles text-to-image, subject-driven generation, identity-preserving generation and editing without ControlNet or IP-Adapter modules. The repo has a Python inference pipeline (OmniGenPipeline), a Gradio app, and a train.py script for LoRA or full fine-tuning. Weights are Shitao/OmniGen-v1 on Hugging Face; a successor, OmniGen2, lives in a separate repo.

- **+** One model covers text-to-image, editing and reference-image generation without extra plugins
- **+** Includes train.py for LoRA and full fine-tuning, with a toy dataset example
- **+** Usable through Hugging Face Diffusers, a local Gradio app, or Colab
- **+** MIT-licensed code with public weights and a Hugging Face demo
- **−** Superseded by OmniGen2, which has its own repository
- **−** No release tags; last commit was December 2025
- **−** Python library and notebooks only; no packaged server or Docker image
- **−** Multi-image prompts need manual image placeholders and can be slow

<sub>GPU required · Needs PyTorch, Hugging Face Hub weights, Gradio (optional demo), accelerate (training) · Models: Shitao/OmniGen-v1 · [Repo](https://github.com/vectorspacelab/omnigen) · [▶️ Demo ↗](https://huggingface.co/spaces/Shitao/OmniGen) · [📖 Docs ↗](https://huggingface.co/docs/diffusers/main/en/using-diffusers/omnigen) · [🌐 Site ↗](https://vectorspacelab.github.io/OmniGen/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/omnigen/)</sub>

<a name="step1x-edit"></a>
### #&#8288;154 [step1x-edit](https://github.com/stepfun-ai/step1x-edit) <sub>score [22](../README.md#-how-we-rank "Score 22/100. Adoption: known (31) · Freshness: slowing (43) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.3k · Apache-2.0 · Apr 2026</sub>

**Instruction-based image editing model with diffusers inference and LoRA fine-tuning.**

Step1X-Edit is an open-weight image editing model that pairs a multimodal LLM, which reads the source image and instruction, with a diffusion image decoder. The repo has inference code, a diffusers pipeline, LoRA fine-tuning scripts adapted from kohya-ss/sd-scripts, and the GEdit-Bench evaluation. Later versions (v1.1, v1.2) add text-to-image and optional thinking and reflection modes.

- **+** LoRA fine-tuning at 1024 resolution fits a single 24GB GPU with fp8 DiT
- **+** FP8 and CPU offload bring peak inference memory down to 18GB
- **+** Multi-GPU xDiT and TeaCache cut 1024px, 28-step time from 22s to 5.82s on 4 GPUs
- **+** Ships GEdit-Bench evaluation code and data; v1.2 adds thinking and reflection modes
- **−** Default inference peaks at 42.5-49.8GB VRAM; README recommends 80GB GPUs
- **−** Offloaded inference is slow: 49.6s to 63.2s per image on an H800
- **−** Needs custom diffusers forks per version and pinned transformers==4.55.0
- **−** No web UI or API server in the README; use is via scripts or Python

<sub>GPU required · Needs PyTorch, diffusers (custom fork), transformers==4.55.0, flash-attn, xDiT (multi-GPU, optional) · Models: Step1X-Edit v1.0, Step1X-Edit v1.1, Step1X-Edit v1.2, Step1X-Edit FP8 (community), LoRA weights (safetensors) · [Repo](https://github.com/stepfun-ai/step1x-edit) · [▶️ Demo ↗](https://huggingface.co/spaces/stepfun-ai/Step1X-Edit) · [🌐 Site ↗](https://step1x-edit.github.io/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/step1x-edit/)</sub>

<a name="gen3c"></a>
### #&#8288;155 [gen3c](https://github.com/nv-tlabs/gen3c) <sub>score [22](../README.md#-how-we-rank "Score 22/100. Adoption: niche (14) · Freshness: recent (60) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.5k · Apache-2.0 · Jun 2026</sub>

**Camera-controlled video generation from images or video using a 3D point-cloud cache.**

GEN3C is NVIDIA's research code and Cosmos-7B-based diffusion model that generates video along a user-specified camera path. It predicts depth to build a 3D point-cloud cache, renders it along the new trajectory, and conditions generation on those renderings. Inputs can be a single image, multiview images, or a video with depth and camera poses (e.g. from ViPE); a GUI and CLI scripts are provided.

- **+** Explicit trajectory controls: left/right/up/down, zoom, circular paths, rotation modes, movement distance
- **+** Handles single image, sparse multiview and dynamic video inputs
- **+** Includes interactive GUI for authoring camera paths and visualizing inputs in 3D
- **+** Source under Apache-2.0; multi-GPU inference via torchrun
- **−** Tested only on H100 and A100; ~43GB peak even with full offloading
- **−** Model weights use NVIDIA Open Model License, not Apache-2.0
- **−** Video input needs separate depth and pose extraction; ViPE needs its own conda env
- **−** Research code with no release; setup needs Hugging Face token and checkpoint download

<sub>GPU required · Docker · Needs PyTorch, CUDA, conda, Hugging Face checkpoints, NVIDIA Cosmos, ViPE (optional) · Models: GEN3C-Cosmos-7B · [Repo](https://github.com/nv-tlabs/gen3c) · [🌐 Site ↗](https://research.nvidia.com/labs/toronto-ai/GEN3C/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/gen3c/)</sub>

<a name="stability-sdk"></a>
### #&#8288;156 [stability-sdk](https://github.com/stability-ai/stability-sdk) <sub>score [20](../README.md#-how-we-rank "Score 20/100. Adoption: known (35) · Freshness: slowing (34) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.4k · MIT · May 2026</sub>

**Python client and CLI for the Stability AI image generation API.**

Official Python client for the hosted Stability API, wrapping its gRPC interface in an API class and a command line tool. The CLI generates images from prompts (with init and mask images, samplers, style presets) and upscales them. An optional Tk-style animation GUI installs via the anim_ui extra. Inference runs on Stability's servers and needs an API key.

- **+** CLI covers text-to-image, init/mask image editing and upscaling with sampler, seed and style preset flags
- **+** Installs with pip install stability-sdk; no local GPU needed
- **+** Protobuf definitions published for compiling stubs in other languages
- **+** Colab notebook included for trying the client
- **−** Requires a Stability API key and is bound to its terms of service
- **−** Wraps the gRPC API; last release was 2024-05-08
- **−** Does not run models locally; generation is hosted only
- **−** Other-language clients are community-maintained and not covered by this repo

<sub>no GPU · Needs Stability API key (STABILITY_KEY), grpc.stability.ai:443 · Models: Stability API hosted engines, ESRGAN upscale engines · [Repo](https://github.com/stability-ai/stability-sdk) · [▶️ Demo ↗](https://colab.research.google.com/github/stability-ai/stability-sdk/blob/main/nbs/demo_colab.ipynb) · [📖 Docs ↗](https://platform.stability.ai/docs/getting-started/authentication) · [🌐 Site ↗](https://platform.stability.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/stability-sdk/)</sub>

<a name="worldgen"></a>
### #&#8288;157 [worldgen](https://github.com/ziyang-xie/worldgen) <sub>score [20](../README.md#-how-we-rank "Score 20/100. Adoption: known (31) · Freshness: slowing (36) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.3k · Apache-2.0 · Apr 2026</sub>

**Python library that generates 3D Gaussian splat or mesh scenes from text or images.**

WorldGen builds a 360° panorama from a text prompt or an input image with FLUX.1-dev, estimates depth with DA-2, and converts the result into a Gaussian splat (.ply) or a mesh. A Python API and a demo.py script are included, and the demo serves the scene in a Viser viewer on port 8080. An experimental ml-sharp mode and background inpainting are optional.

- **+** Text-to-scene and image-to-scene from a short Python API, plus a 360° panorama input path
- **+** Exports standard .ply splats or meshes that load in common Gaussian splatting viewers
- **+** Low-VRAM mode brings generation down to about 10GB
- **+** Bundled Viser demo for browsing the generated scene in real time
- **−** Requires accepting the gated FLUX.1-dev license on Hugging Face
- **−** Install is multi-step: conda, pytorch3d built from source, DA-2 with --no-deps, submodules
- **−** ml-sharp mode and background inpainting are marked experimental
- **−** Technical report is unreleased and there are no tagged releases

<sub>GPU required · Needs PyTorch, pytorch3d, DA-2, FLUX.1-dev (gated), Viser, ml-sharp (optional), iopaint (optional) · Models: FLUX.1-dev, DA-2, ml-sharp, Gaussian splat .ply, mesh .ply · port 8080 · [Repo](https://github.com/ziyang-xie/worldgen) · [🌐 Site ↗](https://worldgen.github.io/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/worldgen/)</sub>

<a name="hidream-o1-image"></a>
### #&#8288;158 [hidream-o1-image](https://github.com/hidream-ai/hidream-o1-image) <sub>score [20](../README.md#-how-we-rank "Score 20/100. Adoption: niche (4) · Freshness: recent (62) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.1k · MIT · Jun 2026</sub>

**8B image model for text-to-image, editing and personalization at 2048px.**

HiDream-O1-Image is an 8B-parameter image model that handles raw pixels and text in one transformer, with no VAE or separate text encoder. The repo provides inference.py for text-to-image, instruction editing and multi-reference subject personalization (with layout and skeleton conditioning) at up to 2048x2048. It also ships a prompt agent that rewrites prompts using a local Gemma model or an OpenAI-compatible API.

- **+** One model covers text-to-image, editing, and multi-reference personalization with layout or skeleton input
- **+** Native output up to 2048x2048, plus a 28-step distilled Dev variant
- **+** Prompt agent runs on local Gemma-4-31B-it or any OpenAI-compatible endpoint
- **+** Weights on Hugging Face and ModelScope; Hugging Face Spaces demos available
- **−** Inference requires a CUDA GPU; no CPU or Apple Silicon path is documented
- **−** No Docker image or release tags; setup is manual pip install plus weight downloads
- **−** Without flash-attn you must edit models/pipeline.py by hand
- **−** Dev-2604 and prompt agent v2 live on a separate dev branch; PyTorch 2.9.x not recommended

<sub>GPU required · Needs PyTorch, flash-attn (recommended), Hugging Face model weights, Gemma-4-31B-it or OpenAI-compatible API (prompt agent, optional) · Models: HiDream-O1-Image (8B), HiDream-O1-Image-Dev, HiDream-O1-Image-Dev-2604, Prompt-Refine · [Repo](https://github.com/hidream-ai/hidream-o1-image) · [▶️ Demo ↗](https://huggingface.co/spaces/HiDream-ai/HiDream-O1-Image) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/hidream-o1-image/)</sub>

<a name="comfyui-examples"></a>
### #&#8288;159 [comfyui_examples](https://github.com/comfyanonymous/comfyui_examples) <sub>score [18](../README.md#-how-we-rank "Score 18/100. Adoption: popular (60) · Freshness: quiet (0) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.8k · custom license · Nov 2025</sub>

**Example workflows for ComfyUI covering image, video, 3D and audio models.**

A collection of example pages for ComfyUI, each with images that embed their workflow metadata. Loading an image with the Load button or dragging it onto the window restores the full node graph. Topics range from hires fix, inpainting, LoRA and ControlNet to SDXL, SD3, Flux, Qwen Image, Wan 2.1/2.2, Mochi and audio models.

- **+** Workflow is embedded in each image's metadata, so one drag reproduces the graph
- **+** Covers many model families: SDXL, SD3, Flux, Flux 2, Wan 2.2, HiDream, Cosmos
- **+** Includes classic techniques: inpainting, LoRA, ControlNet, area composition, model merging
- **−** Not runnable on its own; requires a separate ComfyUI install and downloaded model weights
- **−** Linked basic tutorial is marked early and unfinished
- **−** Node guide and documentation are labeled work in progress
- **−** Per-example explanations are brief and live in subfolders

<sub>Needs ComfyUI · Models: SD1.x, SDXL, SD3, Flux, Flux 2 · [Repo](https://github.com/comfyanonymous/comfyui_examples) · [📖 Docs ↗](https://docs.comfy.org/) · [🌐 Site ↗](https://comfyanonymous.github.io/ComfyUI_Blog/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/comfyui-examples/)</sub>

<a name="comfyui-custom-scripts"></a>
### #&#8288;160 [comfyui-custom-scripts](https://github.com/pythongosssss/comfyui-custom-scripts) <sub>score [18](../README.md#-how-we-rank "Score 18/100. Adoption: known (46) · Freshness: quiet (15) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.3k · MIT · Feb 2026</sub>

**ComfyUI extension pack adding UI helpers and utility nodes.**

A collection of front-end scripts and nodes for ComfyUI, installed by cloning into custom_nodes. It adds embedding and custom word autocomplete, auto-arranged graphs, LoRA and checkpoint loaders with preview images, math and string nodes, an image feed panel, and notification nodes. The author notes they are too busy to keep up with issues.

- **+** Install is a single git clone into custom_nodes; git pull updates it
- **+** Loader nodes show preview images and example prompts next to model files
- **+** Math Expression and String Function nodes support graph values and regex replace
- **+** Covers editor quality-of-life: autocomplete, auto-arrange, snap to grid, node finder
- **−** Author states limited time to maintain it; no tagged releases
- **−** Several features are labelled Testing or WIP, such as Repeater and Reroute Primitive
- **−** Only works inside ComfyUI; no standalone use
- **−** Touch support is described by the author as basic and imperfect

<sub>Needs ComfyUI · Models: Stable Diffusion checkpoints, LoRA, embeddings · [Repo](https://github.com/pythongosssss/comfyui-custom-scripts) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/comfyui-custom-scripts/)</sub>

<a name="scail"></a>
### #&#8288;161 [scail](https://github.com/zai-org/scail) <sub>score [14](../README.md#-how-we-rank "Score 14/100. Adoption: niche (3) · Freshness: slowing (45) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.1k · Apache-2.0 · May 2026</sub>

**Inference code for a 14B video model that animates characters from pose.**

Official inference code for SCAIL-Preview, a 14B diffusion transformer built on Wan 2.1 that animates a reference character image using a driving video. Poses are extracted with NLFPose into a 3D-consistent representation, rendered, and fed to the model as in-context conditioning. Runs through SAT CLI scripts, with a Wan-framework version on a separate branch.

- **+** Depth-aware, identity-agnostic pose representation targets turns and flips that channel-concat baselines miss
- **+** Generalizes to anime, hand-drawn art and quadrupeds despite little such training data
- **+** Community ports exist: native ComfyUI, GGUF weights, and low-VRAM WanGP
- **+** Apache-2.0 code with weights on Hugging Face and ModelScope
- **−** Preview weights trained under 512p and 5s clips; SCAIL-2 with long video is not released
- **−** Needs a separate pose extraction and rendering step via a scail_pose submodule
- **−** Short or empty prompts give weaker results; authors use Gemini to write long detailed prompts
- **−** Main branch uses SAT; Wan framework inference lives on a separate branch

<sub>GPU required · Needs PyTorch, SwissArmyTransformer (SAT), NLFPose, Wan 2.1 VAE and umt5-xxl, scail_pose submodule · Models: SCAIL-Preview 14B, Wan 2.1 VAE, GGUF (community) · [Repo](https://github.com/zai-org/scail) · [🌐 Site ↗](https://teal024.github.io/SCAIL/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/scail/)</sub>

<a name="yolov5-deepsort-inference"></a>
### #&#8288;162 [yolov5-deepsort-inference](https://github.com/sharpiless/yolov5-deepsort-inference) <sub>score [13](../README.md#-how-we-rank "Score 13/100. Adoption: niche (14) · Freshness: slowing (30) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.5k · GPL-3.0 · Mar 2026</sub>

**YOLOv5 detection plus DeepSort tracking for counting vehicles and pedestrians.**

Python project that runs YOLOv5 detection and DeepSort tracking on video to track people, cars and trucks. It wraps both in a `Detector` class whose `feedCap` call returns an annotated frame, and `demo.py` runs the example. Custom YOLOv5 weights can be placed in the `weights` folder. The README points to a newer YOLOv11 version as the latest.

- **+** Wrapped `Detector` class with a single `feedCap` call returns an annotated frame
- **+** Custom-trained YOLOv5 weights can be used by placing them in `weights/`
- **+** Includes DeepSort re-ID tracking, not only per-frame detection
- **+** Short setup: `pip install -r requirements.txt` then `python demo.py`
- **−** Detection filter is hardcoded to person, car and truck labels
- **−** Author points to a newer YOLOv11-DeepSort repository as the latest version
- **−** GPL-3.0 license limits use in closed-source products
- **−** README is in Chinese; no tests or benchmarks listed

<sub>GPU optional · Needs PyTorch, YOLOv5 (ultralytics), DeepSort · Models: YOLOv5 .pt weights (default yolov5m.pt) · [Repo](https://github.com/sharpiless/yolov5-deepsort-inference) · [📖 Docs ↗](https://blog.csdn.net/weixin_44936889/article/details/112002152) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/yolov5-deepsort-inference/)</sub>

<a name="mimicmotion"></a>
### #&#8288;163 [mimicmotion](https://github.com/tencent/mimicmotion) <sub>score [12](../README.md#-how-we-rank "Score 12/100. Adoption: known (38) · Freshness: quiet (0) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.7k · custom license · Nov 2025</sub>

**Pose-guided human motion video generation from one reference image.**

Research code for MimicMotion (ICML 2025). It takes a reference image and a pose sequence extracted with DWPose, then generates a video of that person performing the motion on a Stable Video Diffusion backbone with confidence-aware pose guidance. Progressive latent fusion allows videos longer than one window, and the 1.1 checkpoint supports up to 72 frames at 576x1024.

- **+** Progressive latent fusion yields long videos; the README demos a 35s clip
- **+** 1.1 checkpoint raises the frame limit from 16 to 72 at 576x1024
- **+** VRAM figures documented: 16GB for 72 frames, 8GB for the 16-frame U-Net
- **+** Single inference script with a sample YAML config; weights on Hugging Face
- **−** Weights are downloaded by hand: two DWPose ONNX files plus the MimicMotion checkpoint
- **−** Slow: the 35s demo takes about 20 minutes on an RTX 4090
- **−** Command-line only; no web UI or API server
- **−** License is unidentified (NOASSERTION); the SVD base model has its own terms

<sub>GPU required · Needs PyTorch 2.x, conda, DWPose ONNX models, stabilityai/stable-video-diffusion-img2vid-xt-1-1, Hugging Face · Models: MimicMotion_1-1.pth, MimicMotion_1.pth, Stable Video Diffusion img2vid-xt-1-1, DWPose · [Repo](https://github.com/tencent/mimicmotion) · [🌐 Site ↗](http://tencent.github.io/MimicMotion) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/mimicmotion/)</sub>

<a name="matanyone"></a>
### #&#8288;164 [matanyone](https://github.com/pq-yang/matanyone) <sub>score [11](../README.md#-how-we-rank "Score 11/100. Adoption: niche (20) · Freshness: quiet (16) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.7k · custom license · Mar 2026</sub>

**Human video matting model that propagates a first-frame mask through the clip.**

MatAnyone (CVPR 2025) extracts alpha and foreground videos of a person from a video plus a first-frame segmentation mask, using memory propagation built on Cutie. It ships a CLI, a Hugging Face loader, a local Gradio demo with SAM-based click masks, and training and evaluation scripts, including the YouTubeMatte benchmark. The README points to a newer MatAnyone 2 repository.

- **+** Handles multiple targets by running a separate mask per person
- **+** Includes training code, evaluation scripts and the YouTubeMatte benchmark
- **+** Local Gradio demo with click-based masks, plus a hosted Hugging Face Space
- **+** Weights load from Hugging Face or download automatically on first run
- **−** Needs a first-frame segmentation mask from an external tool such as SAM2
- **−** License is NTU S-Lab License 1.0, which restricts redistribution and use
- **−** README says it is superseded by MatAnyone 2
- **−** Last release is v1.0.0 from February 2025; install uses Python 3.8

<sub>Needs Conda, Python 3.8, FFmpeg (Gradio demo), SAM / SAM2 (demo masks) · Models: matanyone.pth (PyTorch), Hugging Face PeiqingYang/MatAnyone · [Repo](https://github.com/pq-yang/matanyone) · [▶️ Demo ↗](https://huggingface.co/spaces/PeiqingYang/MatAnyone) · [🌐 Site ↗](https://pq-yang.github.io/projects/MatAnyone/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/matanyone/)</sub>

<a name="magictime"></a>
### #&#8288;165 [magictime](https://github.com/pku-yuangroup/magictime) <sub>score [10](../README.md#-how-we-rank "Score 10/100. Adoption: niche (11) · Freshness: quiet (24) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.3k · Apache-2.0 · Mar 2026</sub>

**Text-to-video model that generates time-lapse clips of growth, baking and melting.**

Official implementation of MagicTime, a text-to-video pipeline trained to generate metamorphic time-lapse clips such as seeds sprouting, dough baking or ice melting. It ships inference code with batch mode and model weights, and was trained on the 2,265-pair ChronoMagic subset. Output can be styled with community checkpoints such as Realistic Vision, ToonYou and RcnzCartoon.

- **+** Targets time-lapse and metamorphic motion, which general video models handle poorly
- **+** Inference script with batch mode, released weights and training subset
- **+** Hosted options listed: Hugging Face Space, Replicate, Colab notebook, ComfyUI wrapper
- **+** Apache-2.0 license, with public papers and ChronoMagic datasets
- **−** Training code is listed as not yet released
- **−** No tagged release; README news shows little MagicTime work since 2025
- **−** Trained on only 2,265 video-text pairs, so subject range is narrow
- **−** No Docker setup; hardware requirements not given in the visible README

<sub>Needs Hugging Face model weights · Models: MagicTime weights, Realistic Vision, ToonYou, RcnzCartoon, AnimateDiff-style Stable Diffusion · [Repo](https://github.com/pku-yuangroup/magictime) · [▶️ Demo ↗](https://huggingface.co/spaces/BestWishYsh/MagicTime) · [🌐 Site ↗](https://pku-yuangroup.github.io/MagicTime/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/magictime/)</sub>

<a name="echomimic-v3"></a>
### #&#8288;166 [echomimic_v3](https://github.com/antgroup/echomimic_v3) <sub>score [10](../README.md#-how-we-rank "Score 10/100. Adoption: niche (6) · Freshness: quiet (27) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.2k · Apache-2.0 · Mar 2026</sub>

**Audio-driven human video animation model built on Wan2.1 1.3B.**

EchoMimicV3 generates talking-head and half-body videos from a reference image, audio and a text prompt. It fine-tunes the Wan2.1-Fun-V1.1-1.3B-InP base model and ships a preview model and an 8-step Flash variant. Inference runs through Python scripts, a Gradio UI (app_mm.py) or a ComfyUI node from a community contributor.

- **+** Flash variant: 8-step generation, no face mask, 12G VRAM, up to 768x768
- **+** Weights on Hugging Face and ModelScope, code and models under Apache-2.0
- **+** Tunable audio and text CFG, TeaCache and partial_video_length to trade quality for VRAM
- **+** Community Gradio UI (12G VRAM) and ComfyUI node (16G VRAM) available
- **−** Needs manual download of base model, audio encoder and weights into fixed folders
- **−** Windows quantized package is distributed via a Baidu link
- **−** No Docker image or release; setup is conda plus requirements.txt
- **−** Videos longer than 138 frames require Long Video CFG setting

<sub>GPU required · Needs Wan2.1-Fun-V1.1-1.3B-InP, wav2vec2-base-960h, chinese-wav2vec2-base, CUDA >= 12.1, conda · Models: EchoMimicV3-preview, EchoMimicV3-Flash, Wan2.1-Fun-V1.1-1.3B-InP · [Repo](https://github.com/antgroup/echomimic_v3) · [▶️ Demo ↗](https://modelscope.cn/studios/BadToBest/EchoMimicV3) · [🌐 Site ↗](https://antgroup.github.io/ai/echomimic_v3/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/echomimic-v3/)</sub>

<a name="recammaster"></a>
### #&#8288;167 [recammaster](https://github.com/klingairesearch/recammaster) <sub>score [7](../README.md#-how-we-rank "Score 7/100. Adoption: niche (25) · Freshness: quiet (0) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.9k · MIT · Nov 2025</sub>

**Re-renders a video along a new camera path using Wan2.1.**

ReCamMaster takes a single input video and generates a new version with a different camera trajectory, using a video-conditioning scheme. The repo is a reference port to Wan2.1 (T2V 1.3B) built on DiffSynth-Studio, with inference and training scripts and 10 preset camera moves. It also links the MultiCamVideo dataset: 136K Unreal Engine 5 videos across 13.6K scenes.

- **+** Inference and training code plus a Wan2.1 checkpoint (step20000.ckpt) are released
- **+** 10 preset camera trajectories via --cam_type; custom trajectories can be generated
- **+** MultiCamVideo dataset: 136K synchronized UE5 videos with camera extrinsics
- **+** MIT license; ICCV 2025 oral paper
- **−** Paper results used an internal T2V model; the Wan2.1 port may perform worse
- **−** Input videos need at least 81 frames and a metadata.csv with captions
- **−** Training example uses 8 GPUs; no inference hardware requirements listed
- **−** No web UI or hosted demo; the trial is a Google Form with results emailed

<sub>GPU required · Needs DiffSynth-Studio, Rust and Cargo, Wan2.1 weights, PyTorch Lightning · Models: Wan2.1-T2V-1.3B, ReCamMaster-Wan2.1 checkpoint · [Repo](https://github.com/klingairesearch/recammaster) · [🌐 Site ↗](https://jianhongbai.github.io/ReCamMaster/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/recammaster/)</sub>

<a name="consisid"></a>
### #&#8288;168 [consisid](https://github.com/pku-yuangroup/consisid) <sub>score [7](../README.md#-how-we-rank "Score 7/100. Adoption: niche (1) · Freshness: quiet (24) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 867 · Apache-2.0 · Mar 2026</sub>

**Identity-preserving text-to-video generation from a reference face image.**

Official implementation of ConsisID (CVPR 2025 Highlight), a DiT-based text-to-video model that keeps a person's face consistent across generated video without per-identity tuning. The repo includes diffusers inference, a Gradio app, a CLI, training code, data preprocessing and evaluation scripts. Weights are on Hugging Face, ModelScope and WiseModel.

- **+** Tuning-free: one reference face image, no per-identity fine-tuning
- **+** Includes training code, data preprocessing, metric evaluation and a partial dataset
- **+** Merged into diffusers as ConsisIDPipeline; also ships Gradio app and CLI
- **+** xDiT multi-GPU and TeaCache inference scripts included
- **−** About 44 GB GPU memory for 720x480, 49 frames without offloading
- **−** CPU offload and VAE tiling cut it to 5 GB but slow inference and may lower quality
- **−** Same seed and prompt give different results on different machines
- **−** Needs long, detailed prompts; weights are a preview release and only part of the data is open

<sub>GPU required · Needs PyTorch 2.5.1, diffusers, CUDA 11.8 or 12.1, Python 3.11 · Models: ConsisID-preview, CogVideoX, CogVideoX1.5 · [Repo](https://github.com/pku-yuangroup/consisid) · [▶️ Demo ↗](https://huggingface.co/spaces/BestWishYsh/ConsisID-preview-Space) · [📖 Docs ↗](https://huggingface.co/docs/diffusers/main/en/using-diffusers/consisid#identity-preserving-text-to-video) · [🌐 Site ↗](https://pku-yuangroup.github.io/ConsisID/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/consisid/)</sub>

<a name="viewcrafter"></a>
### #&#8288;169 [viewcrafter](https://github.com/drexubery/viewcrafter) <sub>score [6](../README.md#-how-we-rank "Score 6/100. Adoption: niche (18) · Freshness: quiet (0) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.6k · Apache-2.0 · Dec 2025</sub>

**Video-diffusion novel view synthesis from one or a few images with camera control.**

ViewCrafter is the research code for a TPAMI 2025 paper. It generates novel-view videos from a single or sparse set of reference images, using a point cloud from DUSt3R to define camera trajectories that condition a video diffusion model. It ships checkpoints, command-line scripts, a local Gradio app and a Docker Compose setup.

- **+** Handles both single-view and sparse-view input, with a checkpoint trained for each
- **+** Explicit camera trajectory control through configurable render settings
- **+** Checkpoints at 576x1024 and 320x512, with documented VRAM and timing per model
- **+** Includes Gradio app, Docker Compose file and a single-view evaluation script
- **−** Needs about 23.5GB VRAM for the 576x1024 model; 40G A100 was the test card
- **−** Pinned to Python 3.9 and a CUDA 11.7 PyTorch3D build; torch 2.4 can cause OOM
- **−** Research code; README warns of failure cases and seed-dependent results
- **−** Manual download of DUSt3R and ViewCrafter checkpoints is required before running

<sub>GPU required · Docker + Compose · Needs PyTorch3D 0.7.5, DUSt3R ViTLarge checkpoint, conda, Docker with CUDA (optional) · Models: ViewCrafter_25, ViewCrafter_25_sparse, ViewCrafter_16, ViewCrafter_25_512 · [Repo](https://github.com/drexubery/viewcrafter) · [▶️ Demo ↗](https://huggingface.co/spaces/Doubiiu/ViewCrafter) · [🌐 Site ↗](https://drexubery.github.io/ViewCrafter/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/viewcrafter/)</sub>

<a name="hunyuan3d-2-winportable"></a>
### #&#8288;170 [hunyuan3d-2-winportable](https://github.com/yanwenkun/hunyuan3d-2-winportable) <sub>score [5](../README.md#-how-we-rank "Score 5/100. Adoption: niche (13) · Freshness: quiet (4) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.4k · GPL-3.0 · Nov 2025</sub>

**Windows portable bundle for running Hunyuan3D 2.0 and 2.1 image-to-3D locally.**

A 7z archive plus launcher (RUN.bat, UPDATE.bat) that runs the official Hunyuan3D 2.0 and 2.1 Gradio apps on Windows without manual Python setup. It integrates mmgp offloading so geometry generation needs about 3 GB VRAM and texture generation about 6 GB. Models download on demand, and the UI is served at http://localhost:8080/.

- **+** Bundles 2.0, 2.1, official unoptimized 2.0 and API variants in one pack
- **+** mmgp offloading lowers VRAM to roughly 3 GB for shapes, 6 GB for textures
- **+** Separate builds for CUDA 12.9 and 12.6 cover Maxwell through Blackwell GPUs
- **+** Models are fetched on first launch, so the archive stays small
- **−** Windows and NVIDIA only; driver 576.57 or newer required
- **−** Texture generation needs CUDA Toolkit and VS Build Tools 2022 installed separately
- **−** Needs 24 GB or more system RAM for offloading on low-VRAM cards
- **−** Headless Blender (bpy) is not included in the pack

<sub>RAM ≥ 24 GB · GPU required · Needs NVIDIA driver 576.57+, CUDA Toolkit 12.9.1 (texture generation), Visual Studio Build Tools 2022 (texture generation), 7-Zip · Models: Hunyuan3D-2, Hunyuan3D-2mini, Hunyuan3D-2mv, Hunyuan3D-2.1, HunyuanDiT-v1.1-Diffusers-Distilled · port 8080 · [Repo](https://github.com/yanwenkun/hunyuan3d-2-winportable) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/hunyuan3d-2-winportable/)</sub>

<sub>Written from each project README and checked facts; see [how this works](../README.md#-how-this-works). Wrong? [Tell us](https://github.com/archestack/best-of-ai/issues/new/choose).</sub>
