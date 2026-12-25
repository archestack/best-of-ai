# 🔁 Workflow automation with AI reviews · Best of Open-Source AI

Workflow and integration platforms with AI steps or agent nodes, for wiring models into the rest of your tools. Back to the [leaderboard](../README.md#-workflow-automation-with-ai).

<sub>🌐 Also on the web: [Workflow automation with AI on archestack.com](https://archestack.com/best-of-ai/automation/), each project on its own page.</sub>

<a name="n8n"></a>
### 🥇 [n8n](https://github.com/n8n-io/n8n) <sub>score [94](../README.md#-how-we-rank "Score 94/100. Adoption: widely used (100) · Freshness: active (100) · Maintenance: healthy (91) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 216k · custom license · Dec 2026</sub>

**Visual workflow builder with AI agent nodes and 1500+ integrations.**

n8n is a node-based workflow automation platform written in TypeScript, with AI agent and LangChain nodes alongside integrations for 1500+ services. Workflows can include JavaScript, Python and npm packages, and connect to OpenAI, Anthropic, Google or open-source models. It can be self-hosted or run in n8n's cloud, under the Sustainable Use License (fair-code, not OSI open source).

- **+** 1500+ integrations and 9,000+ workflow templates
- **+** Mixes visual nodes with JavaScript, Python and npm packages
- **+** Not tied to one model provider: OpenAI, Anthropic, Google or open models
- **+** Supports human approval steps in AI workflows
- **−** Sustainable Use License limits commercial use; not OSI open source
- **−** Role-based access and audit trails are tied to the Enterprise license
- **−** Source-available fair-code license may block some self-hosting uses
- **−** Enterprise features are separated from the community edition

<sub>Needs Docker (for quick start) · Models: OpenAI, Anthropic, Google, open-source models · port 5678 · [Repo](https://github.com/n8n-io/n8n) · [📖 Docs ↗](https://docs.n8n.io) · [🌐 Site ↗](https://n8n.io) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/n8n/)</sub>

<a name="activepieces"></a>
### 🥈 [Activepieces](https://github.com/activepieces/activepieces) <sub>score [88](../README.md#-how-we-rank "Score 88/100. Adoption: widely used (85) · Freshness: active (100) · Maintenance: fair (80) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 26k · custom license · Dec 2026</sub>

**Self-hosted workflow automation with TypeScript integrations, alternative to Zapier.**

Activepieces is a no-code workflow builder with loops, branches, auto retries, HTTP calls and npm-backed code steps, and flows are versioned. Integrations are called pieces: TypeScript npm packages, 280+ of which are exposed as MCP servers for Claude Desktop, Cursor or Windsurf. It also has AI pieces for several providers, human-in-the-loop approvals, and chat and form triggers.

- **+** Pieces are open-source TypeScript npm packages with hot reloading for local development
- **+** 280+ pieces usable as MCP servers from Claude Desktop, Cursor or Windsurf
- **+** Flows are versioned and support loops, branches and auto retries
- **+** Built-in approval, delay, chat and form triggers for human-in-the-loop flows
- **−** Enterprise features sit under a separate commercial license, not MIT
- **−** Automation-first; AI agents are one feature rather than the core design
- **−** README claims of 200+ and 280+ pieces are inconsistent

<sub>no GPU · Docker + Compose · Compose runs PostgreSQL, Redis · Models: OpenAI · [Repo](https://github.com/activepieces/activepieces) · [📖 Docs ↗](https://www.activepieces.com/docs) · [🌐 Site ↗](https://activepieces.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/activepieces/)</sub>

<a name="youtube-automation-agent"></a>
### 🥉 [youtube-automation-agent](https://github.com/darkzogx/youtube-automation-agent) <sub>score [79](../README.md#-how-we-rank "Score 79/100. Adoption: popular (67) · Freshness: active (100) · Maintenance: healthy (97) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 5.8k · MIT · Dec 2026</sub>

**Agent that researches, produces and schedules YouTube videos after your approval.**

Node.js app that runs a YouTube channel pipeline on your own machine: topic research, scripts, narration, images, MP4 assembly, metadata, and scheduled uploads through the YouTube Data API. Every video waits for fact review, media-rights confirmation, and your approval before publishing. A dashboard on port 3456 covers review, scene repair, and analytics-based lessons that apply only after you approve them.

- **+** Nothing uploads without approval; simulated or placeholder media cannot be approved
- **+** Eight text providers or OpenRouter, five AI video providers, plus free local slideshow rendering
- **+** Each generation stage is checkpointed, so a crash resumes instead of restarting
- **+** Built-in schedule for generation, publishing, analytics, comment sync and weekly review
- **−** Requires Google Cloud OAuth setup; Testing-mode sign-in expires every 7 days
- **−** No Docker or compose files; setup is git clone, npm install and Playwright Chromium
- **−** Narration and images need API keys; AI video clips are paid
- **−** Built around a single operator and channel; multi-user support is not described

<sub>no GPU · Docker + Compose · Needs Node.js 18.17+, YouTube Data API v3 credentials, Playwright Chromium, ffmpeg-static, text provider API key · Models: Gemini, OpenAI, OpenRouter, Kimi, MiMo · port 3456 · [Repo](https://github.com/darkzogx/youtube-automation-agent) · [📖 Docs ↗](https://github.com/darkzOGx/youtube-automation-agent/blob/HEAD/docs/features.md) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/youtube-automation-agent/)</sub>

<a name="aitoearn"></a>
### #&#8288;4 [aitoearn](https://github.com/yikart/aitoearn) <sub>score [78](../README.md#-how-we-rank "Score 78/100. Adoption: widely used (91) · Freshness: active (100) · Maintenance: fair (59) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 31k · MIT · Dec 2026</sub>

**AI agent that creates and publishes social media content across 14+ platforms.**

AiToEarn is a TypeScript platform where an agent generates video and image-text posts, then schedules and publishes them to Douyin, Xiaohongshu, TikTok, YouTube, Instagram, X and others. It also includes a browser extension for automated likes and comment replies, and a marketplace for paid promotion tasks (CPS, CPE, CPM). It runs as a hosted service at aitoearn.cn and aitoearn.ai, via MCP, or self-hosted with docker compose on port 8080.

- **+** Publishes to 14+ platforms, domestic and overseas, from one calendar
- **+** Exposes an MCP endpoint plus plugins for Claude Code, Codex and others
- **+** Self-hosts with docker compose; no manual database install per README
- **+** MIT license; hosted China and international versions available
- **−** Self-hosted OAuth for social platforms effectively needs the official Relay service
- **−** Generation relies on external video and image model providers, not local models
- **−** External pull requests are not accepted; changes are scheduled by the core team
- **−** README is Chinese-first; China and international accounts do not share authorization

<sub>Compose · Needs Docker Compose, Relay service for platform OAuth, AI model provider APIs, Node 20.18.x · Models: Grok, Veo, Seedance 2.0, HappyHorse 1.0, Nano Banana · port 8080 · [Repo](https://github.com/yikart/aitoearn) · [▶️ Demo ↗](https://aitoearn.ai/) · [📖 Docs ↗](https://docs.aitoearn.ai/zh/home) · [🌐 Site ↗](https://aitoearn.ai/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/aitoearn/)</sub>

<a name="bytechef"></a>
### #&#8288;5 [bytechef](https://github.com/bytechefhq/bytechef) <sub>score [70](../README.md#-how-we-rank "Score 70/100. Adoption: niche (7) · Freshness: active (100) · Maintenance: healthy (96) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.1k · custom license · Dec 2026</sub>

**Visual workflow automation with AI agent steps and 250+ connectors.**

ByteChef is a Java workflow automation platform where an AI Agent component runs as one step in a durable workflow, with tool calling, memory, guardrails and knowledge bases. Runs are persisted on the Atlas runtime and resume from the task they reached. It ships 250+ connectors that double as agent and MCP tools, plus an embedded edition for SaaS products.

- **+** Agent is a workflow step; failed or approval-paused runs resume from the last task
- **+** 250+ connectors usable as agent tools and exposable as MCP tools
- **+** Consumes external MCP servers and publishes workflows as an MCP server
- **+** Core under Apache 2.0; JavaScript, Python and Ruby code steps on GraalVM
- **−** AI Copilot, workflows-as-APIs and Git integration are Enterprise-only
- **−** SSO/SAML, advanced RBAC and AI gateway are still in development
- **−** Embedded H2 mode is evaluation only, with no migration path to PostgreSQL
- **−** Agent skills and evaluations are not yet released

<sub>no GPU · Docker + Compose · Needs Docker, PostgreSQL (pgvector for knowledge base) · Models: OpenAI, Anthropic, Azure OpenAI, Amazon Bedrock, Google Gemini · port 8080 · [Repo](https://github.com/bytechefhq/bytechef) · [📖 Docs ↗](https://docs.bytechef.io) · [🌐 Site ↗](https://www.bytechef.io) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/bytechef/)</sub>

<a name="autocua"></a>
### #&#8288;6 [autocua](https://github.com/computeruseagent/autocua) <sub>score [69](../README.md#-how-we-rank "Score 69/100. Adoption: known (38) · Freshness: active (100) · Maintenance: healthy (93) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.5k · MIT · Dec 2026</sub>

**AI agent for automating desktop, browser and mobile tasks.**

AutoCua runs tasks from a Python call, a desktop app or Telegram. It controls desktop apps on macOS, Windows and Linux with OS-level mouse and keyboard events, drives Chrome through an extension, and works with physical and simulated iOS and Android devices.

- **+** Combines accessibility trees and OCR so models can select numbered screen elements.
- **+** Supports 66 models across 12 providers.
- **+** Ships prebuilt Rust browser and Android agents for Windows x64, Apple Silicon and Linux x86_64.
- **−** iOS automation requires macOS, full Xcode and a manual WebDriverAgent setup.
- **−** Phone automation from Python requires USB. Wi-Fi is available through the desktop app.
- **−** Linux desktop control requires distro packages for accessibility and input.
- **−** Windows tasks stop at UAC prompts unless the Interception driver is installed.

<sub>GPU optional · Needs Python 3.10+, Google Chrome for browser mode, AT-SPI, GTK and XDG RemoteDesktop portal for Linux desktop control, Xcode and WebDriverAgent v15.1.1 for iOS, adb for Android, Hypervisor for Android emulation · Models: gemini-3.8-flash via OpenRouter, claude-sonnet-5 via Anthropic · [Repo](https://github.com/computeruseagent/autocua) · [📖 Docs ↗](https://github.com/ComputerUseAgent/AutoCua/blob/main/agent_capabilities.md) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/autocua/)</sub>

<a name="openoutreach"></a>
### #&#8288;7 [openoutreach](https://github.com/eracle/openoutreach) <sub>score [68](../README.md#-how-we-rank "Score 68/100. Adoption: popular (57) · Freshness: active (100) · Maintenance: fair (56) · Agent-ready: minimal (40) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.1k · GPL-3.0 · Dec 2026</sub>

**CLI that finds B2B leads from a product description and emails them.**

OpenOutreach is a Python CLI that takes a product description and target market, discovers matching people through BetterContact's Lead Finder, and has an LLM qualify each one with a written reason. It then buys verified work emails for the leads that pass a confidence gate and sends openers from your own SMTP/IMAP mailbox. It orchestrates two separate packages, OpenOutFind and OpenOutSend, and can also export leads as CSV.

- **+** No list upload needed; input is a product description and target market
- **+** Each lead exports with a written reason for the fit verdict
- **+** CSV columns match Instantly and Smartlead importers without mapping
- **+** Discovery is free; credits are spent only on verified work emails
- **−** Depends on BetterContact, a paid third-party data provider, for discovery and emails
- **−** Learning loop is stated to be not yet shown to beat random picking
- **−** Needs an LLM API key and a mailbox app password before first run
- **−** README says Apache 2.0 while detected license is GPL-3.0

<sub>no GPU · Needs BetterContact API key, SMTP/IMAP mailbox with app password, uv · Models: OpenAI, Anthropic, OpenAI-compatible endpoints · [Repo](https://github.com/eracle/openoutreach) · [🌐 Site ↗](https://openoutreach.app/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/openoutreach/)</sub>

<a name="okou"></a>
### #&#8288;8 [okou](https://github.com/okou-ai/okou) <sub>score [67](../README.md#-how-we-rank "Score 67/100. Adoption: niche (14) · Freshness: active (100) · Maintenance: healthy (100) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.2k · custom license · Dec 2026</sub>

**Workspace agent that does cross-tool jobs from Slack and saves them as workflows.**

Okou is a workspace agent you @mention in Slack or chat to do work across connected tools such as Gmail, GitHub, Linear, HubSpot and Notion. Repeated jobs can be saved as shared workflows and run on a schedule or trigger. Each task runs in its own Firecracker microVM, and outbound actions like email or ad spend stop as drafts for approval.

- **+** Each task runs in its own Firecracker microVM; credentials stay in the sandbox
- **+** Per-tool read/write permissions per agent; shared workflows run with each user's own access
- **+** Model provider chosen per run or agent: Anthropic, OpenAI, DeepSeek, Google
- **+** Lists 3,000+ connectors and 30+ ready-made workflow recipes
- **−** README has no self-hosting steps; no Dockerfile or compose file detected
- **−** License is not identified (NOASSERTION); terms are only in the LICENSE file
- **−** README is written around the hosted product; sign-up and Slack install are the entry points
- **−** Email and ad actions are drafted, not sent, so a human must approve each one

<sub>Docker · Needs Slack · Models: Anthropic, OpenAI, DeepSeek, Google · [Repo](https://github.com/okou-ai/okou) · [🌐 Site ↗](https://www.okou.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/okou/)</sub>

<a name="flyto-core"></a>
### #&#8288;9 [flyto-core](https://github.com/flytohub/flyto-core) <sub>score [53](../README.md#-how-we-rank "Score 53/100. Adoption: niche (0) · Freshness: active (100) · Maintenance: fair (75) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 484 · Apache-2.0 · Nov 2026</sub>

**Python engine that runs YAML workflows of browser, API and file steps.**

flyto-core is the Python execution engine behind Flyto2. It ships 482 registered modules and 41 built-in recipes covering browser automation, APIs, files and data, and can be driven from Python, YAML workflows, a local HTTP API or an MCP server. Each run keeps a per-step record, with checkpoints and replay where safe.

- **+** Per-step run records, with checkpoints and replay where safe
- **+** Usable from Python, YAML, local HTTP API or MCP
- **+** 482 modules and 41 built-in recipes ready to run
- **+** Checks reported tool evidence against the action's contract
- **−** ROS 2 robot support still lacks full end-to-end hardware sign-off
- **−** Physical device actions need a trusted host to approve them
- **−** Browser recipes need Playwright and a Chromium install
- **−** README gives no LLM or model integration details

<sub>no GPU · Docker · Needs Python, Playwright, Chromium · [Repo](https://github.com/flytohub/flyto-core) · [🌐 Site ↗](https://flyto2.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/flyto-core/)</sub>

<a name="roubao"></a>
### #&#8288;10 [roubao](https://github.com/turbo1123/roubao) <sub>score [51](../README.md#-how-we-rank "Score 51/100. Adoption: known (33) · Freshness: active (84) · Maintenance: fair (54) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.4k · MIT · Dec 2026</sub>

**AI agent that operates apps on your iPhone.**

Roubao 2.0 reads iPhone screenshots and uses taps, swipes, and text input to complete tasks across apps. It runs the task loop on iOS 26+ over Wi-Fi or cellular and sends screenshots and task context to a configured model API. It can resume from checkpoints and generate PDF reports you can revise in the same conversation.

- **+** Runs over cellular after setup, with the Mac disconnected.
- **+** Pauses for user decisions, sends a local notification, and resumes after an answer.
- **+** Generates PDFs with screenshots and supports native preview and sharing.
- **−** Initial setup requires a Mac, USB, Xcode, signing, and a device pairing file.
- **−** The iPhone must stay unlocked during tasks.
- **−** Free Apple signing usually expires after seven days and requires a separate VPN app.
- **−** Model inference requires internet access and sends screenshots to the configured provider.

<sub>Needs iOS 26+, Developer Mode, Local VPN, Networked model API, Mac, USB, Xcode, and Rust for initial setup, LocalDevVPN for free Apple Personal Teams · Models: Configurable vision model API with a base URL, API key, and model ID · [Repo](https://github.com/turbo1123/roubao) · [▶️ Demo ↗](https://www.youtube.com/watch?v=H0GKo_TD2i4) · [📖 Docs ↗](https://github.com/turbo1123/roubao/blob/cfa53e7a921f842dea747f9890d5b8b41a2e6894/ios/docs/INSTALL.md) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/roubao/)</sub>

<a name="turix-cua"></a>
### #&#8288;11 [turix-cua](https://github.com/turixai/turix-cua) <sub>score [41](../README.md#-how-we-rank "Score 41/100. Adoption: known (48) · Freshness: active (87) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.2k · MIT · Sep 2026</sub>

**AI agent that automates desktop apps from text instructions.**

TuriX turns text instructions into actions in desktop apps such as Excel, Outlook and Safari. It lets you configure separate models for each agent role, including local vision models through Ollama, and exposes desktop actions to Claude Desktop over MCP.

- **+** Operates desktop apps without app-specific APIs.
- **+** Accepts local Ollama models for every agent role.
- **+** Resumes interrupted tasks from saved memory.
- **+** Uses Markdown playbooks to guide multi-step tasks.
- **−** Manual macOS setup requires macOS 15+ and Accessibility permissions.
- **−** Safari control requires Remote Automation and JavaScript from Apple Events.
- **−** Windows and Linux setup require separate branches.
- **−** Brain, actor and memory models must each be configured.

<sub>Needs Python 3.12 for manual setup, Conda 22.9+ for the documented manual setup · Models: TuriX Brain, TuriX Actor, Ollama with Llama 3.2 Vision, Qwen3-VL, Custom OpenAI, Google and Anthropic models via code changes · [Repo](https://github.com/turixai/turix-cua) · [🌐 Site ↗](https://www.ngtechai.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/turix-cua/)</sub>

<sub>Written from each project README and checked facts; see [how this works](../README.md#-how-this-works). Wrong? [Tell us](https://github.com/archestack/best-of-ai/issues/new/choose).</sub>
