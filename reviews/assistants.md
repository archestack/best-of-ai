# 🤖 Assistants reviews · Best of Open-Source AI

Personal AI assistants you run yourself and talk to through chat apps, with memory and the ability to act. Back to the [leaderboard](../README.md#-assistants).

<sub>🌐 Also on the web: [Assistants on archestack.com](https://archestack.com/best-of-ai/assistants/), each project on its own page.</sub>

<a name="ai-job-search"></a>
### 🥇 [ai-job-search](https://github.com/ai-job-search-dev/ai-job-search) <sub>score [97](../README.md#-how-we-rank "Score 97/100. Adoption: widely used (98) · Freshness: active (100) · Maintenance: healthy (98) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 78k · MIT · Jan 2027</sub>

**Claude Code commands for job search, tailored CVs, cover letters and interview prep.**

A set of Claude Code commands (/setup, /scrape, /rank, /apply, /interview, /outcome) that build a profile, find and rank postings, and draft a LaTeX CV and cover letter per job. /apply runs a drafter-reviewer loop, compiles PDFs with lualatex and xelatex, and checks the CV text layer for ATS parsing. Job-board search skills live in a separate community-portals repo.

- **+** Covers scrape, rank, apply, interview prep and outcome tracking, with CSV tracker and offline HTML report
- **+** Compiles PDFs and checks page counts and ATS text extraction, not just LaTeX source
- **+** Integrity gate checks postings for hidden text and instruction-shaped lines before evaluation
- **+** Per-board portal skills are optional; /scrape falls back to WebSearch without them
- **−** Requires Claude Code with a paid subscription or API credits; no local model path
- **−** /setup writes personal data into tracked files, so it needs a private copy, not a fork
- **−** Needs a LaTeX install (lualatex, xelatex) and Bun for portal CLIs
- **−** Injection defenses are instruction-level, not a sandbox; README says to review output before sending

<sub>no GPU · Needs Claude Code, Python 3.10+, Bun, LaTeX (lualatex, xelatex), pypdf (optional) · Models: Claude (via Claude Code) · [Repo](https://github.com/ai-job-search-dev/ai-job-search) · [📖 Docs ↗](https://github.com/ai-job-search-dev/ai-job-search/blob/main/SETUP.md) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/ai-job-search/)</sub>

<a name="career-ops"></a>
### 🥈 [career-ops](https://github.com/career-ops-hq/career-ops) <sub>score [95](../README.md#-how-we-rank "Score 95/100. Adoption: widely used (98) · Freshness: active (100) · Maintenance: healthy (90) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 92k · MIT · Dec 2026</sub>

**Job-search agent that scores listings, tailors CVs and drafts applications.**

Runs inside an AI coding CLI (Claude Code, Codex, OpenCode, Qwen and others). You paste a job URL or description, and it checks the posting is live, scores fit against your CV, and generates an ATS PDF CV, cover letter and draft answers. It never submits applications or sends email, and keeps data on your machine.

- **+** Drafts only: no auto-submit, and no mail transport in the code
- **+** No telemetry or backend; CV goes only to the AI provider you choose
- **+** Covers evaluation, tailored PDF CV, cover letter, contact drafts, tracker and interview prep
- **+** Portal scanner preconfigured for 100+ companies across Ashby, Greenhouse, Lever and Wellfound
- **−** Needs a separate AI CLI and provider; it does not run models itself
- **−** README says early runs are rough until it learns your profile
- **−** In-code check on CV rewording cannot catch every altered claim
- **−** PDF output needs Playwright Chromium; non-Debian Linux needs manual libraries

<sub>no GPU · Docker + Compose · Needs Node.js, An AI coding CLI (Claude Code, Codex, OpenCode, Qwen), Playwright Chromium (PDF generation) · Models: Claude Code, Codex, OpenCode, Qwen, local models (see docs/RUNNING_ON_A_BUDGET.md) · [Repo](https://github.com/career-ops-hq/career-ops) · [📖 Docs ↗](https://github.com/career-ops-hq/career-ops/blob/main/docs/SETUP.md) · [🌐 Site ↗](https://career-ops.org/manifesto?utm_source=readme) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/career-ops/)</sub>

<a name="openhuman"></a>
### 🥉 [openhuman](https://github.com/tinyhumansai/openhuman) <sub>score [95](../README.md#-how-we-rank "Score 95/100. Adoption: widely used (94) · Freshness: active (100) · Maintenance: healthy (90) · Agent-ready: ready (100) (each out of 100, weighted). Click for how we rank.") · ⭐ 43k · GPL-3.0 · Dec 2026</sub>

**Rust agent harness with desktop app, built-in memory and embeddable library.**

OpenHuman is a single-process Rust agent harness shipped as a desktop app, terminal app, headless server and an embeddable library (openhuman_embed). It bundles memory recalled with citations each turn, browser and desktop control, voice, workflows, MCP and skills, 119 Composio OAuth apps and 14 messaging channels. Models can be local (Ollama, LM Studio, MLX) or BYOK across 26 providers. It is marked early beta.

- **+** Usable as a typed Rust library, with no sidecar or daemon to run
- **+** Ships memory, voice, browser/desktop control, workflows and 14 channels in one app
- **+** Supports local models (Ollama, LM Studio, MLX) and BYOK for 26 providers
- **+** Public benchmark repo lets readers rerun its SWE-bench comparison against six harnesses
- **−** Marked early beta; README warns of rough edges
- **−** GPL-3.0 license may constrain embedding in proprietary products
- **−** Performance claims come from the project's own ten-task benchmark run
- **−** The 119 OAuth integrations go through Composio, a third-party service

<sub>GPU optional · Docker + Compose · Needs Composio (OAuth integrations), Ollama, LM Studio or MLX (optional, local models) · Models: Ollama, LM Studio, MLX, OpenAI-compatible APIs, 26 BYOK providers · [Repo](https://github.com/tinyhumansai/openhuman) · [📖 Docs ↗](https://tinyhumans.gitbook.io/openhuman/) · [🌐 Site ↗](https://tinyhumans.ai/openhuman) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/openhuman/)</sub>

<a name="airi"></a>
### #&#8288;4 [airi](https://github.com/moeru-ai/airi) <sub>score [93](../README.md#-how-we-rank "Score 93/100. Adoption: widely used (96) · Freshness: active (100) · Maintenance: healthy (86) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 53k · MIT · Jan 2027</sub>

**AI VTuber companion with VRM and Live2D avatars, voice, and game-playing.**

AIRI is a TypeScript/Vue monorepo for an animated AI character modeled on Neuro-sama, with VRM and Live2D bodies, speech input and multi-provider TTS. It ships as a browser PWA, an Electron desktop app and an iOS Capacitor app. The character can chat on Discord and Telegram and play Minecraft and Factorio, using hosted LLM APIs or local servers such as Ollama, vLLM and SGLang.

- **+** Runs as browser PWA, desktop app (Windows, macOS, Linux) and iOS app
- **+** Supports 25+ LLM providers via xsai, including Ollama, vLLM and SGLang
- **+** VRM and Live2D avatars with auto blink, look-at and idle eye movement
- **+** Desktop build uses CUDA or Apple Metal through candle without extra setup
- **−** README describes development as early stage; plugin system is WIP
- **−** Memory system (Memory Alaya) and in-browser WebGPU inference are unfinished on the roadmap
- **−** Game-playing is uneven: Factorio is WIP and Helldivers 2 co-play is not done
- **−** No Docker or compose files; self-hosting means building the pnpm monorepo or using releases

<sub>GPU optional · Needs Node.js, pnpm · Models: OpenAI, Anthropic Claude, Google Gemini, DeepSeek, Ollama · [Repo](https://github.com/moeru-ai/airi) · [▶️ Demo ↗](https://airi.moeru.ai) · [📖 Docs ↗](https://airi.moeru.ai/docs/en/) · [🌐 Site ↗](https://airi.moeru.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/airi/)</sub>

<a name="openclaw"></a>
### #&#8288;5 [OpenClaw](https://github.com/openclaw/openclaw) <sub>score [92](../README.md#-how-we-rank "Score 92/100. Adoption: widely used (100) · Freshness: active (100) · Maintenance: healthy (91) · Agent-ready: minimal (45) (each out of 100, weighted). Click for how we rank.") · ⭐ 397k · MIT · Jan 2027</sub>

**Personal AI assistant that replies in Discord, Slack, Telegram, WhatsApp and more.**

OpenClaw runs a local Gateway that manages sessions, tools and connections to 20+ messaging channels, including Discord, iMessage, Slack, Teams, Telegram and WhatsApp. State, memory and credentials stay on your hardware, and models (Claude, Codex, local models) are swappable plugins. It also ships native apps for macOS, iOS, Android, Windows and Linux, and is extended through tools, skills and plugins.

- **+** Connects to 20+ chat channels from a single Gateway
- **+** Model providers and agent harnesses are swappable plugins, hosted or local
- **+** MIT license, no paid tier or hosted service, stewarded by a nonprofit foundation
- **+** Unknown DM senders must be approved through pairing by default
- **−** Tools run on the host for the main session unless sandboxing is configured
- **−** Daily update check is on by default and sends version and platform data
- **−** Requires Node 24.16.0+ or 26.1.0+; plain npm install from source is unsupported
- **−** Prompts still go to whichever model provider and chat platforms you configure

<sub>GPU optional · Docker + Compose · Needs Node.js 24.16.0+ or 26.1.0+, model provider account or local model · Models: Claude, Codex, local models · [Repo](https://github.com/openclaw/openclaw) · [📖 Docs ↗](https://docs.openclaw.ai) · [🌐 Site ↗](https://openclaw.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/openclaw/)</sub>

<a name="langbot"></a>
### #&#8288;6 [langbot](https://github.com/langbot-app/langbot) <sub>score [91](../README.md#-how-we-rank "Score 91/100. Adoption: widely used (89) · Freshness: active (100) · Maintenance: healthy (92) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 28k · Apache-2.0 · Jan 2027</sub>

**Platform for connecting LLM agents to Slack, Discord, Telegram, WeChat and more.**

LangBot is a Python platform that connects LLMs to instant-messaging platforms, including Discord, Telegram, Slack, LINE, QQ, WeChat, WeCom, Lark, DingTalk and KOOK. A web panel on port 5300 manages bots, pipelines, models, plugins and a built-in knowledge base, and conversations can be handed to Dify, n8n, Coze or Langflow. It also exposes an MCP endpoint at /mcp and a CLI (lbctl) for managing a running instance.

- **+** Covers 10+ chat platforms, including QQ, WeCom, DingTalk and Lark, from one codebase
- **+** Web panel manages bots, pipelines, models and plugins without YAML editing
- **+** Backends include OpenAI, Anthropic, Gemini, DeepSeek, Ollama and LM Studio, plus Dify and n8n
- **+** Built-in /mcp endpoint and lbctl CLI allow scripted management of a running instance
- **−** Bot-focused: no general chat UI with user accounts for individual users
- **−** Many listed providers and platforms are China-based services

<sub>no GPU · Docker + Compose · Needs Docker (optional), LLM provider API or local Ollama/LM Studio · Models: OpenAI, Anthropic, DeepSeek, Google Gemini, xAI · port 5300 · [Repo](https://github.com/langbot-app/langbot) · [📖 Docs ↗](https://langbot.app/docs/en/insight/guide) · [🌐 Site ↗](https://langbot.app) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/langbot/)</sub>

<a name="nanoclaw"></a>
### #&#8288;7 [nanoclaw](https://github.com/nanocoai/nanoclaw) <sub>score [90](../README.md#-how-we-rank "Score 90/100. Adoption: widely used (91) · Freshness: active (100) · Maintenance: healthy (81) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 31k · MIT · Jan 2027</sub>

**Personal assistant that runs Claude agents in per-agent Linux containers behind chat apps.**

NanoClaw is a small TypeScript host process that routes messages from chat channels (Slack, Telegram, Discord, WhatsApp, iMessage and others) to Claude Agent SDK agents running in separate Docker containers. Each agent group has its own CLAUDE.md, memory and mounts, and API credentials are injected by a gateway rather than held in the container. Channels and alternative providers are added as skills into your own fork.

- **+** Agents run in Docker containers and see only explicitly mounted directories
- **+** Credential gateway injects keys at request time, with per-agent policies and rate limits
- **+** Small codebase: one host process and two SQLite files per session
- **+** Per-agent-group provider choice: Claude, Codex, OpenCode, Cursor or Ollama via skills
- **−** Customization and setup recovery depend on Claude Code, not config files
- **−** Default path is built around Anthropic credentials and the Claude Agent SDK
- **−** Channel adapters are not in trunk; each needs an /add-<channel> skill
- **−** Prebuilt hardened image and managed Slack app require a free account

<sub>no GPU · Needs Docker, Node.js, pnpm, jq, Claude Code, OneCLI Agent Vault · Models: Claude (Agent SDK), OpenAI Codex, OpenRouter, Google, DeepSeek via OpenCode, Cursor Agent SDK, Ollama local models · [Repo](https://github.com/nanocoai/nanoclaw) · [📖 Docs ↗](https://docs.nanoclaw.dev) · [🌐 Site ↗](https://nanoclaw.dev) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/nanoclaw/)</sub>

<a name="rakazo"></a>
### #&#8288;8 [rakazo](https://github.com/elie222/rakazo) <sub>score [90](../README.md#-how-we-rank "Score 90/100. Adoption: popular (80) · Freshness: active (100) · Maintenance: healthy (91) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 13k · Apache-2.0 · Jan 2027</sub>

**Self-hosted AI assistant with persistent bots on sandboxed computers.**

Rakazo runs persistent bots that each keep their own conversations, memory, routines and history. Bots work on shared or private computers (Docker, E2B, Daytona, CreateOS, Boat, or a trusted local machine) with browser, terminal, file and desktop access. It ships as a web app, an Electron desktop app and iPhone and Android apps, and is in beta.

- **+** Bots can delegate to peer bots or short-lived subagents
- **+** Installer script sets up the Docker Compose stack with random secrets, no clone needed
- **+** Web, Electron, iOS and Android clients share one API
- **+** Integrations via Composio, Pipedream, remote MCP and OpenAPI, plus voice with your own keys
- **−** Marked beta by the project
- **−** Needs Docker with Compose and PostgreSQL; heavier than a single binary
- **−** Treg is usage-metered; hosted resale needs a written agreement
- **−** Voice and managed app catalogs depend on third-party keys and services

<sub>Needs Docker, PostgreSQL, OpenSSL, curl · Models: Bring-your-own model credentials via Pi, OpenRouter · port 5173 · [Repo](https://github.com/elie222/rakazo) · [🌐 Site ↗](https://rakazo.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/rakazo/)</sub>

<a name="nanobot"></a>
### #&#8288;9 [nanobot](https://github.com/hkuds/nanobot) <sub>score [89](../README.md#-how-we-rank "Score 89/100. Adoption: widely used (95) · Freshness: active (100) · Maintenance: healthy (92) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 51k · MIT · Jan 2027</sub>

**Self-hosted personal AI agent reachable from browser, terminal and chat apps.**

nanobot is a Python (3.11+) personal agent framework that you use through a bundled WebUI, a terminal client, or channels such as Telegram, Discord, Slack, Email and Mattermost. It works with files (PDF, docx, xlsx, pptx), shell, web fetch, MCP tools, cron automations, long-term memory (Dream) and multi-agent delegation. It needs an external model provider or local model server, and exposes a Python SDK and an OpenAI-compatible API.

- **+** Many channels: Telegram, Discord, Slack, WeChat, Email, Mattermost, Linear, Feishu, Teams
- **+** Built-in MCP, cron automations, long-running goals and PDF/Office file tools
- **+** Also usable as a Python SDK and OpenAI-compatible HTTP API
- **+** Platform wheels bundle the WebUI and a native terminal UI
- **−** Supplies no model; needs a provider account or local model server
- **−** Background gateway does not restart after reboot or crash without an OS service
- **−** Interrupted subagent tasks and missed scheduled runs are not replayed after restart
- **−** Source install needs Git and Bun; stable and source docs differ

<sub>no GPU · Docker + Compose · Needs Python 3.11+, model provider or local model server, Bun (source install only) · Models: OpenAI-compatible APIs, local LLMs · port 8765 · [Repo](https://github.com/hkuds/nanobot) · [📖 Docs ↗](https://nanobot.wiki/docs/latest/getting-started/nanobot-overview) · [🌐 Site ↗](https://nanobot.wiki/docs/latest/getting-started/nanobot-overview) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/nanobot/)</sub>

<a name="zeroclaw"></a>
### #&#8288;10 [ZeroClaw](https://github.com/zeroclaw-labs/zeroclaw) <sub>score [89](../README.md#-how-we-rank "Score 89/100. Adoption: widely used (91) · Freshness: active (100) · Maintenance: healthy (83) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 34k · Apache-2.0 · Jan 2027</sub>

**Single-binary Rust agent runtime that answers across 30+ chat channels.**

ZeroClaw is a Rust agent runtime configured with one TOML file. It connects to LLM providers (Anthropic, OpenAI, Ollama, about 20 others) and receives messages from 30+ channels such as Discord, Telegram, Matrix and email. The agent acts through shell, browser, HTTP, hardware and MCP tools, gated by a default supervised autonomy level and optional OS-level sandboxes.

- **+** Single Rust binary with one TOML config at ~/.zeroclaw/config.toml
- **+** 30+ channel adapters feed the same agent loop
- **+** Default supervised autonomy, with Landlock, Bubblewrap, Seatbelt or Docker sandboxes
- **+** Provider fallback chains and routing; any OpenAI-compatible endpoint works
- **−** Config needs provider, agent and risk-profile sections plus schema_version = 4
- **−** YOLO mode disables safety gates, so misconfiguration risk sits with the user
- **−** Memory is SQLite with embeddings; no other backends are listed
- **−** Dual MIT or Apache-2.0 licensing, with the name and logo trademarked

<sub>Docker + Compose · Needs SQLite · Models: Anthropic, OpenAI, Ollama, OpenAI-compatible endpoints · [Repo](https://github.com/zeroclaw-labs/zeroclaw) · [📖 Docs ↗](https://docs.zeroclaw.com/master/en/introduction.html) · [🌐 Site ↗](https://www.zeroclaw.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/zeroclaw/)</sub>

<a name="xiaobei"></a>
### #&#8288;11 [xiaobei](https://github.com/teamwiseflow/xiaobei) <sub>score [89](../README.md#-how-we-rank "Score 89/100. Adoption: popular (72) · Freshness: active (100) · Maintenance: healthy (100) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 8.9k · custom license · Dec 2026</sub>

**WeChat-controlled OpenClaw agent for social media content and lead generation.**

xiaobei is an agent distribution built on the OpenClaw engine for small businesses doing social media marketing. It drafts and publishes video, WeChat article and Xiaohongshu content, tracks post metrics, and handles pre-sales customer chat, all driven from WeChat, Feishu or WeCom. It ships a Camoufox-based anti-detect browser and cooperating sub-agents (IT engineer, content producer, sales-cs).

- **+** Covers topic selection, video production, multi-platform publishing and metrics review in one agent team
- **+** Controlled from WeChat, with Feishu and WeCom also supported
- **+** Bundled Camoufox-based browser adds fingerprint protection and persistent identities
- **+** Install script upgrades the program directory without touching runtime data in ~/.openclaw
- **−** License is non-standard (NOASSERTION); terms must be read in the LICENSE file
- **−** Defaults assume Alibaba Bailian APIs for chat, image, TTS and video
- **−** Some publishing features need a fixed IP, offered via the paid VIP Club relay
- **−** 5.8.x is a breaking upgrade from 5.6/5.7; old config must be wiped or forced

<sub>RAM ≥ 8 GB · no GPU · Docker + Compose · Needs OpenClaw, Camoufox, Alibaba Bailian API key, Git Bash or WSL (Windows) · Models: Alibaba Bailian (Qwen, Wan, HappyHorse), Volcengine Seedance, MiniMax, OpenAI-compatible embeddings · [Repo](https://github.com/teamwiseflow/xiaobei) · [🌐 Site ↗](https://openclaw-for-business.com/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/xiaobei/)</sub>

<a name="leon"></a>
### #&#8288;12 [leon](https://github.com/leon-ai/leon) <sub>score [88](../README.md#-how-we-rank "Score 88/100. Adoption: widely used (85) · Freshness: active (100) · Maintenance: healthy (84) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 18k · MIT · Dec 2026</sub>

**Personal AI assistant with an agent loop, tools and layered memory.**

Leon is a TypeScript personal assistant that runs from source on macOS, Linux or Windows and supports local and remote models. It has its own agent loop, tools executed in isolated workers, progressive context loading, and per-profile memory. The 2.0 rewrite is unreleased: a preview web app is served locally, and a desktop app is planned for the first alpha.

- **+** Per-profile memory: persistent facts, preferences, daily summaries and recent discussion
- **+** Tools declare functions, settings and binaries, and run concurrently in isolated workers
- **+** Supports local and remote models; MIT licensed
- **+** Native skills for fixed workflows alongside agent skills for flexible tasks
- **−** Leon 2.0 is unreleased; the web app is described as unfinished
- **−** Public docs mostly describe the previous version; new docs not ready
- **−** Install is from source with pnpm and Node.js 24 or newer
- **−** No Docker setup and no tagged release

<sub>Needs Node.js >= 24, pnpm · Models: local models, remote models · port 5366 · [Repo](https://github.com/leon-ai/leon) · [🌐 Site ↗](https://getleon.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/leon/)</sub>

<a name="hermes-agent"></a>
### #&#8288;13 [Hermes Agent](https://github.com/nousresearch/hermes-agent) <sub>score [87](../README.md#-how-we-rank "Score 87/100. Adoption: widely used (100) · Freshness: active (100) · Maintenance: fair (79) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 279k · custom license · Jan 2027</sub>

**Self-hosted agent with persistent memory, skills and a messaging gateway.**

Hermes Agent, from Nous Research, is a Python agent you run from a terminal UI or reach through Telegram, Discord, Slack, WhatsApp, Signal and Email via one gateway process. It keeps memory across sessions, writes reusable skills after complex tasks, searches past conversations with FTS5, and runs cron-scheduled jobs. Tools execute on local, Docker, SSH, Modal, Daytona or Vercel Sandbox backends, with any provider selectable via `hermes model`.

- **+** Single gateway process serves Telegram, Discord, Slack, WhatsApp, Signal and Email
- **+** Six terminal backends, including Modal and Daytona that hibernate when idle
- **+** Built-in cron scheduler, subagents and MCP client for extending tools
- **+** Imports settings, memories and skills from OpenClaw, Claude Code, Codex CLI and Cursor
- **−** Skill self-improvement and user modeling depend on external services such as Honcho
- **−** Native Windows support is recent; README asks users to file bugs
- **−** Tool Gateway for search, image and TTS requires a paid Nous Portal subscription
- **−** Installs via curl-to-bash script that pulls Python, Node and other dependencies

<sub>no GPU · Docker + Compose · Needs Python, Node.js, ripgrep, FFmpeg, Honcho (optional) · Models: Nous Portal, OpenRouter, OpenAI, custom OpenAI-compatible endpoints · [Repo](https://github.com/nousresearch/hermes-agent) · [📖 Docs ↗](https://hermes-agent.nousresearch.com/docs/) · [🌐 Site ↗](https://hermes-agent.nousresearch.com/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/hermes-agent/)</sub>

<a name="astrbot"></a>
### #&#8288;14 [AstrBot](https://github.com/astrbotdevs/astrbot) <sub>score [87](../README.md#-how-we-rank "Score 87/100. Adoption: widely used (95) · Freshness: active (100) · Maintenance: healthy (84) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 49k · AGPL-3.0 · Jan 2027</sub>

**Chatbot platform connecting LLMs to QQ, Telegram, Slack and other messengers.**

AstrBot is a Python chatbot and agent platform that connects LLM providers to messaging apps such as QQ, WeChat, Feishu, DingTalk, Telegram, Slack and Discord. It includes a built-in agent harness, an agent sandbox for isolated code and shell execution, a web ChatUI and a plugin marketplace. It installs via script, Docker, a desktop app or from source.

- **+** Official adapters for 15 messaging platforms, including QQ, Feishu, DingTalk, Telegram and Slack
- **+** Works with OpenAI-compatible APIs, Anthropic, Gemini, Ollama and LM Studio, plus Dify and Coze
- **+** Agent sandbox for isolated code and shell execution
- **+** Plugin marketplace lists 3000+ plugins; STT and TTS providers supported
- **−** AGPL-3.0 license adds obligations for modified network-hosted deployments
- **−** WhatsApp support is listed as coming soon
- **−** Matrix, Rocket.Chat and VoceChat adapters are community plugins, not official
- **−** Several providers and platforms target the Chinese market; README links are mostly Chinese services

<sub>no GPU · Docker + Compose · Needs Python 3.12+, uv, LLM provider API or Ollama/LM Studio · Models: OpenAI-compatible, Anthropic, Google Gemini, Ollama, LM Studio · [Repo](https://github.com/astrbotdevs/astrbot) · [📖 Docs ↗](https://docs.astrbot.app/) · [🌐 Site ↗](https://astrbot.app/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/astrbot/)</sub>

<a name="rowboat"></a>
### #&#8288;15 [rowboat](https://github.com/rowboatlabs/rowboat) <sub>score [87](../README.md#-how-we-rank "Score 87/100. Adoption: widely used (85) · Freshness: active (100) · Maintenance: healthy (82) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 18k · Apache-2.0 · Dec 2026</sub>

**Group-chat workspace for people and AI agents, plus a desktop assistant.**

Rowboat has two parts: Harbor, a Postgres-backed Spaces server where people and agents (Claude Code, Codex, Hermes, OpenClaw) share channels, threads and files, and an Electron desktop app that acts as a personal assistant. Harbor exposes an MCP endpoint at /mcp so any MCP client can join as a member. The desktop app builds a Markdown knowledge graph from email and meetings, and works with Ollama, LM Studio or hosted models.

- **+** Harbor server is in-repo and self-hostable, with OIDC sign-in and local or S3 blob storage
- **+** Any OAuth 2.1 MCP client can join a space as an attributed member
- **+** Desktop app keeps knowledge as plain Markdown and supports Ollama and LM Studio
- **+** Agent actions are attributed in history, and new agents need user approval
- **−** Harbor contract is marked v0; README warns of breaking changes
- **−** Voice, search and tools need third-party keys (Deepgram, ElevenLabs, Exa, Composio)
- **−** Self-hosting Harbor needs an external OIDC issuer and Postgres for durability
- **−** Scope spans server, desktop and mobile, so setup paths are spread across the README

<sub>GPU optional · Needs Postgres (Harbor), OIDC issuer (Harbor deployment), S3-compatible storage (optional), Deepgram (optional), ElevenLabs (optional), Exa (optional), Composio (optional) · Models: Ollama, LM Studio, Hosted models via API key · port 4272 · [Repo](https://github.com/rowboatlabs/rowboat) · [▶️ Demo ↗](https://spaces.rowboatlabs.com) · [🌐 Site ↗](https://www.rowboatlabs.com/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/rowboat/)</sub>

<a name="cowagent"></a>
### #&#8288;16 [cowagent](https://github.com/zhayujie/cowagent) <sub>score [86](../README.md#-how-we-rank "Score 86/100. Adoption: widely used (94) · Freshness: active (100) · Maintenance: healthy (94) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 49k · MIT · Jan 2027</sub>

**Agent assistant you chat with via web console, Telegram, Slack and more.**

CowAgent is a Python agent that plans tasks, runs built-in tools (file I/O, bash, browser, scheduler, web search) and MCP servers, and replies through the web console, Telegram, Slack, Discord, WeChat, Feishu, DingTalk, WeCom and QQ. It keeps three-tier memory with nightly distillation, a Markdown knowledge base, installable skills and multi-agent teams. Providers are set in the web console, with a Custom option for local models.

- **+** Many channels in one instance, including Telegram, Slack, Discord and Chinese IM platforms
- **+** Native MCP support via mcp.json (stdio, SSE) plus a skill marketplace
- **+** Three-tier memory with hybrid keyword and vector retrieval and a Markdown knowledge base
- **+** Chat, vision, image, ASR, TTS and embeddings can each route to a different provider
- **−** README warns agent mode uses substantially more tokens than regular chat
- **−** Local models only through a generic Custom provider, chat only
- **−** Server exposure needs web_host and web_password set manually
- **−** Hosted and enterprise options are tied to the vendor's LinkAI service

<sub>no GPU · Docker + Compose · Needs LLM provider API key or custom endpoint · Models: Claude, OpenAI, Gemini, DeepSeek, Qwen · port 9899 · [Repo](https://github.com/zhayujie/cowagent) · [📖 Docs ↗](https://docs.cowagent.ai/intro/index) · [🌐 Site ↗](https://cowagent.ai/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/cowagent/)</sub>

<a name="inbox-zero"></a>
### #&#8288;17 [inbox-zero](https://github.com/elie222/inbox-zero) <sub>score [86](../README.md#-how-we-rank "Score 86/100. Adoption: widely used (81) · Freshness: active (100) · Maintenance: fair (77) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 14k · custom license · Jan 2027</sub>

**AI assistant that sorts Gmail and Outlook, drafts replies, and files attachments.**

Inbox Zero runs against a Gmail or Outlook account to organize mail by plain-English rules, pre-draft replies in your style, and save attachments to Google Drive or OneDrive. It also has bulk unsubscribe and archive, cold email blocking, meeting briefs, and a Slack or Telegram chat interface. A separate email client (web and Electron desktop) is included; the iOS app is not open source.

- **+** Supports both Gmail and Outlook, with rules written in plain English
- **+** Chat control from Slack or Telegram
- **+** Local dev mode needs no OAuth credentials or AI API keys
- **+** Self-host setup wizard via npx CLI, plus Docker images per release
- **−** License is detected as NOASSERTION, so terms need manual checking
- **−** Real use needs your own Google or Microsoft OAuth setup
- **−** iOS app is closed source; Android app is an older React Native build
- **−** Needs PostgreSQL and Redis alongside the Next.js app

<sub>no GPU · Docker + Compose · Needs Docker, Node.js 24+, PostgreSQL, Redis, Gmail or Outlook OAuth app · port 3000 · [Repo](https://github.com/elie222/inbox-zero) · [📖 Docs ↗](https://docs.getinboxzero.com) · [🌐 Site ↗](https://www.getinboxzero.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/inbox-zero/)</sub>

<a name="obsidian-copilot"></a>
### #&#8288;18 [obsidian-copilot](https://github.com/logancyang/obsidian-copilot) <sub>score [86](../README.md#-how-we-rank "Score 86/100. Adoption: popular (68) · Freshness: active (100) · Maintenance: healthy (90) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 8.2k · AGPL-3.0 · Jan 2027</sub>

**Obsidian plugin that runs OpenCode, Claude Code and Codex agents on your vault.**

Copilot for Obsidian is a community plugin that adds an Agent chat to Obsidian, backed by OpenCode (downloaded and managed by the plugin), an existing Claude Code install, or Codex via the codex-acp adapter. Agents can read notes, use tools and create files with permissions you control. It also provides Projects, shared Skills, custom Commands, Quick Ask and Quick Chat, with models from Copilot-hosted plans, your own provider keys, or local endpoints.

- **+** Works with Claude Code, Codex or OpenCode using your existing logins, no Copilot plan required
- **+** BYOK supports cloud, local and OpenAI-compatible providers; keys go in the Obsidian Keychain, not data.json
- **+** Skills, Commands and Projects are shared across the installed agents
- **+** Quick Chat, Quick Ask and custom Commands also work on mobile
- **−** Agent mode is desktop-only because backends run as local processes
- **−** Multi-agent requests and hosted models need a paid Plus license
- **−** Backend for hosted features is closed source; hosted requests go to Brevilabs
- **−** Runs only inside Obsidian, so it is not usable standalone

<sub>GPU optional · Needs Obsidian, OpenCode, Claude Code or Codex (via @agentclientprotocol/codex-acp) · Models: OpenCode-reported models, Claude Code, Codex, OpenAI-compatible providers, local models · [Repo](https://github.com/logancyang/obsidian-copilot) · [📖 Docs ↗](https://github.com/logancyang/obsidian-copilot/blob/master/docs/index.md) · [🌐 Site ↗](https://www.obsidiancopilot.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/obsidian-copilot/)</sub>

<a name="qm"></a>
### #&#8288;19 [qm](https://github.com/yc-software/qm) <sub>score [85](../README.md#-how-we-rank "Score 85/100. Adoption: widely used (84) · Freshness: active (100) · Maintenance: fair (73) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 17k · MIT · Jan 2027</sub>

**Team agent harness for Slack and web with per-scope sandboxes.**

QM is a self-hosted agent for teams, reachable from Slack and a web UI. Each person and each room gets its own scoped memory, files, permissions, crons and durable sandbox, while a Postgres-backed core handles identity, policy and scheduling. The agent loop is Pi, which can use models from many providers, and deployment is driven by a `qm` CLI into your own cloud account.

- **+** Per-person and per-room scopes isolate memory, files, keychain view and sandbox
- **+** Org-wide security postures (Strict, Auto, Dangerous) plus audit log and command policy rules
- **+** Runs crons, watches and inbound webhooks while users are away
- **+** Not tied to one model vendor; admins choose which models are available
- **−** Requires Postgres and cloud infrastructure; deployment is multi-step via the qm CLI
- **−** Upstream accepts contributions only as written proposals in adrs/, not code
- **−** Command policy ships with no rules; operators must write their own
- **−** Needs Node 24.15+ and a separate deployment repository per organization

<sub>Docker · Needs Postgres, Node 24.15+, Slack (optional), Cloud account (Fly or AWS target) · Models: Multiple providers via Pi, Model gateway routing · [Repo](https://github.com/yc-software/qm) · [📖 Docs ↗](https://labs.ycombinator.com/qm/) · [🌐 Site ↗](https://labs.ycombinator.com/qm/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/qm/)</sub>

<a name="octop"></a>
### #&#8288;20 [octop](https://github.com/tencentcloud/octop) <sub>score [84](../README.md#-how-we-rank "Score 84/100. Adoption: widely used (82) · Freshness: active (100) · Maintenance: healthy (89) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 14k · MIT · Dec 2026</sub>

**Self-hosted multi-user assistant with per-user agents, IM channels and web dashboard.**

Octop runs as a single Python process (FastAPI) serving a web dashboard, CLI, cron jobs and IM channels such as Feishu, DingTalk, WeChat, Telegram, Discord and Slack. Each user gets multiple agents with their own workspace, memory and providers, plus knowledge-base RAG, MCP/OAuth connectors, browser automation and ACP delegation to coding agents. State is in SQLite by default, with PostgreSQL optional.

- **+** One `octop run` process serves dashboard, CLI, IM channels and cron; SQLite by default
- **+** Many IM channels: Feishu, DingTalk, WeCom, WeChat, Telegram, Discord, Slack, WhatsApp
- **+** JWT multi-user isolation with admin role, tool approval and shell command guardrails
- **+** Workspace backends: local disk, Docker sandbox, PostgreSQL, COS/S3; Helm chart for replicas
- **−** AgentTeams and managed agents are Beta; cloud-edge and mobile are closed beta
- **−** Desktop control, OCR and local embedding need the `-full` Docker image
- **−** Several features depend on Tencent services, such as connectors and the octop.cloud marketplace
- **−** Version tag is beta (1.0.3b8); self-evolution and projects are still unshipped

<sub>GPU optional · Docker + Compose · Needs SQLite (default), PostgreSQL (optional), Chromium (optional, browser automation), Docker (optional) · Models: Provider-configured models per agent, Local ONNX embedding models (optional) · port 8088 · [Repo](https://github.com/tencentcloud/octop) · [🌐 Site ↗](https://octop.cloud) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/octop/)</sub>

<a name="osaurus"></a>
### #&#8288;21 [osaurus](https://github.com/osaurus-ai/osaurus) <sub>score [84](../README.md#-how-we-rank "Score 84/100. Adoption: popular (70) · Freshness: active (100) · Maintenance: healthy (86) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 8.4k · MIT · Jan 2027</sub>

**Local-first Mac assistant with agents, memory and an OpenAI-compatible server.**

Osaurus is a macOS app for Apple Silicon, written in Swift. It runs local MLX models, Apple Foundation Models or cloud providers behind an Orchestrator agent that delegates to per-app agents (Calendar, Mail, web, folders), saved workflows and an isolated Linux VM sandbox. It also serves OpenAI, Anthropic, Ollama and Open Responses endpoints on port 1337, and works as an MCP server and client.

- **+** Agents, memory and tools persist when you switch between local and cloud models
- **+** Serves OpenAI, Anthropic, Ollama and Responses APIs locally on port 1337
- **+** Native tools for Calendar, Mail, Notes, Messages; channels for Discord, Slack, Telegram
- **+** On-device privacy filter swaps names and secrets for placeholders before cloud sends
- **−** macOS on Apple Silicon only; no Linux or Windows builds
- **−** Sandbox VM and Apple Foundation Models require macOS 26+
- **−** Anonymous analytics and Sentry crash reports are on by default in release builds
- **−** Local data is stored plaintext by default; SQLCipher encryption is opt-in

<sub>GPU optional · Needs macOS 15.5+, Apple Silicon, Xcode 26+ and Git LFS (source builds) · Models: MLX, Apple Foundation Models, OpenAI, Anthropic, Gemini · port 1337 · [Repo](https://github.com/osaurus-ai/osaurus) · [📖 Docs ↗](https://docs.osaurus.ai) · [🌐 Site ↗](https://osaurus.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/osaurus/)</sub>

<a name="openbiliclaw"></a>
### #&#8288;22 [openbiliclaw](https://github.com/whiteguo233/openbiliclaw) <sub>score [84](../README.md#-how-we-rank "Score 84/100. Adoption: popular (53) · Freshness: active (100) · Maintenance: healthy (97) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.0k · MIT · Jan 2027</sub>

**Personal agent that recommends content across websites and feeds.**

OpenBiliClaw builds an editable interest profile from browsing activity, feedback, and chat. It ranks content from 14 built-in platforms, including Bilibili, YouTube, and Reddit, plus custom websites and feeds, and explains each recommendation. The profile and history stay in local SQLite by default.

- **+** Accepts RSS, Atom, JSON Feed, and website URLs as subscriptions through chat
- **+** Offers hosted SiliconFlow Qwen models without requiring a personal API key
- **+** Supports local BGE-M3 embeddings through Ollama on CPU
- **−** Only Bilibili is enabled by default
- **−** Importing YouTube watch history requires the browser extension and a signed-in session
- **−** Managed collection from dynamic websites runs on macOS or Windows Beta

<sub>Docker + Compose · Needs Browser extension for signed-in sources, Python 3.11+ and Git for scripted installation · Models: SiliconFlow Qwen3-8B and Qwen3.5-4B, OpenAI, Anthropic Claude, Google Gemini, DeepSeek · port 8420 · [Repo](https://github.com/whiteguo233/openbiliclaw) · [📖 Docs ↗](https://github.com/whiteguo233/OpenBiliClaw/blob/9286f33d79432e188e7e01c2a13d68ac9b155390/docs/docker-deployment.md) · [🌐 Site ↗](https://whiteguo233.github.io/OpenBiliClaw/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/openbiliclaw/)</sub>

<a name="qwenpaw"></a>
### #&#8288;23 [QwenPaw](https://github.com/agentscope-ai/qwenpaw) <sub>score [83](../README.md#-how-we-rank "Score 83/100. Adoption: widely used (93) · Freshness: active (100) · Maintenance: healthy (85) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 39k · Apache-2.0 · Dec 2026</sub>

**Self-hosted personal AI assistant with memory, skills, and many chat channels.**

QwenPaw is a Python assistant you run yourself, with a web Console on port 8088. It keeps three-layer memory (via ReMe), runs skills, plugins and MCP tools, and answers through DingTalk, Lark, WeChat, Discord, Telegram, iMessage and QQ. It works with a built-in local runtime, Ollama, LM Studio or 14+ cloud providers, and includes sandbox and tool-guard protections.

- **+** One instance serves DingTalk, Lark, WeChat, Discord, Telegram, iMessage and QQ
- **+** Runs with built-in local runtime, Ollama, LM Studio or 14+ cloud providers
- **+** Includes Tool Guard, File Guard, Skill Scanner and a kernel-level sandbox
- **+** Install via pip, script, Docker, or a Tauri desktop app for Windows and macOS
- **−** Desktop app is Beta and the macOS build is not notarized
- **−** Requires Python >= 3.11 and < 3.14 for pip install
- **−** Many bundled subsystems (Hub, Mail, Creator, Data) add surface area to learn

<sub>GPU optional · Docker + Compose · Needs Python 3.11-3.13, Docker (optional), Ollama or LM Studio (optional) · Models: QwenPaw-Flash (2B/4B/9B/35B-A3B/27B), Ollama, LM Studio, 14+ cloud providers · port 8088 · [Repo](https://github.com/agentscope-ai/qwenpaw) · [▶️ Demo ↗](https://platform.agentscope.io/) · [📖 Docs ↗](https://qwenpaw.agentscope.io/docs/channels) · [🌐 Site ↗](https://qwenpaw.agentscope.io/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/qwenpaw/)</sub>

<a name="mika"></a>
### #&#8288;24 [mika](https://github.com/wangzan101/mika) <sub>score [83](../README.md#-how-we-rank "Score 83/100. Adoption: popular (78) · Freshness: active (100) · Maintenance: healthy (98) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 12k · Apache-2.0 · Jan 2027</sub>

**Android assistant that operates phone apps and the web from one sentence.**

Mika is a Kotlin Android app that takes a plain-language request and carries it out across other apps and a built-in browser. It reads the screen like a person and works on a hidden background screen, so the main display stays usable. There is no Mika server: requests go to the model provider you configure with an API key or account sign-in.

- **+** Drives any app by reading the screen, with no per-app integration or app APIs
- **+** Runs on a hidden background screen while you keep using the phone
- **+** Many provider presets plus a Custom endpoint, including Ollama and LM Studio
- **+** Ask mode confirms before payments; schedules, memory and learned skills included
- **−** Android only; phone control needs Android 12+, 14+ recommended
- **−** Phone control needs wireless debugging pairing, which can switch off on Wi-Fi change or reboot
- **−** Built-in app and website knowledge is written in Chinese
- **−** Linux sandbox for Python, Node and shell works only on arm64 devices

<sub>no GPU · Needs Android 11+ (12+ for phone control), Model provider API key or account sign-in, Wireless debugging pairing for app control · Models: OpenAI, Anthropic, Gemini, xAI, Mistral · [Repo](https://github.com/wangzan101/mika) · [📖 Docs ↗](https://github.com/wangzan101/Mika/blob/main/docs/README.en.md) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/mika/)</sub>

<a name="ds-bot"></a>
### #&#8288;25 [ds-bot](https://github.com/fei2411/ds-bot) <sub>score [83](../README.md#-how-we-rank "Score 83/100. Adoption: popular (76) · Freshness: active (100) · Maintenance: healthy (91) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 11k · Apache-2.0 · Dec 2026</sub>

**Desktop app and DeepSeek Harness plugin for bots that collaborate in group chats.**

DS Bot is a desktop app and a plugin for DeepSeek Harness (DSH) for creating multiple bots, each with its own memory and model. Bots work together in group chats led by an admin bot, hand off tasks with @mentions, and can use MCP servers, connectors, local coding-agent CLIs, Office files and IM apps. It is a community project, not an official DeepSeek product.

- **+** Group chats with admin bot, @ handoffs, per-group memory and staged goals
- **+** Links bots to Telegram, WeChat, Feishu, DingTalk, WeCom, QQ, Discord, Slack with no open port
- **+** Data stays in the local DSH home folder; connector credentials never reach a bot
- **+** Installers for Windows, macOS, Linux, plus a DSH plugin and Docker image
- **−** Windows installer is unsigned and can be blocked by SmartScreen or Smart App Control
- **−** Labeled v0.3 preview
- **−** Built on DSH; the README names DeepSeek as the main model provider
- **−** Docker image is configured for linux/amd64 only; old-glibc systems must use Docker

<sub>no GPU · Docker + Compose · Needs DeepSeek Harness (bundled in desktop app), DeepSeek account or API key, Node.js 22.19+ (source run or DSH Web only) · Models: DeepSeek, Claude Code, Codex CLI, OpenCode and other ACP agents via Local agents · [Repo](https://github.com/fei2411/ds-bot) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/ds-bot/)</sub>

<a name="sellbird"></a>
### #&#8288;26 [sellbird](https://github.com/ethanplusai/sellbird) <sub>score [82](../README.md#-how-we-rank "Score 82/100. Adoption: widely used (80) · Freshness: active (100) · Maintenance: fair (79) · Agent-ready: minimal (40) (each out of 100, weighted). Click for how we rank.") · ⭐ 13k · AGPL-3.0 · Dec 2026</sub>

**Cold outreach pipeline that finds prospects, verifies emails, drafts and sends.**

Sellbird finds businesses matching your customer profile (OpenStreetMap or a paid source), reads their websites for buying signals, finds the decision maker and verifies one email address. It then drafts a short sequence, sends from Gmail, Microsoft 365 or SMTP, and drafts replies. Model calls go through the Claude Code CLI or Codex CLI on a subscription instead of an API key. Sends wait in an Outbox for approval unless autopilot is enabled.

- **+** Uses Claude Pro/Max or ChatGPT plan via CLI; no API key or per-token billing
- **+** Default approval gate plus a no-model pre-send check for merge tags, links and bad addresses
- **+** Can stop after verification and export a CSV for another sequencer
- **+** Signal detection reads company sites with plain HTTP requests, no model calls
- **−** Needs your own mailbox and warmup; README recommends a separate sending domain
- **−** Depends on a signed-in Claude Code or Codex CLI; subscription limits apply
- **−** AGPL-3.0 since 0.4.0; earlier Harvey releases were MIT
- **−** Docker is documented for Linux only; macOS needs Python 3.11+ installed

<sub>no GPU · Docker + Compose · Needs Claude Code CLI or Codex CLI, Gmail, Microsoft 365 or SMTP mailbox, Python 3.11+, SQLite database file · Models: Claude (via Claude Code CLI), ChatGPT plans (via Codex CLI) · port 5555 · [Repo](https://github.com/ethanplusai/sellbird) · [🌐 Site ↗](https://sellbird.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/sellbird/)</sub>

<a name="openexecutive"></a>
### #&#8288;27 [openexecutive](https://github.com/foreactlabs/openexecutive) <sub>score [82](../README.md#-how-we-rank "Score 82/100. Adoption: popular (62) · Freshness: active (100) · Maintenance: healthy (93) · Agent-ready: partly (55) (each out of 100, weighted). Click for how we rank.") · ⭐ 5.9k · Apache-2.0 · Dec 2026</sub>

**Executive assistant that drafts replies and routes approvals.**

Open Executive answers through its web app, Slack, Discord, Telegram and Google Chat. Nine specialist agents draw on company documents in ChromaDB and past decisions in SQLite. It drafts Gmail and Outlook replies, schedules follow-ups, and routes actions for approval based on rules such as spending limits.

- **+** Choose a different model for each specialist.
- **+** Route spending approvals to the teammate whose limit covers the amount.
- **+** Sync company knowledge from Google Drive, OneDrive, Confluence and Notion.
- **−** The scheduler requires a single API instance unless scheduler execution is gated.
- **−** Team or server use requires Google or SSO sign-in.
- **−** Built-in web search requires Claude. Other models need a search MCP server.
- **−** First boot downloads an embedding model of about 90 MB.

<sub>Docker + Compose · Needs Python 3.11+, Node.js 22.6+, uv · Models: Anthropic Claude, OpenRouter, Ollama, LM Studio, vLLM · port 3000 · [Repo](https://github.com/foreactlabs/openexecutive) · [📖 Docs ↗](https://github.com/ForeactLabs/OpenExecutive/blob/17b966036ec7ee8e865b37a362500da7320e0d0e/docs/deployment.md) · [🌐 Site ↗](https://openexecutive.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/openexecutive/)</sub>

<a name="anymodelbot"></a>
### #&#8288;28 [anymodelbot](https://github.com/modelflare-ai/anymodelbot) <sub>score [82](../README.md#-how-we-rank "Score 82/100. Adoption: popular (59) · Freshness: active (100) · Maintenance: healthy (87) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 5.4k · MIT · Dec 2026</sub>

**Multi-bot desktop assistant with memory, file access and chat-app channels.**

AnyModelBot is an Electron/Node.js app for Windows, macOS and Linux that runs several bots, each with its own persona, default model, workspace and Markdown memory. Bots chat in-app or via WeChat, Feishu, Telegram, Slack and Discord, read and write files, run commands in a sandbox, and ask before writing outside the workspace. Models come from the Modelflare gateway (pay per use) or direct official API keys.

- **+** Per-bot memory, persona and workspace, three permission levels, approval cards for outside writes
- **+** Connects to WeChat, Feishu, Telegram, Slack and Discord with shared account setup
- **+** Background tasks and scheduled rules with per-task budgets, quiet hours and daily message caps
- **+** Direct keys for OpenAI, Anthropic, Gemini, xAI, DeepSeek, Kimi, GLM, Qwen, MiniMax, Mistral
- **−** Default model route goes through hosted Modelflare, which keeps request logs
- **−** Image and video generation only work through Modelflare, not direct API keys
- **−** Chat channels handle one-to-one chats only; group chat exists only inside the app
- **−** Rules do not run while the computer is off; macOS computer use is Beta

<sub>no GPU · Docker · Needs Modelflare account or official provider API keys, Node.js 22.13+ and Go 1.26.8+ (source builds only), Python 3.10+ and FFmpeg (video studio bot only) · Models: Modelflare-hosted models, OpenAI, Anthropic, Google Gemini, xAI · port 3600 · [Repo](https://github.com/modelflare-ai/anymodelbot) · [📖 Docs ↗](https://github.com/modelflare-ai/AnyModelBot/blob/master/docs/development.md) · [🌐 Site ↗](https://anymodel.bot/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/anymodelbot/)</sub>

<a name="khoj"></a>
### #&#8288;29 [Khoj](https://github.com/khoj-ai/khoj) <sub>score [81](../README.md#-how-we-rank "Score 81/100. Adoption: widely used (92) · Freshness: active (100) · Maintenance: fair (79) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 39k · AGPL-3.0 · Dec 2026</sub>

**Personal assistant that chats with your documents and the web.**

Khoj answers questions from the web and your files (PDF, Markdown, org-mode, Word, Notion, images) using local or hosted LLMs such as llama3, qwen, gemma, mistral, GPT, Claude, Gemini and DeepSeek. It is reachable from a browser, Obsidian, Emacs, desktop and phone apps and WhatsApp, supports custom agents with their own knowledge and tools, and runs scheduled automations that deliver newsletters by email.

- **+** Clients for browser, Obsidian, Emacs, desktop, phone and WhatsApp
- **+** Reads PDF, Markdown, org-mode, Word, Notion and image files
- **+** Hosted instance at app.khoj.dev to try before self-hosting
- **+** Custom agents with their own knowledge, persona, model and tools
- **−** AGPL-3.0 license
- **−** README gives no hardware requirements or ports; setup lives entirely in the docs
- **−** Maintainers now promote a newer project, Pipali, at the top of the README
- **−** Enterprise and cloud tiers exist; feature parity with self-hosting is not stated

<sub>Docker + Compose · Compose runs PostgreSQL, SearXNG · Models: llama3, qwen, gemma, mistral, OpenAI GPT · [Repo](https://github.com/khoj-ai/khoj) · [▶️ Demo ↗](https://app.khoj.dev) · [📖 Docs ↗](https://docs.khoj.dev) · [🌐 Site ↗](https://khoj.dev) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/khoj/)</sub>

<a name="nod"></a>
### #&#8288;30 [nod](https://github.com/n8n-io/nod) <sub>score [80](../README.md#-how-we-rank "Score 80/100. Adoption: popular (69) · Freshness: active (100) · Maintenance: healthy (82) · Agent-ready: minimal (45) (each out of 100, weighted). Click for how we rank.") · ⭐ 8.3k · Apache-2.0 · Dec 2026</sub>

**Personal agent with its own browser and Linux workspace that asks before acting.**

Nod is a desktop and self-hostable agent that runs errands across Gmail, Calendar, Slack, Notion and real websites, using a sandboxed Linux workspace and a Chromium container. A server-side trust check reviews app actions and state-changing web steps against your request and rules, and anything uncovered waits for your approval. It keeps editable memory, runs scheduled tasks, and is reachable from the app, Telegram or WhatsApp. It is labeled a research preview.

- **+** Server-side trust check; actions it does not cover wait for user approval
- **+** Vault enters passwords and cards on sites without exposing them to the model
- **+** Memory notes are visible and editable, each linked to its source message
- **+** 20+ model providers, including OpenAI, Anthropic, Gemini, Bedrock and your own server
- **−** Labeled research preview; Windows and Linux builds are previews
- **−** Safety check is a model's judgement; Claude Haiku 5.5 let 8 unsafe actions through in tests
- **−** Schedules only run while the host is on; hosted version is not available yet
- **−** App connections use an n8n-hosted service by default; usage data sharing is on by default

<sub>no GPU · Docker + Compose · Needs Docker, PostgreSQL, Node.js 24.21+ (from source), Chromium container, Composio · Models: OpenAI, Anthropic, Gemini, OpenRouter, Bedrock · [Repo](https://github.com/n8n-io/nod) · [📖 Docs ↗](https://nod.n8n.io/docs/) · [🌐 Site ↗](https://nod.n8n.io) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/nod/)</sub>

<a name="linger"></a>
### #&#8288;31 [linger](https://github.com/simplexai-labs/linger) <sub>score [80](../README.md#-how-we-rank "Score 80/100. Adoption: popular (67) · Freshness: active (100) · Maintenance: healthy (90) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 7.6k · custom license · Dec 2026</sub>

**Personal agent with wiki memory that runs local MoE models on consumer GPUs.**

Linger is a personal agent that reads your mail, calendar, Slack and meetings, files them nightly into a wiki, and messages you proactively when something needs attention. Models run locally through the PolyStrata MoE engine, which keeps hot experts on the GPU and the rest in RAM or on SSD. It ships as a desktop app (beta) for macOS, Windows and Linux, or as a Docker Compose server.

- **+** Hardware-aware installer picks and verifies a local model that fits your GPU and RAM
- **+** Nightly wiki memory shared across agents; README reports 95% on LoCoMo
- **+** Proactive mode watches inbox, calendar and Slack, and learns notification rules from replies
- **+** Can use Claude Code, Codex or Pi on local models or your existing subscription
- **−** Desktop app is beta; unsigned Windows installer triggers SmartScreen warnings
- **−** No desktop package for Intel Macs; Docker Compose is the only route
- **−** The 125B headline needs a 12 GB GPU plus 64 GB of RAM
- **−** License is reported as NOASSERTION, so terms need checking before use

<sub>RAM ≥ 64 GB · GPU optional · Docker + Compose · Needs Docker Compose (server option, 5 GiB VM memory), PolyStrata, llama.cpp · Models: GGUF, Qwen3.8-Flash-Next, Qwen3.6-35B-A3B, Gemma 4 26B-A4B, Claude Code · port 3000 · [Repo](https://github.com/simplexai-labs/linger) · [📖 Docs ↗](https://docs.heylinger.com/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/linger/)</sub>

<a name="trendradar"></a>
### #&#8288;32 [trendradar](https://github.com/sansan0/trendradar) <sub>score [78](../README.md#-how-we-rank "Score 78/100. Adoption: widely used (97) · Freshness: active (100) · Maintenance: fair (64) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 65k · GPL-3.0 · Dec 2026</sub>

**Aggregates trending news and RSS, filters it, pushes digests to chat apps.**

TrendRadar pulls hot-list data from Chinese platforms (via the newsnow API) and RSS feeds. It filters items by keywords or AI-scored interest descriptions, then pushes digests to WeChat Work, Telegram, DingTalk, Feishu, email, ntfy, Bark, Slack or a webhook. AI analysis and translation go through LiteLLM, and a separate MCP server exposes the data to AI clients.

- **+** Nine push channels, with long messages split to each channel's byte limit
- **+** LiteLLM integration supports 100+ providers, with retries and fallback models
- **+** Timeline scheduling with presets, plus a browser-based visual config editor
- **+** Separate MCP server lets AI clients search news and read articles
- **−** Hot-list data depends on the third-party newsnow API unless self-hosted
- **−** Main README and docs are in Chinese; English README is separate
- **−** GPL-3.0 license restricts reuse in closed-source derivatives
- **−** Platform sources are oriented toward Chinese-language sites

<sub>no GPU · Docker + Compose · Needs newsnow API, LLM API via LiteLLM (optional) · Models: LiteLLM providers (OpenAI, Anthropic, Gemini, DeepSeek) · [Repo](https://github.com/sansan0/trendradar) · [▶️ Demo ↗](https://sansan0.github.io/TrendRadar) · [📖 Docs ↗](https://trendradar.sandev.cc/zh/docs/quick-start/) · [🌐 Site ↗](https://trendradar.sandev.cc/zh/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/trendradar/)</sub>

<a name="moltis"></a>
### #&#8288;33 [Moltis](https://github.com/moltis-org/moltis) <sub>score [78](../README.md#-how-we-rank "Score 78/100. Adoption: known (44) · Freshness: active (100) · Maintenance: healthy (87) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.0k · MIT · Dec 2026</sub>

**Self-hosted personal agent server in Rust with chat channels and sandboxing.**

Moltis is a single Rust binary that runs a persistent agent server. It connects LLM providers to a web UI and chat channels (Telegram, Signal, Discord, Slack, Teams, Matrix, Nostr), keeps sessions and memory in SQLite, and runs commands in Docker, Podman or Apple Container sandboxes. It also has voice I/O, cron scheduling, MCP servers and a skill system.

- **+** Single Rust binary with no Node.js or Python runtime; lightweight feature flag for Raspberry Pi
- **+** Commands run in per-session containers (Docker, Podman, Apple Container), not on the host
- **+** Many channels built in: Telegram, Signal, Discord, Slack, Teams, Matrix, Nostr, WhatsApp, web PWA
- **+** Password, passkey and API key auth, plus an encrypted vault for secrets
- **−** Large codebase (~270K lines, 59 crates) despite the auditability claim
- **−** Source build needs just and Node.js for Tailwind CSS
- **−** Docker example mounts the host Docker socket, which widens container privileges
- **−** README names few providers (Codex, Copilot, Local); full list unknown

<sub>no GPU · Docker + Compose · Needs Docker, Podman or Apple Container (sandbox), just and Node.js (source build only) · Models: OpenAI Codex, GitHub Copilot, Local models · port 13131 · [Repo](https://github.com/moltis-org/moltis) · [📖 Docs ↗](https://docs.moltis.org) · [🌐 Site ↗](https://moltis.org) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/moltis/)</sub>

<a name="poki"></a>
### #&#8288;34 [poki](https://github.com/josssphzhou/poki) <sub>score [77](../README.md#-how-we-rank "Score 77/100. Adoption: known (43) · Freshness: active (100) · Maintenance: healthy (90) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.0k · AGPL-3.0 · Dec 2026</sub>

**iPhone agent that taps, types and scrolls real apps with your own model account.**

Poki is a Swift iOS app that reads the iPhone screen and operates other apps by tapping, typing and scrolling, driven by a model account you supply (ChatGPT Plus/Pro sign-in or an API key). It is installed once over USB from a Mac or Windows PC, then runs standalone on the phone. Payments, deletions and Wallet actions always pause for user confirmation.

- **+** Runs standalone on the iPhone after a one-time USB install from Mac or Windows
- **+** Supports Anthropic, OpenAI, Gemini, DeepSeek, OpenRouter, OpenCode Go and OpenAI-compatible servers
- **+** Payments, deletions and Wallet actions always stop for user confirmation
- **+** Triggers via chat, Action Button, Siri or saved skills, with Dynamic Island progress
- **−** Install needs a computer, USB cable, Developer Mode and Automation Mode enabled
- **−** Needs an external connection routing 10.7.0.1 to the phone, such as LocalDevVPN
- **−** Free Apple Account signatures last 7 days and need renewal
- **−** Requires iOS 18 or later; no Android support

<sub>no GPU · Docker · Needs iPhone with iOS 18+, Mac (macOS 14+) or Windows x64 PC for install, USB data cable, Apple Account, LocalDevVPN, Karing or Shadowrocket, Model account or API key · Models: ChatGPT Plus/Pro, Anthropic, OpenAI, Gemini, DeepSeek · [Repo](https://github.com/josssphzhou/poki) · [📖 Docs ↗](https://github.com/JosssphZhou/poki/blob/main/docs/iphone-guide.md) · [🌐 Site ↗](https://poki.bot) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/poki/)</sub>

<a name="openagent"></a>
### #&#8288;35 [openagent](https://github.com/the-open-agent/openagent) <sub>score [76](../README.md#-how-we-rank "Score 76/100. Adoption: popular (61) · Freshness: active (100) · Maintenance: healthy (80) · Agent-ready: minimal (40) (each out of 100, weighted). Click for how we rank.") · ⭐ 5.8k · Apache-2.0 · Dec 2026</sub>

**Self-hosted AI assistant with RAG, browser-use agents and MCP tools.**

OpenAgent is a Go application that combines a chat front-end, a document knowledge base and agent loops in one service. Agents can drive a browser, run shell commands, edit Office files, search the web and call MCP servers (SSE, Stdio, StreamableHTTP). It connects to 30+ model providers and adds SSO, multi-tenancy, audit logs and a BPMN-style workflow editor.

- **+** Ships as a single binary; native Windows support without WSL or Docker
- **+** 30+ model providers including Ollama, switchable per conversation
- **+** Agent tool calls show arguments and return values step by step
- **+** Built-in SSO (OIDC, OAuth2, LDAP, SAML), multi-tenancy, audit logs and usage tracking
- **−** Shell and browser tools run from the agent loop; sandboxing is not described
- **−** Broad scope (RAG, workflows, admin, media) makes it heavier than a focused assistant
- **−** No chat-app integrations such as Telegram or Discord are listed

<sub>no GPU · Docker + Compose · Compose runs MySQL · Models: OpenAI, Azure OpenAI, Anthropic Claude, Google Gemini, DeepSeek · port 14000 · [Repo](https://github.com/the-open-agent/openagent) · [▶️ Demo ↗](https://demo.openagentai.org) · [📖 Docs ↗](https://www.openagentai.org) · [🌐 Site ↗](https://www.openagentai.org) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/openagent/)</sub>

<a name="ai-chatbot-framework"></a>
### #&#8288;36 [ai-chatbot-framework](https://github.com/alfredfrancis/ai-chatbot-framework) <sub>score [76](../README.md#-how-we-rank "Score 76/100. Adoption: known (33) · Freshness: active (100) · Maintenance: healthy (96) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.2k · MIT · Dec 2026</sub>

**Self-hosted multi-user agent with a per-user Docker sandbox, memory and skills.**

Version 2 rebuilds the project from an intent/entity NLU chatbot builder into a team agent. Each user gets a Docker sandbox with a persistent /workspace where the agent runs read, write, edit and bash tools, plus sub-agents, file-based memory, Agent Skills, MCP connections, personal apps and scheduled tasks. Models come through LangChain providers (Claude by default, OpenAI, Ollama, vLLM and others), backed by PostgreSQL and Redis behind Caddy.

- **+** One sandbox per user with persistent /workspace, resource limits and gVisor in the production stack
- **+** Stateless app processes scale with docker compose --scale, using Redis and PostgreSQL
- **+** Any LangChain chat provider, per-user API keys, and per-task model choice including local llama.cpp
- **+** Speaks Agent Client Protocol over WebSocket; OpenTelemetry traces and metrics available
- **−** Production setup needs host prep: gVisor, user-namespace remapping and a sandbox egress firewall
- **−** Version 2 drops the old NLU intent/entity builder; it survives only in git history
- **−** Last release is 2025-02-03, well behind recent commits
- **−** Multi-machine deployment needs shared storage at the same data path on every host

<sub>no GPU · Docker + Compose · Needs Docker, PostgreSQL, Redis, Caddy, gVisor (production) · Models: Anthropic Claude, OpenAI, Ollama, OpenRouter, vLLM · port 5173 · [Repo](https://github.com/alfredfrancis/ai-chatbot-framework) · [📖 Docs ↗](https://github.com/alfredfrancis/ai-chatbot-framework/blob/master/docs/architecture.md) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/ai-chatbot-framework/)</sub>

<a name="nanomuse"></a>
### #&#8288;37 [nanomuse](https://github.com/nano-muse/nanomuse) <sub>score [75](../README.md#-how-we-rank "Score 75/100. Adoption: popular (58) · Freshness: active (100) · Maintenance: fair (70) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 5.2k · GPL-3.0 · Jan 2027</sub>

**Personal agent for phone, desktop and web with a self-hostable relay.**

nanoMuse is a personal agent that runs on Android, iPhone/iPad, macOS, Windows, Linux and the web under one account. Each device runs its own agent with a shell, browser, MCP servers and skills, and devices can hand tasks to each other through a relay you can host yourself. It asks before irreversible actions, runs scheduled routines, and keeps memory as editable Markdown files.

- **+** Apps for Android, iOS, macOS, Windows, Linux and web share one account
- **+** Cross-device tasks: '@Mac ...' from the phone runs on the PC, approvals return to you
- **+** Memory and persona are Markdown files you can read and edit
- **+** 28 model providers or ChatGPT, Claude, Kimi plans; relay is self-hostable
- **−** Screen-control 'Hands' are not available on iOS
- **−** Default setup uses the community relay; conversation text passes through it unless self-hosted
- **−** macOS build is not notarised; Windows build needs a 'Run anyway' click
- **−** iOS app is a TestFlight beta; project first released September 2026

<sub>no GPU · Docker + Compose · Needs Model provider API key or relay allowance, Docker (for self-hosted relay or web app) · Models: Bailian, OpenRouter, OpenAI, Gemini, DeepSeek · [Repo](https://github.com/nano-muse/nanomuse) · [▶️ Demo ↗](https://demo.nanomuse.dev/) · [📖 Docs ↗](https://nanomuse.cn/docs/) · [🌐 Site ↗](https://nanomuse.cn/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/nanomuse/)</sub>

<a name="andee"></a>
### #&#8288;38 [andee](https://github.com/kuafuai/andee) <sub>score [74](../README.md#-how-we-rank "Score 74/100. Adoption: popular (52) · Freshness: active (100) · Maintenance: healthy (81) · Agent-ready: minimal (40) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.8k · custom license · Dec 2026</sub>

**Agent that operates Android phones and Macs by reading the screen and tapping.**

Andee is a Kotlin personal agent for Android and macOS 14+ that operates any app by reading the screen and tapping or typing. It keeps an on-device notebook as memory, can act unprompted with an off switch, and hands long jobs to a DeepSeek Harness agent on the Mac. Model and voice keys come from CodeFlying or your own on-device configuration.

- **+** Drives any Android app via Accessibility, no per-app integration, no root or custom ROM
- **+** Memory notebook stays on device; every entry can be read and deleted
- **+** Whole agent loop, including vault and confirmation rules, is in the repository
- **+** No analytics SDK; only an update check reaches the maintainers
- **−** Custom Apache-2.0 plus conditions: no multi-tenant SaaS, white-labelling or embedding
- **−** Debug WebSocket server binds 0.0.0.0:9008 with no client authentication
- **−** No guardrail on financial taps; only Android FLAG_SECURE blocks transfers
- **−** Phone-to-Mac helper handoff untested on a device; pre-1.0 (v0.16.0)

<sub>no GPU · Needs CodeFlying backend or own model and voice API keys, Volcengine or Google speech provider, DeepSeek Harness (for long jobs on Mac), Android Accessibility and Overlay permissions · Models: User-configured remote model endpoint, CodeFlying hosted models · [Repo](https://github.com/kuafuai/andee) · [📖 Docs ↗](https://github.com/kuafuai/andee/blob/main/docs/getting-started.md) · [🌐 Site ↗](https://www.codeflying.app/andee) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/andee/)</sub>

<a name="py-xiaozhi"></a>
### #&#8288;39 [py-xiaozhi](https://github.com/huangjunsen0406/py-xiaozhi) <sub>score [74](../README.md#-how-we-rank "Score 74/100. Adoption: known (49) · Freshness: active (100) · Maintenance: healthy (98) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.6k · MIT · Dec 2026</sub>

**Python voice client for Xiaozhi AI servers with MCP tools and GPIO.**

py-xiaozhi is an async Python client for the Xiaozhi voice assistant protocol. It streams Opus audio over WebSocket or MQTT, runs offline wake-word detection with Sherpa-ONNX, and exposes an MCP tool server (music, camera, screenshot, apps, weather, volume). It runs with a PySide6 GUI, a Textual TUI, or a GPIO mode on boards such as Raspberry Pi.

- **+** Three front ends: PySide6/QML GUI, Textual TUI, and GPIO for headless boards
- **+** Offline wake word via Sherpa-ONNX with custom keywords
- **+** Runs on Windows, macOS, Linux, and ARM boards (Raspberry Pi, RDK, Jetson Nano)
- **+** New MCP tools go in src/mcp/tools; plugin system and Protocol base class
- **−** Needs a Xiaozhi-compatible backend and internet; no local LLM is run
- **−** Python 3.10 to 3.12 only; GUI and TUI need separate extras
- **−** Docs are mostly in Chinese; main branch needs manual dependency reinstall
- **−** Built-in tools limited to music, camera, screenshot, apps, weather, volume

<sub>RAM ≥ 4 GB · no GPU · Needs Xiaozhi-compatible server (WebSocket or MQTT), Microphone and speaker, FFmpeg (wheel installs), Sherpa-ONNX models (wake word), OpenCV and camera (optional) · Models: Sherpa-ONNX (wake word), Opus audio codec · [Repo](https://github.com/huangjunsen0406/py-xiaozhi) · [▶️ Demo ↗](https://www.bilibili.com/video/BV1HmPjeSED2/#reply255921347937) · [📖 Docs ↗](https://huangjunsen0406.github.io/py-xiaozhi/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/py-xiaozhi/)</sub>

<a name="waku-agent"></a>
### #&#8288;40 [waku-agent](https://github.com/shenseanchen/waku-agent) <sub>score [74](../README.md#-how-we-rank "Score 74/100. Adoption: known (40) · Freshness: active (100) · Maintenance: healthy (80) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.6k · MIT · Dec 2026</sub>

**Personal AI assistant with persistent memory and chat integrations.**

Waku runs a Python assistant in the terminal or a browser dashboard on port 7777, with gateways for Telegram, Discord and WhatsApp. It stores semantic, episodic and procedural memory in one SQLite file and can wake on messages or timers, pausing actions for approval.

- **+** Keeps memory in one SQLite file across restarts.
- **+** Shows a trace for every turn in the local dashboard.
- **+** Runs offline evaluations without an API key.
- **+** Persists incoming events to disk before processing.
- **−** Free OpenRouter models are rate-limited.
- **−** The hosted Slack preview is invite-only.
- **−** Elastic License 2.0 bars offering the hosted platform as a service to others.

<sub>Needs Python, SQLite, Model provider API key · Models: Anthropic, OpenAI, Gemini, DeepSeek, MiniMax · port 7777 · [Repo](https://github.com/shenseanchen/waku-agent) · [▶️ Demo ↗](https://agent.waku.one) · [📖 Docs ↗](https://github.com/ShenSeanChen/waku-agent/blob/e016974cb6843c97a447bbadfb575b45827d3d3d/docs/getting-started.md) · [🌐 Site ↗](https://www.waku.one) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/waku-agent/)</sub>

<a name="brigade"></a>
### #&#8288;41 [brigade](https://github.com/spinabot/brigade) <sub>score [73](../README.md#-how-we-rank "Score 73/100. Adoption: popular (76) · Freshness: active (100) · Maintenance: fair (58) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 11k · MIT · Nov 2026</sub>

**Self-hosted crew of AI agents with shared memory, reachable from chat apps.**

Brigade is a Node/TypeScript gateway that runs multiple AI agents arranged in an org chart, with a shared long-term memory engine (Tideline), cron jobs, sub-agent delegation and 1,000+ app connectors via Composio. You reach it from a terminal TUI, WhatsApp, Telegram, Slack, Discord, iMessage or BlueBubbles. State lives under ~/.brigade/ on the filesystem, with an optional self-hosted Convex backend.

- **+** Six messaging channels plus a terminal TUI share one routing pipeline
- **+** Hybrid keyword and vector memory with origin scoping so peers' facts don't leak
- **+** Works with Anthropic, OpenAI, Gemini, Ollama or any OpenAI-compatible endpoint
- **+** Default filesystem storage under ~/.brigade/, no database required
- **−** Composio connectors need a separate PLATFORM API key from a third-party service
- **−** Terminal-first; no web UI is described in the README
- **−** Recommended install pipes a remote script into sh
- **−** Video rendering needs an extra optional engine (headless Chrome and FFmpeg)

<sub>no GPU · Needs Node.js 22.12+, Composio (optional), Convex (optional), Ollama (optional) · Models: Anthropic, OpenAI, Gemini, OpenRouter, Groq · port 7777 · [Repo](https://github.com/spinabot/brigade) · [🌐 Site ↗](https://brigade.spinabot.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/brigade/)</sub>

<a name="jev-chat-jarvis"></a>
### #&#8288;42 [jev-chat-jarvis](https://github.com/jev-chat/jev-chat-jarvis) <sub>score [73](../README.md#-how-we-rank "Score 73/100. Adoption: popular (71) · Freshness: active (100) · Maintenance: fair (72) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 8.8k · MIT · Oct 2026</sub>

**Chat reply assistant that judges intent and risk before drafting replies.**

Reads a conversation on screen, works out the other person's intent and the risk in the moment, then drafts and ranks replies that fill into the message box. The Android apps in this repo overlay WhatsApp, QQ, Feishu and X via the accessibility service. Separate repos cover Windows, macOS and an iOS keyboard. Requests go only to the model provider you configure with your own key.

- **+** Never sends messages itself; it only fills the input box
- **+** Requests go only to your configured provider with your own key; no vendor server
- **+** Covers Android, Windows, macOS and iOS, MIT-licensed
- **+** Drafts are checked against the intent and risk judgment and ranked
- **−** Use inside WhatsApp, QQ, Feishu or X may breach their terms and risk bans
- **−** Chinese Android edition needs an ARM64 phone; macOS build is Apple Silicon only
- **−** iOS keyboard has no App Store build; you must compile it in Xcode
- **−** Windows, macOS and iOS code live in other repos; data handling documented there

<sub>Needs Model provider API key (user-configured), Android accessibility service and overlay permission · Models: User-configured model provider via own API key, Local model on macOS · [Repo](https://github.com/jev-chat/jev-chat-jarvis) · [🌐 Site ↗](https://chatjevs.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/jev-chat-jarvis/)</sub>

<a name="opensquilla"></a>
### #&#8288;43 [opensquilla](https://github.com/tokenrhythm/opensquilla) <sub>score [72](../README.md#-how-we-rank "Score 72/100. Adoption: popular (65) · Freshness: active (100) · Maintenance: fair (76) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 7.1k · Apache-2.0 · Dec 2026</sub>

**Personal AI agent that routes each turn to the cheapest capable model.**

OpenSquilla is a Python agent that runs through a CLI, a Web UI, a desktop app and chat channels, all sharing one turn loop. An on-device router (SquillaRouter) sends each turn to the cheapest model that can handle it, and it adds persistent memory, a layered sandbox and built-in web search. It connects to 20+ LLM providers including OpenAI, Anthropic, Ollama, OpenRouter and Gemini.

- **+** Local model router picks a cheaper model per turn to cut token spend
- **+** Same turn loop for CLI, Web UI and chat channels
- **+** Supports 20+ providers, including Ollama for local models
- **+** Desktop installers for macOS and Windows, plus a uv-based terminal install
- **−** Usage statistics reporting is enabled by default and must be turned off
- **−** Router needs native libraries (libomp, VC++ runtime) on terminal installs, or it falls back
- **−** Source install needs Git LFS, Node.js 22.12+ and uv
- **−** Desktop installers cover only macOS Apple Silicon and Windows x64

<sub>no GPU · Docker + Compose · Needs Python 3.12+, uv, Git LFS (source install), Node.js 22.12+ (source install) · Models: OpenAI, Anthropic, OpenRouter, Ollama, DeepSeek · [Repo](https://github.com/tokenrhythm/opensquilla) · [🌐 Site ↗](https://opensquilla.ai/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/opensquilla/)</sub>

<a name="easel"></a>
### #&#8288;44 [easel](https://github.com/zju-real/easel) <sub>score [72](../README.md#-how-we-rank "Score 72/100. Adoption: popular (60) · Freshness: active (100) · Maintenance: fair (79) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 5.7k · Apache-2.0 · Dec 2026</sub>

**Social media content workbench for planning, creating and publishing posts.**

Easel is a Python and React workbench built on an OpenClaw agent. It keeps per-account profiles and runs 113 skills that discover trends, plan a content calendar, generate text, images, audio and video, then publish to ten platforms including Xiaohongshu, Douyin, Zhihu, Bilibili and X. Outputs are archived per project under outputs/, and post metrics feed back into the profile.

- **+** Covers discovery, planning, creation, publishing and metrics review in one workflow
- **+** Per-account profiles hold positioning, audience, preferences and long-term memory
- **+** Skills run real scripts and write artifacts to outputs/, organised per project
- **+** Manual-review publish path; EASEL_PUBLISH_MODE=manual disables auto-submit
- **−** Needs OpenClaw, Node.js 24.22.1+ (25.x incompatible), FFmpeg and Playwright Chromium
- **−** Browser auto-publishing to Xiaohongshu risks verification, rate limits or account restrictions
- **−** Windows full-chain skill and browser publishing support is still roadmap work
- **−** No Docker or compose setup; README and main docs are in Chinese

<sub>no GPU · Needs OpenClaw, Python 3.10+, Node.js 24.22.1+, FFmpeg, Playwright Chromium, LLM API key · Models: Anthropic, OpenAI, OpenAI-compatible, Anthropic-compatible · port 7860 · [Repo](https://github.com/zju-real/easel) · [📖 Docs ↗](https://github.com/ZJU-REAL/Easel/blob/main/docs/skill-function-mapping.md) · [🌐 Site ↗](https://zju-real.github.io/Easel/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/easel/)</sub>

<a name="cog-second-brain"></a>
### #&#8288;45 [cog-second-brain](https://github.com/huytieu/cog-second-brain) <sub>score [72](../README.md#-how-we-rank "Score 72/100. Adoption: niche (19) · Freshness: active (100) · Maintenance: healthy (93) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.6k · MIT · Dec 2026</sub>

**Markdown second brain operated by agent skills in Claude Code, Cursor and others.**

COG is a repo of 43 agent skills, plus 6 worker and 4 verifier agents, that operate on a folder of Markdown files meant to be opened in Obsidian and versioned with Git. Skills cover braindumps, daily news briefs, weekly reviews, meeting transcripts, PM documents (PRDs, user stories, release notes) and content publishing. It runs inside Claude Code, Antigravity, Cursor, Kiro, Gemini CLI, Codex, or any agent that reads AGENTS.md.

- **+** Plain .md files with Git history; no database required
- **+** Same skills exposed to several agents via pointer stubs and AGENTS.md
- **+** Update script keeps framework files apart from your notes and asks before overwriting
- **+** Read-only verifier agents check output against acceptance criteria, opt-in
- **−** Needs a separate AI agent and its paid API; COG ships no model or runtime
- **−** Full surface only on Claude Code and Antigravity; Kiro and Gemini CLI get 7 commands
- **−** Team skills depend on gh CLI and Linear, Slack, PostHog MCP integrations
- **−** Broad scope (PM, video, design, content) means many skills may go unused

<sub>no GPU · Needs Claude Code, Cursor, Gemini CLI, Codex or another markdown-reading agent, Git, Obsidian (optional), GitHub CLI (gh) for team skills, Linear, Slack, PostHog MCP (optional) · Models: Claude (Sonnet workers, Opus lead), Gemini via Gemini CLI, OpenAI Codex · [Repo](https://github.com/huytieu/cog-second-brain) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/cog-second-brain/)</sub>

<a name="ods"></a>
### #&#8288;46 [ods](https://github.com/osmantic/ods) <sub>score [71](../README.md#-how-we-rank "Score 71/100. Adoption: popular (70) · Freshness: active (100) · Maintenance: fair (53) · Agent-ready: minimal (40) (each out of 100, weighted). Click for how we rank.") · ⭐ 8.4k · Apache-2.0 · Dec 2026</sub>

**Installer that sets up a local AI server stack on Linux, macOS and Windows.**

ODS installs and wires together llama-server inference, Open WebUI, a control dashboard, LiteLLM, n8n, Qdrant, SearXNG, Whisper, Kokoro and ComfyUI. It detects the GPU, picks a model, and runs each service as an extension toggled with `ods enable`. Windows installs go through WSL2 and Docker Desktop; a cloud mode uses OpenAI, Anthropic or Together APIs instead of local inference.

- **+** Detects GPU and picks a model; bootstrap mode lets you chat while the full model downloads
- **+** Bundles inference, chat, voice, RAG, workflows and image generation, already wired together
- **+** Each service is an extension toggled with `ods enable`
- **+** Cloud mode (`--cloud`) runs the same stack without a local GPU
- **−** Installers pull current `main`, not a signed release; no release has reached the verified channel
- **−** Default install is piped `curl | bash`; Linux and macOS need Docker already running
- **−** Portal agent needs qualified Ubuntu, Debian 12 or macOS hosts; not the native PowerShell installer
- **−** Intel Arc on Linux is experimental; Windows needs 40 GB free disk and a restart

<sub>GPU optional · Needs Docker, Docker Desktop (macOS, Windows), WSL2 (Windows) · Models: GGUF, OpenAI API, Anthropic API, Together API · port 3000 · [Repo](https://github.com/osmantic/ods) · [▶️ Demo ↗](https://youtu.be/nO8xFNHX-HA) · [🌐 Site ↗](https://osmantic.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/ods/)</sub>

<a name="orkas"></a>
### #&#8288;47 [orkas](https://github.com/orkas-ai/orkas) <sub>score [71](../README.md#-how-we-rank "Score 71/100. Adoption: popular (60) · Freshness: active (100) · Maintenance: fair (76) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 5.6k · MIT · Dec 2026</sub>

**Desktop app where a Commander agent delegates to specialist and CLI agents.**

Orkas is a local-first Electron desktop app in which a Commander agent plans work and delegates it to 16 built-in specialists (research, video, office files, e-commerce) and to installed CLI agents: Claude Code, Codex, OpenCode, OpenClaw and Hermes-Agent. Projects hold goals, memory and files across conversations, with to-dos, auto-advance and scheduled automations. It runs from source on macOS, Windows or Linux.

- **+** Orchestrates Claude Code, Codex, OpenCode, OpenClaw and Hermes-Agent under one plan
- **+** Projects keep memory and files; to-dos, auto-advance and scheduled automations
- **+** Data stays on disk; model calls go direct to your provider or local endpoint
- **+** 16 bundled specialist agents plus a marketplace of 30+ more
- **−** Shared projects, cloud sync and web-app publishing only in the packaged app
- **−** Scheduled automations need the computer awake; missed runs catch up within 12 hours
- **−** Source first launch downloads Python, FFmpeg, whisper.cpp and a ~95 MB embedding model
- **−** Built-in Orkas model runs through a managed service and uses credits

<sub>no GPU · Needs Node 22.12+, Python 3 and C/C++ toolchain (native-module fallback), glibc 2.34+ on Linux · Models: Claude, OpenAI, Gemini, DeepSeek, Kimi · [Repo](https://github.com/orkas-ai/orkas) · [🌐 Site ↗](https://orkas.ai/?source=gh-orkas) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/orkas/)</sub>

<a name="openclaw-windows-node"></a>
### #&#8288;48 [openclaw-windows-node](https://github.com/openclaw/openclaw-windows-node) <sub>score [71](../README.md#-how-we-rank "Score 71/100. Adoption: known (34) · Freshness: active (100) · Maintenance: healthy (92) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.3k · MIT · Jan 2027</sub>

**Windows tray app that connects a PC to an OpenClaw gateway as an agent node.**

Native WinUI 3 companion for the OpenClaw gateway. It provides a tray flyout, workspace chat and a setup wizard that can install a local gateway in WSL. In Node mode it registers the PC and exposes selected capabilities (shell commands, browser control, camera, screen capture, TTS/STT) to agents, with shell commands run in a configurable sandbox.

- **+** Per-capability opt-in for shell, camera, screen, location, TTS and STT
- **+** system.run sandbox with Strict, Balanced, Open and Custom presets; no host fallback on failures
- **+** Setup wizard installs a local WSL gateway or connects to an existing one
- **+** Includes a local MCP server, winnode CLI and openclaw:// deep links
- **−** Useless without an OpenClaw gateway; it is only a companion client
- **−** Windows 10 20H2+ or Windows 11 only; no macOS or Linux build
- **−** Sandbox user-folder scope excludes projects outside the profile unless custom grants are added
- **−** Some capabilities need deliberate gateway allowlist edits and reapproval after policy changes

<sub>GPU optional · Needs OpenClaw gateway, WSL (for local gateway), WebView2, Microsoft.Mxc.Sdk · Models: Ollama (shared from Windows), Managed Local AI profiles · port 18789 · [Repo](https://github.com/openclaw/openclaw-windows-node) · [📖 Docs ↗](https://docs.openclaw.ai/platforms/windows) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/openclaw-windows-node/)</sub>

<a name="musebot"></a>
### #&#8288;49 [musebot](https://github.com/yincongcyincong/musebot) <sub>score [71](../README.md#-how-we-rank "Score 71/100. Adoption: niche (28) · Freshness: active (100) · Maintenance: healthy (98) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.9k · MIT · Jan 2027</sub>

**Go chat bot that connects Telegram, Slack, Discord and Chinese messengers to LLM APIs.**

MuseBot is a Go service that relays messages from Telegram, Discord, Slack, Lark, DingTalk, WeCom, QQ and WeChat to an LLM API, with streaming replies. It adds long-term memory, image, document and voice input, MCP function calls, local SKILL.md skills, cron triggers, RAG and an admin platform. Providers are reached through the OpenAI-compatible format, including Ollama; state is stored in SQLite or MySQL.

- **+** Supports nine chat channels, including Lark, DingTalk, WeCom, QQ and WeChat
- **+** Provider failover and a separate cheap utility model for internal calls
- **+** Long-term memory with automatic history compression, plus RAG, cron and MCP tools
- **+** SQLite by default; MySQL optional; Prometheus-style metrics documented
- **−** Relies on remote LLM APIs; local models only via Ollama's OpenAI-compatible endpoint
- **−** README recommends Aliyun and Vol; DeepSeek lacks image, video and TTS
- **−** Docker command in README mixes musebot and MuseBot image names; docs partly Chinese
- **−** Some channels need inbound HTTP callbacks (WeCom, QQ, WeChat), so public reachability is required

<sub>no GPU · Docker · Needs LLM API key (DeepSeek, OpenAI, Gemini, Aliyun, Vol), Chat platform bot token, SQLite or MySQL · Models: DeepSeek, OpenAI, Gemini, Aliyun Qwen, Volcengine Doubao · port 36060 · [Repo](https://github.com/yincongcyincong/musebot) · [📖 Docs ↗](https://github.com/yincongcyincong/MuseBot/blob/main/static/doc/advanced.md) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/musebot/)</sub>

<a name="qwen-audio-agent"></a>
### #&#8288;50 [qwen-audio-agent](https://github.com/qwenaudio/qwen-audio-agent) <sub>score [70](../README.md#-how-we-rank "Score 70/100. Adoption: known (48) · Freshness: active (100) · Maintenance: healthy (86) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.5k · Apache-2.0 · Dec 2026</sub>

**Realtime voice front end that delegates tasks to backend coding agents.**

A Node.js runtime that pairs a realtime voice model with a backend agent, so conversation continues while tasks run in the background and results return to the chat. Voice frontends include Qwen Audio Realtime, OpenAI Realtime, Gemini Live and a local Hugging Face speech-to-speech service. Backends connect over ACP, including Qwen Code, OpenCode, OpenClaw, Codex and Claude Code. Interfaces are a WebUI, a terminal TUI and a desktop floating orb.

- **+** Voice frontend and backend agent are swappable; many cloud and local frontends listed
- **+** Backend agents over ACP reuse their own models, MCP, Skills and auth
- **+** Background tasks run in parallel; progress queries and cancellation work mid-conversation
- **+** Desktop app for macOS, Windows and Linux, plus WebUI and TUI
- **−** Default setup needs a cloud Bailian/DashScope API key; fully local path is one option
- **−** Some frontends lack tool calling, e.g. MiniCPM-o 4.5
- **−** Several backend integrations rated four stars or below; Bare LLM is experimental
- **−** No Docker or compose files; requires Node.js 22.22.2+ or 24.15.0+

<sub>GPU optional · Needs Node.js 22.22.2+ or 24.15.0+, npm 10+, Bailian/DashScope API key (default frontend), Backend agent (optional) · Models: Qwen Audio 3.0/3.1 Realtime, OpenAI Realtime, Google Gemini Live, Qwen3.5-Omni Realtime, Doubao Seeduplex 3.0 · [Repo](https://github.com/qwenaudio/qwen-audio-agent) · [📖 Docs ↗](https://qwenaudio.github.io/qwen-audio-agent/getting-started/quickstart) · [🌐 Site ↗](https://qwenaudio.github.io/qwen-audio-agent/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/qwen-audio-agent/)</sub>

<a name="bitterbot-desktop"></a>
### #&#8288;51 [bitterbot-desktop](https://github.com/bitterbot-ai/bitterbot-desktop) <sub>score [70](../README.md#-how-we-rank "Score 70/100. Adoption: known (37) · Freshness: active (100) · Maintenance: healthy (87) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.5k · MIT · Jan 2027</sub>

**Self-hosted personal agent with persistent memory and self-tested skills.**

Bitterbot is a personal agent that runs on your machine and keeps memory, identity and skills as files and SQLite under ~/.bitterbot. It talks through a Control UI, WhatsApp, Telegram, Discord, Signal, Slack or email, and can use a browser, run code and schedule jobs. Between sessions a Dream Engine consolidates memory, and a pipeline tests generated skills against the incumbent before promoting them.

- **+** Memory, identity and skills stored as inspectable files and SQLite on local disk
- **+** Generated skills must pass held-out task checks and a canary before promotion
- **+** Reachable from Control UI, WhatsApp, Telegram, Discord, Signal, Slack and email
- **+** Optional OpenAI-compatible /v1/chat/completions endpoint, off by default
- **−** Windows is supported only through WSL2
- **−** Marketplace and USDC payment layer are experimental and unaudited
- **−** Dreaming and skill evolution spend model budget and run only while the gateway is up
- **−** Circle membership removal applies per node; other members must apply it

<sub>GPU optional · Docker + Compose · Needs Node 22.12+ and pnpm (source install only), Playwright Chromium (browser automation), Web search provider (curiosity research), Rust toolchain (only to build P2P orchestrator) · Models: Anthropic, OpenAI, Google Gemini, OpenRouter, Bedrock · port 19001 · [Repo](https://github.com/bitterbot-ai/bitterbot-desktop) · [📖 Docs ↗](https://github.com/Bitterbot-AI/bitterbot-desktop/tree/main/docs) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/bitterbot-desktop/)</sub>

<a name="agenticseek"></a>
### #&#8288;52 [agenticseek](https://github.com/fosowl/agenticseek) <sub>score [69](../README.md#-how-we-rank "Score 69/100. Adoption: widely used (89) · Freshness: active (100) · Maintenance: patchy (40) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 28k · GPL-3.0 · Dec 2026</sub>

**Local autonomous agent that browses the web, writes code and plans tasks.**

AgenticSeek is a Manus-style assistant that routes each request to a browsing, coding or planning agent, using a local or API-hosted LLM. It runs a web UI on port 3000 or a CLI, with SearXNG and Redis in Docker for search. Local providers are Ollama, LM Studio and OpenAI-compatible servers such as llama.cpp, and several hosted APIs are supported.

- **+** Runs against Ollama, LM Studio or llama.cpp servers, so no cloud key is required
- **+** Supports many API providers: OpenAI, Google, Deepseek, Together, OpenRouter, Hugging Face, MiniMax
- **+** Web UI plus CLI mode, with bundled SearXNG for private web search
- **+** Agent file access is limited to a configurable WORK_DIR
- **−** README calls it an early prototype; agent routing may pick the wrong agent
- **−** Voice is marked in progress; speech-to-text works only in CLI and is experimental
- **−** Prompts are tuned for Deepseek; Gemini and GPT-4o do worse at browsing and coding
- **−** First start downloads Docker images (up to 30 minutes); backend takes about 5 minutes

<sub>GPU optional · Docker + Compose · Needs Docker Compose, SearXNG, Redis, Python 3.10, Ollama or LM Studio (for local models) · Models: Ollama, LM Studio, OpenAI-compatible (llama.cpp), OpenAI, Google Gemini · port 3000 · README: alternative to Manus · [Repo](https://github.com/fosowl/agenticseek) · [🌐 Site ↗](https://fosowl.github.io/agenticSeek.html) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/agenticseek/)</sub>

<a name="nullclaw"></a>
### #&#8288;53 [nullclaw](https://github.com/nullclaw/nullclaw) <sub>score [69](../README.md#-how-we-rank "Score 69/100. Adoption: popular (69) · Freshness: active (97) · Maintenance: patchy (39) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 8.3k · MIT · Oct 2026</sub>

**Personal AI assistant runtime in a single 678 KB static Zig binary.**

NullClaw is a self-hosted autonomous assistant written in Zig that connects 50+ model providers to 19 chat channels such as Telegram, Discord, Signal, Slack and Matrix. It ships 35+ tools, subagents, MCP support, cron and heartbeat tasks, and SQLite-backed memory with FTS5 plus vector hybrid search. Config follows the OpenClaw layout, and a migrate command imports existing OpenClaw memory.

- **+** README reports a 678 KB static binary, about 1 MB peak RSS, and under 8 ms startup
- **+** Gateway binds 127.0.0.1 by default, requires pairing, and encrypts API keys with ChaCha20-Poly1305
- **+** Sandbox backends: Landlock, Firejail, Bubblewrap and Docker, auto-detected
- **+** Memory backends include SQLite, Markdown, PostgreSQL, Redis, ClickHouse and LanceDB
- **−** Source builds need exactly Zig 0.16.0; other versions are unsupported
- **−** Benchmark comparisons are the project's own, from a single macOS arm64 run
- **−** Nostr channel requires the external nak tool in PATH
- **−** Vertex AI service-account auth requires openssl in PATH

<sub>no GPU · Docker + Compose · Needs Zig 0.16.0 (source builds), nak (Nostr channel), openssl (Vertex service-account auth) · Models: OpenRouter, Anthropic, OpenAI, Azure OpenAI, Gemini · port 3000 · [Repo](https://github.com/nullclaw/nullclaw) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/nullclaw/)</sub>

<a name="row-bot"></a>
### #&#8288;54 [row-bot](https://github.com/siddsachar/row-bot) <sub>score [69](../README.md#-how-we-rank "Score 69/100. Adoption: niche (21) · Freshness: active (100) · Maintenance: healthy (86) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.7k · Apache-2.0 · Jan 2027</sub>

**Local-first desktop AI assistant with graph memory, workflows and approvals.**

Row-Bot is a desktop assistant for Windows, macOS and Linux, built on a FastAPI server and a React client that also serves browsers and phones. It keeps memory in a local knowledge graph and runs scheduled workflows, delegated agents, design and code panels, and chat channels such as Telegram, Slack and Discord. Risky actions wait for approval. Models can be a ChatGPT, Claude or Grok plan, an API key, OpenRouter free models, or local servers.

- **+** Risky actions wait for approval; an activity log shows who allowed each one
- **+** Many model routes: subscriptions, API keys, OpenRouter free tier, Ollama, LM Studio, vLLM, llama.cpp
- **+** Channels include Telegram, WhatsApp, Discord, Slack and SMS, with local voice via Whisper and Kokoro
- **+** Secrets go to the OS keychain; installs self-update and roll back if a new version fails
- **−** Single-owner only; the README says it is not multi-user hosting
- **−** Install-stats telemetry is on by default and must be switched off
- **−** Large downloads: about 400 MB on Windows, 600 MB on macOS, 760 MB on Linux
- **−** Computer Use is opt-in and Windows/macOS only; macOS needs Apple silicon

<sub>GPU optional · Docker + Compose · Needs Python 3.12 or 3.13 (source install), Node.js 24.15+ (source build), uv (source install), Ollama, LM Studio, vLLM or llama.cpp (optional, local models) · Models: ChatGPT, Claude and Grok plans, Provider API keys, OpenRouter free models, Ollama, LM Studio · port 8080 · [Repo](https://github.com/siddsachar/row-bot) · [📖 Docs ↗](https://row-bot.ai/docs/) · [🌐 Site ↗](https://row-bot.ai/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/row-bot/)</sub>

<a name="kirara-ai"></a>
### #&#8288;55 [kirara-ai](https://github.com/lss233/kirara-ai) <sub>score [68](../README.md#-how-we-rank "Score 68/100. Adoption: widely used (86) · Freshness: active (100) · Maintenance: patchy (40) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 20k · AGPL-3.0 · Oct 2026</sub>

**Chatbot connecting LLMs to QQ, Telegram and WeChat with a web admin UI.**

Kirara AI is a Python chatbot framework that relays messages between chat platforms (QQ, Telegram, WeChat Official Account, WeCom) and LLM providers such as OpenAI, DeepSeek, Claude, Gemini, Qwen and Kimi. It has a web admin UI for model management, custom workflows and a plugin marketplace, and can also expose an HTTP chat API. Features include persona presets, image generation via Stable Diffusion, Flux or Midjourney, and voice replies.

- **+** Supports many LLM providers, including OpenAI, DeepSeek, Claude, Gemini, Qwen, Kimi and Doubao
- **+** Web admin UI with workflow editor, model management and plugin marketplace
- **+** Covers Chinese chat platforms: QQ, WeCom, WeChat Official Account, plus Telegram
- **+** Optional HTTP API (/v1/chat, /v2/chat) for connecting other platforms
- **−** Discord and Feishu adapters are marked as being refactored
- **−** README and docs are in Chinese only
- **−** Voice replies unsupported on QQ; admin commands unsupported on WeCom and WeChat Official Account
- **−** AGPL-3.0 license restricts closed-source network deployments

<sub>Docker · Needs LLM provider API keys, Chat platform accounts (QQ, Telegram, WeChat) · Models: OpenAI, DeepSeek, Claude, Gemini, Qwen · [Repo](https://github.com/lss233/kirara-ai) · [📖 Docs ↗](https://kirara-docs.app.lss233.com/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/kirara-ai/)</sub>

<a name="operit"></a>
### #&#8288;56 [operit](https://github.com/aaswordman/operit) <sub>score [68](../README.md#-how-we-rank "Score 68/100. Adoption: popular (74) · Freshness: active (100) · Maintenance: patchy (42) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 11k · custom license · Dec 2026</sub>

**Android app that runs tool-calling AI agents on the phone itself.**

Operit is a Kotlin Android app that connects cloud or local models to device features: accessibility-based UI automation, a built-in browser agent, files, and an Ubuntu 24.04 PRoot terminal. It supports OpenAI, Anthropic, Gemini and compatible endpoints, plus local MNN and llama.cpp GGUF inference. Extensions come through ToolPkg, MCP and Skills, with visual workflows and graph-based memory.

- **+** Runs local models on-device via MNN or llama.cpp GGUF, or connects to Ollama and LM Studio
- **+** Automates Android UI through Accessibility, Shizuku/ADB or Root, with per-tool permission prompts
- **+** Includes Ubuntu 24.04 ARM64 terminal, SSH/SFTP workspaces and project templates on the phone
- **+** Supports MCP (uvx/npx), Skills and ToolPkg extensions, plus visual workflows with Tasker triggers
- **−** Android 8.0+ and ARM64 only; this repo has no iOS or desktop build
- **−** Building from source needs external archives (subpack.zip, jniLibs.zip, libs.zip) and a submodule
- **−** Cross-platform work has moved to a separate repository, Operit 2
- **−** LGPL-3.0 applies to main code only; bundled tools and templates may use other licenses

<sub>GPU optional · Needs Android 8.0+ (API 26), ARM64 device, Shizuku or Root (optional) · Models: OpenAI Chat/Responses, Anthropic, Gemini, MNN, GGUF (llama.cpp) · [Repo](https://github.com/aaswordman/operit) · [📖 Docs ↗](https://operit.app/) · [🌐 Site ↗](https://operit.app/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/operit/)</sub>

<a name="jarvis"></a>
### #&#8288;57 [isair/jarvis](https://github.com/isair/jarvis) <sub>score [68](../README.md#-how-we-rank "Score 68/100. Adoption: known (39) · Freshness: active (100) · Maintenance: fair (78) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.6k · custom license · Dec 2026</sub>

**Voice-first desktop assistant that listens to room conversation and answers by name.**

Jarvis is a desktop app for macOS, Windows and Linux that listens through the microphone, keeps a short rolling transcript of nearby speech, and answers when addressed by name. Speech recognition (Whisper), chat models via Ollama or an OpenAI-compatible server, and TTS (Piper) run locally. It stores a diary and knowledge graph on disk, and supports MCP servers, web search and dictation.

- **+** Uses recent room conversation as context when addressed by name
- **+** Local Whisper STT, Piper TTS and local LLMs; no cloud AI required
- **+** Memory stored locally, with a Memory Viewer and redaction of sensitive data
- **+** Prebuilt packages for macOS, Windows and Linux, plus MCP tool integration
- **−** License is non-standard; free for personal use only, commercial use needs contact
- **−** Developed mainly on macOS; Windows and Linux behavior may differ
- **−** Dictation unavailable on macOS 26+; Linux dictation needs X11
- **−** Spoken 'stop' can be mistaken for echo; no mobile app

<sub>GPU optional · Needs Ollama or OpenAI-compatible server (LM Studio, llama.cpp, oMLX), faster-whisper, Piper · Models: Ollama, OpenAI-compatible endpoints, gemma4, qwen3.5, Whisper · [Repo](https://github.com/isair/jarvis) · [📖 Docs ↗](https://github.com/isair/jarvis/blob/main/docs/CONFIGURATION.md) · [🌐 Site ↗](https://barissencan.com/jarvis/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/jarvis/)</sub>

<a name="hope-agent"></a>
### #&#8288;58 [hope-agent](https://github.com/shiwenwen/hope-agent) <sub>score [68](../README.md#-how-we-rank "Score 68/100. Adoption: niche (26) · Freshness: active (100) · Maintenance: fair (78) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.9k · MIT · Jan 2027</sub>

**Desktop AI agent with memory, goals and chat-app handoff; also runs headless.**

Hope Agent is a Rust and Tauri desktop agent with a React UI. It keeps cross-session memory, runs long-lived Goals, Workflows and Loops, and can be reached from Telegram, Discord, Slack and Feishu. `hope-agent server` runs it headless with an embedded Web GUI, and `hope-agent acp` serves IDEs.

- **+** Same core across desktop, headless server, Web GUI and ACP, with shared sessions and memory
- **+** Memory scoped to Global, Project and Agent, with full-text and vector recall
- **+** Tool approval flow, optional Docker sandbox, and config snapshots with rollback
- **+** One-click local models via automatic Ollama install and model download
- **−** Full desktop experience is macOS only; Linux and Windows are experimental
- **−** Regular releases ship Apple Silicon builds; Intel Mac packages only on demand
- **−** Very broad scope (design, notes, workflows, IM) makes the surface large to audit
- **−** Separate installations do not synchronize sessions or memory

<sub>GPU optional · Docker + Compose · Needs Ollama (optional, for local models), Docker (optional, for sandbox and self-hosting) · Models: Provider API templates with multi-key rotation, Local models via Ollama · port 8420 · [Repo](https://github.com/shiwenwen/hope-agent) · [🌐 Site ↗](https://hopeagent.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/hope-agent/)</sub>

<a name="openclawchinesetranslation"></a>
### #&#8288;59 [openclawchinesetranslation](https://github.com/1186258278/openclawchinesetranslation) <sub>score [67](../README.md#-how-we-rank "Score 67/100. Adoption: popular (51) · Freshness: active (100) · Maintenance: fair (72) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.8k · custom license · Jan 2027</sub>

**Chinese-localized build of the OpenClaw personal assistant.**

Repackages the upstream OpenClaw personal assistant as the npm package @qingchencloud/openclaw-zh, with the CLI and web dashboard translated to Chinese. It syncs upstream hourly, offers stable and nightly tags, and publishes images to Docker Hub and GHCR. The assistant talks to you through chat apps such as WhatsApp, Telegram and Discord.

- **+** Hourly automated sync with upstream OpenClaw; nightly npm tag tracks it closely
- **+** Installs via npm or Docker; gateway serves the dashboard on port 18789
- **+** Translates both the CLI and the web dashboard
- **+** Separate guides cover install, Docker, Nginx reverse proxy and troubleshooting
- **−** A leftover upstream openclaw install takes precedence and keeps the UI in English
- **−** Dashboard language must be switched manually to Simplified Chinese after first launch
- **−** Requires Node.js 22.19.0 or newer for the npm install
- **−** README says MIT but license detection reports NOASSERTION

<sub>Docker + Compose · Needs Node.js >= 22.19.0, LLM provider API key or local Ollama endpoint · Models: OpenAI-compatible APIs, Ollama · port 18789 · [Repo](https://github.com/1186258278/openclawchinesetranslation) · [📖 Docs ↗](https://github.com/1186258278/OpenClawChineseTranslation/blob/main/docs/INSTALL_GUIDE.md) · [🌐 Site ↗](https://openclaw.qt.cool/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/openclawchinesetranslation/)</sub>

<a name="quantmind"></a>
### #&#8288;60 [quantmind](https://github.com/qusong0627/quantmind) <sub>score [67](../README.md#-how-we-rank "Score 67/100. Adoption: known (32) · Freshness: active (100) · Maintenance: fair (67) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.2k · AGPL-3.0 · Jan 2027</sub>

**Quantitative research assistant for backtesting and paper trading.**

QuantMind uses Microsoft's Qlib to backtest strategies and RD-Agent to turn research hypotheses into factor formulas. It trains models with 13 algorithms, scores securities in batches, and simulates A-share trades under T+1 rules. QuantBot runs backtests and sends research reports through WeChat, QQ, Feishu, and DingTalk.

- **+** Qlib backtests account for fees, slippage, and daily price limits.
- **+** Includes 300+ precomputed features covering market microstructure and fund flows.
- **+** QuantBot returns charts and PDF reports directly to chat.
- **−** Live broker integration is disabled by default and requires broker-specific adaptation and testing.
- **−** The full offline A-share data pack is about 56 GB across 74,000 files.
- **−** QuantBot listens on all interfaces on port 8088 without login by default.

<sub>GPU optional · Docker + Compose · Needs PostgreSQL, Redis, QwenPaw · Models: LightGBM, XGBoost, CatBoost, GRU, LSTM · port 3000 · [Repo](https://github.com/qusong0627/quantmind) · [📖 Docs ↗](https://github.com/qusong0627/quantmind/blob/ccba01674a9df631c80fe4634fc6c23789faf32a/docs/%E9%83%A8%E7%BD%B2%E6%8C%87%E5%8D%97.md) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/quantmind/)</sub>

<a name="ouroboros"></a>
### #&#8288;61 [razzant/ouroboros](https://github.com/razzant/ouroboros) <sub>score [67](../README.md#-how-we-rank "Score 67/100. Adoption: niche (26) · Freshness: active (100) · Maintenance: healthy (97) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.9k · MIT · Dec 2026</sub>

**Self-modifying desktop AI agent with persistent memory and subagent swarm.**

Ouroboros is a general-purpose agent that keeps identity, memory and history across restarts and can rewrite its own code, prompts, tools and dependencies, with changes passing deterministic checks and independent review. It runs as a native desktop app (macOS, Windows, Linux) or headless CLI, and can coordinate parallel subagents and work on external Git projects. Inference uses configured remote APIs, a connected Codex account, or a local GGUF model.

- **+** Native installers for macOS, Windows and Linux (deb, rpm, AppImage) bundle Python; no setup needed
- **+** Self-modifications pass deterministic checks, protected surfaces and reviewer agents, tracked in Git
- **+** Default spend caps of $200 total and $50 per task; background thinking off until started
- **+** No telemetry by default; repository, memory and history stay on your machine
- **−** Benchmark claims (Terminal-Bench, OSWorld, CL-Bench) are self-reported, not independently verified
- **−** Claude Code and Cursor subscriptions cannot serve as the main model source
- **−** README documents a 7.8.0 first-run bug that can leave an unusable data folder
- **−** Browser tools need macOS 13+; Android support is experimental and needs a rooted device

<sub>GPU optional · Docker · Needs Git (AppImage only), Remote model API key, Codex account, or local GGUF model, Claudexor (bundled) · Models: OpenRouter, Codex account, Local GGUF, Remote provider APIs · [Repo](https://github.com/razzant/ouroboros) · [🌐 Site ↗](https://ouroboros-agent.ai/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/ouroboros/)</sub>

<a name="gptdiscord"></a>
### #&#8288;62 [gptdiscord](https://github.com/kav-k/gptdiscord) <sub>score [67](../README.md#-how-we-rank "Score 67/100. Adoption: niche (25) · Freshness: active (100) · Maintenance: healthy (100) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.8k · MIT · Dec 2026</sub>

**Discord bot for OpenAI chat, image generation, web search and document Q&A.**

GPTDiscord is a Python Discord bot that exposes OpenAI chat (including vision and reasoning models), GPT Image generation, transcription, moderation and web search as slash commands. Optional extras add document indexing, internet chat, Pinecone or Qdrant memory, and E2B code execution. Access can be limited by Discord role IDs, and users can supply their own API keys.

- **+** Role-ID access restriction covers commands, buttons, modals, autocomplete and messages
- **+** /web can return Parallel source excerpts with no API key
- **+** Optional extras keep the base install free of Torch, LlamaIndex and LangChain
- **+** Installable from source, PyPI as gpt3discord, or Docker Compose
- **−** Core chat, images and transcription depend on OpenAI; other providers need a compatible base URL
- **−** Requires Discord privileged intents (Server Members, Message Content) and bot setup
- **−** Local usage total is an estimate and excludes image, audio and tool fees
- **−** Upgrading from v12 needs a fresh venv and may require re-ingesting vectors and indexes

<sub>no GPU · Docker + Compose · Needs Discord bot token, OpenAI API key, FFmpeg, Qdrant (optional), Pinecone (optional), E2B (optional), Replicate (optional), DeepL (optional) · Models: OpenAI Chat Completions models, GPT Image, OpenAI-compatible endpoints via OPENAI_BASE_URL · [Repo](https://github.com/kav-k/gptdiscord) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/gptdiscord/)</sub>

<a name="observer"></a>
### #&#8288;63 [observer](https://github.com/roy3838/observer) <sub>score [67](../README.md#-how-we-rank "Score 67/100. Adoption: niche (24) · Freshness: active (100) · Maintenance: healthy (100) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.8k · AGPL-3.0 · Dec 2026</sub>

**Screen, camera and audio watcher that runs micro-agents on local models.**

Observer runs micro-agents in a loop of sensors, model, then JavaScript. Sensors capture the screen, camera, clipboard or transcribed audio, a local multimodal model answers a prompt, and your code can send Telegram, Discord, email, SMS, WhatsApp or phone-call alerts. The desktop app bundles llama.cpp for GGUF+mmproj models, and it can also use any OpenAI-compatible server such as Ollama or vLLM.

- **+** Desktop app bundles llama.cpp and runs GGUF+mmproj models with no separate server
- **+** Agents are a prompt plus JavaScript, with sensors for screen, camera, clipboard and audio
- **+** Decision models return typed probabilities (yes/no, choice, score) instead of free text
- **+** Can use any OpenAI-compatible endpoint, including Ollama, llama.cpp and vLLM
- **−** Call, WhatsApp and SMS need whitelisting; SMS is blocked for US and Canada
- **−** sendEmail only goes to your signed-in account email
- **−** Self-hosting via Docker and Jupyter is marked deprecated
- **−** AGPL-3.0 license restricts closed-source network use

<sub>Docker + Compose · Needs llama.cpp (bundled in desktop app), Whisper via transformers.js for audio, Telegram, Discord, Pushover, WhatsApp, SMS (optional notification channels) · Models: GGUF+mmproj, OpenAI-compatible endpoints, Ollama, llama.cpp, vLLM · [Repo](https://github.com/roy3838/observer) · [▶️ Demo ↗](https://app.observer-ai.com/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/observer/)</sub>

<a name="inno-agent"></a>
### #&#8288;64 [inno-agent](https://github.com/hhyqhh/inno-agent) <sub>score [65](../README.md#-how-we-rank "Score 65/100. Adoption: niche (27) · Freshness: active (100) · Maintenance: fair (67) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.9k · MIT · Dec 2026</sub>

**Personal learning agent with layered memory, cron scheduler and Feishu/WeChat channels.**

Inno Agent is a single-user learning companion built on the Pi coding-agent SDK without modifying its kernel. It keeps an editable learner profile (L1), a wiki knowledge base with BM25 and graph retrieval (L2), and SQLite FTS5 session recall (L3), and adds a cron scheduler, a browser terminal Practice Lab, and Feishu and WeChat messaging. It runs as an Electron desktop app, a Node web server with a React UI, or a terminal CLI.

- **+** Three separate memory layers: editable learner profile, wiki, and SQLite FTS5 session recall
- **+** Works with any openai-completions or anthropic-messages endpoint, including Ollama; models switch live
- **+** Desktop, web and CLI share the same runtime state
- **+** Permission modes plus optional OS-level sandbox (sandbox-exec on macOS, bubblewrap on Linux)
- **−** Single user only: no auth, no tenant isolation, one active agent session per process
- **−** Cross-session operations return 409 session_busy while another turn is running
- **−** No lint or test runner is wired up; the TypeScript build is the only check
- **−** Web UI bundles AGPL-3.0 PPTist component, which carries obligations for distributed builds

<sub>no GPU · Docker + Compose · Needs Node.js >=20.6.0, ripgrep (sandbox mode), Pi SDK (@earendil-works/pi-coding-agent) · Models: openai-completions endpoints, anthropic-messages endpoints, Anthropic, OpenAI, DeepSeek · port 3000 · [Repo](https://github.com/hhyqhh/inno-agent) · [📖 Docs ↗](https://github.com/hhyqhh/inno-agent/blob/main/QUICKSTART.md) · [🌐 Site ↗](https://hhyqhh.github.io/inno-agent-website/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/inno-agent/)</sub>

<a name="openclaw-termux"></a>
### #&#8288;65 [openclaw-termux](https://github.com/mithun50/openclaw-termux) <sub>score [65](../README.md#-how-we-rank "Score 65/100. Adoption: niche (23) · Freshness: active (100) · Maintenance: healthy (84) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.8k · MIT · Dec 2026</sub>

**Android app that runs the OpenClaw AI gateway in an Ubuntu proot.**

Flutter app and Termux CLI that install Ubuntu via proot, Node.js 22 and the OpenClaw gateway on Android without root. It adds a built-in terminal, a WebView dashboard and API key setup for 9 providers. It also exposes device hardware (camera, location, sensors, USB serial) to the assistant as 21 node commands.

- **+** No root required; one-tap setup downloads Ubuntu rootfs, Node.js 22 and OpenClaw
- **+** Exposes 9 Android capabilities (21 commands) such as camera, location and serial to the AI
- **+** Configures 9 providers including Anthropic, OpenAI, Gemini, DeepSeek and Ollama
- **+** Also ships as an npm Termux CLI (openclawx) with pass-through OpenClaw commands
- **−** Wrapper around upstream OpenClaw; the gateway itself is not implemented here
- **−** Initial setup downloads about 500 MB and needs Android 10 or newer
- **−** Gateway can be killed in the background unless battery optimization is disabled
- **−** Camera, screen and sensor commands need the app in the foreground, screen unlocked

<sub>no GPU · Needs Android 10+ (API 29), proot-distro, Ubuntu, Node.js 22, OpenClaw, Termux from F-Droid (CLI only) · Models: Anthropic, OpenAI, Google Gemini, OpenRouter, NVIDIA NIM · port 18789 · [Repo](https://github.com/mithun50/openclaw-termux) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/openclaw-termux/)</sub>

<a name="vellum-assistant"></a>
### #&#8288;66 [vellum-assistant](https://github.com/vellum-ai/vellum-assistant) <sub>score [65](../README.md#-how-we-rank "Score 65/100. Adoption: niche (16) · Freshness: active (100) · Maintenance: healthy (87) · Agent-ready: minimal (45) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.6k · MIT · Nov 2026</sub>

**Personal AI assistant with eight memory types, on desktop, Telegram and Slack.**

Vellum Assistant is a personal assistant that is mainly a macOS and Windows desktop app, with a bundled CLI (`vellum hatch`). It keeps eight kinds of memory with local embeddings by default, and is reachable through desktop, Telegram, Slack, email, voice and Twilio. Tool calls run in a sandbox with permission gating, and credentials are held in a separate process. It runs managed on Vellum Cloud or locally.

- **+** Eight memory types with hybrid dense and sparse retrieval and per-user, per-channel isolation
- **+** Credentials kept in a separate process; every tool call sandboxed, default deny
- **+** Works with Anthropic, OpenAI, Gemini, OpenRouter, any OpenAI-compatible endpoint, and Ollama
- **+** Hourly proactive check of its notes, with messages sent to the right channel
- **−** Desktop app is the focus; CLI is described as secondary, for advanced users
- **−** Windows download is currently a dev build tied to the development environment
- **−** Managed Vellum Platform is the company's commercial product alongside the MIT code
- **−** No Docker or compose setup detected; self-hosting uses Bun or a setup script

<sub>Needs Bun (CLI install), Ollama (optional, local models) · Models: Anthropic, OpenAI, Google Gemini, Fireworks, OpenRouter · [Repo](https://github.com/vellum-ai/vellum-assistant) · [📖 Docs ↗](https://vellum.ai/docs) · [🌐 Site ↗](https://vellum.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/vellum-assistant/)</sub>

<a name="dodaios"></a>
### #&#8288;67 [dodaios](https://github.com/dodaios/dodaios) <sub>score [65](../README.md#-how-we-rank "Score 65/100. Adoption: niche (1) · Freshness: active (100) · Maintenance: healthy (95) · Agent-ready: partly (60) (each out of 100, weighted). Click for how we rank.") · ⭐ 532 · Apache-2.0 · Jan 2027</sub>

**Desktop chat that briefs, launches and monitors multiple coding agents.**

Dodaios is a Python desktop app, also runnable as a browser-only server, that coordinates CLI coding agents such as Claude Code and Codex from one chat. It knows your projects, writes briefs, launches agents in its built-in Agentic IDE and reports when one finishes or needs input. Models come from Claude or ChatGPT subscriptions, Claude, OpenAI or Gemini API keys, or local Ollama.

- **+** One chat supervises many coding agents; README cites 30 at once
- **+** Chats, memory and documents are stored as local files on your machine
- **+** Works with existing Claude/ChatGPT plans, API keys or local Ollama models
- **+** No Dodaios account or paid tier; Apache-2.0
- **−** New chats default to Bypass permissions, where nothing asks before acting
- **−** Desktop installers are unsigned; Windows and macOS show warnings
- **−** Only Windows 11 has a recorded live sign-off so far
- **−** Most plugins carry a Preview badge; phone calls are an early preview

<sub>GPU optional · Docker + Compose · Needs Python 3.11-3.14, Git, Claude Code or Codex CLI (for coding work) · Models: Claude, OpenAI, Gemini, Ollama · [Repo](https://github.com/dodaios/dodaios) · [📖 Docs ↗](https://github.com/Dodaios/Dodaios/blob/main/docs/feature-tour.md) · [🌐 Site ↗](https://dodaios.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/dodaios/)</sub>

<a name="openmuse"></a>
### #&#8288;68 [openmuse](https://github.com/copilotkit/openmuse) <sub>score [63](../README.md#-how-we-rank "Score 63/100. Adoption: popular (64) · Freshness: active (100) · Maintenance: patchy (47) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 6.7k · MIT · Dec 2026</sub>

**Personal agent with browser, terminal and durable tasks for mobile and web.**

OpenMuse is a personal-agent app built on CopilotKit React Native (Expo) with a Hono API, a SQL-leased task worker and a Playwright Chromium worker with persistent profiles. The agent can browse, fill PDFs, search the web and optionally run commands in a Docker Linux container. Gmail and Calendar writes require a stored review first. The README labels it alpha.

- **+** Take-control console lets you continue the agent's Chromium session yourself
- **+** Tasks support pause, resume, retry and approvals; SQL leases recover interrupted work
- **+** Each Gmail or Calendar write needs its own stored review; credentials encrypted at rest
- **+** Embedded PGlite by default, so no separate database for local use
- **−** Needs a CopilotKit Intelligence project key in every mode; that service is not MIT-licensed
- **−** Alpha: live Google accounts and open-ended reasoning need extra configuration
- **−** Single owner behind a shared access key; not multi-tenant
- **−** Terminal container has no network and a 30-second command limit; no graphical desktop

<sub>no GPU · Needs CopilotKit Intelligence API key, Node 24, pnpm 11.19.0, Playwright Chromium, Docker (optional, Linux computer), Google OAuth client (optional), Parallel Search MCP (web search) · Models: OpenAI, Anthropic, Google · port 8081 · [Repo](https://github.com/copilotkit/openmuse) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/openmuse/)</sub>

<a name="starnet"></a>
### #&#8288;69 [starnet](https://github.com/androoagi/starnet) <sub>score [63](../README.md#-how-we-rank "Score 63/100. Adoption: known (32) · Freshness: active (100) · Maintenance: fair (78) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.2k · MIT · Dec 2026</sub>

**Desktop app running concurrent AI agents laid out as a pixel-art station.**

StarNet is a local-first desktop harness where you create agents, each with its own workspace, memory and permissions, and arrange them as rooms and hallways that map to capability scopes and handoffs. It calls OpenRouter, Anthropic, OpenAI, Google or local Ollama models, and agents can be reached from Telegram, Discord, Slack, Signal or Matrix. A Node sidecar using only core modules serves the UI on localhost:8787, and a Tauri shell packages it for Windows and macOS.

- **+** Agents run concurrently, each with its own workspace, transcript, memory and bounded permissions
- **+** Sidecar uses only Node core modules, so it runs from source with no install step
- **+** Keys stay in the OS keychain; spend, transcripts and schedules persist locally on disk
- **+** Supports MCP connectors, cron schedules, chat-app channels and a terminal CLI with approvals
- **−** Early release: macOS has less real-world testing than Windows; Linux is not a public target
- **−** Local Ollama models must support tools; an 8B model takes about 10 GB of graphics memory
- **−** Name, logo and artwork are excluded from the MIT license, so forks must rebrand
- **−** Hosted providers receive requests whenever an agent runs, so data leaves the machine

<sub>GPU optional · Needs Node.js 18+ (run from source), Rust and Tauri prerequisites (desktop build), Ollama (optional, local models) · Models: OpenRouter, Anthropic, OpenAI, Google, Ollama · port 8787 · [Repo](https://github.com/androoagi/starnet) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/starnet/)</sub>

<a name="talorys"></a>
### #&#8288;70 [talorys](https://github.com/rociiu/talorys) <sub>score [63](../README.md#-how-we-rank "Score 63/100. Adoption: niche (15) · Freshness: active (100) · Maintenance: healthy (95) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.5k · MIT · Jan 2027</sub>

**Single-user personal AI assistant that runs in your own Cloudflare account.**

Talorys is a personal assistant deployed with one npx command into your Cloudflare account, using Pages, a private Worker and a SQLite Durable Object. It provides streaming chat with Workers AI (glm-4.7-flash), editable memory, tasks, notes, projects, and reminders and routines scheduled with Durable Object alarms. There are no Talorys-operated servers, and non-AI features keep working when the AI quota runs out.

- **+** No server or database to run; all data lives in one SQLite Durable Object in your account
- **+** Designed to fit the Cloudflare free plan, with adjustable daily AI request and token limits
- **+** Tasks, notes, memories and simple reminders keep working when AI quota is exhausted
- **+** Optional remote MCP servers and Tavily/Exa web search, with approval gates on state-changing calls
- **−** Requires a Cloudflare account and Node.js 22+; no self-hosting outside Cloudflare
- **−** Single owner only; no accounts, teams or multi-user support
- **−** Chat runs on Workers AI, so messages are processed by Cloudflare
- **−** Interaction is through its own web UI, not messaging apps

<sub>no GPU · Needs Cloudflare account, Cloudflare Pages, Cloudflare Workers, Durable Objects (SQLite), Workers AI, Node.js 22+ · Models: @cf/zai-org/glm-4.7-flash (Workers AI) · [Repo](https://github.com/rociiu/talorys) · [📖 Docs ↗](https://github.com/rociiu/talorys/blob/main/docs/deployment.md) · [🌐 Site ↗](https://rociiu.github.io/talorys/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/talorys/)</sub>

<a name="piclaw"></a>
### #&#8288;71 [piclaw](https://github.com/rcarmo/piclaw) <sub>score [63](../README.md#-how-we-rank "Score 63/100. Adoption: niche (3) · Freshness: active (100) · Maintenance: healthy (97) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 944 · MIT · Dec 2026</sub>

**Single-user browser workspace for a coding agent with files and terminal.**

PiClaw is a self-hosted web workspace built on the Pi Coding Agent. It combines streaming agent chat with a file browser, CodeMirror editor, xterm.js terminal and viewers for CSV, PDF, image and video. Chat history and scheduled tasks persist between visits. Model requests go to the configured provider, including local OpenAI-compatible servers.

- **+** Chat, editor, terminal and file viewers in one browser window
- **+** Supports MCP servers, skills, scheduled tasks and file-based Dream memory
- **+** Works with local OpenAI-compatible servers; llama.cpp setup is documented
- **+** Browser auth via TOTP and passkeys; UI in English, Chinese and Japanese
- **−** Single-user only; family accounts and isolated-container mode were removed
- **−** Fresh instance has no web login gate until authentication is configured
- **−** Agent runs with process user permissions, so it needs a dedicated environment
- **−** Windows portable release and Bun repository install are experimental

<sub>no GPU · Docker + Compose · Needs Docker or Bun, model provider or local OpenAI-compatible server · Models: Pi provider credentials, OpenAI-compatible local servers, llama.cpp, Azure OpenAI (image generation) · port 8080 · [Repo](https://github.com/rcarmo/piclaw) · [📖 Docs ↗](https://github.com/rcarmo/piclaw/blob/main/docs/README.md) · [🌐 Site ↗](https://rcarmo.github.io/piclaw-addons/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/piclaw/)</sub>

<a name="kwant"></a>
### #&#8288;72 [kwant](https://github.com/alexsergivan/kwant) <sub>score [63](../README.md#-how-we-rank "Score 63/100. Adoption: niche (2) · Freshness: active (100) · Maintenance: healthy (98) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 751 · AGPL-3.0 · Jan 2027</sub>

**Self-hosted team of AI bots that hand off work and verify results.**

kwant runs a team of AI bots that share channels, @mention each other to hand off work, and run on schedules. It drives the Claude, Codex or Grok CLI logins you already have, or Anthropic, OpenAI and xAI API keys. It ships as a single Rust binary (Tokio, Axum, SQLite) with an embedded React web app, plus desktop apps. A task counts as Verified only when kwant runs the check itself, and risky steps wait for approval.

- **+** Single ~40 MB Rust binary with the web app embedded; SQLite storage
- **+** Tasks turn Verified only after kwant runs the check, with a receipt
- **+** Approval cards show the exact command; payments always ask in every mode
- **+** Several accounts per engine with priority order and fallback when usage runs out
- **−** Linux and Windows desktop apps are beta; no ARM Linux desktop app
- **−** Mac app is ad hoc signed, not notarized; Windows installer is unsigned
- **−** First start downloads the Laya router and a ~420 MB model unless --no-laya
- **−** Phone use needs a server reachable over https

<sub>no GPU · Docker + Compose · Needs Claude, Codex or Grok CLI, or Anthropic/OpenAI/xAI API key, Docker (optional, VM mode and shared browser), uv or python3 (optional, Laya router), Rust and Node.js 20+ (only to build from source) · Models: Claude CLI, Codex CLI, Grok CLI, Anthropic API, OpenAI API · port 8799 · [Repo](https://github.com/alexsergivan/kwant) · [📖 Docs ↗](https://kwant.si/docs/quickstart) · [🌐 Site ↗](https://kwant.si) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/kwant/)</sub>

<a name="picoclaw"></a>
### #&#8288;73 [PicoClaw](https://github.com/sipeed/picoclaw) <sub>score [62](../README.md#-how-we-rank "Score 62/100. Adoption: widely used (90) · Freshness: active (88) · Maintenance: weak (29) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 30k · MIT · Aug 2026</sub>

**Go assistant agent that runs in under 20 MB on $10 boards.**

PicoClaw is a single Go binary for x86_64, ARM64, MIPS, RISC-V and LoongArch that runs a personal agent in roughly 10 to 20 MB of RAM and boots in under a second on a 0.6 GHz core. It talks to 30+ LLM providers via a model_list config, supports MCP, image input and rule-based model routing, and reaches Telegram, Discord, Matrix, IRC and WeChat. A WebUI launcher on port 18800 handles setup.

- **+** Single static binary for RISC-V, ARM, MIPS and x86; runs on $10 Linux boards
- **+** 10 to 20 MB resident memory; boots in under 1 s on 0.6 GHz
- **+** 30+ providers including OpenAI, Anthropic, Gemini, Ollama, vLLM, Bedrock and Copilot
- **+** Android APK turns old phones into an assistant host
- **−** README warns of unresolved security issues; not for production before v1.0
- **−** Gateway binds 127.0.0.1 by default; Docker needs PICOCLAW_GATEWAY_HOST=0.0.0.0
- **−** AWS Bedrock support requires a custom build with -tags bedrock
- **−** No root Dockerfile; compose file lives under docker/ and needs a first-run bootstrap

<sub>RAM ≥ 0.02 GB · no GPU · Docker + Compose · Models: OpenAI, Anthropic, Google Gemini, OpenRouter, DeepSeek · port 18800 · [Repo](https://github.com/sipeed/picoclaw) · [📖 Docs ↗](https://docs.picoclaw.io/) · [🌐 Site ↗](https://picoclaw.io) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/picoclaw/)</sub>

<a name="ironclaw"></a>
### #&#8288;74 [IronClaw](https://github.com/nearai/ironclaw) <sub>score [62](../README.md#-how-we-rank "Score 62/100. Adoption: popular (79) · Freshness: active (94) · Maintenance: weak (5) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 13k · Apache-2.0 · Sep 2026</sub>

**Rust assistant that sandboxes every untrusted tool in WebAssembly.**

IronClaw is a Rust take on the OpenClaw idea that runs untrusted tools in WebAssembly sandboxes with capability permissions, endpoint allowlists, host-side credential injection and leak scans. It exposes a REPL, HTTP webhooks, Telegram and Slack channels and a browser gateway with SSE/WebSocket streaming, runs cron and event routines, connects to MCP servers and keeps hybrid-search memory in PostgreSQL.

- **+** WASM sandbox with per-tool rate, memory, CPU and time limits
- **+** Secrets encrypted with AES-256-GCM, never exposed to tool code; full audit log
- **+** Describe a tool in chat and IronClaw builds it as a WASM module
- **+** No telemetry; onboard installs a background service on macOS and Linux
- **−** Requires PostgreSQL for persistence; SQLite is not an option
- **−** Installer needs a release tag chosen by hand; no latest channel
- **−** Slack and Telegram are configured only through the WebUI Extensions page
- **−** Windows has no background service; WebUI runs in the foreground via ironclaw serve

<sub>no GPU · Docker + Compose · Needs PostgreSQL · Models: OpenAI · [Repo](https://github.com/nearai/ironclaw) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/ironclaw/)</sub>

<a name="vcptoolbox"></a>
### #&#8288;75 [vcptoolbox](https://github.com/lioensky/vcptoolbox) <sub>score [62](../README.md#-how-we-rank "Score 62/100. Adoption: known (38) · Freshness: active (100) · Maintenance: fair (59) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.5k · custom license · Jan 2027</sub>

**Agent server with associative long-term memory and 300+ plugins.**

VCP is a Node.js server, with Python and Rust components, that gives an AI agent one persistent timeline across front-ends. Memory is pushed into context instead of queried. Tools are called through a plain-text marker protocol, so models without native function calling work, and plugins can run on distributed nodes. It ships an admin panel, semantic model routing, and bridges for OpenAI, Anthropic and Gemini API formats.

- **+** Text-marker tool protocol works with any model that outputs text, no native function calling needed
- **+** 300+ official plugins across six plugin types, deployable on distributed nodes
- **+** Retrieval hot path runs in a Rust native kernel (RiverMemo topology V3)
- **+** Admin panel, Docker image and compose file, plus whitepaper and documentation index
- **−** CC BY-NC-SA 4.0 license forbids commercial use
- **−** README warns the agent has low-level permissions; unofficial relay APIs risk leaking data
- **−** README is mostly philosophy; no hardware requirements or benchmarks given
- **−** Configuration runs through system-prompt placeholders, which adds a learning curve

<sub>Docker + Compose · Needs Node.js, Python, SQLite, USearch, Rust native kernel, external LLM API (e.g. NewAPI, OpenRouter) · Models: OpenAI-format APIs, Anthropic, Gemini · port 6005 · [Repo](https://github.com/lioensky/vcptoolbox) · [📖 Docs ↗](https://github.com/lioensky/VCPToolBox/blob/main/docs/DOCUMENTATION_INDEX.md) · [🌐 Site ↗](https://www.vcptoolbox.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/vcptoolbox/)</sub>

<a name="techspar"></a>
### #&#8288;76 [techspar](https://github.com/annasusu/techspar) <sub>score [62](../README.md#-how-we-rank "Score 62/100. Adoption: niche (7) · Freshness: active (100) · Maintenance: healthy (100) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.2k · AGPL-3.0 · Jan 2027</sub>

**Technical interview prep app with mock interviews, live Copilot and recording review.**

TechSpar is a TypeScript app (Bun, Hono, Vite, Electron) for technical interview preparation. It runs topic drills, resume-based mock interviews, JD-targeted prep, a real-time Copilot using ASR, and recording review. All modes share one long-term profile, knowledge base and SM-2 review schedule. It can be self-hosted with Docker Compose or built as a desktop app.

- **+** Results from every mode feed one profile and SM-2 review schedule
- **+** Local embeddings via Transformers.js and ONNX, no Python needed
- **+** Accepts any OpenAI-compatible LLM and embeddings API
- **+** Account export/import and offline system restore with integrity checks
- **−** Speech features depend on DashScope; long recordings also need Aliyun OSS
- **−** Voiceprint role detection requires Tencent Cloud VPR
- **−** README is in Chinese; English version is in a separate file
- **−** AGPL-3.0 license restricts closed-source network use

<sub>no GPU · Compose · Needs Bun 1.3.x, SQLite, DashScope, Tavily, Aliyun OSS, Tencent Cloud VPR · Models: OpenAI-compatible LLM API, OpenAI-compatible embeddings API, Xenova/bge-m3 (ONNX, local) · port 80 · [Repo](https://github.com/annasusu/techspar) · [▶️ Demo ↗](https://techspar.cn/) · [🌐 Site ↗](https://techspar.cn/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/techspar/)</sub>

<a name="onebox"></a>
### #&#8288;77 [onebox](https://github.com/wangzhishou/onebox) <sub>score [60](../README.md#-how-we-rank "Score 60/100. Adoption: niche (12) · Freshness: active (100) · Maintenance: healthy (87) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.3k · Apache-2.0 · Jan 2027</sub>

**Android toolbox app with an AI agent that drives 90+ built-in tools.**

OneBox is a Kotlin Android app bundling 107 feature modules: PDF and image tools, bookkeeping, to-dos, a 124-extension file viewer and games. Its AI agent chains the in-app tools from chat requests, using any OpenAI-compatible API key or on-device LiteRT-LM models (Gemma 3 1B, Qwen3 0.6B). On-device translation (Hy-MT3 1.8B) and OCR (PP-OCRv6) also work offline.

- **+** Agent calls 90+ local tools with per-tool timeouts and iteration limits
- **+** Works with any OpenAI-compatible key or offline .litertlm models on the phone
- **+** On-device OCR and 102-language translation; camera photos are not uploaded
- **+** Apache-2.0 source, with Google Play and FOSS builds
- **−** Android only; no desktop or web version
- **−** Local chat and translation missing in domestic builds, which compile a stub
- **−** On-device OCR returns text only; tables and image understanding need cloud models
- **−** Includes rewarded ads, WeChat and cloud features unrelated to the assistant

<sub>GPU optional · Needs Android device, OpenAI-compatible API key (for cloud models) · Models: OpenAI-compatible APIs, Gemma 3 1B (LiteRT-LM), Qwen3 0.6B (LiteRT-LM), custom .litertlm files, Hy-MT3 1.8B · [Repo](https://github.com/wangzhishou/onebox) · [🌐 Site ↗](https://www.oneboxable.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/onebox/)</sub>

<a name="invisible-dots"></a>
### #&#8288;78 [invisible_dots](https://github.com/feder-cr/invisible_dots) <sub>score [60](../README.md#-how-we-rank "Score 60/100. Adoption: niche (0) · Freshness: active (100) · Maintenance: healthy (100) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 74 · MIT · Dec 2026</sub>

**Agents that each work in their own VM with an anti-detection Firefox.**

Each "Dot" is an agent with its own hardware-accelerated Linux desktop VM (QEMU with KVM or Windows Hypervisor Platform) and a persistent disk. It browses with a patched Firefox that keeps separate logins per identity, writes its own notes and skills, and runs queued tasks and recurring automations. It is reachable through a web UI, CLI, HTTP API, Telegram and optional WhatsApp, takes an OpenRouter key for models, and is marked alpha.

- **+** Each agent gets an isolated VM with desktop, terminal, files and persistent disk
- **+** Per-tool allow/ask/deny permissions; pending approvals persist in an Inbox across restarts
- **+** Accepts user-declared MCP servers, with their keys kept out of the config
- **+** State survives a restart or kill -9, and cut-short tool calls are never rerun
- **−** Marked alpha in the README
- **−** Needs x86-64 hardware virtualization plus Node 24+, Go 1.25+ and Git
- **−** Source-build install only; no Docker or compose files
- **−** Setup documents only an OpenRouter key; local models are not mentioned

<sub>no GPU · Needs Node 24+, Go 1.25+, Git, QEMU, KVM or Windows Hypervisor Platform, OpenRouter API key · Models: OpenRouter · port 3000 · [Repo](https://github.com/feder-cr/invisible_dots) · [📖 Docs ↗](https://github.com/oss-invisible/dots/blob/main/docs/guide.md) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/invisible-dots/)</sub>

<a name="mimiclaw"></a>
### #&#8288;79 [mimiclaw](https://github.com/memovai/mimiclaw) <sub>score [56](../README.md#-how-we-rank "Score 56/100. Adoption: popular (62) · Freshness: active (91) · Maintenance: patchy (33) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 5.9k · MIT · Dec 2026</sub>

**C firmware that runs a Telegram-controlled AI agent on an ESP32-S3 board.**

MimiClaw is ESP-IDF firmware that turns an ESP32-S3 board with 16 MB flash and 8 MB PSRAM into a personal assistant reached through Telegram. It runs a ReAct agent loop against Anthropic or OpenAI APIs, with web search, cron scheduling and a periodic heartbeat. Memory, chat history and config are kept as plain text files on the chip's flash.

- **+** Runs on a single ESP32-S3 board with no Linux or Node.js; written in C
- **+** Memory, personality and tasks are plain editable files (SOUL.md, MEMORY.md, HEARTBEAT.md)
- **+** Switches between Anthropic and OpenAI at runtime via serial CLI, stored in NVS
- **+** Persistent cron jobs and a 30-minute heartbeat let the agent act unprompted
- **−** Requires specific hardware: ESP32-S3 with 16 MB flash and 8 MB PSRAM
- **−** Needs ESP-IDF v5.5+ toolchain; build-time secrets changes require a full rebuild
- **−** Telegram is the only chat channel; models are remote APIs, no local inference
- **−** Small tool set: web search, current time and cron management only

<sub>no GPU · Needs ESP32-S3 board (16 MB flash, 8 MB PSRAM), ESP-IDF v5.5+, Telegram bot token, Anthropic or OpenAI API key, Tavily or Brave Search API key (optional) · Models: Anthropic Claude, OpenAI GPT · port 18789 · [Repo](https://github.com/memovai/mimiclaw) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/mimiclaw/)</sub>

<a name="wechat-intelligence-hub"></a>
### #&#8288;80 [wechat-intelligence-hub](https://github.com/rion-wu-tech/wechat-intelligence-hub) <sub>score [56](../README.md#-how-we-rank "Score 56/100. Adoption: known (43) · Freshness: active (100) · Maintenance: patchy (42) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.0k · AGPL-3.0 · Dec 2026</sub>

**Turns local WeChat history into daily reports, follow-ups and commitments.**

Read-only toolkit that indexes a user's own local WeChat databases and produces Markdown and interactive HTML reports: daily digests, pending replies, commitments, business leads and per-contact summaries. It ships as two Codex skills (wechat-cli, wechat-intelligence-hub), a deterministic Python engine and a clean-room Reader using SQLCipher. Full history needs user-authorized key material; the repo does not bundle a key-extraction tool.

- **+** Read-only Reader: no message sending, no WeChat UI automation, no hooking in the core
- **+** Outputs Markdown and searchable interactive HTML for any user-specified time range
- **+** Fictional demo runs without WeChat access (run_demo.sh)
- **+** Personal profile and WeChat labels are used to rank report items
- **−** Full database mode needs the user's own key material; first-time capture unverified on new machines
- **−** Windows first-time key acquisition is not merged; macOS path untested on fresh machines
- **−** Preview release (v0.9.2-preview.2); may break when WeChat updates
- **−** AGPL-3.0; closed-source use needs a separate commercial license

<sub>Needs Codex, SQLCipher, Zstandard, Pandoc (HTML reports), nh3 (HTML sanitizing), Local WeChat database and key material · [Repo](https://github.com/rion-wu-tech/wechat-intelligence-hub) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/wechat-intelligence-hub/)</sub>

<a name="deepbot"></a>
### #&#8288;81 [deepbot](https://github.com/kevinluosl/deepbot) <sub>score [56](../README.md#-how-we-rank "Score 56/100. Adoption: known (40) · Freshness: active (100) · Maintenance: patchy (45) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.6k · MIT · Dec 2026</sub>

**Desktop AI assistant with per-tab agents, cron tasks and Feishu/WeChat connectors.**

DeepBot is an Electron and TypeScript desktop assistant where each tab is an isolated agent session with its own memory, built on @mariozechner/pi-agent-core. Agents use 20+ built-in tools (files, shell, browser, image generation, cron tasks) and can message each other across tabs. It can also be driven through Feishu, WeChat, WeCom and Smart KF connectors, with file access limited by a path whitelist.

- **+** Per-tab agent sessions with cross-tab messaging for multi-agent setups
- **+** Connectors for Feishu, WeChat, WeCom and WeCom KF customer service
- **+** Custom tools via a typed ToolPlugin interface plus markdown prompt files
- **+** Path whitelist limits agent file and command access to configured directories
- **−** Docker version is not public; the README says to contact the author
- **−** Discord, Slack and DingTalk connectors are only listed as coming soon
- **−** Media analysis works only with the DeepBot provider
- **−** Feishu setup guide is Chinese only; unsigned macOS builds trigger Gatekeeper warnings

<sub>no GPU · Docker + Compose · Needs Node.js 20+, pnpm 10.23+, Python 3.11+, Tavily (web search), markitdown (document analysis) · Models: Qwen, OpenAI, Claude · [Repo](https://github.com/kevinluosl/deepbot) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/deepbot/)</sub>

<a name="openduet"></a>
### #&#8288;82 [openduet](https://github.com/copilotkit/openduet) <sub>score [56](../README.md#-how-we-rank "Score 56/100. Adoption: known (35) · Freshness: active (100) · Maintenance: fair (52) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.3k · MIT · Dec 2026</sub>

**Proactive personal agent with its own browser, morning brief and approval prompts.**

OpenDuet is a self-hosted personal agent built on OpenBot and CopilotKit. It reads Gmail and Google Calendar, posts a daily brief, sorts mail into needs-you and can-wait, and runs tasks in a per-Bot computer with a browser, files and shell. Sending, paying or deleting pauses for approval. It is a community-maintained starter, with branding, Bots and skills in one folder.

- **+** Approval prompts (Refuse, Allow once, Always allow) gate actions that send, pay, sign or delete
- **+** Each Bot gets its own Docker computer with browser, /workspace and shell
- **+** Branding, Bots, channels, model and skills live in one copyable folder
- **+** Passwords go through a masked secret box and never enter the agent conversation
- **−** Requires a CopilotKit Intelligence project; server will not start without its key
- **−** README labels it early development; no deploy guide and no published image
- **−** Default model is OpenAI; others limited to Anthropic or OpenAI-compatible endpoints
- **−** Team sign-in, Slack and Teams come from OpenBot, not this repo

<sub>no GPU · Needs Docker, Bun 1.3+, Node (npx), Postgres, CopilotKit Intelligence project, Model API key · Models: OpenAI, Anthropic, OpenAI-compatible endpoints · port 3010 · [Repo](https://github.com/copilotkit/openduet) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/openduet/)</sub>

<a name="openclaw-android"></a>
### #&#8288;83 [openclaw-android](https://github.com/aidanpark/openclaw-android) <sub>score [56](../README.md#-how-we-rank "Score 56/100. Adoption: niche (25) · Freshness: active (100) · Maintenance: fair (63) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.8k · MIT · Oct 2026</sub>

**Installer and Android app for running the OpenClaw assistant on a phone.**

Runs the OpenClaw gateway on Android by installing only the glibc dynamic linker (ld.so) in Termux, with a wrapped Node.js, instead of a proot-distro Linux. It ships a one-command installer, an `oa` CLI for update, backup and restore, and a standalone Claw APK with a bundled terminal and dashboard that does not need Termux.

- **+** No proot-distro: about 200MB overhead and 3-10 minute setup, per the README
- **+** `oa` CLI covers update, backup, restore and status, with pre-update backups kept
- **+** Standalone Claw APK bundles terminal and dashboard, so Termux is optional
- **+** Pins a verified OpenClaw version and checks packages against the Termux signing key
- **−** Blocks `openclaw update`; OpenClaw stays pinned (2026.10.2), not always the newest
- **−** Android may kill the gateway in the background unless battery settings are changed
- **−** Install is `curl | bash` from a third-party domain
- **−** Termux and Claw app share port 18789, so only one gateway can run at a time

<sub>no GPU · Needs Termux (F-Droid) or Claw APK, Node.js 24 (glibc, installed by script), ~2GB free storage · port 18789 · [Repo](https://github.com/aidanpark/openclaw-android) · [🌐 Site ↗](https://myopenclawhub.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/openclaw-android/)</sub>

<a name="goutoujunshi"></a>
### #&#8288;84 [goutoujunshi](https://github.com/shengjidaguai-china/goutoujunshi) <sub>score [54](../README.md#-how-we-rank "Score 54/100. Adoption: popular (75) · Freshness: active (93) · Maintenance: weak (10) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 11k · MIT · Sep 2026</sub>

**Codex Skill that analyzes relationship chats and suggests concrete next steps.**

Goutoujunshi is a Codex Skill for dating and relationship advice, covering attraction, conflict, breakup and reconciliation. It builds profiles of the user and the other person, separates facts from inference, reads chat screenshots or exports (optionally via ChatLab), and returns a sendable message, an invitation plan and stop conditions. With explicit consent it keeps a limited local memory through a Python script.

- **+** Consent-gated local memory that can be viewed, paused, revoked or cleared
- **+** Separates facts, inference and unknowns when analyzing chat screenshots or exports
- **+** Knowledge base of 135 references classified by evidence strength
- **+** Includes validate_skill.py integrity check and a CI validation workflow
- **−** Documentation is primarily in Chinese; English is in a separate README_EN
- **−** Tied to Codex-style Skill installation; no standalone app or API
- **−** No tagged releases; installed by asking an AI assistant to download the repo
- **−** No evaluation of advice quality is given; output depends on the host model

<sub>Needs Codex-compatible AI assistant, ChatLab (optional) · [Repo](https://github.com/shengjidaguai-china/goutoujunshi) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/goutoujunshi/)</sub>

<a name="tel-agent"></a>
### #&#8288;85 [tel-agent](https://github.com/dpro-at/tel-agent) <sub>score [54](../README.md#-how-we-rank "Score 54/100. Adoption: niche (6) · Freshness: active (100) · Maintenance: patchy (46) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.1k · AGPL-3.0 · Dec 2026</sub>

**SIP phone gateway that routes calls to an AI voice agent.**

Tel-Agent registers as a SIP extension on a PBX such as 3CX, Asterisk or FreePBX, applies caller-ID routing rules, and either passes a call to a human, blocks it, or hands it to an AI agent. The agent talks in real time using streaming STT/TTS over LiveKit Agents, can transfer calls, take messages or call HTTP endpoints, and stores transcripts. The same agent also answers on web chat, SMS, email, WhatsApp, Telegram, Messenger, Instagram, Discord and Slack. Status is alpha.

- **+** Registers as an extension on an existing PBX or SIP landline, no extra hardware
- **+** Caller-ID routing decides which calls reach the AI, a human, or get blocked
- **+** Messaging channels use your own provider credentials; API keys encrypted at rest
- **+** SQLite by default, PostgreSQL optional; native installers plus Docker Compose
- **−** Alpha status; installers are unsigned, so the OS prompts before first run
- **−** v1 providers are Deepgram, one cloud LLM and ElevenLabs; local models planned for v1.1
- **−** Speaks only SIP; analog lines need an ATA bridge
- **−** AGPL-3.0 and a contributor CLA; commercial license needed for closed-source integration

<sub>no GPU · Docker + Compose · Needs Redis, SIP PBX or SIP provider, Deepgram, ElevenLabs, cloud LLM API, LiveKit, Twilio (SMS) · Models: OpenAI, Claude, Gemini, Mistral, Ollama · port 38471 · [Repo](https://github.com/dpro-at/tel-agent) · [🌐 Site ↗](https://tel-agent.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/tel-agent/)</sub>

<a name="redplanethq-core"></a>
### #&#8288;86 [redplanethq/core](https://github.com/redplanethq/core) <sub>score [52](../README.md#-how-we-rank "Score 52/100. Adoption: known (30) · Freshness: active (100) · Maintenance: patchy (43) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.0k · custom license · Dec 2026</sub>

**Self-hosted assistant with knowledge-graph memory, tasks, and coding-agent delegation.**

CORE is a self-hosted assistant that indexes email, meetings, GitHub, Linear and Slack into a temporal knowledge graph and uses it as context for tasks. Tasks are written in a daily scratchpad, by voice, or via WhatsApp, Slack and Telegram, then planned for human approval. Execution can spawn Claude Code or Codex sessions, drive a built-in browser, or call 50+ MCP-based app integrations.

- **+** Reachable from WhatsApp, Slack, Telegram, voice and web with shared memory
- **+** Delegates to Claude Code or Codex and opens PRs; plans need approval
- **+** Can run on an existing Claude or Codex subscription via a proxy
- **+** Reports 88.24% on LoCoMo, with a public benchmark repo
- **−** Requires Docker, Compose 2.20+ and 4 vCPU / 8GB RAM
- **−** AGPL-3.0 per README badge; license detected as NOASSERTION
- **−** Mac app is waitlist only; voice shortcut is described for Mac
- **−** Scratchpad tasks are picked up on a roughly 3-minute poll, not instantly

<sub>RAM ≥ 8 GB · no GPU · Docker · Needs Docker 20.10+, Docker Compose 2.20+, Node.js/npm (CLI install) · Models: Configurable AI provider and API key, Claude subscription, Codex subscription · port 3033 · [Repo](https://github.com/redplanethq/core) · [▶️ Demo ↗](https://www.youtube.com/watch?v=7y_kt_UTYQs) · [📖 Docs ↗](https://docs.getcore.me) · [🌐 Site ↗](https://getcore.me) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/redplanethq-core/)</sub>

<a name="wechat-bot"></a>
### #&#8288;87 [wechat-bot](https://github.com/wangrongding/wechat-bot) <sub>score [50](../README.md#-how-we-rank "Score 50/100. Adoption: popular (77) · Freshness: recent (70) · Maintenance: weak (19) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 12k · MIT · Dec 2026</sub>

**Wechaty bot that routes WeChat, Lark, Telegram and WhatsApp chats to LLMs.**

Node.js CLI (`wb`) that logs into WeChat by QR code through Wechaty and replies to allowlisted contacts and groups using a chosen backend such as ChatGPT, DeepSeek, Ollama, Claude, Dify or the Pi agent. It also handles Lark events, Telegram Bot API polling and WhatsApp Cloud API webhooks, and wraps OpenCLI `wx-cli` for local WeChat history and group or friend analysis.

- **+** Many backends via --serve: ChatGPT, DeepSeek, Ollama, Claude, Kimi, Doubao, Tongyi, Dify, Pi
- **+** Same agent works over WeChat, Lark, Telegram and WhatsApp
- **+** Contact and group allowlists plus mention triggers limit unwanted replies
- **+** Local group and friend statistics work without calling any LLM
- **−** README warns the default WeChat Web protocol can trigger account warnings or bans
- **−** Underlying wechaty is not actively maintained; padlocal author stopped maintaining it
- **−** Non-text messages are not sent to the reply pipeline
- **−** Last release was 2024-03-26; no persistent memory described

<sub>no GPU · Docker · Needs Node.js >= 18, Wechaty, OpenCLI wx-cli, lark-cli, Pi agent · Models: ChatGPT, DeepSeek, Ollama, Claude, Kimi · port 3000 · [Repo](https://github.com/wangrongding/wechat-bot) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/wechat-bot/)</sub>

<a name="dicio-android"></a>
### #&#8288;88 [dicio-android](https://github.com/dicioteam/dicio-android) <sub>score [50](../README.md#-how-we-rank "Score 50/100. Adoption: niche (19) · Freshness: active (100) · Maintenance: patchy (48) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.6k · GPL-3.0 · Dec 2026</sub>

**On-device Android voice assistant with wake word and skill-based commands.**

Dicio is an Android voice assistant that matches spoken input against sentence patterns and runs skills such as timers, calculator, phone calls, app launching, weather, lyrics, search and translation. Speech recognition uses Vosk models of about 50 MB, and the wake word ("Hey Dicio") uses OpenWakeWord, with custom .tflite models importable. Input interpretation and output happen on-device, though some skills call external services.

- **+** Speech-to-text and wake word run on-device with Vosk and OpenWakeWord
- **+** Custom wake words via importing .tflite models in settings
- **+** Supports 14 languages, with documented guides for translating and adding skills
- **+** Available on F-Droid and GitHub releases
- **−** Fixed skill set matched by sentence patterns, not an LLM
- **−** Weather, lyrics, search and translation skills depend on third-party online services
- **−** Android only; no desktop or iOS version
- **−** Play Store badge links to an issue, not a store page

<sub>no GPU · Needs Vosk, OpenWakeWord, OpenWeatherMap, Genius, DuckDuckGo, Lingva · Models: Vosk STT models, OpenWakeWord .tflite · [Repo](https://github.com/dicioteam/dicio-android) · [📖 Docs ↗](https://dicio.stypox.org/adding_skill.html) · [🌐 Site ↗](https://dicio.stypox.org) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/dicio-android/)</sub>

<a name="poco-claw"></a>
### #&#8288;89 [poco-claw](https://github.com/poco-ai/poco-claw) <sub>score [50](../README.md#-how-we-rank "Score 50/100. Adoption: niche (13) · Freshness: active (96) · Maintenance: patchy (33) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.4k · MIT · Sep 2026</sub>

**Self-hosted web workspace running Claude Code agents in isolated containers.**

Poco is a Next.js and FastAPI web app that runs Claude Code-style agent tasks inside isolated containers. It adds channels, projects, presets, an artifacts viewer, MCP and Skills import, a built-in browser, mem0 memory, and DingTalk, Feishu and Telegram messaging. Setup uses scripts/quickstart.sh, and the UI is served on port 3000.

- **+** Tasks run in isolated containers, so installs and commands do not touch the host
- **+** Supports MCP and Skills import, presets, sub-agents and scheduled background runs
- **+** Artifacts view previews HTML, PDF, Xmind, Excalidraw and Drawio; playback replays tool calls
- **+** DingTalk, Feishu and Telegram integrations, mobile support and mem0 memory
- **−** Built around Claude Code; other model providers are not documented in the README
- **−** Local directory mounting is available only when self-hosted
- **−** Cloud subscription is listed as coming soon, so hosting is self-managed
- **−** IM integrations cover only DingTalk, Feishu and Telegram; no Slack or Discord listed

<sub>no GPU · Docker + Compose · Needs Docker, mem0 · Models: Claude Code · port 3000 · [Repo](https://github.com/poco-ai/poco-claw) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/poco-claw/)</sub>

<a name="sample-openclaw-on-aws-with-bedrock"></a>
### #&#8288;90 [sample-openclaw-on-aws-with-bedrock](https://github.com/aws-samples/sample-openclaw-on-aws-with-bedrock) <sub>score [49](../README.md#-how-we-rank "Score 49/100. Adoption: niche (1) · Freshness: active (100) · Maintenance: fair (50) · Agent-ready: minimal (40) (each out of 100, weighted). Click for how we rank.") · ⭐ 416 · MIT-0 · Jan 2027</sub>

**CloudFormation stack that deploys OpenClaw on EC2 with Amazon Bedrock models.**

An AWS sample that deploys the OpenClaw assistant gateway onto a Graviton EC2 instance through one CloudFormation template. Models come from Amazon Bedrock over IAM (Nova, Claude, DeepSeek R1, Llama 3.3 70B, Kimi K2.5), so no provider API keys are needed. Access defaults to SSM Session Manager port forwarding to port 18789, with optional ALB, CloudFront, WAF and VPC endpoints.

- **+** Single CloudFormation template; stack ready in about 8 minutes
- **+** IAM auth to Bedrock, so no model provider API keys to manage
- **+** Model switch is one stack parameter across 10 Bedrock models
- **+** SSM-only access by default, with CloudTrail auditing and optional CloudWatch monitoring
- **−** AWS-only; needs EC2, Bedrock and CloudFormation, no local or other-cloud path
- **−** Default cost is about $67/month for one user
- **−** WAF only takes effect in us-east-1; other regions skip it silently
- **−** Optional CloudFront to ALB hop uses HTTP, not end-to-end TLS

<sub>RAM ≥ 2 GB · no GPU · Needs AWS CloudFormation, Amazon Bedrock, EC2, SSM Session Manager, OpenClaw, Node.js 22 · Models: Amazon Nova 2 Lite, Nova Pro, Claude Opus 4.6, Claude Opus 4.5, Claude Sonnet 4.5 · port 18789 · [Repo](https://github.com/aws-samples/sample-openclaw-on-aws-with-bedrock) · [📖 Docs ↗](https://docs.openclaw.ai/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/sample-openclaw-on-aws-with-bedrock/)</sub>

<a name="shell-gpt"></a>
### #&#8288;91 [shell_gpt](https://github.com/ther1d/shell_gpt) <sub>score [48](../README.md#-how-we-rank "Score 48/100. Adoption: popular (78) · Freshness: recent (71) · Maintenance: weak (11) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 12k · MIT · Jul 2026</sub>

**Command-line tool that generates shell commands and code from LLM prompts.**

ShellGPT installs as `sgpt` via pip and sends prompts from arguments or stdin to an LLM, defaulting to the OpenAI API. It generates OS- and shell-aware commands with an execute/describe/abort prompt, code-only output, named chat sessions, a REPL mode, custom roles, and function calling. Local models work through backends such as Ollama, but the README says it is not optimized for them.

- **+** Reads stdin and redirects, so it composes with pipes such as `git diff | sgpt`
- **+** Shell mode detects OS and `$SHELL` and asks to execute, describe or abort
- **+** Bash and Zsh hotkey integration puts suggested commands into the input line
- **+** Custom roles and Python function definitions live in `~/.config/shell_gpt`
- **−** README says it is not optimized for local models and may not work as expected
- **−** Defaults to the paid OpenAI API and needs an API key
- **−** Function calling can run destructive shell commands; README warns to use at your own risk
- **−** Request cache applies only to OpenAI API requests

<sub>no GPU · Docker · Needs OpenAI API key or a local backend such as Ollama, Python and pip · Models: OpenAI GPT models, Ollama (via LiteLLM) · [Repo](https://github.com/ther1d/shell_gpt) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/shell-gpt/)</sub>

<a name="spacebot"></a>
### #&#8288;92 [Spacebot](https://github.com/spacedriveapp/spacebot) <sub>score [45](../README.md#-how-we-rank "Score 45/100. Adoption: known (37) · Freshness: active (93) · Maintenance: weak (11) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.5k · custom license · Sep 2026</sub>

**Multi-user agent harness for Discord, Slack and Telegram communities.**

Spacebot is a Rust agent server built for many concurrent users: channel processes hold conversations while branches think and workers execute, so replies never block on tool calls. It ships adapters for Discord, Slack, Telegram, Signal, Mattermost and email, a typed memory graph in SQLite and LanceDB, a task system with approvals, cron jobs, and model routing over any OpenAI- or Anthropic-compatible endpoint.

- **+** Per-guild, per-channel and per-DM permissions; identity anchors track users across platforms
- **+** Compaction runs in a separate worker, so long sessions never pause the conversation
- **+** Tasks created autonomously wait in pending_approval; nothing runs unapproved
- **+** Embedded SQLite and LanceDB only; no external database service
- **−** Licensed FSL-1.1-ALv2 (source-available), not an OSI license
- **−** Coding tasks run only on the built-in worker or OpenCode today
- **−** Web search requires a Brave Search API key
- **−** Browser automation needs headless Chrome

<sub>no GPU · Docker · Models: OpenAI-compatible, Anthropic-compatible, Ollama, Azure OpenAI, Gemini · [Repo](https://github.com/spacedriveapp/spacebot) · [📖 Docs ↗](https://docs.spacebot.sh) · [🌐 Site ↗](https://spacebot.sh) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/spacebot/)</sub>

<a name="nullhub"></a>
### #&#8288;93 [nullhub](https://github.com/nullclaw/nullhub) <sub>score [45](../README.md#-how-we-rank "Score 45/100. Adoption: niche (17) · Freshness: active (97) · Maintenance: weak (13) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.6k · MIT · Oct 2026</sub>

**Management hub for installing and supervising NullClaw ecosystem components.**

NullHub is a single Zig binary with an embedded Svelte web UI that installs, configures, monitors and updates NullClaw, NullBoiler, NullTickets and NullWatch. It supervises processes with crash recovery and health checks, streams logs, and offers a CLI alongside the dashboard. Components are described by a manifest each one publishes, and all state lives under ~/.nullhub/.

- **+** Single Zig binary with the Svelte UI embedded; no runtime UI build directory
- **+** Process supervision with restart backoff, HTTP health checks, and SSE log streaming per instance
- **+** Manifest-driven installer; updates download, migrate config, and roll back on failure
- **+** CLI covers install, start/stop, logs, update and OS service registration (systemd/launchd)
- **−** Only manages the NullClaw family of components, not general agents or services
- **−** Building from source requires npm and Zig 0.16.0
- **−** Runtime depends on curl and tar for fetching releases and UI modules
- **−** Mission Control is a deterministic replay scenario, not a live agent runner

<sub>no GPU · Docker · Needs curl, tar, npm (build only), Zig 0.16.0 (build only) · port 19800 · [Repo](https://github.com/nullclaw/nullhub) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/nullhub/)</sub>

<a name="cloddsbot"></a>
### #&#8288;94 [cloddsbot](https://github.com/alsk1992/cloddsbot) <sub>score [43](../README.md#-how-we-rank "Score 43/100. Adoption: known (46) · Freshness: active (95) · Maintenance: weak (3) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.3k · MIT · Sep 2026</sub>

**Chat-driven trading assistant for prediction markets, crypto and perp futures.**

Clodds is a Node.js/TypeScript gateway that lets you place and monitor trades by chatting with Claude. It connects to 21 messaging channels plus a built-in WebChat, 10 prediction markets, 7 perpetual futures exchanges, and Solana and EVM DEXs. It adds a risk engine, arbitrage detection, copy trading and backtesting, and can run as an MCP server for Claude Desktop and Claude Code.

- **+** Trades on Polymarket, Kalshi, Betfair and others, plus Binance, Bybit and Hyperliquid perps
- **+** Risk controls include circuit breaker, daily loss limits and kill switch; arbitrage defaults to dry-run
- **+** `clodds mcp` exposes its skills as MCP tools for Claude Desktop and Claude Code
- **+** Local SQLite storage, encrypted credentials (AES-256-GCM), shell commands need approval
- **−** Claude is the primary model; the other seven providers are secondary
- **−** Live trading with leverage up to 200x puts real funds at risk
- **−** Very broad scope (token launches, Bittensor mining, marketplace) widens the attack surface
- **−** Built in 12 days for a hackathon; README gives no test or audit information

<sub>no GPU · Docker + Compose · Needs Node.js 22+, Anthropic API key, SQLite, LanceDB, PostgreSQL (optional, analytics) · Models: Claude, GPT-4, Gemini, Groq, Together · port 18789 · [Repo](https://github.com/alsk1992/cloddsbot) · [▶️ Demo ↗](https://cloddsbot.com/onboard.mp4) · [🌐 Site ↗](https://cloddsbot.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/cloddsbot/)</sub>

<a name="open-yoki"></a>
### #&#8288;95 [open-yoki](https://github.com/jacke-pp/open-yoki) <sub>score [43](../README.md#-how-we-rank "Score 43/100. Adoption: niche (24) · Freshness: active (100) · Maintenance: weak (20) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.8k · MIT · Oct 2026</sub>

**Self-hosted AI livestreamer with cloned voice, live avatar and memory.**

Node.js server that runs an AI streamer. Headless Chrome renders a 16:9 scene and ffmpeg pushes it over RTMP, alongside a web live room. It reads chat through an ingest HTTP API and replies in a cloned voice using a fast LLM (DeepSeek via OpenRouter by default). It can also post to Binance Square and X. An optional Markdown-folder "heart" agent keeps mood, diary and viewer notes. Docs are Chinese-first.

- **+** Ingest API for comments and room events lets any script or bot feed the stream
- **+** Optional Markdown-folder memory with diary, mood and per-viewer impressions
- **+** Scheduled go-live and go-offline, plus autoposting to Binance Square and X
- **+** Mock mode runs locally with Node 22 and ffmpeg to check config loads
- **−** Depends on paid services: Vidu avatar, Volcengine RTC and voice, OpenRouter
- **−** Original streamer's face, voice, persona and assets are removed; you supply your own
- **−** README is Chinese-first; the English readme is a separate file
- **−** No Docker files; setup uses systemd and install scripts on Ubuntu

<sub>RAM ≥ 8 GB · no GPU · Needs Node.js 22+, ffmpeg, headless Chrome, OpenRouter or DeepSeek API, Vidu realtime avatar, Volcengine RTC, Volcengine Doubao voice, Anthropic API (optional), X API (optional), Caddy (optional) · Models: DeepSeek via OpenRouter, DeepSeek API, Claude via Claude Code CLI (optional) · port 4370 · [Repo](https://github.com/jacke-pp/open-yoki) · [🌐 Site ↗](https://twinoasis.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/open-yoki/)</sub>

<a name="k-dense-byok"></a>
### #&#8288;96 [k-dense-byok](https://github.com/k-dense-ai/k-dense-byok) <sub>score [43](../README.md#-how-we-rank "Score 43/100. Adoption: niche (18) · Freshness: active (100) · Maintenance: weak (17) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.6k · MIT · Oct 2026</sub>

**Local AI research assistant with lab notebook, provenance tracking and 177 science skills.**

K-Dense BYOK is a locally run app whose agent, Kady, analyzes datasets, searches literature, writes and runs code, and produces figures and documents inside per-project folders on your machine. It keeps a lab notebook plus a separate provenance log of what actually ran. It adds 23 specialist sub-agents and 326 workflow templates, and works with OpenRouter, direct API keys, subscription logins or local Ollama models.

- **+** Notebook, provenance log and hash-chained analysis plans make results traceable
- **+** Many model routes: OpenRouter, provider keys, subscription logins, Ollama, OpenAI-compatible servers
- **+** Ships 177 science skills, 23 specialists and 326 workflow templates
- **+** Projects and files stay in ordinary local folders, with per-project spending caps
- **−** Labeled beta; features still changing
- **−** Scheduled runs only fire while the app stays running
- **−** Robustness testing needs Modal cloud compute; some data resources need their own keys
- **−** Platform comparison benchmark was run internally by the vendor

<sub>GPU optional · Needs OpenRouter or other model provider key, Ollama (optional, local models), Modal (optional, robustness runs) · Models: OpenRouter, Anthropic, OpenAI, Google Gemini, xAI · [Repo](https://github.com/k-dense-ai/k-dense-byok) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/k-dense-byok/)</sub>

<a name="browserkitten"></a>
### #&#8288;97 [browserkitten](https://github.com/player-yn/browserkitten) <sub>score [43](../README.md#-how-we-rank "Score 43/100. Adoption: niche (3) · Freshness: active (100) · Maintenance: patchy (30) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 970 · MIT · Nov 2026</sub>

**Chrome side-panel agent that reads and acts in your signed-in tabs.**

Browser Kitten is a Chrome MV3 extension that runs an agent in the side panel using your existing browser session. It reads pages, clicks and fills forms through a separately configured execution model, saves files to a session workspace, and schedules local follow-up checks. Conversations and workspaces stay in the Chrome profile, while requests go to the providers you configure.

- **+** Uses your signed-in Chrome session, so no separate login or headless browser
- **+** Loads unpacked with no Node.js, npm or build step
- **+** Conversations, workspace files and follow-up tasks are stored locally
- **+** Bring your own keys; no Browser Kitten subscription for the unpacked build
- **−** Needs two separate model configs: inference and a System1 model for page actions
- **−** Follow-up checks run only while Chrome is open and the computer is awake
- **−** Per-tab leases only; README advises one browser-operating task at a time
- **−** No cloud execution and no native OS or terminal control

<sub>no GPU · Needs Desktop Chrome 135+, Model provider API key with a tool-capable model, OpenAI-compatible /chat/completions endpoint for System1 · Models: OpenAI-compatible chat/completions endpoints · [Repo](https://github.com/player-yn/browserkitten) · [📖 Docs ↗](https://github.com/Player-YN/BrowserKitten/blob/main/docs/README.md) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/browserkitten/)</sub>

<a name="open-llm-vtuber"></a>
### #&#8288;98 [open-llm-vtuber](https://github.com/open-llm-vtuber/open-llm-vtuber) <sub>score [42](../README.md#-how-we-rank "Score 42/100. Adoption: widely used (83) · Freshness: slowing (38) · Maintenance: weak (6) · Agent-ready: minimal (40) (each out of 100, weighted). Click for how we rank.") · ⭐ 16k · custom license · May 2026</sub>

**Voice-chat AI companion with a Live2D avatar and desktop pet mode.**

Open-LLM-VTuber is a Python server with web and desktop clients for real-time voice conversations with a Live2D character. It plugs in LLM, speech recognition and text-to-speech backends through a config file, and can run fully offline with local models. It also supports camera and screen input, voice interruption, and a transparent desktop pet mode.

- **+** Many swappable backends: Ollama, OpenAI-compatible, Claude, Gemini, vLLM, GGUF for LLMs
- **+** ASR and TTS options include sherpa-onnx, Faster-Whisper, Edge TTS, GPTSoVITS, Fish Audio
- **+** Runs fully offline on Windows, macOS and Linux, with CPU or cloud API fallback
- **+** Pluggable Agent interface and custom Live2D models for characters
- **−** Long-term memory feature is temporarily removed
- **−** v1 is in maintenance; a full v2 rewrite is planned and v1 feature requests are refused
- **−** Remote access needs https via reverse proxy, or the browser microphone will not start
- **−** License is NOASSERTION; bundled Live2D sample models carry separate terms for commercial use

<sub>GPU optional · Docker · Needs uv, ffmpeg · Models: Ollama, OpenAI-compatible, Gemini, Claude, Mistral · [Repo](https://github.com/open-llm-vtuber/open-llm-vtuber) · [📖 Docs ↗](https://open-llm-vtuber.github.io/docs/quick-start) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/open-llm-vtuber/)</sub>

<a name="gini-agent"></a>
### #&#8288;99 [gini-agent](https://github.com/open-curiosity/gini-agent) <sub>score [42](../README.md#-how-we-rank "Score 42/100. Adoption: known (34) · Freshness: recent (78) · Maintenance: weak (0) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.3k · MIT · Jul 2026</sub>

**Personal agent with persistent memory, skill learning and in-chat approvals.**

Gini Agent runs one Bun gateway process per instance that stores chats, runs, tasks, approvals, memory, skills, jobs and traces. A Next.js web app, CLI, Expo iOS app, MCP surfaces and Telegram/Discord bridges all connect to it over one authenticated /api contract. The agent asks for secrets, choices and send confirmations through inline controls, and it revises its own skills from task outcomes.

- **+** Secrets go into secure cards and never reach the model, transcript or audit trail
- **+** Supports OpenAI, Codex, Anthropic, Bedrock, Azure, OpenRouter, DeepSeek and OpenAI-compatible local servers
- **+** Local embeddings, reranking and voice-message speech-to-text by default
- **+** Parallel instances with isolated state, ports and logs; openclaw import tool
- **−** Autostart is macOS-only; Linux needs manual gini setup and gini start
- **−** Telegram and Discord bridges are not actively developed
- **−** Install is a curl-piped shell script; hardware requirements are not documented
- **−** Native mobile app is iOS only

<sub>Docker + Compose · Needs Bun, LLM provider API key or OpenAI-compatible local server · Models: OpenAI, Codex OAuth, Anthropic Claude, Amazon Bedrock, Azure OpenAI · port 7777 · [Repo](https://github.com/open-curiosity/gini-agent) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/gini-agent/)</sub>

<a name="phoneclaw"></a>
### #&#8288;100 [phoneclaw](https://github.com/kellyvv/phoneclaw) <sub>score [42](../README.md#-how-we-rank "Score 42/100. Adoption: niche (11) · Freshness: active (99) · Maintenance: patchy (30) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.3k · Apache-2.0 · Dec 2026</sub>

**iOS app running Gemma 4 and MiniCPM-V on-device with native iPhone skills.**

PhoneClaw is a Swift iOS app (iOS 17+) that runs Gemma 4 E2B/E4B via LiteRT-LM and MiniCPM-V 4.6 on the phone. Skills defined in SKILL.md files call Calendar, Reminders, Contacts, Clipboard, HealthKit, translation and web search. It also offers voice and camera LIVE modes, and an optional macOS Gateway that lets the phone use Ollama, Codex CLI or Antigravity CLI over the LAN.

- **+** Inference and native skill calls run fully on-device, with an offline path
- **+** Skills are single Markdown SKILL.md files, easy to add or edit
- **+** Optional Mac Gateway (port 18080, Bonjour) offloads inference to Ollama on the LAN
- **+** Resumable in-app model downloads with mirror selection; TestFlight install available
- **−** iOS only; building from source needs Xcode 16, CocoaPods and a real device
- **−** Sideloadly-signed builds limit E4B to CPU because of memory caps
- **−** E4B needs iPhone 15 Pro or newer; E2B needs A16 or newer
- **−** MTP speculative decoding is experimental and only helps E4B with short replies

<sub>GPU optional · Needs Xcode 16, CocoaPods, Ollama (optional, Mac Gateway) · Models: Gemma 4 E2B, Gemma 4 E4B, MiniCPM-V 4.6, LiteRT-LM (.litertlm) · port 18080 · [Repo](https://github.com/kellyvv/phoneclaw) · [🌐 Site ↗](https://kellyvv.github.io/PhoneClaw/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/phoneclaw/)</sub>

<a name="openakita"></a>
### #&#8288;101 [openakita](https://github.com/openakita/openakita) <sub>score [41](../README.md#-how-we-rank "Score 41/100. Adoption: niche (30) · Freshness: active (98) · Maintenance: weak (0) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.0k · AGPL-3.0 · Sep 2026</sub>

**Multi-agent assistant with desktop app and Telegram, Feishu, WeCom, DingTalk, QQ bots.**

OpenAkita is a Python assistant that runs multiple cooperating agents and can use a shell, files, browser and desktop. You reach it through a Tauri desktop app, a web or mobile client, or six IM platforms including Telegram, Feishu, WeCom, DingTalk and QQ. It adds an org-chart mode with CEO/CTO-style agent roles, a plugin system, an MCP client, and a six-layer sandbox.

- **+** Desktop installers for Windows, macOS and Linux with GUI setup, no CLI needed
- **+** Six IM channels; WeChat, Feishu and WeCom bind by QR code
- **+** Six safety layers incl. path zoning, snapshots, OS sandbox (bwrap, seatbelt, MIC)
- **+** Failover across 30+ LLM providers; MCP client over stdio, HTTP and SSE
- **−** AGPL-3.0 license restricts closed-source or hosted derivative use
- **−** Broad scope (org mode, personas, stickers, 20 media plugins) is hard to audit
- **−** Several demo videos are hosted on Bilibili, which may be blocked outside China
- **−** IM support centers on Chinese platforms; Slack and Discord appear only as plugin examples

<sub>no GPU · Docker + Compose · Needs Python 3.11+, LLM provider API key · Models: Anthropic, OpenAI, DeepSeek, Qwen, Kimi · [Repo](https://github.com/openakita/openakita) · [📖 Docs ↗](https://openakita.ai/docs) · [🌐 Site ↗](https://openakita.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/openakita/)</sub>

<a name="moltworker"></a>
### #&#8288;102 [moltworker](https://github.com/cloudflare/moltworker) <sub>score [38](../README.md#-how-we-rank "Score 38/100. Adoption: popular (73) · Freshness: slowing (32) · Maintenance: weak (11) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 9.9k · Apache-2.0 · Mar 2026</sub>

**Cloudflare Worker that runs the OpenClaw assistant inside a Cloudflare Sandbox container.**

Packages the OpenClaw personal assistant (formerly Moltbot/Clawdbot) to run in a Cloudflare Sandbox container fronted by a Worker. It adds an admin UI at /_admin/ for device pairing, Cloudflare Access auth, optional R2 backups every 5 minutes, and Telegram, Discord and Slack channels. The README labels it an unsupported proof of concept.

- **+** Always-on hosting without managing a server; deploys with wrangler and npm run deploy
- **+** Admin UI for approving devices, restarting the gateway and triggering R2 backups
- **+** Model routing through Cloudflare AI Gateway: Anthropic, OpenAI, Groq or Workers AI
- **+** Includes a CDP shim and a cloudflare-browser skill for screenshots and video
- **−** Marked experimental proof of concept, not officially supported, may break without notice
- **−** Needs Workers Paid plan; README estimates about $34.50/month running 24/7
- **−** Data is lost on container restart unless R2 is configured
- **−** Cold start takes 1-2 minutes; setup requires Cloudflare Access and device pairing

<sub>RAM ≥ 4 GB · no GPU · Docker · Needs Cloudflare Workers Paid plan, Cloudflare Sandbox/Containers, Cloudflare Access, Anthropic API key or Cloudflare AI Gateway, R2 (optional) · Models: Anthropic Claude, OpenAI, Groq, Workers AI · [Repo](https://github.com/cloudflare/moltworker) · [📖 Docs ↗](https://developers.cloudflare.com/sandbox/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/moltworker/)</sub>

<a name="agent"></a>
### #&#8288;103 [stakpak/agent](https://github.com/stakpak/agent) <sub>score [34](../README.md#-how-we-rank "Score 34/100. Adoption: niche (28) · Freshness: recent (75) · Maintenance: weak (0) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.9k · Apache-2.0 · Jul 2026</sub>

**Rust DevOps agent that runs on your servers with secret redaction and guardrails.**

Stakpak is a Rust CLI and TUI agent for DevOps work such as Terraform, Kubernetes, CI/CD and deployments. Autopilot mode runs it in the background on cron schedules and takes tasks from Slack, Telegram or Discord. Secrets are substituted so the LLM never sees them. It can also run as an MCP server, MCP proxy or ACP agent for Zed.

- **+** Secret substitution and privacy mode keep credentials and IPs out of the LLM context
- **+** Autopilot runs scheduled agent tasks and routes notifications to Slack, Telegram or Discord
- **+** Works with Anthropic, OpenAI, Gemini or any OpenAI-compatible endpoint such as Ollama
- **+** Also serves as an MCP server, MCP proxy and ACP agent for Zed
- **−** Autopilot requires Docker on the host; 2GB+ RAM recommended
- **−** Remote and combined MCP tool modes need a Stakpak API key
- **−** Rulebooks use stakpak:// URIs, which suggests a dependency on the hosted Stakpak service
- **−** Subagents are off by default and need the --enable-subagents flag

<sub>RAM ≥ 2 GB · no GPU · Docker · Needs Docker (for autopilot), LLM provider API key or OpenAI-compatible endpoint · Models: Anthropic, OpenAI, Gemini, OpenAI-compatible endpoints (Ollama, LM Studio) · [Repo](https://github.com/stakpak/agent) · [📖 Docs ↗](https://stakpak.gitbook.io/docs/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/agent/)</sub>

<a name="clawflows"></a>
### #&#8288;104 [clawflows](https://github.com/nikilster/clawflows) <sub>score [34](../README.md#-how-we-rank "Score 34/100. Adoption: niche (22) · Freshness: active (100) · Maintenance: weak (10) · Agent-ready: minimal (40) (each out of 100, weighted). Penalty: no license. Click for how we rank.") · ⭐ 1.7k · no license · Nov 2026</sub>

**Library of scheduled plain-text workflows for OpenClaw agents.**

ClawFlows is an add-on for OpenClaw that defines agent routines as plain-text WORKFLOW.md files with schedules, and ships 113 prebuilt ones. They cover email triage, morning briefings, smart-home modes, finance checks, calendar prep and dev chores such as PR and dependency review. It installs with a shell script or by asking your OpenClaw agent to install an AGENT.md file.

- **+** 113 prebuilt workflows across home, finance, email, travel and dev tools
- **+** Workflows are plain-text markdown files, easy to read, edit and share
- **+** Each workflow has a defined schedule, replacing scattered cron and heartbeat instructions
- **+** Installs with one curl script or by prompting the agent
- **−** Requires OpenClaw; not usable with other agents
- **−** No license file detected, so reuse terms are unclear
- **−** Installer is piped from curl into bash
- **−** Many workflows need access to email, calendar or smart-home accounts

<sub>no GPU · Needs OpenClaw · [Repo](https://github.com/nikilster/clawflows) · [🌐 Site ↗](https://clawflows.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/clawflows/)</sub>

<a name="metaclaw"></a>
### #&#8288;105 [metaclaw](https://github.com/aiming-lab/metaclaw) <sub>score [33](../README.md#-how-we-rank "Score 33/100. Adoption: known (48) · Freshness: recent (63) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.5k · MIT · Jun 2026</sub>

**Proxy that injects skills and runs RL on live agent conversations.**

MetaClaw is a local proxy between a personal agent (OpenClaw, CoPaw, IronClaw, PicoClaw, ZeroClaw, NanoClaw, NemoClaw, Hermes, or any OpenAI-compatible client) and its LLM API. It injects Markdown skills each turn, summarizes new skills after sessions, and keeps cross-session memory. Optionally it runs LoRA RL training (GRPO) through a Tinker, MinT or Weaver backend, scheduled for sleep or idle windows.

- **+** Auto-configures eight agent types on start; manual OpenAI and Anthropic-compatible endpoints otherwise
- **+** Skills-only mode needs no GPU or training backend, just an LLM API key
- **+** Scheduler defers RL weight updates to sleep, idle or calendar-meeting windows
- **+** Ships a built-in bank of 40+ skills plus cross-session memory
- **−** RL mode depends on external training services (Tinker, MinT or Weaver) and a judge LLM
- **−** Rewrites other agents' config files and restarts their gateways on start
- **−** No Docker or compose files provided
- **−** Default RL judge and evolver models point at OpenAI, adding API cost

<sub>no GPU · Needs OpenAI-compatible LLM API, Tinker, MinT or Weaver (RL mode only), Google Calendar (optional) · Models: OpenAI-compatible APIs, Anthropic /v1/messages, Kimi, Qwen, OpenAI · port 30000 · [Repo](https://github.com/aiming-lab/metaclaw) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/metaclaw/)</sub>

<a name="gpt-ai-assistant"></a>
### #&#8288;106 [gpt-ai-assistant](https://github.com/memochou1993/gpt-ai-assistant) <sub>score [32](../README.md#-how-we-rank "Score 32/100. Adoption: popular (67) · Freshness: slowing (40) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 7.7k · MIT · Jun 2026</sub>

**LINE chatbot backed by the OpenAI API.**

JavaScript application that lets you chat with an OpenAI-backed assistant through the LINE mobile app, using the LINE Messaging API as the chat channel. The README mentions commands such as sum and search, but setup details live on a separate documentation site. The author points to a newer successor, fermi, built on Supabase and OpenRouter.

- **+** Uses LINE as the chat front end, so no custom client app is needed
- **+** MIT license; Dockerfile and Compose file are present in the repo
- **+** Documentation published in English and Chinese
- **−** Tied to the OpenAI API and LINE; other providers or chat apps are not described
- **−** Last release was 2024-07-09; the author points to fermi as the successor
- **−** README has no setup steps or requirements; it defers to the docs site
- **−** Long-term memory and tool actions are not described in the README

<sub>no GPU · Docker + Compose · Needs OpenAI API, LINE Messaging API · Models: OpenAI · [Repo](https://github.com/memochou1993/gpt-ai-assistant) · [📖 Docs ↗](https://memochou1993.github.io/gpt-ai-assistant-docs/en) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/gpt-ai-assistant/)</sub>

<a name="openclaw-studio"></a>
### #&#8288;107 [openclaw-studio](https://github.com/grp06/openclaw-studio) <sub>score [31](../README.md#-how-we-rank "Score 31/100. Adoption: niche (29) · Freshness: recent (63) · Maintenance: weak (0) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.0k · MIT · Jun 2026</sub>

**Web dashboard for managing OpenClaw agents, chat, approvals and cron jobs.**

OpenClaw Studio is a web dashboard that connects to an OpenClaw Gateway over a server-owned WebSocket. It lets you list agents, chat with streamed tool calls and thinking traces, handle exec approvals, and configure cron jobs. The browser talks to Studio over HTTP and SSE, and Studio keeps runtime history in a local SQLite database.

- **+** Starts with one command: npx -y openclaw-studio@latest
- **+** SSE replay survives page refreshes and restarts via SQLite runtime.db
- **+** Covers agent creation, cron jobs and exec approvals in one UI
- **+** Documents local, Tailscale and SSH-tunnel setups for remote gateways
- **−** Requires a separate running OpenClaw Gateway and its token; not standalone
- **−** No Docker or compose files provided
- **−** Non-loopback binding requires STUDIO_ACCESS_TOKEN and a cookie step per browser
- **−** Native better-sqlite3 module can fail on Node version mismatch

<sub>no GPU · Needs Node.js 20.9+, OpenClaw Gateway, SQLite (better-sqlite3), Tailscale (optional) · port 3000 · [Repo](https://github.com/grp06/openclaw-studio) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/openclaw-studio/)</sub>

<a name="openloomi"></a>
### #&#8288;108 [openloomi](https://github.com/melandlabs/openloomi) <sub>score [31](../README.md#-how-we-rank "Score 31/100. Adoption: niche (4) · Freshness: active (98) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.0k · Apache-2.0 · Sep 2026</sub>

**Desktop attention agent that surfaces work decisions from connected tools.**

OpenLoomi is a Tauri desktop app (TypeScript, Rust) that runs a resident agent named Loomi. It pulls commits, issues, emails and docs from connected tools into a memory layer, then raises reminders and decision cards, including a 9 AM to-do and 6 PM recap. It also answers inside Telegram, WhatsApp, iMessage, QQ and Lark/Feishu, and ships skills and plugins for Claude Code, Codex, OpenCode, Hermes and OpenClaw.

- **+** Installers for macOS (Intel, Apple Silicon), Windows and Linux (.deb, .rpm, x64 and ARM64)
- **+** Chat connectors for Telegram, WhatsApp, iMessage, QQ and Lark/Feishu
- **+** Skills and marketplace plugins let Claude Code and Codex reuse its memory and connectors
- **+** Local-first storage with AES-256 encryption and access logs, per the README
- **−** README calls it early-stage software and asks users to report what is broken
- **−** Screen-context features require granting access to your screen and many work accounts
- **−** Building from source needs Node.js 22+, pnpm 9+ and Rust 1.75+

<sub>Needs Node.js 22+ (build), pnpm 9+ (build), Rust 1.75+ (build) · [Repo](https://github.com/melandlabs/openloomi) · [📖 Docs ↗](https://openloomi.ai/docs) · [🌐 Site ↗](https://openloomi.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/openloomi/)</sub>

<a name="openclaw-china-docker"></a>
### #&#8288;109 [openclaw-china-docker](https://github.com/justlovemaki/openclaw-china-docker) <sub>score [26](../README.md#-how-we-rank "Score 26/100. Adoption: popular (50) · Freshness: slowing (37) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.7k · GPL-3.0 · Apr 2026</sub>

**OpenClaw image preloaded with Feishu, DingTalk, QQ and WeCom chat plugins.**

A Docker image and compose setup that bundles OpenClaw with IM channel plugins for Feishu, DingTalk, QQ bot and WeCom, plus Agent Reach, Playwright, FFmpeg and Chinese TTS. Configuration is generated from environment variables via .env.example or .env.minimal. Optional Docker-in-Docker sandboxing isolates Python and shell execution. The README marks the project as paused.

- **+** Preinstalls Feishu, DingTalk, QQ bot and WeCom plugins in one image
- **+** Config generated from environment variables; full and minimal .env templates
- **+** Optional Docker sandbox mode for running Python and shell code
- **+** Accepts OpenAI- and Claude-protocol API endpoints
- **−** README states updates are paused
- **−** Docs and README are in Chinese only
- **−** Sandbox mode needs the host Docker socket mounted into the container
- **−** No tagged releases; relies on upstream OpenClaw and third-party plugins

<sub>no GPU · Docker + Compose · Needs Docker, Docker Compose, LLM API (OpenAI or Claude protocol) · Models: OpenAI-compatible API, Claude API · [Repo](https://github.com/justlovemaki/openclaw-china-docker) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/openclaw-china-docker/)</sub>

<a name="chatgpt-siri"></a>
### #&#8288;110 [chatgpt-siri](https://github.com/yue-yang/chatgpt-siri) <sub>score [25](../README.md#-how-we-rank "Score 25/100. Adoption: known (50) · Freshness: slowing (34) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.7k · MIT · Feb 2026</sub>

**Apple Shortcuts that let Siri chat with OpenAI-compatible APIs.**

A set of downloadable iCloud Shortcuts that send Siri voice input to the OpenAI chat completions API and read the reply aloud. Version 1.3 accepts a custom OpenAI-compatible URL, model name and API key, with DeepSeek and OpenRouter given as examples. It keeps conversation context, supports "new chat" and "quit chat" commands, and can log chats to txt files in iCloud Drive.

- **+** No server or install: runs as an Apple Shortcut on iPhone, iPad, Mac, HomePod and CarPlay
- **+** Custom API URL, model and key work with OpenAI, DeepSeek, OpenRouter and other compatible endpoints
- **+** Editable system message; duplicate the shortcut to make separate personas
- **+** Chat logs with timestamps and token counts saved to iCloud Drive (v1.2+)
- **−** Apple-only; depends on the Shortcuts app and Siri voice recognition
- **−** Requires a paid API key; the model runs remotely, not locally
- **−** Shortcuts have no version management, so updates mean re-importing a new copy
- **−** Siri may misrecognize the default name 'ChatGPT'; renaming is recommended

<sub>no GPU · Needs Apple Shortcuts and Siri, OpenAI-compatible API key, iCloud Drive (for chat logs) · Models: gpt-5.2, gpt-5, gpt-5-mini, gpt-5-nano, gpt-4o · [Repo](https://github.com/yue-yang/chatgpt-siri) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/chatgpt-siri/)</sub>

<a name="paperdebugger"></a>
### #&#8288;111 [paperdebugger](https://github.com/paperdebugger/paperdebugger) <sub>score [25](../README.md#-how-we-rank "Score 25/100. Adoption: niche (17) · Freshness: recent (62) · Maintenance: weak (0) · Agent-ready: none (15) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.6k · AGPL-3.0 · Jul 2026</sub>

**Chrome extension that adds an AI writing and review assistant to Overleaf.**

PaperDebugger is a Chrome extension that adds a chat panel to Overleaf projects. It reads the LaTeX project, suggests edits, inserts responses or comments, and offers prompt templates. The Go backend (Gin, gRPC, MongoDB, OpenAI API) can be self-hosted, and the XtraMCP engine adds literature-grounded research, review-style critique and citation checks.

- **+** Works inside the Overleaf editor with one-click insertion of responses and comments
- **+** Read-only access to the project: it suggests changes but does not modify files
- **+** XtraMCP adds citation verification and conference-style review passes
- **+** Backend can be self-hosted by setting a custom endpoint in the extension
- **−** Tied to Overleaf and Chrome; no standalone or other-editor use
- **−** Backend lists only the OpenAI API for AI; local models are not mentioned
- **−** Self-hosting needs Go services and MongoDB; setup is deferred to DEVELOPMENT.md
- **−** README notes ongoing work on long-term reliability issues

<sub>no GPU · Docker · Needs Chrome, Overleaf, MongoDB, OpenAI API · Models: OpenAI API · [Repo](https://github.com/paperdebugger/paperdebugger) · [🌐 Site ↗](https://chromewebstore.google.com/detail/paperdebugger/dfkedikhakpapbfcnbpmfhpklndgiaog) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/paperdebugger/)</sub>

<a name="freetodo"></a>
### #&#8288;112 [freetodo](https://github.com/freeu-group/freetodo) <sub>score [23](../README.md#-how-we-rank "Score 23/100. Adoption: known (38) · Freshness: quiet (27) · Maintenance: weak (0) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.5k · custom license · Feb 2026</sub>

**AI todo manager with task breakdown, calendar views, and chat panel.**

FreeTodo is a todo app with a FastAPI backend (SQLite and ChromaDB) and a Next.js frontend, plus an Electron desktop build for Windows and macOS. An AI chat panel breaks tasks into subtasks through a questionnaire flow and extracts todos from conversation replies. It also offers nested tasks, four priority levels, tags, and day/week/month calendar views with drag-and-drop scheduling.

- **+** Unlimited task nesting with four priority levels, tags, deadlines and notes
- **+** Drag-and-drop scheduling on day, week and month calendar views
- **+** Customizable multi-panel layout (todos, chat, detail) with English and Chinese UI
- **+** Local SQLite plus ChromaDB storage, with editable prompts in prompt.yaml
- **−** Backend and frontend must be started separately; no Docker or compose files
- **−** Custom FreeU Community License adds commercial-use conditions to Apache 2.0
- **−** Voice input, auto-classification and reminders are still unchecked on the roadmap

<sub>GPU optional · Needs Python 3.12, uv, Node.js 20+, pnpm, SQLite, ChromaDB · port 3001 · [Repo](https://github.com/freeu-group/freetodo) · [📖 Docs ↗](https://freeyou.club/lifetrace/introduction.html) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/freetodo/)</sub>

<a name="phantom"></a>
### #&#8288;113 [phantom](https://github.com/ghostwright/phantom) <sub>score [22](../README.md#-how-we-rank "Score 22/100. Adoption: niche (15) · Freshness: slowing (44) · Maintenance: weak (0) · Agent-ready: minimal (40) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.5k · Apache-2.0 · May 2026</sub>

**Self-hosted agent on its own VM, reachable via Slack, web chat and email.**

Phantom is a Bun/TypeScript agent that runs on a dedicated machine, talks to users through Slack, Telegram, email, webhooks and a web chat at /chat, and keeps vector memory in Qdrant. It can install software, register its own MCP tools at runtime, and serve pages on a public URL. After each session a self-evolution pipeline proposes config changes, checked by five validation gates and LLM judges, with versioned rollback.

- **+** Seven model providers via YAML: Anthropic, Z.AI, OpenRouter, Ollama, vLLM, LiteLLM, custom endpoints
- **+** Three-tier vector memory on Qdrant, with Ollama embeddings, persists across sessions
- **+** Exposes an MCP server so Claude Code or other Phantoms can query it
- **+** Evolved config changes are versioned and can be diffed and rolled back
- **−** Docker socket mount gives root-equivalent access to the host daemon; needs a dedicated VM
- **−** Setup needs Qdrant and Ollama containers plus Slack tokens, beyond the agent itself
- **−** Agent builds infrastructure autonomously, which raises the risk surface on its host
- **−** No tagged release; README examples are mostly anecdotes from production instances

<sub>GPU optional · Docker + Compose · Needs Qdrant, Ollama (embedding model), SQLite, Docker, Slack (optional), Resend (optional, email) · Models: Anthropic Claude, Z.AI GLM, OpenRouter, Ollama, vLLM · port 3100 · [Repo](https://github.com/ghostwright/phantom) · [📖 Docs ↗](https://github.com/ghostwright/phantom/tree/main/docs) · [🌐 Site ↗](https://ghostwright.dev/phantom) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/phantom/)</sub>

<a name="chatgpt-telegram-bot"></a>
### #&#8288;114 [chatgpt-telegram-bot](https://github.com/yym68686/chatgpt-telegram-bot) <sub>score [18](../README.md#-how-we-rank "Score 18/100. Adoption: niche (10) · Freshness: slowing (35) · Maintenance: weak (17) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.3k · GPL-3.0 · Apr 2026</sub>

**Telegram bot that chats with OpenAI-compatible APIs, with search and file Q&A.**

TeleChat is a Python Telegram bot that forwards conversations to any OpenAI-format chat completions endpoint, including one-api, new-api and uni-api. It handles voice, image and PDF/TXT/MD/Python file questions, streams replies, and offers optional plugins for DuckDuckGo/Google search, URL and arXiv summaries, and a code interpreter. Per-user config isolation, whitelists and admin lists are set through environment variables or the /info command.

- **+** Works with any OpenAI-compatible endpoint, plus one-api, new-api and uni-api backends
- **+** Per-user config isolation, whitelist, blacklist, admin and group lists, and group topic mode
- **+** Optional plugins: web search, URL and arXiv summaries, code interpreter, image generation
- **+** Many deployment paths: Docker, Compose, fly.io, Koyeb, Zeabur, Replit, or plain Python
- **−** Native support limited to OpenAI format; Anthropic, Gemini and others need the separate uni-api proxy
- **−** Plugin code lives in the aient git submodule, so clones need --recurse-submodules
- **−** No long-term memory; history resets on a timer (RESET_TIME, default 3600 seconds)
- **−** GPL-3.0 license and no tagged releases; deployments track the latest Docker image

<sub>no GPU · Docker + Compose · Needs Telegram bot token (BotFather), OpenAI-compatible API key and endpoint, Python >= 3.10 or Docker · Models: OpenAI-compatible chat completions APIs, one-api / new-api, uni-api (for Anthropic, Gemini, etc.) · port 8080 · [Repo](https://github.com/yym68686/chatgpt-telegram-bot) · [▶️ Demo ↗](https://t.me/chatgpt68_bot) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/chatgpt-telegram-bot/)</sub>

<a name="open-health"></a>
### #&#8288;115 [open-health](https://github.com/openhealthforall/open-health) <sub>score [16](../README.md#-how-we-rank "Score 16/100. Adoption: popular (53) · Freshness: quiet (1) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.0k · AGPL-3.0 · Jan 2026</sub>

**Web app that parses personal health records and chats about them with an LLM.**

OpenHealth is a Next.js app that takes health inputs such as blood tests, checkup data, family history and symptoms, parses them into structured data, and uses that as context for chat with an LLM. It supports hosted models (GPT, Claude, Gemini, DeepSeek-V3) and local ones through Ollama, and can parse documents locally with docling. Parsing currently runs in a separate Python server.

- **+** Can run fully local: docling for parsing, Ollama for the LLM
- **+** Works with LLaMA, DeepSeek-V3, GPT, Claude and Gemini
- **+** Docker/Podman Compose setup with a .env file, served on port 3000
- **+** Converts uploaded health data into structured files used as chat context
- **−** Parsing runs in a separate Python server, with a planned TypeScript migration
- **−** Last release was 2025-02-21, so tagged releases lag behind recent commits
- **−** Apple Health, Google Fit and wearable sources appear only in the diagram, not the source list
- **−** AGPL-3.0 license restricts closed-source network deployments

<sub>GPU optional · Docker + Compose · Needs Docker or Podman Compose, Ollama (for local LLMs), docling (for local parsing), Python parsing server · Models: LLaMA, DeepSeek-V3, GPT, Claude, Gemini · port 3000 · [Repo](https://github.com/openhealthforall/open-health) · [▶️ Demo ↗](https://qna.open-health.me/) · [🌐 Site ↗](https://www.open-health.me/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/open-health/)</sub>

<a name="openclawinstaller"></a>
### #&#8288;116 [openclawinstaller](https://github.com/miaoxworld/openclawinstaller) <sub>score [13](../README.md#-how-we-rank "Score 13/100. Adoption: known (47) · Freshness: quiet (29) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Penalty: no license. Click for how we rank.") · ⭐ 3.4k · no license · Mar 2026</sub>

**Shell installer and config menu for the OpenClaw personal AI assistant.**

A Shell script that installs OpenClaw through npm on macOS and Linux, then walks through model provider, identity and messaging channel setup. It starts the OpenClaw gateway and provides a menu (config-menu.sh) for providers such as Anthropic, OpenAI, Gemini, OpenRouter, Groq, Mistral and Ollama, and channels such as Telegram, Discord, WhatsApp, Slack and Feishu. The assistant itself lives in the separate OpenClaw repository.

- **+** One curl-pipe command installs dependencies and OpenClaw, then starts the gateway
- **+** Menu covers 7 provider families, with custom base URLs for OneAPI/NewAPI proxies
- **+** Step-by-step setup guides for Telegram, Discord, Feishu and WhatsApp
- **+** Feishu uses WebSocket long connection, so no public webhook endpoint is needed
- **−** Only an installer; the assistant itself is the separate openclaw/openclaw project
- **−** README is written mainly in Chinese
- **−** Needs Node.js 22+ and supports only macOS and Linux
- **−** README warns the assistant needs full computer access; avoid your main machine

<sub>RAM ≥ 2 GB · no GPU · Docker + Compose · Needs Node.js 22+, npm, openclaw · Models: Anthropic Claude, OpenAI GPT, Google Gemini, OpenRouter, Groq · [Repo](https://github.com/miaoxworld/openclawinstaller) · [📖 Docs ↗](https://clawd.bot/docs) · [🌐 Site ↗](https://clawd.bot) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/openclawinstaller/)</sub>

<a name="nativemindextension"></a>
### #&#8288;117 [nativemindextension](https://github.com/nativemindbrowser/nativemindextension) <sub>score [13](../README.md#-how-we-rank "Score 13/100. Adoption: niche (7) · Freshness: slowing (37) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.1k · AGPL-3.0 · Mar 2026</sub>

**Browser extension for chatting with pages, PDFs and images using local models.**

NativeMind is a Vue 3/TypeScript browser extension for Chrome and Firefox that adds an assistant backed by a local Ollama server or an in-browser WebLLM model. It summarizes and translates pages, chats with PDFs and images, offers writing tools, and keeps conversation memory across tabs. No account is required, and it works offline once a model is downloaded.

- **+** In-page sidebar and right-click actions avoid copy-paste into a separate chat
- **+** Uses local Ollama models; no account or cloud API required
- **+** WebLLM option (Qwen3-0.6B) allows a trial without installing Ollama
- **+** Page translation, PDF chat and image chat are built in
- **−** Full capability needs a separately installed Ollama server on port 11434
- **−** WebLLM mode is labeled trial support and the README names only a small model
- **−** AGPL-3.0 license may restrict some commercial reuse
- **−** Edge shown as coming soon in badge, yet install text lists Edge as supported

<sub>GPU optional · Needs Ollama, Chrome, Firefox, Brave or Edge browser · Models: Ollama models (Qwen, Llama, Gemma, Mistral, Phi, DeepSeek, gpt-oss), WebLLM (Qwen3-0.6B) · port 11434 · README: alternative to ChatGPT · [Repo](https://github.com/nativemindbrowser/nativemindextension) · [🌐 Site ↗](https://nativemind.app) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/nativemindextension/)</sub>

<sub>Written from each project README and checked facts; see [how this works](../README.md#-how-this-works). Wrong? [Tell us](https://github.com/archestack/best-of-ai/issues/new/choose).</sub>
