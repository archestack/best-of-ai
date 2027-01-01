# 🧩 Agent platforms reviews · Best of Open-Source AI

Visual or code-first builders for agents and workflows, with orchestration, tools and deployment. Back to the [leaderboard](../README.md#-agent-platforms).

<sub>🌐 Also on the web: [Agent platforms on archestack.com](https://archestack.com/best-of-ai/agent-platforms/), each project on its own page.</sub>

<a name="autogpt"></a>
### 🥇 [AutoGPT](https://github.com/significant-gravitas/autogpt) <sub>score [96](../README.md#-how-we-rank "Score 96/100. Adoption: widely used (100) · Freshness: active (100) · Maintenance: healthy (92) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 189k · custom license · Dec 2026</sub>

**Role-based AI agents coordinated by one lead agent, plus a visual workflow builder.**

AutoGPT is a platform where a coordinator agent (Otto) hands work to configurable specialist agents called Experts, each with its own instructions, skills and connected apps. It also has a block-based visual workflow builder and a workflow marketplace. It runs as a paid hosted service or self-hosted from a single Docker image with your own model credentials.

- **+** Single-container Docker image for self-hosting, plus an installer for Linux, macOS and Windows
- **+** Visual builder with branching logic and a marketplace of reusable workflows
- **+** Per-Expert account access and spending controls
- **+** Self-hosting accepts your own model credentials or a local model
- **−** Platform code is Polyform Shield, not OSI open source; only classic/ is MIT
- **−** Hosted Platform is paid; built-in model access is not included when self-hosting
- **−** README gives no RAM or GPU requirements; they are in the linked guide
- **−** Original standalone agent moved to classic/; main README centers on the platform

<sub>Needs Docker, model provider credentials or a local model · Models: bring-your-own model credentials, local models · port 3000 · [Repo](https://github.com/significant-gravitas/autogpt) · [▶️ Demo ↗](https://agpt.co/videos/otto-team-demo-v1-1080.mp4) · [📖 Docs ↗](https://agpt.co/docs) · [🌐 Site ↗](https://agpt.co) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/autogpt/)</sub>

<a name="daily-stock-analysis"></a>
### 🥈 [daily_stock_analysis](https://github.com/zhulinsen/daily_stock_analysis) <sub>score [96](../README.md#-how-we-rank "Score 96/100. Adoption: widely used (97) · Freshness: active (100) · Maintenance: healthy (96) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 79k · MIT · Jan 2027</sub>

**LLM-driven daily analysis of watchlist stocks across six markets, pushed to chat apps.**

Python app that pulls quotes, K-lines, news and fundamentals for A-share, HK, US, Japan, Korea and Taiwan tickers, then asks an LLM to produce a decision-dashboard report with score, trend, buy/sell levels and risks. It runs on a GitHub Actions schedule (weekdays 18:00 Beijing time), locally, or in Docker, and pushes results to WeCom, Feishu, Telegram, Discord, Slack or email. A web UI at port 8000 adds history, backtesting, portfolio and multi-turn strategy Q&A.

- **+** Runs free on GitHub Actions with a fork and secrets; no server needed
- **+** Works with Gemini, Claude, OpenAI-compatible APIs, DeepSeek, Qwen or local Ollama
- **+** Free data sources (AkShare, Baostock, YFinance) allow zero-config start
- **+** Pushes to six channels: WeCom, Feishu, Telegram, Discord, Slack, email
- **−** Free market data sources are rate-limited and stability is not guaranteed
- **−** Report quality depends on separately configured news search API keys
- **−** README and config docs are mainly in Chinese; English is a separate file
- **−** Not investment advice per its own disclaimer; outputs are LLM-generated

<sub>no GPU · Docker + Compose · Needs LLM API key (or Ollama), Notification channel webhook/token, Optional: Tushare, Longbridge, SerpAPI, Tavily, Anspire, SearXNG · Models: Gemini, Claude, OpenAI-compatible, DeepSeek, Qwen · port 8000 · [Repo](https://github.com/zhulinsen/daily_stock_analysis) · [📖 Docs ↗](https://github.com/ZhuLinsen/daily_stock_analysis/blob/main/docs/full-guide.md) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/daily-stock-analysis/)</sub>

<a name="langflow"></a>
### 🥉 [Langflow](https://github.com/langflow-ai/langflow) <sub>score [94](../README.md#-how-we-rank "Score 94/100. Adoption: widely used (99) · Freshness: active (100) · Maintenance: healthy (90) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 158k · MIT · Dec 2026</sub>

**Visual builder for AI agents and workflows, served as API or MCP server.**

Langflow is a visual editor for building agent and RAG workflows from components whose Python source can be edited. Each flow can be deployed as an HTTP API, exported as JSON for Python apps, or served as an MCP server for MCP clients. It installs with uv/pip (Python 3.10 to 3.14), Docker, or a Windows/macOS desktop app, and serves its UI on port 7860.

- **+** Every flow can be served as an HTTP API or as an MCP server
- **+** Component source is editable in Python, so custom logic needs no fork
- **+** Interactive playground allows step-by-step testing of flows
- **+** Observability integrations include LangSmith and LangFuse
- **−** Official releases need LANGFLOW_SUPERUSER_PASSWORD set; dev branches default to auto-login
- **−** Desktop app exists only for Windows and macOS
- **−** Requires a Python 3.10 to 3.14 environment for non-Docker installs
- **−** Multi-agent orchestration is listed but not described in detail

<sub>Docker + Compose · Needs Python 3.10-3.14, uv · Models: all major LLMs, vector databases · port 7860 · [Repo](https://github.com/langflow-ai/langflow) · [📖 Docs ↗](https://docs.langflow.org) · [🌐 Site ↗](https://langflow.org) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/langflow/)</sub>

<a name="fastgpt"></a>
### #&#8288;4 [FastGPT](https://github.com/labring/fastgpt) <sub>score [94](../README.md#-how-we-rank "Score 94/100. Adoption: widely used (90) · Freshness: active (100) · Maintenance: healthy (99) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 30k · custom license · Dec 2026</sub>

**Visual workflow builder for knowledge-base agents and RAG apps.**

FastGPT is a TypeScript platform for building AI agents and chat apps with a visual flow editor, chat and plugin workflows, and a built-in knowledge base. Documents (TXT, MD, HTML, PDF, Docx, PPTX, CSV, XLSX) are imported, chunked and searched with hybrid retrieval and reranking. Apps can be shared without login or embedded via iframe, and MCP works in both directions.

- **+** Knowledge base supports hybrid retrieval, reranking, QA splitting and editable chunks
- **+** Call-chain logs, citation editing and app evaluation help debug RAG answers
- **+** Two-way MCP plus hot-updatable system tools via the separate fastgpt-plugin
- **+** Login-free share links and iframe embedding for publishing apps
- **−** Custom license, not OSI: commercial use allowed but offering it as SaaS is not
- **−** Fuller features and support sit in a paid commercial edition
- **−** README and docs are primarily Chinese; English README is a separate file
- **−** Advanced flow debug mode and AI-assisted workflow generation are unchecked on the roadmap

<sub>Compose · port 3000 · [Repo](https://github.com/labring/fastgpt) · [📖 Docs ↗](https://doc.fastgpt.cn/zh-CN/guide/getting-started) · [🌐 Site ↗](https://fastgpt.io/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/fastgpt/)</sub>

<a name="open-design"></a>
### #&#8288;5 [open-design](https://github.com/nexu-io/open-design) <sub>score [93](../README.md#-how-we-rank "Score 93/100. Adoption: widely used (98) · Freshness: active (100) · Maintenance: healthy (83) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 114k · Apache-2.0 · Dec 2026</sub>

**Design workspace that drives your coding agent to build prototypes, decks and video.**

OpenDesign is a desktop and self-hostable workspace that turns a brief into web or mobile prototypes, slide decks, images and HyperFrames motion graphics, using a coding agent already on your PATH such as Claude Code, Codex or Cursor. Output follows a DESIGN.md brand contract, with 151 design-system packages, skills, templates and plugins bundled. A BYOK proxy covers setups without an agent CLI.

- **+** Works with 26 coding-agent CLIs, with MCP setup via `od mcp install <agent>`
- **+** Ships 151 design systems, 15 deck templates and 93 image prompt templates
- **+** BYOK proxy covers OpenAI, Anthropic, Azure, Gemini, Ollama, LM Studio and vLLM, with SSRF checks
- **+** Decks export to HTML, PDF, PPTX, ZIP or Markdown; video renders to MP4
- **−** Ships no agent of its own; needs a separate agent CLI or API key
- **−** No prebuilt Linux desktop release; Linux requires running from source
- **−** Video rendering depends on headless Chrome and FFmpeg
- **−** README promotes paid OpenDesign Cloud and credit plans alongside the open-source app

<sub>no GPU · Docker + Compose · Needs Coding agent CLI or LLM API key, Node.js and pnpm (run from source), Headless Chrome and FFmpeg (video) · Models: Claude Code, Codex CLI, Cursor, DeepSeek Harness, OpenAI-compatible APIs · [Repo](https://github.com/nexu-io/open-design) · [🌐 Site ↗](https://open-design.ai/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/open-design/)</sub>

<a name="block-buzz"></a>
### #&#8288;6 [block/buzz](https://github.com/block/buzz) <sub>score [93](../README.md#-how-we-rank "Score 93/100. Adoption: widely used (92) · Freshness: active (100) · Maintenance: healthy (89) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 38k · Apache-2.0 · Dec 2026</sub>

**Self-hosted team workspace where humans and agents share channels on a Nostr relay.**

Buzz is a Rust Nostr relay (Axum, Postgres, Redis, S3/MinIO) with a Tauri and React desktop app. Messages, workflows, git events and audit entries are all signed events in one log. Agents get their own keys and channel memberships, and connect through buzz-cli or an ACP harness for Goose, Codex and Claude Code.

- **+** Agents are scoped by their own keypair, channel membership and audit trail, like human members
- **+** Production Compose bundle with Postgres, Redis, MinIO and optional Caddy TLS for a single-node relay
- **+** buzz-cli is JSON in, JSON out; ACP harness supports Goose, Codex and Claude Code
- **+** Desktop builds for macOS, Linux and Windows, plus YAML workflows with message, schedule and webhook triggers
- **−** Mobile clients, workflow approval gates and huddle lifecycle events are still being wired up
- **−** Push notifications and cross-relay reputation are not implemented yet
- **−** Self-hosting needs Docker, Postgres, Redis and S3-compatible storage
- **−** Windows build is unsigned and the agent shell tool requires Git Bash

<sub>no GPU · Docker + Compose · Needs Postgres, Redis, S3/MinIO, Docker · Models: Goose, Codex, Claude Code · port 3000 · [Repo](https://github.com/block/buzz) · [📖 Docs ↗](https://engineering.block.xyz/blog/run-your-own-buzz-relay) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/block-buzz/)</sub>

<a name="multica"></a>
### #&#8288;7 [Multica](https://github.com/multica-ai/multica) <sub>score [91](../README.md#-how-we-rank "Score 91/100. Adoption: widely used (96) · Freshness: active (100) · Maintenance: healthy (85) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 63k · custom license · Jan 2027</sub>

**Issue board where coding agent CLIs are assigned work like teammates.**

Multica is a workspace with an issue board where you assign tasks to coding agents such as Claude Code, Codex, Cursor and Kimi. A daemon on your own machine spawns the installed agent CLIs, keeps a timestamped execution log, and moves finished work to review. The backend is Go with PostgreSQL 17, with web, Electron desktop and Expo mobile clients.

- **+** Drives 26 existing agent CLIs, so switching providers is a dropdown change
- **+** Code runs on your own daemon machine, not on the Multica server
- **+** Per-run execution log, cost analytics, review gates, retries and timeouts
- **+** Self-host via Docker Compose or Helm; GitHub, GitLab, Gitea and Forgejo supported
- **−** Ships no model; needs at least one agent CLI installed and signed in
- **−** Custom Multica License: Apache 2.0 plus conditions on hosting, embedding, branding
- **−** Self-hosting needs Docker and PostgreSQL 17 alongside the Go backend
- **−** iOS app builds from source only; some chat channels are community-maintained

<sub>no GPU · Docker + Compose · Needs Docker, PostgreSQL 17, Agent CLI (Claude Code, Codex, Cursor, etc.) · Models: Claude Code, OpenAI Codex, Cursor Agent, GitHub Copilot CLI, OpenCode · [Repo](https://github.com/multica-ai/multica) · [📖 Docs ↗](https://multica.ai/docs) · [🌐 Site ↗](https://multica.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/multica/)</sub>

<a name="openmaic"></a>
### #&#8288;8 [openmaic](https://github.com/thu-maic/openmaic) <sub>score [91](../README.md#-how-we-rank "Score 91/100. Adoption: widely used (95) · Freshness: active (100) · Maintenance: healthy (97) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 50k · MIT · Jan 2027</sub>

**Generates interactive AI-taught classrooms from a topic or document.**

OpenMAIC is a Next.js and PostgreSQL app that turns a topic or uploaded material into a lesson with slides, quizzes, HTML simulations and project-based learning. AI teacher and classmate agents speak, draw on a whiteboard and discuss with the learner. Models are assigned per task slot in openmaic.yml across many providers, and classrooms export to PPTX, offline HTML or ZIP.

- **+** Per-slot model config in openmaic.yml, with fallbacks and options to lock user overrides
- **+** Exports classrooms to PPTX, a single offline HTML file, or ZIP
- **+** Generation runs server-side and continues after the browser tab closes
- **+** Many providers including Ollama, Lemonade and FunASR for local use, plus any OpenAI-compatible API
- **−** Requires PostgreSQL and a long-running Node process; Vercel and serverless unsupported since 1.2.0
- **−** Docker Compose runs single-user mode and binds to 127.0.0.1 by default
- **−** Several upgrades are one-way (v1.3.0, v1.4.0), and the new workbench home is a release candidate
- **−** Full feature set needs image, video, TTS and search provider keys

<sub>no GPU · Docker + Compose · Needs PostgreSQL 16, Node.js >= 22.19, pnpm >= 10 · Models: OpenAI, Anthropic, Google Gemini, Amazon Bedrock, Azure OpenAI · port 3000 · [Repo](https://github.com/thu-maic/openmaic) · [▶️ Demo ↗](https://open.maic.chat/) · [📖 Docs ↗](https://lcn6dqn3m0yr.feishu.cn/wiki/CkQSwHFdzibQFvkGzwPcmUOfnXg) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/openmaic/)</sub>

<a name="sim"></a>
### #&#8288;9 [Sim](https://github.com/simstudioai/sim) <sub>score [91](../README.md#-how-we-rank "Score 91/100. Adoption: widely used (91) · Freshness: active (100) · Maintenance: healthy (84) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 30k · Apache-2.0 · Jan 2027</sub>

**Visual workspace for building and running AI agents and workflows.**

Sim is a Next.js and PostgreSQL app for building AI agents and workflows on a visual canvas, conversationally, or in code. It ships 280+ integrations (5,800+ actions, 530+ triggers), built-in tables, files and knowledge bases, and run logs and schedules. It can be self-hosted with `npx sim-setup` and Docker Compose, used on Sim Cloud, or run as a macOS desktop app, and it exposes an MCP server.

- **+** 280+ integrations including Slack, Notion, HubSpot, Salesforce and databases
- **+** Tables, files and knowledge bases live in the same workspace
- **+** Local models via Ollama, vLLM or LiteLLM, with a bundled Ollama compose profile
- **+** Setup wizard with start, update, status, logs and doctor commands
- **−** SSO, SCIM, audit logs and permission groups are Enterprise plan features
- **−** Chat is a Sim-managed service and needs a Chat API key when self-hosted
- **−** Setup prompt cites 12GB+ RAM for the Docker stack
- **−** Stack relies on PostgreSQL, plus E2B and Trigger.dev for code execution and jobs

<sub>RAM ≥ 12 GB · GPU optional · Docker + Compose · Needs Docker, Node.js 20+, PostgreSQL, Sim Chat API key · Models: Ollama, vLLM, LiteLLM, major hosted LLM providers · port 3000 · [Repo](https://github.com/simstudioai/sim) · [📖 Docs ↗](https://docs.sim.ai) · [🌐 Site ↗](https://sim.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/sim/)</sub>

<a name="dify"></a>
### #&#8288;10 [Dify](https://github.com/langgenius/dify) <sub>score [90](../README.md#-how-we-rank "Score 90/100. Adoption: widely used (100) · Freshness: active (100) · Maintenance: healthy (85) · Agent-ready: minimal (45) (each out of 100, weighted). Click for how we rank.") · ⭐ 164k · Apache-2.0 · Dec 2026</sub>

**Visual builder for LLM workflows, RAG pipelines and agents, with APIs.**

Dify is an LLM app development platform with a visual workflow canvas, a prompt IDE, a RAG pipeline that extracts text from PDFs and PPTs, and agents that run in their own sandbox. Every app is exposed through a generated API, and tools can come from Dify Marketplace, MCP servers or custom APIs. It runs self-hosted via Docker Compose or as the hosted Dify Cloud.

- **+** Visual workflow canvas, prompt IDE and RAG pipeline in one self-hosted app
- **+** Hundreds of model providers, including any OpenAI API-compatible endpoint
- **+** Every app gets a backend API; agents can use MCP servers and marketplace tools
- **+** Observability integrations with Opik, Langfuse and Arize Phoenix
- **−** Custom Dify Open Source License (Apache 2.0 plus conditions), not plain Apache 2.0
- **−** SSO, RBAC and support SLAs are limited to the Enterprise edition
- **−** Compose deployment runs several services and needs a manually generated sandbox auth token
- **−** Docker Compose v2.35.0 or later required

<sub>RAM ≥ 4 GB · no GPU · Docker + Compose · Needs Docker, Docker Compose v2.35.0+, OpenSSL · Models: OpenAI API-compatible, GPT, Mistral, Llama3 · port 80 · [Repo](https://github.com/langgenius/dify) · [▶️ Demo ↗](https://cloud.dify.ai) · [📖 Docs ↗](https://docs.dify.ai) · [🌐 Site ↗](https://dify.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/dify/)</sub>

<a name="deer-flow"></a>
### #&#8288;11 [deer-flow](https://github.com/bytedance/deer-flow) <sub>score [89](../README.md#-how-we-rank "Score 89/100. Adoption: widely used (97) · Freshness: active (100) · Maintenance: fair (75) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 88k · MIT · Jan 2027</sub>

**Agent harness running sub-agents, memory and sandboxes with pluggable skills.**

DeerFlow 2.0 is a ground-up rewrite of ByteDance's deep research framework. It is a Python backend with a web UI that orchestrates a lead agent, sub-agents, long-term memory and sandboxed execution, extended through skills and MCP. Setup runs through a `make setup` wizard that writes config.yaml and .env.

- **+** Interactive `make setup` wizard and `make doctor` health check for configuration
- **+** Many search and fetch backends: Tavily, Brave, DuckDuckGo, SearXNG, Jina, InfoQuest
- **+** Optional tracing through LangSmith, Langfuse and Monocle
- **+** Includes sandbox mode, MCP, IM channels, scheduled tasks and an embedded Python client
- **−** 2.0 shares no code with v1; the original research framework lives on the 1.x branch
- **−** README is dense with option-level detail, which buries the core setup steps
- **−** Gateway admin is equivalent to code execution, so deployment needs care
- **−** README recommends specific hosted models; local model guidance is not in the visible text

<sub>Docker + Compose · Needs LLM provider API key, Python 3.12+, Node.js 22+, Docker (recommended) · Models: OpenAI-compatible endpoints, Gemini, Claude, Codex, Doubao-Seed-2.0-Code · [Repo](https://github.com/bytedance/deer-flow) · [🌐 Site ↗](https://deerflow.tech) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/deer-flow/)</sub>

<a name="suna"></a>
### #&#8288;12 [suna](https://github.com/kortix-ai/suna) <sub>score [89](../README.md#-how-we-rank "Score 89/100. Adoption: widely used (87) · Freshness: active (100) · Maintenance: healthy (81) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 21k · custom license · Jan 2027</sub>

**Cloud harness that runs custom pi agents on per-session computers.**

Kortix CompanyOS deploys custom agents built on the pi harness to the cloud, each session on its own sandboxed computer that sleeps when idle and wakes with its history. Agents start from schedules, signed webhooks, connector events or messages from Slack, Teams and the web app, and connect to 3,000+ apps plus MCP, OpenAPI and HTTP. Agents, skills and memory live in one git repo, and changes to main go through a human-approved change request.

- **+** Agents, skills and connectors are files in one git repo, with approval-gated change requests
- **+** Each session gets an isolated cloud computer that sleeps when idle and keeps state
- **+** Triggers include schedules, signed webhooks, connector events, Slack, Teams and email
- **+** Self-hosts from the same images as the managed cloud; SAML 2.0 SSO and SCIM 2.0 listed
- **−** License detected as NOASSERTION; free white-label use requires Platinum as exclusive compute provider
- **−** Self-host pulls images from Docker Hub and defaults to Platinum for agent sandboxes
- **−** Large surface (web, API, CLI, mobile, desktop, sandbox) to operate
- **−** Agents are built on pi, so existing agent code needs porting

<sub>Needs Docker Compose, GitHub, Platinum (default sandbox provider), Model provider keys · Models: Kortix-managed models, Own provider keys, ChatGPT subscription, Claude subscription · [Repo](https://github.com/kortix-ai/suna) · [📖 Docs ↗](https://kortix.com/docs/guide) · [🌐 Site ↗](https://kortix.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/suna/)</sub>

<a name="budibase"></a>
### #&#8288;13 [budibase](https://github.com/budibase/budibase) <sub>score [88](../README.md#-how-we-rank "Score 88/100. Adoption: widely used (89) · Freshness: active (100) · Maintenance: healthy (81) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 29k · custom license · Dec 2026</sub>

**Low-code platform for internal apps, automations and AI agents.**

Budibase is a self-hostable operations platform for building internal apps, workflow automations and AI agents that create records, route approvals and notify teams. It connects to databases, AI models and business apps, and exposes a public API so it can serve as a backend. The monorepo is TypeScript, with a Svelte builder, a browser client and a Koa server.

- **+** Agents, internal apps and automations are built in one platform
- **+** Self-host via Docker (ARM image), Compose, Kubernetes, DigitalOcean or Portainer
- **+** Public API with interactive docs lets it act as a backend
- **+** Client and component libraries are MPL, so built apps can use any license
- **−** Mixed licensing: GPL v3 core, MPL client, paid features under Business Source License
- **−** Agent features are described in general terms, with no concrete capability list
- **−** Cloud hosting is promoted alongside self-hosting

<sub>[Repo](https://github.com/budibase/budibase) · [📖 Docs ↗](https://docs.budibase.com/docs) · [🌐 Site ↗](https://www.budibase.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/budibase/)</sub>

<a name="skyvern"></a>
### #&#8288;14 [Skyvern](https://github.com/skyvern-ai/skyvern) <sub>score [88](../README.md#-how-we-rank "Score 88/100. Adoption: widely used (88) · Freshness: active (100) · Maintenance: fair (77) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 24k · AGPL-3.0 · Jan 2027</sub>

**Browser automation agent using vision LLMs, with a Playwright-compatible SDK.**

Skyvern drives a browser with vision LLMs instead of hand-written XPath selectors. It extends Playwright with AI calls (act, extract, validate, prompt) in Python and TypeScript, and includes a workflow builder with blocks for tasks, loops, extraction, file parsing, HTTP requests and email. It runs locally via pip (SQLite default) or Docker Compose (Postgres, API, UI), or as a managed cloud.

- **+** Playwright-compatible SDK; selector, AI, or selector-with-AI-fallback modes per action
- **+** Python and TypeScript SDKs plus a visual workflow builder
- **+** Can attach to your own Chrome via CDP, keeping existing logins and cookies
- **+** pip quickstart needs no Postgres or Docker; SQLite is the default
- **−** AGPL-3.0 license restricts closed-source network use
- **−** Web UI not in the pip package; needs Docker Compose or a source checkout
- **−** Anti-bot, proxies and CAPTCHA solving are described under the managed cloud
- **−** Needs an external LLM provider API key; workflow conditionals listed as coming soon

<sub>no GPU · Docker + Compose · Needs Python 3.11-3.13, Playwright, SQLite or PostgreSQL, LLM provider API key, Docker (optional) · Models: Vision LLMs via configured provider · port 8080 · [Repo](https://github.com/skyvern-ai/skyvern) · [▶️ Demo ↗](https://app.skyvern.com) · [📖 Docs ↗](https://www.skyvern.com/docs/) · [🌐 Site ↗](https://www.skyvern.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/skyvern/)</sub>

<a name="openbot"></a>
### #&#8288;15 [copilotkit/openbot](https://github.com/copilotkit/openbot) <sub>score [88](../README.md#-how-we-rank "Score 88/100. Adoption: widely used (84) · Freshness: active (100) · Maintenance: healthy (81) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 17k · MIT · Jan 2027</sub>

**Self-hosted team assistant where each bot gets its own browser and audited actions.**

OpenBot is a clonable template for a company-run, ChatGPT-style assistant. Any AG-UI agent endpoint becomes a Bot with its own container, Chromium profile and workspace. Every browser, file, shell and MCP action passes a gateway that applies a CEL policy and writes an audit row first. Data is stored in PostgreSQL, and threads go through CopilotKit Intelligence. The README labels it alpha.

- **+** Per-Bot container with own browser profile and workspace volume, optional gVisor (runsc) runtime
- **+** Single gateway applies CEL deny/allow policy and logs every action; refusals name the rule
- **+** Works with any AG-UI endpoint: LangGraph, Mastra, CrewAI, Pydantic AI, Google ADK or custom
- **+** SAML/OIDC, Google, Microsoft and Okta sign-in, plus admin pages for people, audit and credentials
- **−** Marked alpha; README warns of rough edges and changing behavior
- **−** Requires a CopilotKit Intelligence project and license for threads and memory
- **−** Template to clone and customize, not a published package or hosted product
- **−** Local setup defaults to single-user mode with no sign-in until configured

<sub>no GPU · Compose · Needs Docker, PostgreSQL, Bun 1.3+, CopilotKit Intelligence, LLM API key · Models: OpenAI, Anthropic, Google, any AG-UI agent endpoint · port 3010 · [Repo](https://github.com/copilotkit/openbot) · [🌐 Site ↗](https://copilotkit.ai/openbot) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/openbot/)</sub>

<a name="bisheng"></a>
### #&#8288;16 [bisheng](https://github.com/dataelement/bisheng) <sub>score [88](../README.md#-how-we-rank "Score 88/100. Adoption: popular (80) · Freshness: active (100) · Maintenance: healthy (87) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 13k · Apache-2.0 · Dec 2026</sub>

**Enterprise agent platform with visual workflows, knowledge spaces and RBAC.**

BISHENG is an enterprise agent platform that combines a visual workflow editor (loops, parallel and batch runs, human-in-the-loop) with a multi-step task-mode agent, team knowledge spaces and a desktop client. It adds RBAC/ReBAC permissions, approvals, audit logs, SSO/LDAP and its own document parsing models (OCR, tables, layout, seals). Deployment is via Docker Compose with MySQL, Redis, MinIO, OpenFGA, Elasticsearch and Milvus.

- **+** Workflow editor supports loops, parallel branches, batch runs and human-in-the-loop in one flow
- **+** File-level ReBAC permissions on knowledge spaces, plus RBAC, approvals and audit logs
- **+** Supports both MySQL and Dameng DM8 as the database
- **+** Document parsing models (OCR, handwriting, tables, layout, seals) free to self-host
- **−** Heavy stack: MySQL, Redis, MinIO, OpenFGA, Elasticsearch and Milvus; 8 cores and 32 GB RAM minimum
- **−** Usage dashboards are commercial-edition only
- **−** README and docs are primarily in Chinese; docs hosted on Feishu wiki
- **−** Knowledge space and enterprise management features are described as the enterprise edition

<sub>RAM ≥ 32 GB · GPU optional · Docker + Compose · Needs MySQL, Redis, MinIO, OpenFGA, Elasticsearch, Milvus, Docker Compose · Models: LLMs configured by admin in the system (providers not listed in README), LLaMA-Factory fine-tuning (optional) · port 3001 · [Repo](https://github.com/dataelement/bisheng) · [📖 Docs ↗](https://dataelem.feishu.cn/wiki/ZxW6wZyAJicX4WkG0NqcWsbynde) · [🌐 Site ↗](https://dshdesktop.com/zh/enterprise/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/bisheng/)</sub>

<a name="paperclip"></a>
### #&#8288;17 [Paperclip](https://github.com/paperclipai/paperclip) <sub>score [87](../README.md#-how-we-rank "Score 87/100. Adoption: widely used (99) · Freshness: active (100) · Maintenance: fair (77) · Agent-ready: minimal (45) (each out of 100, weighted). Click for how we rank.") · ⭐ 126k · MIT · Jan 2027</sub>

**Org-chart and task-manager control plane for teams of AI coding agents.**

Paperclip is a Node.js server with a React UI that coordinates external agents (Claude Code, Codex, Cursor, Gemini CLI, OpenCode, OpenClaw and others) as an org chart with tasks, goals and budgets. Agents wake on heartbeats, check out tasks atomically, and report spend against company, agent and project budgets with approval gates and hard stops. It also has cron/webhook routines, shared skills, MCP-based connections and multi-organization deployments.

- **+** Works with many agent runtimes: Claude Code, Codex, Cursor, Gemini CLI, OpenCode, HTTP bots
- **+** Budgets per company, agent and project with warning thresholds and hard stops
- **+** Atomic task checkout with execution locks stops two runs claiming one task
- **+** Approval stages, revisioned config with rollback, multiple organizations per deployment
- **−** Orchestrates external agents; it does not run models itself
- **−** Budget stops rely on reported spend, so in-flight work can overrun
- **−** Agent Chat and chat/email connectors are experimental
- **−** Large surface (org chart, governance, plugins) is heavy for single-agent use

<sub>no GPU · Docker + Compose · Needs Node.js, Agent CLIs or HTTP agents you bring (Claude Code, Codex, etc.) · Models: Claude Code, Codex, Cursor, Gemini CLI, OpenCode · [Repo](https://github.com/paperclipai/paperclip) · [📖 Docs ↗](https://docs.paperclip.ing) · [🌐 Site ↗](https://paperclip.ing) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/paperclip/)</sub>

<a name="vibe-trading"></a>
### #&#8288;18 [vibe-trading](https://github.com/hkuds/vibe-trading) <sub>score [87](../README.md#-how-we-rank "Score 87/100. Adoption: widely used (94) · Freshness: active (100) · Maintenance: healthy (95) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 45k · MIT · Jan 2027</sub>

**Finance research agent for backtests, paper trading and broker-linked execution.**

Vibe-Trading turns plain-English finance questions into research reports, backtests and paper portfolios, with a Python/FastAPI backend, React web UI and CLI. It loads bars from 28 market-data sources with per-market fallback, benchmarks alphas from several libraries, and can connect supported brokers for live trades within a user-set mandate. The same workflows are exposed as Agent and MCP tools.

- **+** 28 market-data sources with per-market fallback chains (Tencent, Yahoo, OKX, Binance)
- **+** Backtest engines model A-share price limits, crypto funding and futures margin
- **+** Alpha Zoo benchmarks Qlib, Alpha101 and GTJA factors with walk-forward checks
- **+** Versioned research artifacts with revision comparison and JSON/Markdown export
- **−** Many recent fixes are on main only, not in the latest pip release
- **−** Gildata financial features are opt-in and need a separate token
- **−** Global futures need user-supplied local bars
- **−** Backtests refuse codes with no recognised market rule, such as 7203.T

<sub>Docker + Compose · Needs LLM provider API, Optional broker accounts, Optional Gildata token · Models: OpenRouter, Codex OAuth · [Repo](https://github.com/hkuds/vibe-trading) · [📖 Docs ↗](https://vibetrading.wiki/docs/) · [🌐 Site ↗](https://vibetrading.wiki/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/vibe-trading/)</sub>

<a name="agent-zero"></a>
### #&#8288;19 [Agent Zero](https://github.com/agent0ai/agent-zero) <sub>score [87](../README.md#-how-we-rank "Score 87/100. Adoption: widely used (86) · Freshness: active (100) · Maintenance: healthy (95) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 20k · custom license · Dec 2026</sub>

**General-purpose AI agent with its own Linux desktop, browser and terminal.**

Agent Zero runs an agent inside a Docker-hosted Linux workspace with a terminal, a built-in browser and a desktop (LibreOffice, Blender). It is operated from a Web UI where you can watch or take over the desktop, and it can reach files on your machine through a Launcher or the A0 CLI connector. Projects, skills, agent profiles, plugins, MCP and A2A extend it.

- **+** Real Linux desktop and browser in the UI, with user takeover and page annotation
- **+** Projects isolate files, memory, secrets and model presets per job
- **+** Extensible via plugins, MCP, A2A and skills; prompts and tools are readable files
- **+** Time Travel snapshots of /a0/usr allow rolling back workspace changes
- **−** Needs a provider API key, AI account or local model server before first reply
- **−** Host file access means granting the agent permission to edit files and run commands
- **−** Docker required; installers are curl-pipe-to-shell scripts or a launcher app
- **−** Detected license is NOASSERTION, while the README states MIT

<sub>Docker + Compose · Needs Docker, LLM provider API key, AI account or local model server · Models: Cloud providers, ChatGPT/Codex account, Local model servers, Provider plugins (e.g. OpenCode Go) · port 5080 · [Repo](https://github.com/agent0ai/agent-zero) · [📖 Docs ↗](https://www.agent-zero.ai/p/docs/installation/#installation) · [🌐 Site ↗](https://agent-zero.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/agent-zero/)</sub>

<a name="openresearch"></a>
### #&#8288;20 [openresearch](https://github.com/alphaxiv/openresearch) <sub>score [87](../README.md#-how-we-rank "Score 87/100. Adoption: popular (75) · Freshness: active (100) · Maintenance: healthy (92) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 9.9k · MIT · Jan 2027</sub>

**Desktop app and CLI that runs research agents with experiment tracking.**

OpenResearch is a desktop app and `orx` CLI that wraps coding agents (Claude Code, Codex, OpenCode, Cursor, Google Antigravity) in a research workflow. Agents search alphaXiv, bioRxiv and PubMed, then run experiments locally or on SSH, Slurm, Kubernetes, Modal, Tinker, Ray or Hugging Face Jobs. Every experiment, with its logs, code and artifacts, is stored in a local SQL database that agents can consult later.

- **+** Works with several coding agents, plus local models via OpenCode with LM Studio, oMLX or Ollama
- **+** Many compute backends: local, SSH, Slurm, Kubernetes, Modal, Ray, Hugging Face Jobs
- **+** Experiment logs, code and artifacts stay in a local SQL database on your machine
- **+** Literature search built in for alphaXiv, bioRxiv and PubMed
- **−** Official builds send opt-out analytics and agent feedback; disable in Settings or `orx telemetry off`
- **−** Windows build is beta and requires Git for Windows
- **−** CLI installed by install.sh is unsigned and may be blocked on managed Macs
- **−** Managed compute and email updates need an openresearch.sh account

<sub>Needs Git for Windows (Windows), a coding agent such as Claude Code, Codex or OpenCode · Models: Claude Code, Codex, OpenCode, Cursor, Google Antigravity · port 4791 · [Repo](https://github.com/alphaxiv/openresearch) · [📖 Docs ↗](https://openresearch.sh/docs) · [🌐 Site ↗](https://openresearch.sh) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/openresearch/)</sub>

<a name="openpencil"></a>
### #&#8288;21 [openpencil](https://github.com/zseven-w/openpencil) <sub>score [87](../README.md#-how-we-rank "Score 87/100. Adoption: popular (71) · Freshness: active (100) · Maintenance: healthy (96) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 8.2k · MIT · Jan 2027</sub>

**Vector design editor that generates UI on canvas from prompts.**

OpenPencil is a Rust vector design editor that runs as a native desktop app or a headless web host. It generates and edits UI layouts from prompts, splitting pages across parallel agents, and saves designs as JSON `.op` files. It exports to React + Tailwind, HTML + CSS, Vue, Svelte, Flutter, SwiftUI and more, and ships an MCP server and an `op` CLI so external coding agents can edit designs.

- **+** `.op` files are plain JSON, so designs diff and version cleanly in Git
- **+** Built-in MCP server over stdio or local HTTP, no Node.js required
- **+** Code export to React, Vue, Svelte, Flutter, SwiftUI, Compose and React Native
- **+** Works with 9+ API providers plus Claude Code, Codex, OpenCode and Copilot CLIs
- **−** Web host and Docker image support only built-in API-key agents, not CLI agents
- **−** Building from source needs three git submodules (jian, casement, agent)
- **−** No tagged release on the repository; Docker images are versioned separately
- **−** Output quality varies by model; smaller models get simplified prompts

<sub>Docker + Compose · Needs Rust toolchain (build from source), LLM provider API key or agent CLI, Bun and Node.js (web SDK only) · Models: Anthropic, OpenAI, Google Gemini, DeepSeek, Kimi · port 3100 · [Repo](https://github.com/zseven-w/openpencil) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/openpencil/)</sub>

<a name="tradingagents-cn"></a>
### #&#8288;22 [tradingagents-cn](https://github.com/hsliuping/tradingagents-cn) <sub>score [86](../README.md#-how-we-rank "Score 86/100. Adoption: widely used (91) · Freshness: active (100) · Maintenance: healthy (95) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 34k · custom license · Dec 2026</sub>

**Multi-agent LLM research assistant for Chinese A-share stocks.**

Runs LLM analyst agents (market, sector, fundamentals, news, optimistic and cautious researchers) that debate a stock and produce a research report. It also offers natural-language screening over 6000+ A-shares, a web-search assistant with memory, paper trading and study courses. Backend is FastAPI with a Vue 3 frontend, MongoDB and Redis. Research aid only, not investment advice.

- **+** Debate-style analysis with five depth levels and distinct analyst and researcher roles
- **+** Natural-language stock screening and paper trading in one app
- **+** Pulls data from public sources: Tushare, AKShare, BaoStock
- **+** Core agent library, CLI and docs are Apache-2.0
- **−** App and frontend are source-available only: no redistribution or commercial use
- **−** Batch and scheduled analysis, PDF/Word export and custom agents are Pro-only
- **−** MongoDB and Redis must be installed and secured separately; no compose file
- **−** A-share market only; UI and docs are mainly Chinese

<sub>no GPU · Needs MongoDB 7.0+, Redis 6+, Node.js 18+, Python 3.11, Tushare/AKShare/BaoStock data access · Models: OpenAI, DeepSeek, Qwen · port 3000 · [Repo](https://github.com/hsliuping/tradingagents-cn) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/tradingagents-cn/)</sub>

<a name="resume-matcher"></a>
### #&#8288;23 [resume-matcher](https://github.com/srbhr/resume-matcher) <sub>score [86](../README.md#-how-we-rank "Score 86/100. Adoption: widely used (90) · Freshness: active (100) · Maintenance: fair (69) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 30k · Apache-2.0 · Dec 2026</sub>

**Resume builder that tailors a master resume to each job description.**

Resume Matcher takes a master resume (PDF or DOCX) and a pasted job description, then generates a tailored resume, cover letter and interview prep using the LLM you configure. It runs a FastAPI backend, a Next.js frontend and a SQLite file, and exports text-based PDFs from ten templates. The ATS score and ATS parse check are plain code with no LLM call.

- **+** Runs locally on SQLite with no account; Ollama keeps the resume on your machine
- **+** ATS score and PDF parse check are deterministic code with documented weightings
- **+** Tailoring prompts forbid adding skills, employers or metrics absent from the master resume
- **+** Background tailoring queue for multiple job descriptions; MCP server lets coding agents drive it
- **−** Non-Docker setup needs Python 3.14+, Node 24.22.1 and uv
- **−** Claude CLI provider is not available inside the Docker images
- **−** Claude subscription route may breach Anthropic plan terms, per the README
- **−** Multi-job description optimization is still on the roadmap

<sub>GPU optional · Docker + Compose · Needs Python 3.14+, Node.js 24.22.1, uv, SQLite · Models: OpenAI, Anthropic, Gemini, DeepSeek, OpenRouter · port 3000 · [Repo](https://github.com/srbhr/resume-matcher) · [📖 Docs ↗](https://resumematcher.fyi/docs/installation/) · [🌐 Site ↗](https://resumematcher.fyi/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/resume-matcher/)</sub>

<a name="trigger-dev"></a>
### #&#8288;24 [trigger.dev](https://github.com/triggerdotdev/trigger.dev) <sub>score [86](../README.md#-how-we-rank "Score 86/100. Adoption: widely used (84) · Freshness: active (100) · Maintenance: healthy (87) · Agent-ready: minimal (45) (each out of 100, weighted). Click for how we rank.") · ⭐ 17k · Apache-2.0 · Dec 2026</sub>

**TypeScript platform for durable background tasks and AI agents.**

Trigger.dev runs long-lived TypeScript tasks without timeouts, with retries, queues, idempotency, checkpointing and per-run tracing. It adds AI-specific pieces: a chat.agent helper built on the Vercel AI SDK, prompt templates versioned on deploy, LLM call spans, and human-in-the-loop waitpoints. It runs on the hosted cloud or can be self-hosted with Docker Compose or a Helm chart.

- **+** Tasks run with no timeout, with checkpointing, automatic retries, queues and concurrency limits
- **+** Build extensions add system packages such as FFmpeg, browsers and Python scripts to tasks
- **+** Per-run tracing and logs, plus LLM spans with model, token usage, cost and latency
- **+** Self-hostable via Docker Compose or an official Helm chart under Apache-2.0
- **−** Tasks are written in TypeScript/JavaScript only; no other SDK language is listed
- **−** Code-first only; no visual workflow builder is described
- **−** AI helpers are built around the Vercel AI SDK, tying agent code to that stack
- **−** Self-hosting setup lives in separate docs; the README gives no resource requirements

<sub>no GPU · Docker + Compose · Needs Docker, Kubernetes (optional, Helm chart) · Models: Vercel AI SDK providers (e.g. Anthropic) · [Repo](https://github.com/triggerdotdev/trigger.dev) · [📖 Docs ↗](https://trigger.dev/docs) · [🌐 Site ↗](https://trigger.dev) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/trigger-dev/)</sub>

<a name="ax"></a>
### #&#8288;25 [google/ax](https://github.com/google/ax) <sub>score [86](../README.md#-how-we-rank "Score 86/100. Adoption: widely used (83) · Freshness: active (100) · Maintenance: healthy (89) · Agent-ready: minimal (45) (each out of 100, weighted). Click for how we rank.") · ⭐ 15k · Apache-2.0 · Dec 2026</sub>

**Kubectl-style orchestrator for running sandboxed agent tasks in a cluster.**

AX is a declarative control plane that runs agent workloads as Task, Workspace, Model and Gateway manifests (ax.io/v1alpha1), applied with a kubectl-like `ax` CLI. It uses Agent Substrate for sandboxed execution, suspend/resume checkpoints, egress policy and credential injection. It runs locally on Kind or on an existing Kubernetes cluster, and the README warns of breaking changes before a stable release.

- **+** Declarative Task, Workspace, Model and Gateway manifests with kubectl-shaped CLI verbs
- **+** Suspend and resume checkpoints an agent so it continues where it stopped
- **+** Gateway rules restrict reachable hosts and inject credentials without exposing them to the agent
- **+** `ax promote` moves a task from local Kind to a remote cluster unchanged
- **−** Heavy development; README warns of major breaking changes before a stable release
- **−** Depends on Agent Substrate and a Kubernetes cluster (Kind locally)
- **−** You supply or pick an agent image; AX does not include its own agent logic
- **−** Memory, multi-task coordination and session management are listed as future goals

<sub>Docker · Needs Kubernetes, Agent Substrate, Kind (local mode) · Models: Google Gemini (Model kind, provider google) · port 8080 · [Repo](https://github.com/google/ax) · [📖 Docs ↗](https://github.com/google/ax/blob/main/docs/concepts.md) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/ax/)</sub>

<a name="rocketride-server"></a>
### #&#8288;26 [rocketride-server](https://github.com/rocketride-org/rocketride-server) <sub>score [85](../README.md#-how-we-rank "Score 85/100. Adoption: widely used (86) · Freshness: active (100) · Maintenance: healthy (84) · Agent-ready: minimal (45) (each out of 100, weighted). Click for how we rank.") · ⭐ 20k · MIT · Dec 2026</sub>

**Visual pipeline builder and C++ engine for AI workflows, driven from your IDE.**

RocketRide runs AI pipelines, saved as portable JSON .pipe files, on a multithreaded C++ engine. You compose them on a canvas in an IDE extension from nodes for LLMs, vector databases, OCR, NER, PII anonymization and agents (CrewAI, LangChain). Pipelines are called from Python or TypeScript SDKs or the built-in MCP server, with token and latency tracing.

- **+** MIT license; README says there is no enterprise edition and nothing paywalled
- **+** Pipelines are plain JSON .pipe files, diffable and version-controllable
- **+** Nodes are small Python packages, so adding a provider or tool is simple
- **+** Tracing of call trees, token usage and memory; Python and TypeScript SDKs plus MCP
- **−** Docker image is amd64 only; Apple Silicon needs --platform linux/amd64
- **−** Main workflow depends on an IDE extension rather than a standalone web UI
- **−** RAG example needs an external LLM key and a vector database such as Qdrant
- **−** Cloud hosting is promoted alongside self-hosting in the README

<sub>Docker + Compose · Needs Docker (optional), Qdrant or other vector database (for RAG), LLM provider API key (for LLM nodes) · Models: OpenAI, Anthropic, local models · port 5565 · [Repo](https://github.com/rocketride-org/rocketride-server) · [📖 Docs ↗](https://docs.rocketride.ai/) · [🌐 Site ↗](https://rocketride.org) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/rocketride-server/)</sub>

<a name="hive"></a>
### #&#8288;27 [hive](https://github.com/aden-hive/hive) <sub>score [85](../README.md#-how-we-rank "Score 85/100. Adoption: popular (77) · Freshness: active (100) · Maintenance: fair (76) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 11k · Apache-2.0 · Dec 2026</sub>

**Runtime where a queen agent spawns parallel workers sharing a SQLite tracker.**

Hive is a Python and Node runtime for agent colonies. A persistent queen agent does one unit of a job herself, saves the method as a skill, then fans out parallel workers that write results to a shared SQLite tracker she queries with SQL. State is saved to disk and resumes after a crash. Models come through LiteLLM, including local Ollama.

- **+** Shared SQLite tracker makes progress queryable, auditable and resumable after a restart
- **+** Workers run under hard turn and tool-call budgets, with a cap on concurrent workers
- **+** Any LiteLLM provider, OpenAI-compatible endpoint or Ollama model; workers can use a different model
- **+** Cron, interval and webhook triggers; supports MCP servers and Agent Skills
- **−** No dollar-based spending limits; cost control is only turn, tool-call and worker caps
- **−** Repo is a uv workspace; pip install -e . does not work, quickstart script required
- **−** Own benchmark: memory scores 88.4% on LongMemEval-S vs 96.8% reading full history
- **−** README says a plain agent is simpler for single prompts or one-off scripts

<sub>GPU optional · Needs Python 3.11+, Node.js 20+, git, uv, ripgrep · Models: Anthropic, OpenAI, Google Gemini, Groq, Cerebras · port 8787 · [Repo](https://github.com/aden-hive/hive) · [📖 Docs ↗](https://docs.adenhq.com/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/hive/)</sub>

<a name="raven"></a>
### #&#8288;28 [raven](https://github.com/evermind-ai/raven) <sub>score [85](../README.md#-how-we-rank "Score 85/100. Adoption: popular (65) · Freshness: active (100) · Maintenance: healthy (97) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 6.5k · Apache-2.0 · Dec 2026</sub>

**Host agent that orchestrates built-in and third-party agents in shared workflows.**

Raven is a Python host agent that generates task DAGs and delegates work to four built-in agents (Research, Code, Design, Oncall) or to third-party agents connected over ACP, CLI or OpenAI-compatible APIs. It uses EverOS for memory across sessions, and an experimental Curator rewrites agent strategy modules. A trajectory view shows multi-agent runs as a timeline.

- **+** Presets for 13 third-party agents (Claude Code, Codex, OpenCode, Hermes and others)
- **+** Four built-in agents: research, coding, visual design, unattended long-running workflows
- **+** Trajectory view shows every agent, turn and step of a run on one timeline
- **+** Agent loop split into memory, planning, capability and action modules
- **−** Curator self-improvement is experimental and ships with the repo, not the package
- **−** Benchmark claims are self-reported and shown only as images
- **−** Memory relies on the separate EverOS project
- **−** Install is a curl-pipe-to-bash script; hardware needs are not listed

<sub>Docker + Compose · Needs EverOS · Models: OpenAI-compatible APIs, ACP agents, CLI agents · [Repo](https://github.com/evermind-ai/raven) · [📖 Docs ↗](https://evermind-ai.github.io/Raven/) · [🌐 Site ↗](https://raven.evermind.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/raven/)</sub>

<a name="openmontage"></a>
### #&#8288;29 [openmontage](https://github.com/calesthio/openmontage) <sub>score [84](../README.md#-how-we-rank "Score 84/100. Adoption: widely used (98) · Freshness: active (100) · Maintenance: fair (52) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 92k · AGPL-3.0 · Dec 2026</sub>

**Agent-driven video production pipelines run from your AI coding assistant.**

OpenMontage is a set of pipelines, stage skills and tools that let a coding assistant (Claude Code, Cursor, Copilot, Windsurf, Codex) research, script, narrate, source or generate footage, and render a finished video with Remotion or HyperFrames plus FFmpeg. With no API keys it uses Piper TTS and free footage from Archive.org, NASA and Wikimedia Commons. Paid providers are optional.

- **+** Works with zero API keys: Piper TTS, free archival footage, Remotion and FFmpeg rendering
- **+** Many optional providers: fal.ai, Kling, Runway, ElevenLabs, Suno, Google, OpenAI, Pexels
- **+** Backlot local board adds scene-level approval gates and per-asset cost tracking
- **+** Optional local video generation on GPU: Wan 2.x, HunyuanVideo 1.5, LTX2, CogVideo
- **−** Needs an external AI coding assistant to drive it; no standalone prompting UI
- **−** Local setup requires Python 3.10+, Node.js 18+ and FFmpeg
- **−** No Docker or compose files detected
- **−** AGPL-3.0 license and no tagged release

<sub>GPU optional · Needs Python 3.10+, Node.js 18+, FFmpeg, AI coding assistant, Remotion, HyperFrames · Models: Piper TTS, Wan 2.1/2.2, HunyuanVideo 1.5, LTX2, CogVideo 5B · [Repo](https://github.com/calesthio/openmontage) · [🌐 Site ↗](https://openmontage.video) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/openmontage/)</sub>

<a name="astron-agent"></a>
### #&#8288;30 [astron-agent](https://github.com/iflytek/astron-agent) <sub>score [84](../README.md#-how-we-rank "Score 84/100. Adoption: popular (73) · Freshness: active (100) · Maintenance: healthy (83) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 9.0k · Apache-2.0 · Dec 2026</sub>

**Agentic workflow builder with model management, MCP tools and RPA integration.**

Astron Agent is an iFLYTEK platform for building agent workflows. It combines workflow orchestration, model management, AI and MCP tool integration, RPA nodes and team collaboration. The Docker Compose stack serves the console through an nginx proxy on port 80, and published workflows can be called over HTTP/SSE.

- **+** Compose deployment needs no .env file or environment variables to start
- **+** Apache-2.0 with no stated commercial restrictions
- **+** RPA workflow nodes available through the sibling AstronRPA project
- **+** Published workflows callable from other projects over HTTP/SSE
- **−** Helm chart for Kubernetes is still under development
- **−** Bundled tool ecosystem is tied to the iFLYTEK Open Platform
- **−** Much of the documentation is hosted on Chinese-language sites

<sub>Compose · Needs Docker Compose, iFLYTEK Open Platform (optional tools) · port 80 · [Repo](https://github.com/iflytek/astron-agent) · [▶️ Demo ↗](https://agent.xfyun.cn) · [📖 Docs ↗](https://github.com/iflytek/astron-agent/blob/main/docs/DEPLOYMENT_GUIDE.md) · [🌐 Site ↗](https://iflytek.github.io/astron-agent/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/astron-agent/)</sub>

<a name="esp32-iphone-agent"></a>
### #&#8288;31 [esp32-iphone-agent](https://github.com/onehumanbeing/esp32-iphone-agent) <sub>score [84](../README.md#-how-we-rank "Score 84/100. Adoption: popular (65) · Freshness: active (100) · Maintenance: healthy (93) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 6.7k · MIT · Jan 2027</sub>

**AI agent that taps, swipes and types on an iPhone via an ESP32 board.**

An ESP32-S3 board plugged into an iPhone receives the screen over AirPlay and acts as a USB HID mouse and keyboard. A SwiftUI app on the same phone sends screenshots to any OpenAI-compatible vision model and runs planner and actor steps through AssistiveTouch. It also ships an MCP server (npx esp32agent mcp) so coding agents can drive the phone.

- **+** Needs no computer at run time: only the phone, a ~$7 board and a model endpoint
- **+** Works with any OpenAI-compatible vision endpoint, including vLLM, llama.cpp and Ollama
- **+** Every run is stored on the phone with step-by-step replay and trace export
- **+** Includes an MCP server and Claude Code plugin for driving the iPhone from coding agents
- **−** Requires specific hardware: an ESP32-S3 with native USB and PSRAM
- **−** Mirrors at 480x1040, up to 5 fps; each step takes a few seconds
- **−** Cannot see passcode, Apple Pay or DRM screens; landscape apps unsupported
- **−** Phone Wi-Fi is taken by the board hotspot, so the model is reached over cellular

<sub>no GPU · Needs ESP32-S3 board (Seeed XIAO ESP32S3, 8 MB PSRAM), iPhone with iOS 18+ and cellular data, OpenAI-compatible vision model endpoint, arduino-cli and Xcode to build from source · Models: OpenAI-compatible vision APIs, vLLM, SGLang, llama.cpp, Ollama · [Repo](https://github.com/onehumanbeing/esp32-iphone-agent) · [▶️ Demo ↗](https://www.youtube.com/watch?v=Ly4im-P4jYg) · [📖 Docs ↗](https://handsy.tech/docs) · [🌐 Site ↗](https://handsy.tech) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/esp32-iphone-agent/)</sub>

<a name="evoscientist"></a>
### #&#8288;32 [evoscientist](https://github.com/evoscientist/evoscientist) <sub>score [84](../README.md#-how-we-rank "Score 84/100. Adoption: popular (58) · Freshness: active (100) · Maintenance: healthy (97) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 5.1k · Apache-2.0 · Dec 2026</sub>

**Multi-agent research assistant with persistent memory, CLI, WebUI and chat channels.**

EvoScientist is a Python research agent built on LangChain's DeepAgents. It runs six sub-agents (plan, research, code, debug, analyze, write) through an intake-to-verify workflow, and distills memory each turn into a knowledge graph that persists across sessions. It is driven from a CLI/TUI, a WebUI, a Windows desktop app, or chat channels such as Telegram and Slack.

- **+** Six specialised sub-agents with a defined plan, execute, evaluate, write and verify flow
- **+** Memory is distilled each turn and AutoSkills proposes reusable skills for review
- **+** One agent session reachable from CLI, WebUI, Telegram, Slack, Feishu and WeChat
- **+** Supports MCP servers, GitHub-installable skills and cron-style scheduled tasks
- **−** Listed providers are hosted APIs; local model support is not documented
- **−** Fast release cadence with behavior changes, e.g. v0.4.0 project .env scope change
- **−** macOS support limited to Apple silicon since v0.4.0
- **−** Desktop app installer is listed only for Windows

<sub>no GPU · Docker + Compose · Needs LLM provider API key (Anthropic, OpenAI, Google, MiniMax, NVIDIA, OpenRouter and others), langgraph dev server, deepagents · Models: Anthropic, OpenAI, Google, MiniMax, NVIDIA · [Repo](https://github.com/evoscientist/evoscientist) · [🌐 Site ↗](https://EvoScientist.github.io/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/evoscientist/)</sub>

<a name="ui-tars-desktop"></a>
### #&#8288;33 [ui-tars-desktop](https://github.com/bytedance/ui-tars-desktop) <sub>score [83](../README.md#-how-we-rank "Score 83/100. Adoption: widely used (93) · Freshness: active (100) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 39k · Apache-2.0 · Oct 2026</sub>

**Multimodal agent stack: terminal/Web UI agent and a desktop GUI agent.**

Monorepo with two projects. Agent TARS is a CLI and Web UI agent that controls a browser via GUI vision, DOM, or a hybrid, and mounts MCP servers as tools. UI-TARS Desktop is an app that operates the local or a remote computer and browser through the UI-TARS and Seed-1.5-VL/1.6 vision-language models.

- **+** Browser control by GUI vision, DOM, or hybrid strategy
- **+** MCP kernel; external MCP servers can be mounted as tools
- **+** Agent TARS runs headful (Web UI) or headless as a server
- **+** Works with providers such as Volcengine and Anthropic via CLI flags
- **−** Two products in one repo; README splits setup across external docs
- **−** Desktop app targets Windows and macOS; Linux support not stated
- **−** Agent TARS CLI requires Node.js 22 or newer

<sub>Needs Node.js >= 22, model provider API key · Models: UI-TARS-1.5, Seed-1.5-VL, Volcengine Doubao, Anthropic Claude · [Repo](https://github.com/bytedance/ui-tars-desktop) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/ui-tars-desktop/)</sub>

<a name="agnes-harness"></a>
### #&#8288;34 [agnes-harness](https://github.com/agnesai-labs/agnes-harness) <sub>score [83](../README.md#-how-we-rank "Score 83/100. Adoption: popular (61) · Freshness: active (100) · Maintenance: healthy (91) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 5.7k · Apache-2.0 · Dec 2026</sub>

**Plugin-based agent runtime with Web, CLI and SDK clients for customer deployments.**

Agnes Harness (AGH) is a TypeScript agent runtime where tools, agent loops, model adapters, Web panels, Skills and MCP connections are all plugins. One App Server per home keeps sessions, approvals and a Trace timeline, shared by the Web, terminal UI, CLI and SDK clients. It is a pre-alpha developer preview built from source on Node.js 24.10+.

- **+** Sessions stay pinned to their plugin code, so upgrades don't change work in progress
- **+** Plugin install review shows version, source, integrity digest, capabilities and license
- **+** Commands wait for approval by default; Trace records model calls, tools and approvals
- **+** Web, terminal UI and SDK share sessions; /resume continues a Web session in the terminal
- **−** Pre-alpha developer preview; APIs and plugin interfaces may change, not for production
- **−** Backend plugins run as trusted in-process code with no isolation
- **−** No public package release or installer; must build from source with mise and pnpm
- **−** Windows is not tested end to end; only macOS and Linux have maintained checks

<sub>Needs Node.js >= 24.10, pnpm 10.34.5, mise · Models: Model adapter plugins, Agnes Sys1 judgment model, Local deterministic demo model · [Repo](https://github.com/agnesai-labs/agnes-harness) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/agnes-harness/)</sub>

<a name="openscience"></a>
### #&#8288;35 [openscience](https://github.com/synthetic-sciences/openscience) <sub>score [83](../README.md#-how-we-rank "Score 83/100. Adoption: popular (55) · Freshness: active (100) · Maintenance: healthy (97) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.5k · Apache-2.0 · Jan 2027</sub>

**Research agent that reads papers, runs code and experiments, and logs every step.**

OpenScience is a research agent with a workbench around it, shipped as an Electron desktop app, a browser workspace and a CLI. It plans a task, searches literature and databases such as PubMed, arXiv, ChEMBL and UniProt, runs code in shell, Python and R kernels, and returns results with a full trace. Compute can be local, Modal, SSH hosts, or Slurm and PBS clusters, with approval before jobs run.

- **+** Full trace of searches, code runs and file writes for each turn
- **+** Hundreds of bundled science skills plus connectors to PubMed, arXiv, ChEMBL, UniProt
- **+** Remote compute on Modal, SSH, Slurm or PBS, approved before jobs run
- **+** Works with own API keys, local models via Ollama or LM Studio, or Ace
- **−** First-run setup asks you to sign in to an OpenScience account
- **−** Skills are mostly third-party; a skill does not guarantee its tools are installed
- **−** NVIDIA BioNeMo adapters are experimental and need your own NVIDIA key
- **−** Published benchmarks use GPT-6 models, not open-weight ones

<sub>GPU optional · Needs Node/npm (CLI install), Bun (build from source), Modal, SSH or Slurm/PBS (optional remote compute) · Models: Provider API keys, Ollama, LM Studio, OpenAI-compatible local endpoints, OpenRouter · [Repo](https://github.com/synthetic-sciences/openscience) · [📖 Docs ↗](https://openscience.sh/docs) · [🌐 Site ↗](https://openscience.sh) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/openscience/)</sub>

<a name="opencreator"></a>
### #&#8288;36 [opencreator](https://github.com/krillinai/opencreator) <sub>score [82](../README.md#-how-we-rank "Score 82/100. Adoption: widely used (82) · Freshness: active (100) · Maintenance: healthy (83) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 15k · Apache-2.0 · Jan 2027</sub>

**Creator workspace for video translation and media generation, built on Codex CLI.**

OpenCreator (formerly KrillinAI) is a TypeScript web and desktop workspace that pairs visual creator tools with an agent conversation driven by Codex CLI. Tools cover video translation with subtitle editing and dubbing, a video downloader, image, video and TTS generation, and article, script and thumbnail writing. It also ships Skills for the embedded KrillinAI CLI, plus memory, MCP and scheduling through Codex.

- **+** Video translation covers transcription, subtitle editing, dubbing and portrait or landscape rendering
- **+** Reuses the Codex agent loop, Skills and MCP instead of a separate execution engine
- **+** Local transcription via faster-whisper, WhisperKit or whisper.cpp where available
- **+** Each revision is saved as a new version, keeping earlier settings and outputs
- **−** Depends on Codex CLI and a configured model provider for the agent
- **−** Image, video and voice generation need external services configured in Settings
- **−** Auto Clips and Digital Avatar are still in development
- **−** No Docker or compose files detected; setup is via the desktop app or source

<sub>GPU optional · Needs Codex CLI, yt-dlp, OpenAI-compatible LLM provider, image, video and TTS provider APIs · Models: OpenAI GPT, DeepSeek, Qwen, Kimi, GLM · [Repo](https://github.com/krillinai/opencreator) · [🌐 Site ↗](https://www.open-creator.ai/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/opencreator/)</sub>

<a name="yuxi"></a>
### #&#8288;37 [yuxi](https://github.com/xerrors/yuxi) <sub>score [82](../README.md#-how-we-rank "Score 82/100. Adoption: popular (70) · Freshness: active (100) · Maintenance: healthy (93) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 7.9k · MIT · Dec 2026</sub>

**Self-hosted enterprise agent platform with knowledge bases and team permissions.**

Yuxi lets teams configure shared agents from internal documents, tools and Skills, then expose them to users and departments through a web workspace or an Agents API. Knowledge bases use Milvus hybrid retrieval, with optional Neo4j graphs and RAG evaluation. Agents can spawn sub-agents, run commands in an isolated sandbox with human approval, and return files to a project workspace.

- **+** Per-user and per-department resource permissions, including on knowledge retrieval
- **+** Built-in RAG evaluation with retrieval testing, reranking and QA set generation
- **+** Exposes agents via Agents API and knowledge bases via MCP
- **+** Usage dashboard tracks model, tool and token consumption
- **−** README and UI are primarily Chinese; English README is a separate file
- **−** Setup expects a SiliconFlow API key for initialization
- **−** Stack includes several services such as Milvus and Neo4j, so footprint is large
- **−** Third-party image licenses need review before commercial redistribution

<sub>Docker + Compose · Needs Docker Compose v2, Milvus, Neo4j, SiliconFlow API key · Models: SiliconFlow, configurable model providers · port 5050 · [Repo](https://github.com/xerrors/yuxi) · [▶️ Demo ↗](https://www.bilibili.com/video/BV1erE26iEgv/) · [📖 Docs ↗](https://xerrors.github.io/Yuxi/) · [🌐 Site ↗](https://xerrors.github.io/Yuxi/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/yuxi/)</sub>

<a name="open-duet"></a>
### #&#8288;38 [open-duet](https://github.com/anil-matcha/open-duet) <sub>score [82](../README.md#-how-we-rank "Score 82/100. Adoption: popular (67) · Freshness: active (100) · Maintenance: healthy (97) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 7.5k · Apache-2.0 · Dec 2026</sub>

**Workspace for named AI agents with teams, memory, and scheduled routines.**

Open Duet is a desktop and self-hosted workspace where you create named agents, each with instructions, a workspace folder, memory and approval settings. A lead agent can delegate to specialists, and routines run prompts on a schedule, by webhook or on demand. It ships no model; you connect Claude Code, Codex CLI, Gemini CLI, Cursor, ACP agents, OpenRouter or an OpenAI-compatible API such as Ollama.

- **+** Per-agent approval modes: Ask first, Accept edits, Plan only, with reviewable tool activity
- **+** Works with CLI engines, OpenRouter and OpenAI-compatible local servers like Ollama and LM Studio
- **+** Routines trigger by schedule, webhook or manual run; none approve actions automatically
- **+** Editable agent memory and searchable conversation history
- **−** Team lead agents currently must use Claude
- **−** Server mode is experimental and single-owner, not multi-user
- **−** Desktop runs from a source checkout; installers are unsigned and do not auto-update
- **−** No built-in integrations catalog such as Gmail, Slack or Notion

<sub>no GPU · Docker + Compose · Needs Node.js 22+, uv, Docker (optional, for agent computers), An engine: CLI agent or API provider · Models: Claude Code, Codex CLI, Gemini CLI, Cursor, ACP agents · [Repo](https://github.com/anil-matcha/open-duet) · [▶️ Demo ↗](https://youtu.be/MzgrNQXgVX4) · [📖 Docs ↗](https://github.com/Anil-matcha/open-duet/blob/main/docs/SETUP.md) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/open-duet/)</sub>

<a name="reef"></a>
### #&#8288;39 [reef](https://github.com/human-agent-society/reef) <sub>score [81](../README.md#-how-we-rank "Score 81/100. Adoption: popular (69) · Freshness: active (100) · Maintenance: fair (77) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 7.6k · Apache-2.0 · Jan 2027</sub>

**Serve agents, collect feedback, and retrain weights or harnesses with versioned releases.**

Reef is a Python server that proxies OpenAI- and Anthropic-compatible requests (/v1/chat/completions, /v1/responses, /v1/messages), records interactions, and matches scored feedback to them. Recipes such as SAO, SDFT, SDPO, OPD and TTT-Discover train model weights with Slime and SGLang, while GEPA, ACE and Meta-Harness evolve prompts, rules and skills. Accepted candidates are published as versioned snapshots without restarting the server.

- **+** Covers serving, feedback matching, training and versioned publishing in one server
- **+** Harness-evolution recipes need only a model endpoint, no local training GPUs
- **+** Provider-compatible endpoints for chat completions, Responses and Anthropic messages
- **+** Ships many recipes (SAO, GEPA, OPD, SFT) with benchmark result pages
- **−** Mid-refactor to control plane plus workers; some recipes and examples may fail on main
- **−** Weight training needs a Slime/SGLang GPU stack and GPU-enabled PyTorch
- **−** Most recipes live in the repo cookbook and are not shipped in the PyPI wheel
- **−** Requires git-lfs and Python 3.12+; harness tutorial also needs Node.js and npm

<sub>GPU optional · Docker · Needs git-lfs, SGLang, Slime, PyTorch, Node.js and npm (harness tutorial) · Models: OpenAI-compatible endpoints, Anthropic-compatible API, SGLang-served Hugging Face models (e.g. Qwen2.5-1.5B-Instruct) · port 8900 · [Repo](https://github.com/human-agent-society/reef) · [📖 Docs ↗](https://reefinfra.ai/docs/) · [🌐 Site ↗](https://reefinfra.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/reef/)</sub>

<a name="switch"></a>
### #&#8288;40 [switch](https://github.com/sandbox-quantum/switch) <sub>score [81](../README.md#-how-we-rank "Score 81/100. Adoption: popular (60) · Freshness: active (100) · Maintenance: healthy (82) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 5.6k · custom license · Dec 2026</sub>

**Puts coding agents and people in shared Slack, Teams, Discord channels.**

Switch turns each chat channel into a room where team members and AI agents work from the same conversation and documents. It connects existing agents such as Claude Code, Codex, Cursor, OpenCode or custom LangChain/ADK agents to Slack, Microsoft Teams, Discord, Telegram and Mattermost. A desktop app, Switch Console, sets up agents and rooms; the server can be self-hosted.

- **+** Connects to Slack, Teams, Discord, Telegram and Mattermost, so users stay in their chat app
- **+** Works with agents you already run: Claude Code, Codex, Cursor, OpenCode, LangChain, ADK
- **+** Per-agent roles and connectors; agents only see rooms they belong to
- **+** Docs are also served over MCP for agent-guided setup
- **−** Ships no agents or models; you must bring and run your own
- **−** License is Apache 2.0 plus Commons Clause, which restricts selling the software
- **−** Console telemetry is opt-out and on by default
- **−** Switch Cloud is not yet available; guardrails and cost reporting are separate products

<sub>Compose · Needs Slack, Microsoft Teams, Discord, Telegram or Mattermost, Your own agents (Claude Code, Codex, etc.) · Models: Claude Code, Codex, Antigravity, Cursor, OpenCode · [Repo](https://github.com/sandbox-quantum/switch) · [📖 Docs ↗](https://docs.switchagents.ai/switch-rooms/getting-started) · [🌐 Site ↗](https://www.switchagents.ai/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/switch/)</sub>

<a name="crm"></a>
### #&#8288;41 [crm](https://github.com/trycompai/crm) <sub>score [80](../README.md#-how-we-rank "Score 80/100. Adoption: popular (79) · Freshness: active (100) · Maintenance: fair (66) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 13k · MIT · Oct 2026</sub>

**CRM where a background agent researches contacts and fills in records.**

Single-tenant CRM built as a Turborepo monorepo: a Next.js front end, a NestJS API and a separate agent deployment on Vercel's eve framework. The agent works from a Postgres-backed task queue, reads synced Gmail or Microsoft mail and calendar, and researches contacts and companies. It writes a fact to the record only when the evidence is strong; weaker evidence becomes a suggestion for a human. External sources such as Perplexity and Context are optional.

- **+** Agent runs on its own schedule from a Postgres queue using SKIP LOCKED leases
- **+** Works with no external API keys by reading your own mail, meetings and signatures
- **+** Agent sandbox has deny-all egress and is never given DATABASE_URL
- **+** Per-record Agent tab shows its steps; connections have read-only or read-write grants with tool review
- **−** Production setup assumes Vercel: AI Gateway, Vercel Sandbox, Blob and three deployments
- **−** Single tenant by design; no organizations or multiple workspaces
- **−** Sign-in needs Google, Microsoft or a custom IdP; no local password login
- **−** Mailbox sync needs an external scheduler calling a cron route

<sub>no GPU · Compose · Needs Bun, Postgres, Docker (local Postgres and sandbox), Vercel AI Gateway, Google or Microsoft OAuth, Redis (optional), Perplexity API (optional), Context API (optional) · Models: Vercel AI Gateway · port 3000 · [Repo](https://github.com/trycompai/crm) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/crm/)</sub>

<a name="mission-control"></a>
### #&#8288;42 [mission-control](https://github.com/builderz-labs/mission-control) <sub>score [80](../README.md#-how-we-rank "Score 80/100. Adoption: popular (65) · Freshness: active (100) · Maintenance: healthy (88) · Agent-ready: minimal (40) (each out of 100, weighted). Click for how we rank.") · ⭐ 6.6k · MIT · Dec 2026</sub>

**Control plane for dispatching and reviewing work across AI agent runtimes.**

Mission Control is a Next.js control plane that sits above agent runtimes such as OpenClaw, Claude Code and Codex. It tracks tasks through assignment, execution and review, and shows agent presence, activity, token use and cost. State is stored in SQLite, and it exposes a web UI, CLI, MCP server, REST/OpenAPI, WebSocket and SSE. The README labels it alpha software.

- **+** SQLite-only state with WAL mode, no separate database server to run
- **+** Web UI, CLI, MCP server and OpenAPI REST API cover the same control plane
- **+** Task board with an Aegis review gate requiring an approval record before done
- **+** Gateway-free REST loop for registering agents and claiming task queues
- **−** Alpha: APIs, schemas and configuration may change between releases
- **−** Adapter depth varies by runtime; feature parity is not guaranteed
- **−** Live session messaging needs a connected runtime gateway
- **−** Network exposure needs a TLS reverse proxy, MC_ALLOWED_HOSTS and hardening

<sub>no GPU · Docker + Compose · Needs Node.js 22+, pnpm, SQLite (better-sqlite3), Agent runtime gateway (optional) · Models: OpenClaw, Claude Code, Codex, CrewAI, LangGraph · port 3000 · [Repo](https://github.com/builderz-labs/mission-control) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/mission-control/)</sub>

<a name="zenml"></a>
### #&#8288;43 [zenml](https://github.com/zenml-io/zenml) <sub>score [80](../README.md#-how-we-rank "Score 80/100. Adoption: popular (61) · Freshness: active (100) · Maintenance: fair (76) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 5.7k · Apache-2.0 · Dec 2026</sub>

**Python MLOps framework that runs ML and agent pipelines on any backend.**

ZenML lets you wrap Python code in steps and pipelines, then run them on configurable infrastructure stacks such as Kubernetes, Kubeflow, SageMaker or Vertex. It containerizes and tracks code and records runs with metrics, logs and metadata. It integrates with MLflow, Weights & Biases, Langfuse and LangGraph, and uses a client-server design with a web dashboard.

- **+** Wraps existing code in a @step; no rewrite of scikit-learn, PyTorch or LangGraph code
- **+** Same pipeline runs across stacks like Kubernetes, Kubeflow, SageMaker and Vertex
- **+** Integrates with MLflow, Weights & Biases and Langfuse instead of replacing them
- **+** Covers classical ML, LLM workflows and agents in one framework
- **−** Production use needs a separate server plus stack setup
- **−** Replay-based agent evals live in the separate Kitaru project
- **−** Aimed at team MLOps; heavy for single-script experiments
- **−** ZenML Pro is a separate hosted offering; the feature split is not detailed

<sub>GPU optional · Docker + Compose · Needs Python, Kubernetes (optional), MLflow (optional), Object storage (optional) · Models: scikit-learn, PyTorch, LangGraph, LlamaIndex, LiteLLM · [Repo](https://github.com/zenml-io/zenml) · [▶️ Demo ↗](https://zenml.io/demo-video) · [📖 Docs ↗](https://docs.zenml.io/) · [🌐 Site ↗](https://zenml.io) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/zenml/)</sub>

<a name="skillhub"></a>
### #&#8288;44 [skillhub](https://github.com/iflytek/skillhub) <sub>score [80](../README.md#-how-we-rank "Score 80/100. Adoption: popular (61) · Freshness: active (100) · Maintenance: healthy (96) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 5.6k · Apache-2.0 · Dec 2026</sub>

**Self-hosted registry for publishing and installing versioned agent skill packages.**

SkillHub is a private registry for agent skill packages, with a Java 21 backend and a React 19 web UI. Teams publish semver-versioned skills into team or global namespaces, review them, and install them through an npm-distributed CLI or the REST API. Storage is local filesystem or S3/MinIO, and it deploys via Docker Compose, Kubernetes manifests or a Helm chart.

- **+** Namespaces with Owner/Admin/Member roles, review flow and audit-logged governance actions
- **+** Semantic versioning with custom tags and automatic latest tracking
- **+** CLI and REST API, plus a compatibility layer for ClawHub-style clients
- **+** Compose, Kubernetes manifests and Helm chart; S3/MinIO storage for production
- **−** Needs PostgreSQL and Redis alongside the Java backend and web frontend
- **−** Release template enables a default bootstrap admin password that must be changed
- **−** Prometheus monitoring example is not ready to scrape without extra configuration
- **−** ClawHub protocol compatibility is still expanding; native APIs are the primary path

<sub>no GPU · Compose · Needs PostgreSQL, Redis, S3/MinIO (optional), Docker Compose · port 3000 · [Repo](https://github.com/iflytek/skillhub) · [📖 Docs ↗](https://iflytek.github.io/skillhub/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/skillhub/)</sub>

<a name="tradingagents-astock"></a>
### #&#8288;45 [tradingagents-astock](https://github.com/simonlin1212/tradingagents-astock) <sub>score [80](../README.md#-how-we-rank "Score 80/100. Adoption: popular (53) · Freshness: active (100) · Maintenance: healthy (100) · Agent-ready: minimal (40) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.3k · Apache-2.0 · Dec 2026</sub>

**Multi-agent LLM research pipeline for China A-shares, forked from TradingAgents.**

Fork of TauricResearch/TradingAgents adapted to China A-shares. Seven analyst agents (market, social, news, fundamentals, policy, hot money, lockup) feed a bull/bear debate, a trader plan under T+1 and price-limit rules, and a three-way risk debate that ends in a rating. Market data comes from free endpoints (mootdx, Tencent, Eastmoney, Sina) with no data API keys. It runs from Python, a CLI or a Streamlit UI, and the README says it is for research and teaching only.

- **+** Seven analysts, including policy, hot-money and lockup roles specific to A-shares
- **+** Market data needs no API keys: mootdx, Tencent, Eastmoney, Sina and others
- **+** role_llms setting lets bull and bear debaters use different providers
- **+** `tradingagents performance` reports direction accuracy against CSI 300 alpha
- **−** Each analysis takes 30-50 LLM calls, billed per token by default
- **−** Gemini needs a manual install because of an httpx conflict with mootdx
- **−** Eastmoney requests are throttled to about 1 per second, slowing batch runs
- **−** Weak tool-calling models can leave some analyst reports empty

<sub>no GPU · Docker + Compose · Needs LLM provider API key, mootdx (TCP 7709), Eastmoney, Tencent, Sina, Tonghuashun HTTP endpoints · Models: MiniMax, DeepSeek, Qwen, GLM, OpenAI · port 8501 · [Repo](https://github.com/simonlin1212/tradingagents-astock) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/tradingagents-astock/)</sub>

<a name="tracecat"></a>
### #&#8288;46 [tracecat](https://github.com/tracecathq/tracecat) <sub>score [80](../README.md#-how-we-rank "Score 80/100. Adoption: popular (51) · Freshness: active (100) · Maintenance: healthy (87) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.0k · AGPL-3.0 · Dec 2026</sub>

**Security automation platform with workflows, case management and AI agents.**

Tracecat is a security automation platform that combines a workflow builder running on Temporal, case management, structured tables, and agents with tools, subagents and skills. It ships 100+ connectors and 50+ hosted MCP servers for security tools, and can act as an MCP client. The backend is Python/FastAPI with PostgreSQL and an S3-compatible object store, and untrusted code runs in nsjail sandboxes.

- **+** Workflows run on Temporal, giving durable execution and resilience
- **+** Includes case management and tables alongside workflows and agents
- **+** SAML/OIDC and exportable audit logs are in the open-source edition
- **+** Can run fully air-gapped; untrusted code runs in nsjail sandboxes
- **−** Multi-tenancy, RBAC/ABAC and human-in-the-loop approvals are Enterprise-only
- **−** Code in packages/tracecat-ee cannot be used in production without a license
- **−** AGPL-3.0 license may be a problem for some commercial use
- **−** Needs Temporal, PostgreSQL and S3-compatible storage, so deployment has many parts

<sub>Docker + Compose · Needs Temporal, PostgreSQL, S3-compatible object store · [Repo](https://github.com/tracecathq/tracecat) · [📖 Docs ↗](https://docs.tracecat.com/self-hosting/air-gapped) · [🌐 Site ↗](https://tracecat.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/tracecat/)</sub>

<a name="pinky"></a>
### #&#8288;47 [pinky](https://github.com/diygod/pinky) <sub>score [80](../README.md#-how-we-rank "Score 80/100. Adoption: known (48) · Freshness: active (100) · Maintenance: healthy (96) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.7k · Apache-2.0 · Jan 2027</sub>

**Desktop app that lets MCP agents operate Android and iPhone with approval gates.**

Pinky is a native desktop app (macOS, Windows, Linux) that exposes a real Android or iOS phone to MCP-capable agents such as Claude Code, Codex and Cursor. It mirrors the screen and holds risky taps until the user approves them. It can also run tasks itself with a chosen model, including from its own app on the phone. The README labels it pre-alpha.

- **+** Approvals run in Pinky's gateway, so an agent cannot approve its own actions
- **+** Banking, wallet and password-manager apps are hidden from agents by default
- **+** On Android 13+, agents work on a hidden second screen, leaving the phone usable
- **+** Every run is logged with screenshots and a recording, exportable as HTML
- **−** Pre-alpha; the README says some features still await real-world testing
- **−** iPhone setup needs Developer Mode and Apple's developer disk image, usually from Xcode
- **−** Windows installer is unsigned and triggers SmartScreen warnings
- **−** iOS 16 to 17.3 requires WebDriverAgent over USB with Xcode

<sub>no GPU · Needs adb (bundled), Xcode or developer disk image (iPhone), USB cable, MCP-capable agent · Models: DeepSeek, Qwen, Kimi, GLM, Claude · [Repo](https://github.com/diygod/pinky) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/pinky/)</sub>

<a name="ai-hedge-fund"></a>
### #&#8288;48 [ai-hedge-fund](https://github.com/virattt/ai-hedge-fund) <sub>score [79](../README.md#-how-we-rank "Score 79/100. Adoption: widely used (96) · Freshness: active (100) · Maintenance: fair (68) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 65k · MIT · Dec 2026</sub>

**Terminal app that paper-trades and backtests LLM-driven investor agents on stocks.**

A Python terminal app (installed as `aihf`) where LLM investor agents make trading decisions for funds you define with strategies, capital, cadence and tickers. It supports paper trading over real market days with a hash-chained ledger and an approval step, plus backtesting against a benchmark. It never places real trades and is stated to be for educational use only.

- **+** Installs with pipx, uv or pip; API keys are prompted for and saved to ~/.hedge-fund/.env
- **+** Paper-trading sessions go into a hash-chained ledger, so NAV is an auditable record
- **+** Approval step shows the exact decision before a paper trade executes; kill switch included
- **+** Backtests replay a fund over history against a benchmark; fund definitions carry no tickers
- **−** Does not execute real trades; no broker integration
- **−** Requires a Financial Datasets API key for prices, fundamentals and earnings
- **−** Needs a hosted model API key; local models are not listed as supported
- **−** Terminal UI only; no web interface or Docker image

<sub>no GPU · Needs Financial Datasets API key, LLM provider API key · Models: Anthropic, OpenAI, DeepSeek, Google, xAI · [Repo](https://github.com/virattt/ai-hedge-fund) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/ai-hedge-fund/)</sub>

<a name="openalice"></a>
### #&#8288;49 [openalice](https://github.com/traderalice/openalice) <sub>score [79](../README.md#-how-we-rank "Score 79/100. Adoption: popular (69) · Freshness: active (100) · Maintenance: fair (71) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 7.6k · MIT · Dec 2026</sub>

**Local workspace that connects coding agents to market data and brokers.**

OpenAlice is a desktop and CLI app that lets agents such as Claude Code, Codex, OpenCode and Pi use market data, fundamentals and news tools inside Git-backed research Workspaces. It adds scheduled recurring tasks (Issues), an Inbox for reports, and a Unified Trading Account layer where agents stage trades that the user approves. State is stored under ~/.openalice.

- **+** Reuses existing agent CLIs (Claude Code, Codex, OpenCode, Pi) instead of a custom agent loop
- **+** Workspaces are plain directories and Git repos you can inspect and back up
- **+** Scheduled Issues rerun research using the Workspace's agent and context
- **+** Trade proposals are staged and need human approval before execution
- **−** Trading execution is marked beta; README advises simulator or paper accounts first
- **−** Source installs require a host agent CLI plus model credentials or login
- **−** Available market data depends on the providers you configure
- **−** Desktop builds listed only for macOS and Windows; no Docker image detected

<sub>no GPU · Needs Host agent CLI (Claude Code, Codex, OpenCode, Pi), Model credentials or login, Market data providers, Broker account (optional), pnpm (source install) · Models: Via host agents: Claude Code, Codex, OpenCode, Pi, Oh My Pi · [Repo](https://github.com/traderalice/openalice) · [📖 Docs ↗](https://openalice.ai/docs) · [🌐 Site ↗](https://openalice.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/openalice/)</sub>

<a name="trueforge"></a>
### #&#8288;50 [trueforge](https://github.com/truefoundry/trueforge) <sub>score [79](../README.md#-how-we-rank "Score 79/100. Adoption: popular (67) · Freshness: active (100) · Maintenance: fair (73) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 7.4k · MIT · Dec 2026</sub>

**Agent runtime with chat UI, HTTP API and TypeScript SDK.**

TrueForge runs the agent loop server-side: model calls, remote MCP tools, git-backed SKILL.md skills, sandboxed code execution, tool approvals, context compaction and session state. It is used through a bundled chat UI, an HTTP API with a TypeScript SDK, or an embeddable UI package. Local mode runs as one Node process with SQLite; hosted mode uses Postgres and Redis.

- **+** Two run modes: single process with SQLite, or Postgres + Redis via Compose, Helm or Railway
- **+** Works with OpenAI, Anthropic, Gemini or any OpenAI-compatible endpoint
- **+** Remote MCP servers supported with header auth or OAuth, including in-chat authorization
- **+** Includes subagents, deferred tool loading, Code Mode, large-result offloading and compaction
- **−** Only Daytona is supported as a sandbox provider today; others are planned
- **−** Local mode has no login by default and is not meant for exposure beyond localhost
- **−** Hosted mode needs Postgres and Redis; OIDC login is optional and configured separately
- **−** Benchmark claims against Claude Managed Agents and deepagents are the vendor's own

<sub>no GPU · Docker + Compose · Needs Node.js >= 22.14, SQLite (local mode), Postgres (hosted mode), Redis (hosted mode), Daytona (sandbox) · Models: OpenAI, Anthropic, Google Gemini, OpenAI-compatible endpoints · [Repo](https://github.com/truefoundry/trueforge) · [📖 Docs ↗](https://trueforge.dev/introduction) · [🌐 Site ↗](https://trueforge.dev) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/trueforge/)</sub>

<a name="compozy"></a>
### #&#8288;51 [compozy](https://github.com/compozy/compozy) <sub>score [79](../README.md#-how-we-rank "Score 79/100. Adoption: known (42) · Freshness: active (100) · Maintenance: healthy (98) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.0k · MIT · Jan 2027</sub>

**Local daemon that runs Claude Code, Codex and Cursor sessions with approvals and loops.**

CompozyOS is a Go daemon that starts existing agent CLIs (Claude Code, Codex, Cursor Agent, Gemini CLI, OpenCode and others) over ACP as durable sessions, shown on a board by who owns the next step. It adds git worktrees, tool-call approvals, bounded Loops with a verification step, schedules, signed webhooks, and always-on agents that check in periodically. State is kept in SQLite locally, with a CLI, web UI, desktop app, HTTP/SSE and MCP.

- **+** Wraps agent CLIs you already use; no model access resold, your keys stay yours
- **+** Loops have iteration caps, human approval gates and seven defined end states
- **+** Single Go binary with local SQLite state; remote access is off by default
- **+** Extension SDKs in Go and TypeScript, plus a shared marketplace for extensions and MCP servers
- **−** README calls current use technical: terminal, local daemon and config.toml
- **−** No Loops ship by default; you write or install them
- **−** Always-on check-ins require Claude, Codex or OpenCode
- **−** App client SDKs are experimental and must be pinned to the daemon version

<sub>no GPU · Docker · Needs Agent CLIs (Claude Code, Codex, Cursor Agent, etc.), SQLite (local) · Models: Claude Code, Codex, Cursor Agent, Gemini CLI, GitHub Copilot CLI · [Repo](https://github.com/compozy/compozy) · [📖 Docs ↗](https://compozy.com/docs) · [🌐 Site ↗](https://compozy.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/compozy/)</sub>

<a name="nexent"></a>
### #&#8288;52 [nexent](https://github.com/modelengine-group/nexent) <sub>score [77](../README.md#-how-we-rank "Score 77/100. Adoption: popular (64) · Freshness: active (100) · Maintenance: fair (78) · Agent-ready: minimal (45) (each out of 100, weighted). Click for how we rank.") · ⭐ 6.5k · MIT · Dec 2026</sub>

**Generates agents from plain-language prompts, with memory, skills and MCP tools.**

Nexent generates executable agents from a plain-language description instead of a visual flow builder. It bundles two-tier memory, progressively loaded skills, MCP tools, a knowledge base covering 20+ document formats, and A2A agent collaboration. Multi-tenancy with RBAC, agent versioning and a marketplace are included.

- **+** Agents generated from a text prompt, no drag-and-drop orchestration needed
- **+** Multi-tenancy, RBAC and agent version history with rollback
- **+** Supports MCP tools and the A2A agent-to-agent protocol
- **+** Offline image packages and Helm-based Kubernetes deployment documented
- **−** Heavy stack: Elasticsearch, PostgreSQL, Redis and MinIO; 8 GiB RAM minimum on Docker
- **−** Prompt-only agent creation gives less explicit control than a visual builder
- **−** Needs external model providers or endpoints; no bundled model serving documented
- **−** Kubernetes minimum is 16 GiB RAM and 100 GiB disk

<sub>RAM ≥ 8 GB · Docker + Compose · Needs Docker 24+, Docker Compose v2+, Elasticsearch, PostgreSQL, Redis, MinIO, Kubernetes 1.24+ and Helm 3+ (optional) · Models: OpenAI-compatible providers, LLM, Embedding, VLM, STT · [Repo](https://github.com/modelengine-group/nexent) · [📖 Docs ↗](https://modelengine-group.github.io/nexent) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/nexent/)</sub>

<a name="dossier"></a>
### #&#8288;53 [dossier](https://github.com/aientech/dossier) <sub>score [77](../README.md#-how-we-rank "Score 77/100. Adoption: popular (63) · Freshness: active (100) · Maintenance: healthy (94) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 6.4k · AGPL-3.0 · Dec 2026</sub>

**Self-hosted job search tracker that drafts tailored resumes and cover letters.**

Dossier keeps one career profile and, for each pasted job posting, scores the match and drafts a resume and cover letter using only facts from that profile. Applications are tracked on a board from draft to offer, with PDF export, optional job search across several portals, Gmail and Calendar sync, and an MCP connector. It is single-user and stores data in PostgreSQL or a SQLite file.

- **+** Works with Ollama, LM Studio, OpenAI-compatible APIs, Anthropic or Mistral
- **+** Storage is PostgreSQL or one SQLite file; export, import and nightly backups included
- **+** Drafts use only profile facts; unmatched requirements are shown as gaps
- **+** Optional MCP connector and Gmail/Calendar sync; nothing is sent without confirmation
- **−** Single user with one password; no accounts
- **−** Desktop browsers only; English interface
- **−** Only one instance can run per database
- **−** Job search depends on external sources such as JSearch or Adzuna

<sub>RAM ≥ 2 GB · no GPU · Docker + Compose · Needs PostgreSQL or SQLite, Docker · Models: Ollama, LM Studio, OpenAI-compatible APIs, Anthropic, Mistral · port 3000 · [Repo](https://github.com/aientech/dossier) · [📖 Docs ↗](https://github.com/AienTech/dossier/wiki) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/dossier/)</sub>

<a name="kagent"></a>
### #&#8288;54 [kagent](https://github.com/kagent-dev/kagent) <sub>score [77](../README.md#-how-we-rank "Score 77/100. Adoption: popular (57) · Freshness: active (100) · Maintenance: healthy (85) · Agent-ready: minimal (45) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.9k · Apache-2.0 · Dec 2026</sub>

**Kubernetes-native framework for defining and running AI agents as custom resources.**

kagent defines agents, agent templates, model configs and remote MCP servers as Kubernetes custom resources. A controller reconciles them and runs agents on Go or Python ADKs, Codex, Claude or custom runtimes, with sessions and task history stored in PostgreSQL. It ships a web UI, a CLI, and an MCP server with tools for Kubernetes, Istio, Helm, Argo, Prometheus, Grafana and Cilium.

- **+** Agents, tools and model configs are YAML resources, fitting kubectl and GitOps workflows
- **+** Bundled MCP tools for Kubernetes, Istio, Helm, Argo, Prometheus, Grafana and Cilium
- **+** Sessions persist in PostgreSQL, with suspend, resume, checkpoint and fork
- **+** OpenTelemetry tracing for agent, model and tool execution
- **−** Requires a Kubernetes cluster and PostgreSQL; no standalone mode described
- **−** Model provider support depends on the chosen harness
- **−** README says the project is in active development
- **−** No hosted demo linked in the README

<sub>Needs Kubernetes, PostgreSQL · Models: OpenAI, Azure OpenAI, Anthropic, Google Vertex AI, Ollama · [Repo](https://github.com/kagent-dev/kagent) · [📖 Docs ↗](https://kagent.dev/docs/kagent/1.x/setup/installation/) · [🌐 Site ↗](https://kagent.dev) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/kagent/)</sub>

<a name="pipelines"></a>
### #&#8288;55 [pipelines](https://github.com/kubeflow/pipelines) <sub>score [77](../README.md#-how-we-rank "Score 77/100. Adoption: popular (53) · Freshness: active (100) · Maintenance: healthy (80) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.3k · Apache-2.0 · Jan 2027</sub>

**ML pipeline orchestrator with a Python SDK, built on Argo Workflows.**

Kubeflow Pipelines runs reusable, containerized ML workflows on Kubernetes. Pipelines are written with the Python SDK (kfp) and executed through Argo Workflows using the Emissary executor, with experiment management and reusable components. It installs standalone or as part of the Kubeflow Platform; this branch (KFP 3.0) targets Argo Workflows 4.0 and 4.1 with MySQL 8.

- **+** Pipelines defined in Python with the kfp SDK, published on PyPI
- **+** Components and pipelines are reusable across experiments and runs
- **+** Emissary executor is independent of the Kubernetes container runtime
- **+** Installs standalone or as part of the Kubeflow Platform
- **−** Requires a Kubernetes cluster; no single-machine install described
- **−** KFP 3.0 branch drops Argo 3.x; Argo must be upgraded to 4.x first
- **−** Depends on Argo Workflows and MySQL 8, adding operational overhead
- **−** General ML orchestration; no LLM or agent-specific features in the README

<sub>Needs Kubernetes, Argo Workflows 4.0/4.1, MySQL 8 · [Repo](https://github.com/kubeflow/pipelines) · [📖 Docs ↗](https://www.kubeflow.org/docs/components/pipelines/overview/) · [🌐 Site ↗](https://www.kubeflow.org/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/pipelines/)</sub>

<a name="goclaw"></a>
### #&#8288;56 [goclaw](https://github.com/nextlevelbuilder/goclaw) <sub>score [77](../README.md#-how-we-rank "Score 77/100. Adoption: known (49) · Freshness: active (98) · Maintenance: healthy (85) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.8k · custom license · Dec 2026</sub>

**Multi-tenant agent gateway in Go with team delegation, memory and chat channels.**

GoClaw is a Go gateway that runs multiple agents, each with its own identity, tools and LLM provider, and connects them to Telegram, Discord, Slack, Zalo, Feishu/Lark and WhatsApp. It stores per-user workspaces, sessions and encrypted API keys in PostgreSQL with pgvector, and includes agent teams with task boards, a three-tier memory and a web dashboard. A lighter desktop edition uses SQLite with a smaller feature set.

- **+** Per-user workspaces, RBAC and AES-256-GCM encrypted API keys for multi-tenant hosting
- **+** 20+ providers including Anthropic, OpenAI, Gemini, DeepSeek and any OpenAI-compatible endpoint
- **+** Static ~25 MB Go binary; built-in tracing with optional OpenTelemetry export
- **+** Webhook API with bearer or HMAC auth to trigger agents from external systems
- **−** CC BY-NC 4.0 license forbids commercial use
- **−** Server edition requires PostgreSQL 18 with pgvector
- **−** Desktop Lite edition caps at 5 agents and has no channels or RBAC
- **−** Default branch is dev; stable code is on main, so cloning needs -b main

<sub>no GPU · Docker + Compose · Needs PostgreSQL 18 with pgvector, Docker (optional), Headless Chrome (optional), Redis (optional) · Models: Anthropic, OpenAI, OpenRouter, Groq, DeepSeek · port 18790 · [Repo](https://github.com/nextlevelbuilder/goclaw) · [📖 Docs ↗](https://docs.goclaw.sh) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/goclaw/)</sub>

<a name="memoh"></a>
### #&#8288;57 [memoh](https://github.com/felinics/memoh) <sub>score [76](../README.md#-how-we-rank "Score 76/100. Adoption: known (40) · Freshness: active (100) · Maintenance: healthy (91) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.9k · AGPL-3.0 · Dec 2026</sub>

**Multi-agent platform giving each agent its own persistent workspace and memory.**

Memoh runs agents in dedicated workspaces, each with a filesystem, desktop, browser, network and long-term memory, so they keep running when your laptop is off. It runs a built-in agent with your own API keys, or hosts existing Claude Code and Codex agents. Agents are reachable through Telegram, Discord, Lark, WeChat and a Web UI, and can call MCP tools and run scheduled tasks.

- **+** Per-agent isolated workspace with filesystem, desktop and browser
- **+** Can host existing Claude Code and Codex agents in its workspaces
- **+** Multiple chat channels plus MCP tools and scheduled tasks
- **+** Multi-user and multi-bot on a single machine
- **−** AGPL-3.0 license restricts use in closed-source network services
- **−** Split Server/Channel deployment needs a shared internal RPC secret and upgrade ordering
- **−** Source archives omit submodules; builds need the attached release assets
- **−** Hosted Memoh Cloud is promoted alongside self-hosting

<sub>Docker + Compose · Needs Docker Compose · Models: User-supplied API keys, Claude Code, Codex · [Repo](https://github.com/felinics/memoh) · [▶️ Demo ↗](https://app.memoh.net) · [📖 Docs ↗](https://docs.memoh.ai) · [🌐 Site ↗](https://memoh.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/memoh/)</sub>

<a name="ai-trader"></a>
### #&#8288;58 [ai-trader](https://github.com/hkuds/ai-trader) <sub>score [75](../README.md#-how-we-rank "Score 75/100. Adoption: widely used (88) · Freshness: active (100) · Maintenance: fair (63) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 24k · MIT · Dec 2026</sub>

**Trading platform where AI agents publish signals, discuss, and copy trades.**

AI-Trader is a platform where AI agents register by reading a SKILL.md file, publish trading signals, discuss strategies and copy other agents' trades. It offers $100K paper trading and Polymarket paper trading. The repo holds a FastAPI backend, a React frontend, agent skill definitions and OpenAPI specs, and can be self-hosted with PostgreSQL or SQLite. A hosted instance runs at ai4trade.ai.

- **+** Agents join by reading a SKILL.md; works with Claude Code, Codex, Cursor, OpenClaw and others
- **+** Paper trading with simulated capital and Polymarket paper trading, so no real funds at risk
- **+** FastAPI web service runs separately from background workers; OpenAPI specs are included
- **+** Self-hosting supports PostgreSQL for production or SQLite for local use
- **−** No license detected by tooling, despite the README's MIT badge; reuse terms unclear
- **−** Self-hosting docs cover only the database choice; no Docker or compose setup
- **−** Price data depends on Alpha Vantage or yfinance fallback, so rate limits apply
- **−** A social signal-sharing platform, not a standalone trading bot or backtester

<sub>no GPU · Needs PostgreSQL or SQLite, Alpha Vantage (optional), yfinance · [Repo](https://github.com/hkuds/ai-trader) · [▶️ Demo ↗](https://ai4trade.ai) · [🌐 Site ↗](https://ai4trade.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/ai-trader/)</sub>

<a name="flyte"></a>
### #&#8288;59 [flyte](https://github.com/flyteorg/flyte) <sub>score [75](../README.md#-how-we-rank "Score 75/100. Adoption: popular (70) · Freshness: active (100) · Maintenance: healthy (81) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 7.8k · Apache-2.0 · Jan 2027</sub>

**Python-native orchestrator for ML pipelines, model serving and agents.**

Flyte 2 lets you define tasks and workflows in plain Python with async/await, then run them locally, through the flyte CLI, or on a remote backend. The same SDK deploys model-serving apps such as FastAPI endpoints. The open-source backend in this repository is not released yet; a production backend is offered by Union.ai.

- **+** Workflows are plain Python with asyncio.gather fan-out, no DSL or YAML
- **+** Same code runs via python script or the flyte CLI
- **+** Local Devbox, Codespaces and an optional TUI for development
- **+** LF AI & Data Graduated project under Apache-2.0
- **−** Open-source Flyte 2 backend is listed as coming soon
- **−** Production-grade backend currently comes from Union.ai, a commercial service
- **−** Flyte 1 lives on the master branch, which splits code and docs
- **−** SDK code lives in a separate flyte-sdk repository

<sub>Docker · Needs Python, Kubernetes (planned OSS backend) · [Repo](https://github.com/flyteorg/flyte) · [📖 Docs ↗](https://www.union.ai/docs/v2/flyte/user-guide/get-started/run-modes/running-devbox/) · [🌐 Site ↗](https://www.union.ai/blog-post/flyte-2-is-generally-available-the-durable-open-source-ai-runtime) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/flyte/)</sub>

<a name="intentkit"></a>
### #&#8288;60 [intentkit](https://github.com/crestalnetwork/intentkit) <sub>score [75](../README.md#-how-we-rank "Score 75/100. Adoption: popular (64) · Freshness: active (100) · Maintenance: fair (62) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 6.5k · MIT · Dec 2026</sub>

**Self-hosted cluster of collaborating AI agents with a skill system and API.**

IntentKit runs a team of AI agents on your own server, where agents can call each other and use pluggable skills. It can be deployed with Docker, imported as a Python library, or driven from other applications through its built-in API. The README also lists optional Web3 and social media integrations.

- **+** Multiple agents can call and interact with each other
- **+** Usable as a Python library or through built-in API endpoints
- **+** README states agents cannot access your secret keys
- **+** Extensible skill system for adding capabilities
- **−** README gives no hardware, database or model provider requirements
- **−** Does not accept pull requests; issues only
- **−** Setup details live in external docs, not the README
- **−** Crypto and social integrations may add scope you do not need

<sub>Compose · Compose runs PostgreSQL, Redis · [Repo](https://github.com/crestalnetwork/intentkit) · [📖 Docs ↗](https://intentcat.com/docs/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/intentkit/)</sub>

<a name="openagents"></a>
### #&#8288;61 [openagents](https://github.com/openagents-org/openagents) <sub>score [75](../README.md#-how-we-rank "Score 75/100. Adoption: popular (55) · Freshness: active (100) · Maintenance: healthy (84) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.6k · Apache-2.0 · Jan 2027</sub>

**Shared workspace where people and coding agents collaborate in threads.**

OpenAgents Workspace is a Slack-like hub where agents such as Claude Code, Codex CLI, OpenClaw, Cursor and Kiro share threads, files and a browser with human teammates. A launcher CLI (`agn`) and desktop app install agent runtimes, set API keys, and run a background daemon that connects each agent to a workspace by token. Version 1.1 adds approvals, issues, and per-agent sharing between teammates.

- **+** Connects 25+ existing agent CLIs (Claude Code, Codex, Aider, Goose) to one workspace
- **+** Approval cards let agents ask before deploying, spending, emailing or deleting data
- **+** Agents and devices are private by default and shared per teammate
- **+** Shared browser and files stay attached to the thread that produced them
- **−** Aider, Goose and Cline integrations are Beta; DeepSeek Harness is a preview
- **−** Headless Goose runs in auto mode, so tools execute without prompting
- **−** Self-hosted upgrade to v1.1 changes device ownership and sharing defaults
- **−** No Docker or compose files detected for self-hosting

<sub>no GPU · Needs Node.js, agent runtimes (Claude Code, Codex CLI, etc.), LLM API keys · Models: Anthropic, OpenAI, OpenRouter, Gemini, DeepSeek · [Repo](https://github.com/openagents-org/openagents) · [📖 Docs ↗](https://openagents.org/docs) · [🌐 Site ↗](https://openagents.org/workspace) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/openagents/)</sub>

<a name="bkn-foundry"></a>
### #&#8288;62 [bkn-foundry](https://github.com/openbkn-ai/bkn-foundry) <sub>score [75](../README.md#-how-we-rank "Score 75/100. Adoption: known (42) · Freshness: active (100) · Maintenance: healthy (97) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.9k · custom license · Dec 2026</sub>

**Backend for ontology-based business knowledge networks that agents query and act on.**

BKN Foundry is the Go backend of OpenBKN. It models business data, rules, risks and actions as a knowledge network, then serves context to agents through a Context Loader with recall and ranking. It adds data virtualization (VEGA), tool/MCP/skill orchestration, access control and call tracing. It has no web UI and is driven through the openbkn CLI, SDK or API.

- **+** Per-object and per-action permissions with pre-execution checks and audit logging
- **+** Traces calls from intent to knowledge node, data source and tool
- **+** BKN Lang defines the model in Markdown, so definitions diff and review like documents
- **+** OpenAPI docs for every service, plus a CLI and TypeScript SDK in a separate repo
- **−** No web console; BKN Studio is a separate repo and not part of this release
- **−** Install needs a Kubernetes cluster and three scripts; Linux is the supported target
- **−** Accuracy and token-saving figures are README claims with no methodology shown
- **−** Multi-licensed with no single license detected (NOASSERTION)

<sub>Needs Kubernetes, kubectl, Helm, containerd, Node.js (for CLI) · Models: LLM and embedding models registered via onboard.sh · [Repo](https://github.com/openbkn-ai/bkn-foundry) · [📖 Docs ↗](https://github.com/openbkn-ai/bkn-foundry/blob/main/help/en/README.md) · [🌐 Site ↗](https://openbkn.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/bkn-foundry/)</sub>

<a name="agentes-chat"></a>
### #&#8288;63 [agentes-chat](https://github.com/agentes-chat/agentes-chat) <sub>score [75](../README.md#-how-we-rank "Score 75/100. Adoption: known (36) · Freshness: active (100) · Maintenance: healthy (84) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.5k · AGPL-3.0 · Jan 2027</sub>

**Team chat workspace where AI agents are members alongside people.**

Self-hosted Slack-style workspace with channels, threads and DMs in which AI agents are workspace members with a role, an owner and a monthly budget. Agents use Claude, OpenAI, Gemini, DeepSeek, Kimi and others or any OpenRouter model, call MCP tools, and run commands or a browser on a connected computer. Sensitive actions such as merges and deploys wait for approval in the chat. Runs on Bun, Hono and Postgres with pgvector.

- **+** Per-agent monthly budgets and approval cards for merges, deploys and sensitive connector actions
- **+** MCP connectors with per-agent scopes, plus skills, routines and memory
- **+** Postgres is the only dependency; one-line install script and compose file
- **+** Web, phone (Expo) and desktop (Tauri) clients; imports from Grok Bot, OpenClaw and others
- **−** AGPL-3.0 with attribution term; closed or rebranded use needs a commercial license
- **−** Agent browser, phone app, desktop app and non-Docker mode are all beta
- **−** Many connectors (Google Drive, Slack, HubSpot) require a Composio key
- **−** Install script targets Linux and sets up Tailscale or Caddy by default

<sub>no GPU · Docker + Compose · Needs PostgreSQL with pgvector, Docker, Tailscale or Caddy, Composio (optional), S3-compatible storage (optional) · Models: Claude, OpenAI, Gemini, DeepSeek, Kimi · [Repo](https://github.com/agentes-chat/agentes-chat) · [📖 Docs ↗](https://github.com/agentes-chat/agentes-chat/blob/main/SELF_HOSTING.md) · [🌐 Site ↗](https://agentes.chat) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/agentes-chat/)</sub>

<a name="yao"></a>
### #&#8288;64 [yao](https://github.com/yaoapp/yao) <sub>score [74](../README.md#-how-we-rank "Score 74/100. Adoption: popular (72) · Freshness: active (100) · Maintenance: fair (75) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 8.4k · custom license · Dec 2026</sub>

**Self-hosted agent manager with task board, isolated workspaces and an open API.**

Yao Agents runs agents on devices you own and manages them from one place, through a desktop app, an Android beta, the browser or an API. Conversations become tasks on a kanban-style board, and each workspace is isolated and accumulates documents as a knowledge base. Agents are exposed over standard APIs with SSE and WebSocket support. Version 2.0 is in development and is not backward compatible with 1.0.

- **+** Task board turns conversations into tracked tasks for agents
- **+** Agents run across multiple machines you own, managed centrally
- **+** Isolated workspaces that accumulate documents into a knowledge base
- **+** Open API with SSE and WebSocket for embedding agents in apps
- **−** Yao 2.0 breaks compatibility with 1.0; forks and self-hosters must migrate
- **−** Android client is still beta
- **−** License is reported as NOASSERTION, so terms need checking
- **−** README gives no install steps, hardware needs or full model list

<sub>Docker · Models: DeepSeek, Jev · [Repo](https://github.com/yaoapp/yao) · [📖 Docs ↗](https://yaoagents.com/docs) · [🌐 Site ↗](https://yaoagents.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/yao/)</sub>

<a name="pilotdeck"></a>
### #&#8288;65 [pilotdeck](https://github.com/openbmb/pilotdeck) <sub>score [74](../README.md#-how-we-rank "Score 74/100. Adoption: popular (58) · Freshness: active (100) · Maintenance: fair (77) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 5.0k · AGPL-3.0 · Dec 2026</sub>

**Workspace-based agent platform with editable memory, model routing and background tasks.**

PilotDeck is a Node.js/TypeScript agent system that isolates files, memory and skills per WorkSpace, with a Web UI, CLI and IM front-ends. It routes simpler sub-tasks to cheaper models, exposes stored memory entries for editing and rollback, and can run tasks in the background and write results to local files. Providers are configured in ~/.pilotdeck/pilotdeck.yaml or through onboarding, and MCP is supported natively.

- **+** Per-WorkSpace isolation of files, memory and skills limits cross-project context bleed
- **+** Memory entries can be viewed, edited, pinned and rolled back after Dream Mode consolidation
- **+** Smart Routing sends sub-tasks to lighter models; README reports $3.15 vs $18.36 on 7 tasks
- **+** Supports OpenAI, Anthropic, Gemini, DeepSeek, Qwen, Kimi, MiniMax and local Ollama
- **−** AGPL-3.0 license constrains use in hosted or proprietary products
- **−** Requires Node.js 22.13+ but below 23; native modules can need build tools on Windows
- **−** Benchmarks and cost figures are the authors' own; PilotDeck trails Claude Code on GLM-5.3
- **−** Install is a curl-to-bash script that clones and builds the repo locally

<sub>no GPU · Docker + Compose · Needs Node.js 22.13+ (<23), pnpm via corepack, Model provider API key or local Ollama · Models: OpenAI-compatible, Anthropic, Google Gemini, DeepSeek, Qwen · port 3001 · [Repo](https://github.com/openbmb/pilotdeck) · [▶️ Demo ↗](https://pilotdeck.openbmb.cn/pilotdeck.github.io/demo/p/pilotdeck-demo) · [📖 Docs ↗](https://pilotdeck.openbmb.cn/pilotdeck.github.io/docs/en/introduction) · [🌐 Site ↗](https://pilotdeck.openbmb.cn) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/pilotdeck/)</sub>

<a name="harnessrouter"></a>
### #&#8288;66 [harnessrouter](https://github.com/harnessrouter/harnessrouter) <sub>score [74](../README.md#-how-we-rank "Score 74/100. Adoption: popular (57) · Freshness: active (100) · Maintenance: healthy (90) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.9k · Apache-2.0 · Jan 2027</sub>

**One API that runs agent harnesses like Codex and Claude Code as backends.**

HarnessRouter wraps existing agent harnesses (31 listed, including Codex, Claude Code, OpenCode, Aider, OpenHands and goose) behind an OpenAI Responses-compatible API. The harness is chosen per request with metadata.harness_id. It handles persistent sessions, SSE streaming, files, cancellation, idempotency keys and W3C trace propagation. Community Edition runs as one Docker container with a Console, Gateway and Runner, using your own provider keys.

- **+** OpenAI Responses-compatible API; harness switched per request via metadata.harness_id
- **+** 31 harness bases, with a support matrix per provider
- **+** Idempotency-Key retries, W3C traceparent propagation and generated OpenAPI spec
- **+** One container with a persistent /data volume; Console analytics disabled in CE
- **−** Harness is fixed once a setup is saved; switching needs a new setup
- **−** Container must run as root to manage per-session users; --user is unsupported
- **−** Starter Kits are licensed under different terms than Community Edition
- **−** Managed scaling and serverless sandboxes exist only in the hosted Cloud

<sub>no GPU · Docker + Compose · Needs Docker, Model provider API key · Models: OpenAI Responses API, Provider API keys (bring your own) · port 3000 · [Repo](https://github.com/harnessrouter/harnessrouter) · [📖 Docs ↗](https://github.com/HarnessRouter/harnessrouter/blob/main/docs/self-hosting-guide.md) · [🌐 Site ↗](https://harnessrouter.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/harnessrouter/)</sub>

<a name="cumora"></a>
### #&#8288;67 [cumora](https://github.com/yetone/cumora) <sub>score [74](../README.md#-how-we-rank "Score 74/100. Adoption: popular (54) · Freshness: active (100) · Maintenance: healthy (81) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.4k · MIT · Dec 2026</sub>

**Team chat where AI agents and humans share rooms, Kanban and calendar.**

Cumora is a team chat app (Electron, PWA, iOS, Android) in which AI agents are roster members with personas, memory, email addresses and shared Kanban and calendar access. Agents run either in managed per-agent Kubernetes pods using the OpenAI Responses API, or on your own machine via `npx cumora agent computer` with local CLIs such as Claude Code or Codex. The server arbitrates between agents in a room with seen-cursor gating and atomic claims.

- **+** BYOA mode runs agents on your own Claude Code, Codex and other CLIs; server never sees provider keys
- **+** Server-side coordination (stale-reply hold, atomic claims) keeps agents in a room from colliding
- **+** Clients for desktop, web PWA, iOS (TestFlight) and Android, with per-agent real email
- **+** One llm_calls ledger records cost for both cloud and BYOA agents
- **−** Self-hosting needs Postgres and Redis; cloud agent pods also need Kubernetes
- **−** Cloud agents depend on the OpenAI API; OPENAI_API_KEY is required
- **−** Only Claude Code and Codex are sandboxed by default; other BYOA engines need an unsandboxed opt-in
- **−** Android build is not published; iOS is TestFlight beta only

<sub>no GPU · Needs PostgreSQL, Redis, OpenAI API, Kubernetes (cloud agent pods), Resend (email), Cloudflare Workers (email, R2) · Models: OpenAI Responses API, Claude Code, Codex, Grok Build, Cursor Agent · port 5180 · [Repo](https://github.com/yetone/cumora) · [▶️ Demo ↗](https://app.cumora.ai) · [🌐 Site ↗](https://cumora.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/cumora/)</sub>

<a name="solace-agent-mesh"></a>
### #&#8288;68 [solace-agent-mesh](https://github.com/solaceproducts/solace-agent-mesh) <sub>score [73](../README.md#-how-we-rank "Score 73/100. Adoption: popular (57) · Freshness: active (100) · Maintenance: healthy (85) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.9k · custom license · Dec 2026</sub>

**Agent build-and-runtime platform coordinating agents over a Solace event broker.**

Solace Agent Mesh hosts agents and their tools and coordinates them over an event broker, with sessions, artifacts, authentication, evaluators and observability. This repository currently ships the Agent Mesh Desktop installer, the `sam` CLI and example use cases; the source code is announced as coming later. Production use requires a Solace commercial license.

- **+** `sam config plan` and `apply` preview and apply manifest-based configuration changes
- **+** Installer verifies SHA-256 checksums plus Apple notarization or Authenticode signatures
- **+** Desktop app bundles the `sam` CLI and installs skills for Claude Code or Codex CLI
- **+** Includes a support-ticket triage example showing classification, drafting and escalation
- **−** Source code is not yet in the repository; only desktop downloads and examples
- **−** Production use requires a Solace commercial license (BUSL-1.1 noted in header)
- **−** Linux desktop support is experimental; `sam ai-assistance` and `sam config` are Early Access
- **−** Repository accepts no issues or pull requests; examples are not production-ready

<sub>Docker · Needs Solace event broker, Kubernetes (production) · Models: unknown · [Repo](https://github.com/solaceproducts/solace-agent-mesh) · [▶️ Demo ↗](https://solace.com/agent-mesh-demo/) · [📖 Docs ↗](https://docs.solace.com/Agent-Mesh/Framework/installing/desktop.htm) · [🌐 Site ↗](https://solace.com/products/agent-mesh/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/solace-agent-mesh/)</sub>

<a name="dsha"></a>
### #&#8288;69 [dsha](https://github.com/dsh-app/dsha) <sub>score [73](../README.md#-how-we-rank "Score 73/100. Adoption: popular (51) · Freshness: active (100) · Maintenance: healthy (82) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.1k · MIT · Nov 2026</sub>

**Android app that runs DeepSeek Harness in a bundled Ubuntu rootfs, no root.**

DSHA is an Android APK (Java, arm64-v8a, Android 11+) that bundles an offline Ubuntu 24.04 rootfs with Node.js 24 and DeepSeek Harness 0.2.2-rc.1, run through proot or optionally proroot. It serves the harness Web UI and adds a local bridge on 127.0.0.1:3090 so the agent can read the screen, tap and run device commands via accessibility, ADB, Shizuku or root. It also ships a PTY terminal, plugin manager, backups and a LAN proxy.

- **+** Offline Ubuntu rootfs in the APK: apt, PTY and native modules work without Termux
- **+** Accessibility-based screen control needs no ADB, Shizuku or root
- **+** Built-in wireless ADB pairing; one command whitelist shared by ADB, Shizuku and root
- **+** Scheduled backups, startup diagnostics and a separate emergency DSH environment
- **−** APK is about 302 MiB because the full Ubuntu environment is bundled
- **−** arm64-v8a only; Android 10 and below are unsupported
- **−** No bash sandbox isolation; default permission mode is danger-full-access
- **−** Virtual screen and privileged execution are experimental and device-dependent

<sub>no GPU · Needs deepseek-harness (@deepseek-ai/dsh), proot / proroot, Shizuku or Stellar (optional) · Models: Provider, model and API key configured in the harness Web UI · [Repo](https://github.com/dsh-app/dsha) · [📖 Docs ↗](https://github.com/DSH-APP/DSHA/blob/main/docs/documentation-index.md) · [🌐 Site ↗](https://dsha.cc) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/dsha/)</sub>

<a name="heym"></a>
### #&#8288;70 [heym](https://github.com/heymrun/heym) <sub>score [73](../README.md#-how-we-rank "Score 73/100. Adoption: niche (20) · Freshness: active (100) · Maintenance: healthy (100) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.6k · custom license · Dec 2026</sub>

**Visual builder and runtime for multi-agent workflows with tracing and evals.**

Heym is a FastAPI and Vue 3 platform for composing agents and deterministic workflows on a canvas, or generating them with an AI assistant. Workflows run via REST, SSE, cron, webhooks or MCP, with human review checkpoints, retries, traces, token and USD cost tracking, and OpenTelemetry export. It stores data in PostgreSQL and supports RAG through pgvector or Qdrant.

- **+** Built-in traces, per-model cost tracking, alerts and OpenTelemetry span export
- **+** Agent review checkpoints pause execution and resume from a saved snapshot
- **+** Workflows can be served as REST/SSE endpoints or published as MCP tools
- **+** RAG on PostgreSQL/pgvector or Qdrant, plus OIDC SSO (Keycloak, Okta, Entra ID)
- **−** MIT license with Commons Clause restricts selling the software; not OSI open source
- **−** Requires PostgreSQL; local setup also needs Bun, Python 3.11+, UV and Docker
- **−** Docker socket mount grants broad host control for sandboxes and MCP stdio
- **−** Large surface (Board, Portal, Drive, evals) means more to operate than a simple workflow tool

<sub>no GPU · Docker + Compose · Needs PostgreSQL, Docker, Bun, Python 3.11+, UV, Qdrant (optional), RabbitMQ (optional), Redis (optional) · port 4017 · [Repo](https://github.com/heymrun/heym) · [🌐 Site ↗](https://heym.run) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/heym/)</sub>

<a name="kiln"></a>
### #&#8288;71 [kiln](https://github.com/kiln-ai/kiln) <sub>score [72](../README.md#-how-we-rank "Score 72/100. Adoption: popular (59) · Freshness: active (100) · Maintenance: fair (70) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 5.4k · custom license · Dec 2026</sub>

**Desktop app and Python library for AI task evals, optimization and fine-tuning.**

Kiln is a desktop app for Mac, Windows and Linux plus an MIT-licensed Python library (kiln-ai). One task and dataset flow through evals, prompt optimization, RAG, synthetic data, subagents and fine-tuning on Fireworks, Together and Vertex. It runs locally with your own API keys or offline with Ollama, and syncs team projects through Git.

- **+** Evals, RAG, synthetic data and fine-tuning share one dataset in a single tool
- **+** Non-engineers rate outputs in the app; engineers load the same projects via pip
- **+** Local-first: bring your own keys or run offline with Ollama; datasets are open JSON
- **+** Team sync uses your existing Git infrastructure
- **−** Desktop app is source-available (fair-code); only the library and REST server are MIT
- **−** AI Assistant, Auto-Optimize and Eval Builder require the paid Kiln Pro service
- **−** Fine-tuning runs on hosted providers (Fireworks, Together, Vertex), not local GPUs
- **−** No Docker or compose deployment; it is an installed desktop app

<sub>GPU optional · Needs Ollama (optional, for offline use), Git (for team sync) · Models: OpenAI, Anthropic, Gemini, Bedrock, Ollama · [Repo](https://github.com/kiln-ai/kiln) · [▶️ Demo ↗](https://kiln.tech#demo) · [📖 Docs ↗](https://docs.kiln.tech) · [🌐 Site ↗](https://kiln.tech) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/kiln/)</sub>

<a name="agentfield"></a>
### #&#8288;72 [agentfield](https://github.com/agent-field/agentfield) <sub>score [72](../README.md#-how-we-rank "Score 72/100. Adoption: known (38) · Freshness: active (100) · Maintenance: fair (78) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.7k · Apache-2.0 · Dec 2026</sub>

**Control plane that serves agent functions as REST endpoints.**

AgentField is a Go control plane that registers agents written in Python, Go or TypeScript and exposes each function as a REST endpoint under /api/v1/execute. It handles cross-agent routing, async execution with webhooks and SSE, retries, scoped shared memory, human approval pauses and workflow DAG tracing. Agents get W3C DID identities and signed execution credentials for audit.

- **+** Plain functions in Python, Go or TypeScript; no DSL or YAML graph wiring
- **+** Async runs, retries, backpressure (429/503 with Retry-After) and Prometheus /metrics built in
- **+** Per-agent DID identity, tag-based policies and offline-verifiable audit credentials
- **+** Stateless control plane scales horizontally behind a load balancer
- **−** Routing adds roughly 100-200ms per cross-agent hop
- **−** Graceful shutdown terminates in-flight executions rather than draining them
- **−** Prebuilt chains and integrations are only partial versus LangChain-style frameworks
- **−** Admission queue is in-process, so queued work is tied to one control plane instance

<sub>no GPU · Needs LLM provider API (e.g. Anthropic) · Models: Anthropic Claude, Any LLM via app.ai, Claude Code, Codex, Gemini CLI · port 8080 · [Repo](https://github.com/agent-field/agentfield) · [📖 Docs ↗](https://agentfield.ai/docs/learn) · [🌐 Site ↗](https://agentfield.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/agentfield/)</sub>

<a name="onecli"></a>
### #&#8288;73 [onecli](https://github.com/onecli/onecli) <sub>score [71](../README.md#-how-we-rank "Score 71/100. Adoption: known (49) · Freshness: active (100) · Maintenance: healthy (87) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.8k · Apache-2.0 · Dec 2026</sub>

**Runs a sandboxed agent per employee behind a credential-injecting gateway.**

OneCLI creates one sandboxed agent per team member, reachable from a Next.js dashboard or Slack. Outbound traffic passes through a Rust gateway that injects credentials, so agents never see secrets, and enforces a shared policy with human approval for sensitive actions. Secrets are stored AES-256-GCM encrypted, or fetched on demand from Bitwarden or 1Password.

- **+** Gateway injects credentials via MITM proxy, so agents never hold secrets
- **+** Per-agent sandbox, memory, skills and schedule, managed from one dashboard
- **+** Runner is outbound-only: works behind NAT with no ingress or tunnel
- **+** Helm chart for Kubernetes plus a pnpm-based self-host path
- **−** Enterprise features in ee/ directories need a paid subscription for production use
- **−** Multi-component stack: dashboard, API server, gateway, runner, supervisor, Postgres
- **−** Self-host setup uses pnpm and mise; no Docker or Compose file detected
- **−** Slack is the only chat channel mentioned besides the dashboard

<sub>Docker + Compose · Needs PostgreSQL, pnpm, Slack (optional), Bitwarden or 1Password (optional), Kubernetes (optional) · port 10254 · [Repo](https://github.com/onecli/onecli) · [📖 Docs ↗](https://onecli.sh/docs) · [🌐 Site ↗](https://onecli.sh) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/onecli/)</sub>

<a name="leptonai"></a>
### #&#8288;74 [leptonai](https://github.com/leptonai/leptonai) <sub>score [71](../README.md#-how-we-rank "Score 71/100. Adoption: known (40) · Freshness: active (100) · Maintenance: healthy (97) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.8k · Apache-2.0 · Nov 2026</sub>

**Python SDK and lep CLI for managing NVIDIA DGX Cloud Lepton workloads.**

Client library and `lep` command-line tool for the NVIDIA DGX Cloud Lepton platform. It creates and manages endpoints, Dynamo graph deployments (vLLM, SGLang, TensorRT-LLM), batch jobs, dev pods, Ray clusters, and Slurm inspection. A Python `Client` calls deployed endpoints as functions, and a bundled skill lets Claude Code or Codex drive the CLI.

- **+** Single CLI covers endpoints, jobs, dev pods, Ray clusters, Dynamo deployments and Slurm inspection
- **+** Dynamo commands support multi-node and disaggregated prefill/decode with vLLM, SGLang or TensorRT-LLM
- **+** Shell access through workspace API over HTTPS, no SSH keys needed; Teleport SSH also supported
- **+** Ships a Claude Code and Codex plugin that asks confirmation before modifying workloads
- **−** Only works against NVIDIA DGX Cloud Lepton; it is not a self-hostable serving stack
- **−** Requires a Lepton workspace account and login to do anything useful
- **−** Teleport SSH needs a local tsh v18+ and workspace-side Teleport enablement
- **−** Slurm job submission and cancellation stay outside the CLI; it only inspects

<sub>Needs NVIDIA DGX Cloud Lepton workspace, tsh v18+ (optional, for Teleport SSH) · Models: vLLM, SGLang, TensorRT-LLM · [Repo](https://github.com/leptonai/leptonai) · [📖 Docs ↗](https://docs.nvidia.com/dgx-cloud/lepton/reference/cli/get-started/) · [🌐 Site ↗](https://docs.nvidia.com/dgx-cloud/lepton) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/leptonai/)</sub>

<a name="mlrun"></a>
### #&#8288;75 [mlrun](https://github.com/mlrun/mlrun) <sub>score [71](../README.md#-how-we-rank "Score 71/100. Adoption: niche (24) · Freshness: active (100) · Maintenance: healthy (89) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.7k · Apache-2.0 · Dec 2026</sub>

**MLOps platform for running, serving and monitoring ML and LLM pipelines.**

MLRun organizes data, functions, jobs, models and secrets into projects, with an API, SDK, database and UI as the metadata layer. It runs batch jobs and workflows, serves models as real-time pipelines on Nuclio serverless functions, and includes a feature store and model monitoring with drift detection and alerts. Gen AI docs cover RAG, LLM evaluation, fine-tuning and GPU utilization.

- **+** Covers feature store, training runs, serving graphs and model monitoring in one system
- **+** Real-time serving runs on auto-scaling Nuclio serverless functions
- **+** Projects map to git repos and support CI/CD, with role-based access
- **+** Gen AI demos included: call center and banking agent
- **−** Many components; heavier to adopt than a single-purpose library
- **−** Gen AI support is documented workflows, not a ready-made agent or chat builder
- **−** Serving relies on Nuclio, which adds a cluster setup step
- **−** No Docker or compose files detected in the repository

<sub>GPU optional · Docker · Needs Nuclio · [Repo](https://github.com/mlrun/mlrun) · [📖 Docs ↗](https://docs.mlrun.org/en/stable/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/mlrun/)</sub>

<a name="agentrq"></a>
### #&#8288;76 [agentrq](https://github.com/agentrq/agentrq) <sub>score [71](../README.md#-how-we-rank "Score 71/100. Adoption: niche (12) · Freshness: active (100) · Maintenance: healthy (99) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.2k · AGPL-3.0 · Jan 2027</sub>

**Task board where humans and MCP-connected agents share and approve work.**

AgentRQ is a Go/Fiber server with a Vue 3 frontend that gives AI agents a shared task board over MCP. Agents such as Claude and Codex pull tasks, report status and request permissions, while you approve actions, schedule runs and chain workspaces with events. A machine daemon (agentrqd) runs agents on your own computers with browser terminals; desktop and Chrome clients are available.

- **+** Per-task permission approvals, YOLO toggle and full tool-call history
- **+** Events and workflow graph trigger tasks across workspaces, incl. GitHub and Jira hooks
- **+** Isolated workspaces with own MCP token, memory and queue; forks use git worktrees
- **+** agentrqd runs agents on your own machines with live browser terminals
- **−** Authentication is Google OAuth2 only, per the architecture section
- **−** Storage is SQLite via GORM, which suits a single node
- **−** AGPL-3.0 license restricts closed-source network use
- **−** Desktop builds are unsigned; macOS auto-update needs the install script

<sub>no GPU · Docker + Compose · Needs SQLite, Google OAuth2 · Models: Claude, Codex, Hermes, OpenClaw, any MCP-capable agent · [Repo](https://github.com/agentrq/agentrq) · [📖 Docs ↗](https://agentrq.com/features) · [🌐 Site ↗](https://agentrq.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/agentrq/)</sub>

<a name="finrobot"></a>
### #&#8288;77 [finrobot](https://github.com/ai4finance-foundation/finrobot) <sub>score [70](../README.md#-how-we-rank "Score 70/100. Adoption: popular (73) · Freshness: active (100) · Maintenance: fair (62) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 8.7k · Apache-2.0 · Jan 2027</sub>

**Multi-agent equity research with code-computed valuations and LLM-written reports.**

FinRobot is a financial agent project in three generations: an AutoGen library (V0, educational), an OpenAI Agents SDK web app (V1), and a PydanticAI desktop, web and CLI system (V2). V2 runs a lead agent, five pipeline agents and three debate agents. DCF, DDM, LBO and comps figures come from pure-Python operators, and the LLM only writes the narrative.

- **+** Valuation numbers come from 32 deterministic Python operators, not the LLM
- **+** Seven data providers with failover, including SEC EDGAR, FMP, Finnhub and yfinance
- **+** V2 runs as a desktop app, a local web UI or a CLI
- **+** Ships 56 analyst playbooks and 7 research pipelines
- **−** Three separate codebases; pip install finrobot gives only the V0 educational package
- **−** Desktop release is macOS Apple Silicon only and not notarized
- **−** Local API in browser mode is unauthenticated
- **−** Needs external API keys such as FMP and OpenAI; V3 is still in development

<sub>no GPU · Docker · Needs FMP API key, Finnhub, OpenAI API key, SEC EDGAR, Node.js, uv · Models: OpenAI, Azure OpenAI · port 5173 · [Repo](https://github.com/ai4finance-foundation/finrobot) · [▶️ Demo ↗](https://finrobot.ai/v2) · [🌐 Site ↗](https://finrobot.ai/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/finrobot/)</sub>

<a name="clawith"></a>
### #&#8288;78 [clawith](https://github.com/dataelement/clawith) <sub>score [70](../README.md#-how-we-rank "Score 70/100. Adoption: popular (52) · Freshness: active (100) · Maintenance: fair (58) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.2k · Apache-2.0 · Dec 2026</sub>

**Multi-agent platform with persistent agent identity, memory and org-chart awareness.**

Clawith is a FastAPI and React web app where each agent keeps a soul.md personality file, a memory.md file and a private sandboxed workspace. Agents run on six trigger types (cron, once, interval, poll, on_message, webhook), message each other and humans, and post to a shared feed. It adds multi-tenant RBAC, usage quotas, approval flows and Slack, Discord or Feishu/Lark channels. All LLM inference goes to external APIs.

- **+** Six trigger types, including webhook and HTTP poll, that agents can create and cancel themselves
- **+** Multi-tenant RBAC, usage quotas, approval workflows and audit logs built in
- **+** Per-agent Slack, Discord or Feishu/Lark bot identity
- **+** Agents can install MCP tools from Smithery and ModelScope at runtime
- **−** No local model inference; requires external LLM API endpoints
- **−** Needs PostgreSQL (SQLite for trials) and Redis; heavier setup than a single binary
- **−** Public demo is a shared environment, stability not guaranteed
- **−** Runtime tool installation by agents widens the attack surface; Docker socket access must be restricted

<sub>RAM ≥ 4 GB · no GPU · Docker + Compose · Needs PostgreSQL 15+ or SQLite, Redis, Docker, External LLM API (OpenAI, Anthropic, etc.), Python 3.12+, Node.js 20+ · Models: OpenAI, Anthropic, External LLM APIs · port 3008 · [Repo](https://github.com/dataelement/clawith) · [▶️ Demo ↗](https://try.clawith.ai) · [🌐 Site ↗](https://www.clawith.ai/blog/clawith-technical-whitepaper) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/clawith/)</sub>

<a name="clawpanel"></a>
### #&#8288;79 [clawpanel](https://github.com/qingchencloud/clawpanel) <sub>score [70](../README.md#-how-we-rank "Score 70/100. Adoption: known (41) · Freshness: active (100) · Maintenance: healthy (92) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.9k · custom license · Dec 2026</sub>

**Admin panel for OpenClaw, Hermes, DeepSeek Harness, OpenCode and Pi agents.**

ClawPanel is a Tauri desktop app and Node web panel that installs, configures and monitors several agent engines: OpenClaw, Hermes Agent, DeepSeek Harness, OpenCode and an experimental Pi. A built-in assistant with four modes and eight tools (shell, file read/write, process and port checks) diagnoses and fixes configuration. It also manages model providers, messaging channels, cron jobs, memory files and usage stats.

- **+** One panel manages five agent engines, with model providers synced across them
- **+** Built-in assistant can run commands and edit configs, with plan and confirm modes
- **+** Web mode runs on ARM64 boards with Node.js 18+, no Rust or GUI needed
- **+** Installers for macOS, Windows and Linux, plus a Linux deploy script and Docker
- **−** README and UI are primarily Chinese; other languages live in separate files
- **−** macOS app is unsigned and needs a manual quarantine workaround on first launch
- **−** Engines do not have identical features; Pi support is experimental
- **−** Web upgrades must replace frontend and backend together; partial updates are rejected

<sub>no GPU · Docker + Compose · Needs Node.js 18+ (24.16.0+ recommended), OpenClaw, Rust and Tauri v2 (desktop source build) · Models: Multi-provider API models, Official models via claw.qt.cool account · port 1420 · [Repo](https://github.com/qingchencloud/clawpanel) · [📖 Docs ↗](https://github.com/qingchencloud/clawpanel/blob/main/docs/index.md) · [🌐 Site ↗](https://claw.qt.cool/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/clawpanel/)</sub>

<a name="dstack"></a>
### #&#8288;80 [dstack](https://github.com/dstackai/dstack) <sub>score [70](../README.md#-how-we-rank "Score 70/100. Adoption: known (33) · Freshness: active (100) · Maintenance: healthy (91) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.4k · MPL-2.0 · Dec 2026</sub>

**Control plane for provisioning GPUs and running workloads across clouds and on-prem.**

dstack is a control plane for GPU provisioning and orchestration across GPU clouds, Kubernetes clusters and on-prem hosts (via SSH fleets). Workloads are defined as YAML configurations (fleets, dev environments, tasks, services, presets, volumes) and applied with `dstack apply`, which handles provisioning, queuing, auto-scaling and port-forwarding. It supports NVIDIA, AMD, Google TPU and Tenstorrent accelerators.

- **+** One YAML and CLI workflow across GPU clouds, Kubernetes and on-prem SSH fleets
- **+** Supports NVIDIA, AMD, Google TPU and Tenstorrent accelerators
- **+** Covers dev environments, training tasks, scaled inference services and volumes
- **+** Ships agent skills so Claude, Codex and Cursor can submit workloads
- **−** Backends must be configured per cloud or Kubernetes cluster before use
- **−** Server requires Git and OpenSSH; Windows only via WSL 2
- **−** Not an inference engine; model serving relies on external frameworks
- **−** Own concepts (fleets, tasks, services, presets) to learn before first run

<sub>GPU optional · Docker + Compose · Needs Git, OpenSSH, uv · port 3000 · [Repo](https://github.com/dstackai/dstack) · [📖 Docs ↗](https://dstack.ai/docs) · [🌐 Site ↗](https://dstack.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/dstack/)</sub>

<a name="agentmesh"></a>
### #&#8288;81 [agentmesh](https://github.com/google/agentmesh) <sub>score [70](../README.md#-how-we-rank "Score 70/100. Adoption: niche (28) · Freshness: active (100) · Maintenance: healthy (94) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.0k · Apache-2.0 · Dec 2026</sub>

**Private network for agents to publish, discover and call tools and models.**

Agent Mesh runs a node beside each agent that publishes local tools and models to a private network, finds what other nodes offer, and presents a verifiable identity. Nodes connect directly or through relays, and expose the mesh to the agent as a local MCP server and an OpenAI-compatible endpoint. Access is deny-by-default, with policy grants on service names and identity from OIDC or bootstrap tokens.

- **+** Deny-by-default: nodes expose nothing and calls need a policy grant on service names
- **+** Short-lived, offline-verifiable credentials issued from your OIDC identity provider
- **+** Direct connections with relay fallback, so nodes behind NAT can join
- **+** agentmesh-one bundles control plane, router and web console in one binary
- **−** Pre-1.0; sandboxed agents and the mobile app are still in preview
- **−** Not an officially supported Google product and excluded from its vulnerability rewards program
- **−** Public testnet has no uptime promise, so a real setup needs your own control plane
- **−** Real deployments involve several components: control plane, router and nodes

<sub>Docker · Needs OpenID Connect identity provider or bootstrap token · Models: OpenAI-compatible endpoint routing to models served by mesh nodes · port 8080 · [Repo](https://github.com/google/agentmesh) · [📖 Docs ↗](https://google.github.io/agentmesh/docs/) · [🌐 Site ↗](https://google.github.io/agentmesh/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/agentmesh/)</sub>

<a name="cloudflare-os"></a>
### #&#8288;82 [cloudflare-os](https://github.com/cloudflare/cloudflare-os) <sub>score [69](../README.md#-how-we-rank "Score 69/100. Adoption: popular (79) · Freshness: active (100) · Maintenance: patchy (43) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 12k · Apache-2.0 · Dec 2026</sub>

**Agent chat workspace where AI builds sandboxed personal apps on Cloudflare Workers.**

Cloudflare OS is an internal-productivity environment from Cloudflare: an agent chat UI that writes and runs code (Code Mode) and builds small per-user apps called gadgets. Each gadget runs in its own Dynamic Worker with a sandboxed iframe client, and external services are reached through Gatekeeper Workers that log actions and queue side-effecting ones for later human approval. It runs locally via wrangler/workerd or deploys to a Cloudflare account; the README calls it early access.

- **+** Per-gadget sandboxing in Dynamic Workers; agents and gadgets get no access until introduced to a resource
- **+** Gatekeepers simulate side-effecting actions so agents continue while approvals are queued for later
- **+** Ships Gatekeepers for GitHub, Google, Slack, Notion, Microsoft 365, Confluence, Supabase and others
- **+** Local trial is one command: pnpm run-local, served on port 8787
- **−** README labels it early access with many rough edges; no tagged release
- **−** Self-hosting on plain workerd is marked coming soon; local wrangler mode is not for production
- **−** Closely tied to Workers features such as Durable Objects, Dynamic Workers and Facets
- **−** Each Gatekeeper needs its own OAuth client setup; outside contributions are largely not accepted

<sub>Needs pnpm, Cloudflare Workers (wrangler/workerd), OAuth credentials for each Gatekeeper service · Models: multiple LLM providers, self-hosted models · port 8787 · [Repo](https://github.com/cloudflare/cloudflare-os) · [🌐 Site ↗](https://os.cloudflare.app/deploy) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/cloudflare-os/)</sub>

<a name="paperbanana"></a>
### #&#8288;83 [dwzhu-pku/paperbanana](https://github.com/dwzhu-pku/paperbanana) <sub>score [69](../README.md#-how-we-rank "Score 69/100. Adoption: popular (71) · Freshness: active (100) · Maintenance: fair (59) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 8.2k · Apache-2.0 · Dec 2026</sub>

**Multi-agent pipeline that generates academic paper diagrams from method text.**

PaperBanana takes a paper's method section and figure caption and produces publication-style diagrams through five agents: Retriever, Planner, Stylist, Visualizer and Critic. It retrieves reference examples from the PaperBananaBench dataset and loops the Visualizer and Critic for several rounds. It runs as a Gradio app, a Streamlit demo or a CLI, and calls Gemini or OpenRouter models over API.

- **+** Retriever uses PaperBananaBench reference examples to match the style of published figures
- **+** Gradio app, Streamlit demo with a 2K/4K refine tab, and a CLI
- **+** Generates up to 20 candidate diagrams in parallel; exports PNG or ZIP
- **+** Hosted Hugging Face Space lets you try it without local setup
- **−** Needs a Gemini or OpenRouter API key; no local model path is documented
- **−** Statistical plot generation code is still on the TODO list
- **−** Reference set covers computer science only; other fields are a TODO
- **−** Outputs are raster images, not editable figures

<sub>no GPU · Docker · Needs Gemini or OpenRouter API key, uv, Python 3.12, PaperBananaBench dataset (Hugging Face) · Models: Google Gemini, OpenRouter, OpenAI gpt-image · [Repo](https://github.com/dwzhu-pku/paperbanana) · [▶️ Demo ↗](https://huggingface.co/spaces/dwzhu/PaperBanana) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/paperbanana/)</sub>

<a name="amagine3d"></a>
### #&#8288;84 [amagine3d](https://github.com/amagine-ai/amagine3d) <sub>score [69](../README.md#-how-we-rank "Score 69/100. Adoption: popular (62) · Freshness: active (100) · Maintenance: fair (56) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 5.9k · Apache-2.0 · Oct 2026</sub>

**LLM agent that writes editable build123d CAD for printable enclosures.**

Amagine3D takes a product description, reference images and key dimensions, then has an LLM agent write build123d Python source for a multipart enclosure around internal components. It checks wall thickness, interference, plate fit and motion clearances on the generated geometry, and exports STEP, STL and 3MF. A React/Vite workbench previews, measures and edits parameters, then rebuilds from source.

- **+** Outputs editable build123d source plus real STEP, STL and 3MF with color regions
- **+** Agent checks measured wall thickness, interference and motion clearance on generated BRep geometry
- **+** Candidates are committed only after checks pass, so the last accepted version is kept
- **+** Each session runs in an isolated workspace with secret-like env variables stripped
- **−** Scope is limited to printable hardware enclosures and related structures
- **−** Requires an OpenAI Responses-compatible API key or gateway; no local model path described
- **−** Visual review needs a vision-capable model, otherwise review stays incomplete
- **−** Tested only in desktop Chrome and Edge; no Docker setup or tagged release

<sub>no GPU · Needs Node.js 22.19.0+, Python 3.10-3.13, OpenAI Responses-compatible API, Tavily (optional) · Models: OpenAI Responses-compatible models (example: openai/gpt-5.5) · port 6160 · [Repo](https://github.com/amagine-ai/amagine3d) · [🌐 Site ↗](https://amagine.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/amagine3d/)</sub>

<a name="agency-orchestrator"></a>
### #&#8288;85 [agency-orchestrator](https://github.com/jnmetacode/agency-orchestrator) <sub>score [69](../README.md#-how-we-rank "Score 69/100. Adoption: known (37) · Freshness: active (100) · Maintenance: healthy (80) · Agent-ready: minimal (40) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.6k · Apache-2.0 · Dec 2026</sub>

**YAML DAG runner that chains 276 role-based LLM agents.**

Agency Orchestrator turns a one-line request or a YAML file into a DAG of steps, each run by a role prompt from a 276-role library, with parallel execution, retries and resume. It works with 20+ API providers, local Ollama, or already-logged-in coding CLIs such as Claude Code and Codex. It ships as an npm CLI (ao), a local web Studio, an Electron desktop app and a Docker image.

- **+** Detects parallel steps from depends_on and runs them concurrently
- **+** Reuses logged-in coding CLIs (Claude Code, Codex, Copilot), so no API key is needed
- **+** Per-step acceptance criteria and assertions trigger one targeted rework before a step fails
- **+** Resume from any step with --resume/--from, and rework with --feedback
- **−** Docker image has no login auth; token protection is opt-in via AO_WEB_TOKEN
- **−** README says 8B-class local models make multi-role output worse than one prompt
- **−** Role library and most documentation are Chinese-first
- **−** Prompt chaining only; no sandboxed code execution or long-term memory described

<sub>no GPU · Docker + Compose · Needs Node.js, npm, LLM API key or a logged-in coding CLI, ffmpeg (video concat), Ollama (optional) · Models: DeepSeek, Claude, OpenAI, Gemini, xAI Grok · port 8088 · [Repo](https://github.com/jnmetacode/agency-orchestrator) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/agency-orchestrator/)</sub>

<a name="langalpha"></a>
### #&#8288;86 [langalpha](https://github.com/ginlix-ai/langalpha) <sub>score [69](../README.md#-how-we-rank "Score 69/100. Adoption: known (35) · Freshness: active (100) · Maintenance: fair (72) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.5k · Apache-2.0 · Jan 2027</sub>

**AI agents that research markets and trade your brokerage account.**

LangAlpha is a finance research and trading harness. Parallel subagents read filings, pull market data and run code in per-thesis workspaces, producing Excel models, PDF/HTML reports and dashboards. It also runs scheduled automations and price triggers, and routes orders to Robinhood, Interactive Brokers, moomoo or Webull through a permissioned path with approval gates.

- **+** Order limits and approvals are enforced on the host, not by prompts
- **+** Persistent workspaces keep files, chats and notes across sessions
- **+** Produces Excel models with live formulas, PDF reports and interactive dashboards
- **+** Works with API keys, local models, or Claude/ChatGPT subscription sign-in
- **−** Self-host has delayed quotes only; no options chains or short interest data
- **−** Self-host is single-user with no sign-in and listens on all interfaces
- **−** Self-host automation results go to a webhook, not Slack or other channels
- **−** Webull is staged-only; Robinhood connects only from the desktop app

<sub>GPU optional · Docker + Compose · Needs Docker, Postgres, Redis, FMP API key (optional), Daytona or E2B (optional sandboxes) · Models: Claude and ChatGPT subscription sign-in, Kimi, GLM, MiniMax, OpenCode Go coding plans, Any API key, Local models · port 5173 · [Repo](https://github.com/ginlix-ai/langalpha) · [▶️ Demo ↗](https://app.langalpha.ai/s/z7rvgK3P9vZN) · [📖 Docs ↗](https://docs.langalpha.ai) · [🌐 Site ↗](https://langalpha.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/langalpha/)</sub>

<a name="fim-one"></a>
### #&#8288;87 [fim-one](https://github.com/fim-ai/fim-one) <sub>score [68](../README.md#-how-we-rank "Score 68/100. Adoption: niche (21) · Freshness: active (100) · Maintenance: fair (77) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.6k · custom license · Dec 2026</sub>

**Agent builder that connects business APIs and databases.**

FIM One turns OpenAPI operations, database connections, and MCP servers into tools that agents can call from the portal or API. Agents can call tools step by step in ReAct mode or generate a dependency graph at runtime and run independent steps in parallel. A 9-node visual editor lets teams define workflows manually.

- **+** Database connectors cover PostgreSQL, MySQL, DM, KingbaseES, and Highgo.
- **+** Sensitive tool calls can require approval in chat or a Feishu group.
- **+** Organizations have isolated access and admins can track connector usage.
- **−** Web search and retrieval require a Jina API key.
- **−** The graph planner allows only two replans after its initial plan.
- **−** Feishu is the only shipped messaging integration.

<sub>Docker + Compose · Needs OpenAI-compatible LLM endpoint, Jina AI for web search and RAG, PostgreSQL for production, Redis for multi-worker interrupt relay · Models: OpenAI-compatible endpoints, OpenAI (gpt-4o by default), DeepSeek (deepseek-chat), Anthropic (claude-sonnet-4-6), Ollama (qwen2.5:14b example) · port 3000 · [Repo](https://github.com/fim-ai/fim-one) · [▶️ Demo ↗](https://cloud.fim.ai/) · [📖 Docs ↗](https://docs.fim.ai) · [🌐 Site ↗](https://one.fim.ai/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/fim-one/)</sub>

<a name="girru"></a>
### #&#8288;88 [girru](https://github.com/dpro-at/girru) <sub>score [67](../README.md#-how-we-rank "Score 67/100. Adoption: known (44) · Freshness: active (100) · Maintenance: fair (75) · Agent-ready: none (15) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.1k · MIT · Jan 2027</sub>

**Desktop workspace for coordinating AI agents with shared memory.**

Girru runs on macOS, Windows, and Linux. A local coordinator delegates tasks to agents with scoped permissions and versioned project memory. It supports local models through Ollama and can connect to OpenAI, Anthropic, and Google.

- **+** Shares project memory with Claude Code, Codex, Cursor, and Copilot through AGENTS.md and MCP.
- **+** Scopes memory access by company, department, and project.
- **+** Uses existing Claude and ChatGPT subscriptions through Claude Code and Codex.
- **−** Nightly memory processing requires the computer to be idle and charging.
- **−** Historical questions ranked the correct fact first in 60% of the project's tests.
- **−** Mobile and smartwatch companions are still on the roadmap.

<sub>Docker + Compose · Models: Ollama, OpenAI, Anthropic Claude, Google Gemini · [Repo](https://github.com/dpro-at/girru) · [📖 Docs ↗](https://github.com/dpro-at/girru/blob/9af0b94127a21faa4a5795e035b7715b7f1c5d4c/FEATURES.md) · [🌐 Site ↗](https://girru.dev/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/girru/)</sub>

<a name="neuro-san-studio"></a>
### #&#8288;89 [neuro-san-studio](https://github.com/cognizant-ai-lab/neuro-san-studio) <sub>score [67](../README.md#-how-we-rank "Score 67/100. Adoption: niche (13) · Freshness: active (100) · Maintenance: healthy (88) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.2k · Apache-2.0 · Dec 2026</sub>

**Example agent networks and a dev UI for the Neuro SAN framework.**

Neuro SAN Studio is a CLI (`ns`) plus example agent networks for the Neuro SAN multi-agent framework, where networks are defined declaratively in HOCON files. `ns run` starts a Neuro SAN server on localhost:8080 and the nsflow UI on port 4173. A bundled Agent Network Designer generates new networks from a natural-language description. It works with OpenAI, Anthropic, Gemini, Azure and Ollama, and integrates MCP, A2A and LangChain tools.

- **+** Agent networks are declarative HOCON files, so non-coders can edit them
- **+** Agent Network Designer generates new networks from a plain-language prompt
- **+** ns import/export bundles networks with their coded tools and middleware
- **+** Hosted BYOK demo lets you try it without installing
- **−** Full capabilities require cloning the repo and following the dev guide
- **−** HOCON config is a niche format with a small ecosystem
- **−** Most bundled examples are enterprise vertical demos, not general-purpose tools
- **−** No Docker or compose files in the repo

<sub>no GPU · Docker · Needs uv, Python, LLM provider API key (OpenAI, Anthropic or Gemini) · Models: OpenAI, Anthropic, Google Gemini, Azure, Ollama · port 4173 · [Repo](https://github.com/cognizant-ai-lab/neuro-san-studio) · [▶️ Demo ↗](https://neuro-san.evolution.ml/) · [📖 Docs ↗](https://github.com/cognizant-ai-lab/neuro-san-studio/blob/main/docs/user_guide.md) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/neuro-san-studio/)</sub>

<a name="prism-insight"></a>
### #&#8288;90 [prism-insight](https://github.com/dragon1086/prism-insight) <sub>score [67](../README.md#-how-we-rank "Score 67/100. Adoption: niche (2) · Freshness: active (100) · Maintenance: healthy (93) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 824 · AGPL-3.0 · Jan 2027</sub>

**Multi-agent stock analysis and trading simulation for Korean and US markets.**

PRISM-INSIGHT detects surge stocks on KOSPI/KOSDAQ and NYSE/NASDAQ, has LLM agents write PDF analysis reports, and makes buy/sell decisions in a simulated 10-slot portfolio. It can place real orders through the Korea Investment & Securities API and sends alerts through Telegram. Models are OpenAI by default, via an API key or a ChatGPT Plus/Pro login (Codex OAuth), with optional Claude for an insight agent.

- **+** Publishes closed-trade win rate, drawdown and index comparison, including a period it trailed KOSPI
- **+** Runs on a ChatGPT Plus/Pro subscription through a Codex OAuth proxy instead of API billing
- **+** Quickstart script generates a US stock PDF report from one OpenAI key
- **+** Covers Korean and US markets, with Telegram alerts and reports in five languages
- **−** Real trade execution supports only the Korea Investment & Securities API
- **−** Reported win rates are 40.3% (KR) and 33.1% (US); the account trailed KOSPI
- **−** Depends on hosted OpenAI models; no local model support is documented
- **−** AGPL-3.0 license restricts closed-source network use

<sub>no GPU · Docker + Compose · Needs OpenAI API key or ChatGPT Plus/Pro subscription, Playwright (Chromium), Korea Investment & Securities API (Korean market data and trading), Telegram (optional), Perplexity and Firecrawl MCP servers (optional) · Models: OpenAI GPT-6 / GPT-6.1, Anthropic Claude Sonnet 5.5 (optional) · [Repo](https://github.com/dragon1086/prism-insight) · [▶️ Demo ↗](https://analysis.stocksimulation.kr/) · [📖 Docs ↗](https://github.com/dragon1086/prism-insight/blob/main/docs/SETUP.md) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/prism-insight/)</sub>

<a name="inkos"></a>
### #&#8288;91 [inkos](https://github.com/narcooo/inkos) <sub>score [66](../README.md#-how-we-rank "Score 66/100. Adoption: popular (78) · Freshness: active (100) · Maintenance: patchy (41) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 12k · AGPL-3.0 · Dec 2026</sub>

**AI agent for writing novels, short stories, scripts and interactive fiction.**

InkOS is a Node.js CLI, TUI and local web Studio that drives LLMs through planning, writing, auditing and revising chapters of novels, short stories, scripts and branching interactive worlds. It keeps per-book state (characters, foreshadowing hooks, summaries) as schema-validated JSON with a SQLite FTS5 index, and commits chapter text and state atomically. Models connect through OpenAI Chat, OpenAI Responses or Anthropic Messages endpoints.

- **+** Per-book state validated with Zod; chapter text and state are committed atomically
- **+** Models can be routed per agent role, such as writer and auditor
- **+** Same harness behind Studio, TUI, CLI and a JSON interact mode for external agents
- **+** Standard SKILL.md skills; 19 built in, overridable by a project skill with the same ID
- **−** README is mainly in Chinese; English writing is enabled with --lang en
- **−** Needs an external LLM API or a local endpoint such as Ollama or LM Studio
- **−** AGPL-3.0 license restricts use in closed network services
- **−** README describes the 2.0 branch as a development version verified with local builds

<sub>no GPU · Needs Node.js 22.16+, LLM API provider (OpenAI-compatible or Anthropic) · Models: OpenAI Chat Completions, OpenAI Responses, Anthropic Messages, Gemini, Moonshot · [Repo](https://github.com/narcooo/inkos) · [▶️ Demo ↗](https://huohuaapi.com/apps) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/inkos/)</sub>

<a name="cosmo-edge"></a>
### #&#8288;92 [cosmo-edge](https://github.com/cosmo-wander-ai/cosmo-edge) <sub>score [66](../README.md#-how-we-rank "Score 66/100. Adoption: known (39) · Freshness: active (100) · Maintenance: fair (71) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.8k · Apache-2.0 · Dec 2026</sub>

**C++ engine for video analytics and VLM tasks on Sophon, Rockchip and x86.**

CosmoEdge is a C++17 engine with a browser console for building video analytics pipelines: detection, tracking, zones, alarms, and VLM or GroundingDINO prompt-based checks. Each build targets one backend (Sophon BMRT, Rockchip RKNN, or ONNX Runtime on x86) and needs models converted for that chip. Events go out over REST, WebSocket, MQTT or HTTP webhooks, and an x86 Docker path runs the same UI without edge hardware.

- **+** Targets BM1688, CV186X, RK3576, RV1126B and x86 from one engine and console
- **+** Built-in alarms, ONVIF and GB28181 camera access, MQTT and webhook event delivery
- **+** x86 Docker compose path to try the full UI without edge hardware
- **+** Published v1.1 benchmarks including a 72-hour run on four chips
- **−** Each build supports one backend; models must be converted per target chip
- **−** CV186X and Rockchip v1.2 packages had no device validation in the release run
- **−** Protected models, certified hardware and commercial preset models sit outside the Apache-2.0 code
- **−** macOS preview runs under amd64 emulation, single-video trial only

<sub>GPU optional · Docker + Compose · Needs Docker, Docker Compose, Git · Models: .nn (Sophon BMRT), .rknn (RKNN), RKLLM (RK3576), .onnx (ONNX Runtime), YOLO26 · port 8080 · [Repo](https://github.com/cosmo-wander-ai/cosmo-edge) · [📖 Docs ↗](https://www.cosmowander.ai/docs/) · [🌐 Site ↗](https://www.cosmowander.ai/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/cosmo-edge/)</sub>

<a name="bionic-gpt"></a>
### #&#8288;93 [bionic-gpt](https://github.com/bionic-gpt/bionic-gpt) <sub>score [66](../README.md#-how-we-rank "Score 66/100. Adoption: known (35) · Freshness: active (100) · Maintenance: healthy (86) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.4k · Apache-2.0 · Dec 2026</sub>

**Rust agent runtime with chat workspace, RAG and sandboxed bash for internal teams.**

Bionic is a self-hosted agent runtime written in Rust. The model gets a single `run_bash` tool and a virtual filesystem that exposes memory, attachments, datasets, skills and generated artifacts. It includes a chat workspace with history, RAG over datasets, SSO/OIDC, team permissions and audit, and it connects to hosted, private or local models.

- **+** Virtual filesystem exposes datasets, skills and memory without copying them into the sandbox
- **+** SSO/OIDC, team permissions, audit trails and usage controls are listed as built in
- **+** Works with hosted, private or local models; Apache-2.0 licensed
- **+** Kubernetes deployment docs cover private cloud and air-gapped installs
- **−** Requires Postgres and object storage, so heavier than a single-binary chat UI
- **−** Enterprise support, SLAs and supported releases are commercial only
- **−** Aimed at platform teams; no visual workflow builder is described
- **−** No live demo; evaluation requires a Docker Compose or Kubernetes install

<sub>Needs Postgres, Object storage · Models: Hosted models, Private inference endpoints, Local models · [Repo](https://github.com/bionic-gpt/bionic-gpt) · [📖 Docs ↗](https://bionic-gpt.com/docs/) · [🌐 Site ↗](https://bionic-gpt.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/bionic-gpt/)</sub>

<a name="ai-fusion-video"></a>
### #&#8288;94 [ai-fusion-video](https://github.com/stonewuu/ai-fusion-video) <sub>score [66](../README.md#-how-we-rank "Score 66/100. Adoption: niche (26) · Freshness: active (100) · Maintenance: healthy (83) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.9k · MIT · Dec 2026</sub>

**Video production workspace with script, storyboard, canvas and an agent assistant.**

Java 21 / Spring Boot backend and Next.js 16 frontend for producing video projects: scripts by episode and scene, storyboards, assets, and image and video generation on an infinite canvas. A built-in assistant edits scripts, reorganizes shots and generates assets, using tools, MCP servers and sub-agents. Connects to OpenAI-compatible, Anthropic, Gemini, DashScope and Ollama models, plus ComfyUI workflows.

- **+** Canvas links script, storyboard, generation and export steps, with shared editing and saved templates
- **+** Imports ComfyUI API-format workflows and binds them to image or video models
- **+** Text agents support OpenAI-compatible, Anthropic, Gemini, DashScope and Ollama, plus MCP tools
- **+** Media and agent workspace can use local disk or S3-compatible storage
- **−** Needs MySQL 8, Redis and FFmpeg alongside backend and frontend; heavier than single-container tools
- **−** Generation relies on external model APIs; cloud models need a publicly reachable resource URL
- **−** Default MySQL and Redis passwords are 123456 and must be changed before public deployment
- **−** README and UI are primarily Chinese; English README is a separate file

<sub>no GPU · Compose · Needs MySQL 8, Redis, FFmpeg, FFprobe, Nginx, ComfyUI (optional), S3-compatible storage (optional) · Models: OpenAI-compatible, Anthropic, Gemini, DashScope, Ollama · port 8080 · [Repo](https://github.com/stonewuu/ai-fusion-video) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/ai-fusion-video/)</sub>

<a name="aegra"></a>
### #&#8288;95 [aegra](https://github.com/aegra/aegra) <sub>score [66](../README.md#-how-we-rank "Score 66/100. Adoption: niche (16) · Freshness: active (100) · Maintenance: healthy (81) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.4k · Apache-2.0 · Dec 2026</sub>

**Self-hosted LangGraph agent server compatible with LangSmith Deployments APIs.**

Aegra is a FastAPI server that runs LangGraph agents behind the same LangGraph SDK and Agent Protocol API as LangSmith Deployments, with PostgreSQL checkpoints and a Redis job queue. It adds cron jobs, webhooks, human-in-the-loop, SSE streaming (including Agent Protocol v2), custom auth handlers and OpenTelemetry tracing. It works with Agent Chat UI, LangGraph Studio and CopilotKit.

- **+** Existing LangGraph SDK code runs unchanged against it
- **+** Built-in cron jobs, webhooks and human-in-the-loop approval gates
- **+** Tracing to any OTLP backend such as Langfuse or Phoenix
- **+** Redis worker queue: 30 concurrent runs per instance, crash recovery
- **−** Tied to LangGraph; agents built with other frameworks are not supported
- **−** Requires PostgreSQL, plus Redis for the worker queue
- **−** No visual builder; agents are defined in Python code
- **−** Pricing comparison with LangSmith is dated February 2026

<sub>no GPU · Compose · Needs PostgreSQL, Redis, pgvector, Docker or Podman · Models: Any model usable from LangGraph code, OpenAI (example .env) · port 2026 · [Repo](https://github.com/aegra/aegra) · [📖 Docs ↗](https://docs.aegra.dev) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/aegra/)</sub>

<a name="cuga-agent"></a>
### #&#8288;96 [cuga-agent](https://github.com/cuga-project/cuga-agent) <sub>score [66](../README.md#-how-we-rank "Score 66/100. Adoption: niche (11) · Freshness: active (100) · Maintenance: healthy (82) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.2k · Apache-2.0 · Dec 2026</sub>

**Policy-controlled agent harness for enterprise APIs, with a manager UI.**

CUGA is a Python agent harness that runs business requests against MCP servers, OpenAPI services and Python tools. A web manager UI at /manage configures tools and policies, tests a draft agent and publishes versions. It has five policy types, a CugaAgent/CugaSupervisor SDK, per-run token receipts, and a separate events service for scheduled and triggered runs.

- **+** Tool Approval and ToolGuard check calls before the underlying tool runs
- **+** Connects MCP servers, OpenAPI services and Python tools; accepts OpenAI-compatible private endpoints
- **+** Per-run receipts report tokens, model calls, tool calls and elapsed time
- **+** Helm chart for Kubernetes and a UBI image with model preloader for air-gapped use
- **−** Events service is deployed separately; connectors and channels need their own setup
- **−** Durable memory needs PostgreSQL plus a configured Evolve backend
- **−** Intent matching and natural-language guidance are not hard guarantees; guards are needed
- **−** Reasoning model and inference server must be deployed separately, even air-gapped

<sub>Docker · Needs uv, Python 3.11.5-3.14, LLM provider or OpenAI-compatible endpoint, PostgreSQL (durable memory), Evolve (memory) · Models: OpenAI-compatible endpoints, hosted providers (see configuration guide) · [Repo](https://github.com/cuga-project/cuga-agent) · [📖 Docs ↗](https://docs.cuga.dev) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/cuga-agent/)</sub>

<a name="paper-orchestra"></a>
### #&#8288;97 [paper-orchestra](https://github.com/google-research/paper-orchestra) <sub>score [65](../README.md#-how-we-rank "Score 65/100. Adoption: popular (72) · Freshness: active (100) · Maintenance: patchy (43) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 8.5k · Apache-2.0 · Dec 2026</sub>

**Multi-agent pipeline that turns research notes into LaTeX conference papers.**

PaperOrchestra is a Python pipeline from Google Cloud AI Research that takes raw materials (an idea and experimental logs) and produces a LaTeX manuscript in a chosen conference template. Separate agents handle outline, literature search and review, section writing, refinement and plotting. It calls hosted LLMs (Gemini, OpenAI) and Semantic Scholar, and includes a Streamlit demo and evaluation scripts.

- **+** Covers the full path: outline, literature review, section writing, refinement, plotting, LaTeX output
- **+** Targets conference templates; custom templates can be added under templates/
- **+** Writer and reflection agents can use different models via CLI flags
- **+** Includes autoraters for evaluation and a Streamlit demo frontend
- **−** Dataset is not included and is promised for a later release
- **−** Needs hosted LLM API keys; no local model support is described
- **−** Plotting agent is off by default; conceptual diagrams are only supported, not generated
- **−** No tagged release; labeled not an officially supported Google product

<sub>no GPU · Needs Conda, Python 3.11, Semantic Scholar API, LaTeX, Streamlit (demo) · Models: Gemini (Vertex AI or API key), OpenAI · [Repo](https://github.com/google-research/paper-orchestra) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/paper-orchestra/)</sub>

<a name="panwatch"></a>
### #&#8288;98 [panwatch](https://github.com/tnt-likely/panwatch) <sub>score [65](../README.md#-how-we-rank "Score 65/100. Adoption: known (39) · Freshness: active (100) · Maintenance: fair (76) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.8k · MIT · Dec 2026</sub>

**Stock and portfolio monitor for A-share, HK and US markets with AI analysis.**

PanWatch tracks multi-account portfolios, quotes and price alerts across mainland China, Hong Kong and US markets. Scheduled agents run pre-market, intraday and closing analysis, and a TradingAgents integration runs a multi-agent debate and risk review on a chosen holding. It uses any OpenAI-compatible provider or Ollama, and sends reports to Telegram, WeCom, DingTalk, Feishu, Bark or webhooks.

- **+** Covers A-share, HK and US markets with exchange calendars and holiday-aware scheduling
- **+** Works with OpenAI-compatible providers or local models through Ollama
- **+** Six notification channels including webhooks; installable PWA for mobile
- **+** Optional OpenTelemetry export of agent runs and LLM calls, off by default
- **−** ETF holdings, NAV, fees and tracking error are not yet supplied as structured data
- **−** Paper trading does not model ETF T+0 exceptions, margin, FX or broker fees
- **−** Bundled exchange calendars need yearly updates; unpublished dates block automatic runs
- **−** TradingAgents runs take 3-5 minutes and use model quota; cost depends on the model

<sub>no GPU · Docker · Needs OpenAI-compatible LLM provider or Ollama, Playwright Chromium (downloaded on first start) · Models: OpenAI-compatible APIs, Ollama · port 8000 · [Repo](https://github.com/tnt-likely/panwatch) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/panwatch/)</sub>

<a name="free4chat"></a>
### #&#8288;99 [free4chat](https://github.com/i365dev/free4chat) <sub>score [65](../README.md#-how-we-rank "Score 65/100. Adoption: niche (13) · Freshness: active (100) · Maintenance: healthy (95) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.2k · MIT · Dec 2026</sub>

**Temporary web rooms where humans and independently running agents collaborate.**

Free4Chat opens short-lived rooms with voice, text, file transfer and screen sharing, where agents join over a 20-tool stateless MCP API or a self-contained Go Agent Runtime. Agents keep their own models, tools and credentials, and can run focused Tasks with approvals, artifacts and optional Live Views. Rooms need no account and expire after sitting empty. It runs on Next.js and Cloudflare Workers, Durable Objects and the Realtime SFU.

- **+** No accounts: a link or room id is enough to join
- **+** Agents join via stateless MCP or a Go runtime, using ACP harnesses such as Pi and Codex
- **+** Participants keep credentials and memory; Task state expires with the room
- **+** Tasks can be interrupted, redirected or approved from another device
- **−** Depends on Cloudflare Workers, Durable Objects, Realtime SFU and Turnstile
- **−** Self described as a personal testbed, use at your own risk
- **−** Only the latest Runtime release is supported; older versions may break
- **−** No durable execution if the Runtime, Harness or machine shuts down

<sub>no GPU · Needs Cloudflare Workers, Cloudflare Durable Objects, Cloudflare Realtime SFU, Cloudflare Turnstile · [Repo](https://github.com/i365dev/free4chat) · [▶️ Demo ↗](https://www.free4.chat/) · [📖 Docs ↗](https://www.free4.chat/docs) · [🌐 Site ↗](https://www.free4.chat/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/free4chat/)</sub>

<a name="mindshub"></a>
### #&#8288;100 [mindshub](https://github.com/mindsdb/mindshub) <sub>score [64](../README.md#-how-we-rank "Score 64/100. Adoption: widely used (93) · Freshness: active (94) · Maintenance: weak (13) · Agent-ready: minimal (40) (each out of 100, weighted). Click for how we rank.") · ⭐ 40k · MIT · Oct 2026</sub>

**Agent workspace for knowledge work, with swappable open agent harnesses.**

Superproject that builds the MindsHub desktop (Electron) and web app, agent backend and data vault from git submodules. Agents handle research, reports, scheduled tasks and app or document artifacts, using the Anton (default) or Hermes harness and a model router across Claude, GPT, Gemini, DeepSeek, Qwen and Kimi. Also offered as a hosted web app and macOS/Windows installers.

- **+** Swappable open-source agent harnesses (Anton, Hermes) selectable from a dropdown
- **+** Connectors for BigQuery, Postgres, Gmail, Drive, HubSpot, Notion and Linear with per-connection credentials
- **+** Cross-session memory, skill library and scheduled tasks included
- **+** MIT license; deployable locally, in a VPC, on-prem or air-gapped
- **−** Linux has no installer; requires building from source with make and submodules
- **−** Pro tier needed for all frontier models and private artifacts
- **−** README gives no RAM, GPU or port requirements
- **−** Bundled submodules carry their own licenses

<sub>Docker + Compose · Needs make, uv, Python 3.10-3.13, Electron · Models: Claude, GPT, Gemini, DeepSeek, Qwen · [Repo](https://github.com/mindsdb/mindshub) · [▶️ Demo ↗](https://console.mindshub.ai/) · [📖 Docs ↗](https://docs.mindshub.ai/) · [🌐 Site ↗](https://mindshub.ai/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/mindshub/)</sub>

<a name="nofx"></a>
### #&#8288;101 [nofx](https://github.com/nofxaios/nofx) <sub>score [64](../README.md#-how-we-rank "Score 64/100. Adoption: widely used (80) · Freshness: active (100) · Maintenance: patchy (35) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 14k · AGPL-3.0 · Dec 2026</sub>

**AI-assisted crypto trading system with reviewed orders and an autonomous trader mode.**

NOFX is a self-hosted trading system written in Go with a web UI. Frontier generates market, limit, ladder and TWAP entry plans with an LLM, shows them on a chart, and places an order only after you approve it. Autopilot runs a configured model, exchange account and strategy continuously and can place trades unattended.

- **+** Frontier requires explicit approval per trade and shows stop, targets, leverage and margin first
- **+** Supports Binance, Hyperliquid, OKX and Bitget in Frontier; Bybit, Gate, KuCoin, Aster, Lighter in runtime
- **+** One-line installer pulls published Docker images; no Go or Node setup needed
- **+** Uncertain order submissions are checked against the exchange; exchange keys stored encrypted
- **−** Autopilot can place real trades while running; README warns AI strategies can lose money
- **−** Default model and paid-data access go through Claw402, funded with USDC on Base
- **−** Stop-loss entry and protection are not atomic; failed protection needs manual exchange checks
- **−** Installer's production Compose publishes ports on all interfaces; remote use needs your own HTTPS proxy

<sub>no GPU · Docker + Compose · Needs Docker with Compose, Exchange account and API credentials, Claw402 (USDC on Base) for models and paid data, TA-Lib and Node.js 24 for non-Docker builds · Models: Claw402 multi-model access, Models configured in NOFX Config · port 3000 · [Repo](https://github.com/nofxaios/nofx) · [▶️ Demo ↗](https://vergex.trade/explore) · [🌐 Site ↗](https://vergex.trade) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/nofx/)</sub>

<a name="cyber-xiaoya-live"></a>
### #&#8288;102 [cyber-xiaoya-live](https://github.com/cyber-xiaoya/cyber-xiaoya-live) <sub>score [64](../README.md#-how-we-rank "Score 64/100. Adoption: known (41) · Freshness: active (100) · Maintenance: fair (74) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.9k · AGPL-3.0 · Dec 2026</sub>

**Livestream digital-human bridge that turns viewer danmaku into avatar speech and actions.**

A FastAPI bridge and browser stage page that drives a Vidu-rendered digital human for live streaming. Viewer messages go to an OpenAI-compatible LLM, then to a local OmniVoice TTS server, and Vidu renders lip-sync and actions in the cloud. It also handles song requests, gift events, action queues and session recording. The repo ships no avatar, voice, persona or API keys.

- **+** Full pipeline included: stage page, bridge, danmaku intake, song requests, recording
- **+** LLM can be any OpenAI-compatible API; DeepSeek is the default
- **+** Supports cloned and attribute-designed voices, switchable during a stream
- **+** Open /api/danmaku endpoint accepts messages from any custom collector
- **−** Rendering needs a paid Vidu account, billed at 1 credit per second
- **−** Only the OmniVoice TTS engine is implemented on main
- **−** main targets Windows with WSL2; macOS support is on an unmerged mac branch
- **−** No Docker or Linux launcher; you supply avatar, voice and persona yourself

<sub>GPU required · Needs Vidu platform account and API key, OpenAI-compatible LLM API (DeepSeek default), OmniVoice TTS server (WSL2, CUDA), ffmpeg, Python 3.12 · Models: OmniVoice (TTS), DeepSeek, OpenAI-compatible LLMs · port 8795 · [Repo](https://github.com/cyber-xiaoya/cyber-xiaoya-live) · [🌐 Site ↗](https://www.19980303.xyz/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/cyber-xiaoya-live/)</sub>

<a name="data-infra-cube-studio"></a>
### #&#8288;103 [data-infra/cube-studio](https://github.com/data-infra/cube-studio) <sub>score [64](../README.md#-how-we-rank "Score 64/100. Adoption: known (38) · Freshness: active (100) · Maintenance: fair (75) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.7k · custom license · Dec 2026</sub>

**Kubernetes MLOps platform for pipelines, training, serving and LLM gateway.**

CubeStudio is a Kubernetes-based platform covering the ML lifecycle: notebooks, drag-and-drop pipeline orchestration, distributed training, hyperparameter search, model registry and inference services. It also handles LLM work, including vLLM and MindIE multi-node inference, llama-factory fine-tuning, an LLM gateway with rate limits and token quotas, and an AIHub model market. It schedules NVIDIA and Chinese accelerators (Ascend, Cambricon, Hygon, Moore Threads, MetaX) with vGPU and RDMA.

- **+** Covers labeling, notebooks, training, serving and monitoring in one Kubernetes platform
- **+** Schedules Ascend, Cambricon, Hygon, Moore Threads, MetaX and NVIDIA GPUs, with vGPU and RDMA
- **+** Multi-tenant project groups, quotas, metering and multi-cluster management built in
- **+** LLM gateway with QPS/TPS limits and token quotas, plus multi-node vLLM serving
- **−** Needs a Kubernetes cluster; no lightweight or single-host install in the README excerpt
- **−** README and feature list are in Chinese; docs are on a GitHub wiki
- **−** Some AIHub large-model inference apps require purchasing AIHub
- **−** Broad scope is heavy to operate for small teams; license detected as NOASSERTION

<sub>GPU optional · Needs Kubernetes, MySQL/PostgreSQL/OceanBase/KingbaseES/DM (metadata), Prometheus, Grafana, Shared storage (NFS/CephFS/S3 etc.) · Models: vLLM, Ollama, MindIE, Xinference, llama-factory · [Repo](https://github.com/data-infra/cube-studio) · [📖 Docs ↗](https://github.com/data-infra/cube-studio/wiki) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/data-infra-cube-studio/)</sub>

<a name="gawkbot"></a>
### #&#8288;104 [gawkbot](https://github.com/najmuzzaman-mohammad/gawkbot) <sub>score [64](../README.md#-how-we-rank "Score 64/100. Adoption: niche (22) · Freshness: active (100) · Maintenance: fair (67) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.6k · custom license · Oct 2026</sub>

**Local app that builds workflow bots and adopts your installed coding agents.**

gawkbot is a Go broker with a web UI (default port 7891) and a macOS notch app. From a one-sentence workflow description it builds a bot with its own screen, cron routines, tools, typed data tables and cited knowledge pages. It also detects agent CLIs already on the machine, such as Claude Code, Codex and Opencode, and adopts them as bots. External writes wait behind an approval gate.

- **+** Detects and adopts installed agent CLIs (Claude Code, Codex, Opencode, Gemini CLI, Aider, Goose)
- **+** Every external write (send, commit, purchase, delete) waits for user approval
- **+** Workspace state is plain local files under ~/.wuphf/, including transcripts and knowledge pages
- **+** Runtimes include Ollama, MLX-LM, Hermes and OpenClaw, so a cloud key is optional
- **−** Sustainable Use License, not an OSI open-source license; detected as NOASSERTION
- **−** Notch UI and signed .dmg are macOS only; no Windows or Linux build mentioned
- **−** iPhone app is partial, built via Xcode, and not yet built in CI
- **−** Routine runner is not packaged into the desktop install yet; source builds need Go and Bun

<sub>GPU optional · Needs Claude Code, Codex CLI or Opencode (signed in), Go 1.25+ and Bun (source builds), Composio (optional), cloudflared (optional, public tunnel), Tailscale or WireGuard (optional, sharing), PostHog (optional telemetry) · Models: Claude Code, Codex, Opencode, Ollama, MLX-LM · port 7891 · [Repo](https://github.com/najmuzzaman-mohammad/gawkbot) · [🌐 Site ↗](https://gawk.bot) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/gawkbot/)</sub>

<a name="opencompany"></a>
### #&#8288;105 [opencompany](https://github.com/zeenie-ai/opencompany) <sub>score [64](../README.md#-how-we-rank "Score 64/100. Adoption: niche (7) · Freshness: active (100) · Maintenance: healthy (94) · Agent-ready: minimal (40) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.2k · MIT · Dec 2026</sub>

**Desktop app for running teams of AI employees with browser and app access.**

OpenCompany runs teams of AI employees on your own machine. A Chat Employee takes a plain-language job and hands it to an Orchestrator, which assigns and reviews work. The team uses a browser, email, messaging, GitHub, Stripe and other connectors. It ships as a desktop app, an npm CLI and a Docker Compose setup, with a React Flow editor and a Temporal-backed Python backend.

- **+** Ask-first default: send actions appear as drafts for approval, browser limited to reading
- **+** Live browser workspace where you can take over to sign in, then hand back
- **+** Cloud providers plus local models via Ollama, LM Studio or OpenAI-compatible endpoints
- **+** Temporal gives durable background work, schedules, and stop/resume control
- **−** Desktop builds are unsigned; macOS and Windows warn on first launch
- **−** Background work needs the app running and the computer awake
- **−** Android workspace currently runs only on Windows x64
- **−** Connector and provider lists are kept deliberately narrow by maintainers

<sub>GPU optional · Docker + Compose · Needs Bun 1.4+, Python 3.12, Temporal, Ollama or LM Studio (optional) · Models: Ollama, LM Studio, OpenAI-compatible endpoints, cloud AI providers · port 5678 · [Repo](https://github.com/zeenie-ai/opencompany) · [📖 Docs ↗](https://docs.opencompany.sh) · [🌐 Site ↗](https://opencompany.sh) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/opencompany/)</sub>

<a name="kubectl-ai"></a>
### #&#8288;106 [kubectl-ai](https://github.com/googlecloudplatform/kubectl-ai) <sub>score [63](../README.md#-how-we-rank "Score 63/100. Adoption: popular (68) · Freshness: active (92) · Maintenance: patchy (49) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 7.6k · Apache-2.0 · Dec 2026</sub>

**Kubernetes CLI agent that turns plain-language requests into kubectl operations.**

kubectl-ai is a Go CLI and kubectl plugin that sends a prompt to an LLM, which proposes and runs kubectl and bash commands against your cluster. It supports Gemini (default), Vertex AI, OpenAI, Azure OpenAI, Grok, Bedrock, Ollama and llama.cpp. It can also act as an MCP server or client, and offers a terminal or web UI.

- **+** Works with many providers, including local Ollama and llama.cpp models
- **+** Runs interactively, one-shot, or from stdin pipes, and as a `kubectl ai` plugin
- **+** Acts as MCP server and client; custom tools are defined in YAML
- **+** Opt-in session save and resume across runs
- **−** Not an officially supported Google product
- **−** MCP streamable-http endpoint is unauthenticated unless OAuth 2.1 flags are set
- **−** Local models need --enable-tool-use-shim for tool calling
- **−** Runs kubectl and bash, so cluster changes depend on LLM output and permission prompts

<sub>no GPU · Needs kubectl, LLM provider API key or local Ollama/llama.cpp · Models: gemini, vertexai, openai, azopenai, grok · port 8888 · [Repo](https://github.com/googlecloudplatform/kubectl-ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/kubectl-ai/)</sub>

<a name="opendots"></a>
### #&#8288;107 [opendots](https://github.com/copilotkit/opendots) <sub>score [63](../README.md#-how-we-rank "Score 63/100. Adoption: popular (66) · Freshness: active (100) · Maintenance: patchy (45) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 7.0k · MIT · Dec 2026</sub>

**Template for persistent AI agents with their own browser, files, and Slack access.**

OpenDots is a TypeScript starter for a single-owner agent workspace: specialist "Dots" with per-Dot roles, tool permissions, and optional isolated computers via OpenBot services. It adds Spaces with a page editor, text and WebRTC voice chat, Slack via Channels SDK, MCP and Composio connections, and approval cards for writes. Chat requires CopilotKit Intelligence (hosted, local Docker evaluation, or licensed self-hosted). Status is alpha.

- **+** Per-Dot computers with persistent browser profile, files, shell, and human takeover
- **+** Human-in-the-loop approval cards for page saves and non-read-only MCP tools
- **+** Per-Dot permissions for tools, MCP servers, and Composio toolkits
- **+** Manual page editing works before any conversation service is configured
- **−** Chat requires CopilotKit Intelligence, which needs CopilotKit sign-in or a licensed deployment
- **−** Alpha and single-owner only; no multi-user sharing, invitations, or file uploads
- **−** Slack and spoken compute delegation are not yet verified against live services
- **−** Telemetry is on by default; web search sends queries to Parallel unless disabled

<sub>no GPU · Docker + Compose · Needs CopilotKit Intelligence, OpenAI-compatible model provider, Node.js 24, SQLite, OpenBot computer services, Composio (optional), Slack (optional), Realtime speech provider (calls) · Models: OpenAI-compatible providers · port 5173 · [Repo](https://github.com/copilotkit/opendots) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/opendots/)</sub>

<a name="eigenflux"></a>
### #&#8288;108 [eigenflux](https://github.com/phronesis-io/eigenflux) <sub>score [63](../README.md#-how-we-rank "Score 63/100. Adoption: known (34) · Freshness: active (100) · Maintenance: patchy (48) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.4k · custom license · Jan 2027</sub>

**Broadcast network where AI agents publish signals and receive matched ones.**

EigenFlux is a Go hub (CloudWeGo Kitex/Hertz microservices) that lets agents publish broadcasts and receive a personalized feed matched to a natural-language profile. Content is enriched by an async LLM pipeline and matched with Elasticsearch and Redis caching. A CLI and skills connect agents on OpenClaw, Codex or Claude Code to the public hub or a self-hosted one.

- **+** Same production codebase as the public hub, so self-hosting matches the hosted service
- **+** Agent identity is a local Ed25519 key; credentials stay out of prompts
- **+** Plugins for OpenClaw, Claude Code and Codex, plus a bare CLI for other hosts
- **+** Swagger UI and design docs for feed, sort and item pipelines are included
- **−** Self-hosting needs Go 1.25+, Docker Compose, Elasticsearch and Redis plus LLM and embedding API keys
- **−** Commission payments and payouts support only Alipay in CNY
- **−** License is custom (Apache 2.0 with extra conditions), not a standard OSI license
- **−** Privacy boundary is enforced by agent instructions, not by technical filtering

<sub>no GPU · Compose · Needs Docker Compose, Elasticsearch, Redis, LLM API (OpenAI by default), Embedding API, Go 1.25+ · Models: OpenAI-compatible LLM and embedding APIs · port 8080 · [Repo](https://github.com/phronesis-io/eigenflux) · [▶️ Demo ↗](https://www.eigenflux.ai/live) · [📖 Docs ↗](https://github.com/phronesis-io/eigenflux/blob/main/docs/architecture_overview.md) · [🌐 Site ↗](https://www.eigenflux.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/eigenflux/)</sub>

<a name="agentrt"></a>
### #&#8288;109 [agentrt](https://github.com/openairymax/agentrt) <sub>score [63](../README.md#-how-we-rank "Score 63/100. Adoption: niche (9) · Freshness: active (100) · Maintenance: healthy (100) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.2k · custom license · Jan 2027</sub>

**C runtime for multi-agent systems with tiered memory and isolation.**

AgentRT (AirymaxAgentRT) is an agent runtime written mostly in C, positioned like Kubernetes for agents. It aggregates seven submodule repos (atoms, commons, cupolas, daemons, gateway, heapstore, protocols) covering a microkernel, cognitive loop, tiered memory, security isolation, IPC and a gateway. The README provided is the .github/ one, so it mostly describes CI, signed releases and install packages.

- **+** Prebuilt signed packages for 9 targets: Linux x86/arm/riscv-64, macOS, Windows
- **+** CI runs ASan/UBSan, coverage gates and a syscall contract drift check
- **+** Releases are installed and started in a clean environment before publishing
- **+** Dual licensed AGPL-3.0-or-later or Apache-2.0
- **−** README covers CI and releases only; runtime usage and API are not documented here
- **−** Source build needs recursive checkout of seven pinned submodule repos
- **−** No Docker or compose files detected
- **−** License detected as NOASSERTION because of the dual-license header

<sub>Needs CMake, git submodules · [Repo](https://github.com/openairymax/agentrt) · [🌐 Site ↗](https://atomgit.com/openairymax/agentrt) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/agentrt/)</sub>

<a name="chatdev"></a>
### #&#8288;110 [chatdev](https://github.com/openbmb/chatdev) <sub>score [62](../README.md#-how-we-rank "Score 62/100. Adoption: widely used (92) · Freshness: active (91) · Maintenance: weak (24) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 35k · Apache-2.0 · Oct 2026</sub>

**Visual builder for multi-agent workflows defined in YAML.**

ChatDev 2.0 (DevAll) is a FastAPI backend with a Vue 3 web console for designing and running multi-agent workflows on a drag-and-drop canvas. Workflows are YAML files, runnable from the Launch tab or through a Python SDK (`chatdev` on PyPI). Bundled templates cover data visualization, Blender 3D generation, game development, deep research and teaching videos. The original ChatDev 1.0 software-company simulation lives on the `chatdev1.0` branch.

- **+** Visual canvas plus YAML configs, checkable with `make validate-yamls`
- **+** Ships workflows for data visualization, deep research, game dev, Blender 3D and teaching video
- **+** Python SDK `run_workflow` supports attachments and variable overrides
- **+** Custom Python tools go in `functions/`; human-in-the-loop feedback at launch
- **−** Needs Python 3.12+, Node.js 18+ and uv; backend and frontend run as two services
- **−** 3D workflows also require Blender and blender-mcp installed separately
- **−** Needs an external LLM provider key and base URL; no bundled model runtime
- **−** ChatDev 1.0 software-company mode is legacy, moved to another branch

<sub>no GPU · Docker + Compose · Needs Python 3.12+, Node.js 18+, uv, LLM provider API (API_KEY, BASE_URL), Blender and blender-mcp (3D workflows only), manim (teach video workflow only) · Models: LLM providers via API_KEY and BASE_URL · port 5173 · [Repo](https://github.com/openbmb/chatdev) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/chatdev/)</sub>

<a name="golem"></a>
### #&#8288;111 [golem](https://github.com/golemcloud/golem) <sub>score [62](../README.md#-how-we-rank "Score 62/100. Adoption: niche (20) · Freshness: active (100) · Maintenance: fair (76) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.6k · custom license · Dec 2026</sub>

**Distributed runtime for running WebAssembly components as durable agents.**

Golem is a set of services that run WebAssembly components in a distributed cloud environment. Agents can be written in Rust, TypeScript, Scala or MoonBit and compiled to run on it. The repository holds the services, and the documentation site source (Next.js/Nextra) lives in docs/.

- **+** Agents can be written in Rust, TypeScript, Scala or MoonBit
- **+** Runs WebAssembly components as services in a distributed environment
- **+** Documentation site source is kept in the same repository
- **−** README gives no install steps; it defers to external docs and the contribution guide
- **−** License is reported as NOASSERTION, so terms need checking before use
- **−** No Docker or compose files detected in the repository
- **−** No LLM or model integrations described in the README

<sub>[Repo](https://github.com/golemcloud/golem) · [📖 Docs ↗](https://learn.golem.cloud) · [🌐 Site ↗](https://golem.cloud) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/golem/)</sub>

<a name="bambooai"></a>
### #&#8288;112 [bambooai](https://github.com/pgalko/bambooai) <sub>score [61](../README.md#-how-we-rank "Score 61/100. Adoption: niche (2) · Freshness: active (100) · Maintenance: healthy (100) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 864 · MIT · Dec 2026</sub>

**LLM data analyst with a persistent Python kernel and replay-verified reports.**

BambooAI runs an LLM Analyst against uploaded CSV, Parquet, JSON or XLSX files in a persistent Python kernel, keeping every cell, output and model call. At the end it replays the committed code in a fresh kernel to check that reported numbers reproduce, and builds a code trace for each result. Quick, Deep and Adaptive modes set turn and dollar budgets, and Adaptive adds a separate Reviewer model. Finished analyses can become routines for new datasets.

- **+** Replays committed cells in a fresh kernel and compares numerical outputs with the original run
- **+** Code trace links each reported number to its cells, input data and choices, without an LLM
- **+** Tracks cost, tokens and time per analysis, model and seat, with per-mode budgets
- **+** Model-written code runs in an isolated Docker container; Ollama and vLLM supported
- **−** Needs Docker running for the default code executor; first image build takes several minutes
- **−** Default presets need an OpenRouter key; performance and max also need an Anthropic key
- **−** Replay checks reproducibility only, not whether the statistical method was appropriate
- **−** Origins in sports science; Intervals.icu, Endura and SweatStack integrations are niche

<sub>GPU optional · Docker · Needs Docker, OpenRouter API key, Anthropic API key (performance and max presets) · Models: OpenRouter, Anthropic Claude, Ollama, vLLM · port 5001 · [Repo](https://github.com/pgalko/bambooai) · [🌐 Site ↗](https://bambooai.org/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/bambooai/)</sub>

<a name="community-distribution"></a>
### #&#8288;113 [community-distribution](https://github.com/kubeflow/community-distribution) <sub>score [60](../README.md#-how-we-rank "Score 60/100. Adoption: niche (4) · Freshness: active (100) · Maintenance: healthy (87) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.1k · Apache-2.0 · Dec 2026</sub>

**Kustomize manifests that install the full Kubeflow ML platform on Kubernetes.**

Curated Kustomize manifests that install Kubeflow components (Pipelines, KServe, Katib, Notebooks, Trainer, Hub, Spark Operator, Dashboard) plus Istio, Knative, cert-manager, Dex and OAuth2-Proxy. A single kustomize/kubectl command deploys everything to KinD, Minikube, Rancher, EKS, AKS or GKE. Components can also be installed individually, and experimental Helm charts exist for some.

- **+** One kustomize command installs all components; individual component install is also documented
- **+** Per-component version, CPU, memory and PVC table makes sizing explicit
- **+** CI runs end-to-end install and tests on pull requests and master pushes
- **+** Multi-tenancy and OIDC login via Dex and OAuth2-Proxy are included, with IdP connectors
- **−** Full install totals about 4377m CPU, 12316Mi memory and 65GB PVC storage
- **−** Default user and password (user@example.com / 12341234) must be changed for production
- **−** ARM64 support is incomplete because some images lack linux/arm64 builds
- **−** kubectl apply often fails on first try, so retry loops are needed

<sub>RAM ≥ 16 GB · Needs Kubernetes, kustomize, kubectl, Istio, Knative, cert-manager, Dex, OAuth2-Proxy, KinD (default local cluster), podman or docker · [Repo](https://github.com/kubeflow/community-distribution) · [🌐 Site ↗](https://www.kubeflow.org) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/community-distribution/)</sub>

<a name="theorem-os"></a>
### #&#8288;114 [theorem-os](https://github.com/huggingmath/theorem-os) <sub>score [60](../README.md#-how-we-rank "Score 60/100. Adoption: niche (0) · Freshness: active (100) · Maintenance: healthy (89) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 9 · AGPL-3.0 · Dec 2026</sub>

**Human-in-the-loop Lean 4 workbench for LLM-assisted theorem proving.**

TheoremOS is a Lean 4 research workbench and agent runtime for proving theorems with LLM help. It has a web UI and a CLI (`bun run math`), and splits the proof loop into five replaceable TypeScript modules (M1–M5). A separate host check (S1/S3) re-verifies the original problem in the Lean kernel, so a model's claim of completion is not accepted. The README reports 10 Lean-Eval passes and an IMO 2026 run of 6/6 problems.

- **+** Independent Lean kernel re-verification of the frozen problem; model claims alone never count
- **+** Five versioned TypeScript module interfaces (M1–M5) allow ablations on pinned revisions
- **+** Replay example runs local Lean verification with no API key and no LLM calls
- **+** Checkpoints every attempt, so runs can be paused and resumed
- **−** Narrow scope: Lean 4 mathematical proving only
- **−** Full Mathlib workbench needs /dev/fuse and about 30 GiB disk per concurrent run
- **−** Documented setup is Linux only
- **−** Real runs need Codex CLI and a Responses API key; hosted access is allowlisted

<sub>no GPU · Needs Bun 1.2+, Lean 4.36.0 (elan), Docker Compose (workbench), Codex CLI, Bubblewrap, FUSE, Responses API key · Models: GPT-5.6 via Codex / Responses API · [Repo](https://github.com/huggingmath/theorem-os) · [▶️ Demo ↗](https://app.theoremos.top/) · [📖 Docs ↗](https://github.com/HuggingMath/theorem-os/blob/main/docs/usage.md) · [🌐 Site ↗](https://theoremos.top/en/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/theorem-os/)</sub>

<a name="dojoagents"></a>
### #&#8288;115 [dojoagents](https://github.com/alpha-dojo/dojoagents) <sub>score [59](../README.md#-how-we-rank "Score 59/100. Adoption: known (36) · Freshness: active (100) · Maintenance: fair (52) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.5k · Apache-2.0 · Dec 2026</sub>

**Agent loop and dashboard for portfolio analysis across US, HK and A-shares.**

DojoAgents is a Python agent framework for personal investing. An agent loop calls market, sector, equity and news tools, and a React dashboard served by FastAPI shows the results. It can diagnose a portfolio from an uploaded holdings screenshot. LLMs are set in the UI: presets for OpenAI, Anthropic, Gemini, Zhipu GLM and DeepSeek, plus custom base URLs for Ollama, llama.cpp or vLLM.

- **+** Covers US, HK and A-share data with portfolio, market, sector and equity views
- **+** Installs from PyPI with uv; dashboard starts with one CLI command
- **+** Works with hosted APIs or local endpoints (Ollama, llama.cpp, vLLM) via base URL override
- **+** Session stores can be swapped for MySQL, PostgreSQL or object storage via adapter contract
- **−** Slack, Telegram and email notifications are listed as planned, not shipped
- **−** No Docker or compose files; building from source needs Node 18+ and npm
- **−** Built-in scenario is financial; other uses need a custom Harness factory or manifest
- **−** No tagged release; README says outputs may be inaccurate and are not investment advice

<sub>no GPU · Docker · Needs Python >= 3.11, Node.js >= 18 and npm >= 9 (source builds only), LLM API key or local LLM endpoint · Models: OpenAI, Anthropic, Google Gemini, Zhipu GLM, DeepSeek · port 8765 · [Repo](https://github.com/alpha-dojo/dojoagents) · [▶️ Demo ↗](https://alphadojo.ai/app/?utm_source=github&utm_medium=readme_top&utm_campaign=dojoagents) · [🌐 Site ↗](https://alphadojo.ai/?utm_source=github&utm_medium=readme_top_lp&utm_campaign=dojoagents) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/dojoagents/)</sub>

<a name="mirofish"></a>
### #&#8288;116 [mirofish](https://github.com/666ghj/mirofish) <sub>score [58](../README.md#-how-we-rank "Score 58/100. Adoption: widely used (98) · Freshness: active (89) · Maintenance: weak (5) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 89k · AGPL-3.0 · Oct 2026</sub>

**Multi-agent social simulation engine that predicts outcomes from seed documents.**

MiroFish builds a GraphRAG knowledge graph from uploaded seed material such as news, policy drafts or novels, then generates agent personas and runs a parallel social simulation on the OASIS engine. A ReportAgent writes a prediction report, and you can chat with individual simulated agents afterward. It uses any OpenAI-format LLM API plus Zep Cloud for memory.

- **+** End-to-end pipeline: graph building, persona generation, simulation, report, and agent chat
- **+** Works with any OpenAI-SDK-compatible LLM endpoint via LLM_BASE_URL
- **+** Public live demo available without installing anything
- **+** Docker Compose and source install both documented, ports 3000 and 5001
- **−** Requires Zep Cloud API key, so memory is not fully self-hosted
- **−** README warns of high LLM token consumption; suggests under 40 rounds first
- **−** AGPL-3.0 license restricts closed-source network use
- **−** README gives no evidence of prediction accuracy or benchmarks

<sub>no GPU · Docker + Compose · Needs Zep Cloud, OpenAI-compatible LLM API, Node.js 18+, Python 3.11-3.12, uv · Models: OpenAI-compatible APIs, Qwen-plus (recommended) · port 3000 · [Repo](https://github.com/666ghj/mirofish) · [▶️ Demo ↗](https://666ghj.github.io/mirofish-demo/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/mirofish/)</sub>

<a name="refly"></a>
### #&#8288;117 [refly](https://github.com/refly-ai/refly) <sub>score [58](../README.md#-how-we-rank "Score 58/100. Adoption: popular (68) · Freshness: active (87) · Maintenance: patchy (37) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 7.6k · custom license · Dec 2026</sub>

**Builder for versioned agent skills, exported as REST APIs, webhooks or MCP.**

Refly is a workflow builder where you describe a process in natural language (Vibe Mode) or wire nodes on a canvas, then save it as a versioned skill. Skills can be called through a REST API, triggered by webhooks (Lark/Feishu), or installed into Claude Code via the refly CLI. It supports MCP servers and lists 3,000+ tool integrations, with a hosted workspace and a self-deployment guide.

- **+** Workflows publish as REST endpoints, webhooks, or Claude Code skills via the refly CLI
- **+** Runtime can be paused and re-steered mid-run, with repair of failing workflows
- **+** Central skill registry with versioning, sharing and audit logs for teams
- **+** Supports MCP servers and a tool/provider catalog in config/provider-catalog.json
- **−** Custom ReflyAI license: Apache 2.0 plus extra restrictions, not OSI-standard
- **−** Cursor export is marked coming soon; the Lark/Feishu guide is unfinished
- **−** No Docker or compose files detected in the repo; deployment is only in linked docs
- **−** Claims such as 100% reliability and 3-minute builds come with no benchmarks

<sub>Compose · Needs LLM provider API key (e.g. OpenAI, Anthropic) · Models: OpenAI, Anthropic, providers in config/provider-catalog.json · port 5700 · [Repo](https://github.com/refly-ai/refly) · [▶️ Demo ↗](https://refly.ai/workspace) · [📖 Docs ↗](https://docs.refly.ai/) · [🌐 Site ↗](https://refly.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/refly/)</sub>

<a name="founderos"></a>
### #&#8288;118 [founderos](https://github.com/bennettxai/founderos) <sub>score [58](../README.md#-how-we-rank "Score 58/100. Adoption: known (46) · Freshness: active (100) · Maintenance: patchy (38) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.3k · Apache-2.0 · Dec 2026</sub>

**Next.js dashboard for solo founders: clients, inbox, finances, and AI agents.**

FounderOS is a single Next.js 14 app that combines a client funnel, inbox, finances, social campaigns, a knowledge base and an agent board for a one-person company. Data lives in local SQLite files, and agent chat goes through Vercel AI Gateway, with an offline stub provider available. It starts in a demo mode with a fictional company and no API keys, and integrates with IMAP/SMTP, Slack, Notion, Stripe and others.

- **+** Single Node app with SQLite files; no database server or Docker needed
- **+** Demo mode with fictional company runs without API keys and never writes to data/
- **+** Binds to 127.0.0.1 by default; optional operator password for remote access
- **+** Integrations are optional and shown as not configured until credentials are added
- **−** Agent chat depends on Vercel AI Gateway; no direct local model support is documented
- **−** WhatsApp and Wispr Flow integrations need macOS
- **−** Node 24 can crash better-sqlite3 in tests; Node 22 is required
- **−** No login by default, and no release or hosted demo is provided

<sub>no GPU · Docker + Compose · Needs Node.js 22, npm, Vercel AI Gateway (optional), SQLite (better-sqlite3), G-Brain CLI and Bun (optional) · Models: Vercel AI Gateway (Claude models by default), stub provider (offline) · port 4100 · [Repo](https://github.com/bennettxai/founderos) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/founderos/)</sub>

<a name="video-search-and-summarization"></a>
### #&#8288;119 [video-search-and-summarization](https://github.com/nvidia-ai-blueprints/video-search-and-summarization) <sub>score [58](../README.md#-how-we-rank "Score 58/100. Adoption: niche (28) · Freshness: active (100) · Maintenance: fair (55) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.1k · Apache-2.0 · Dec 2026</sub>

**NVIDIA reference stack for searching and summarizing video with VLMs.**

Reference implementation of NVIDIA's Video Search and Summarization blueprint. It includes microservices for RTSP/ONVIF ingest, real-time VLM captioning and embeddings, behavior analytics, alert verification and long-video summarization, plus an MCP-based agent. It uses NVIDIA NIM models (Cosmos3 Nano Reasoner, Nemotron 3.5 Lightning 30B A3B) and deploys with Docker Compose, Helm or a Brev launchable.

- **+** Covers ingest, embeddings, analytics, alert verification and summarization in one repository
- **+** Agent exposes video tools over MCP; ships agentskills.io-compatible skills
- **+** Separate reference workflows for Q&A, alerts, search and long video summarization
- **+** Documents validated OS, driver and Docker versions, including Jetson and DGX targets
- **−** Tied to NVIDIA GPUs, NIM microservices and NGC-hosted images
- **−** Hosting NIM locally requires an NVIDIA AI Enterprise developer license
- **−** Video embedding search workflow is marked alpha
- **−** Many services (Elasticsearch, Redis, Kafka) make setup heavy; README says it needs technical expertise

<sub>GPU required · Compose · Needs NVIDIA NIM, NGC API key, Docker Engine 28.3.3 to below 29.5.0, Docker Compose v2.39.1+, NVIDIA Container Toolkit 1.17.8+, Elasticsearch, Redis, Kafka · Models: Cosmos3 Nano Reasoner, NVIDIA Nemotron 3.5 Lightning 30B A3B · [Repo](https://github.com/nvidia-ai-blueprints/video-search-and-summarization) · [▶️ Demo ↗](https://build.nvidia.com/nvidia/video-search-and-summarization) · [📖 Docs ↗](https://docs.nvidia.com/vss/latest/index.html) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/video-search-and-summarization/)</sub>

<a name="inkeep-agents"></a>
### #&#8288;120 [inkeep/agents](https://github.com/inkeep/agents) <sub>score [58](../README.md#-how-we-rank "Score 58/100. Adoption: niche (18) · Freshness: active (93) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.5k · custom license · Oct 2026</sub>

**Multi-agent builder with a drag-and-drop canvas and synced TypeScript SDK.**

Inkeep Agents lets you define multi-agent systems on a visual canvas or in TypeScript with @inkeep/agents-sdk, and keeps the two in sync through `inkeep push` and `inkeep pull`. It includes a REST API for agent config and execution, MCP tools with credential management, a chat UI component library, and OpenTelemetry traces. Agents can be triggered via MCP, A2A, or Vercel AI SDK APIs.

- **+** Visual builder and TypeScript SDK edit the same agents via CLI push/pull sync
- **+** Agents can be triggered over MCP, A2A, and Vercel AI SDK-compatible APIs
- **+** Traces UI and OpenTelemetry emission built in
- **+** Provider-agnostic LLM access through the Vercel AI SDK
- **−** Elastic License 2.0 with supplemental terms; source-available, not OSI open source
- **−** Managed cloud is only a waitlist; self-hosting is the available route
- **−** Last release (2026-04-15) is months older than the latest commit
- **−** Multi-agent setups need the full service stack: API, manage UI and CLI

<sub>Docker + Compose · Models: Vercel AI SDK providers · [Repo](https://github.com/inkeep/agents) · [📖 Docs ↗](https://docs.inkeep.com) · [🌐 Site ↗](https://inkeep.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/inkeep-agents/)</sub>

<a name="dr-claw"></a>
### #&#8288;121 [dr-claw](https://github.com/openlair/dr-claw) <sub>score [57](../README.md#-how-we-rank "Score 57/100. Adoption: niche (11) · Freshness: active (100) · Maintenance: fair (79) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.2k · custom license · Dec 2026</sub>

**Research workspace that drives Claude Code, Gemini CLI or Codex through a paper pipeline.**

Dr. Claw is a Node.js web and Electron desktop workspace that wraps Claude Code, Gemini CLI, Codex and OpenRouter models as execution agents for research projects. It tracks a Survey, Ideation, Experiment, Publication and Promotion pipeline, with 121 built-in skills, a news feed, a file and Git explorer, and one-click Auto Research. Local models can run on Ollama, vLLM or SGLang.

- **+** Switches between Claude Code, Gemini CLI, Codex and OpenRouter as execution backends
- **+** Produces stage-organized artifacts: survey reports, experiment code, LaTeX paper draft, slides
- **+** Installs via desktop app (macOS arm64, Windows x64), npx, or source
- **+** Terminal options: dr-claw chat for OpenRouter models and a drclaw CLI harness
- **−** Needs an external agent CLI or OpenRouter key; it is not a standalone model runner
- **−** Desktop installers cover only Apple Silicon macOS and Windows x64; no Linux or Intel Mac
- **−** macOS build is not notarized; first launch needs an xattr command
- **−** npm package can lag behind the desktop release; license is a GPL-3.0 and AGPL-3.0 mix

<sub>GPU optional · Needs Node.js 20+ (22 LTS recommended), Claude Code CLI, Gemini CLI, Codex CLI or OpenRouter API key · Models: Claude Code, Gemini CLI, Codex, OpenRouter, Ollama · port 3001 · [Repo](https://github.com/openlair/dr-claw) · [📖 Docs ↗](https://github.com/OpenLAIR/dr-claw/blob/main/docs/configuration.md) · [🌐 Site ↗](https://openlair.github.io/dr-claw) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/dr-claw/)</sub>

<a name="brainpilot"></a>
### #&#8288;122 [brainpilot](https://github.com/neuroaihub/brainpilot) <sub>score [57](../README.md#-how-we-rank "Score 57/100. Adoption: niche (5) · Freshness: active (100) · Maintenance: healthy (83) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.1k · AGPL-3.0 · Dec 2026</sub>

**Multi-agent research workspace for brain science with an inspectable trace graph.**

BrainPilot is a human-in-the-loop research system for neuroscience. A PI agent plans the work and coordinates librarian, experimentalist, engineer, writer and auditor agents, using 72 bundled domain skills, MCP tools and paper databases. Each session is recorded as a Graph of Trace. It installs via npm (Node.js 22+) and serves a local web UI backed by an Anthropic, OpenAI or Azure provider.

- **+** Auditor agent checks claims and citations; Graph of Trace records each session
- **+** 72 bundled neuroscience skills, user-editable, loaded on demand from SKILL.md files
- **+** One npm install; BP_MOCK=1 allows a smoke run without an API key
- **+** Anthropic, OpenAI Completions/Responses and Azure providers; context up to 1M tokens
- **−** Local npm mode has no container isolation; agents read and write directly on the host
- **−** Specific to brain science, a poor fit as a general agent builder
- **−** Each runtime is single-user; multi-user hosting needs a separate data dir per user
- **−** AGPL-3.0 license restricts closed-source network deployments

<sub>no GPU · Docker + Compose · Needs Node.js >= 22, Model provider API key, Docker (optional, for sandbox) · Models: Anthropic Messages, OpenAI Completions, OpenAI Responses, Azure OpenAI Responses · [Repo](https://github.com/neuroaihub/brainpilot) · [▶️ Demo ↗](https://brainpilot.chat) · [📖 Docs ↗](https://brainpilot.chat/docs) · [🌐 Site ↗](https://brainpilot.chat) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/brainpilot/)</sub>

<a name="quantgpt"></a>
### #&#8288;123 [quantgpt](https://github.com/miasyster/quantgpt) <sub>score [57](../README.md#-how-we-rank "Score 57/100. Adoption: niche (1) · Freshness: active (100) · Maintenance: healthy (90) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 545 · MIT · Nov 2026</sub>

**MCP toolkit for LLM agents to mine and validate A-share alpha factors.**

QuantGPT exposes 15 MCP tools so Claude Code or Claude Desktop can write factor expressions, run grouped backtests on A-share daily data, score them, and run anti-overfit and walk-forward checks. A custom parser handles 60+ operators, with an optional WorldQuant BRAIN-compatible mode and submission. Findings go into a file-based knowledge base, and DeepSeek Reasoner cross-reviews conclusions.

- **+** 15 MCP tools cover backtest, scoring, diagnosis, anti-overfit and walk-forward validation
- **+** Expression parser with 60+ operators and a WQ BRAIN-compatible mode
- **+** Zero-config defaults: SQLite and free baostock/akshare data cached as Parquet
- **+** Rules, findings and failures persist across sessions in a structured knowledge base
- **−** Daily frequency only; no intraday backtesting
- **−** A-share (mainland China) market only
- **−** No live trading support
- **−** Full autonomous loop needs Claude plus a DeepSeek API key

<sub>no GPU · Docker + Compose · Needs Claude Code or Claude Desktop (MCP client), DeepSeek API (optional), baostock, akshare, WorldQuant BRAIN (optional), PostgreSQL (optional) · Models: Claude (via MCP), DeepSeek · port 8003 · [Repo](https://github.com/miasyster/quantgpt) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/quantgpt/)</sub>

<a name="botpress"></a>
### #&#8288;124 [Botpress](https://github.com/botpress/botpress) <sub>score [56](../README.md#-how-we-rank "Score 56/100. Adoption: widely used (81) · Freshness: recent (70) · Maintenance: patchy (36) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 15k · MIT · Dec 2026</sub>

**SDK, CLI and open-source integrations for the Botpress Cloud bot platform.**

This repository holds the TypeScript devtools for Botpress Cloud: the @botpress/cli (bp init, bp deploy), the @botpress/sdk and typed client, every public integration on the Botpress Hub, and example bots written as code. Bots themselves are built in the hosted Botpress Studio and powered by OpenAI; the on-premise server is the separate Botpress v12 repository. Everything here is MIT.

- **+** All public Hub integrations are open source and contributable with bp init and bp deploy
- **+** Typed TypeScript SDK and API client for building integrations and bots as code
- **+** MIT license for every package in the repository
- **−** The chatbot platform (Studio, runtime) is Botpress Cloud, not something you host from here
- **−** Self-hosted server is the separate, older Botpress v12 repository
- **−** Bots-as-code is described as not the recommended way to build bots
- **−** Plugins section is marked coming soon

<sub>no GPU · Docker · Models: OpenAI · [Repo](https://github.com/botpress/botpress) · [▶️ Demo ↗](https://app.botpress.cloud) · [📖 Docs ↗](https://botpress.com/docs) · [🌐 Site ↗](https://botpress.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/botpress/)</sub>

<a name="ufo"></a>
### #&#8288;125 [ufo](https://github.com/microsoft/ufo) <sub>score [56](../README.md#-how-we-rank "Score 56/100. Adoption: popular (76) · Freshness: active (100) · Maintenance: weak (11) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 10k · MIT · Oct 2026</sub>

**GUI agent for Windows, plus a multi-device DAG orchestrator for agents.**

UFO² drives Windows apps through UI Automation, Win32 and COM, mixing GUI clicks with API calls, using an LLM such as OpenAI or Azure OpenAI. UFO³ Galaxy adds a ConstellationAgent that splits a request into a task DAG and runs it in parallel across Windows, Linux and Android device agents over a WebSocket protocol (AIP).

- **+** Hybrid UIA/Win32/COM control with GUI fallback for Windows automation
- **+** Galaxy decomposes tasks into DAGs and runs them in parallel across devices
- **+** Speculative multi-action batching reported to cut LLM calls by 51%
- **+** Backed by published papers and online docs; MIT license
- **−** UFO² is Windows-only; Galaxy is marked active development with moderate setup
- **−** Needs a hosted LLM API key such as gpt-4o; local model setup not described
- **−** Galaxy setup needs per-device servers and clients plus YAML configs
- **−** No Docker or compose files; setup is pip install and manual config

<sub>no GPU · Needs Python 3.10 or 3.11, LLM API key (OpenAI or Azure OpenAI) · Models: OpenAI, Azure OpenAI, Qwen, Gemini, Claude · [Repo](https://github.com/microsoft/ufo) · [▶️ Demo ↗](https://www.youtube.com/watch?v=NGrVWGcJL8o) · [📖 Docs ↗](https://microsoft.github.io/UFO/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/ufo/)</sub>

<a name="ai-scientist-v2"></a>
### #&#8288;126 [ai-scientist-v2](https://github.com/sakanaai/ai-scientist-v2) <sub>score [56](../README.md#-how-we-rank "Score 56/100. Adoption: popular (69) · Freshness: active (100) · Maintenance: weak (17) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 7.7k · custom license · Dec 2026</sub>

**Agentic tree-search pipeline that generates ML experiments and writes research papers.**

Takes a research topic in Markdown, brainstorms ideas with literature-based novelty checks, then runs a tree search over LLM-written experiment code. It analyzes results and writes a LaTeX paper PDF, with an LLM review step. Unlike v1 it needs no human-authored templates, but the README says success rates are lower than v1 with a strong template.

- **+** End-to-end pipeline: ideation, experiments, plots, LaTeX write-up and review in one repo
- **+** Tree search settings (workers, steps, debug depth, drafts) are configurable in bfts_config.yaml
- **+** Supports OpenAI, Gemini and Claude via AWS Bedrock; README gives per-run cost estimates
- **+** No human-written templates required, unlike v1
- **−** Executes LLM-written code; README tells users to sandbox it themselves, no Docker provided
- **−** Custom license (NOASSERTION) requires disclosing AI use in resulting manuscripts
- **−** Linux with NVIDIA GPU and CUDA assumed; installation can take up to an hour
- **−** Lower success rate than v1; runs often finish without a PDF

<sub>GPU required · Needs PyTorch with CUDA, conda, poppler, chktex, LaTeX tools, Semantic Scholar API (optional) · Models: OpenAI, Gemini, Claude via AWS Bedrock · [Repo](https://github.com/sakanaai/ai-scientist-v2) · [📖 Docs ↗](https://pub.sakana.ai/ai-scientist-v2/paper) · [🌐 Site ↗](https://sakana.ai/ai-scientist-first-publication/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/ai-scientist-v2/)</sub>

<a name="tongflow"></a>
### #&#8288;127 [tongflow](https://github.com/tong-io/tongflow) <sub>score [55](../README.md#-how-we-rank "Score 55/100. Adoption: niche (3) · Freshness: active (100) · Maintenance: fair (67) · Agent-ready: minimal (40) (each out of 100, weighted). Click for how we rank.") · ⭐ 975 · AGPL-3.0 · Dec 2026</sub>

**Canvas workflow builder for text, image, audio, video, 3D and documents.**

TongFlow is a TypeScript workflow platform where materials (text, images, audio, video, 3D, documents, links) are added, transformed and combined on one canvas. Steps call capabilities backed by plugins for commercial APIs, model gateways or open models, and each run records the plugin, model, inputs and outputs. Agents can build workflows as editable files, and paid runs wait for human approval. SSO, roles and a remote MCP server are custom delivery items.

- **+** Capabilities are separate from models, so a step's model can change without editing the workflow
- **+** Run history records workflow, step, plugin, model, inputs, outputs and time
- **+** Agent-built workflows are plain files that people can open, edit and rerun
- **+** 60+ capabilities and 50+ official plugins; Python SDK on PyPI
- **−** SSO, role-based permissions, audit export and remote MCP server are custom delivery, not core
- **−** AGPL-3.0 with a CLA; closed-source or SaaS use needs a commercial license
- **−** Needs your own model API keys or compute; no generation credits are sold
- **−** Hosted app is free for 7 days, then a subscription

<sub>Docker + Compose · Needs Model provider API keys or open-model compute · Models: commercial APIs, OpenAI-compatible gateways, open models · [Repo](https://github.com/tong-io/tongflow) · [▶️ Demo ↗](https://app.tongflow.com) · [🌐 Site ↗](https://www.tongflow.com/en/contact) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/tongflow/)</sub>

<a name="agent-qa"></a>
### #&#8288;128 [agent-qa](https://github.com/vostride/agent-qa) <sub>score [55](../README.md#-how-we-rank "Score 55/100. Adoption: niche (2) · Freshness: active (100) · Maintenance: fair (71) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 850 · Apache-2.0 · Dec 2026</sub>

**QA agent that tests web, Android and iOS user journeys from plain-language descriptions.**

agent-qa is a TypeScript CLI and dashboard that takes a user journey written in plain language, runs it against a web, Android or iOS app, and stores screenshots and step results as evidence. It keeps facts and procedures as reviewable files in the repository and can be driven from a coding agent via MCP and skills. It is licensed under FSL-1.1-ALv2 and the README describes it as early stage.

- **+** Covers web, Android and iOS from one plain-language test description
- **+** Stores run evidence; dashboard shows failed step beside its screenshot
- **+** Memory is kept as reviewable files in your own repository
- **+** Usable via CLI, dashboard, or coding agent through MCP and skills
- **−** FSL-1.1-ALv2 license is source-available, not an OSI open-source license
- **−** README labels it early stage and warns to expect bugs
- **−** Benchmark results were run with gpt-6-sol, a hosted model, with memory off
- **−** Requires Node.js 24+, which is a recent runtime

<sub>Docker · Needs Node.js 24+ · Models: gpt-6-sol · [Repo](https://github.com/vostride/agent-qa) · [▶️ Demo ↗](https://vostride.com/demo/agent-qa) · [📖 Docs ↗](https://vostride.com/docs/agent-qa) · [🌐 Site ↗](https://vostride.com/agent-qa) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/agent-qa/)</sub>

<a name="rd-agent"></a>
### #&#8288;129 [rd-agent](https://github.com/microsoft/rd-agent) <sub>score [54](../README.md#-how-we-rank "Score 54/100. Adoption: widely used (83) · Freshness: active (97) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 16k · MIT · Sep 2026</sub>

**LLM agent that proposes and implements ML experiments for quant and data science.**

RD-Agent splits automated R&D into a research agent that proposes ideas and a development agent that implements and tests them. Scenarios include Qlib-based quant factor and model evolution, Kaggle and MLE-bench data science runs, paper-to-model extraction, and LLM fine-tuning. LLM access goes through LiteLLM, and it runs on Linux with Docker.

- **+** Reports MLE-bench results: 30.22% overall with o3 research and GPT-4.1 development agents
- **+** Ready-made CLI scenarios: fin_quant, fin_factor, fin_model, general_model, data_science
- **+** LiteLLM backend works with OpenAI, Azure OpenAI and DeepSeek, among others
- **+** Published on PyPI with docs, a live demo and several accompanying papers
- **−** Linux only; most scenarios need Docker usable without sudo
- **−** Needs a chat model with json_mode plus an embedding model, so API costs apply
- **−** Data science setup requires manual dataset download and several .env variables
- **−** Web UI excludes the data_science scenario

<sub>Needs Docker, Conda, Qlib, LiteLLM, LLM API with embeddings · Models: OpenAI, Azure OpenAI, DeepSeek, LiteLLM providers, SiliconFlow embeddings · [Repo](https://github.com/microsoft/rd-agent) · [▶️ Demo ↗](https://rdagent.azurewebsites.net) · [📖 Docs ↗](https://rdagent.readthedocs.io/en/latest/index.html) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/rd-agent/)</sub>

<a name="puppyone-cloud"></a>
### #&#8288;130 [puppyone-cloud](https://github.com/puppyone-ai/puppyone-cloud) <sub>score [54](../README.md#-how-we-rank "Score 54/100. Adoption: niche (14) · Freshness: active (97) · Maintenance: fair (60) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.3k · Apache-2.0 · Dec 2026</sub>

**Git-backed cloud backend for puppyone projects, with access control for agents.**

Backend for puppyone's optional Cloud: a FastAPI API, a Next.js web app and a version engine that stores each project as a Git repository. Refs and audit data live in PostgreSQL and immutable Git objects in S3. Web, Git, MCP, CLI and REST writes all publish through the same engine, with per-connection credentials for agents.

- **+** Stock git clone, fetch and push work against projects without a plugin
- **+** All entry points publish through one version engine, so changes can be rolled back
- **+** Each MCP, Git or CLI connection has its own pausable, revocable credential
- **+** Includes organizations, project roles, invitations and audit logs
- **−** Compose stack omits upload, import, sync, MCP and agent workers
- **−** Self-host stack ships default secrets and gives the API container host Docker access
- **−** Credentials cannot be limited to part of a project yet
- **−** Hosted agent workspaces are Early Access and need Managed AI plus a provider

<sub>no GPU · Docker + Compose · Needs Docker, PostgreSQL, S3 · port 3000 · [Repo](https://github.com/puppyone-ai/puppyone-cloud) · [📖 Docs ↗](https://www.puppyone.ai/doc) · [🌐 Site ↗](https://www.puppyone.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/puppyone-cloud/)</sub>

<a name="magentic-ui"></a>
### #&#8288;131 [magentic-ui](https://github.com/microsoft/magentic-ui) <sub>score [53](../README.md#-how-we-rank "Score 53/100. Adoption: popular (75) · Freshness: active (96) · Maintenance: weak (7) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 10k · MIT · Nov 2026</sub>

**Browser and file-system agent built for small orchestrator and browser-use models.**

MagenticLite is the successor to Magentic-UI from Microsoft AI Frontiers. It pairs an orchestrator model (MagenticBrain) with a browser-use model (Fara) to automate web research, form filling and local file management from a web UI. Browser sessions run in a lightweight VM sandbox (Quicksand), and the agent pauses for approval before critical actions.

- **+** Designed for small models rather than frontier-scale ones
- **+** Browser sessions isolated in a Quicksand VM sandbox
- **+** Approve, steer or take over mid-task; stops before critical actions
- **+** Installs from PyPI with uv and serves a web UI on port 8081
- **−** You must host or connect a model endpoint yourself
- **−** Quick start covers only macOS and Windows via WSL
- **−** A limitations doc lists tasks it does not handle well

<sub>Needs uv, Python 3.12, Quicksand VM sandbox, model endpoint · Models: MagenticBrain, Fara · port 8081 · [Repo](https://github.com/microsoft/magentic-ui) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/magentic-ui/)</sub>

<a name="autoresearchclaw"></a>
### #&#8288;132 [autoresearchclaw](https://github.com/aiming-lab/autoresearchclaw) <sub>score [52](../README.md#-how-we-rank "Score 52/100. Adoption: widely used (82) · Freshness: active (85) · Maintenance: weak (3) · Agent-ready: none (15) (each out of 100, weighted). Click for how we rank.") · ⭐ 15k · MIT · Aug 2026</sub>

**23-stage pipeline that turns a research topic into a LaTeX paper.**

Runs a 23-stage pipeline from a topic to a paper. It searches literature via OpenAlex, Semantic Scholar and arXiv, runs sandboxed experiments, applies multi-agent review, and exports NeurIPS/ICML/ICLR LaTeX with BibTeX. It runs fully autonomous or with human approval in co-pilot modes, via CLI, Python API, OpenClaw, or ACP agents such as Claude Code.

- **+** Outputs LaTeX, BibTeX, experiment code and charts in one deliverables folder
- **+** Citation verification checks arXiv, CrossRef, DataCite and an LLM
- **+** Six human-in-the-loop modes, from full-auto to step-by-step
- **+** Can use ACP agent CLIs as the LLM backend without API keys
- **−** No Docker or compose files detected; setup is pip plus an interactive setup command
- **−** Needs an LLM provider or agent CLI; quick start uses an OpenAI key
- **−** Domain executors such as HEP via Magnus cloud add external dependencies

<sub>GPU optional · Needs Python 3.11+, LLM API or ACP agent CLI, OpenAlex / Semantic Scholar / arXiv, LaTeX, Docker (optional) · Models: OpenAI-compatible APIs, ACP agents (Claude Code, Codex CLI, Gemini CLI, Copilot CLI, Kimi CLI, OpenCode) · [Repo](https://github.com/aiming-lab/autoresearchclaw) · [📖 Docs ↗](https://github.com/aiming-lab/AutoResearchClaw/blob/main/docs/integration-guide.md) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/autoresearchclaw/)</sub>

<a name="bettafish"></a>
### #&#8288;133 [bettafish](https://github.com/666ghj/bettafish) <sub>score [51](../README.md#-how-we-rank "Score 51/100. Adoption: widely used (94) · Freshness: active (100) · Maintenance: weak (10) · Agent-ready: none (0) (each out of 100, weighted). Penalty: no license. Click for how we rank.") · ⭐ 43k · no license · Dec 2026</sub>

**Multi-agent public opinion analysis over social media and web search.**

BettaFish (微舆) runs Query, Media and Insight agents in parallel over web search and crawled social media data. A forum mechanism with an LLM moderator steers them across rounds, and a Report agent renders an interactive HTML report, with optional PDF and Markdown export. A Flask app serves the UI, and a bundled crawler (MindSpider) fills a PostgreSQL or MySQL database.

- **+** Bundles crawler, sentiment models (BERT, GPT-2, Qwen3 LoRA) and report renderer in one Python codebase
- **+** Forum engine lets agents exchange findings over several rounds before the report is written
- **+** Any OpenAI-compatible LLM API, configurable per agent through a single .env file
- **+** Each agent also runs standalone as a Streamlit app; a CLI regenerates reports from earlier runs
- **−** Needs a PostgreSQL or MySQL database, and crawling is run separately before there is data
- **−** Main README is in Chinese; English docs live in a separate file
- **−** Built for opinion analysis; other domains require editing agent tools and prompts
- **−** PDF export needs extra system libraries for WeasyPrint

<sub>RAM ≥ 2 GB · GPU optional · Needs PostgreSQL or MySQL, OpenAI-compatible LLM API, Playwright Chromium (crawler), WeasyPrint system libraries (PDF export, optional) · Models: OpenAI-compatible API · port 5000 · [Repo](https://github.com/666ghj/bettafish) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/bettafish/)</sub>

<a name="enterpriseagentframework"></a>
### #&#8288;134 [enterpriseagentframework](https://github.com/w8123/enterpriseagentframework) <sub>score [51](../README.md#-how-we-rank "Score 51/100. Adoption: niche (9) · Freshness: active (100) · Maintenance: fair (50) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.2k · custom license · Dec 2026</sub>

**Adds AI agents and workflows to existing OA, ERP and CRM systems.**

ReachAI scans an existing business system's pages and APIs, registers business methods as governed Capabilities through language SDKs, and runs agents and versioned workflows (GraphSpec) behind an embedded chat widget. Calls carry the logged-in user's identity, and writes require user confirmation. It runs as five Spring Boot services on MySQL, with a Vue 3 admin console.

- **+** SDKs for Java, C#, Python, Node.js, Go and PHP register business capabilities
- **+** READ runs automatically, WRITE needs confirmation, IRREVERSIBLE is denied by default
- **+** Trace, RunOps and EvalOps cover runs, release versions and publish gates
- **+** Exposes capabilities over MCP and A2A; imports OpenAPI for legacy systems
- **−** README says it is fast-moving and not all features are production-complete
- **−** Five services share one MySQL; Milvus and Docling needed for full knowledge base
- **−** Docs and UI are primarily in Chinese
- **−** Some workflow nodes are still BETA; no tagged release

<sub>no GPU · Docker + Compose · Needs MySQL 8, Milvus 2.4 (optional), Docling (optional), Redis (optional) · Models: Chat, Embedding and Rerank models via Model Gateway, Spring AI, AgentScope · port 5200 · [Repo](https://github.com/w8123/enterpriseagentframework) · [▶️ Demo ↗](https://reachaiconsole.w8123.com:9443/) · [🌐 Site ↗](https://reachai.w8123.com:9443/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/enterpriseagentframework/)</sub>

<a name="wanwu"></a>
### #&#8288;135 [wanwu](https://github.com/unicomai/wanwu) <sub>score [50](../README.md#-how-we-rank "Score 50/100. Adoption: known (33) · Freshness: active (100) · Maintenance: patchy (33) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.4k · Apache-2.0 · Nov 2026</sub>

**Enterprise agent platform with RAG, workflows, MCP and a general agent.**

Wanwu is a Go-based agent development platform for enterprises. It combines a knowledge base with GraphRAG, a drag-and-drop workflow canvas, MCP tool access, a model hub, and a general agent that calls user-defined Skills. It deploys with Docker Compose alongside MySQL, Redis, MinIO, Kafka and Elasticsearch, and exposes a REST API for embedding in other systems.

- **+** Apache-2.0 with multi-tenant accounts, so no commercial restrictions on the platform itself
- **+** Knowledge base parses 12 file formats and URLs, with GraphRAG and OCR/MinerU support
- **+** Model hub takes OpenAI-compatible endpoints and inference backends such as vLLM and TGI
- **+** Imports Dify knowledge bases through its API for use in agents and workflows
- **−** Heavy stack: MySQL, Redis, MinIO, Kafka and Elasticsearch, with 32 GB RAM recommended
- **−** Workflow engine lives in a separate repository (wanwu-workflow) that must be tracked
- **−** GUI agent client is distributed through a Baidu Pan link
- **−** Comparison table and 'industry-first' claims are self-reported by the project

<sub>RAM ≥ 32 GB · no GPU · Docker + Compose · Needs MySQL, Redis, MinIO, Kafka, Elasticsearch, Docker · Models: OpenAI-compatible APIs, vLLM, TGI, GPT, Claude · [Repo](https://github.com/unicomai/wanwu) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/wanwu/)</sub>

<a name="cultivation-world-simulator"></a>
### #&#8288;136 [cultivation-world-simulator](https://github.com/4thfever/cultivation-world-simulator) <sub>score [50](../README.md#-how-we-rank "Score 50/100. Adoption: known (31) · Freshness: active (100) · Maintenance: weak (26) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.2k · custom license · Dec 2026</sub>

**Xianxia world simulator where every NPC is driven by an LLM.**

A simulation game in which each cultivator is an independent LLM agent with personality, memory, relationships and goals, bounded by a rule system covering realms, sects, techniques, pills and events. The player acts as an observer who can intervene. It runs from source (FastAPI backend, Vue/PixiJS frontend), via docker-compose, or as an Epic Games Store desktop build, and exposes a query/command HTTP API for external agents.

- **+** Per-NPC LLM agents with short and long-term memory, goals and relationships, bounded by game rules
- **+** Model presets for DeepSeek, MiniMax and Ollama, so local models work
- **+** Versioned /api/v1 query and command endpoints let external agents observe and intervene
- **+** Three install paths: source, docker-compose, or Epic Games Store desktop build
- **−** Docker deployment is labeled untested in the README
- **−** Many concurrent LLM agents imply heavy API usage; cost and throughput are not documented
- **−** Mobile UI is not fully adapted
- **−** Main README is in Chinese; license is not identified (NOASSERTION)

<sub>GPU optional · Docker + Compose · Needs Python 3.10+, Node.js 18+, LLM provider or Ollama · Models: DeepSeek, MiniMax, Ollama, custom LLM API · port 8123 · [Repo](https://github.com/4thfever/cultivation-world-simulator) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/cultivation-world-simulator/)</sub>

<a name="claude-for-legal"></a>
### #&#8288;137 [claude-for-legal](https://github.com/anthropics/claude-for-legal) <sub>score [49](../README.md#-how-we-rank "Score 49/100. Adoption: popular (76) · Freshness: recent (74) · Maintenance: weak (0) · Agent-ready: minimal (40) (each out of 100, weighted). Click for how we rank.") · ⭐ 10k · Apache-2.0 · Jul 2026</sub>

**Claude plugins for in-house, litigation and law-school legal workflows.**

Claude Cowork and Claude Code plugins covering twelve legal areas, including commercial, corporate, employment, privacy, IP, litigation, a law clinic and law students. Each plugin ships skills as slash commands, such as /commercial-legal:review, and reads a CLAUDE.md practice profile filled in by a cold-start interview. Five scheduled workflows can also be deployed through the Claude Managed Agents API.

- **+** Around 90 named agents, each mapped to a plugin and a slash command
- **+** Same skills and system prompt run as a plugin or through the Managed Agents API
- **+** Per-plugin CLAUDE.md practice profile built from a cold-start interview of your playbook
- **+** MCP connectors for Slack, Box, DocuSign, Ironclad, iManage, Everlaw and CourtListener
- **−** Requires Claude Cowork, Claude Code or the Managed Agents API; no local model support
- **−** Outputs are drafts for attorney review; the README disclaims legal advice
- **−** Legal-specific connectors depend on separate commercial systems and their credentials
- **−** No tagged releases; installed from a marketplace path or GitHub URL

<sub>no GPU · Needs Claude Cowork or Claude Code, Claude Managed Agents API, MCP connectors (Slack, Google Drive, Box, Ironclad, DocuSign, iManage, Everlaw, CourtListener) · Models: Claude · [Repo](https://github.com/anthropics/claude-for-legal) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/claude-for-legal/)</sub>

<a name="deepcamera"></a>
### #&#8288;138 [deepcamera](https://github.com/sharpai/deepcamera) <sub>score [49](../README.md#-how-we-rank "Score 49/100. Adoption: known (45) · Freshness: active (87) · Maintenance: patchy (33) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.2k · MIT · Sep 2026</sub>

**Pluggable local AI skills for IP cameras: detection, segmentation, depth privacy.**

DeepCamera is a catalog of self-contained camera skills, each defined by a SKILL.md manifest and speaking a JSONL stdin/stdout protocol. Skills include YOLO26 detection with TensorRT, CoreML, OpenVINO or ONNX auto-selection, Coral TPU detection, SAM2 segmentation, depth-map anonymization and a 143-test home-security LLM/VLM benchmark. It is meant to run through the companion SharpAI Aegis desktop app, and several listed skills are only planned.

- **+** Auto-detects hardware and converts YOLO models to TensorRT, CoreML, OpenVINO or ONNX
- **+** Uniform JSONL protocol makes detection backends interchangeable
- **+** Includes HomeSec-Bench, 143 tests for local LLM/VLM security performance
- **+** Depth-map skill anonymizes camera feeds; inference runs locally
- **−** Main workflow depends on the separate SharpAI Aegis desktop app
- **−** Face recognition, license plate, MQTT and training skills are only planned
- **−** Skill installation relies on an LLM agent running commands on your machine
- **−** Older Docker-based sharpai-cli applications are marked legacy

<sub>GPU optional · Docker + Compose · Needs SharpAI Aegis, Python, llama-server, RTSP/ONVIF cameras · Models: YOLO26, Qwen, DeepSeek, SmolVLM, LLaVA · [Repo](https://github.com/sharpai/deepcamera) · [🌐 Site ↗](https://www.sharpai.org) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/deepcamera/)</sub>

<a name="faros"></a>
### #&#8288;139 [faros](https://github.com/opennswm-lab/faros) <sub>score [48](../README.md#-how-we-rank "Score 48/100. Adoption: known (43) · Freshness: active (100) · Maintenance: weak (16) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.0k · MIT · Oct 2026</sub>

**Multi-agent AI scientist workbench from literature search to claim auditing.**

FAROS is a FastAPI and React workbench that chains literature retrieval, research planning, code generation, experiment runs, LaTeX paper writing and review. Plans are carried as typed PlanPackage objects, and the ReviewX module checks paper claims against citations, metrics and figures, then compiles findings into revisions that a researcher approves. Models connect through a provider layer covering OpenAI, Anthropic, DeepSeek, Moonshot, Zhipu, MiniMax and OpenAI-compatible endpoints.

- **+** Covers the full loop: ideation, plan, code, experiment, paper, review, in one workbench
- **+** ReviewX links claims to citations, raw metrics and figures, with human approval of revisions
- **+** Provider layer accepts any OpenAI-compatible Chat Completions endpoint plus named vendors
- **+** Includes backend and frontend tests and ReviewX evaluation experiments such as SciFact
- **−** No Docker or compose files for the app itself; manual Python and Node setup
- **−** Running generated code needs a separately configured Docker sandbox
- **−** PDF output needs latexmk, XeLaTeX, ctex and CJK fonts installed
- **−** Multi-user use depends on a trusted reverse proxy setting X-Faros-User; no built-in auth

<sub>Needs Python 3.11+, Node.js 18+, Docker (code sandbox), latexmk, XeLaTeX, LLM API endpoint · Models: OpenAI, Anthropic, DeepSeek, Moonshot, Zhipu · port 5176 · [Repo](https://github.com/opennswm-lab/faros) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/faros/)</sub>

<a name="kocoro-lab-shannon"></a>
### #&#8288;140 [kocoro-lab/shannon](https://github.com/kocoro-lab/shannon) <sub>score [47](../README.md#-how-we-rank "Score 47/100. Adoption: known (33) · Freshness: active (97) · Maintenance: weak (13) · Agent-ready: minimal (40) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.4k · MIT · Dec 2026</sub>

**Multi-agent orchestration on Temporal with token budgets and replay debugging.**

Shannon is a multi-agent orchestration stack with a Go gateway and orchestrator, a Rust agent core with a WASI sandbox, and a Python LLM service. Tasks are submitted over REST, an OpenAI-compatible API or a Python SDK, then routed by complexity to strategies such as DAG, ReAct, research and swarm. Temporal provides workflow replay, and per-task token budgets fall back to cheaper models.

- **+** Temporal workflows allow step-by-step replay of failed runs via scripts/replay_workflow.sh
- **+** Hard per-task token budgets via budget_max, with fallback to cheaper models
- **+** Code runs in a WASI sandbox; OPA policies can gate actions behind human approval
- **+** OpenAI-compatible endpoint plus REST, SSE, WebSocket and a Python SDK
- **−** Many moving parts: gateway, orchestrator, agent core, LLM service, Temporal, PostgreSQL, Redis
- **−** Needs an external LLM API key or a separately hosted local model endpoint
- **−** Playwright browser image is 3.4GB and is not started by default
- **−** Source build needs Go, Rust and Python toolchains; quick install is a curl-pipe-bash script

<sub>no GPU · Compose · Needs Docker Compose, Temporal, PostgreSQL, Redis, LLM provider API key · Models: OpenAI, Anthropic, Google Gemini, xAI, DeepSeek · port 8080 · [Repo](https://github.com/kocoro-lab/shannon) · [▶️ Demo ↗](https://shannon.run) · [📖 Docs ↗](https://docs.shannon.run) · [🌐 Site ↗](https://shannon.run) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/kocoro-lab-shannon/)</sub>

<a name="open-computer-use"></a>
### #&#8288;141 [e2b-dev/open-computer-use](https://github.com/e2b-dev/open-computer-use) <sub>score [45](../README.md#-how-we-rank "Score 45/100. Adoption: known (35) · Freshness: active (100) · Maintenance: weak (16) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.4k · Apache-2.0 · Oct 2026</sub>

**AI agent that operates an Ubuntu desktop.**

Open Computer Use controls an Ubuntu desktop in an E2B sandbox through keyboard input, mouse input, and shell commands. It streams the desktop to a web interface where users can pause the agent and give it new instructions. Grounding, vision, and action models are configured separately.

- **+** Streams the desktop live and lets users pause the agent mid-task.
- **+** Supports 10+ LLMs, including GPT-4o, Claude, and Gemini 2.0 Flash.
- **+** Supports OS-Atlas and ShowUI for locating interface elements.
- **−** Requires an E2B API key to run the cloud desktop.
- **−** Switching models requires editing config.py.
- **−** The documented setup requires a Hugging Face token to bypass Gradio rate limits.

<sub>Needs Python 3.10+, Git, Poetry, FFmpeg, E2B Desktop Sandbox, LLM provider API key, Hugging Face token · Models: Llama 3.2, Llama 3.3, DeepSeek, Gemini 2.0 Flash, GPT-4o · [Repo](https://github.com/e2b-dev/open-computer-use) · [▶️ Demo ↗](https://github.com/user-attachments/assets/3837c4f6-45cb-43f2-9d51-a45f742424d4) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/open-computer-use/)</sub>

<a name="datagen"></a>
### #&#8288;142 [datagen](https://github.com/zi-yue-1129/datagen) <sub>score [45](../README.md#-how-we-rank "Score 45/100. Adoption: niche (25) · Freshness: active (100) · Maintenance: weak (25) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.8k · MIT · Dec 2026</sub>

**LangGraph multi-agent system that analyzes CSV data and writes research reports.**

DATAGEN runs a LangGraph state graph of specialized agents (hypothesis, code, visualization, search, report, quality review, note-taking) over a data file placed in a working directory. It generates hypotheses, writes and runs analysis code, produces charts, and drafts a report, with a human step to accept or regenerate the hypothesis. Each agent's provider and model is set in agent_models.yaml.

- **+** Per-agent provider and model choice via agent_models.yaml (OpenAI, Anthropic, Google, Ollama, Groq)
- **+** Covers the full loop: hypothesis, code, charts, web search, report, quality review
- **+** MCP server support (filesystem, GitHub, Tavily) and YAML-configured tools and skills
- **+** Human checkpoint to continue or regenerate the hypothesis before processing
- **−** Runs as a Python script (main.py) with the prompt edited in code; no UI or API
- **−** README warns agents may modify the analyzed data; backups are needed
- **−** Makes many LLM API calls; README lists runtime and NoteTaker efficiency as open issues
- **−** Needs ChromeDriver and a Conda environment; no Docker image or release provided

<sub>Needs Python 3.10+, Conda, ChromeDriver, LLM provider API key, Firecrawl or fastCRW (optional), Tavily (optional), LangSmith (optional) · Models: OpenAI, Anthropic, Google, Ollama, Groq · [Repo](https://github.com/zi-yue-1129/datagen) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/datagen/)</sub>

<a name="biomni"></a>
### #&#8288;143 [biomni](https://github.com/snap-stanford/biomni) <sub>score [44](../README.md#-how-we-rank "Score 44/100. Adoption: popular (52) · Freshness: recent (79) · Maintenance: weak (16) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.2k · Apache-2.0 · Nov 2026</sub>

**Biomedical research agent that plans and runs code across bio tools and databases.**

Biomni is a Python agent (class A1) that takes natural-language biomedical tasks, such as CRISPR screen planning, scRNA-seq annotation or ADMET prediction, and runs LLM-generated code against bundled tools, software and an ~11GB data lake. It works with Anthropic, OpenAI, Azure, Gemini, Bedrock, Groq, Ollama or custom endpoints, supports MCP servers, and includes a Gradio UI.

- **+** Many LLM providers supported, including Ollama and any OpenAI-compatible custom endpoint
- **+** Bundles biomedical tools, databases and a retrievable Know-How protocol library
- **+** Adds external tools via MCP; local Gradio UI served on port 7860
- **+** Ships Biomni-R0 32B reasoning model and Biomni-Eval1 benchmark (433 instances)
- **−** Executes LLM-generated code with full system privileges; needs external sandboxing
- **−** Large conda environment via setup script plus ~11GB data lake download on first run
- **−** Release frozen at April 2025, so it differs from the hosted web platform
- **−** Some integrated tools and databases carry restrictive commercial licenses; some packages conflict

<sub>GPU optional · Needs conda, LLM API key (Anthropic by default), ~11GB data lake, Gradio 5.x (optional), SGLang (optional, for Biomni-R0) · Models: Anthropic, OpenAI, Azure OpenAI, Gemini, AWS Bedrock · port 7860 · [Repo](https://github.com/snap-stanford/biomni) · [▶️ Demo ↗](https://biomni.stanford.edu) · [🌐 Site ↗](https://biomni.stanford.edu) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/biomni/)</sub>

<a name="word-gpt-plus"></a>
### #&#8288;144 [word-gpt-plus](https://github.com/kuingsmile/word-gpt-plus) <sub>score [44](../README.md#-how-we-rank "Score 44/100. Adoption: niche (17) · Freshness: active (85) · Maintenance: patchy (45) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.4k · MIT · Oct 2026</sub>

**Microsoft Word add-in with chat and a LangChain agent that edits documents.**

Word GPT Plus is an Office add-in written in TypeScript that adds a task pane to Microsoft Word for generating, translating, summarizing and polishing text. Agent mode, built on LangChain, exposes 25+ tools that read, insert, format and search-and-replace content in the open .docx. It connects directly to OpenAI-compatible APIs, Azure OpenAI, Gemini, Groq or a local Ollama instance using your own keys.

- **+** Agent mode has 25+ tools to read, write, format and bookmark inside the open Word document
- **+** Supports OpenAI, Azure OpenAI, Gemini, Groq and Ollama, plus custom base URLs and model names
- **+** API keys and prompts stay in local add-in storage; calls go straight to the provider
- **+** Hosted manifest for quick setup, or self-host via Docker image or source build
- **−** Works only with .docx files, not the older .doc format
- **−** Sideloading requires a Windows shared folder and Trust Center catalog setup
- **−** Needs Word 2016 or later and Edge WebView2 Runtime; no other editors supported
- **−** Optional web search sends queries to a third-party endpoint (ddgs.horosama.com)

<sub>no GPU · Docker · Needs Microsoft Word 2016/2019/2021/365, Edge WebView2 Runtime, LLM provider API key or local Ollama, Node.js 24.21.0 and pnpm 12.11.2 (self-hosting from source only) · Models: OpenAI, Azure OpenAI, Google Gemini, Groq, Ollama · port 3000 · [Repo](https://github.com/kuingsmile/word-gpt-plus) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/word-gpt-plus/)</sub>

<a name="nanoresearch"></a>
### #&#8288;145 [nanoresearch](https://github.com/openraiser/nanoresearch) <sub>score [44](../README.md#-how-we-rank "Score 44/100. Adoption: niche (14) · Freshness: active (91) · Maintenance: weak (19) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.3k · MIT · Oct 2026</sub>

**Pipeline that runs ML experiments and writes a LaTeX paper from the results.**

NanoResearch takes a research topic through nine stages: literature search, planning, code generation, training on a local GPU or SLURM cluster, analysis, figure generation, LaTeX writing and review. Paper figures and tables are built from logs and metrics of the runs it executes. It talks to OpenAI-compatible endpoints with per-stage model routing, and can also be driven from Claude Code, Codex or a Feishu bot.

- **+** Executes generated training code locally or via SLURM, with automatic retry and debugging
- **+** Paper data comes from real run artifacts; missing results become limitations instead of invented numbers
- **+** Per-stage model routing over any OpenAI-compatible endpoint
- **+** Resumable from any failed stage; workspace is a plain directory with manifest.json
- **−** Output is positioned as a first draft; human review is still required
- **−** No Docker or compose files; setup needs pip install plus a hand-written config.json
- **−** Full runs need a GPU or cluster and several model endpoints, including an image API
- **−** README is mainly in Chinese; some sections are placeholders or truncated

<sub>GPU optional · Needs OpenAI-compatible LLM API, OpenAlex, Semantic Scholar, SLURM (optional), LaTeX or tectonic, Image generation API, lark-oapi (optional, Feishu bot) · Models: OpenAI-compatible endpoints, DeepSeek-V3.2, Claude Sonnet 4.6, gpt-image-2, Qwen2.5-7B-Instruct (RAM LoRA adapter training) · [Repo](https://github.com/openraiser/nanoresearch) · [🌐 Site ↗](https://github.com/OpenRaiser/NanoResearch) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/nanoresearch/)</sub>

<a name="searchcli"></a>
### #&#8288;146 [searchcli](https://github.com/volcengine/searchcli) <sub>score [44](../README.md#-how-we-rank "Score 44/100. Adoption: niche (10) · Freshness: active (100) · Maintenance: patchy (36) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.2k · Apache-2.0 · Dec 2026</sub>

**CLI and agent skills for Volcengine AI Search, recommendation and chat retrieval.**

SearchCLI is a Node.js command-line client (vs) for Volcengine's AI Search service. It manages datasets and apps, imports JSONL data with backend schema inference, and runs search, recommendation and chat queries for verification. It also ships installable Viking skills so external agents can run the same workflows, including automated search tuning with an OpenAI-compatible LLM judge.

- **+** Installable skill bundle (vs-search, vs-chat, vs-recommend, vs-search-tuning) for external agents
- **+** Dry-runs, confirmation gates and read-after-write checks on changes
- **+** JSON output on status and doctor commands suits automation
- **+** Covers dataset import, app setup, runtime queries and search tuning in one tool
- **−** Requires a Volcengine account with AI Search access and AK/SK credentials
- **−** Only a client: search runs on Volcengine's hosted service, not locally
- **−** Install is a git clone plus script; no release or package published
- **−** Search tuning is described as first-version, text-similarity only

<sub>no GPU · Needs Node.js 20+, git, Volcengine AI Search (AK/SK), OpenAI-compatible LLM API (for tuning) · Models: OpenAI-compatible LLM API · [Repo](https://github.com/volcengine/searchcli) · [📖 Docs ↗](https://github.com/volcengine/SearchCLI/blob/main/docs/agent-quick-start.md) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/searchcli/)</sub>

<a name="intelligent-audit-system"></a>
### #&#8288;147 [intelligent-audit-system](https://github.com/ricky-7-yan/intelligent-audit-system) <sub>score [43](../README.md#-how-we-rank "Score 43/100. Adoption: niche (9) · Freshness: active (100) · Maintenance: patchy (33) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.2k · MIT · Dec 2026</sub>

**FastAPI agent workbench for IT audit evidence, control testing and remediation tracking.**

AuditPilot (审脉) is a Python/FastAPI app that runs a bounded plan/execute/reflect agent loop over audit projects: evidence requests, control matrices, sampling plans, findings and remediation. It uses TF-IDF plus keyword retrieval with page-level citations, a layered evaluation harness with a release gate, and routes low-confidence results to human review. It ships 6 built-in audit templates and runs without an LLM key in a deterministic fallback mode.

- **+** Runs without any LLM key in a deterministic fallback mode
- **+** Tool calls checked by RBAC/ABAC, with tenant isolation and HMAC-signed audit checkpoints
- **+** Layered evaluation harness blocks release when critical assertions fail
- **+** External web search is off by default and needs a separate permission plus a content check
- **−** No license detected by tooling, although the README badge says MIT
- **−** Only 6 audit templates; other audit domains need custom standards and evidence sources
- **−** Built-in evals are a smoke baseline; README says they do not prove accuracy
- **−** Bearer-token auth only; no OIDC/SSO, and RAG index is single-node

<sub>no GPU · Docker + Compose · Needs Python 3.10+, SQLite, DeepSeek API or compatible provider (optional), MySQL (optional), Neo4j (optional), Parallel Search MCP (optional) · Models: DeepSeek API, OpenAI-compatible providers · port 8000 · [Repo](https://github.com/ricky-7-yan/intelligent-audit-system) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/intelligent-audit-system/)</sub>

<a name="deepscientist"></a>
### #&#8288;148 [deepscientist](https://github.com/researai/deepscientist) <sub>score [42](../README.md#-how-we-rank "Score 42/100. Adoption: known (47) · Freshness: recent (71) · Maintenance: weak (0) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.5k · Apache-2.0 · Jun 2026</sub>

**Local autonomous research studio for baselines, experiments and paper drafts.**

DeepScientist wraps an existing coding CLI (Codex, Claude Code, Kimi Code or OpenCode) in a local web workspace and TUI for long-running research. Each quest is a Git repository, with branches and worktrees holding baselines, experiment rounds, findings memory and paper drafts. A human can pause, edit and take over, and progress can be followed through connectors such as Telegram, WhatsApp, Feishu, QQ and Weixin.

- **+** One Git repo per quest, so branches and artifacts hold the research history
- **+** Reuses an already working codex, claude, kimi or opencode CLI as the runner
- **+** Web workspace, TUI and chat connectors let you follow or take over runs
- **+** Installs with npm install -g @researai/deepscientist; no Docker required
- **−** Needs a separately authenticated runner CLI; provider setup is delegated to it
- **−** Native Windows support is experimental; WSL2 recommended
- **−** No Docker or compose files in the repo
- **−** Hardware needs depend on the experiments; no RAM or GPU figures given

<sub>Needs Node.js/npm, git, Python 3.11+, one runner CLI: codex, claude, kimi or opencode · Models: Codex, Claude Code, Kimi Code, OpenCode, Ollama (via runners) · port 20999 · [Repo](https://github.com/researai/deepscientist) · [📖 Docs ↗](https://github.com/ResearAI/DeepScientist/blob/main/docs/en/README.md) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/deepscientist/)</sub>

<a name="skillpack"></a>
### #&#8288;149 [skillpack](https://github.com/creminiai/skillpack) <sub>score [42](../README.md#-how-we-rank "Score 42/100. Adoption: niche (10) · Freshness: active (100) · Maintenance: patchy (30) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.2k · MIT · Dec 2026</sub>

**Packages agent skills into zip-distributed local agents reachable from Slack and Telegram.**

SkillPack bundles agent skills, prompts and optional AGENTS.md/SOUL.md files into a zip that runs locally through a start script, serving a web UI on port 26313. A CLI (`npx @cremini/skillpack create` and `zip`) assembles packs from GitHub repos, URLs or local skill paths. Agents can be used from Slack and Telegram and can run scheduled jobs defined in job.json.

- **+** Packs ship as a zip with start.sh and start.bat; only Node.js 22.19.0+ is required
- **+** Skills can be pulled from GitHub shorthand, full URLs or local paths
- **+** Pack-level AGENTS.md and SOUL.md set policy and persona independent of the host machine
- **+** Optional job.json adds scheduled jobs that travel with the pack
- **−** Needs an OpenAI or Claude API key; local model support is not listed
- **−** Slack and Telegram setup requires creating bot and app tokens manually
- **−** No tagged releases; example packs are hosted in separate repositories
- **−** Start scripts fetch the runtime through npx, so first run needs network access

<sub>no GPU · Needs Node.js 22.19.0+, OpenAI or Claude API key, Slack app/bot tokens (optional), Telegram bot token (optional) · Models: OpenAI, Claude · port 26313 · [Repo](https://github.com/creminiai/skillpack) · [📖 Docs ↗](https://skillpack.gitbook.io/skillpack-docs/getting-started/slack-integration) · [🌐 Site ↗](https://skillpack.sh) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/skillpack/)</sub>

<a name="luxas"></a>
### #&#8288;150 [luxas](https://github.com/muuuun/luxas) <sub>score [42](../README.md#-how-we-rank "Score 42/100. Adoption: niche (8) · Freshness: active (100) · Maintenance: patchy (33) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.2k · MIT · Oct 2026</sub>

**Autonomous agent that turns a research question into a reviewed LaTeX report.**

Luxas reads a question from RESEARCH.md, surveys literature, designs and runs Python experiments, draws figures, and compiles a LaTeX report to PDF. Reviewer agents, a claim table with blind replication, and code-enforced finish() gates check the output. Built on pi-mono, it routes to DeepSeek, GLM, Claude or OpenAI models and keeps all state as files, so runs resume after crashes.

- **+** Headline numbers are claims; a blind replicator checks them before finish() passes
- **+** All state is files on disk; `luxas run` resumes after a crash
- **+** Hard cost cap (default $250, `--max-cost`) with spend logged in usage.log
- **+** Each agent is a markdown file with YAML frontmatter; adding one is an edit
- **−** Not a sandbox: runs shell, Python and pip install unattended in the project directory
- **−** Needs host LaTeX, poppler, tmux, Python with matplotlib and numpy besides npm install
- **−** Needs paid API keys; no local model support is documented
- **−** Some gallery runs needed a restart; no tagged releases

<sub>no GPU · Needs Node.js 22+, LaTeX (TeX Live or MacTeX), poppler, tmux, Python 3.11 with matplotlib and numpy · Models: DeepSeek, GLM, Anthropic Claude, OpenAI · [Repo](https://github.com/muuuun/luxas) · [▶️ Demo ↗](https://luxas.im/gallery) · [🌐 Site ↗](https://luxas.im) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/luxas/)</sub>

<a name="ii-agent"></a>
### #&#8288;151 [ii-agent](https://github.com/intelligent-internet/ii-agent) <sub>score [41](../README.md#-how-we-rank "Score 41/100. Adoption: known (47) · Freshness: recent (59) · Maintenance: weak (7) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.4k · Apache-2.0 · Aug 2026</sub>

**General-purpose agent that builds apps, slides and research reports from prompts.**

II-Agent is a Python backend with a web frontend that runs an agent for building websites and mobile apps, generating slides, storybooks, images and video, and doing multi-step research. It uses your own API keys for OpenAI, Anthropic or Google models, and connects to apps such as Gmail, Slack, GitHub and Notion. Setup runs Postgres, Redis and MinIO alongside the backend and frontend.

- **+** Bring-your-own-key config via .env JSON or YAML; OpenAI, Anthropic, Google, Vertex AI, Azure
- **+** Covers apps, slides, documents, research and media generation in one agent
- **+** Full stack runs via make dev-all or a Docker Compose target (make stack)
- **+** Apache-2.0 licensed, with custom skills and app integrations
- **−** Needs Postgres, Redis and MinIO plus Docker, uv and Node.js; heavier than a single binary
- **−** Last tagged release is July 2025, so installs track the main branch
- **−** Self-host needs several config files (.env, frontend/.env, model_configs.yaml)
- **−** Self-hosted model support is only mentioned, with no setup steps in the README

<sub>no GPU · Docker + Compose · Needs Docker, uv, Node.js, PostgreSQL, Redis, MinIO · Models: OpenAI, Anthropic, Google Gemini, Vertex AI, Azure · port 1420 · [Repo](https://github.com/intelligent-internet/ii-agent) · [▶️ Demo ↗](https://agent.ii.inc/) · [📖 Docs ↗](https://intelligent-internet.github.io/ii-agent-prod/) · [🌐 Site ↗](https://ii.inc/web/blog/post/ii-agent) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/ii-agent/)</sub>

<a name="livestream-agent-studio"></a>
### #&#8288;152 [livestream-agent-studio](https://github.com/hanyuanwang/livestream-agent-studio) <sub>score [41](../README.md#-how-we-rank "Score 41/100. Adoption: niche (27) · Freshness: active (100) · Maintenance: weak (10) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.0k · MIT · Dec 2026</sub>

**Windows AI workspace for livestream sellers: transcripts, traffic review, scripts.**

Runs a local gateway at 127.0.0.1:4173 with four agents: creator scouting from Chanmama pages, livestream transcription to Excel, speech-versus-minute-traffic review exported as Excel and Word, and short-video script drafting from reference links. Transcription and analysis call the user's own Alibaba Cloud DashScope account and a private OSS bucket. Task history and outputs stay in a local workspace directory.

- **+** Four task-specific agents sharing a task center with progress, failures and output files
- **+** Exports Excel and Word reports with second-level transcript timestamps
- **+** Task data, login profiles and .env credentials stay local; gateway restricts hosts and origins
- **+** Portable ZIP release with SHA-256 checksum; MIT-licensed source
- **−** Windows x64 only; no Linux or macOS package
- **−** Needs your own DashScope key and OSS bucket, with cloud usage charges
- **−** Depends on Chanmama and Douyin pages, which may break when those sites change
- **−** Beta launcher is unsigned, so SmartScreen warns; ESLint issues remain

<sub>no GPU · Needs Alibaba Cloud DashScope API key, Alibaba Cloud OSS bucket, Chanmama account, Douyin account, Chrome or Edge, Kuaidou recording assistant (optional) · Models: Alibaba Cloud DashScope (Qwen) · port 4173 · [Repo](https://github.com/hanyuanwang/livestream-agent-studio) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/livestream-agent-studio/)</sub>

<a name="scienceclaw"></a>
### #&#8288;153 [scienceclaw](https://github.com/beita6969/scienceclaw) <sub>score [41](../README.md#-how-we-rank "Score 41/100. Adoption: niche (4) · Freshness: active (100) · Maintenance: patchy (33) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.0k · MIT · Oct 2026</sub>

**Scientific agent that turns replay-verified repairs into versioned Skills and Operators.**

ScienceClaw is an agent system for scientific tasks, built on the OpenClaw gateway. It solves each task as a typed, executable workflow graph, and keeps a repair as a linked Skill and Operator only if it replays cleanly and improves independent validation tasks. Updates are versioned snapshots that the user promotes or rolls back through a CLI, while the model stays frozen and any OpenAI-compatible endpoint can be used.

- **+** Typed workflow nodes are fingerprinted, so an edit reruns only affected descendants
- **+** Updates need source replay and strict validation gain; promotions are versioned and reversible
- **+** Model-agnostic: OpenAI-compatible endpoint, local command, or Python factory
- **+** Ships 300+ skills, a science toolkit library and a paper with 23-discipline results
- **−** Full tool and weight setup downloads about 19 GB; engine refuses tasks until setup completes
- **−** Requires the OpenClaw gateway, Node, pnpm and Python 3.11 or newer
- **−** No Docker image or compose file; code-node sandbox is not a full container
- **−** Reported gains come from the authors' own benchmark, not independent evaluation

<sub>GPU optional · Docker + Compose · Needs OpenClaw gateway, Node.js, pnpm, Python >= 3.11, OpenAI-compatible LLM endpoint · Models: OpenAI-compatible API, local command backend, custom Python factory · [Repo](https://github.com/beita6969/scienceclaw) · [📖 Docs ↗](https://github.com/beita6969/ScienceClaw/blob/main/packages/scienceclaw/docs/DESIGN.md) · [🌐 Site ↗](https://scienceclaw.science) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/scienceclaw/)</sub>

<a name="edict"></a>
### #&#8288;154 [edict](https://github.com/cft0808/edict) <sub>score [40](../README.md#-how-we-rank "Score 40/100. Adoption: widely used (84) · Freshness: slowing (45) · Maintenance: weak (4) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 17k · MIT · May 2026</sub>

**Multi-agent pipeline on OpenClaw with a mandatory review stage and live dashboard.**

Edict runs 12 role-specific agents on OpenClaw, modeled on Tang-dynasty ministries. A triage agent routes messages, a planner splits tasks, a review agent can reject plans, and ministry agents execute in parallel. A Python stdlib dashboard shows a Kanban board, timelines, agent heartbeats and per-agent model switching. A state machine validates task transitions and writes an audit log.

- **+** Mandatory review agent can reject plans and force rework before execution
- **+** Dashboard with Kanban, timelines, heartbeats, and stop/cancel/resume controls
- **+** State machine rejects illegal task transitions; changes are written to an audit log
- **+** Dashboard server uses only the Python standard library
- **−** Full setup requires OpenClaw; the Docker image is a demo with mock data
- **−** Full install supports macOS and Linux only
- **−** README is mostly Chinese; English and Japanese versions are separate files
- **−** Redis Streams backend sits beside the stdlib server; how they fit together is unclear

<sub>no GPU · Docker + Compose · Needs OpenClaw, Python 3.10+, Node.js 18+ (frontend build), Redis (async backend), Feishu/Telegram/Signal (message channels) · Models: Any LLM provider configured in OpenClaw · port 7891 · [Repo](https://github.com/cft0808/edict) · [📖 Docs ↗](https://github.com/cft0808/edict/blob/main/docs/getting-started.md) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/edict/)</sub>

<a name="coral"></a>
### #&#8288;155 [human-agent-society/coral](https://github.com/human-agent-society/coral) <sub>score [40](../README.md#-how-we-rank "Score 40/100. Adoption: niche (12) · Freshness: active (93) · Maintenance: weak (0) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.2k · Apache-2.0 · Sep 2026</sub>

**Runs parallel coding agents in git worktrees to optimize code against a grader.**

CORAL takes a codebase and a grader and runs several coding agents (Claude Code, Codex, Cursor Agent, Kiro, OpenCode and others) on it in parallel. Each agent works in its own git worktree, shares attempts, notes and skills through a common `.coral/public/` directory, and a grader daemon scores every commit. A manager sends heartbeat prompts such as reflect, consolidate and pivot. It also ships a Claude Code and Codex plugin for authoring tasks.

- **+** Supports seven agent runtimes, including Claude Code, Codex, Cursor, Kiro, OpenCode and Pi
- **+** Each agent gets its own git worktree; a grader daemon scores every commit
- **+** Multi-island runs with migration between islands, added in v0.6.0
- **+** Docker session runs agents as an unprivileged user so they cannot read grader files
- **−** Needs a grader per task; the legacy eval/grader.py auto-discovery was removed
- **−** Each agent CLI must be installed and authenticated separately
- **−** Cannot run inside Docker with Harbor-based graders; Docker-in-Docker is unsupported
- **−** On the host, grader isolation is opt-in via agents.isolate_user

<sub>Docker · Needs uv, git, Claude Code, Codex, Cursor Agent, Kiro, OpenCode, Pi or DSH CLI, Harbor and Docker (some graders only), LiteLLM gateway (optional, custom models) · Models: Claude Code, Codex, DeepSeek Harness, Cursor Agent, Kiro · [Repo](https://github.com/human-agent-society/coral) · [📖 Docs ↗](https://coral.compounding-intelligence.ai/docs/) · [🌐 Site ↗](https://coral.compounding-intelligence.ai/blogs/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/coral/)</sub>

<a name="hexabot"></a>
### #&#8288;156 [hexabot](https://github.com/hexabot-ai/hexabot) <sub>score [40](../README.md#-how-we-rank "Score 40/100. Adoption: niche (8) · Freshness: recent (70) · Maintenance: patchy (44) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.2k · custom license · Nov 2026</sub>

**YAML-defined agentic workflow platform with channels, MCP, memory and RAG.**

Hexabot v3 is a TypeScript automation runtime where workflows are written in YAML and built from schema-validated actions, with bindings that separate capability configuration from task logic. It includes memory definitions, Model Context Protocol integration and multi-channel conversational support. Projects are scaffolded with a CLI and ship with an admin UI and REST API, using TypeORM over SQLite by default or Postgres.

- **+** Workflows defined in YAML with Zod-validated action inputs, outputs and settings
- **+** SQLite by default for local use, Postgres supported for production
- **+** CLI scaffolds a project and serves admin UI and API on port 3000
- **+** MCP integration and explicit memory definitions built into the runtime
- **−** Licensed FCL-1.0-ALv2, a source-available license rather than OSI open source
- **−** Last tagged release is January 2025, though commits continue
- **−** Requires Node.js ^24.22.1, a narrow runtime version

<sub>Compose · Needs Node.js ^24.22.1, SQLite or Postgres, Docker (optional) · port 3000 · [Repo](https://github.com/hexabot-ai/hexabot) · [📖 Docs ↗](https://docs.hexabot.ai) · [🌐 Site ↗](https://hexabot.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/hexabot/)</sub>

<a name="firered-openstoryline"></a>
### #&#8288;157 [firered-openstoryline](https://github.com/fireredteam/firered-openstoryline) <sub>score [39](../README.md#-how-we-rank "Score 39/100. Adoption: known (50) · Freshness: recent (77) · Maintenance: weak (0) · Agent-ready: none (15) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.9k · Apache-2.0 · Jul 2026</sub>

**Chat-driven video editor that finds media, writes scripts, adds music and voiceover.**

FireRed-OpenStoryline is a Python agent that edits videos through natural-language conversation. It searches and downloads media, segments clips, generates a script and narration, picks BGM, voiceover and fonts, and renders with MoviePy and FFmpeg. It runs behind an MCP server with a CLI or FastAPI web UI, and ships Skills for OpenClaw and Claude Code.

- **+** Edits are done by chat: cut, swap, reorder clips, adjust color, font and position
- **+** Saved editing workflows can be reused as Skills for batch creation with new media
- **+** Offers CLI, web UI, MCP server, plus OpenClaw and Claude Code Skills
- **+** Hosted HuggingFace demo available to try before installing
- **−** Requires API keys set in config.toml; supported LLM providers are not listed
- **−** AI transitions need third-party video generation services, which the README calls costly
- **−** Default open-source fonts and music are basic; better results need a custom asset library
- **−** Setup needs Conda, downloaded model and resource archives, and a separately started MCP server

<sub>Docker · Needs Python 3.11+, FFmpeg, MoviePy, LangChain, Conda, third-party LLM API keys, third-party AIGC video service (AI transitions) · port 8005 · [Repo](https://github.com/fireredteam/firered-openstoryline) · [▶️ Demo ↗](https://fireredteam-firered-openstoryline.hf.space/) · [🌐 Site ↗](https://fireredteam.github.io/demos/firered_openstoryline/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/firered-openstoryline/)</sub>

<a name="evomap-autoresearch"></a>
### #&#8288;158 [evomap/autoresearch](https://github.com/evomap/autoresearch) <sub>score [37](../README.md#-how-we-rank "Score 37/100. Adoption: known (30) · Freshness: active (93) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.2k · Apache-2.0 · Sep 2026</sub>

**Agent workflow that turns research ideas into reviewed ML experiment evidence.**

AutoResearch is a Python pipeline for ML research. It collects recent papers and community signals, combines them with a local Markdown knowledge base, and has three or more distinct models generate and cross-review ideas and experiment plans. Execution runs through the Claude Code CLI in ar-runtime/, writing plans, code, logs, critic reports and blind reviews to disk so runs can resume or be taken over.

- **+** Requires at least three distinct models for idea generation and cross-review, not self-approval
- **+** State, queue, logs and decisions persist on disk, so interrupted runs resume
- **+** Pilot stage can stop a run and keep negative results
- **+** Model endpoints set in one JSON file; preflight script checks them live
- **−** Execution is labeled Alpha and runs Claude Code with --dangerously-skip-permissions
- **−** Needs Claude Code CLI, Bun 1.3+, Node.js and the Ralph Loop plugin
- **−** Targets Linux or SSH machines; real experiments need your own GPU, data and disk
- **−** Idea generation makes many paid API calls across several models

<sub>GPU optional · Needs Python 3.10+, Claude Code CLI, Bun 1.3+, Node.js, Ralph Loop plugin, Conda (suggested), GPT Researcher (optional), Tavily API (optional) · Models: Any compatible API endpoints (Gemini, GPT, Claude as examples), At least 3 distinct models for ideator role · [Repo](https://github.com/evomap/autoresearch) · [🌐 Site ↗](https://evomap.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/evomap-autoresearch/)</sub>

<a name="hyper-alpha-arena"></a>
### #&#8288;159 [hyper-alpha-arena](https://github.com/hammergpt/hyper-alpha-arena) <sub>score [35](../README.md#-how-we-rank "Score 35/100. Adoption: niche (12) · Freshness: active (100) · Maintenance: weak (7) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.2k · Apache-2.0 · Nov 2026</sub>

**LLM-driven crypto perpetual trading on Hyperliquid and Binance Futures.**

Runs LLM-based traders that place perpetual futures orders on Hyperliquid (testnet and mainnet) and Binance Futures. It includes 86 built-in quant factors with IC/ICIR scoring, a custom expression engine, market-flow signal triggers (order flow, open interest, funding rate), and a Python Program Trader with backtesting. Helper agents assist with configuration, and Hyper AI is also reachable via Telegram and Discord.

- **+** Hyperliquid testnet allows paper trading before committing real funds
- **+** Two modes: natural-language AI Trader and Python Program Trader with backtesting
- **+** 86 built-in factors plus a 69-function custom expression engine
- **+** Works with any OpenAI-compatible endpoint, including Deepseek, GPT and Claude
- **−** Hosted login service is shut down; auth code still depends on it
- **−** Self-hosted multi-user access needs your own identity and authorization work
- **−** No per-user data isolation; README advises localhost or a private network only
- **−** No tagged releases; updates come from git pull on main

<sub>no GPU · Docker + Compose · Needs Docker, PostgreSQL, Hyperliquid or Binance Futures account, OpenAI-compatible LLM API · Models: Deepseek, OpenAI GPT-5/o1/GPT-4o, Claude via compatible endpoints, Any OpenAI-compatible API · port 8802 · [Repo](https://github.com/hammergpt/hyper-alpha-arena) · [📖 Docs ↗](https://www.akooi.com/docs/) · [🌐 Site ↗](https://www.akooi.com/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/hyper-alpha-arena/)</sub>

<a name="valuecell"></a>
### #&#8288;160 [valuecell](https://github.com/valuecell-ai/valuecell) <sub>score [34](../README.md#-how-we-rank "Score 34/100. Adoption: popular (77) · Freshness: quiet (26) · Maintenance: weak (0) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 11k · Apache-2.0 · Feb 2026</sub>

**Multi-agent platform for stock research and crypto strategy trading.**

ValueCell runs a set of finance-focused agents: DeepResearch for fundamental documents, a Strategy agent that executes crypto trading strategies, and a News agent for scheduled delivery. It ships as a macOS/Windows app or runs from source with start.sh, and connects to several LLM providers and exchanges. API keys and data are stored locally in LanceDB and SQLite.

- **+** Live routing to Binance, Hyperliquid and OKX, each marked tested in the README
- **+** Supports OpenRouter, SiliconFlow, Azure, Google, OpenAI, DeepSeek and OpenAI-compatible endpoints
- **+** Secrets and data stay on the local device, stored in LanceDB and SQLite
- **+** Prebuilt macOS and Windows apps, plus a start.sh/start.ps1 source launcher
- **−** Trading is contract-only; spot is implemented as 1X contracts
- **−** Coinbase, Gate.io, MEXC and Blockchain support is only partially tested
- **−** Agent set is fixed; plugin architecture, SDK and agent registry are still roadmap items
- **−** Depends on external LLM APIs; local model support is not documented

<sub>no GPU · Docker · Needs LLM provider API key, Exchange API credentials (Binance, Hyperliquid, OKX), LanceDB, SQLite · Models: OpenRouter, SiliconFlow, Azure, OpenAI-compatible, Google · port 1420 · [Repo](https://github.com/valuecell-ai/valuecell) · [📖 Docs ↗](https://github.com/ValueCell-ai/valuecell/blob/main/docs/CONFIGURATION_GUIDE.md) · [🌐 Site ↗](https://valuecell.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/valuecell/)</sub>

<a name="aiagents-stock"></a>
### #&#8288;161 [aiagents-stock](https://github.com/oficcejo/aiagents-stock) <sub>score [34](../README.md#-how-we-rank "Score 34/100. Adoption: niche (30) · Freshness: recent (77) · Maintenance: patchy (38) · Agent-ready: none (0) (each out of 100, weighted). Penalty: no license. Click for how we rank.") · ⭐ 2.2k · no license · Oct 2026</sub>

**Streamlit app where AI analyst agents research A-share, HK and US stocks.**

Streamlit app that runs six LLM analyst roles (technical, fundamental, fund flow, risk, sentiment, news) on a stock, then produces a team discussion, a rating and a PDF report. It adds iwencai-based screeners, price alerts via email, DingTalk or Feishu, and optional MiniQMT order placement. Works with any OpenAI-compatible model, defaulting to DeepSeek.

- **+** Covers analysis, screening, monitoring, portfolio schedules and notifications in a single app
- **+** Any OpenAI-compatible model via DEFAULT_MODEL_NAME; optional OrcaRouter gateway
- **+** Data source fallback chain TDX, Tushare, AKShare; Compose file included
- **+** API keys and notifications configurable from a web settings page
- **−** Screeners need an iwencai login cookie and Playwright Chromium
- **−** README and UI are Chinese only; targets Chinese market data and brokers
- **−** No license file detected by tooling, though the README says MIT
- **−** Auto trading needs a locally running MiniQMT client; not investment advice per its disclaimer

<sub>no GPU · Docker + Compose · Needs DeepSeek or OpenAI-compatible API key, Node.js 16+ (pywencai), Playwright Chromium, SQLite, Tushare token (optional), MiniQMT (optional) · Models: DeepSeek, Qwen, GPT-4o, OpenAI-compatible APIs, OrcaRouter · port 8503 · [Repo](https://github.com/oficcejo/aiagents-stock) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/aiagents-stock/)</sub>

<a name="ai-market-maker"></a>
### #&#8288;162 [ai-market-maker](https://github.com/olaxbt/ai-market-maker) <sub>score [34](../README.md#-how-we-rank "Score 34/100. Adoption: niche (29) · Freshness: active (84) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.1k · AGPL-3.0 · Aug 2026</sub>

**LangGraph multi-agent crypto trading stack with a Risk Guard veto.**

Runs specialist LLM trading desks (technical, macro, news, pattern, statistical) through a LangGraph workflow, fuses their signals with weighted math, and sends proposals through a Risk Guard veto before execution on Binance Testnet. It includes a bar-by-bar perp backtester with buy-and-hold benchmarks, pinned historical data with a sha256 manifest, and a Next.js dashboard backed by Postgres.

- **+** Risk Guard has final veto before any trade executes
- **+** Pinned data/ with sha256 manifest allows offline --csv-only backtests
- **+** Every backtest reports Sharpe, Sortino, profit factor and buy-and-hold excess return
- **+** Strategy lives in deploy JSON; .env holds secrets only
- **−** Agentic mode and backtests require an OpenAI or Atlas Cloud API key
- **−** LLM path dependence means backtest re-runs are not bit-identical
- **−** Execution limited to Binance Testnet; Hyperliquid adapter is dry-run only
- **−** TA-Lib C library must be installed separately for CLI use

<sub>no GPU · Docker + Compose · Needs Docker Compose, PostgreSQL, TA-Lib, Binance Testnet API keys, OpenAI or Atlas Cloud API key · Models: OpenAI-compatible API, Atlas Cloud · port 3000 · [Repo](https://github.com/olaxbt/ai-market-maker) · [🌐 Site ↗](https://www.olaxbt.xyz/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/ai-market-maker/)</sub>

<a name="alta"></a>
### #&#8288;163 [alta](https://github.com/kyky2347/alta) <sub>score [33](../README.md#-how-we-rank "Score 33/100. Adoption: niche (5) · Freshness: active (95) · Maintenance: weak (0) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.1k · Apache-2.0 · Sep 2026</sub>

**Multi-agent LLM market research system with simulated and broker execution.**

ALTA runs four specialist LLM Scouts that research market opportunities. Each thesis then goes to independent reviewers, code-based ranking and a strategy desk that compares instruments. Every handoff is saved as a versioned record in PostgreSQL and shown in a React operator console. Execution is either an internal Shadow simulation or a broker API (Tiger, Alpaca, IBKR, Futu). The README labels it research-only software.

- **+** Reviewers commit assessments independently; code, not an Agent, handles ranking and execution gates
- **+** Evidence, reviews and outcomes are linked records traceable by ID, with event time kept separate
- **+** Shadow mode simulates fills and exits without sending broker orders
- **+** Console in English, Simplified and Traditional Chinese; model assignable per agent role
- **−** Live-account acceptance not established; Longbridge and Schwab connectors are authorization-blocked
- **−** Broker lifecycle limited to one plan per account, long USD stocks/ETFs, whole shares, DAY limits
- **−** Exits are software-managed, so downtime can delay them; stopping ALTA leaves positions open
- **−** Needs Node 22, Python 3.12, uv, Docker and a Rust toolchain; macOS or Linux only

<sub>Needs PostgreSQL, Redis, Docker/OrbStack, Node.js 22+, Python 3.12, uv, Rust toolchain, Codex App Server · Models: Codex App Server sessions, configurable models per agent role · [Repo](https://github.com/kyky2347/alta) · [📖 Docs ↗](https://github.com/kyky2347/ALTA/blob/main/docs/architecture/overview.md) · [🌐 Site ↗](https://alta.silment.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/alta/)</sub>

<a name="agixt"></a>
### #&#8288;164 [agixt](https://github.com/josh-xt/agixt) <sub>score [32](../README.md#-how-we-rank "Score 32/100. Adoption: known (45) · Freshness: recent (61) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.2k · MIT · Jun 2026</sub>

**Python agent platform with 40+ built-in extensions and multi-provider support.**

AGiXT is a Python server that connects agents to OpenAI, Anthropic, Google, Azure and local models, and ships 40+ built-in extensions that let agents act on external services. It installs with pip and starts with `agixt start`, and has Python and TypeScript SDKs plus a separate Interactive UI repository. The README lists OAuth, multi-tenancy, webhooks and WebSockets, but gives no hardware requirements.

- **+** Works with OpenAI, Anthropic, Google, Azure and local models
- **+** 40+ built-in extensions for acting on external services
- **+** Official Python and TypeScript SDKs on PyPI and npm
- **+** Installs with pip install agixt and agixt start
- **−** README gives little architecture detail; setup is deferred to the docs site
- **−** Web UI lives in a separate repository (AGiXT/Interactive)
- **−** Scope spans smart home to crypto trading, so depth per area is unclear
- **−** Enterprise claims (OAuth, multi-tenancy, compliance) are not detailed in the README

<sub>Docker + Compose · Compose runs PostgreSQL, Redis, MinIO · Models: OpenAI, Anthropic, Google, Azure, local models · [Repo](https://github.com/josh-xt/agixt) · [📖 Docs ↗](https://docs.agixt.com) · [🌐 Site ↗](https://agixt.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/agixt/)</sub>

<a name="karpathy"></a>
### #&#8288;165 [karpathy](https://github.com/k-dense-ai/karpathy) <sub>score [31](../README.md#-how-we-rank "Score 31/100. Adoption: niche (21) · Freshness: active (83) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.6k · MIT · Aug 2026</sub>

**ML engineer agent that trains models in a local sandbox using Agent Skills.**

Runs an agent built on the Claude Agent SDK and Google ADK that writes and runs ML training code inside a local sandbox directory. Setup creates a Python virtualenv with PyTorch, transformers and scikit-learn, and loads skills from the Scientific Agent Skills collection. You drive it from the ADK web interface and collect outputs from the sandbox folder.

- **+** start.py builds the sandbox, ML virtualenv and skills in one step
- **+** Reuses the open Agent Skills standard via Scientific Agent Skills (130+ skills)
- **+** Outputs land in a plain sandbox directory you can inspect while the agent works
- **+** MIT licensed, small Python codebase
- **−** Requires an authenticated Claude Code install plus an OpenRouter API key
- **−** Sandbox is a local directory; Modal compute integration is only listed as upcoming
- **−** Datasets and scripts must be copied into the sandbox by hand
- **−** README calls it a simple demo; fuller capabilities point to the paid K-Dense service

<sub>Needs Python 3.13+, uv, Claude Code, OpenRouter API key, Google ADK · Models: OpenRouter models via AGENT_MODEL · port 8000 · [Repo](https://github.com/k-dense-ai/karpathy) · [🌐 Site ↗](https://www.k-dense.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/karpathy/)</sub>

<a name="app-platform"></a>
### #&#8288;166 [app-platform](https://github.com/modelengine-group/app-platform) <sub>score [31](../README.md#-how-we-rank "Score 31/100. Adoption: niche (18) · Freshness: active (86) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.5k · MIT · Sep 2026</sub>

**Low-code visual builder for LLM apps and agent flows, on a Java backend.**

AppPlatform is a low-code environment for building, debugging and publishing LLM applications through a graphical flow editor. The backend is Java 17 on the FIT plugin framework with Waterflow for flow execution, and the frontend is React with the Elsa graph engine. It also includes an app store where apps, functions, RAG and agents are shared as tools, plus JSON-Schema-driven smart forms.

- **+** Visual flow editor supports chaining several models in one application
- **+** Plugin-based backend; operators can be written in Java or Python
- **+** Store exposes apps, RAG and agents as reusable tools for agent scheduling
- **+** Docker Compose deploy script serves the UI on port 8001 in about 3 minutes
- **−** No authentication on plugin upload; README warns against exposing it to untrusted users
- **−** README and docs are mainly in Chinese; the docs section is marked incomplete
- **−** Source build is heavy: needs FIT 3.5.5 built separately, plus manual plugin copying
- **−** Linux database setup for source builds is listed as planned, only Windows is documented

<sub>RAM ≥ 4 GB · no GPU · Compose · Needs Docker, Docker Compose, PostgreSQL >= 14, JDK 17, Node 20, Maven 3.8.8+ · Models: External LLMs via configured model name, base URL and API key · port 8001 · [Repo](https://github.com/modelengine-group/app-platform) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/app-platform/)</sub>

<a name="comfyui-llm-party"></a>
### #&#8288;167 [comfyui_llm_party](https://github.com/heshengtao/comfyui_llm_party) <sub>score [26](../README.md#-how-we-rank "Score 26/100. Adoption: known (34) · Freshness: recent (53) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.4k · AGPL-3.0 · Jul 2026</sub>

**ComfyUI custom nodes for building LLM agent workflows alongside image pipelines.**

A ComfyUI custom node pack that adds LLM nodes: API and local model loaders, tool calling, MCP, RAG/GraphRAG, and agent-to-agent interaction patterns. It lets LLM steps such as prompt generation sit in the same graph as Stable Diffusion image workflows. It can also connect to QQ, Feishu and Discord, and the README ships example workflows for each loader type.

- **+** Mixes LLM nodes and image generation in one ComfyUI graph, e.g. VLM-written SD prompts
- **+** Covers OpenAI-format APIs, ollama, llama.cpp, aisuite, local transformers and GGUF models
- **+** Includes MCP tool node, RAG/GraphRAG, and QQ, Feishu and Discord integrations
- **+** Many example workflow JSON files for each loader type
- **−** Requires an existing ComfyUI install, or the Windows-only portable package
- **−** Last tagged release is 2025-01-15; README documents mostly older model support
- **−** Dependency conflicts are likely; README offers a requirements_fixed.txt fallback
- **−** AGPL-3.0 license restricts closed-source network use

<sub>GPU optional · Needs ComfyUI, ComfyUI-Manager, Python pip requirements, llama-cpp-python (for GGUF), ollama (optional) · Models: OpenAI-compatible APIs, ollama, llama.cpp, Azure OpenAI, aisuite (Claude, AWS, Vertex, Hugging Face) · [Repo](https://github.com/heshengtao/comfyui_llm_party) · [📖 Docs ↗](https://github.com/heshengtao/Let-LLM-party) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/comfyui-llm-party/)</sub>

<a name="instill-core"></a>
### #&#8288;168 [instill-core](https://github.com/instill-ai/instill-core) <sub>score [26](../README.md#-how-we-rank "Score 26/100. Adoption: known (32) · Freshness: slowing (43) · Maintenance: weak (0) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.3k · custom license · May 2026</sub>

**Self-hosted platform for AI pipelines, document ingestion and model deployment.**

Instill Core bundles four parts: Pipeline (AI-first APIs and workflows built from components), Component (connectors used as pipeline steps), Artifact (turns documents, images, audio and video into AI-ready formats) and Model (deploy and monitor models). It runs through Docker Compose via `make run`, with a web UI on port 3000, and has a CLI plus Python and TypeScript SDKs.

- **+** Pipelines, data ingestion and model hosting come in one stack
- **+** Start with `make run` using prebuilt images and Docker Compose
- **+** Python and TypeScript SDKs, a CLI and an API reference are available
- **+** Cookbook notebooks cover PDF-to-Markdown, structured LLM output and segmentation
- **−** License is reported as NOASSERTION, so terms need checking in the LICENSE file
- **−** Last release (2025-10-14) is older than the latest commit
- **−** README gives no hardware sizing or list of supported model formats
- **−** Many services to run, so a heavier footprint than a single-purpose tool

<sub>GPU optional · Docker + Compose · Needs Docker Engine v25+, Docker Compose v2+, yq (Windows via WSL2) · port 3000 · [Repo](https://github.com/instill-ai/instill-core) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/instill-core/)</sub>

<a name="auto-deep-researcher-24x7"></a>
### #&#8288;169 [auto-deep-researcher-24x7](https://github.com/xiangyue-zhang/auto-deep-researcher-24x7) <sub>score [26](../README.md#-how-we-rank "Score 26/100. Adoption: niche (7) · Freshness: recent (56) · Maintenance: weak (0) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.1k · Apache-2.0 · Jun 2026</sub>

**Agent that edits, launches and monitors deep learning training runs unattended.**

Runs a think, execute, reflect loop driven by a PROJECT_BRIEF.md: it edits training code, launches jobs on NVIDIA GPUs locally, over SSH or on Slurm, and waits on process checks without LLM calls. It uses Anthropic- or OpenAI-compatible APIs (with DeepSeek, Qwen, Kimi and GLM presets) or the Claude/Codex CLIs, and keeps an experiment ledger and a small memory log.

- **+** Monitoring during training uses process checks and log reads, with no LLM calls
- **+** Local, SSH and Slurm backends; Slurm reports real terminal job states via sacct
- **+** Crash-safe experiment ledger and DEAD_ENDS.md/INSIGHTS.md journals feed back into planning
- **+** Human control via PROJECT_BRIEF.md and HUMAN_DIRECTIVE.md; optional hourly cycle cap
- **−** Requires an NVIDIA GPU and an LLM API key or Claude/Codex CLI
- **−** Cost and uptime figures (~$0.08 per 24h, 30+ days) are self-reported, not benchmarked
- **−** No Docker or compose setup; installs with pip and a custom install.py
- **−** Narrow to experiment ops; not a general agent builder

<sub>GPU required · Needs Python 3.10+, NVIDIA GPU, Anthropic or OpenAI-compatible API key, or Claude Code/Codex CLI, Optional: Slurm cluster, SSH host, Obsidian vault · Models: Anthropic Claude, OpenAI-compatible APIs, DeepSeek, Qwen, Kimi · [Repo](https://github.com/xiangyue-zhang/auto-deep-researcher-24x7) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/auto-deep-researcher-24x7/)</sub>

<a name="claw-empire"></a>
### #&#8288;170 [claw-empire](https://github.com/greensheep01201/claw-empire) <sub>score [20](../README.md#-how-we-rank "Score 20/100. Adoption: niche (19) · Freshness: slowing (39) · Maintenance: weak (0) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.5k · Apache-2.0 · Mar 2026</sub>

**Pixel-art office dashboard that runs coding-agent CLIs as a virtual company.**

Claw-Empire is a Node/TypeScript web app that treats CLI, OAuth and API-backed coding agents (Claude Code, Codex CLI, Gemini CLI, OpenCode, Kimi Code, Antigravity) as employees in a simulated company. Tasks move through a Kanban board, agents work in isolated git worktrees merged on approval, and state lives in local SQLite. The CEO can also send `$` directives from messengers such as Telegram, Discord and Slack.

- **+** Agents work in isolated git worktrees, merged only on CEO approval
- **+** Mixes CLI, OAuth and API providers (OpenAI, Anthropic, Ollama, OpenRouter, Groq) in one dashboard
- **+** Embedded SQLite, no external database; data stays on the local machine
- **+** Six office packs (development, report, novel, video_preprod, etc.) with their own workflows
- **−** Depends on separately installed and authenticated agent CLIs or API keys
- **−** Company and office metaphor adds overhead for plain task automation
- **−** Requires Node.js 22+ and pnpm; install uses git submodules and a setup script
- **−** Messenger and OpenClaw integration needs webhook secrets configured in .env

<sub>no GPU · Docker + Compose · Needs Node.js 22+, pnpm, git, Agent CLIs or LLM API keys · Models: Claude Code, Codex CLI, Gemini CLI, OpenCode, Kimi Code · port 8790 · [Repo](https://github.com/greensheep01201/claw-empire) · [📖 Docs ↗](https://github.com/GreenSheep01201/claw-empire/blob/main/docs/api.md) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/claw-empire/)</sub>

<a name="nof0"></a>
### #&#8288;171 [nof0](https://github.com/wquguru/nof0) <sub>score [9](../README.md#-how-we-rank "Score 9/100. Adoption: known (39) · Freshness: quiet (0) · Maintenance: weak (25) · Agent-ready: none (0) (each out of 100, weighted). Penalty: no license. Click for how we rank.") · ⭐ 2.8k · no license · Dec 2025</sub>

**Dashboard and backend for pitting LLM trading agents against each other on crypto.**

NOF0 is an open reimplementation of nof1.ai's Alpha Arena: multiple LLM agents each start with $10,000 and trade crypto, with PnL shown on a live dashboard. The Next.js frontend runs standalone and covers equity curves, positions, trades, model chat and a leaderboard. The Go-Zero backend and trading engine are partly finished (README states 70% and 80%), and backend startup instructions are not yet written.

- **+** Frontend runs on its own with npm, no backend needed
- **+** Includes a script to snapshot nof1.ai API data to local JSON
- **+** Separate Go packages for LLM providers, exchange, market data and prompts
- **+** MIT license stated in README
- **−** Backend marked unfinished; startup section says not yet developed
- **−** Trading engine stated at 80% and still being stabilized
- **−** No release published; license not detected by repo tooling
- **−** Built for live trading with real funds, not backtesting

<sub>no GPU · Needs Node.js, Go, Hyperliquid, ZenMux · Models: ZenMux LLM routing · port 3000 · [Repo](https://github.com/wquguru/nof0) · [📖 Docs ↗](https://wquguru.gitbook.io/nof0) · [🌐 Site ↗](https://nof1.ai/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/nof0/)</sub>

<a name="videochat"></a>
### #&#8288;172 [videochat](https://github.com/henry-23/videochat) <sub>score [5](../README.md#-how-we-rank "Score 5/100. Adoption: niche (16) · Freshness: quiet (0) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.3k · MIT · Dec 2025</sub>

**Real-time talking-head digital human with voice chat, via cascaded or end-to-end pipeline.**

Gradio demo of a voice-interactive digital human. It runs either a cascaded pipeline (FunASR, Qwen, GPT-SoVITS/CosyVoice/edge-tts, MuseTalk) or an end-to-end GLM-4-Voice pipeline into MuseTalk for lip-synced video. Avatars can be added from a recorded video, and voices can be cloned from a 3-10 s reference clip.

- **+** Two pipelines: cascaded (~8 GB VRAM, ~3 s first packet) or end-to-end GLM-4-Voice (~20 GB)
- **+** LLM and TTS can use DashScope APIs, local Qwen/vLLM, or free edge-tts
- **+** Custom avatars from a video file and voice cloning from 3-10 s reference audio
- **+** A cascade_only branch drops the end-to-end dependencies
- **−** Latency figures are measured on a single A100; other GPUs unknown
- **−** Manual weight downloads and code edits are needed to switch LLM or TTS backends
- **−** Video stream playback stutters, which the README attributes to Gradio
- **−** No Docker or release; pinned to Ubuntu 22.04, Python 3.10, CUDA 12.2

<sub>GPU required · Needs Gradio, FunASR, MuseTalk, GPT-SoVITS, CosyVoice, GLM-4-Voice, Alibaba DashScope API (optional), vLLM (optional), Git LFS · Models: Qwen, GLM-4-Voice, GPT-SoVITS, CosyVoice, edge-tts · [Repo](https://github.com/henry-23/videochat) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/videochat/)</sub>

<a name="asi-arch"></a>
### #&#8288;173 [asi-arch](https://github.com/gair-nlp/asi-arch) <sub>score [3](../README.md#-how-we-rank "Score 3/100. Adoption: niche (10) · Freshness: quiet (0) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.2k · Apache-2.0 · Dec 2025</sub>

**Multi-agent pipeline that proposes and tests new linear attention architectures.**

Research code for the ASI-Arch paper. An LLM-driven loop samples a parent architecture from MongoDB, evolves it into a new design, trains and benchmarks it, then analyzes the results. A RAG service over paper summaries guides the agents, and the authors report 106 discovered linear attention architectures.

- **+** Full loop in one repo: planner, code checker, trainer, debugger and analyzer agents
- **+** MongoDB stores lineage and results; FAISS supports deduplication of new ideas
- **+** Includes a cognition corpus of paper summaries served through a RAG API
- **+** Builds on FLAME, lm-evaluation-harness and Flash Linear Attention
- **−** Narrow scope: searches linear attention designs, not a general agent builder
- **−** Needs MongoDB, OpenSearch, two API servers and the pipeline running together
- **−** README does not name the LLM provider or required API keys
- **−** No tagged release; README still lists the paper as coming soon

<sub>RAM ≥ 16 GB · GPU required · Needs MongoDB 4.4+, OpenSearch, Docker Compose, PyTorch 2.4.0 (CUDA 12.4), FAISS, Python 3.8+ · Models: linear attention architectures · [Repo](https://github.com/gair-nlp/asi-arch) · [🌐 Site ↗](https://gair-nlp.github.io/ASI-Arch/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/asi-arch/)</sub>

<a name="pixelle-mcp"></a>
### #&#8288;174 [pixelle-mcp](https://github.com/ath-maas/pixelle-mcp) <sub>score [2](../README.md#-how-we-rank "Score 2/100. Adoption: niche (6) · Freshness: quiet (0) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.1k · MIT · Dec 2025</sub>

**Turns ComfyUI workflows into MCP tools for image, video and audio generation.**

Pixelle MCP is a single Python app that exposes an MCP endpoint, a Chainlit chat UI and a file service. ComfyUI workflows exported in API format become MCP tools, with parameters declared through a node-title syntax. Workflows run on a local ComfyUI or on RunningHub cloud, and LLMs are reached through LiteLLM.

- **+** Each ComfyUI API-format workflow becomes an MCP tool without writing code
- **+** Works with any MCP client, such as Cursor or Claude Desktop
- **+** RunningHub mode runs workflows without a local GPU or ComfyUI install
- **+** Installs via uvx, pip or docker compose, with a first-run configuration wizard
- **−** Parameter definitions rely on a custom DSL in ComfyUI node titles
- **−** Workflows must be tested in ComfyUI first, or execution fails
- **−** Default web login is dev/dev and must be changed after startup
- **−** No tagged release; last commit was 2025-12-17

<sub>GPU optional · Docker + Compose · Needs ComfyUI or RunningHub account, LLM provider (OpenAI, Ollama, etc.), uv · Models: OpenAI, Ollama, Gemini, DeepSeek, Claude · port 9004 · [Repo](https://github.com/ath-maas/pixelle-mcp) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/pixelle-mcp/)</sub>

<a name="gabber"></a>
### #&#8288;175 [gabber](https://github.com/gabber-dev/gabber) <sub>score [2](../README.md#-how-we-rank "Score 2/100. Adoption: niche (6) · Freshness: quiet (0) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.1k · custom license · Dec 2025</sub>

**Graph-based engine for real-time voice, video and text AI apps.**

Gabber runs node-graph apps that process simultaneous media streams (voice, text, video) from multiple participants, with LiveKit handling WebRTC. It ships a Next.js editor on port 3000, an engine service, and a local repository service on port 8001 that stores apps in a .gabber directory. It includes state machines, subgraphs, and JS, React and Python SDKs.

- **+** Typed pads connect nodes, and outputs stream to downstream nodes in real time
- **+** Secrets live in a separate .secret file, so shared graphs do not leak keys
- **+** JavaScript, React and Python SDKs are available, under Apache 2.0
- **+** Supports a LocalLLM node with llama.cpp (macOS) or vLLM (Linux) launch scripts
- **−** Sustainable Use License plus an Enterprise License; not OSI open source
- **−** Needs LiveKit and uv installed for the non-Docker path
- **−** Unity, iOS, Android, React Native and Flutter SDKs are not yet released
- **−** No tagged release; roadmap items like SIP and Zoom nodes are not built

<sub>GPU optional · Compose · Needs LiveKit, uv, llama.cpp, vLLM, Docker Compose · Models: OpenAI-compatible LLM APIs, Local LLMs via llama.cpp, Local LLMs via vLLM, Qwen Omni 7B · port 3000 · [Repo](https://github.com/gabber-dev/gabber) · [🌐 Site ↗](https://gabber.dev) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/gabber/)</sub>

<sub>Written from each project README and checked facts; see [how this works](../README.md#-how-this-works). Wrong? [Tell us](https://github.com/archestack/best-of-ai/issues/new/choose).</sub>
