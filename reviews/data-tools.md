# 🕸️ Data and scraping for AI reviews · Best of Open-Source AI

Tools that turn web pages, PDFs and documents into clean text or structured data that models can use. Back to the [leaderboard](../README.md#%EF%B8%8F-data-and-scraping-for-ai).

<sub>🌐 Also on the web: [Data and scraping for AI on archestack.com](https://archestack.com/best-of-ai/data-tools/), each project on its own page.</sub>

<a name="marker"></a>
### 🥇 [marker](https://github.com/datalab-to/marker) <sub>score [96](../README.md#-how-we-rank "Score 96/100. Adoption: widely used (94) · Freshness: active (100) · Maintenance: healthy (98) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 41k · Apache-2.0 · Dec 2026</sub>

**Converts PDFs, Office files and images to markdown, JSON, HTML or chunks.**

Marker is a Python library and CLI that converts PDF, image, PPTX, DOCX, XLSX, HTML and EPUB files into markdown, JSON, HTML or chunks. It handles tables, equations, code blocks and image extraction, and strips headers and footers. OCR and layout run through a surya VLM served locally by vLLM or llama.cpp, with an optional LLM pass (Gemini, Claude, OpenAI-compatible, Ollama and others) for higher accuracy.

- **+** Outputs markdown, JSON with block polygons, HTML or chunks from one pipeline
- **+** Fast mode and --disable_ocr allow CPU-only, text-layer extraction
- **+** Extensible processors, converters and block API for custom logic
- **+** Batch CLI with worker pool, multi-GPU and multi-node sharding options
- **−** Model weights use a modified OpenRAIL-M license with revenue limits for commercial use
- **−** Needs Docker with NVIDIA Container Toolkit, or llama.cpp, for the VLM server
- **−** Non-PDF formats require the extra marker-pdf[full] install
- **−** README points to the paid hosted platform as more accurate than Marker

<sub>GPU optional · Needs PyTorch, Python 3.10+, vLLM via Docker (NVIDIA GPU), llama.cpp llama-server (CPU/Apple Silicon) · Models: surya VLM, Gemini, Claude, OpenAI-compatible, Azure · [Repo](https://github.com/datalab-to/marker) · [▶️ Demo ↗](https://www.datalab.to/playground) · [📖 Docs ↗](https://documentation.datalab.to) · [🌐 Site ↗](https://www.datalab.to) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/marker/)</sub>

<a name="surya"></a>
### 🥈 [surya](https://github.com/datalab-to/surya) <sub>score [94](../README.md#-how-we-rank "Score 94/100. Adoption: widely used (87) · Freshness: active (100) · Maintenance: healthy (99) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 22k · Apache-2.0 · Dec 2026</sub>

**Document OCR, layout and table recognition VLM with a lightweight Python client.**

Surya is a 689M-parameter vision-language model that does page OCR, layout analysis with reading order, and table recognition (HTML with colspan/rowspan). The surya-ocr package is a thin client that spawns or attaches to a vllm, llama.cpp or MLX server. It ships CLI commands, a Python API and a local web viewer (surya_gui). Code is Apache-2.0; model weights use a modified OpenRAIL-M license.

- **+** One VLM handles OCR, layout, reading order, tables and inline math (KaTeX LaTeX)
- **+** Backends: vllm on NVIDIA, llama.cpp on CPU, mlx_vlm on Apple Silicon
- **+** Reports 85.9 on OmniParseBench and 4.5 pages/s on one H100 at 192 DPI
- **+** Can attach to any OpenAI-compatible server via SURYA_INFERENCE_URL
- **−** Model weights are not Apache: free only for research, personal use, and startups under $5M
- **−** NVIDIA GPU path needs Docker or Podman plus the NVIDIA Container Toolkit
- **−** Outputs blocks and HTML only; full Markdown or RAG conversion needs the separate Marker project
- **−** Self-hosted servers must return special tokens (llama-server needs --special)

<sub>GPU optional · Needs vllm (Docker/Podman + NVIDIA Container Toolkit), llama.cpp llama-server, mlx_vlm · Models: Surya 2.5 (689M VLM), OpenAI-compatible servers · port 8000 · [Repo](https://github.com/datalab-to/surya) · [▶️ Demo ↗](https://www.datalab.to/playground) · [📖 Docs ↗](https://documentation.datalab.to) · [🌐 Site ↗](https://www.datalab.to) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/surya/)</sub>

<a name="opendataloader-pdf"></a>
### 🥉 [opendataloader-pdf](https://github.com/opendataloader-project/opendataloader-pdf) <sub>score [93](../README.md#-how-we-rank "Score 93/100. Adoption: widely used (91) · Freshness: active (100) · Maintenance: healthy (96) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 31k · Apache-2.0 · Dec 2026</sub>

**PDF parser that outputs Markdown, JSON with bounding boxes, and Tagged PDF.**

Java-based PDF parser with Python, Node.js and Java SDKs. It extracts Markdown, JSON with per-element bounding boxes, and HTML, using XY-Cut++ reading order in a deterministic local mode. An optional hybrid mode sends complex pages to a Docling-based backend for OCR, borderless tables, LaTeX formulas and chart descriptions. It also auto-tags untagged PDFs into Tagged PDF.

- **+** Bounding boxes and element types for every extracted item, usable for source citations
- **+** Local mode needs no GPU; README reports 0.015 s/page
- **+** Hybrid mode adds OCR, LaTeX formulas and chart descriptions; OCR engine is selectable
- **+** Reports 0.907 overall on its own 200-PDF benchmark, ahead of docling and marker
- **−** Requires Java 11+ on the host, even when using the Python package
- **−** Each convert() call spawns a JVM, so calls must be batched
- **−** PDF/UA export and accessibility studio are enterprise-only
- **−** Does not process Word, Excel or PowerPoint; benchmark is run by the project itself

<sub>no GPU · Needs Java 11+, Python 3.10+ (Python SDK), Docling backend (hybrid mode) · Models: Docling, EasyOCR, RapidOCR, Tesseract, SmolVLM (256M) · port 5002 · [Repo](https://github.com/opendataloader-project/opendataloader-pdf) · [📖 Docs ↗](https://opendataloader.org/docs/quick-start-python) · [🌐 Site ↗](https://opendataloader.org) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/opendataloader-pdf/)</sub>

<a name="mineru"></a>
### #&#8288;4 [mineru](https://github.com/opendatalab/mineru) <sub>score [92](../README.md#-how-we-rank "Score 92/100. Adoption: widely used (97) · Freshness: active (100) · Maintenance: healthy (99) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 86k · custom license · Dec 2026</sub>

**Parses PDFs, images and Office files into Markdown and structured JSON.**

MinerU converts PDFs, scanned images, Office, OpenDocument, EPUB, OFD, HTML and CSV files into Markdown, HTML, LaTeX, DOCX and structured content lists. It offers four parsing tiers (flash, basic, standard, advanced), a Python SDK, a /v1/tasks HTTP API, a multi-service router and a Gradio WebUI. It also ships an agent skill and a local document library with stable page and block locators.

- **+** Handles PDF, images, DOC/DOCX, PPT/PPTX, XLS/XLSX, EPUB, OFD, HTML and CSV inputs
- **+** Four parsing tiers trade speed against layout and OCR quality
- **+** Runs on CPU, with automatic ONNX acceleration on Intel, AMD, NVIDIA and Apple GPUs
- **+** VLM backends include llama.cpp, vLLM and LMDeploy
- **−** 4.1 replaced the /v1/uploads and /v1/parse/jobs APIs, a breaking change for existing clients
- **−** Requires Python 3.11 to 3.14; older interpreters are unsupported
- **−** HuggingFace demo offers only the flash and basic tiers
- **−** License is detected as NOASSERTION, so terms need manual review

<sub>GPU optional · Docker + Compose · Needs Python 3.11-3.14, uv · Models: ONNX, Torch, llama.cpp, vLLM, LMDeploy · [Repo](https://github.com/opendatalab/mineru) · [▶️ Demo ↗](https://huggingface.co/spaces/opendatalab/MinerU) · [📖 Docs ↗](https://opendatalab.github.io/MinerU/) · [🌐 Site ↗](https://mineru.net/OpenSourceTools/Extractor?source=github) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/mineru/)</sub>

<a name="skill-seekers"></a>
### #&#8288;5 [skill_seekers](https://github.com/yusufkaraaslan/skill_seekers) <sub>score [89](../README.md#-how-we-rank "Score 89/100. Adoption: widely used (83) · Freshness: active (100) · Maintenance: healthy (91) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 16k · MIT · Dec 2026</sub>

**CLI that turns docs, repos, PDFs and videos into AI skills and RAG data.**

Skill Seekers is a Python CLI that scrapes 18 source types (doc sites, GitHub repos, PDFs, Word, Jupyter, OpenAPI, YouTube, Confluence, Notion and others) and packages the result for 22 targets. Targets include Claude/Gemini/OpenAI skills, LangChain and LlamaIndex documents, and vector stores such as Chroma, Qdrant and Pinecone. It also ships an MCP server with 40 tools and can install skills into 19 coding agents.

- **+** Handles 18 source types and exports to 22 targets from one scrape
- **+** AI enhancement runs via API providers or local agents such as Claude Code, no API cost
- **+** Ships an MCP server (40 tools) with stdio and HTTP transports
- **+** Doc scraper checks sitemap.xml and llms.txt, and falls back to headless browser rendering
- **−** Quality of SKILL.md depends on an external LLM agent or API for enhancement
- **−** Video visual extraction needs extra installs, including GPU-specific PyTorch and easyocr
- **−** Large doc sets (10K+ pages) need a separate streaming mode and take long
- **−** Speed and quality claims like '99% faster' are not backed by published benchmarks

<sub>GPU optional · Docker + Compose · Needs Python 3.10+, Git, Anthropic/Gemini/OpenAI API or local agent (optional), Whisper, PyTorch, easyocr (video extras) · Models: Claude, Gemini, OpenAI, Kimi, MiniMax · port 8765 · [Repo](https://github.com/yusufkaraaslan/skill_seekers) · [📖 Docs ↗](https://github.com/yusufkaraaslan/Skill_Seekers/blob/main/docs/README.md) · [🌐 Site ↗](https://skillseekersweb.com/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/skill-seekers/)</sub>

<a name="liteparse"></a>
### #&#8288;6 [liteparse](https://github.com/run-llama/liteparse) <sub>score [89](../README.md#-how-we-rank "Score 89/100. Adoption: widely used (81) · Freshness: active (100) · Maintenance: healthy (91) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 14k · Apache-2.0 · Dec 2026</sub>

**Local PDF and Office document parser with bounding boxes and Markdown output.**

LiteParse extracts spatially laid-out text from PDFs using PDFium, at roughly 2-5 ms per page, and converts DOCX, XLSX, PPTX and images through LibreOffice or Rust image crates. It outputs Markdown, JSON with bounding boxes, or plain text, and can run Tesseract or an HTTP OCR server on pages that need it. A Rust core ships with a `lit` CLI plus Node.js, Python and WASM bindings.

- **+** No ML model or GPU required; ~2-5 ms per page text extraction via PDFium
- **+** Bindings for Rust, Node.js, Python and browser WASM, with one `lit` CLI
- **+** Pluggable OCR: bundled Tesseract or any server following its OCR HTTP API spec
- **+** Worker pool mode gives parallel parsing and hard per-parse timeouts
- **−** Markdown is heuristic and rule-based; complex layouts may render imperfectly
- **−** Charts score near zero in its own ParseBench results
- **−** Math is not output as LaTeX; olmOCR-bench math categories score 0%
- **−** Office formats depend on LibreOffice for conversion

<sub>no GPU · Docker · Needs LibreOffice (for DOCX/XLSX/PPTX), Optional HTTP OCR server (EasyOCR, PaddleOCR, RapidOCR) · Models: Tesseract OCR (bundled), PaddleOCR PP-OCRv5 via HTTP, EasyOCR via HTTP · [Repo](https://github.com/run-llama/liteparse) · [📖 Docs ↗](https://developers.llamaindex.ai/liteparse/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/liteparse/)</sub>

<a name="cvat"></a>
### #&#8288;7 [cvat](https://github.com/cvat-ai/cvat) <sub>score [88](../README.md#-how-we-rank "Score 88/100. Adoption: widely used (84) · Freshness: active (100) · Maintenance: healthy (82) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 17k · MIT · Dec 2026</sub>

**Self-hosted annotation tool for image, video, audio and 3D point cloud datasets.**

CVAT is a web-based labeling platform for computer vision datasets. It supports boxes, polygons, masks, keypoints and cuboids on images, video, audio and point clouds, organized into projects, tasks and jobs with roles and review. Auto-annotation runs through Nuclio serverless functions (SAM, YOLO v7, RetinaNet and others), and data exports in 20+ formats such as COCO and YOLO.

- **+** Covers image, video, audio and 3D point cloud annotation in one tool
- **+** Exports and imports 20+ formats including COCO, YOLO, Pascal VOC and KITTI
- **+** Python SDK, CLI and REST API for scripting task creation and exports
- **+** Multi-user organizations with roles, task assignment, comments and review workflows
- **−** Auto-annotation needs a separate Nuclio serverless stack and manual nuctl function deployment
- **−** Built-in SAM 2/SAM 3 labeling, SSO and quality control UI are paid-only
- **−** Serverless model code may use third-party assets with non-commercial licenses
- **−** Safari is unsupported and Firefox has caveats; testing targets Chromium browsers

<sub>Docker + Compose · Needs Docker Engine, Docker Compose, Git, Nuclio (for auto-annotation), Grafana (for analytics) · Models: SAM, IOG, RetinaNet R101, HRNet32, TransT · port 8080 · [Repo](https://github.com/cvat-ai/cvat) · [▶️ Demo ↗](https://app.cvat.ai) · [📖 Docs ↗](https://docs.cvat.ai/docs/) · [🌐 Site ↗](https://www.cvat.ai/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/cvat/)</sub>

<a name="cocoindex"></a>
### #&#8288;8 [cocoindex](https://github.com/cocoindex-io/cocoindex) <sub>score [88](../README.md#-how-we-rank "Score 88/100. Adoption: popular (78) · Freshness: active (100) · Maintenance: healthy (88) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 12k · Apache-2.0 · Dec 2026</sub>

**Incremental Python pipelines that keep vector indexes and agent context fresh.**

CocoIndex is a Python framework with a Rust core for declaring how source data (files, code, PDFs, Slack, databases) maps to a target such as Postgres/pgvector or LanceDB. It memoizes by input and code hash, so after a change only the affected rows are recomputed and re-embedded. It also tracks lineage from each target row back to its source.

- **+** Memoization keyed on input and code hash re-embeds only changed files
- **+** Pipelines are plain Python functions, not a DAG or YAML config
- **+** Per-row lineage traces target vectors back to source content
- **+** Rust core with retries, back-off and dead-letter queues, per the README
- **−** Library only: no UI, you write and run the pipeline code yourself
- **−** Python 3.10-3.13 supported; other languages are not mentioned
- **−** Quickstart needs an external target store such as Postgres
- **−** README is marketing-heavy; connector and scale details are only in the docs

<sub>Needs Python 3.10-3.13, Postgres (pgvector) or LanceDB as target · Models: sentence-transformers · [Repo](https://github.com/cocoindex-io/cocoindex) · [📖 Docs ↗](https://cocoindex.io/docs) · [🌐 Site ↗](https://cocoindex.io) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/cocoindex/)</sub>

<a name="agent-reach"></a>
### #&#8288;9 [agent-reach](https://github.com/panniantong/agent-reach) <sub>score [87](../README.md#-how-we-rank "Score 87/100. Adoption: widely used (99) · Freshness: active (100) · Maintenance: healthy (85) · Agent-ready: none (15) (each out of 100, weighted). Click for how we rank.") · ⭐ 124k · MIT · Dec 2026</sub>

**CLI that gives coding agents read access to login-gated and Chinese web platforms.**

Agent Reach is a Python CLI that wraps upstream tools such as bili-cli, yt-dlp, Jina Reader and Exa behind one command format: `agent-reach <channel> <action>`. It covers Bilibili, V2EX, GitHub, YouTube, Xiaohongshu, Xueqiu, Reddit, Twitter and others, trying an ordered list of tools per action with fallbacks. It is read-only, and login-gated sites use a dedicated background browser that copies your Chrome session for that site.

- **+** Covers Chinese platforms (Bilibili, Xiaohongshu, V2EX, Xueqiu) that generic agent search handles poorly
- **+** Per-action ordered tool list with automatic fallback when an upstream tool breaks
- **+** Read-only by design: no posting, commenting, liking or messaging
- **+** All tools, logins and settings live in `~/.agent-reach/`, so removal is contained
- **−** Twitter, Facebook and Instagram channels are labeled experimental and may break at any time
- **−** Login-gated channels copy your Chrome session, usually the main account; README advises a spare account
- **−** YouTube and Xiaoyuzhou transcription needs a Groq or OpenAI key
- **−** README is mainly in Chinese; the English docs are a separate file

<sub>no GPU · Needs uv, Python 3.10+, bili-cli, yt-dlp, Jina Reader, Exa, Groq or OpenAI API key (transcription) · [Repo](https://github.com/panniantong/agent-reach) · [📖 Docs ↗](https://github.com/Panniantong/Agent-Reach/blob/main/docs/README_en.md) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/agent-reach/)</sub>

<a name="docling"></a>
### #&#8288;10 [docling](https://github.com/docling-project/docling) <sub>score [87](../README.md#-how-we-rank "Score 87/100. Adoption: widely used (96) · Freshness: active (100) · Maintenance: fair (79) · Agent-ready: minimal (45) (each out of 100, weighted). Click for how we rank.") · ⭐ 72k · MIT · Dec 2026</sub>

**Python library that converts PDFs, Office files and more into structured text.**

Docling parses PDF, DOCX, PPTX, XLSX, HTML, EPUB, images, audio and other formats into a unified DoclingDocument, then exports to Markdown, HTML or lossless JSON. PDF handling covers layout, reading order, tables, code and formulas, with OCR and VLM options such as GraniteDocling. It runs locally via a Python API or CLI, and also ships an MCP server and a docling-serve API server.

- **+** Handles a wide format list: PDF, Office, ODF, EPUB, email, calendar, audio and video
- **+** PDF layout, table structure, formula and reading-order extraction with OCR for scans
- **+** Runs locally, usable in air-gapped setups; MIT licensed
- **+** Integrates with LangChain, LlamaIndex, CrewAI and Haystack; has MCP server and API server
- **−** Model weights carry their own licenses, separate from the MIT code
- **−** Metadata extraction and chemistry understanding are listed as not yet available
- **−** Requires Python 3.10 or higher; Python 3.9 dropped in 2.70.0

<sub>GPU optional · Docker · Models: GraniteDocling, VLMs, ASR models, OCR engines · [Repo](https://github.com/docling-project/docling) · [📖 Docs ↗](https://docling-project.github.io/docling/) · [🌐 Site ↗](https://docling-project.github.io/docling/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/docling/)</sub>

<a name="labelme"></a>
### #&#8288;11 [labelme](https://github.com/wkentaro/labelme) <sub>score [87](../README.md#-how-we-rank "Score 87/100. Adoption: widely used (84) · Freshness: active (100) · Maintenance: healthy (91) · Agent-ready: minimal (45) (each out of 100, weighted). Click for how we rank.") · ⭐ 16k · GPL-3.0 · Dec 2026</sub>

**Desktop image annotation tool with polygon labeling and SAM-assisted masks.**

Labelme is a Qt (PySide6) desktop app for annotating images with polygon, rectangle, circle, line and point shapes, saved as JSON files. It exports VOC and COCO datasets and offers AI-assisted annotation: SAM and EfficientSAM for point-to-polygon, YOLO-world and SAM3 for text-to-annotation. It is an application, not a library, with no stable Python API.

- **+** Supports polygon, rectangle, circle, line, point shapes plus image-level flags
- **+** Exports VOC and COCO datasets for segmentation and detection
- **+** Built-in SAM, EfficientSAM, YOLO-world and SAM3 assisted labeling
- **+** Installs with pip; UI translated into 20 languages
- **−** v7 requires Python 3.12+ and PySide6; Qt5 users must pin labelme<7
- **−** No stable Python API; internal modules were made private in v7
- **−** Standalone no-Python app is a paid one-time purchase
- **−** Single-user desktop GUI; no team or review workflow described

<sub>Needs Python 3.12+, PySide6 (Qt6) · Models: SAM, EfficientSAM, YOLO-world, SAM3 · [Repo](https://github.com/wkentaro/labelme) · [📖 Docs ↗](https://www.labelme.io/docs/install-labelme-terminal) · [🌐 Site ↗](https://labelme.io) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/labelme/)</sub>

<a name="crawl4ai"></a>
### #&#8288;12 [Crawl4AI](https://github.com/unclecode/crawl4ai) <sub>score [86](../README.md#-how-we-rank "Score 86/100. Adoption: widely used (98) · Freshness: active (100) · Maintenance: healthy (88) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 89k · Apache-2.0 · Dec 2026</sub>

**Async Python web crawler that outputs LLM-ready Markdown and structured JSON.**

Crawl4AI drives Playwright browsers (Chromium, Firefox, WebKit) to fetch pages and convert them to filtered Markdown or JSON, using CSS/XPath schemas or an LLM. It ships as a pip library, a `crwl` CLI and a Docker REST server with MCP, a dashboard and a playground on port 11235. A separate hosted cloud adds search, SERP and answer endpoints.

- **+** Schema-based CSS/XPath extraction works without any LLM call
- **+** Fit Markdown filters (pruning, BM25, LLM) strip menus and boilerplate
- **+** Deep crawl with BFS, DFS and score-ordered strategies, resumable after crashes
- **+** Docker server has REST endpoints, MCP and token auth by default
- **−** Search, SERP and answer endpoints exist only in the hosted cloud
- **−** Self-hosted bot-wall handling relies on your own proxies and settings
- **−** Needs a Playwright browser install, so heavier than plain HTTP scrapers
- **−** LLM extraction requires an external provider key or a local model endpoint

<sub>no GPU · Docker + Compose · Needs Playwright browsers (Chromium), Docker (optional), LLM provider via LiteLLM (optional) · Models: any LiteLLM provider (OpenAI, Ollama) · port 11235 · [Repo](https://github.com/unclecode/crawl4ai) · [📖 Docs ↗](https://docs.crawl4ai.com) · [🌐 Site ↗](https://crawl4ai.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/crawl4ai/)</sub>

<a name="moli"></a>
### #&#8288;13 [moli](https://github.com/lexmount/moli) <sub>score [86](../README.md#-how-we-rank "Score 86/100. Adoption: widely used (89) · Freshness: active (100) · Maintenance: healthy (89) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 26k · Apache-2.0 · Dec 2026</sub>

**Rust headless browser for AI agents with CLI, CDP and WebDriver access.**

Moli is a standalone browser kernel written in Rust (V8, Stylo, Taffy, Parley), not a Chromium wrapper. It fetches pages as HTML, Markdown, JSON or a semantic tree, and serves CDP, WebDriver Classic and WebDriver BiDi from one endpoint. Layout and painting run only on demand with `--layout`, so DOM-only work skips them.

- **+** One binary serves CDP, WebDriver Classic and BiDi; no ChromeDriver or Chrome install needed
- **+** README reports median peak memory of 92 MiB versus 697 MiB for Chrome on 557 tasks
- **+** Layout, screenshots and PDF are opt-in via --layout, so DOM-only fetches skip rendering
- **+** Playwright connects directly over CDP at port 9222; prebuilt installers for Linux, macOS, Windows
- **−** Passes 81.9% of 1,308 comparable Lexbench tasks; Chrome passes 99.8%
- **−** Trails other browsers on text, formula and table extraction in WebMainBench
- **−** No Docker image or compose file detected
- **−** Visual output is software-rendered on CPU, with no GPU compositor or persistent window

<sub>no GPU · Needs libcurl, V8 · port 9222 · [Repo](https://github.com/lexmount/moli) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/moli/)</sub>

<a name="chandra"></a>
### #&#8288;14 [chandra](https://github.com/datalab-to/chandra) <sub>score [85](../README.md#-how-we-rank "Score 85/100. Adoption: popular (80) · Freshness: active (100) · Maintenance: fair (77) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 13k · Apache-2.0 · Dec 2026</sub>

**OCR model and CLI that converts PDFs and images to Markdown, HTML or JSON.**

Chandra OCR 2 is a vision-language OCR model with a Python CLI and SDK that turns images and PDFs into Markdown, HTML or JSON, keeping layout blocks with bounding boxes. It runs through a vLLM server or locally via HuggingFace Transformers, and includes a small web viewer for inspecting output. Code is Apache-2.0, but the model weights use a modified OpenRAIL-M license with commercial limits.

- **+** Outputs Markdown, HTML and JSON with layout block chunks and bounding boxes
- **+** Claims 90+ languages, with published per-language benchmark tables
- **+** Two backends: vLLM server for batches, HuggingFace for local runs
- **+** Handles tables, math, handwriting and forms; README shows example outputs
- **−** Weights under modified OpenRAIL-M: free only for research, personal use and startups under $2M
- **−** README says the hosted Datalab API is more accurate than the open weights
- **−** Throughput benchmark is 1.44 pages/s on an H100 80GB; smaller GPUs not documented
- **−** chandra_vllm launches a Docker or Podman container, so a container runtime is needed

<sub>GPU required · Needs vLLM, Docker or Podman (for chandra_vllm), PyTorch and Transformers (hf extra) · Models: datalab-to/chandra-ocr-2, HuggingFace Transformers, vLLM · port 8000 · [Repo](https://github.com/datalab-to/chandra) · [▶️ Demo ↗](https://www.datalab.to/playground) · [📖 Docs ↗](https://documentation.datalab.to) · [🌐 Site ↗](https://www.datalab.to) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/chandra/)</sub>

<a name="rerun"></a>
### #&#8288;15 [rerun](https://github.com/rerun-io/rerun) <sub>score [85](../README.md#-how-we-rank "Score 85/100. Adoption: popular (78) · Freshness: active (100) · Maintenance: healthy (81) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 12k · Apache-2.0 · Dec 2026</sub>

**Multimodal data logging, viewer and query engine for robotics.**

Rerun logs multi-rate data such as images, point clouds, transforms, time series, joint states and video through Python, Rust and C++ SDKs. A built-in viewer renders the streams in sync on a timeline. The stored data can be queried with dataframes or SQL and streamed into training. It reads MCAP, rrd and LeRobot, and the storage layer is written in Rust.

- **+** SDKs for Python, Rust and C++; pip install rerun-sdk bundles the viewer
- **+** Ingests MCAP, rrd and LeRobot alongside direct SDK logging
- **+** Time-aware viewer with scrubbing; in-memory buffer size is configurable
- **+** Viewer also runs in the browser at rerun.io/viewer
- **−** API still evolving; README warns to expect breaking changes
- **−** Viewer slows down with too many entities
- **−** Multi-million point clouds can be slow
- **−** Rerun Hub catalog for teams is commercial, limited to design partners

<sub>Needs nasm (optional, for faster video decoding when building the CLI) · [Repo](https://github.com/rerun-io/rerun) · [▶️ Demo ↗](https://www.rerun.io/viewer) · [📖 Docs ↗](https://rerun.io/docs) · [🌐 Site ↗](https://www.rerun.io/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/rerun/)</sub>

<a name="tesseract"></a>
### #&#8288;16 [tesseract](https://github.com/tesseract-ocr/tesseract) <sub>score [84](../README.md#-how-we-rank "Score 84/100. Adoption: widely used (97) · Freshness: active (100) · Maintenance: healthy (84) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 78k · Apache-2.0 · Dec 2026</sub>

**OCR engine and command-line tool with LSTM recognition for 100+ languages.**

Tesseract is a C++ OCR engine (libtesseract) with a tesseract command-line program. Version 4 and later use an LSTM line-recognition engine, and the legacy Tesseract 3 engine is available with --oem 0. It reads PNG, JPEG and TIFF through Leptonica and writes plain text, hOCR, PDF, TSV, ALTO and PAGE.

- **+** Recognizes more than 100 languages with UTF-8 support using downloadable traineddata files
- **+** Outputs plain text, hOCR, PDF, invisible-text PDF, TSV, ALTO and PAGE
- **+** C and C++ APIs plus a CLI; wrappers for other languages are listed in the docs
- **+** Can be trained for additional languages; Apache-2.0 licensed
- **−** No GUI included; third-party front-ends are needed
- **−** Accuracy depends on input image quality; preprocessing is often required
- **−** Leptonica opens images only, not documents like PDF
- **−** Legacy engine mode needs separate legacy-compatible traineddata files

<sub>no GPU · Needs Leptonica, traineddata files · Models: LSTM traineddata, legacy Tesseract 3 traineddata · [Repo](https://github.com/tesseract-ocr/tesseract) · [📖 Docs ↗](https://tesseract-ocr.github.io/tessdoc/) · [🌐 Site ↗](https://tesseract-ocr.github.io/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/tesseract/)</sub>

<a name="markitdown"></a>
### #&#8288;17 [markitdown](https://github.com/microsoft/markitdown) <sub>score [83](../README.md#-how-we-rank "Score 83/100. Adoption: widely used (100) · Freshness: active (100) · Maintenance: fair (77) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 204k · MIT · Dec 2026</sub>

**Python library and CLI that converts office files, PDFs and audio to Markdown.**

MarkItDown converts PDF, Word, PowerPoint, Excel, images, audio, HTML, CSV/JSON/XML, ZIP, EPub and YouTube URLs into Markdown that keeps headings, lists, tables and links. It runs as a Python library or the `markitdown` CLI. It can optionally call an OpenAI-compatible LLM for image descriptions, or Azure Document Intelligence and Content Understanding for higher-quality extraction. Output targets LLM pipelines, not human-facing fidelity.

- **+** Covers many formats (PDF, DOCX, PPTX, XLSX, EPub, ZIP, YouTube) through one convert call
- **+** Built-in converters run offline; install only needed formats via extras like [pdf,docx,pptx]
- **+** Plugin system, plus a markitdown-ocr plugin that uses an LLM vision client for embedded images
- **+** Optional Azure Document Intelligence and Content Understanding backends with YAML front matter fields
- **−** Not meant for high-fidelity conversion for human reading, per the README
- **−** Runs with the calling process's privileges; untrusted input must be sanitized by the caller
- **−** Azure backends are billable; Content Understanding is the only route for video
- **−** Repo accepts no web server, REST API or GUI; those must be separate projects

<sub>no GPU · Docker · Needs Python 3.10-3.14, Azure Document Intelligence (optional), Azure Content Understanding (optional), OpenAI-compatible client (optional) · Models: OpenAI-compatible vision models (gpt-4o in examples) · [Repo](https://github.com/microsoft/markitdown) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/markitdown/)</sub>

<a name="rea-video"></a>
### #&#8288;18 [rea-video](https://github.com/juneyaooo/rea-video) <sub>score [83](../README.md#-how-we-rank "Score 83/100. Adoption: widely used (87) · Freshness: active (100) · Maintenance: fair (79) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 22k · Apache-2.0 · Dec 2026</sub>

**Agent skill and CLI that breaks a video into shots and judges how each was made.**

rea-video splits a video into shots and decides for each whether it was filmed, AI-generated or built in code, using frame cadence, sensor noise, metadata AIGC tags and audio analysis. It outputs a remake plan and a report.html with per-shot evidence, prompts, camera and lighting notes, and an audio breakdown. It is designed to be driven by Claude Code, Codex or a similar agent, and can optionally use Gemini or Doubao for better accuracy.

- **+** Offline tools-only mode needs no paid model; README reports 98–99% accuracy on original files
- **+** Judges each shot separately as live, AI, 3D or code, then reassembles on the original timeline
- **+** Exports captions to SRT/ASS and reports BPM, cuts and sound effect placement
- **+** Remake plan batches shots by target video model limits such as clip length and reference images
- **−** Accuracy on re-encoded platform videos drops to 88.6% without a vision model or agent review
- **−** Does not render video; automatic regeneration needs the separate capsule-cinema project
- **−** Docs are in Chinese only for now
- **−** Built around an agent workflow; no standalone UI or hosted demo

<sub>Needs ffmpeg, Python 3.10+ · Models: Gemini, Doubao · [Repo](https://github.com/juneyaooo/rea-video) · [🌐 Site ↗](https://www.reavideo.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/rea-video/)</sub>

<a name="x-anylabeling"></a>
### #&#8288;19 [x-anylabeling](https://github.com/cvhub520/x-anylabeling) <sub>score [83](../README.md#-how-we-rank "Score 83/100. Adoption: popular (76) · Freshness: active (100) · Maintenance: healthy (100) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 11k · GPL-3.0 · Dec 2026</sub>

**Desktop app for AI-assisted annotation of images, video, text and point clouds.**

X-AnyLabeling is a cross-platform desktop annotation tool for building datasets for detection, segmentation, pose, OCR, tracking, VQA and 3D point clouds. It integrates models such as YOLO variants, SAM 1/2/3, Grounding DINO and several VLMs for auto-labeling, run locally via ONNX Runtime, TensorRT or OpenCV DNN, or remotely via vLLM, SGLang or its own server. It imports and exports COCO, VOC, YOLO, DOTA, MOT and others.

- **+** Wide model library: YOLO family, SAM 1/2/3, Grounding DINO, RF-DETR, PP-OCR, Qwen3-VL
- **+** Exports COCO, VOC, YOLO, DOTA, MOT, PPOCR, ShareGPT and other formats
- **+** Covers many tasks in one tool: boxes, polygons, rotated boxes, tracking, OCR, VQA, 3D point clouds
- **+** Runs on Windows, Linux and macOS; remote inference via X-AnyLabeling-Server, vLLM or SGLang
- **−** GPL-3.0 license imposes copyleft terms on derived or redistributed code
- **−** Requires Python 3.11+ for source or PyPI install
- **−** Contributions require signing a Contributor License Agreement

<sub>GPU optional · Needs ONNX Runtime, TensorRT, OpenCV DNN, vLLM, SGLang · Models: ONNX, YOLO, SAM, Grounding DINO, Qwen3-VL · [Repo](https://github.com/cvhub520/x-anylabeling) · [📖 Docs ↗](https://xanylabeling.com/docs/x-anylabeling/user_guide) · [🌐 Site ↗](https://xanylabeling.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/x-anylabeling/)</sub>

<a name="kordoc"></a>
### #&#8288;20 [kordoc](https://github.com/chrisryugj/kordoc) <sub>score [83](../README.md#-how-we-rank "Score 83/100. Adoption: known (47) · Freshness: active (100) · Maintenance: healthy (100) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.4k · MIT · Dec 2026</sub>

**Parses HWP, HWPX, PDF and Office files into Markdown, as library, CLI and MCP server.**

kordoc converts Korean government document formats (HWP 3.x/5.x, HWPX, HWPML) plus PDF, XLS/XLSX, DOCX, PPTX and images into Markdown and structured blocks. It also writes HWPX from Markdown, converts HWP to HWPX, fills forms and lints documents. It runs as a Node.js library, a CLI, and an MCP server with 22 tools, with local CPU OCR and an offline mode.

- **+** Reads HWP/HWPX without Hancom Office; 10,342/10,342 tables matched on 2,424 HWPX files
- **+** Local OCR on CPU with no API key; KORDOC_OFFLINE=1 blocks all external network calls
- **+** Emits RAG chunks with heading paths, plus Python and Java SDKs
- **+** Also generates HWPX from Markdown, converts HWP to HWPX, and fills forms
- **−** README is written in Korean; an English version is linked separately
- **−** OCR table structure matched only 33 of 65 tables in its own benchmark
- **−** Parallel batch conversion with --jobs increases memory use
- **−** HWP to HWPX conversion fully matches only 69 of 232 compared pairs

<sub>no GPU · Needs Node.js 20+ · Models: HWP 3.x/5.x, HWPX, HWPML, PDF, XLS/XLSX · [Repo](https://github.com/chrisryugj/kordoc) · [📖 Docs ↗](https://github.com/chrisryugj/kordoc/blob/main/docs/usage.md) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/kordoc/)</sub>

<a name="langextract"></a>
### #&#8288;21 [langextract](https://github.com/google/langextract) <sub>score [82](../README.md#-how-we-rank "Score 82/100. Adoption: widely used (94) · Freshness: active (100) · Maintenance: fair (78) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 40k · Apache-2.0 · Dec 2026</sub>

**Python library that extracts grounded structured data from text using LLMs.**

LangExtract is a Python library that takes a prompt and a few examples and uses an LLM to pull structured entities and attributes out of unstructured text. Each extraction is mapped to its character span in the source, and results can be rendered as an interactive HTML review page. Long documents are handled with chunking, parallel workers and multiple passes, using Gemini, OpenAI or local Ollama models.

- **+** Each extraction carries a char_interval into the source; ungrounded results get None
- **+** Long-document handling via chunking, max_workers and extraction_passes for recall
- **+** Supports Gemini, OpenAI (with Batch API), Vertex AI batch and local Ollama models
- **+** Plugin system for custom model providers, plus a community provider registry
- **−** Needs few-shot examples; misaligned examples trigger prompt alignment warnings
- **−** Ollama provider does not support output_schema
- **−** Controlled generation is described for supported models like Gemini; quality depends on the LLM
- **−** Library only, no server or UI; visualization is a static HTML file

<sub>no GPU · Docker · Needs Gemini, OpenAI or Vertex AI API key, or a local Ollama server · Models: Gemini, OpenAI, Ollama, Vertex AI, OpenAI-compatible endpoints · [Repo](https://github.com/google/langextract) · [▶️ Demo ↗](https://google-langextract.hf.space/) · [📖 Docs ↗](https://github.com/google/langextract/blob/main/docs/examples/longer_text_example.md) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/langextract/)</sub>

<a name="trafilatura"></a>
### #&#8288;22 [trafilatura](https://github.com/adbar/trafilatura) <sub>score [82](../README.md#-how-we-rank "Score 82/100. Adoption: popular (67) · Freshness: active (100) · Maintenance: healthy (96) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 7.4k · Apache-2.0 · Dec 2026</sub>

**Python library and CLI that extracts main text and metadata from web pages.**

Trafilatura downloads web pages, crawls sitemaps and feeds, and extracts main text, metadata and comments from HTML while dropping headers, footers and boilerplate. It uses its own rule-based extractor with jusText and readability-lxml as fallbacks, and outputs TXT, Markdown, CSV, JSON, HTML, XML or XML-TEI. It runs as a Python package or command-line tool and needs no database.

- **+** Reports top results in ScrapingHub and Bevendorff et al. 2023 extraction benchmarks
- **+** Handles discovery too: sitemaps (TXT, XML), feeds (ATOM, JSON, RSS), URL filtering and deduplication
- **+** Outputs TXT, Markdown, CSV, JSON, HTML, XML and XML-TEI, with metadata fields
- **+** Works on live URLs or already downloaded HTML; no database required
- **−** Rule-based extraction with fallbacks; no LLM or JavaScript rendering mentioned
- **−** Versions before v1.8.0 are GPLv3+, which matters when pinning old releases
- **−** Not an AI-native tool; LLM or RAG pipeline integration is left to the user

<sub>no GPU · Needs jusText, readability-lxml · [Repo](https://github.com/adbar/trafilatura) · [📖 Docs ↗](https://trafilatura.readthedocs.io/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/trafilatura/)</sub>

<a name="unstructured"></a>
### #&#8288;23 [unstructured](https://github.com/unstructured-io/unstructured) <sub>score [81](../README.md#-how-we-rank "Score 81/100. Adoption: widely used (83) · Freshness: active (100) · Maintenance: healthy (88) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 16k · Apache-2.0 · Dec 2026</sub>

**Python library that parses PDFs, Office files and HTML into typed elements.**

The unstructured library parses documents such as PDF, HTML, Word, email and images into typed elements (titles, narrative text, tables). A single `partition` function detects the file type and routes it to a format-specific parser. It installs from PyPI with per-format extras or runs from a Docker image, and some formats need system packages such as poppler, tesseract and libreoffice.

- **+** One `partition` call auto-detects file type and dispatches to format-specific parsers
- **+** Per-format pip extras (docx, pptx, pdf) keep installs smaller for narrow use cases
- **+** Apache-2.0 licensed; multi-platform Docker images for x86_64 and Apple silicon
- **+** Batch ingestion and connectors are available through the separate unstructured-ingest project
- **−** README's own benchmark lists table cell content accuracy of 0.426 versus 0.866 for the paid API
- **−** PDF, image and Office parsing needs system packages: poppler, tesseract, libreoffice
- **−** Sends anonymous telemetry by default; opt out with DO_NOT_TRACK or SCARF_NO_ANALYTICS
- **−** Highest-quality output is only in the hosted Transform API, not this library

<sub>Docker · Needs poppler-utils, tesseract-ocr, libmagic-dev, libreoffice · [Repo](https://github.com/unstructured-io/unstructured) · [📖 Docs ↗](https://docs.unstructured.io) · [🌐 Site ↗](https://unstructured.io) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/unstructured/)</sub>

<a name="sumy"></a>
### #&#8288;24 [sumy](https://github.com/miso-belica/sumy) <sub>score [81](../README.md#-how-we-rank "Score 81/100. Adoption: known (49) · Freshness: active (100) · Maintenance: healthy (97) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.7k · Apache-2.0 · Dec 2026</sub>

**Extractive text summarizer for web pages and plain text, as library and CLI.**

Sumy is a Python library and command line tool that summarizes HTML pages (by URL) or plain text by selecting key sentences with classic extractive algorithms such as LexRank, Luhn, LSA and Edmundson. It also includes a small evaluation framework for scoring summaries against a reference. It uses no neural or LLM models.

- **+** Installs with pip or uv; usable as a library or via sumy and sumy_eval commands
- **+** Several extractive algorithms (LexRank, Luhn, LSA, Edmundson) with per-language tokenizers
- **+** Built-in evaluation commands compare summaries against a reference text
- **+** Docker image and a Hugging Face Space allow trying it without installing
- **−** Extractive only: picks existing sentences, cannot rewrite or abstract
- **−** Language coverage depends on tokenizers; unsupported languages need manual additions
- **−** Python API example still carries legacy Python 2 compatibility imports

<sub>no GPU · Docker · [Repo](https://github.com/miso-belica/sumy) · [▶️ Demo ↗](https://huggingface.co/spaces/issam9/sumy_space) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/sumy/)</sub>

<a name="pdf-craft"></a>
### #&#8288;25 [pdf-craft](https://github.com/oomol-lab/pdf-craft) <sub>score [80](../README.md#-how-we-rank "Score 80/100. Adoption: popular (66) · Freshness: active (100) · Maintenance: healthy (93) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 7.0k · MIT · Dec 2026</sub>

**Converts scanned PDFs to Markdown and EPUB.**

PDF Craft is a Python library that uses OCR to extract text, tables, formulas, and images from scanned books and papers. It produces editable Markdown and EPUBs with a table of contents. A separate text LLM can translate PDFs and EPUBs, create bilingual EPUBs, or write translations onto the original PDF pages.

- **+** Saves OCR results in .pcex files for reuse without rerunning OCR.
- **+** Supports remote OCR without local CUDA.
- **+** Streams source-mapped paragraphs through callbacks before conversion finishes.
- **−** Local OCR requires an NVIDIA GPU, CUDA-enabled PyTorch, and model files.
- **−** Remote OCR sends rendered pages to the configured service.
- **−** Writing translations onto PDF pages requires Ghostscript and suitable local fonts.

<sub>GPU optional · Needs Python 3.11–3.13, Poppler, Compatible OCR service URL and credentials for remote OCR, CUDA-enabled PyTorch and model files for local OCR, Separate text LLM for translation, Ghostscript and suitable local fonts for translated PDF output · Models: DeepSeek OCR, DeepSeek OCR 2, Unlimited OCR, MiniCPM-OCR (remote only) · [Repo](https://github.com/oomol-lab/pdf-craft) · [▶️ Demo ↗](https://pdfcraft.ai/pdf-craft/) · [📖 Docs ↗](https://pdfcraft.ai/docs/getting-started/mcp/) · [🌐 Site ↗](https://pdfcraft.ai/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/pdf-craft/)</sub>

<a name="label-studio"></a>
### #&#8288;26 [label-studio](https://github.com/humansignal/label-studio) <sub>score [79](../README.md#-how-we-rank "Score 79/100. Adoption: widely used (90) · Freshness: active (100) · Maintenance: fair (73) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 29k · Apache-2.0 · Dec 2026</sub>

**Multi-user data labeling tool for audio, text, images, video and time series.**

Label Studio is a web-based annotation tool for preparing and correcting ML training data across images, audio, text, HTML, video and time series. Labeling interfaces are defined in a configuration language, with included templates, and results export to various model formats. It can connect to an ML backend for pre-labeling, online learning and active learning, and has a REST API for pipelines.

- **+** Handles images, audio, text, HTML, video and time series in one instance
- **+** Installs via pip, Docker, or a Compose stack with Nginx and PostgreSQL
- **+** ML backend SDK supports pre-labeling, online learning and active learning
- **+** Imports from S3, GCS and files; REST API for pipeline integration
- **−** Default install stores data in SQLite; PostgreSQL needs the Compose setup
- **−** Some features are tied to paid editions; README links a comparison page
- **−** ML integration needs a separately run backend server
- **−** Windows install requires manually downloading a prebuilt lxml wheel

<sub>no GPU · Docker + Compose · Needs PostgreSQL (optional, Compose), Nginx (optional, Compose), MinIO (optional) · Models: Custom ML backends via Label Studio ML SDK · port 8080 · [Repo](https://github.com/humansignal/label-studio) · [📖 Docs ↗](https://labelstud.io/guide/) · [🌐 Site ↗](https://labelstud.io/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/label-studio/)</sub>

<a name="pymupdf"></a>
### #&#8288;27 [pymupdf](https://github.com/pymupdf/pymupdf) <sub>score [79](../README.md#-how-we-rank "Score 79/100. Adoption: popular (77) · Freshness: active (100) · Maintenance: healthy (88) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 11k · AGPL-3.0 · Dec 2026</sub>

**Python library for extracting and editing PDF content.**

PyMuPDF 2.0 converts PDFs into layout-aware Markdown or JSON on CPU, preserving reading order and tying extracted content to its source page. It also renders pages, extracts tables, and edits PDFs through a Python API. The PyMuPDF Office add-on extends extraction to DOCX, XLSX, PPTX, and other Office formats.

- **+** Exports PDF tables as Markdown or Pandas DataFrames.
- **+** Returns text spans with font, color, and bounding boxes.
- **+** Runs document processing in-process and supports air-gapped use after installation.
- **−** Office evaluation without a key is time-limited and restricted to three pages per document.
- **−** On 20 ExtractBench PDFs over 50 pages, both OCR engines scored below 31%.
- **−** Platforms without prebuilt wheels require a C/C++ toolchain.

<sub>no GPU · Needs Python 3.11–3.15, ONNX Runtime for certain layout features, RapidOCR or Tesseract language data for OCR, pymupdf-office for Office documents, C/C++ toolchain for source builds · [Repo](https://github.com/pymupdf/pymupdf) · [📖 Docs ↗](https://pymupdf.readthedocs.io?utm_source=github&utm_medium=referral&utm_campaign=pymupdf_github&utm_content=badges&utm_term=docs) · [🌐 Site ↗](https://pymupdf.io?utm_source=github&utm_medium=referral&utm_campaign=pymupdf_github&utm_content=logo&utm_term=website) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/pymupdf/)</sub>

<a name="dataflow"></a>
### #&#8288;28 [dataflow](https://github.com/opendcai/dataflow) <sub>score [79](../README.md#-how-we-rank "Score 79/100. Adoption: popular (71) · Freshness: active (100) · Maintenance: healthy (93) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 8.7k · Apache-2.0 · Dec 2026</sub>

**Python operator pipelines for generating and cleaning LLM training data.**

DataFlow is a Python framework that turns noisy sources such as PDFs, plain text and low-quality QA pairs into datasets for pre-training, SFT and RL. Work is organized as Pipeline, Operator and Prompt, with 10+ core operators and 100+ pipeline-specific ones for generation, evaluation, filtering and refinement. A visual builder starts with `dataflow webui`, and an agent can assemble new pipelines from existing operators.

- **+** Ready-made pipelines for text, reasoning, Text2SQL, and PDF-to-QA data
- **+** PyTorch-like operator API; custom operators ship via GitHub or PyPI
- **+** Works with API-based LLM serving; the example uses an OpenAI-compatible endpoint
- **+** Visual pipeline builder available through `dataflow webui`
- **−** Output quality depends on the LLM backend you configure
- **−** Suite is split across several repos (WebUI, Skills, RayOrch, MM)
- **−** Some written and video tutorials are hosted on Chinese platforms (Bilibili, Feishu)
- **−** Operator inputs limited to JSON, JSONL and CSV

<sub>Docker · Needs LLM API or local LLM serving, Ray (optional, via RayOrch) · Models: OpenAI-compatible chat completions API · [Repo](https://github.com/opendcai/dataflow) · [▶️ Demo ↗](https://colab.research.google.com/drive/1haosl2QS4N4HM7u7HvSsz_MnLabxexXl?usp=sharing) · [📖 Docs ↗](https://OpenDCAI.github.io/DataFlow-Doc/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/dataflow/)</sub>

<a name="firecrawl"></a>
### #&#8288;29 [Firecrawl](https://github.com/firecrawl/firecrawl) <sub>score [78](../README.md#-how-we-rank "Score 78/100. Adoption: widely used (100) · Freshness: active (99) · Maintenance: patchy (38) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 224k · AGPL-3.0 · Dec 2026</sub>

**Web search, scrape, crawl and map API that returns clean Markdown for agents.**

Firecrawl turns web pages into Markdown or structured data through a v2 API with scrape, crawl, map, batch scrape, search, interact and agent endpoints. This repo holds the self-hosted server (apps/api), a single-binary Rust tool called Firecrawl Local that serves the same API on port 3002, and SDKs for Python, Node.js, Go, Java, Rust, Ruby, .NET, PHP and Elixir. Search, Interact, Agent and Alexandria data providers run only on Firecrawl Cloud.

- **+** Firecrawl Local runs scrape, crawl and map from one binary, no database or queue
- **+** SDKs in nine languages, plus a CLI and an MCP server
- **+** Local serve mode exposes the v2 API on localhost:3002 without an API key
- **+** Full server is self-hostable with Docker Compose, Redis, PostgreSQL and a browser service
- **−** Interact, Agent, Monitor and structured JSON extraction are Cloud-only
- **−** AGPL-3.0 license restricts use in closed-source network services
- **−** Full self-hosting needs Redis, PostgreSQL and a browser service alongside the API
- **−** Local mode needs a Rust toolchain and C compiler to install; JS pages need local Chrome

<sub>no GPU · Compose · Needs Redis, PostgreSQL, Chrome or Chromium (Local), Node.js 22+ (Local MCP server), Docker Compose (full server) · port 3002 · [Repo](https://github.com/firecrawl/firecrawl) · [▶️ Demo ↗](https://firecrawl.dev/playground) · [📖 Docs ↗](https://docs.firecrawl.dev) · [🌐 Site ↗](https://firecrawl.dev) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/firecrawl/)</sub>

<a name="babeldoc"></a>
### #&#8288;30 [babeldoc](https://github.com/funstory-ai/babeldoc) <sub>score [78](../README.md#-how-we-rank "Score 78/100. Adoption: popular (74) · Freshness: active (100) · Maintenance: fair (76) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 10k · AGPL-3.0 · Dec 2026</sub>

**PDF paper translator that keeps layout and outputs bilingual PDFs.**

BabelDOC translates scientific PDFs through an OpenAI-compatible LLM endpoint and rebuilds the layout, producing monolingual and bilingual PDFs. It ships a CLI and a Python API and is mainly meant to be embedded in other programs. It supports glossary CSVs with automatic term extraction, page selection, split translation for large files, and an OCR workaround for scanned documents.

- **+** Outputs monolingual and bilingual PDFs, side by side or on alternating pages
- **+** Glossary CSV support plus automatic term extraction for consistent terminology
- **+** Works with any OpenAI-compatible endpoint, including local servers such as Ollama
- **+** Offline asset package for air-gapped installs; TOML config file
- **−** Only OpenAI-compatible LLMs supported; not optimized for Bing or Google engines
- **−** Mainly tested on English-to-Chinese; other language pairs untested
- **−** README says the CLI is for debugging and gets no end-user support
- **−** No built-in web UI; self-hosted WebUI is in PDFMathTranslate-next

<sub>Needs OpenAI-compatible LLM API, uv, Python 3.12 · Models: OpenAI-compatible APIs, gpt-4o-mini (default), glm-4-flash, deepseek-chat, Ollama · [Repo](https://github.com/funstory-ai/babeldoc) · [▶️ Demo ↗](https://app.immersivetranslate.com/babel-doc/) · [📖 Docs ↗](https://funstory-ai.github.io/BabelDOC/supported_languages/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/babeldoc/)</sub>

<a name="rapidocr"></a>
### #&#8288;31 [rapidocr](https://github.com/rapidai/rapidocr) <sub>score [78](../README.md#-how-we-rank "Score 78/100. Adoption: popular (72) · Freshness: active (100) · Maintenance: healthy (89) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 8.9k · Apache-2.0 · Dec 2026</sub>

**Offline OCR for extracting text from images.**

RapidOCR runs PaddleOCR models converted to ONNX to extract text from images offline, with Chinese and English recognition by default. The Python API accepts image URLs and can save a visualization of the recognized text. It supports Python 3.8 or later on Linux, Windows, and macOS.

- **+** ONNX Runtime supports CPU inference.
- **+** Supports TensorRT, OpenVINO, PyTorch, Paddle, and MNN inference backends.
- **+** The Python API can save an annotated image of OCR results.
- **−** Full documentation is in Chinese.
- **−** C++, Java, and C# components live in separate repositories.
- **−** Custom fine-tuning uses a separate PaddleOCR workflow.

<sub>GPU optional · Docker + Compose · Needs Python >=3.8, ONNX Runtime (quickstart backend) · Models: PaddleOCR-derived ONNX models, PyTorch-format OCR models · [Repo](https://github.com/rapidai/rapidocr) · [▶️ Demo ↗](https://huggingface.co/spaces/RapidAI/RapidOCRv3) · [📖 Docs ↗](https://rapidai.github.io/RapidOCRDocs/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/rapidocr/)</sub>

<a name="unstract"></a>
### #&#8288;32 [unstract](https://github.com/zipstack/unstract) <sub>score [77](../README.md#-how-we-rank "Score 77/100. Adoption: popular (68) · Freshness: active (100) · Maintenance: healthy (83) · Agent-ready: none (15) (each out of 100, weighted). Click for how we rank.") · ⭐ 7.5k · AGPL-3.0 · Dec 2026</sub>

**Extracts structured JSON from PDFs and scans using LLM prompts.**

Unstract extracts structured JSON from documents such as PDFs, images and scans. Extraction schemas are defined as natural-language prompts in Prompt Studio, then deployed as a REST API or an ETL pipeline that loads results into a warehouse. It also offers an MCP server and an n8n node, and works with OpenAI, Anthropic, Bedrock, Ollama and other LLM providers.

- **+** Prompt Studio defines extraction schemas in natural language instead of per-vendor templates
- **+** Deploys as a REST API or ETL pipeline from S3, GCS, Drive, SFTP to Snowflake, BigQuery, Postgres
- **+** Supports many LLMs, including local Ollama, and vector DBs such as Qdrant, Weaviate, Milvus
- **+** Ships an MCP server and an n8n custom node for agent and workflow integration
- **−** Heavy stack: Django, Celery, FastAPI, Redis, RabbitMQ and PostgreSQL; 8 GB RAM minimum
- **−** LLMChallenge, SinglePass extraction, human review and SSO/RBAC are cloud or enterprise only
- **−** README lists Linux or macOS only; no Windows setup is documented
- **−** Default login unstract/unstract must be changed; losing ENCRYPTION_KEY locks adapter credentials

<sub>RAM ≥ 8 GB · no GPU · Docker + Compose · Needs Docker, Docker Compose, PostgreSQL, Redis, RabbitMQ, LLM provider, Vector database, Text extractor (LLMWhisperer, Unstructured.io or LlamaIndex Parse) · Models: OpenAI, Azure OpenAI, OpenAI Compatible, Anthropic Claude, AWS Bedrock · [Repo](https://github.com/zipstack/unstract) · [📖 Docs ↗](https://docs.unstract.com) · [🌐 Site ↗](https://unstract.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/unstract/)</sub>

<a name="openmed"></a>
### #&#8288;33 [openmed](https://github.com/maziyarpanahi/openmed) <sub>score [77](../README.md#-how-we-rank "Score 77/100. Adoption: popular (63) · Freshness: active (100) · Maintenance: healthy (84) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 6.3k · Apache-2.0 · Dec 2026</sub>

**Clinical NER and PII de-identification SDK that runs locally on CPU, GPU, Apple, mobile.**

OpenMed is a Python SDK with a registry of clinical NER and PII models. It extracts diseases, drugs, anatomy and genes from medical text and de-identifies it by mask, replace, hash or date shift. It runs on CPU, CUDA, Apple MLX, Android via ONNX Runtime Mobile and browsers via Transformers.js, and also offers a REST service, an MCP server and agent skills.

- **+** Same extract_pii and deidentify API across PyTorch, MLX, ONNX, Swift, Kotlin and Transformers.js
- **+** Runs offline from a local model directory without contacting the Hugging Face Hub
- **+** PII support for 42 language codes, 35 of them model-backed
- **+** Ships REST endpoints, an MCP server and agent skills
- **−** Only the SDK source is Apache-2.0; model and dataset licenses vary
- **−** SDK use alone does not establish HIPAA compliance; expert review is required
- **−** Clinical brief demo uses synthetic test doubles, not validated models
- **−** Mobile, MLX and browser paths need per-model exported artifacts

<sub>GPU optional · Docker + Compose · Needs Hugging Face Hub (model download), PyTorch, MLX (optional, Apple Silicon), ONNX Runtime (optional) · Models: Hugging Face PyTorch, MLX, ONNX, CoreML, Transformers.js · port 8080 · [Repo](https://github.com/maziyarpanahi/openmed) · [📖 Docs ↗](https://openmed.life/docs) · [🌐 Site ↗](https://openmed.life/docs) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/openmed/)</sub>

<a name="datadesigner"></a>
### #&#8288;34 [datadesigner](https://github.com/nvidia-nemo/datadesigner) <sub>score [77](../README.md#-how-we-rank "Score 77/100. Adoption: known (37) · Freshness: active (100) · Maintenance: healthy (92) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.5k · Apache-2.0 · Dec 2026</sub>

**Python library for generating synthetic datasets.**

NeMo Data Designer generates text, structured records, and images from scratch or from seed datasets. It uses samplers and models to generate related fields, so a sampled product category can guide the review written for it. You can preview records, resume runs, and validate outputs with Python, SQL, or LLM judges.

- **+** Generates columns that depend on values sampled or generated in other columns.
- **+** Uses image, audio, and video as generation context.
- **+** Captures tool interaction traces from local or remote MCP servers.
- **−** The default model providers require API keys.
- **−** NVIDIA Build is limited to evaluation and testing.
- **−** Reading GitHub or local Git repositories as seed data requires a separate plugin.

<sub>Needs Python 3.11–3.14 · Models: NVIDIA Build API, OpenAI, OpenRouter, Custom model providers · [Repo](https://github.com/nvidia-nemo/datadesigner) · [📖 Docs ↗](https://docs.nvidia.com/nemo/datadesigner/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/datadesigner/)</sub>

<a name="data-juicer"></a>
### #&#8288;35 [data-juicer](https://github.com/datajuicer/data-juicer) <sub>score [76](../README.md#-how-we-rank "Score 76/100. Adoption: popular (67) · Freshness: active (100) · Maintenance: healthy (85) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 7.4k · Apache-2.0 · Dec 2026</sub>

**Operator-based pipelines for cleaning and deduplicating multimodal training data.**

Data-Juicer is a Python library and CLI (dj-process) that runs YAML-defined pipelines of 200+ operators over text, image, audio and video data, covering filtering, mapping, deduplication and analysis. It runs locally or on Ray clusters, and the README cites 70B samples in 2h on 50 Ray nodes and 5TB deduplicated in 2.8h on 1280 cores. It also ships LLM-based operators and a natural-language refinement model, Juicer.

- **+** 200+ operators across text, image, audio, video and multimodal data
- **+** Reproducible YAML recipes, plus a Python API for composing operators
- **+** Ray-based distributed execution with partitioning, checkpoints and OP fusion
- **+** Supports S3 and HDFS I/O, and loads Hugging Face datasets and gz JSONL
- **−** Many operators need extra dependencies or GPUs; the install is split into extras
- **−** Large-scale performance figures come from big clusters (1280 to 6400 cores)
- **−** Frequent releases with many operator behavior fixes; pin versions for reproducibility
- **−** Docs and several tools are spread across separate repos (hub, agents, sandbox)

<sub>GPU optional · Docker · Needs Ray (distributed mode), S3 or HDFS (optional), Hugging Face / ModelScope models (optional) · Models: Hugging Face models, OpenAI-compatible API, LiteLLM, Juicer-35B-A3B · [Repo](https://github.com/datajuicer/data-juicer) · [▶️ Demo ↗](http://8.138.149.181/) · [📖 Docs ↗](https://datajuicer.github.io/data-juicer/en/main/docs_index.html) · [🌐 Site ↗](https://datajuicer.github.io/data-juicer/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/data-juicer/)</sub>

<a name="clipy"></a>
### #&#8288;36 [clipy](https://github.com/clipy-recorder/clipy) <sub>score [76](../README.md#-how-we-rank "Score 76/100. Adoption: popular (61) · Freshness: active (100) · Maintenance: healthy (93) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 5.5k · Apache-2.0 · Dec 2026</sub>

**Screen recorder and CLI that turns recordings and videos into agent-readable Markdown.**

Clipy records your screen, camera and voice, or takes a YouTube link, Loom link or video file, and writes a recording.arec file: a Markdown transcript with key moments, timestamps and one ffmpeg screenshot per moment. It ships a Tauri/Rust desktop app, an npm CLI with a --local mode, and Claude Code and Gemini CLI plugins (/watch, /record). Transcription runs on-device, and moment selection can use Ollama, LM Studio or hosted providers.

- **+** Fully local path: on-device transcription plus Ollama or LM Studio sends nothing off the machine
- **+** Output is AREC, an open plain-text format with a public spec and validator
- **+** Plugins for Claude Code and Gemini CLI, plus a CLI for Codex and Cursor
- **+** Headless URL recording suits CI and servers, keeping the AREC as a build artifact
- **−** Desktop app covers macOS and Windows only; Linux is CLI-only and listed as needing help
- **−** Desktop app must be built from source with Rust, Node.js and pnpm, or downloaded
- **−** Hosted features like share links and mobile apps depend on the Clipy online service
- **−** Agent-driven recording through the desktop app is documented for macOS only

<sub>Needs Node.js 20.19+, ffmpeg, Rust 1.88+ (desktop build), pnpm, Ollama or LM Studio (optional) · Models: Whisper, Parakeet, Apple speech, Ollama, LM Studio · [Repo](https://github.com/clipy-recorder/clipy) · [📖 Docs ↗](https://clipy.online/docs) · [🌐 Site ↗](https://clipy.online) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/clipy/)</sub>

<a name="datatrove"></a>
### #&#8288;37 [datatrove](https://github.com/huggingface/datatrove) <sub>score [76](../README.md#-how-we-rank "Score 76/100. Adoption: known (48) · Freshness: active (100) · Maintenance: healthy (95) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.5k · Apache-2.0 · Dec 2026</sub>

**Python library for filtering and deduplicating large text datasets.**

DataTrove is a Python library for building pipelines that read, extract, filter, deduplicate, tokenize and write text data at LLM-training scale. Pipelines are lists of blocks operating on a Document (text, id, metadata) and run unchanged on a local machine, Slurm, Ray, or the experimental Hugging Face Jobs executor. Task completion markers let you relaunch a failed job and rerun only unfinished tasks.

- **+** Same pipeline runs on local multiprocessing, Slurm, or Ray without code changes
- **+** Resumable jobs: completion markers mean relaunch only reruns failed tasks
- **+** Prebuilt readers, extractors, filters, minhash and sentence dedup; FineWeb reproduction included
- **+** fsspec paths cover local disk, S3 and Hugging Face Hub datasets and buckets
- **−** Each input file goes to one task; large single files are not split
- **−** Changing task count when relaunching breaks input sharding
- **−** Hugging Face Jobs executor is experimental and may be removed
- **−** ExactSubstr dedup depends on Google's separate deduplicate-text-datasets repo

<sub>GPU optional · Needs Slurm (optional), Ray (optional), fsspec, S3 (optional) · [Repo](https://github.com/huggingface/datatrove) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/datatrove/)</sub>

<a name="datachain"></a>
### #&#8288;38 [datachain](https://github.com/datachain-ai/datachain) <sub>score [76](../README.md#-how-we-rank "Score 76/100. Adoption: known (39) · Freshness: active (100) · Maintenance: healthy (94) · Agent-ready: partly (55) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.8k · Apache-2.0 · Dec 2026</sub>

**Python library that indexes cloud files into versioned, typed datasets.**

DataChain indexes files in S3, GCS, Azure or local disk into named, versioned datasets with Pydantic schemas, stored as metadata and file pointers in a local SQLite Dataset DB. Pipelines use map/filter/join/save with checkpoint recovery and delta updates that skip unchanged files. An optional skill lets Claude Code, Cursor, Codex, Copilot and Pi build and query these datasets; distributed compute, MCP and the Knowledge Base need the hosted Studio.

- **+** Checkpoint recovery resumes a failed UDF from the last uncommitted batch
- **+** delta=True reprocesses only new or changed files and drops results for deleted ones
- **+** Pydantic return types become queryable columns; vectors stored in the same rows for similarity search
- **+** Data stays in your storage; only metadata and file pointers are indexed locally in SQLite
- **−** Distributed compute, shared registry, MCP endpoint and Knowledge Base require Studio
- **−** Agent skill targets only Claude Code, Cursor, Codex, Copilot and Pi
- **−** Scale claims (hundreds of millions of records) apply to Studio, not the local SQLite DB
- **−** Python-only API; pipelines are written as UDFs with typed signatures

<sub>GPU optional · Needs SQLite (local Dataset DB), S3, GCS or Azure storage (optional), DataChain Studio (optional, for distributed compute and MCP) · Models: open_clip embeddings (example), LLM-enriched summaries via Studio Knowledge Base · [Repo](https://github.com/datachain-ai/datachain) · [📖 Docs ↗](https://www.datachain.ai/docs) · [🌐 Site ↗](https://studio.datachain.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/datachain/)</sub>

<a name="indra"></a>
### #&#8288;39 [indra](https://github.com/datalab-to/indra) <sub>score [75](../README.md#-how-we-rank "Score 75/100. Adoption: known (32) · Freshness: active (100) · Maintenance: healthy (89) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.2k · Apache-2.0 · Dec 2026</sub>

**CPU-only OCR model that converts PDFs and images to markdown or JSON.**

Indra OCR is a small ONNX Runtime OCR pipeline (about 76 MB of default models, no PyTorch) that converts PDFs and images into markdown, text, or JSON with line boxes, layout blocks and reading order. It covers 80+ languages through four script-specific recognizers, and for digital PDFs it reads the text layer and OCRs only what is missing. It ships a CLI, a Python API and a local web viewer.

- **+** Runs on CPU via ONNX Runtime; about 212 ms median per page on 4 vCPUs
- **+** Scores 66.7 on OmniParseBench vs 58.4 for PP-StructureV3, per the README
- **+** Outputs markdown, text, or JSON with boxes, layout labels and reading order
- **+** Handles rotated, tilted and vertical pages; uses the PDF text layer when it passes checks
- **−** Handwriting scores 25.2% and degraded scans 29.5% on OmniParseBench
- **−** Complex tables with merged cells or no ruling lines often misplace cells
- **−** Math is plain text unless --math is set; it is slower and lowers table score
- **−** Weights use modified OpenRAIL-M; commercial use above $20M funding or revenue needs a license

<sub>no GPU · Needs onnxruntime, opencv, pypdfium2, Hugging Face (model download) · Models: ONNX, indra-ocr · port 8765 · [Repo](https://github.com/datalab-to/indra) · [▶️ Demo ↗](https://www.datalab.to/playground) · [📖 Docs ↗](https://documentation.datalab.to) · [🌐 Site ↗](https://www.datalab.to) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/indra/)</sub>

<a name="webclaw"></a>
### #&#8288;40 [webclaw](https://github.com/0xmassi/webclaw) <sub>score [73](../README.md#-how-we-rank "Score 73/100. Adoption: known (37) · Freshness: active (100) · Maintenance: healthy (93) · Agent-ready: minimal (40) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.5k · AGPL-3.0 · Dec 2026</sub>

**Rust CLI and MCP server that turns web pages into clean markdown or JSON.**

webclaw fetches a URL and returns main-content markdown, LLM-optimized text, JSON, tables, or CSS/XPath selections. It also offers query-based filtering, token-sized chunks for RAG, numbered citations, crawling, caching and WARC archiving. It ships as a CLI, MCP server, Python wrapper and self-hostable server, with a hosted API at webclaw.io.

- **+** Many output modes: markdown, llm text, tables JSON, selectors, query filtering, and RAG chunks
- **+** Prebuilt binaries for macOS, Linux and Windows, plus Homebrew, Cargo and Docker installs
- **+** npx create-webclaw configures MCP for Claude, Cursor, Windsurf, Codex CLI and others
- **+** Crawl output can be archived to WARC files or cached on disk
- **−** JavaScript rendering needs a build with the browser feature and local Chrome
- **−** AGPL-3.0 license restricts use in closed-source network services
- **−** Chunk token counts are estimates, with 4.5% of chunks over the size in cl100k
- **−** --warc refuses --cache, --cloud and browser render modes such as --render always

<sub>no GPU · Docker + Compose · Needs Chrome (optional, for JavaScript rendering) · [Repo](https://github.com/0xmassi/webclaw) · [📖 Docs ↗](https://webclaw.io/docs) · [🌐 Site ↗](https://webclaw.io) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/webclaw/)</sub>

<a name="deeppapernote"></a>
### #&#8288;41 [deeppapernote](https://github.com/917dhj/deeppapernote) <sub>score [73](../README.md#-how-we-rank "Score 73/100. Adoption: niche (19) · Freshness: active (100) · Maintenance: healthy (100) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.6k · MIT · Dec 2026</sub>

**Agent skill that turns one paper into an illustrated Obsidian note.**

DeepPaperNote is a skill for Claude Code, Codex and other skill-capable agents. Given a title, DOI, arXiv ID, URL or PDF, it reads the full text, crops figures and tables from the PDF, and saves a structured note into an Obsidian vault with links to related papers. It uses 10 paper-type templates and runs an independent review before saving. Three companion skills handle research memory, vault organization and glossary notes.

- **+** Ten paper-type templates, each with its own note structure and reading criteria
- **+** Crops figures and tables from the PDF and places them beside the discussion
- **+** Stops and asks for the paper when only the abstract is available
- **+** Regenerating a note keeps the My Notes section; existing notes are not silently overwritten
- **−** Needs a skill-capable agent such as Claude Code or Codex; not standalone
- **−** Scanned PDFs need Tesseract and pytesseract for OCR
- **−** Browser Connector extension currently supports only Chrome on macOS
- **−** Quality claims rest on the authors' own rubric and 34 test papers

<sub>no GPU · Needs Python 3.10+, PyMuPDF, Claude Code or Codex (skill-capable agent), Obsidian, Zotero (optional), Tesseract and pytesseract (optional), Semantic Scholar API key (optional) · Models: Claude Code, Codex · [Repo](https://github.com/917dhj/deeppapernote) · [🌐 Site ↗](https://917dhj.github.io/DeepPaperNote/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/deeppapernote/)</sub>

<a name="doctr"></a>
### #&#8288;42 [doctr](https://github.com/mindee/doctr) <sub>score [72](../README.md#-how-we-rank "Score 72/100. Adoption: popular (64) · Freshness: active (100) · Maintenance: fair (75) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 6.5k · Apache-2.0 · Dec 2026</sub>

**Two-stage OCR library for PDFs and images, built on PyTorch.**

docTR is a Python library that extracts text from PDFs and images by running a text detection model, then a text recognition model on each detected word. It returns a structured Document (pages, blocks, lines, words) that can be exported as JSON, and also offers a KIE predictor, optional layout detection and a FastAPI template. Detection and recognition architectures are selectable, with pretrained weights.

- **+** Swappable detection (DBNet, LinkNet, FAST) and recognition (CRNN, SAR, MASTER, ViTSTR, PARSeq, VIPTR) models
- **+** Handles rotated pages and returns nested page/block/line/word output exportable to JSON
- **+** Includes KIE predictor, layout detection and a FastAPI template with OCR and KIE routes
- **+** Hosted Hugging Face Space and Streamlit demo for trying it before installing
- **−** Python 3.11 or higher required; PyTorch is the only supported framework
- **−** API template is minimal; README example uses port 8080 while the server runs on 8002
- **−** Docker GPU images need host CUDA 12.2 or newer
- **−** Default pipeline is OCR only; table structure and layout models are listed but sparsely documented in README

<sub>GPU optional · Docker · Needs PyTorch, Streamlit (demo), FastAPI (API template), weasyprint (URL input) · Models: DBNet, LinkNet, FAST, CRNN, SAR · port 8002 · [Repo](https://github.com/mindee/doctr) · [▶️ Demo ↗](https://huggingface.co/spaces/mindee/doctr) · [📖 Docs ↗](https://mindee.github.io/doctr/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/doctr/)</sub>

<a name="contextgem"></a>
### #&#8288;43 [contextgem](https://github.com/shcherbak-ai/contextgem) <sub>score [72](../README.md#-how-we-rank "Score 72/100. Adoption: known (30) · Freshness: active (100) · Maintenance: healthy (100) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.1k · Apache-2.0 · Dec 2026</sub>

**Python library for extracting typed, source-referenced data from documents.**

ContextGem is a Python library that extracts structured data from documents using declarative aspects and concepts instead of hand-written prompts. It generates the prompts, validates output into typed items (text, numbers, dates, booleans, labels, ratings, JSON), and maps each item back to source paragraphs or sentences. LLMs run through LiteLLM, and version 1.0 adds decision models that return probabilities for closed questions.

- **+** Items carry references to source paragraphs or sentences, with optional justifications
- **+** Works with any LLM supported by LiteLLM, including Ollama and LM Studio
- **+** Decision models return per-answer probabilities with configurable thresholds
- **+** Optional Docling extra converts PDF, DOCX, PPTX, XLSX, HTML and many other formats
- **−** Tested with hosted LLMs; smaller local models may not follow extraction instructions
- **−** Decision models need an external provider such as TypeSafe Jev or OpenAI Decisions API
- **−** Some formats need LibreOffice (DOC, PPT, XLS, RTF) when converting through Docling
- **−** 1.0 renamed or removed classes and dropped Python 3.10, so 0.x code needs migration

<sub>GPU optional · Needs LiteLLM, Docling (optional), LibreOffice (some formats) · Models: OpenAI, Anthropic, Google, Azure OpenAI, xAI · [Repo](https://github.com/shcherbak-ai/contextgem) · [📖 Docs ↗](https://contextgem.shcherbak.ai/) · [🌐 Site ↗](https://contextgem.shcherbak.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/contextgem/)</sub>

<a name="deepdoctection"></a>
### #&#8288;44 [deepdoctection](https://github.com/deepdoctection/deepdoctection) <sub>score [71](../README.md#-how-we-rank "Score 71/100. Adoption: known (45) · Freshness: active (100) · Maintenance: healthy (93) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.3k · Apache-2.0 · Dec 2026</sub>

**Python library for PDF layout analysis, table recognition and OCR pipelines.**

deepdoctection is a Python library that builds pipelines for scanned and PDF documents. It combines layout and table detection (Detectron2, Transformers), OCR (Tesseract, DocTr, AWS Textract) and document or token classification with LayoutLM, LiLT and BERT-style models. It also supports fine-tuning and evaluating whole pipelines. Version 1.0 is PyTorch-only.

- **+** Layout analysis, table recognition, OCR and classification in one configurable pipeline
- **+** Several OCR backends: Tesseract, DocTr and AWS Textract
- **+** Reads native PDF text with pdfplumber instead of running OCR
- **+** Includes fine-tuning and pipeline evaluation, plus a Hugging Face Space demo and notebooks
- **−** Detectron2 is not on PyPI and needs a separate install for the full setup
- **−** PyTorch must be installed separately; v1.0 dropped other deep learning backends
- **−** Docker container exposes no endpoint, so there is no built-in HTTP service
- **−** Library only, with no bundled UI; used from Python or notebooks

<sub>GPU optional · Docker + Compose · Needs Python >= 3.10, PyTorch >= 2.6, Detectron2, Tesseract, python-doctr, AWS Textract · Models: Detectron2, Hugging Face Transformers, LayoutLM, LiLT, BERT-style · [Repo](https://github.com/deepdoctection/deepdoctection) · [▶️ Demo ↗](https://huggingface.co/spaces/deepdoctection/deepdoctection) · [📖 Docs ↗](https://deepdoctection.readthedocs.io/en/latest/install/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/deepdoctection/)</sub>

<a name="claude-real-video"></a>
### #&#8288;45 [claude-real-video](https://github.com/huangchihhungleo/claude-real-video) <sub>score [71](../README.md#-how-we-rank "Score 71/100. Adoption: known (36) · Freshness: active (100) · Maintenance: healthy (100) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.5k · MIT · Dec 2026</sub>

**Extracts scene-change keyframes and a timestamped transcript from videos for LLMs.**

claude-real-video (crv) takes a URL or local file, keeps frames at scene changes with sliding-window dedup, transcribes audio with Whisper, and writes frames, frames.json, transcript and MANIFEST.txt that any LLM can read. It runs locally through a CLI, a local web page, a Python API, an agent skill and an MCP server, and indexes past analyses in a local SQLite file for search. The free edition omits on-screen text recognition and shot analysis, which are sold in paid add-ons.

- **+** Scene-change selection with dedup: a 58 s clip gives 26 frames instead of 58 at 1 fps
- **+** Processing is local; the source video is not uploaded anywhere
- **+** Several Whisper backends: openai-whisper, faster-whisper with VAD, and mlx-whisper on Apple Silicon
- **+** Ships as CLI, Python API, agent skill and MCP server with five tools
- **−** On-screen text recognition and shot or emotion analysis are paid add-ons, not in this edition
- **−** Requires a separately installed ffmpeg; no speech-to-text without the whisper extra
- **−** Frames are pasted into an LLM afterwards; vision understanding depends on that model
- **−** Default 640 px frames lose small text unless --frame-width is raised

<sub>GPU optional · Needs ffmpeg, ffprobe, yt-dlp, whisper · Models: openai-whisper, faster-whisper, mlx-whisper, Silero VAD, speaker diarization (45 MB) · [Repo](https://github.com/huangchihhungleo/claude-real-video) · [▶️ Demo ↗](https://youtu.be/QRuh1oByT3M) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/claude-real-video/)</sub>

<a name="paddleocr"></a>
### #&#8288;46 [paddleocr](https://github.com/paddlepaddle/paddleocr) <sub>score [70](../README.md#-how-we-rank "Score 70/100. Adoption: widely used (98) · Freshness: active (100) · Maintenance: patchy (35) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 95k · Apache-2.0 · Dec 2026</sub>

**OCR and document parsing toolkit that outputs Markdown and JSON from PDFs and images.**

PaddleOCR runs text recognition (PP-OCRv6) and document parsing (PaddleOCR-VL 0.9B VLM, PP-StructureV3) on PDFs and images, producing Markdown or JSON for RAG pipelines. It runs on CPU, NVIDIA GPU, Kunlunxin XPU and other accelerators, with ONNX, OpenVINO, TensorRT and Transformers backends. Models are on HuggingFace and ModelScope.

- **+** Three PP-OCRv6 tiers (1.5M, 7.7M, 34.5M params) cover edge to server
- **+** One PP-OCRv6 model handles 50 languages; PaddleOCR-VL covers 111
- **+** Outputs Markdown, JSON and DOCX; PP-StructureV3 returns table cell and text coordinates
- **+** Multiple inference backends: Paddle, Transformers, ONNX Runtime, OpenVINO, TensorRT, plus C++ deployment
- **−** Depends on the PaddlePaddle framework; GPU installs need matching CUDA builds
- **−** Benchmark claims such as 96.3% on OmniDocBench are the authors' own
- **−** Python support listed as 3.8 to 3.12 only
- **−** Several pipelines and models, so choosing between PP-OCR, VL and StructureV3 takes reading

<sub>GPU optional · Needs PaddlePaddle · Models: PP-OCRv6, PaddleOCR-VL-1.6, PP-StructureV3, HPD-Parsing, ONNX · [Repo](https://github.com/paddlepaddle/paddleocr) · [▶️ Demo ↗](https://www.paddleocr.com) · [📖 Docs ↗](https://www.paddleocr.ai/latest/en/version3.x/pipeline_usage/pipeline_overview.html) · [🌐 Site ↗](https://www.paddleocr.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/paddleocr/)</sub>

<a name="scrapegraph-ai"></a>
### #&#8288;47 [scrapegraph-ai](https://github.com/scrapegraphai/scrapegraph-ai) <sub>score [69](../README.md#-how-we-rank "Score 69/100. Adoption: widely used (92) · Freshness: active (100) · Maintenance: weak (27) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 33k · MIT · Oct 2026</sub>

**Python library that builds LLM-driven scraping pipelines from a prompt and a URL.**

ScrapeGraphAI is a Python library that extracts structured data from websites and local files (XML, HTML, JSON, Markdown) given a natural-language prompt. It provides graph pipelines such as SmartScraperGraph, SearchGraph and ScriptCreatorGraph, with multi-page variants that call the LLM in parallel. It works with OpenAI, Groq, Azure, Gemini, MiniMax or local models through Ollama, and uses Playwright to fetch pages.

- **+** Prompt plus URL returns a JSON dict; no per-site selectors to write
- **+** Runs against local Ollama models or hosted APIs by changing the llm config
- **+** Several pipelines: single page, multi-page, search results, Python script generation
- **+** Multi-page graph variants run LLM calls in parallel
- **−** Proxies, anti-bot handling and scaling are left to the user in the open-source version
- **−** Needs a separate `playwright install` step to fetch page content
- **−** Anonymous telemetry is on by default; opt out via SCRAPEGRAPHAI_TELEMETRY_ENABLED=false
- **−** README steers users to the paid managed API for crawl and monitor features

<sub>GPU optional · Docker + Compose · Needs Playwright, Ollama (for local models), LLM provider API key (for hosted models) · Models: Ollama, OpenAI, Groq, Azure, Gemini · [Repo](https://github.com/scrapegraphai/scrapegraph-ai) · [📖 Docs ↗](https://docs.scrapegraphai.com/introduction) · [🌐 Site ↗](https://scrapegraphai.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/scrapegraph-ai/)</sub>

<a name="anydoc"></a>
### #&#8288;48 [anydoc](https://github.com/firecrawl/anydoc) <sub>score [68](../README.md#-how-we-rank "Score 68/100. Adoption: widely used (88) · Freshness: active (100) · Maintenance: patchy (39) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 24k · MIT · Nov 2026</sub>

**Rust library converting Office, EPUB, CSV and PDF files to Markdown.**

anydoc parses Word, PowerPoint, Excel, OpenDocument, RTF, EPUB, CSV and text-based PDF files into a shared document model and renders GitHub-Flavored Markdown. It ships as a Rust crate with Node.js, Python and WebAssembly bindings, a CLI, and an Agent Skill. Scanned PDFs need an opt-in call to the hosted Firecrawl Parse API.

- **+** Covers 14 formats through one Markdown serializer, so tables and footnotes render consistently
- **+** Pure Rust with no ML models; README reports 4.4 ms median conversion per document
- **+** Detects format from file content, so mislabeled extensions still convert
- **+** Bindings for Node, Python and browser WASM; the demo page converts files locally
- **−** No local OCR; scanned PDFs fail with NeedsOcr unless sent to hosted Firecrawl Parse
- **−** Hosted OCR uploads the whole document, since Parse has no page selection
- **−** Benchmark corpus is not redistributable, so published scores cannot be reproduced
- **−** CSV needs an explicit format or extension because it has no content signature

<sub>no GPU · Needs Firecrawl Parse API (optional, for OCR) · [Repo](https://github.com/firecrawl/anydoc) · [▶️ Demo ↗](https://firecrawl.github.io/anydoc/) · [🌐 Site ↗](https://firecrawl.dev) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/anydoc/)</sub>

<a name="tesserocr"></a>
### #&#8288;49 [tesserocr](https://github.com/sirfz/tesserocr) <sub>score [67](../README.md#-how-we-rank "Score 67/100. Adoption: known (31) · Freshness: active (100) · Maintenance: healthy (92) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.2k · MIT · Dec 2026</sub>

**Python wrapper around the Tesseract OCR C++ API, Pillow-friendly.**

tesserocr binds directly to Tesseract's C++ API through Cython and exposes it to Python as PyTessBaseAPI plus helpers like image_to_text and file_to_text. It accepts PIL images or file paths, releases the GIL during recognition, and supports free-threaded CPython. Pre-built wheels for Linux, macOS and 64-bit Windows bundle Tesseract and Leptonica.

- **+** Calls the C++ API directly via Cython, avoiding subprocess calls to the tesseract CLI
- **+** Releases the GIL during recognition, so threads run OCR concurrently
- **+** Wheels bundle Tesseract and Leptonica; no separate install needed
- **+** Exposes layout iterators, word confidences, orientation/script detection and symbol choices
- **−** Language .traineddata files must be installed separately and match the Tesseract version
- **−** Each worker needs its own PyTessBaseAPI instance; instances have no internal lock
- **−** Some Tesseract parameters are process-wide and cannot change during parallel OCR
- **−** Source builds need libtesseract, libleptonica and Cython >=3.1.8,<3.4

<sub>no GPU · Docker · Needs Tesseract (libtesseract >=3.04), Leptonica (>=1.71), Cython (build only), Pillow (optional), tessdata language files · Models: Tesseract traineddata, LSTM engine · [Repo](https://github.com/sirfz/tesserocr) · [🌐 Site ↗](https://pypi.python.org/pypi/tesserocr) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/tesserocr/)</sub>

<a name="crw"></a>
### #&#8288;50 [crw](https://github.com/fastcrw/crw) <sub>score [66](../README.md#-how-we-rank "Score 66/100. Adoption: niche (14) · Freshness: active (100) · Maintenance: healthy (97) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.4k · AGPL-3.0 · Dec 2026</sub>

**Rust engine that scrapes, crawls, maps and searches URLs into markdown or JSON.**

fastCRW is a Rust web-data engine exposing scrape, crawl, map, search and extract operations over a REST API, CLI, Python and Node SDKs, and an MCP server. It runs as a small local binary or as a managed cloud API with proxies and JS rendering. The README reports about 14 MB idle RAM and positions it as a Firecrawl alternative, with a migration guide.

- **+** Small Rust binary; README reports about 14 MB idle RAM
- **+** One engine covers scrape, crawl, map, search and extract
- **+** Installer registers MCP server with Claude Code, Cursor, Codex, Gemini CLI and others
- **+** Crawl and map follow robots.txt by default
- **−** Engine and MCP server are AGPL-3.0; embedding needs a separate license
- **−** Capabilities and response shapes differ between cloud and self-hosted
- **−** Search and managed proxies are mainly cloud features after crw setup
- **−** Benchmark claims are the project's own, against Firecrawl and Crawl4AI

<sub>no GPU · Docker + Compose · Compose runs SearXNG · [Repo](https://github.com/fastcrw/crw) · [📖 Docs ↗](https://docs.fastcrw.com) · [🌐 Site ↗](https://fastcrw.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/crw/)</sub>

<a name="pdfmathtranslate"></a>
### #&#8288;51 [pdfmathtranslate](https://github.com/pdfmathtranslate/pdfmathtranslate) <sub>score [65](../README.md#-how-we-rank "Score 65/100. Adoption: widely used (93) · Freshness: recent (71) · Maintenance: fair (53) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 39k · AGPL-3.0 · Dec 2026</sub>

**Translates scientific PDFs while keeping formulas, figures and layout intact.**

pdf2zh translates scientific PDFs and writes a translated-only and a bilingual (dual) PDF, preserving formulas, charts, table of contents and annotations. It runs as a CLI, a Gradio web UI on port 7860, a Python or HTTP API, or an MCP server, and calls a configurable translation service (Google by default). Layout detection uses a DocLayout-YOLO ONNX model, with optional OCR and an --ultrafast mode.

- **+** Outputs both translated-only and side-by-side bilingual PDFs from one command
- **+** Many interfaces: CLI, Gradio GUI, Docker, Python API, HTTP API, MCP stdio/SSE
- **+** Selectable translation backends via -s, with Google as the default
- **+** Optional OCR for scanned pages and --ultrafast mode for native-text PDFs
- **−** Python limited to 3.11 to 3.12
- **−** OCR is experimental and targets white-background scans; handwriting may fail
- **−** Last release is 2025-07-11; v2 work lives in a separate PDFMathTranslate-next repo
- **−** --ultrafast is CLI fast mode only and is weaker on complex tables or formulas

<sub>no GPU · Docker + Compose · Needs DocLayout-YOLO ONNX model (Hugging Face download), Translation service (Google default, others configurable) · Models: ONNX · port 7860 · [Repo](https://github.com/pdfmathtranslate/pdfmathtranslate) · [▶️ Demo ↗](https://pdf2zh.com/) · [📖 Docs ↗](https://github.com/Byaidu/PDFMathTranslate/blob/main/docs/ADVANCED.md) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/pdfmathtranslate/)</sub>

<a name="new-term-radar"></a>
### #&#8288;52 [new-term-radar](https://github.com/zhuyansen/new-term-radar) <sub>score [65](../README.md#-how-we-rank "Score 65/100. Adoption: known (34) · Freshness: active (100) · Maintenance: healthy (83) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.3k · MIT · Dec 2026</sub>

**Daily report of new AI model, tool and repo names, with keyword demand.**

A Python CLI that reads X, Hugging Face trending, GitHub breakout repos, directory sitemaps, new sites and payment-link signals each day to find AI names starting to surge. It then builds a keyword table per name with search volume, Trends shape, page-one difficulty and a prioritize/watch/skip decision. It also ships as Agent Skills and an MCP server.

- **+** Combines many early signals (X, HF, GitHub, sitemaps, new domains), not only Google Trends
- **+** Keyword table adds volume, markets, page-one shape and a decision per term
- **+** Hugging Face, GitHub and sitemap signals are free and need no key; per-run costs are listed
- **+** Checks each lead against DataForSEO Trends 14 days later and reports hit rate
- **−** Most signals and the keyword table need a paid AIsa key; GoAnyAPI adds more
- **−** Example config costs about $15 a month, mostly X reads
- **−** Aimed at SEO and content work, not general AI development
- **−** No Docker or compose files provided

<sub>no GPU · Needs AIsa API key, GoAnyAPI key (optional), GitHub token (optional), TrustMRR key (optional), Google Search Console token (optional) · [Repo](https://github.com/zhuyansen/new-term-radar) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/new-term-radar/)</sub>

<a name="minicpm-ocr"></a>
### #&#8288;53 [minicpm-ocr](https://github.com/openbmb/minicpm-ocr) <sub>score [65](../README.md#-how-we-rank "Score 65/100. Adoption: niche (7) · Freshness: active (100) · Maintenance: healthy (100) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.2k · Apache-2.0 · Dec 2026</sub>

**1.3B OCR model and SDK that parse PDFs and images into Markdown or JSON.**

MiniCPM-OCR 1.0 is a 1.3B model for parsing Chinese and English documents into text, tables, formulas, charts and seals. A pip SDK runs PP-DocLayoutV3 layout detection, sends cropped regions to a model server (vLLM, SGLang, llama.cpp or Ollama) and assembles Markdown or JSON. The repo also includes MiniCPM-OCR Jev, a 2B model that scores OCR output from 0 to 1 to flag regions needing review.

- **+** SDK outputs Markdown or JSON in reading order from PDFs and images
- **+** Runs on vLLM, SGLang, llama.cpp or Ollama; BF16 and GGUF weights published
- **+** Jev model scores OCR regions 0 to 1 and works with other parsers
- **+** Fine-tuning tutorials for LLaMA-Factory and Swift; on-device demos for iOS, Android, HarmonyOS
- **−** Local setup needs two environments: SDK with PaddlePaddle/PaddleX, plus an inference server
- **−** Covers Chinese and English documents only
- **−** SGLang support is an unmerged PR branch; backend revisions are not in stable releases
- **−** Official Docker image needs Linux x86-64, an NVIDIA GPU and a CUDA 12.9 driver

<sub>GPU optional · Needs PaddlePaddle, PaddleX, PP-DocLayoutV3, vLLM, SGLang, llama.cpp, Ollama · Models: MiniCPM-OCR 1.0 (1.3B), MiniCPM-OCR Jev (2B), BF16, GGUF · [Repo](https://github.com/openbmb/minicpm-ocr) · [▶️ Demo ↗](https://platform.modelbest.ai/console/playground/document-parse) · [📖 Docs ↗](https://platform.modelbest.ai/console/docs/api/document-parse) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/minicpm-ocr/)</sub>

<a name="webrouter"></a>
### #&#8288;54 [webrouter](https://github.com/nimbleway/webrouter) <sub>score [65](../README.md#-how-we-rank "Score 65/100. Adoption: niche (0) · Freshness: active (100) · Maintenance: healthy (89) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 244 · Apache-2.0 · Dec 2026</sub>

**Python router for agent web search and page extraction.**

WebRouter gives agents one typed Python interface for web search, page extraction, research and browser access across about 30 providers, including Tavily, Exa, Brave and Firecrawl. It falls back when providers fail or return empty results and exposes the same methods through a self-hosted MCP server.

- **+** Search and page extraction work without API keys.
- **+** Extracts pages as Markdown, HTML or plain text.
- **+** Caps spending and runtime per call or session.
- **+** Typed results retain raw provider payloads.
- **−** Answers, research and hosted browser agents require provider credentials.
- **−** Live data sources are tied to one vendor and have no fallback.
- **−** The developer preview API may change before 1.0.

<sub>Docker + Compose · Needs Python 3.11+, Chromium for local browser sessions · [Repo](https://github.com/nimbleway/webrouter) · [📖 Docs ↗](https://docs.webrouter.net) · [🌐 Site ↗](https://webrouter.net) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/webrouter/)</sub>

<a name="grobid"></a>
### #&#8288;55 [grobid](https://github.com/grobidorg/grobid) <sub>score [64](../README.md#-how-we-rank "Score 64/100. Adoption: popular (60) · Freshness: active (100) · Maintenance: fair (54) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 5.3k · Apache-2.0 · Dec 2026</sub>

**Extracts structured TEI/XML from scientific PDFs, including metadata and references.**

GROBID parses scientific and technical PDFs into structured XML/TEI using a cascade of sequence-labelling models. CRF models are the default, and DeLFT deep learning models can be enabled via JEP. It extracts headers, references, citation contexts, full-text structure, funders and PDF coordinates, and exposes them through a web service, batch commands and a Java API.

- **+** Reference parsing around .87 F1 on a PubMed Central set with the deep learning model
- **+** Returns PDF bounding-box coordinates for extracted structures
- **+** Reported 10.6 PDF/s full-text on one 16-CPU, 32 GB machine with the Node.js client
- **+** Default CRF models run on commodity CPUs without a GPU
- **−** Deep learning models are off by default and need Python/JEP, ideally a GPU
- **−** Windows is not currently supported
- **−** Aimed at scholarly PDFs, not general document-to-markdown conversion
- **−** Batch command lines are single-threaded; clients are needed for scale

<sub>GPU optional · Docker · Needs OpenJDK 21 (source builds), Python 3.10-3.11 with JEP (deep learning models), DeLFT, pdfalto, biblio-glutton or CrossRef API (optional consolidation) · Models: CRF, RNN, transformers (via DeLFT) · port 8080 · [Repo](https://github.com/grobidorg/grobid) · [▶️ Demo ↗](https://grobidOrg-grobid.hf.space/) · [📖 Docs ↗](https://grobid.readthedocs.io/en/latest/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/grobid/)</sub>

<a name="docetl"></a>
### #&#8288;56 [docetl](https://github.com/ucbepic/docetl) <sub>score [64](../README.md#-how-we-rank "Score 64/100. Adoption: popular (54) · Freshness: active (99) · Maintenance: fair (55) · Agent-ready: none (15) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.4k · MIT · Dec 2026</sub>

**Declarative LLM map-reduce pipelines over documents, with automatic optimization.**

DocETL runs LLM operators (map, reduce, filter, resolve, split, gather, extract) over large collections of structured or unstructured data, with each step written as a natural-language prompt. Pipelines are defined in Python or YAML and produce tables. An optimizer (MOAR) rewrites prompts, swaps models and decomposes operations to trade accuracy against cost. DocWrangler is a visual playground for developing prompts.

- **+** Python API and YAML config both supported, run with `docetl run pipeline.yaml`
- **+** Optimizer rewrites prompts, swaps models and replaces subtasks with code
- **+** Configurable rate limits and per-run cost reporting via pipeline.total_cost
- **+** Backed by peer-reviewed papers (VLDB 2025, UIST 2025) from UC Berkeley
- **−** Examples assume hosted providers such as OpenAI; local model setup is not shown
- **−** Optimization runs add extra LLM calls, which adds cost up front
- **−** Output is tables; no serving layer or long-running agent runtime
- **−** Prompt-authoring help points to Claude Code skill or hosted prompts

<sub>no GPU · Docker + Compose · Needs LLM provider API key (OpenAI or other) · Models: OpenAI, other LLM providers via API key · [Repo](https://github.com/ucbepic/docetl) · [▶️ Demo ↗](https://docetl.org/playground) · [📖 Docs ↗](https://ucbepic.github.io/docetl) · [🌐 Site ↗](https://docetl.org) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/docetl/)</sub>

<a name="ios-ocr-server"></a>
### #&#8288;57 [ios-ocr-server](https://github.com/riddleling/ios-ocr-server) <sub>score [64](../README.md#-how-we-rank "Score 64/100. Adoption: known (30) · Freshness: active (100) · Maintenance: healthy (84) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.1k · MIT · Nov 2026</sub>

**Local OCR server for iPhone.**

OCR Server uses Apple Vision to extract text from images on an iPhone. Devices on the same network can submit images through a browser or an HTTP API on port 8000, which returns text and bounding box coordinates as JSON.

- **+** Processes images on the iPhone without cloud services.
- **+** Returns four corner coordinates for rotated text.
- **+** Lets API clients set recognition language priority.
- **−** Continuous operation calls for Guided Access with the screen kept on.
- **−** Document paragraph detection requires iOS 26 or later.
- **−** Clients must be on the same network as the iPhone.

<sub>port 8000 · [Repo](https://github.com/riddleling/ios-ocr-server) · [🌐 Site ↗](https://apps.apple.com/us/app/ocr-server/id6749533041) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/ios-ocr-server/)</sub>

<a name="jina-reader"></a>
### #&#8288;58 [Jina Reader](https://github.com/jina-ai/reader) <sub>score [63](../README.md#-how-we-rank "Score 63/100. Adoption: popular (79) · Freshness: active (100) · Maintenance: weak (17) · Agent-ready: minimal (40) (each out of 100, weighted). Click for how we rank.") · ⭐ 12k · Apache-2.0 · Dec 2026</sub>

**Converts any URL or search query into LLM-friendly markdown.**

Open-source branch of the service behind r.jina.ai and s.jina.ai: fetches a page with headless Chrome or curl-impersonate, parses PDFs and Office files, and returns markdown, text, HTML, screenshots or JSON controlled by request headers (engine, timeout, token limits). The ghcr.io image bundles Chrome, LibreOffice and CJK fonts, serves HTTP/1.1 on 8081 and h2c on 8080, and runs stateless or with S3-compatible caching.

- **+** Prebuilt image with Chrome, LibreOffice and CJK fonts; stateless by default
- **+** Fine-grained headers: x-respond-timing, x-max-tokens, x-token-budget, x-target-selector
- **+** Optional VLM captions for images without alt text
- **+** Semantic markdown chunking by heading or block level
- **−** Hosted proxy pool, rate limiting and MongoDB storage layer are not in the OSS branch
- **−** Needs non-redistributable assets (MaxMind GeoLite2, Source Han Sans) fetched at build
- **−** Last commit May 2026; the SaaS resync was April 2026
- **−** Default h2c port 8080 needs --http2-prior-knowledge from curl; use 8081 otherwise

<sub>no GPU · Docker + Compose · Needs Headless Chrome and LibreOffice (bundled in image), S3-compatible bucket (optional cache), VLM endpoint for image captions (optional) · port 8081 · [Repo](https://github.com/jina-ai/reader) · [▶️ Demo ↗](https://jina.ai/reader#demo) · [📖 Docs ↗](https://r.jina.ai/docs) · [🌐 Site ↗](https://jina.ai/reader) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/jina-reader/)</sub>

<a name="doccano"></a>
### #&#8288;59 [doccano](https://github.com/doccano/doccano) <sub>score [63](../README.md#-how-we-rank "Score 63/100. Adoption: popular (75) · Freshness: active (86) · Maintenance: patchy (49) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 11k · MIT · Dec 2026</sub>

**Web-based text annotation tool for labeling NLP datasets.**

doccano is a web application for annotating text for classification, sequence labeling (such as named entity recognition) and sequence-to-sequence tasks like summarization. Teams create a project, upload data, and label it collaboratively, with a REST API for automation. It runs from pip with SQLite by default, or with PostgreSQL, Docker or Docker Compose.

- **+** Covers text classification, sequence labeling and seq2seq annotation in one tool
- **+** Installs with pip and uses SQLite by default, so no database setup to start
- **+** Collaborative annotation with multiple users per project and a RESTful API
- **+** Deploy options include pip, Docker, Docker Compose, AWS CloudFormation and Heroku
- **−** Text only; the README lists no image, audio or video annotation
- **−** README mentions no built-in model-assisted pre-labeling
- **−** Compose setup needs RabbitMQ and PostgreSQL; pip setup needs a separate task queue process
- **−** Admin password is passed in plain environment variables or CLI arguments in the examples

<sub>no GPU · Docker + Compose · Needs SQLite (default), PostgreSQL (optional), RabbitMQ (Docker Compose) · port 8000 · [Repo](https://github.com/doccano/doccano) · [📖 Docs ↗](https://doccano.github.io/doccano/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/doccano/)</sub>

<a name="llm-aided-ocr"></a>
### #&#8288;60 [llm_aided_ocr](https://github.com/dicklesworthstone/llm_aided_ocr) <sub>score [63](../README.md#-how-we-rank "Score 63/100. Adoption: known (42) · Freshness: active (100) · Maintenance: fair (57) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.0k · custom license · Nov 2026</sub>

**Command-line OCR for scanned PDFs with LLM correction.**

This Python 3.12+ CLI renders scanned PDFs at 300 DPI by default and extracts text with Tesseract. It corrects OCR errors with OpenAI, Anthropic, or a local GGUF model, then saves the raw text and a corrected Markdown or plain-text file. An offline mode cleans up page numbers, footnotes, and line breaks without an LLM.

- **+** Accepts existing OCR text, skipping PDF rendering and Tesseract.
- **+** Checks number and footnote retention and can export the audit as JSON.
- **+** Processes selected PDF pages and keeps raw OCR output alongside the corrected file.
- **−** PDF input requires a separate Tesseract installation.
- **−** Very large PDFs can take substantial time and compute.
- **−** LLM correction quality depends on the model used.

<sub>GPU optional · Docker + Compose · Needs Python 3.12+, Tesseract, pdf2image, PyTesseract · Models: GGUF via llama-cpp-python, OpenAI, Anthropic · [Repo](https://github.com/dicklesworthstone/llm_aided_ocr) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/llm-aided-ocr/)</sub>

<a name="curator"></a>
### #&#8288;61 [curator](https://github.com/bespokelabsai/curator) <sub>score [63](../README.md#-how-we-rank "Score 63/100. Adoption: niche (23) · Freshness: active (100) · Maintenance: healthy (87) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.8k · Apache-2.0 · Nov 2026</sub>

**Python library for bulk LLM inference and synthetic data generation.**

Curator is a Python library for building synthetic data pipelines. You subclass curator.LLM, define prompt and parse methods, and run it over a list or HuggingFace Dataset with Pydantic structured outputs. It handles parallelism, retries and response caching, and routes to OpenAI-compatible APIs, LiteLLM providers, Ollama or vLLM, with batch mode for several providers. Tinker and Fireworks trainers cover LoRA fine-tuning on the curated data.

- **+** Batch mode via batch=True for OpenAI, Anthropic, Gemini, kluster.ai and Mistral
- **+** One LLM class over OpenAI-compatible APIs, LiteLLM, Ollama and vLLM backends
- **+** Caching and retries on by default; rerunning the same prompt returns from cache
- **+** Pydantic structured outputs and chainable LLM blocks for multi-step generation
- **−** Anonymized telemetry is on by default; opt out with TELEMETRY_ENABLED=False
- **−** Hosted providers need API keys, so most runs send data to third-party APIs
- **−** Fine-tuning goes through external services (Tinker, Fireworks), not local training
- **−** Library only: no UI or server, pipelines are written in Python

<sub>GPU optional · Needs Provider API keys (OpenAI, Anthropic, etc.) or local Ollama/vLLM, LiteLLM, HuggingFace datasets, Tinker or Fireworks AI for fine-tuning (optional) · Models: OpenAI, Anthropic, Gemini, Mistral, kluster.ai · [Repo](https://github.com/bespokelabsai/curator) · [📖 Docs ↗](https://docs.bespokelabs.ai/bespoke-curator/getting-started) · [🌐 Site ↗](https://bespokelabs.ai/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/curator/)</sub>

<a name="kraken"></a>
### #&#8288;62 [kraken](https://github.com/mittagessen/kraken) <sub>score [63](../README.md#-how-we-rank "Score 63/100. Adoption: niche (4) · Freshness: active (100) · Maintenance: healthy (94) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.1k · Apache-2.0 · Dec 2026</sub>

**OCR engine for historical and non-Latin scripts with trainable layout and recognition.**

kraken is a Python command-line OCR system that runs binarization, baseline page segmentation and character recognition. Layout analysis, reading order and recognition are all trainable. It handles right-to-left, BiDi and top-to-bottom scripts and writes ALTO, PageXML, abbyyXML or hOCR. Recognition models are fetched from a public Zenodo repository with `kraken get` and `kraken list`.

- **+** Layout analysis, reading order and recognition are all trainable on your own material
- **+** Supports RTL, BiDi and top-to-bottom scripts plus multi-script recognition
- **+** Outputs ALTO, PageXML, abbyyXML and hOCR with word boxes and character cuts
- **+** Public Zenodo repository of downloadable recognition models
- **−** Officially supports only Linux and macOS; Windows is not listed
- **−** Needs a separate recognition model download before it can OCR anything
- **−** PDF and multi-image TIFF input requires the optional pdf extra
- **−** Python 3.10 to 3.13 only; pipx may pick an unsupported interpreter

<sub>Needs Python 3.10-3.13, pip or pipx · Models: kraken .mlmodel recognition models (Zenodo repository) · [Repo](https://github.com/mittagessen/kraken) · [📖 Docs ↗](https://kraken.re) · [🌐 Site ↗](https://kraken.re) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/kraken/)</sub>

<a name="ai-youtube-shorts-generator"></a>
### #&#8288;63 [ai-youtube-shorts-generator](https://github.com/anil-matcha/ai-youtube-shorts-generator) <sub>score [62](../README.md#-how-we-rank "Score 62/100. Adoption: popular (65) · Freshness: active (100) · Maintenance: patchy (36) · Agent-ready: none (15) (each out of 100, weighted). Click for how we rank.") · ⭐ 6.9k · MIT · Dec 2026</sub>

**CLI that cuts long YouTube videos into ranked vertical shorts.**

Python CLI and library that downloads a YouTube video or local file, transcribes it with Whisper, and has an LLM score highlight candidates for virality. The top N are cropped to 9:16 or another ratio. API mode runs everything through the MuAPI hosted service; local mode uses yt-dlp, faster-whisper, ffmpeg and OpenCV face tracking, with OpenAI or Gemini for ranking.

- **+** Local mode runs download, Whisper, and cropping on your machine; only the LLM call is remote
- **+** Each clip returns a score, hook line, and reason; --output-json dumps full results
- **+** Highlight prompt and virality criteria are editable in shorts_generator/highlights.py
- **+** Chunks videos over 30 minutes and dedupes overlapping candidates by score
- **−** Default API mode depends on a paid MuAPI key for download, transcription, and cropping
- **−** Local mode still needs an OpenAI or Gemini API key for highlight ranking
- **−** README promotes a hosted clipping API as giving better quality than this repo
- **−** No Dockerfile, web UI, or tagged release; CLI and Python library only

<sub>GPU optional · Needs MuAPI (API mode), ffmpeg (local mode), yt-dlp, faster-whisper, OpenCV, OpenAI or Gemini API key (local mode) · Models: OpenAI gpt-4o-mini, Gemini gemini-2.5-flash, faster-whisper tiny to large-v3, MuAPI gpt-5-mini · [Repo](https://github.com/anil-matcha/ai-youtube-shorts-generator) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/ai-youtube-shorts-generator/)</sub>

<a name="latexsnipper"></a>
### #&#8288;64 [latexsnipper](https://github.com/sakuramathcraft/latexsnipper) <sub>score [62](../README.md#-how-we-rank "Score 62/100. Adoption: niche (6) · Freshness: active (100) · Maintenance: healthy (99) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.2k · GPL-3.0 · Dec 2026</sub>

**Local OCR for formulas and text from screenshots, PDFs, and handwriting.**

LaTeXSnipper uses bundled MathCraft v2 OCR to turn screenshots, images, PDF pages, and handwriting into editable formulas and text. It previews edits with MathJax and exports to 20 formats, including LaTeX, MathML, and Typst. Scripts and the Word and PowerPoint add-in can call recognition through its Automation API.

- **+** Installers bundle Python, inference dependencies, and OCR models for offline recognition.
- **+** Bundled MathJax provides a live preview while editing LaTeX.
- **+** Automation API supports batch image recognition from Python or curl.
- **+** Word add-in supports equation numbering and cross-references.
- **−** macOS requires Apple Silicon and macOS 14.0 or later.
- **−** Linux requires glibc 2.35 or later.
- **−** PDF export requires Pandoc and an external LaTeX PDF engine.

<sub>GPU optional · Needs glibc 2.35 or later on Linux, Supported NVIDIA driver for GPU editions, Pandoc for optional document exports, External LaTeX PDF engine for PDF export · Models: MathCraft v2 formula OCR (INT8 on CPU, CUDA FP16 on NVIDIA), Bundled text OCR models, Configurable local or online external models · [Repo](https://github.com/sakuramathcraft/latexsnipper) · [📖 Docs ↗](https://github.com/SakuraMathcraft/LaTeXSnipper/blob/299f9d6a057279625a3f28a492b31cd0ef69c32f/docs/faq.md) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/latexsnipper/)</sub>

<a name="chubbyskills"></a>
### #&#8288;65 [chubbyskills](https://github.com/chubbyguan/chubbyskills) <sub>score [61](../README.md#-how-we-rank "Score 61/100. Adoption: niche (13) · Freshness: active (100) · Maintenance: healthy (92) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.4k · MIT · Oct 2026</sub>

**Agent skills and CLI that save videos, podcasts and articles as searchable Markdown.**

Chubby Skills is a set of 14 Agent Skills plus a Python CLI (`chubby`) that ingests video, podcast, article and local Markdown/TXT/PDF sources into a local Markdown vault. It builds a keyword index, optional semantic search and a 6-tool MCP server, and exports source-cited briefs with line numbers and file SHA-256. The core path uses only the Python standard library; platform scraping and transcription need extra packages.

- **+** Core import, search and brief export use only the Python standard library
- **+** Briefs include verbatim excerpts, line numbers, source links and SHA-256 for fact-checking
- **+** Local transcription via SenseVoice-Small; cloud DashScope and Groq backends are optional
- **+** Output is plain Markdown with frontmatter, usable in Obsidian or any editor
- **−** Platform scraping is fragile; X and Xiaohongshu are marked manual fallback, no anti-bot handling
- **−** Requires Python 3.11+ for subscribe; macOS system Python 3.9 fails there
- **−** PDF import reads the text layer only, with no OCR
- **−** Cloud transcription is not yet validated against real services; docs are mainly in Chinese

<sub>GPU optional · Needs Python 3.11+, yt-dlp, ffmpeg, funasr, beautifulsoup4, pymupdf, DashScope API (optional), Groq API (optional), DeepSeek API (optional), OpenAI API (optional) · Models: SenseVoice-Small, Qwen3-ASR-0.6B, qwen3-asr-flash, whisper-large-v3-turbo, DeepSeek · [Repo](https://github.com/chubbyguan/chubbyskills) · [📖 Docs ↗](https://github.com/chubbyguan/chubbyskills/blob/main/docs/introduction.md) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/chubbyskills/)</sub>

<a name="subtitle-translator"></a>
### #&#8288;66 [subtitle-translator](https://github.com/rockbenben/subtitle-translator) <sub>score [61](../README.md#-how-we-rank "Score 61/100. Adoption: niche (9) · Freshness: active (100) · Maintenance: healthy (93) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.2k · MIT · Dec 2026</sub>

**Browser-based batch subtitle translator for SRT, ASS, VTT and LRC files.**

Parses .srt, .ass, .vtt and .lrc files locally, strips timecodes and headers, and sends only dialogue text to one of 8 machine-translation APIs or 27 LLM providers and gateways. It handles whole seasons in batch, multiple target languages per pass, and bilingual output including two-style ASS. A `yarn cli` command runs the same engine headlessly, and it can be self-hosted with Node.js 24 or newer.

- **+** Timecodes and cue numbers never reach the model, so timing cannot be rewritten
- **+** Free GTX and Edge engines work with no key or setup
- **+** Local models work through any OpenAI-compatible URL, e.g. Ollama at localhost:11434
- **+** CLI shares engine and cache with the web app, and runs resume after interruption
- **−** Complex inline ASS effect tags are simplified during translation
- **−** Context mode with models under 70B parameters may produce misaligned output
- **−** CORS-blocked providers go through a relay, built-in or self-deployed Worker
- **−** Free GTX and Edge engines are rate-limited and rated lower for stability

<sub>no GPU · Docker · Needs Node.js >= 24, Yarn · Models: DeepL, Google Translate, Azure Translate, DeepLX, Qwen-MT · port 3000 · [Repo](https://github.com/rockbenben/subtitle-translator) · [▶️ Demo ↗](https://tools.newzone.top/en/subtitle-translator) · [📖 Docs ↗](https://docs.newzone.top/en/guide/translation/subtitle-translator/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/subtitle-translator/)</sub>

<a name="jionlp"></a>
### #&#8288;67 [jionlp](https://github.com/dongrixinyu/jionlp) <sub>score [60](../README.md#-how-we-rank "Score 60/100. Adoption: popular (50) · Freshness: active (100) · Maintenance: fair (50) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.9k · Apache-2.0 · Dec 2026</sub>

**Python toolkit for Chinese text cleaning, extraction and parsing.**

JioNLP is a pip-installable Python library of Chinese NLP preprocessing functions. It covers regex cleaning and extraction (URLs, phone numbers, ID cards), parsing of time expressions, addresses and license plates, pinyin and traditional/simplified conversion, plus NER, classification and word-segmentation dataset helpers. Most functions are rule- and dictionary-based rather than model-based.

- **+** Wide set of Chinese-specific parsers: time, address, ID card, plate, phone region
- **+** Bundled dictionaries: idioms, xiehouyu, China and world place names, Xinhua
- **+** NER and classification dataset helpers: tag conversion, splitting, entity diffing
- **+** Installs with a single pip command
- **−** Chinese only; no support for other languages
- **−** Documentation lives in a GitHub wiki and the README is mostly a function table
- **−** No tagged releases on GitHub
- **−** Back-translation augmentation depends on third-party cloud translation APIs

<sub>Needs Cloud machine-translation APIs (BackTranslation only) · [Repo](https://github.com/dongrixinyu/jionlp) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/jionlp/)</sub>

<a name="oxen"></a>
### #&#8288;68 [oxen](https://github.com/oxen-ai/oxen) <sub>score [60](../README.md#-how-we-rank "Score 60/100. Adoption: niche (8) · Freshness: active (100) · Maintenance: healthy (81) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.2k · Apache-2.0 · Dec 2026</sub>

**Git-style version control for large datasets and model weights.**

Oxen is a Rust version control system with git-like commands (init, add, commit, push) built for repositories with millions of files and terabytes of data. It is used through a CLI, a Python package (oxenai), an HTTP API or the embeddable liboxen crate. Repositories can be hosted on Oxen.ai or on a self-hosted oxen-server.

- **+** Git-like command set, so existing git users need little retraining
- **+** Handles any blob type; indexes csv, parquet and jsonl for querying
- **+** Self-hostable oxen-server with Prometheus metrics and OpenTelemetry tracing
- **+** CLI, Python package, HTTP API and Rust crate share one core
- **−** oxen-server does not run on Windows; Linux, macOS or Docker only
- **−** Video thumbnails need a build with the ffmpeg feature and FFmpeg libraries
- **−** Some visualization features are tied to the hosted Oxen.ai service
- **−** Self-hosted upgrades may require running manual migration steps

<sub>no GPU · Docker + Compose · Needs FFmpeg libraries (optional, thumbnails), cmake (build only) · [Repo](https://github.com/oxen-ai/oxen) · [📖 Docs ↗](https://docs.oxen.ai) · [🌐 Site ↗](https://oxen.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/oxen/)</sub>

<a name="quant-mind"></a>
### #&#8288;69 [quant-mind](https://github.com/llmquant/quant-mind) <sub>score [58](../README.md#-how-we-rank "Score 58/100. Adoption: known (46) · Freshness: active (85) · Maintenance: patchy (33) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.3k · MIT · Aug 2026</sub>

**Python library turning financial papers and news into typed, cited knowledge records.**

QuantMind refines financial sources such as arXiv papers and PR Newswire news into typed records that carry their own text, an as_of timestamp and a source reference. It ships PaperFlow, collect_news and batch_run, plus rag/, library/ and mind/ modules for retrieval over the output. The repo also includes AGENTS.md and CLAUDE.md contracts, skills, hooks and a verify script so a coding agent can build new pipelines inside the checkout.

- **+** Every artifact stores text, as_of timestamp and citation, so it persists and time-queries standalone
- **+** Deterministic preprocess with no model in the loop gives replayable provenance
- **+** batch_run fans any flow across inputs with concurrency, error skipping and progress callbacks
- **+** scripts/verify.sh runs lint, types, import boundaries and tests; CI runs the same script
- **−** Only arXiv paper and PR Newswire news flows ship today; SEC filings flow is roadmap
- **−** Evaluation benchmarks are still in design; no results are published
- **−** Needs an external LLM; supported providers are not listed in the README
- **−** Agent-first workflow centers on Claude Code and Codex; no separate docs site

<sub>no GPU · Needs uv, LLM API (model set in config) · Models: gpt-5.6-luna (README example) · [Repo](https://github.com/llmquant/quant-mind) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/quant-mind/)</sub>

<a name="textract"></a>
### #&#8288;70 [textract](https://github.com/deanmalmgren/textract) <sub>score [57](../README.md#-how-we-rank "Score 57/100. Adoption: popular (57) · Freshness: active (100) · Maintenance: patchy (32) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.8k · MIT · Oct 2026</sub>

**Python library and CLI that extracts text from many document formats.**

textract extracts plain text from documents through a single Python interface and command line. The README gives only a one-line description and a link to the full documentation on Read the Docs, so supported formats and system dependencies are not listed there. It does not use models itself; it prepares document text for downstream use.

- **+** Published on PyPI, so installation is a standard pip install
- **+** MIT license
- **+** Full documentation hosted on Read the Docs
- **+** Latest release dated 2026-09-01, with recent commits
- **−** README has no usage example or install instructions
- **−** README badges point to Travis CI, which suggests dated CI config
- **−** Plain text extraction only per README; no layout or table output described

<sub>no GPU · Docker · [Repo](https://github.com/deanmalmgren/textract) · [📖 Docs ↗](http://textract.readthedocs.org) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/textract/)</sub>

<a name="easyocr"></a>
### #&#8288;71 [easyocr](https://github.com/jaidedai/easyocr) <sub>score [56](../README.md#-how-we-rank "Score 56/100. Adoption: widely used (90) · Freshness: recent (70) · Maintenance: weak (28) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 30k · Apache-2.0 · Nov 2026</sub>

**Python OCR library for 80+ languages using CRAFT detection and CRNN recognition.**

EasyOCR is a Python package that detects and reads text in images with a CRAFT detector and a CRNN recognizer (ResNet/VGG, LSTM, CTC), built on PyTorch. It returns bounding boxes, text and confidence per region, accepts file paths, URLs, numpy arrays or bytes, and also has a CLI. Model weights download per language on first use, and it runs on GPU or CPU.

- **+** Supports 80+ languages and major scripts, including Latin, Chinese, Arabic, Devanagari and Cyrillic
- **+** Two-line Python API: Reader(langs) then readtext() returns boxes, text and confidence
- **+** Runs on CPU with gpu=False; also ships a command-line tool and a Dockerfile
- **+** Documents training of custom recognition models and the CRAFT detector
- **−** Handwritten text support is still listed as upcoming
- **−** Not every language combination works in one Reader; only English pairs with all
- **−** Last release 1.7.2 in September 2024, despite later commits
- **−** Optional DBNet detector compiles C++/CUDA ops on first use and needs Ninja

<sub>GPU optional · Docker · Needs PyTorch, torchvision, Ninja (optional, for DBNet) · Models: CRAFT detector, CRNN recognizer, DBNet detector (optional) · [Repo](https://github.com/jaidedai/easyocr) · [▶️ Demo ↗](https://huggingface.co/spaces/tomofi/EasyOCR) · [📖 Docs ↗](https://www.jaided.ai/easyocr/documentation) · [🌐 Site ↗](https://www.jaided.ai/easyocr) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/easyocr/)</sub>

<a name="oxr"></a>
### #&#8288;72 [oxr](https://github.com/somarkai/oxr) <sub>score [56](../README.md#-how-we-rank "Score 56/100. Adoption: popular (57) · Freshness: active (100) · Maintenance: weak (29) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.7k · custom license · Nov 2026</sub>

**1.3B document parsing model that turns PDFs and images into Markdown or JSON.**

OXR is a 1.3B-parameter model from SoMark that parses PDFs and document images into Markdown or JSON with layout coordinates, covering 13 element types such as formulas, tables, chemical structures and code blocks. Layout analysis runs as a separate, replaceable model, while OXR handles recognition and reading order. It serves a SoMark-compatible parsing API and a demo page on port 8000, using vLLM for the model.

- **+** Layout model is swappable while OXR keeps recognition and reading order
- **+** Outputs Markdown or JSON with bounding boxes for 13 element types
- **+** API works with somark-py and somark-js CLIs by changing the base URL
- **+** Local demo at /demo plus a free hosted API for trying it
- **−** Needs Linux and an NVIDIA BF16 GPU; 24GB VRAM minimum, 48GB recommended
- **−** Custom license based on Apache 2.0 with extra terms
- **−** Official vLLM lacks OXR support; an out-of-tree plugin is required
- **−** Benchmark rankings are self-reported; technical report not yet published

<sub>GPU required · Docker · Needs NVIDIA driver (CUDA 13.0 compatible), vLLM 0.25.1, PyTorch 2.11.0, Python 3.12, Docker · Models: OXR-1.0 (BF16, 1.3B), D-FINE layout analysis model · port 8000 · [Repo](https://github.com/somarkai/oxr) · [▶️ Demo ↗](https://free-oxr.somark.ai) · [📖 Docs ↗](https://docs.somark.ai/api-reference) · [🌐 Site ↗](https://somark.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/oxr/)</sub>

<a name="chonkie"></a>
### #&#8288;73 [chonkie](https://github.com/feyninc/chonkie) <sub>score [55](../README.md#-how-we-rank "Score 55/100. Adoption: popular (58) · Freshness: active (92) · Maintenance: weak (28) · Agent-ready: none (15) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.9k · MIT · Aug 2026</sub>

**Python library that chunks text and code for RAG ingestion pipelines.**

Chonkie is a Python library that splits text, code and markdown tables into chunks using token, sentence, recursive, semantic, late, neural and LLM-based strategies. Chunks can be refined with overlap and embeddings, then written to JSON, HuggingFace datasets or vector stores such as Chroma, Qdrant, pgvector, Pinecone and Milvus. It also ships a REST API server (`chonkie serve`) that stores reusable pipelines in SQLite.

- **+** Small base install: 505KB wheel, 49MB installed, per the project's own benchmarks
- **+** Many chunkers: token, sentence, recursive, semantic, late, code, neural, LLM-driven, table
- **+** Ten vector DB handshakes and 16 embedding providers, each as an optional extra
- **+** Pipeline API with async support, plus a self-hosted REST server with Docker compose
- **−** Ingestion only; no retrieval, query or answer generation layer
- **−** Semantic, neural and slumber chunkers need extra installs and embedding or LLM models
- **−** Speed and size comparisons come from the project's own benchmarks
- **−** README advises against the `all` install in production, so extras are picked by hand

<sub>GPU optional · Docker + Compose · Needs Python, SQLite (API server pipelines), Optional: embedding/LLM providers and vector DBs · Models: sentence-transformers, Model2Vec, OpenAI, Azure OpenAI, Cohere · port 8000 · [Repo](https://github.com/feyninc/chonkie) · [📖 Docs ↗](https://docs.chonkie.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/chonkie/)</sub>

<a name="lhotse"></a>
### #&#8288;74 [lhotse](https://github.com/lhotse-speech/lhotse) <sub>score [55](../README.md#-how-we-rank "Score 55/100. Adoption: niche (5) · Freshness: active (100) · Maintenance: fair (65) · Agent-ready: minimal (45) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.2k · Apache-2.0 · Dec 2026</sub>

**Python library for preparing multimodal datasets for PyTorch.**

Lhotse describes audio, video, images, and text in manifests for PyTorch data pipelines. It streams JSONL manifests, applies augmentations during loading, and groups examples by duration to reduce padding. It can read local or remote Lhotse Shar shards and resume supported data loaders from checkpoints.

- **+** Streams JSONL manifests without loading all examples into memory
- **+** Updates annotation timing when audio cuts are transformed
- **+** Partitions samples across distributed ranks and workers to prevent overlap
- **+** Imports and exports Kaldi data
- **−** Some documented APIs and extras may require a source install
- **−** Video loading requires TorchCodec 0.10 or later and compatible FFmpeg
- **−** Indexed gzip JSONL requires both .idx and .gzidx sidecar files
- **−** Multi-worker checkpointing requires torchdata

<sub>Needs PyTorch, Python 3.11+ for the development version, torchaudio (optional audio backend), TorchCodec 0.10+ and compatible FFmpeg (video loading), torchdata (multi-worker checkpointing), indexed_gzip (indexed gzip JSONL) · [Repo](https://github.com/lhotse-speech/lhotse) · [▶️ Demo ↗](https://colab.research.google.com/github/lhotse-speech/lhotse/blob/master/examples/00-basic-workflow.ipynb) · [📖 Docs ↗](https://lhotse.readthedocs.io/en/latest/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/lhotse/)</sub>

<a name="mnbvc"></a>
### #&#8288;75 [mnbvc](https://github.com/esbatmop/mnbvc) <sub>score [53](../README.md#-how-we-rank "Score 53/100. Adoption: popular (54) · Freshness: active (100) · Maintenance: weak (23) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.3k · MIT · Dec 2026</sub>

**Chinese text corpus of 63 TB plus the crawlers and cleaning scripts behind it.**

MNBVC is a community-collected corpus of Chinese internet text (news, books, forums, code, Q&A, papers), with a stated target of 253 TB and 63,441 GB collected so far. The repo is mainly a landing page: it links download routes (Verysync P2P, Baidu Netdisk, cleaned subsets on ModelScope and Hugging Face) and many separate repos for encoding detection, deduplication, PDF parsing and per-source cleaning. The data is only roughly processed (html to txt, csv to json).

- **+** Very large Chinese corpus: 63,441 GB collected, target 253 TB
- **+** Covers many text types: forums, novels, papers, code, Q&A, parallel text
- **+** Companion repos for crawling GitHub, Bitbucket and arXiv, and for PDF parsing
- **+** Cleaned subsets are published on Hugging Face and ModelScope
- **−** Archive data is only roughly processed, with mixed txt, json, jsonl and parquet formats
- **−** No index or classification of archive contents; copyright review was not done
- **−** Full download goes through Verysync P2P or Baidu Netdisk; part1 needs 10 TB+ of disk
- **−** README is a link hub; tools live in many separate repos of varying maintenance

<sub>Needs Verysync (P2P sync), Baidu Netdisk, Hugging Face, ModelScope · [Repo](https://github.com/esbatmop/mnbvc) · [📖 Docs ↗](https://wiki.mnbvc.org) · [🌐 Site ↗](http://mnbvc.253874.net/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/mnbvc/)</sub>

<a name="paper2poster"></a>
### #&#8288;76 [paper2poster](https://github.com/paper2poster/paper2poster) <sub>score [53](../README.md#-how-we-rank "Score 53/100. Adoption: popular (52) · Freshness: active (100) · Maintenance: weak (24) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.1k · MIT · Dec 2026</sub>

**Turns a scientific paper PDF into an editable PowerPoint poster.**

PosterAgent takes a paper.pdf and produces an editable poster.pptx through a parser, a binary-tree layout planner, and a painter-commentor loop that uses VLM feedback to fix overflow and alignment. It runs with API models such as GPT-4o or with local Qwen-2.5 models served by vLLM. The repo also includes the Paper2Poster benchmark and evaluation scripts (PaperQuiz, VLM-as-Judge, statistical metrics).

- **+** Outputs editable .pptx rather than a flat image
- **+** Mixes LLM and VLM backends: GPT-4o, or Qwen-2.5 via vLLM
- **+** Ships evaluation suite: PaperQuiz, VLM-as-Judge, statistical metrics
- **+** Auto-adds conference logos; YAML style config; parallel section generation
- **−** Needs LibreOffice and poppler installed alongside Python requirements
- **−** Local vLLM models require editing the port in get_agent_config()
- **−** CLI scripts only; the README documents no packaged API or web UI
- **−** No tagged releases

<sub>GPU optional · Docker · Needs LibreOffice, poppler, OpenAI API key (for GPT-4o), vLLM (for local models), Google Custom Search API (optional) · Models: GPT-4o, Qwen-2.5-7B-Instruct (vLLM), Qwen VL (vLLM) · [Repo](https://github.com/paper2poster/paper2poster) · [▶️ Demo ↗](https://huggingface.co/spaces/camel-ai/Paper2Poster) · [🌐 Site ↗](https://paper2poster.github.io/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/paper2poster/)</sub>

<a name="ocrs"></a>
### #&#8288;77 [ocrs](https://github.com/robertknight/ocrs) <sub>score [53](../README.md#-how-we-rank "Score 53/100. Adoption: niche (28) · Freshness: active (100) · Maintenance: fair (50) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.9k · Apache-2.0 · Dec 2026</sub>

**Rust library and CLI for extracting text from images.**

Ocrs extracts text from scans, screenshots, and photos. The CLI can write plain text or JSON with layout information and produce annotated PNGs showing detected words and lines. RTen runs the OCR models, which are trained in PyTorch and exported to ONNX.

- **+** Exports recognized text and layout information as JSON.
- **+** Produces annotated PNGs showing detected word and line positions.
- **+** Reads images from the system clipboard when built with the clipboard feature.
- **−** Recognizes only the Latin alphabet.
- **−** The CLI downloads its models on first run.
- **−** The README warns of more recognition errors than commercial OCR engines.

<sub>Needs Rust and Cargo for CLI installation · Models: ONNX OCR models executed by RTen · [Repo](https://github.com/robertknight/ocrs) · [📖 Docs ↗](https://github.com/robertknight/ocrs/tree/23d8997ec1a63855172701a5f6287a59c5494e6f/ocrs/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/ocrs/)</sub>

<a name="video-subtitle-extractor"></a>
### #&#8288;78 [video-subtitle-extractor](https://github.com/yaofanguk/video-subtitle-extractor) <sub>score [52](../README.md#-how-we-rank "Score 52/100. Adoption: popular (73) · Freshness: active (93) · Maintenance: weak (7) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 9.8k · Apache-2.0 · Dec 2026</sub>

**Desktop tool that OCRs hard-coded video subtitles into SRT files.**

Extracts burned-in subtitles from video by sampling key frames, locating text regions, running local PaddlePaddle-based OCR, and removing duplicate lines to write an srt or txt file. It has a GUI (gui.py) and a CLI (backend/main.py), supports batch extraction, and covers 87 languages. Fast, auto and accurate modes trade speed against missed lines and typos; CUDA, DirectML and CPU backends are supported.

- **+** OCR runs locally; no online OCR API keys or services needed
- **+** Supports 87 languages including Chinese, Japanese, Korean, Arabic and Russian
- **+** Batch extraction, plus typoMap.json to replace or strip specific recognized text
- **+** Runs on CPU, NVIDIA CUDA, or DirectML; prebuilt release archives available
- **−** Accurate mode is described as very slow; fast mode may drop some subtitles
- **−** Paths to videos and program must avoid Chinese characters and spaces
- **−** ONNX path for macOS/ROCm is untested and the README says not to file issues
- **−** README is Chinese-first and CUDA setup targets 11.8; RTX 50 series needs DirectML

<sub>GPU optional · Needs PaddlePaddle 3.3.1, VideoSubFinder, CUDA 11.8 and cuDNN 8.6.0 (NVIDIA GPU), ONNX Runtime DirectML (AMD/Intel GPU) · Models: PaddleOCR-based mini and large OCR models · [Repo](https://github.com/yaofanguk/video-subtitle-extractor) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/video-subtitle-extractor/)</sub>

<a name="yomitoku"></a>
### #&#8288;79 [yomitoku](https://github.com/kotaro-kinoshita/yomitoku) <sub>score [52](../README.md#-how-we-rank "Score 52/100. Adoption: niche (22) · Freshness: active (100) · Maintenance: fair (71) · Agent-ready: minimal (40) (each out of 100, weighted). Penalty: no license. Click for how we rank.") · ⭐ 1.7k · no license · Nov 2026</sub>

**OCR and layout analysis for Japanese documents.**

YomiToku reads Japanese and English document images and PDFs through a CLI or Python API. It estimates reading order, reconstructs table cells, and exports JSON, CSV, HTML, Markdown, or searchable PDF. Optional dewarping detects separate pages in a photo and corrects each page's curl, tilt, and perspective.

- **+** Recognizes over 7,000 Japanese characters and handles vertical text and handwriting.
- **+** Extracts fields from forms using a YAML schema, with rule-based and LLM-backed modes.
- **+** Lightweight OCR runs on CPU, and GPU inference fits within 8 GB of VRAM.
- **+** The browser demo runs inference locally with WebAssembly or WebGPU.
- **−** Table Semantic Parser requires forms with ruled cell boundaries.
- **−** The lightweight model can reduce recognition accuracy.
- **−** Recognition accuracy drops on low-resolution images. The recommended short edge is at least 720 px.
- **−** Commercial use requires a separate license.

<sub>GPU optional · Docker · Needs Python 3.10–3.13, PyTorch 2.5+, CUDA 11.8+ for NVIDIA GPU inference · Models: YomiToku document analysis models, parseq-tiny-dynw-v4, ONNX text detection, Qwen/Qwen3-8B-Instruct via vLLM for extraction · [Repo](https://github.com/kotaro-kinoshita/yomitoku) · [▶️ Demo ↗](https://yomitoku-studio.mlism.com) · [📖 Docs ↗](https://kotaro-kinoshita.github.io/yomitoku/) · [🌐 Site ↗](https://www.mlism.com/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/yomitoku/)</sub>

<a name="glm-ocr"></a>
### #&#8288;80 [glm-ocr](https://github.com/zai-org/glm-ocr) <sub>score [51](../README.md#-how-we-rank "Score 51/100. Adoption: popular (69) · Freshness: active (93) · Maintenance: weak (7) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 7.6k · Apache-2.0 · Oct 2026</sub>

**0.9B OCR model and SDK that parses documents into Markdown and JSON.**

GLM-OCR is a 0.9B-parameter document OCR model (CogViT encoder, GLM-0.5B decoder) paired with a Python SDK. The SDK runs layout analysis with PP-DocLayout-V3, then recognizes regions in parallel and returns Markdown and JSON. It can call the Zhipu hosted API or a self-hosted vLLM, SGLang, Ollama or MLX server, and ships a CLI and a Flask service.

- **+** Small 0.9B model; README lists deployment on vLLM, SGLang, Ollama and Apple Silicon via mlx-vlm
- **+** Reports 94.62 on OmniDocBench V1.5, ranked #1 overall by the authors
- **+** CLI, Python API and Flask endpoint (port 5002) with swappable pipeline modules
- **+** Cloud mode needs no GPU; layout model can be placed on CPU or a chosen GPU
- **−** Self-hosted pipeline needs a separate vLLM or SGLang server plus transformers>=5.3.0
- **−** Hosted mode depends on a Zhipu API key from open.bigmodel.cn
- **−** Code is Apache-2.0 but model is MIT, and PP-DocLayoutV3 adds a third license to follow

<sub>GPU optional · Needs vLLM or SGLang or Ollama (self-hosted), PP-DocLayout-V3, Zhipu MaaS API (cloud mode) · Models: zai-org/GLM-OCR (BF16) · port 5002 · [Repo](https://github.com/zai-org/glm-ocr) · [📖 Docs ↗](https://docs.z.ai/guides/vlm/glm-ocr) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/glm-ocr/)</sub>

<a name="jinaclip"></a>
### #&#8288;81 [jinaclip](https://github.com/ahmadhassan-bted/jinaclip) <sub>score [50](../README.md#-how-we-rank "Score 50/100. Adoption: popular (52) · Freshness: active (100) · Maintenance: weak (16) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.1k · MIT · Nov 2026</sub>

**Browser extension that copies webpages as Markdown.**

Jina Reader Local Edition v7 scores page elements by text and link density to extract the main content in the browser without calling r.jina.ai. It copies the result as Markdown, JSON, HTML, or plain text and can stitch full-page screenshots.

- **+** Extracts content from Shadow DOM and dynamic iframes.
- **+** Copies Markdown with one click or the Alt+Shift+J shortcut.
- **+** Runs extraction and conversion entirely in the browser.
- **−** The documented Chrome setup requires a local npm build and unpacked loading.
- **−** Full-page screenshots scroll through the tab and wait for each segment to render.

<sub>Needs Chrome, npm (setup and build) · [Repo](https://github.com/ahmadhassan-bted/jinaclip) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/jinaclip/)</sub>

<a name="pix2text"></a>
### #&#8288;82 [pix2text](https://github.com/breezedeus/pix2text) <sub>score [50](../README.md#-how-we-rank "Score 50/100. Adoption: known (46) · Freshness: active (91) · Maintenance: weak (17) · Agent-ready: minimal (40) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.3k · MIT · Aug 2026</sub>

**OCR that turns PDFs and images into Markdown.**

Pix2Text converts images and entire PDFs, including scanned pages, into Markdown with text, tables, images, and mathematical formulas. Its OCR covers 80+ languages, using CnOCR for English and Simplified Chinese and EasyOCR for the others.

- **+** Includes a Python API, a command-line tool, and an HTTP service.
- **+** Detects and recognizes equations with dedicated mfd-1.5 and mfr-1.5 models.
- **+** Supports vision-language models for table, text, and formula OCR through LiteLLM.
- **−** OCR beyond English and Simplified Chinese requires the multilingual extra.
- **−** The hosted service supports only English and Simplified Chinese.
- **−** The free hosted service caps usage at 10,000 characters per account per day.

<sub>Needs Python 3, CnOCR, EasyOCR (multilingual extra), LiteLLM (VLM extra) · Models: DocLayout-YOLO, pix2text-table-rec, mfd-1.5, mfr-1.5, VlmTableOCR · [Repo](https://github.com/breezedeus/pix2text) · [▶️ Demo ↗](https://huggingface.co/spaces/breezedeus/Pix2Text-Demo) · [📖 Docs ↗](https://pix2text.readthedocs.io) · [🌐 Site ↗](https://www.breezedeus.com/article/pix2text) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/pix2text/)</sub>

<a name="humanize-text"></a>
### #&#8288;83 [humanize-text](https://github.com/lynote-ai/humanize-text) <sub>score [50](../README.md#-how-we-rank "Score 50/100. Adoption: known (45) · Freshness: active (100) · Maintenance: weak (21) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.3k · MIT · Dec 2026</sub>

**Rewrites AI-generated text through LLM passes and a translation chain, with step traces.**

Python CLI that rewrites AI-drafted text in four steps: two high-temperature LLM rewrites (Chinese, then Japanese), then Google Translate to Finnish and Niutrans back to English. Every intermediate step can be printed or dumped as JSON. Advanced and focus tiers add multi-round rewriting and a detection-guided loop. The repo also ships an n8n workflow, a FastAPI app, and a training-data pipeline for SFT and KTO.

- **+** Every step is readable code, and --json returns the full step-by-step trace
- **+** Works with DeepSeek, OpenRouter, Atlas Cloud, OrcaRouter, or any OpenAI-compatible endpoint
- **+** Runs as Python CLI, n8n workflow import, or a Docker REST endpoint
- **+** Includes a documented SFT and KTO data pipeline with demo records and tests
- **−** Needs both an LLM key and a Niutrans key, plus Google Translate access
- **−** Translation hops can change technical terms and citations, per the README
- **−** No detection guarantee; showcase verdicts come from one detector at one time
- **−** Own trained model and weights are not included; they are only in the hosted Lynote.ai

<sub>no GPU · Docker + Compose · Needs LLM API (DeepSeek default), Niutrans API, Google Translate, n8n (optional) · Models: DeepSeek, OpenRouter, Atlas Cloud, OrcaRouter, LiteLLM · [Repo](https://github.com/lynote-ai/humanize-text) · [▶️ Demo ↗](https://lynote.ai/ai-humanizer) · [📖 Docs ↗](https://github.com/lynote-ai/humanize-text/blob/main/docs/installation.md) · [🌐 Site ↗](https://lynote.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/humanize-text/)</sub>

<a name="keybert"></a>
### #&#8288;84 [keybert](https://github.com/maartengr/keybert) <sub>score [49](../README.md#-how-we-rank "Score 49/100. Adoption: popular (53) · Freshness: recent (70) · Maintenance: patchy (40) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.2k · MIT · Nov 2026</sub>

**Python library that extracts keywords and keyphrases using sentence embeddings.**

KeyBERT embeds a document and its candidate n-grams, then ranks phrases by cosine similarity to the document. It supports Sentence-Transformers, Flair, spaCy, Gensim and USE embeddings, with Max Sum and MMR options for diversifying results. A separate KeyLLM class sends text to an LLM such as OpenAI for keyword extraction.

- **+** Uses pretrained embeddings, so no training step; extraction takes a few lines of Python
- **+** Max Sum Distance and MMR options reduce near-duplicate keywords
- **+** Several embedding backends: Sentence-Transformers, Flair, spaCy, Gensim, USE
- **+** Light install without PyTorch is possible via Model2Vec
- **−** Library only: no UI, server or API; you write Python to use it
- **−** Max Sum Distance has super-exponential time cost with large top_n
- **−** KeyLLM example needs the openai package and an API key
- **−** Last release is 2025-02-07, older than the latest commit

<sub>GPU optional · Needs Python 3.10+, scikit-learn, sentence-transformers, openai (for KeyLLM) · Models: Sentence-Transformers, Flair, spaCy, Gensim, Universal Sentence Encoder · [Repo](https://github.com/maartengr/keybert) · [📖 Docs ↗](https://maartengr.github.io/KeyBERT/guides/embeddings.html) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/keybert/)</sub>

<a name="anakin"></a>
### #&#8288;85 [anakin](https://github.com/anakin-inc/anakin) <sub>score [49](../README.md#-how-we-rank "Score 49/100. Adoption: known (49) · Freshness: active (82) · Maintenance: patchy (33) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.7k · AGPL-3.0 · Aug 2026</sub>

**Self-hosted scraping API that returns LLM-ready markdown or JSON.**

AnakinScraper OSS is a Go server exposing sync, async and batch REST endpoints that fetch a URL and return HTML, cleaned HTML and markdown. Each job runs a handler chain: plain HTTP fetch, then a Camoufox anti-detect Firefox service, then an optional external API such as anakin.io. Per-domain configs, failure-pattern detection, Thompson Sampling proxy selection and optional Gemini JSON extraction are included, plus a React dashboard.

- **+** Runs as a single Go binary with in-memory jobs; PostgreSQL is optional
- **+** Handler chain falls back from HTTP to Camoufox browser to external API automatically
- **+** Per-domain configs with failure and required patterns trigger retries on the next handler
- **+** Includes React dashboard, CLI support and an OpenClaw skill wrapper
- **−** AGPL-3.0 license requires open-sourcing modifications offered as a hosted service
- **−** JavaScript-heavy sites need the separate Python Camoufox browser service
- **−** Structured JSON extraction depends on a Google Gemini API key
- **−** Anonymous telemetry is on by default and must be disabled with TELEMETRY=off

<sub>no GPU · Compose · Needs PostgreSQL (optional), Camoufox browser service (optional), Gemini API (optional), anakin.io API (optional), Go 1.25+ · Models: Google Gemini (JSON extraction) · port 8080 · [Repo](https://github.com/anakin-inc/anakin) · [🌐 Site ↗](https://anakin.io) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/anakin/)</sub>

<a name="zingg"></a>
### #&#8288;86 [zingg](https://github.com/zinggai/zingg) <sub>score [49](../README.md#-how-we-rank "Score 49/100. Adoption: niche (11) · Freshness: active (100) · Maintenance: fair (52) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.3k · AGPL-3.0 · Dec 2026</sub>

**Spark-based entity resolution and record matching trained with active learning.**

Zingg matches and deduplicates records that refer to the same entity (customer, patient, supplier, product) across one or many data sources. It learns a blocking model and a similarity classifier from a small set of labels collected in an interactive CLI, and runs on Spark. Connectors cover Snowflake, Cassandra, S3, Azure, Elastic, relational databases and common file formats.

- **+** Active-learning labeler builds models from small training samples
- **+** Learned blocking cuts comparisons to roughly 0.05-1% of possible pairs
- **+** Reads and writes Snowflake, Cassandra, S3, Azure, Elastic, RDBMS, Parquet, Avro, JSON, CSV
- **+** Handles English plus Chinese, Thai, Japanese and Hindi out of the box
- **−** Runs on Spark, so a Spark environment is needed at scale
- **−** AGPL-3.0 license; other licensing requires contacting the vendor
- **−** Labeling happens in a CLI; no web UI is mentioned
- **−** Pretrained models ship only for the Febrl demo dataset

<sub>no GPU · Docker · Needs Apache Spark · [Repo](https://github.com/zinggai/zingg) · [▶️ Demo ↗](https://www.youtube.com/watch?v=zOabyZxN9b0) · [📖 Docs ↗](https://docs.zingg.ai/) · [🌐 Site ↗](https://www.zingg.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/zingg/)</sub>

<a name="agentql"></a>
### #&#8288;87 [agentql](https://github.com/tinyfish-io/agentql) <sub>score [47](../README.md#-how-we-rank "Score 47/100. Adoption: niche (17) · Freshness: active (100) · Maintenance: patchy (40) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.5k · MIT · Dec 2026</sub>

**Natural-language queries to extract data and automate live web pages.**

AgentQL is a query language with Python and JavaScript SDKs that locates elements and extracts structured data on live web pages from natural-language queries. It integrates with Playwright and also offers a REST API, a Chrome debugger extension, a web playground and an MCP server. Queries are meant to work across similar sites and survive UI changes.

- **+** Python and JavaScript SDKs on Playwright, with many example scripts for both
- **+** Same query can run across different sites with similar content
- **+** Output structure follows the shape of the query
- **+** Browser debugger extension and web playground for testing queries
- **−** README does not describe self-hosting the query resolution; REST API suggests a hosted service
- **−** No tagged releases on the repository
- **−** SDK use requires a Playwright-controlled browser
- **−** Self-healing and cross-site claims come with no benchmarks in the README

<sub>Needs Playwright, AgentQL REST API · [Repo](https://github.com/tinyfish-io/agentql) · [▶️ Demo ↗](https://playground.agentql.com/) · [📖 Docs ↗](https://docs.agentql.com) · [🌐 Site ↗](https://agentql.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/agentql/)</sub>

<a name="tesseract-js"></a>
### #&#8288;88 [tesseract.js](https://github.com/naptha/tesseract.js) <sub>score [43](../README.md#-how-we-rank "Score 43/100. Adoption: widely used (93) · Freshness: recent (50) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 39k · Apache-2.0 · May 2026</sub>

**JavaScript OCR library that runs Tesseract in the browser and Node.js.**

Tesseract.js wraps a WebAssembly port of the Tesseract OCR engine and extracts text from images in the browser or on Node.js. It exposes a worker API (createWorker, recognize, terminate) plus schedulers for parallel processing, and supports a long list of languages. It does not read PDFs or change Tesseract's recognition model.

- **+** Runs client-side in browsers via webpack, ESM or CDN script tag, so images can stay local
- **+** Also runs on Node.js (v7 needs v16 or newer) with the same worker API
- **+** Schedulers allow parallel recognition across multiple workers
- **+** Supports almost any language through Tesseract language data, chosen in createWorker
- **−** No PDF support; the README points to Scribe.js for that
- **−** Does not modify the Tesseract model, so accuracy is that of upstream Tesseract
- **−** Since v6, output formats other than text (e.g. hocr) are off by default
- **−** Breaking API changes across v4, v5 and v6 complicate upgrades

<sub>no GPU · Docker · Needs Node.js 16+ (v7, server use), tesseract.js-core (WebAssembly port of Tesseract) · Models: Tesseract traineddata language files · [Repo](https://github.com/naptha/tesseract.js) · [▶️ Demo ↗](http://tesseract.projectnaptha.com/) · [📖 Docs ↗](https://github.com/naptha/tesseract.js/blob/master/docs/api.md) · [🌐 Site ↗](https://tesseract.projectnaptha.com/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/tesseract-js/)</sub>

<a name="ade-cli"></a>
### #&#8288;89 [ade-cli](https://github.com/landing-ai/ade-cli) <sub>score [43](../README.md#-how-we-rank "Score 43/100. Adoption: known (35) · Freshness: active (88) · Maintenance: weak (0) · Agent-ready: partly (55) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.4k · Apache-2.0 · Aug 2026</sub>

**Command-line tool that turns documents into Markdown and structured fields.**

LandingAI’s ADE CLI parses documents with tables, figures, and charts into Markdown and document elements. It extracts fields against a JSON schema and traces each value to a page and bounding box. Results are stored in ~/.ade, so repeating an identical command uses no additional credits.

- **+** Self-contained arm64 and x86_64 binaries for macOS, Linux, and Windows.
- **+** Every command can emit one stable JSON object on stdout.
- **+** Search stored elements locally, crop evidence to PNG, and view results in self-contained HTML.
- **−** Parsing and extraction require authentication with LandingAI’s ADE service.
- **−** Field extraction requires a prior parse job ID and a JSON schema.

<sub>Needs LandingAI ADE API · [Repo](https://github.com/landing-ai/ade-cli) · [▶️ Demo ↗](https://ade.landing.ai) · [📖 Docs ↗](https://docs.landing.ai/cli/quickstart) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/ade-cli/)</sub>

<a name="tavily-python"></a>
### #&#8288;90 [tavily-python](https://github.com/tavily-ai/tavily-python) <sub>score [42](../README.md#-how-we-rank "Score 42/100. Adoption: niche (15) · Freshness: active (100) · Maintenance: weak (27) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.4k · MIT · Oct 2026</sub>

**Python client for the Tavily search, extract, crawl, map and research API.**

Official Python SDK for the hosted Tavily API. It wraps search, content extraction (up to 20 URLs per call), crawl, map, research reports and a feedback endpoint, with sync and async clients. A keyless mode allows search and extract without an API key, rate-limited; the other endpoints need a key.

- **+** Sync TavilyClient and async AsyncTavilyClient cover search, extract, crawl, map and research
- **+** Keyless mode lets you try search and extract without signing up
- **+** Accepts a custom requests.Session or httpx.AsyncClient for routing through an API gateway
- **+** get_search_context returns a context string ready to feed into a RAG prompt
- **−** Only a client: every call goes to the hosted Tavily API, nothing runs locally
- **−** Crawl is invite-only according to the README
- **−** Free tier is limited to 1,000 credits per month; paid beyond that
- **−** Keyless mode is rate-limited and excludes crawl, map and research

<sub>no GPU · Needs Tavily API (hosted), Tavily API key (except keyless search/extract) · [Repo](https://github.com/tavily-ai/tavily-python) · [📖 Docs ↗](https://docs.tavily.com/sdk/python/reference) · [🌐 Site ↗](https://tavily.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/tavily-python/)</sub>

<a name="olmocr"></a>
### #&#8288;91 [olmocr](https://github.com/allenai/olmocr) <sub>score [41](../README.md#-how-we-rank "Score 41/100. Adoption: widely used (86) · Freshness: slowing (44) · Maintenance: weak (6) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 20k · Apache-2.0 · Mar 2026</sub>

**PDF and image to Markdown converter built on a 7B vision-language model.**

olmOCR converts PDFs, PNGs and JPEGs into Markdown using a 7B vision-language model served through vLLM. It handles equations, tables, handwriting and multi-column layouts, and strips headers and footers. It runs on a local NVIDIA GPU, against a remote OpenAI-compatible server, or across many nodes coordinated through an S3 workspace.

- **+** Scores 82.4 on olmOCR-Bench (v0.4.0), near the top of the README table
- **+** Accepts any OpenAI-compatible server via --server, so no local GPU is required
- **+** Multi-node batch mode with an S3 work queue for millions of PDFs
- **+** Ships benchmark suite and trainer code for reproducing or fine-tuning the model
- **−** Local inference needs an NVIDIA GPU with at least 12 GB VRAM and 30 GB disk
- **−** README advises a clean conda environment because dependencies are hard to install
- **−** System setup needs poppler-utils and extra fonts; instructions cover only Ubuntu/Debian
- **−** Docker image with the model is about 30 GB

<sub>GPU required · Docker · Needs vLLM, poppler-utils, NVIDIA GPU (12 GB+ VRAM), AWS S3 (optional, multi-node) · Models: olmOCR-2-7B-1025-FP8, olmOCR-7B-0825-FP8, olmOCR-7B-0725-FP8 · [Repo](https://github.com/allenai/olmocr) · [▶️ Demo ↗](https://olmocr.allenai.org/) · [🌐 Site ↗](https://olmocr.allenai.org) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/olmocr/)</sub>

<a name="any4lerobot"></a>
### #&#8288;92 [any4lerobot](https://github.com/tavish9/any4lerobot) <sub>score [41](../README.md#-how-we-rank "Score 41/100. Adoption: niche (6) · Freshness: active (100) · Maintenance: patchy (30) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.2k · MIT · Dec 2026</sub>

**Dataset converters and version migration scripts for Hugging Face LeRobot.**

Python scripts that convert robotics datasets (Open X-Embodiment, AgiBot-World, RoboMIND, LIBERO, RoboCasa) into LeRobot format, and LeRobot to RLDS. It also migrates LeRobotDataset between versions 1.6, 2.0, 2.1 and 3.0, and includes a generic converter for writing new adapters. The README also carries a curated link list of LeRobot models, datasets, hardware and tutorials.

- **+** Covers five source datasets plus LeRobot to RLDS in the reverse direction
- **+** Version converters span v1.6 to v3.0, including v3.0 back to v2.1
- **+** Generic converter lets new datasets be added with minimal adapter code
- **+** MIT license; each converter has its own README
- **−** Dataset tutorial and MultiLeRobotDataset training items are unchecked, so not yet delivered
- **−** Top-level README has no install or usage steps; they sit in per-tool READMEs
- **−** No tagged releases; scripts are used straight from the repository
- **−** Much of the README is a link list rather than documentation of the tools

<sub>Needs LeRobot · Models: LeRobotDataset v1.6, LeRobotDataset v2.0, LeRobotDataset v2.1, LeRobotDataset v3.0, RLDS · [Repo](https://github.com/tavish9/any4lerobot) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/any4lerobot/)</sub>

<a name="chineseocr-lite"></a>
### #&#8288;93 [chineseocr_lite](https://github.com/daybreak-u/chineseocr_lite) <sub>score [39](../README.md#-how-we-rank "Score 39/100. Adoption: popular (79) · Freshness: recent (52) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 12k · GPL-2.0 · May 2026</sub>

**Chinese OCR for extracting text from images.**

ChineseOCR Lite uses ONNX Runtime on CPU to detect Chinese text in images, classify its orientation, and recognize it. The CLI returns JSON with recognized text, bounding boxes, and confidence scores, and the Tornado web interface listens on port 8089 by default.

- **+** The Python CLI ships with ONNX models for detection, recognition, and orientation.
- **+** The CLI can save an annotated image alongside the JSON results.
- **+** Reference demos cover C++, JVM, Android, and .NET.
- **−** The recommended Python version is 3.6.
- **−** The documented CLI accepts one image per invocation.

<sub>GPU optional · Docker · Needs Python (3.6 recommended), ONNX Runtime, Tornado (web service) · Models: ONNX (DBNet, CRNN Lite LSTM, AngleNet), NCNN (.bin and .param, demos) · port 8089 · [Repo](https://github.com/daybreak-u/chineseocr_lite) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/chineseocr-lite/)</sub>

<a name="llm-scraper"></a>
### #&#8288;94 [llm-scraper](https://github.com/mishushakov/llm-scraper) <sub>score [39](../README.md#-how-we-rank "Score 39/100. Adoption: popular (66) · Freshness: recent (63) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 7.0k · MIT · Jun 2026</sub>

**TypeScript library that extracts structured data from web pages with LLMs.**

LLM Scraper loads a page through Playwright and asks an LLM to fill a Zod or JSON Schema, returning typed objects. It runs on the Vercel AI SDK, so OpenAI, Anthropic, Google, Groq and Ollama models plug in. It can also stream partial objects or generate a reusable Playwright script for a schema.

- **+** Schemas in Zod or JSON Schema give type-safe output in TypeScript
- **+** Six input formats: html, raw_html, markdown, text, image, custom
- **+** Code generation produces a reusable Playwright script, avoiding an LLM call per page
- **+** Works with hosted providers and local models via Ollama
- **−** Library only: no CLI, server or UI
- **−** Needs Playwright and a separately installed AI SDK provider package
- **−** README gives no cost, token-limit or accuracy guidance for large pages
- **−** No tagged release published

<sub>no GPU · Needs Playwright, Zod, Vercel AI SDK provider package, LLM provider API or Ollama · Models: OpenAI GPT, Anthropic Claude, Google Gemini, Groq Llama, Ollama · [Repo](https://github.com/mishushakov/llm-scraper) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/llm-scraper/)</sub>

<a name="manga-ocr"></a>
### #&#8288;95 [manga-ocr](https://github.com/kha-white/manga-ocr) <sub>score [37](../README.md#-how-we-rank "Score 37/100. Adoption: known (40) · Freshness: active (82) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.9k · Apache-2.0 · Jul 2026</sub>

**OCR for Japanese manga and other printed Japanese text.**

Manga OCR extracts Japanese text from images using a custom Transformers Vision Encoder Decoder model. It reads vertical and horizontal text with furigana, including multiline speech bubbles in one pass. The Python API accepts image paths or Pillow images, and the CLI watches the clipboard or a screenshot folder.

- **+** Reads whole multiline speech bubbles without splitting them into lines.
- **+** Recognizes furigana and text printed over artwork.
- **+** Watches the clipboard or a screenshot folder and copies recognized text to the clipboard.
- **−** Can generate plausible Japanese text from images containing no text.
- **−** Recognition errors become more likely as passages get longer.
- **−** Clipboard scanning replaces copied images with recognized text.
- **−** First run downloads about 400 MB of model weights.

<sub>GPU optional · Needs Python 3.9+, PyTorch, wl-copy on Wayland or xclip on X11 for Linux clipboard mode · Models: Custom Transformers Vision Encoder Decoder model for Japanese OCR · [Repo](https://github.com/kha-white/manga-ocr) · [▶️ Demo ↗](https://user-images.githubusercontent.com/22717958/150238361-052b95d1-0152-485f-a441-48a957536239.mp4) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/manga-ocr/)</sub>

<a name="logics-parsing"></a>
### #&#8288;96 [logics-parsing](https://github.com/alibaba/logics-parsing) <sub>score [37](../README.md#-how-we-rank "Score 37/100. Adoption: niche (15) · Freshness: active (100) · Maintenance: weak (7) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.5k · Apache-2.0 · Dec 2026</sub>

**0.8B vision-language model that parses multi-page PDFs into structured Markdown.**

Logics-Parsing-V3 is a 0.8B vision-language model for document parsing. It processes pages in non-overlapping sliding windows and carries a compact structural state forward, so it can rebuild heading hierarchy and merge cross-page tables and text beyond one context window. A vLLM-based script takes images, PDFs or page directories and writes Markdown, an outline, raw labels and JSON.

- **+** Recovers heading hierarchy and merges cross-page tables and text in a single model
- **+** Small 0.8B model; README reports 1.39 s per page on H100, batch size 1
- **+** Handles formulas, chemical notation, code blocks and handwriting, per showcases
- **+** Outputs markdown.md, hierarchy.md, raw DSL and result.json; weights on Hugging Face and ModelScope
- **−** Pinned to vllm==0.22.1 and transformers==5.6.0, which limits environment compatibility
- **−** No Docker image or HTTP server provided; usage is a command-line inference script
- **−** Longest benchmark is 50 pages; behavior on larger documents is not evaluated
- **−** Benchmark comparisons are reported by the authors; no independent results are given

<sub>Needs vllm==0.22.1, transformers==5.6.0, Pillow, PyMuPDF, conda (Python 3.10) · Models: Logics-Parsing-V3 (0.8B VLM), Hugging Face weights, ModelScope weights · [Repo](https://github.com/alibaba/logics-parsing) · [▶️ Demo ↗](https://www.modelscope.cn/studios/Alibaba-DT/Logics-Parsing) · [🌐 Site ↗](https://logics.alibaba-inc.com/parsing/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/logics-parsing/)</sub>

<a name="watercrawl"></a>
### #&#8288;97 [watercrawl](https://github.com/watercrawl/watercrawl) <sub>score [36](../README.md#-how-we-rank "Score 36/100. Adoption: known (33) · Freshness: active (87) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.3k · custom license · Aug 2026</sub>

**Web crawling and search API that extracts page data for LLM pipelines.**

WaterCrawl is a Django, Scrapy and Celery application that crawls websites and runs web searches through a REST API with OpenAPI docs. Crawl depth, speed and content targeting are configurable, and progress streams over Server-Sent Events. It ships client SDKs and plugins for Dify and n8n, so scraped content can feed AI workflows.

- **+** Client SDKs for Python, Node.js, Go and PHP
- **+** Dify plugin and n8n node for wiring into AI workflows
- **+** Real-time crawl and search progress via Server-Sent Events
- **+** Search supports multiple depths plus language and country targeting
- **−** WaterCrawl License is MIT with extra restrictions, not a standard OSI license
- **−** Needs MinIO and other services; non-localhost deploys require editing MinIO URLs
- **−** Rust client and Flowise integration are not released; Langflow PR unmerged
- **−** Output formats and JavaScript rendering support are not described

<sub>no GPU · Docker + Compose · Needs MinIO, Celery, database · port 80 · [Repo](https://github.com/watercrawl/watercrawl) · [📖 Docs ↗](https://docs.watercrawl.dev/intro) · [🌐 Site ↗](https://watercrawl.dev) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/watercrawl/)</sub>

<a name="fastdup"></a>
### #&#8288;98 [fastdup](https://github.com/visual-layer/fastdup) <sub>score [36](../README.md#-how-we-rank "Score 36/100. Adoption: niche (27) · Freshness: recent (61) · Maintenance: patchy (33) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.9k · custom license · Aug 2026</sub>

**Python library that finds duplicates, outliers and mislabels in image datasets.**

fastdup is a pip-installable Python package with a C++ engine that analyzes image and video datasets for duplicates and near-duplicates, outliers, mislabels, broken images and blurry or dark images. It can delete duplicates from disk in one call (default similarity above 0.96, with a dry-run option) and renders static galleries of the findings. It also accepts custom embeddings, such as TIMM or ONNX models like DINOv2.

- **+** README claims 400M images processed on a single CPU machine
- **+** Runs locally; data stays on your own host or cloud
- **+** Accepts custom embeddings from TIMM or ONNX models such as DINOv2
- **+** remove_duplicates has a dry_run preview and an adjustable distance threshold
- **−** License badge says CC BY-NC-ND 4.0, which bars commercial use and derivatives
- **−** Last release was 2024-06-14, while commits continue
- **−** Output is static galleries; hosted Visual Layer Cloud is the upsell for more
- **−** Windows is supported only through WSL2

<sub>GPU optional · Docker · Models: TIMM, ONNX, DINOv2 · [Repo](https://github.com/visual-layer/fastdup) · [📖 Docs ↗](https://visual-layer.readme.io/) · [🌐 Site ↗](https://www.visual-layer.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/fastdup/)</sub>

<a name="docext"></a>
### #&#8288;99 [docext](https://github.com/nanonets/docext) <sub>score [35](../README.md#-how-we-rank "Score 35/100. Adoption: niche (29) · Freshness: recent (70) · Maintenance: weak (16) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.1k · Apache-2.0 · Dec 2026</sub>

**Document toolkit that converts PDFs to Markdown and extracts structured data.**

docext uses vision-language models to convert PDFs and images to Markdown, preserving equations as LaTeX and marking signatures and watermarks. Its REST API extracts fields and tables from multi-page documents with confidence scores. The accompanying leaderboard benchmarks models across seven document processing tasks.

- **+** Converts form checkboxes and radio buttons to Unicode symbols.
- **+** Supports custom fields and table columns in extraction templates.
- **+** Benchmarks confidence calibration alongside OCR and table extraction.
- **−** On-premises deployment supports Linux and macOS only.
- **−** Built-in extraction templates cover invoices and passports only.
- **−** Complex tables are emitted as HTML inside Markdown output.

<sub>Docker · Models: Nanonets-OCR-s (3B) · [Repo](https://github.com/nanonets/docext) · [▶️ Demo ↗](https://colab.research.google.com/drive/1r1asxGeezfWnJvw8jimfFAB2sGjk1HdM?usp=sharing) · [📖 Docs ↗](https://github.com/NanoNets/docext/blob/main/EXT_README.md) · [🌐 Site ↗](https://nanonets.com/document-parsing-and-extraction) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/docext/)</sub>

<a name="openocr"></a>
### #&#8288;100 [openocr](https://github.com/topdu/openocr) <sub>score [34](../README.md#-how-we-rank "Score 34/100. Adoption: niche (18) · Freshness: recent (70) · Maintenance: weak (26) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.5k · Apache-2.0 · Dec 2026</sub>

**OCR toolkit that extracts text, formulas and tables from documents.**

OpenOCR uses SVTRv2 to detect and recognize Chinese and English text. Its 0.1B-parameter OpenDoc pipeline analyzes page layout with PP-DocLayoutV2, then recognizes text, formulas and tables with UniRec, scoring 90.57% on OmniDocBench v1.5.

- **+** Provides server and mobile OCR models with ONNX export.
- **+** Supports fine-tuning text detection and recognition on custom datasets.
- **+** Benchmarks 24 scene text recognition methods trained from scratch on Union14M-L-Filter.
- **−** OpenDoc document parsing supports only Chinese and English.
- **−** Standalone UniRec handles text and formulas only.
- **−** The repository provides no Docker or Compose setup.

<sub>Needs PP-DocLayoutV2 · Models: SVTRv2, OpenDoc-0.1B, UniRec-0.1B · [Repo](https://github.com/topdu/openocr) · [▶️ Demo ↗](https://huggingface.co/spaces/topdu/OpenOCR-Demo) · [📖 Docs ↗](https://github.com/Topdu/OpenOCR/blob/main/QUICKSTART.md) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/openocr/)</sub>

<a name="json2yolo"></a>
### #&#8288;101 [json2yolo](https://github.com/ultralytics/json2yolo) <sub>score [34](../README.md#-how-we-rank "Score 34/100. Adoption: niche (10) · Freshness: recent (70) · Maintenance: weak (23) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.2k · AGPL-3.0 · Dec 2026</sub>

**Scripts that convert COCO and LabelMe JSON annotations to YOLO labels.**

JSON2YOLO is a set of Python scripts that convert COCO detection, segmentation and keypoint annotations, plus LabelMe JSON, into the Ultralytics YOLO dataset layout (images/, labels/, YAML of class names). The README states the standalone scripts are no longer actively updated and points to convert_coco() in the ultralytics package instead.

- **+** Handles COCO boxes, segments and keypoints via --use-segments and --use-keypoints flags
- **+** Also reads LabelMe polygon, rectangle, circle, linestrip and mask annotations
- **+** Runs on Linux, macOS and Windows with Python 3.8+ and a requirements.txt
- **+** Maintained equivalent exists as convert_coco() in the ultralytics package
- **−** Standalone scripts are no longer actively updated, per the README
- **−** --save-dir is deleted and recreated on every run
- **−** Labelbox mask-only objects are skipped with a warning
- **−** AGPL-3.0 license; commercial use needs a separate enterprise license

<sub>no GPU · Needs Python 3.8+, ultralytics (for convert_coco) · Models: COCO JSON, LabelMe JSON, Labelbox JSON, YOLO format · [Repo](https://github.com/ultralytics/json2yolo) · [📖 Docs ↗](https://docs.ultralytics.com/reference/data/converter) · [🌐 Site ↗](https://www.ultralytics.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/json2yolo/)</sub>

<a name="ddddocr"></a>
### #&#8288;102 [ddddocr](https://github.com/sml2h3/ddddocr) <sub>score [32](../README.md#-how-we-rank "Score 32/100. Adoption: widely used (82) · Freshness: quiet (26) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 15k · MIT · Mar 2026</sub>

**Python library for offline CAPTCHA recognition.**

DdddOcr reads single-line CAPTCHAs containing Chinese characters, English letters, digits, and some symbols. It also locates slider gaps and returns object bounding boxes. It runs locally through ONNX Runtime and offers an optional REST API on port 8000.

- **+** Built-in OCR models can return per-character probabilities
- **+** Loads custom ONNX models with a JSON character set
- **+** Accepts JPEG, PNG, BMP, and GIF images
- **−** OCR and object detection require separate instances
- **−** GIF processing uses only the first frame
- **−** Documented Python support tops out at 3.12

<sub>GPU optional · Docker + Compose · Needs ONNX Runtime, CUDA and onnxruntime-gpu for GPU acceleration · Models: ONNX · port 8000 · [Repo](https://github.com/sml2h3/ddddocr) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/ddddocr/)</sub>

<a name="deepke"></a>
### #&#8288;103 [deepke](https://github.com/zjunlp/deepke) <sub>score [32](../README.md#-how-we-rank "Score 32/100. Adoption: popular (55) · Freshness: recent (51) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.5k · MIT · Jul 2026</sub>

**Toolkit for extracting entities, relations and attributes to build knowledge graphs.**

DeepKE is a PyTorch toolkit that trains and runs models for named entity recognition, relation extraction, attribute extraction and event extraction. It covers standard, few-shot, document-level and multimodal settings, with Hydra-configured run.py and predict.py scripts per task. A separate DeepKE-LLM environment adds LLM-based extraction, and an MCP tool service is also provided.

- **+** Covers NER, relation, attribute and event extraction in one framework
- **+** Supports few-shot, document-level and multimodal settings, with Chinese and English data
- **+** Includes several published models (W2NER, LightNER, KnowPrompt, PRGC, PURE, ASP)
- **+** Provides an online demo, docs, Colab notebook and a hosted MCP service
- **−** Pinned to Python 3.8, torch<=1.11 and transformers 4.26.0, which conflicts with newer stacks
- **−** Last release 2023-09-21; pip package is marked not recommended
- **−** Each task needs its own dataset download and config editing before training
- **−** Separate environment needed for DeepKE-LLM; dataset links use a bare IP over HTTP

<sub>Docker · Needs PyTorch, transformers, hydra-core, wandb (optional) · Models: BERT-style encoders, W2NER, LightNER, KnowPrompt, PRGC · [Repo](https://github.com/zjunlp/deepke) · [▶️ Demo ↗](http://deepke.zjukg.cn/) · [📖 Docs ↗](https://zjunlp.github.io/DeepKE/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/deepke/)</sub>

<a name="diffgram"></a>
### #&#8288;104 [diffgram](https://github.com/diffgram/diffgram) <sub>score [32](../README.md#-how-we-rank "Score 32/100. Adoption: niche (26) · Freshness: recent (70) · Maintenance: weak (10) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.9k · custom license · Dec 2026</sub>

**Self-hosted data labeling platform and datastore for AI training data.**

Diffgram is a self-installed platform for storing AI data (schemas, blobs, predictions) and annotating it with human supervision. It supports labeling image, video, 3D, text, audio, geospatial and multi-modal data, plus conversational/LLM data in preview. It adds a data workflow layer and a UI catalog for browsing the datastore, under a custom commercial open source license (DLv2).

- **+** Annotation covers image, video, 3D, text, audio and geospatial in one tool
- **+** Self-installed, so data stays under your control
- **+** README cites 706 tests (E2E, unit) and commercial use since 2018
- **+** Supports pre-labels and ML program integrations for automation
- **−** Custom license (DLv2) rather than a standard OSS license; commercial terms apply
- **−** Last release was 2024-10-14, well behind recent commits
- **−** Document, HTML and DICOM annotation are roadmap only
- **−** Conversational/LLM annotation is still marked preview

<sub>Compose · [Repo](https://github.com/diffgram/diffgram) · [📖 Docs ↗](https://diffgram.readme.io/docs) · [🌐 Site ↗](https://diffgram.com/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/diffgram/)</sub>

<a name="mokuro"></a>
### #&#8288;105 [mokuro](https://github.com/kha-white/mokuro) <sub>score [32](../README.md#-how-we-rank "Score 32/100. Adoption: niche (24) · Freshness: active (82) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.8k · GPL-3.0 · Jul 2026</sub>

**OCR for reading Japanese manga with selectable text.**

Mokuro uses comic-text-detector and manga-ocr to detect and recognize Japanese text on manga pages offline. It saves OCR results and metadata in a .mokuro file per volume, which the web reader loads alongside the original images for reading with a pop-up dictionary like Yomitan.

- **+** Runs text detection and OCR offline with CPU or CUDA.
- **+** Processes multiple volumes in one command and can reuse cached OCR results.
- **+** The web reader catalogs processed series and volumes.
- **−** Each volume must be processed before it can be read with selectable text.
- **−** The reader needs the original manga images alongside the .mokuro file.
- **−** PyTorch compatibility can lag behind new Python releases.

<sub>GPU optional · Needs Python 3.10 or newer, PyTorch · Models: manga-ocr, comic-text-detector · [Repo](https://github.com/kha-white/mokuro) · [▶️ Demo ↗](https://kha-white.github.io/manga-demo) · [📖 Docs ↗](https://lazyguidejp.github.io/jp-lazy-guide/setupMangaOnPC/) · [🌐 Site ↗](https://reader.mokuro.app/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/mokuro/)</sub>

<a name="dolphin"></a>
### #&#8288;106 [dolphin](https://github.com/bytedance/dolphin) <sub>score [31](../README.md#-how-we-rank "Score 31/100. Adoption: popular (72) · Freshness: slowing (33) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 9.1k · custom license · Mar 2026</sub>

**Document parser for PDFs and photographed pages.**

Dolphin-v2 is a 3B-parameter model that turns PDFs and document images into structured JSON and Markdown. It detects 21 element types and predicts reading order, then parses photographed pages as a whole and digital pages element by element in parallel.

- **+** Processes multi-page PDFs and batches input files from a directory.
- **+** Parses cropped tables, formulas, text, and code independently of the full page.
- **−** The v2 model has 3B parameters, up from 0.3B in Dolphin-1.5.
- **−** The element-level CLI requires callers to specify the element type.

<sub>Needs Python, Hugging Face Transformers · Models: Dolphin-v2 (3B) · [Repo](https://github.com/bytedance/dolphin) · [▶️ Demo ↗](http://115.190.42.15:8888/dolphin/) · [📖 Docs ↗](https://github.com/bytedance/Dolphin/blob/master/deployment/vllm/ReadMe.md) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/dolphin/)</sub>

<a name="cleanlab"></a>
### #&#8288;107 [cleanlab](https://github.com/cleanlab/cleanlab) <sub>score [29](../README.md#-how-we-rank "Score 29/100. Adoption: popular (77) · Freshness: quiet (21) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 12k · Apache-2.0 · Jan 2026</sub>

**Python library that finds label errors and outliers in ML datasets.**

cleanlab uses predictions and embeddings from your existing model to detect label errors, outliers, duplicates and other issues in text, image, audio and tabular datasets. It is based on confident learning and also offers CleanLearning, a wrapper that trains a classifier on the cleaned data, plus tools for multi-annotator consensus and active learning.

- **+** Model-agnostic: works with outputs from PyTorch, TensorFlow, JAX, HuggingFace, XGBoost, scikit-learn
- **+** Dedicated support for multi-label, token classification, regression, segmentation and object detection
- **+** Datalab API reports issues in a few lines: find_issues() then report()
- **+** Algorithms are backed by published peer-reviewed papers
- **−** Needs pred_probs or embeddings from a trained model; it does not train a base model for you
- **−** Aimed at supervised ML datasets; not a general document or web data cleaner
- **−** Other ML tasks beyond the listed ones require adapting the methods
- **−** Library only; no hosted UI or web app in the open-source package

<sub>no GPU · Needs Python 3.10+ · Models: PyTorch, TensorFlow, Keras, JAX, HuggingFace · [Repo](https://github.com/cleanlab/cleanlab) · [📖 Docs ↗](https://docs.cleanlab.ai/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/cleanlab/)</sub>

<a name="kubric"></a>
### #&#8288;108 [kubric](https://github.com/google-research/kubric) <sub>score [28](../README.md#-how-we-rank "Score 28/100. Adoption: known (40) · Freshness: recent (53) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.9k · Apache-2.0 · May 2026</sub>

**Synthetic multi-object video generator with segmentation, depth and optical flow labels.**

Kubric generates semi-realistic synthetic videos of multiple objects, using pybullet for physics and Blender 2.93 for rendering. Each scene comes with ground-truth annotations such as instance segmentation masks, depth maps and optical flow. It also hosts dataset challenges from the CVPR'22 paper (MOVi, point tracking, NeRF variants), stored in a public Google Cloud bucket.

- **+** Emits instance masks, depth maps and optical flow alongside rendered video
- **+** Physics simulation via pybullet produces object interactions automatically
- **+** Prebuilt kubruntu Docker image runs the hello-world example in one command
- **+** Ships ten dataset challenges, including MOVi and point tracking, in a public bucket
- **−** Pinned to Blender 2.93, so inspecting .blend files needs that exact version
- **−** Rendering is Blender-based; other backends are only a possible future option
- **−** No tagged releases; usage is by cloning the repository
- **−** Aimed at vision research datasets, not general-purpose image or video generation

<sub>Docker · Needs Blender 2.93, pybullet, Docker · [Repo](https://github.com/google-research/kubric) · [📖 Docs ↗](https://kubric.readthedocs.io) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/kubric/)</sub>

<a name="docling-api"></a>
### #&#8288;109 [docling-api](https://github.com/drmingler/docling-api) <sub>score [28](../README.md#-how-we-rank "Score 28/100. Adoption: niche (16) · Freshness: recent (77) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.5k · MIT · Jul 2026</sub>

**HTTP API for converting documents to Markdown.**

Docling API converts PDF, DOCX, PPTX, HTML, CSV, AsciiDoc, Markdown, and JPG, PNG, TIFF, and BMP files to Markdown. It uses IBM's Docling for multilingual OCR and table and image extraction, with synchronous and asynchronous endpoints for single files and batches.

- **+** OCR supports English, French, German, Spanish, Italian, and Portuguese.
- **+** Asynchronous single-file and batch conversions expose job status endpoints.
- **+** Tables can be extracted as images, with image resolution scaling from 1 to 4.
- **−** The documented setup runs FastAPI, Celery workers, and Redis as separate components.
- **−** Default upload caps are 100 MB per file and 500 MB per batch.

<sub>GPU optional · Docker + Compose · Needs Redis · port 8080 · [Repo](https://github.com/drmingler/docling-api) · [📖 Docs ↗](http://localhost:8080/docs) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/docling-api/)</sub>

<a name="onnxocr"></a>
### #&#8288;110 [onnxocr](https://github.com/jingsongliujing/onnxocr) <sub>score [27](../README.md#-how-we-rank "Score 27/100. Adoption: niche (25) · Freshness: recent (66) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.9k · Apache-2.0 · May 2026</sub>

**Multilingual OCR with table recognition and Markdown export.**

OnnxOCR uses PP-OCRv5 on ONNX Runtime to extract text and bounding boxes from images. Its JSON API listens on port 5005 by default and can export images and PDFs to Markdown. An optional local Qwen3.5-2B model extracts structured JSON fields from OCR text.

- **+** Runs on ARM and x86 with CPU inference.
- **+** One PP-OCRv5 model handles Simplified Chinese, Traditional Chinese, Chinese Pinyin, English, and Japanese.
- **+** RapidTable returns HTML, cell boxes, and row and column coordinates.
- **+** The HTTP API accepts multipart uploads and base64 images in JSON.
- **−** Plate, table, layout, and Markdown features require separate model downloads.
- **−** The browser UI requires a separate service process.
- **−** Custom Qwen extraction workflows require application-defined field templates.

<sub>GPU optional · Docker · Needs Python >=3.8, ONNX Runtime · Models: PP-OCRv5 ONNX, PP-OCRv5 Server ONNX, RapidTable ONNX, RapidLayout ONNX, RapidDoc ONNX · port 5005 · [Repo](https://github.com/jingsongliujing/onnxocr) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/onnxocr/)</sub>

<a name="blenderproc"></a>
### #&#8288;111 [blenderproc](https://github.com/dlr-rm/blenderproc) <sub>score [26](../README.md#-how-we-rank "Score 26/100. Adoption: popular (51) · Freshness: quiet (3) · Maintenance: patchy (33) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.9k · GPL-3.0 · Jan 2026</sub>

**Python pipeline for rendering synthetic training images with Blender.**

BlenderProc is a Python API and CLI that runs scripts inside Blender's Python environment to build or load 3D scenes, sample object, light and camera poses, and render images. It outputs RGB, stereo, depth, normal and segmentation data, written to .hdf5 containers or COCO and BOP annotations. It is aimed at generating labelled synthetic data for computer vision training.

- **+** Loads .obj, .ply, .blend, .fbx, BOP, ShapeNet, Haven and 3D-FRONT scenes
- **+** Writes .hdf5, COCO and BOP annotations directly from the render step
- **+** Physics simulation for object placement and sampling of poses, lights and materials
- **+** Installs with pip; debug subcommand opens the script in the Blender GUI
- **−** Scripts must run via the blenderproc CLI, not the normal Python interpreter
- **−** Breakpoint debugging needs remote debugpy or PyCharm setup inside Blender's Python
- **−** GPL-3.0 license may constrain use in proprietary code
- **−** Last tagged release is 2024-10-22, older than recent commits

<sub>Needs Blender · Models: obj, ply, blend, fbx, BOP · [Repo](https://github.com/dlr-rm/blenderproc) · [📖 Docs ↗](https://dlr-rm.github.io/BlenderProc) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/blenderproc/)</sub>

<a name="extractthinker"></a>
### #&#8288;112 [extractthinker](https://github.com/enoch3712/extractthinker) <sub>score [26](../README.md#-how-we-rank "Score 26/100. Adoption: niche (19) · Freshness: recent (67) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.6k · Apache-2.0 · Sep 2026</sub>

**Python library that extracts Pydantic-typed data from documents using LLMs.**

ExtractThinker is a Python library that loads documents (PDF, images, tables, spreadsheets, text), then classifies, splits and extracts fields into validated Pydantic contracts using a configurable LLM. Loaders include PyPdf, PyMuPDF, Camelot, Tabula and Adobe; local models work through Ollama. Recent additions on main, such as SQLite page retrieval, parallel field extraction and an MCP service, are not in the latest PyPI release.

- **+** Pydantic contracts give typed, validated output with field constraints and post-validation
- **+** Classification and splitting handle mixed document bundles
- **+** Pluggable loaders and LLM providers, including local models via Ollama
- **+** Completion strategies for long inputs and incomplete responses
- **−** 2026 features (MCP service, SQLite retrieval) need install from a checkout, not PyPI
- **−** Scanned documents need OCR or a vision-capable model
- **−** System MIME detection requires libmagic installed on the host
- **−** Schema validity does not ensure accuracy; hosted providers may incur charges

<sub>GPU optional · Docker + Compose · Needs LLM provider API or Ollama, libmagic, pypdf (for PDFs) · Models: Ollama local models, Hosted LLM providers via EXTRACT_THINKER_MODEL · [Repo](https://github.com/enoch3712/extractthinker) · [📖 Docs ↗](https://enoch3712.github.io/ExtractThinker/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/extractthinker/)</sub>

<a name="scattertext"></a>
### #&#8288;113 [scattertext](https://github.com/jasonkessler/scattertext) <sub>score [25](../README.md#-how-we-rank "Score 25/100. Adoption: known (34) · Freshness: slowing (49) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.4k · Apache-2.0 · Jul 2026</sub>

**Python library that plots distinguishing terms between text corpora as interactive HTML.**

Scattertext is a Python library that scores which words and phrases are characteristic of one document category versus another, then writes a standalone interactive HTML scatter plot with non-overlapping point labels. It includes scoring methods such as Scaled F-Score, Cohen's d, Cliff's Delta and Bi-Normal Separation, plus dispersion metrics. A `scattertext` command-line tool handles CSV input without writing Python.

- **+** Outputs a self-contained HTML file with zoom, click-through term stats and non-overlapping labels
- **+** Many term scoring options: Scaled F-Score, Cohen's d, Cliff's Delta, BNS, dispersion measures
- **+** Runs without spaCy using a regex-based whitespace tokenizer
- **+** CLI analyzes a CSV with text and category columns, no Python needed
- **−** Classical corpus statistics; no LLM integration, so not an LLM-era tool
- **−** Last tagged release is 2017-03-13 although commits continue
- **−** Full feature set needs optional packages: spacy, gensim, empath, umap-learn, jieba, flashtext
- **−** README recommends Chrome or Safari for viewing output; docs are a work in progress

<sub>no GPU · Needs Python 3.11+, spacy (optional), gensim (optional), empath (optional), umap-learn (optional), jieba (optional), flashtext (optional), astropy (optional) · [Repo](https://github.com/jasonkessler/scattertext) · [▶️ Demo ↗](https://jasonkessler.github.io/demo_compact.html) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/scattertext/)</sub>

<a name="fg-data-synthetic"></a>
### #&#8288;114 [fg-data-synthetic](https://github.com/data-centric-ai-community/fg-data-synthetic) <sub>score [23](../README.md#-how-we-rank "Score 23/100. Adoption: niche (21) · Freshness: recent (55) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.7k · MIT · Apr 2026</sub>

**Python library for synthetic tabular and time-series data using GANs and Gaussian Mixture.**

fg-data-synthetic is a Python package, the renamed successor to ydata-synthetic, that trains generative models on tabular or sequential data and samples synthetic records. It includes GAN variants (CGAN, WGAN, WGAN-GP, DRAGAN, Cramer, CTGAN), a Gaussian Mixture model that needs no GPU, and TimeGAN and DoppelGANger for time series. A Streamlit app offers a low-code flow to train a synthesizer and profile the output.

- **+** Covers both tabular (CTGAN, WGAN-GP, Gaussian Mixture) and time-series (TimeGAN, DoppelGANger) synthesis
- **+** Gaussian Mixture model lets you start without a GPU
- **+** Optional Streamlit UI for training and profiling without writing code
- **+** Colab notebooks for adult census, stock and FCC MBA datasets
- **−** Deep learning models are built on TensorFlow 2, not PyTorch
- **−** README lists Python 3.9 and 3.10 only
- **−** Streamlit app does not run inside Jupyter notebooks
- **−** Streamlit app covers tabular data only; time-series models are code-only

<sub>GPU optional · Needs TensorFlow 2, Streamlit (optional extra) · Models: CGAN, WGAN, WGAN-GP, DRAGAN, Cramer GAN · [Repo](https://github.com/data-centric-ai-community/fg-data-synthetic) · [🌐 Site ↗](https://ydata.ai/products/synthetic_data) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/fg-data-synthetic/)</sub>

<a name="tr"></a>
### #&#8288;115 [tr](https://github.com/myhub/tr) <sub>score [23](../README.md#-how-we-rank "Score 23/100. Adoption: niche (12) · Freshness: recent (70) · Maintenance: weak (26) · Agent-ready: none (0) (each out of 100, weighted). Penalty: no license. Click for how we rank.") · ⭐ 1.4k · no license · Oct 2026</sub>

**Offline OCR SDK for scanned documents, C++ core with Python bindings.**

tr detects text lines and recognizes their text in scanned documents such as ID cards and name cards, fully offline. The core is C++ with a Python 2/3 interface (needs numpy) and a C++ API. The author has paused maintenance and describes it as a research project; the last release was in 2021.

- **+** Runs offline; Python API has detect, recognize and combined run calls
- **+** Only numpy is required; opencv-python and Pillow dependencies were removed
- **+** Supports multi-threading and a C++ interface
- **+** Optional GPU build for faster inference
- **−** Maintenance paused by the author; last release was 2021-12-19
- **−** No license declared, so reuse terms are unclear
- **−** No Windows, CentOS 6 or ARM support; built on Ubuntu 16.04
- **−** GPU build needs CUDA 10.1 and cuDNN 7.6.5, so only older cards work

<sub>GPU optional · Needs numpy, CUDA 10.1 (GPU build), cuDNN 7.6.5 (GPU build) · Models: CRNN (crnn.bin) · [Repo](https://github.com/myhub/tr) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/tr/)</sub>

<a name="video-analyzer"></a>
### #&#8288;116 [video-analyzer](https://github.com/byjlw/video-analyzer) <sub>score [21](../README.md#-how-we-rank "Score 21/100. Adoption: niche (20) · Freshness: recent (51) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.6k · Apache-2.0 · Apr 2026</sub>

**CLI that describes videos using key frames, a vision LLM and Whisper.**

Extracts key frames from a video with OpenCV, transcribes audio with Whisper, and sends each frame to a vision model, by default Llama 3.2 Vision through Ollama. Each frame analysis includes context from earlier frames, and a final pass combines them with the transcript into a written description. It can also use any OpenAI-compatible API such as OpenRouter or OpenAI, and writes results to a JSON file.

- **+** Runs fully locally with Ollama, or against any OpenAI-compatible endpoint
- **+** Each frame analysis is given context from previous frames
- **+** Cascading config: CLI arguments, config/config.json, then defaults
- **+** Optional prompt tuning with DSPy MIPROv2 via video-analyzer-tune
- **−** Local mode needs a 12GB VRAM GPU or Apple Silicon with 32GB
- **−** Command-line tool only, no web UI or API server
- **−** Requires separate FFmpeg and Ollama installs
- **−** No Docker image provided

<sub>RAM ≥ 16 GB · GPU optional · Needs Python 3.11+, FFmpeg, Ollama, OpenCV, Whisper · Models: Llama 3.2 Vision 11B (Ollama), OpenAI-compatible APIs (OpenRouter, OpenAI), Whisper · [Repo](https://github.com/byjlw/video-analyzer) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/video-analyzer/)</sub>

<a name="lingua-py"></a>
### #&#8288;117 [lingua-py](https://github.com/pemistahl/lingua-py) <sub>score [19](../README.md#-how-we-rank "Score 19/100. Adoption: niche (24) · Freshness: slowing (40) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.8k · Apache-2.0 · Mar 2026</sub>

**Offline language detector for Python, accurate on short text and single words.**

Python bindings to a Rust implementation that identifies which of 75 languages a text is written in. It combines a rule-based alphabet filter with a Naive Bayes model over character n-grams of size 1 to 5, with no neural networks and no external API. It returns a single language, a confidence value per language, or None below a set minimum relative distance.

- **+** Uses n-grams of size 1 to 5, aimed at short phrases and single words
- **+** Models are stored as FSTs, so runtime memory is a few dozen megabytes
- **+** Fully offline once installed; thread-safe, with models shared across detector instances
- **+** Can restrict candidate languages and set a minimum relative distance to reject ambiguous input
- **−** Supports only 75 languages, by design favoring quality over quantity
- **−** Requires Python 3.12 or newer for the 2.x line
- **−** Compiled extension, so unsupported platforms need the pure-Python 1.x branch
- **−** Single-word accuracy is lower; the German example scores 74.2% on words

<sub>no GPU · [Repo](https://github.com/pemistahl/lingua-py) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/lingua-py/)</sub>

<a name="local-notebooklm"></a>
### #&#8288;118 [local-notebooklm](https://github.com/goekdeniz-guelmez/local-notebooklm) <sub>score [19](../README.md#-how-we-rank "Score 19/100. Adoption: niche (3) · Freshness: recent (60) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.1k · Apache-2.0 · May 2026</sub>

**Turns PDFs into podcast-style or narrated audio using LLMs and TTS.**

Python pipeline that extracts text from a PDF, has an LLM write a transcript in a chosen format (podcast, interview, debate, lecture and others), and renders it to audio through a TTS server. It runs as a CLI, a Python API, a Gradio web UI on port 7860, or a FastAPI server on port 8000. LLM backends include OpenAI, Groq, LMStudio, Ollama and Azure.

- **+** 16 output formats with 1 to 5 speakers, plus style and length options
- **+** Works with local backends (Ollama, LMStudio) or hosted ones (OpenAI, Groq, Azure)
- **+** CLI, Python API, Gradio UI and FastAPI server in one package
- **+** Optional vision mode sends extracted PDF images to the LLM
- **−** Input is PDF only; image-only PDFs without extractable text fail
- **−** Local audio needs a separate TTS server such as Kokoro-FastAPI
- **−** Non-English output depends on both LLM and TTS supporting the language
- **−** Bundled example audio was made with Azure models, not a local setup

<sub>RAM ≥ 8 GB · GPU optional · Docker · Needs Python 3.9+, LLM server (Ollama, LMStudio, OpenAI, Groq or Azure), TTS server (e.g. Kokoro-FastAPI) · Models: OpenAI, Groq, LMStudio, Ollama, Azure · port 7860 · [Repo](https://github.com/goekdeniz-guelmez/local-notebooklm) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/local-notebooklm/)</sub>

<a name="libpostal"></a>
### #&#8288;119 [libpostal](https://github.com/openvenues/libpostal) <sub>score [18](../README.md#-how-we-rank "Score 18/100. Adoption: popular (58) · Freshness: quiet (0) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.9k · MIT · Dec 2025</sub>

**C library for parsing and normalizing street addresses worldwide.**

libpostal is a C library that parses free-form street addresses into components and normalizes them for matching and full-text indexing. The parser is a Conditional Random Field model trained on over 1 billion addresses from OpenStreetMap and OpenAddresses. It is not a geocoder, but works as a preprocessing step for one. Bindings exist for Python, Ruby, Go, Java, PHP and NodeJS.

- **+** Trained on over 1 billion addresses covering every inhabited country
- **+** Pure C core with officially supported bindings for six languages
- **+** Runs fully on CPU, offline, with pkg-config support
- **+** Optional Senzing model reports 4.3% better parsing on its test set
- **−** Model data needs a few GB of disk (about 1.8GB default, 2.2GB Senzing)
- **−** Last tagged release is from 2018, though commits continue
- **−** Not a geocoder; it only parses and normalizes address strings
- **−** Source build needs autotools; Windows requires MSys2/MinGW; M1 needs --disable-sse2

<sub>no GPU · Needs autoconf, automake, libtool, pkg-config, curl · Models: Conditional Random Field address parser, Senzing alternative model · [Repo](https://github.com/openvenues/libpostal) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/libpostal/)</sub>

<a name="deepseek-ocr-app"></a>
### #&#8288;120 [deepseek_ocr_app](https://github.com/rdumasia303/deepseek_ocr_app) <sub>score [18](../README.md#-how-we-rank "Score 18/100. Adoption: niche (26) · Freshness: slowing (35) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.9k · MIT · Mar 2026</sub>

**Web UI and API for running DeepSeek-OCR on images and PDFs.**

A React frontend and FastAPI backend that wrap the DeepSeek-OCR model from Hugging Face. It does image OCR in four modes (plain, describe, find with bounding boxes, freeform prompt) and multi-page PDF processing, exporting to Markdown, HTML, DOCX or JSON. It is started with docker compose and needs an NVIDIA GPU.

- **+** PDF input up to 100MB with Markdown, HTML, DOCX and JSON export
- **+** Find mode draws bounding boxes, rescaled from the model's 0-999 coordinates
- **+** REST endpoints /api/ocr and /api/process-pdf, with Swagger docs at /docs
- **+** Ports, upload limit, model name and crop sizes set through .env
- **−** Requires an NVIDIA GPU with CUDA and the NVIDIA Container Toolkit
- **−** Only 4 of the original 12 modes remain; tables, layout and PII modes are disabled
- **−** First run downloads about 5-10GB of weights; roughly 20GB disk needed
- **−** No authentication mentioned, and no tagged releases

<sub>RAM ≥ 16 GB · GPU required · Compose · Needs Docker Compose, NVIDIA Container Toolkit, NVIDIA driver · Models: deepseek-ai/DeepSeek-OCR · port 3000 · [Repo](https://github.com/rdumasia303/deepseek_ocr_app) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/deepseek-ocr-app/)</sub>

<a name="nvtabular"></a>
### #&#8288;121 [nvtabular](https://github.com/nvidia-merlin/nvtabular) <sub>score [18](../README.md#-how-we-rank "Score 18/100. Adoption: niche (5) · Freshness: slowing (38) · Maintenance: weak (17) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.2k · Apache-2.0 · May 2026</sub>

**GPU-accelerated feature engineering and preprocessing for tabular recommender data.**

NVTabular is a Python library for feature engineering and preprocessing of tabular datasets, aimed at training deep learning recommender systems. It runs operations on the GPU through RAPIDS Dask-cuDF and can process datasets larger than GPU or CPU memory. It is part of NVIDIA Merlin, and the same preprocessing workflow can be applied at inference through Triton Inference Server.

- **+** Processes datasets exceeding GPU and CPU memory using Dask-cuDF
- **+** README reports Criteo 1TB preprocessing in 13 minutes on one V100 32GB
- **+** Training-time transforms can be reused at inference via Triton and Merlin Systems
- **+** Operation-level API plus notebooks for CPU and multi-GPU use
- **−** Pip install runs CPU-only; GPU use needs conda or NGC containers
- **−** Last release is 2023-08-29, though commits continue
- **−** Targets recommender pipelines, not general document or text preprocessing
- **−** Install docs reference Python 3.7 and CUDA 11.x, which are dated

<sub>GPU optional · Needs RAPIDS Dask-cuDF, CUDA 11.0+, NVIDIA driver 450.80.02+, Triton Inference Server (inference) · Models: HugeCTR, TensorFlow, PyTorch · [Repo](https://github.com/nvidia-merlin/nvtabular) · [📖 Docs ↗](https://nvidia-merlin.github.io/NVTabular/stable/Introduction.html) · [🌐 Site ↗](https://developer.nvidia.com/nvidia-merlin) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/nvtabular/)</sub>

<a name="gosseract"></a>
### #&#8288;122 [gosseract](https://github.com/otiai10/gosseract) <sub>score [15](../README.md#-how-we-rank "Score 15/100. Adoption: known (43) · Freshness: quiet (6) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.1k · MIT · Jan 2026</sub>

**Go bindings for the Tesseract OCR C++ library.**

gosseract is a Go package that wraps the Tesseract and Leptonica C++ libraries through cgo, so Go programs can extract text from images with a small client API (SetImage, Text). It needs Tesseract development headers and language data on the build host. Install steps are given for macOS, Debian/Ubuntu and Windows (vcpkg and MinGW-w64).

- **+** Minimal API: NewClient, SetImage, Text return recognized text in a few lines
- **+** CI runs on Go, Docker, BSD and Windows runtimes
- **+** MIT licensed, with a companion OCR server example (otiai10/ocrserver)
- **+** Prebuilt Docker image available as otiai10/gosseract
- **−** Requires cgo plus libtesseract-dev and libleptonica-dev at build time
- **−** Windows setup is manual: vcpkg, MinGW import libraries, several env variables
- **−** Last tagged release is 2023-09-06, though commits continue into 2026
- **−** Clear Linux and Arch Linux test runtimes were removed in January 2026

<sub>no GPU · Docker · Needs Tesseract, Leptonica, cgo, tessdata language files · Models: Tesseract traineddata · [Repo](https://github.com/otiai10/gosseract) · [📖 Docs ↗](https://pkg.go.dev/github.com/otiai10/gosseract/v2) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/gosseract/)</sub>

<a name="text-extract-api"></a>
### #&#8288;123 [text-extract-api](https://github.com/catchthetornado/text-extract-api) <sub>score [13](../README.md#-how-we-rank "Score 13/100. Adoption: known (44) · Freshness: quiet (0) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.2k · MIT · Dec 2025</sub>

**OCR API that converts documents to Markdown or JSON.**

This Python FastAPI service converts images, PDFs, and Office documents to Markdown, including tables and math formulas. It supports EasyOCR, Llama 3.2 Vision, and MiniCPM-V, and can use Ollama prompts to produce structured JSON, correct OCR errors, or remove personal information. Celery queues jobs and Redis caches OCR results.

- **+** EasyOCR supports more than 30 languages.
- **+** Redis caches OCR results for reuse across different prompts.
- **+** Stores results on the local filesystem or in Google Drive.
- **+** Provides a Python CLI and a TypeScript API client.
- **−** Ollama models must be downloaded before use.
- **−** Marker PDF requires a separately installed OCR server.
- **−** Apple GPU acceleration requires a native setup.
- **−** Disabling bundled Ollama requires editing the Docker Compose file.

<sub>GPU optional · Docker + Compose · Needs Redis, Ollama · Models: EasyOCR, Llama 3.2 Vision, MiniCPM-V, Llama 3.1 · port 8000 · [Repo](https://github.com/catchthetornado/text-extract-api) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/text-extract-api/)</sub>

<a name="calamari"></a>
### #&#8288;124 [calamari](https://github.com/calamari-ocr/calamari) <sub>score [13](../README.md#-how-we-rank "Score 13/100. Adoption: niche (8) · Freshness: slowing (35) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.2k · GPL-3.0 · May 2026</sub>

**Python OCR engine for text-line recognition, based on OCRopy and Kraken.**

Calamari is a TensorFlow-based OCR engine that recognizes text lines, derived from OCRopy and Kraken. It runs from the command line or can be imported as a Python library and customized. Pretrained models are published in separate calamari_models repositories.

- **+** Usable from a CLI and as a modular Python API
- **+** Pretrained models published in separate calamari_models repositories
- **+** Installs from PyPI with pip install calamari-ocr
- **+** Documented on Read the Docs, with a peer-reviewed paper to cite
- **−** Last tagged release is 2024-11-12, well behind recent commits
- **−** GPL-3.0 license limits use in proprietary software
- **−** README gives no requirements, so TensorFlow constraints are only in the docs
- **−** No Docker image or compose file provided

<sub>Needs TensorFlow · Models: Calamari pretrained OCR models (calamari_models) · [Repo](https://github.com/calamari-ocr/calamari) · [📖 Docs ↗](https://calamari-ocr.readthedocs.io) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/calamari/)</sub>

<a name="scispacy"></a>
### #&#8288;125 [scispacy](https://github.com/allenai/scispacy) <sub>score [11](../README.md#-how-we-rank "Score 11/100. Adoption: niche (29) · Freshness: quiet (8) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.0k · Apache-2.0 · Dec 2025</sub>

**spaCy pipelines, NER models and entity linking for biomedical text.**

scispaCy provides spaCy models trained on biomedical data: a tokenizer with extra rules, POS tagger, dependency parser and NER models (CRAFT, JNLPBA, BC5CDR, BIONLP13CG). It also ships pipeline components for abbreviation detection, Hearst-pattern hyponym extraction and entity linking to UMLS, MeSH, RxNorm, GO and HPO. Models install as pip packages and load with spacy.load.

- **+** Entity linker covers UMLS (~3M concepts), MeSH, RxNorm, GO and HPO
- **+** Model sizes from sm to lg, plus a scibert transformer pipeline
- **+** Adds to standard spaCy pipelines via nlp.add_pipe, no separate service
- **+** Linker can load other ontologies such as HGNC through pyobo
- **−** English biomedical text only; no other languages listed
- **−** Models must be re-downloaded on each scispaCy upgrade to match versions
- **−** First UMLS linker use downloads about 1GB and loads a large JSON file
- **−** Linking is char-3gram string overlap, not context-aware disambiguation

<sub>GPU optional · Docker · Needs spaCy, Python 3.6+, pyobo (optional, for custom ontologies) · Models: spaCy pipelines, en_core_sci_sm/md/lg, en_core_sci_scibert, en_ner_craft_md, en_ner_jnlpba_md · [Repo](https://github.com/allenai/scispacy) · [▶️ Demo ↗](https://scispacy.apps.allenai.org) · [🌐 Site ↗](https://allenai.github.io/scispacy/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/scispacy/)</sub>

<sub>Written from each project README and checked facts; see [how this works](../README.md#-how-this-works). Wrong? [Tell us](https://github.com/archestack/best-of-ai/issues/new/choose).</sub>
