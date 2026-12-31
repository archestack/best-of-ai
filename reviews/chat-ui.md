# 💬 Chat UIs reviews · Best of Open-Source AI

Web front-ends for local or API models, usually with user accounts, chat history and file upload. Back to the [leaderboard](../README.md#-chat-uis).

<sub>🌐 Also on the web: [Chat UIs on archestack.com](https://archestack.com/best-of-ai/chat-ui/), each project on its own page.</sub>

<a name="onyx"></a>
### 🥇 [Onyx](https://github.com/onyx-dot-app/onyx) <sub>score [90](../README.md#-how-we-rank "Score 90/100. Adoption: widely used (88) · Freshness: active (100) · Maintenance: healthy (85) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 34k · custom license · Dec 2026</sub>

**Team knowledge search and chat that indexes 50+ connected apps with permissions.**

Onyx indexes content from 50+ applications along with metadata and permissions, then serves it through a chat UI with agentic RAG, deep research, custom agents, web search, MCP actions and a code sandbox. It works with self-hosted and hosted LLM providers such as Ollama, vLLM, LiteLLM, OpenAI, Anthropic and Gemini. A Lite mode runs the chat and agents without document indexing.

- **+** Indexes 50+ connectors with source permissions, so answers respect existing access controls
- **+** Hybrid vector and keyword index plus a retrieval-tuned agent for search
- **+** Works with Ollama, vLLM, LiteLLM and major hosted LLM providers
- **+** Exposes an MCP server, Slack and Discord bots, Chrome extension and embeddable widget
- **−** Standard mode needs a multi-service stack: index, workers, Redis, MinIO and model inference servers
- **−** SSO, SCIM, RBAC and analytics are in the Enterprise Edition
- **−** Lite mode cannot index documents
- **−** License detected as NOASSERTION; README claims MIT for Community Edition only

<sub>GPU optional · Docker + Compose · Needs Redis, MinIO, vector and keyword index, Docker or Kubernetes · Models: Ollama, vLLM, LiteLLM, OpenAI, Anthropic · [Repo](https://github.com/onyx-dot-app/onyx) · [▶️ Demo ↗](https://cloud.onyx.app/auth/signup) · [📖 Docs ↗](https://docs.onyx.app/welcome) · [🌐 Site ↗](https://www.onyx.app/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/onyx/)</sub>

<a name="open-webui"></a>
### 🥈 [Open WebUI](https://github.com/open-webui/open-webui) <sub>score [89](../README.md#-how-we-rank "Score 89/100. Adoption: widely used (100) · Freshness: active (100) · Maintenance: healthy (97) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 163k · custom license · Dec 2026</sub>

**Self-hosted web UI for Ollama and OpenAI-compatible models with users and RAG.**

Open WebUI is a self-hosted chat front-end for Ollama and any OpenAI-compatible API, such as vLLM, LMStudio, OpenRouter or Groq. It adds role-based access control, chat history, document RAG with 9 vector database options, web search, voice calls, image generation and a plugin system (Filters, Pipes, Tools, MCP). It installs via pip, Docker or Kubernetes and serves on port 8080 by default.

- **+** Works with Ollama and any OpenAI-compatible endpoint, so local and cloud models mix in one UI
- **+** RBAC, user groups, LDAP, OAuth/SSO and SCIM 2.0 provisioning for multi-user deployments
- **+** RAG with hybrid BM25 plus vector search and 9 vector databases, including ChromaDB, PGVector and Qdrant
- **+** SQLite or PostgreSQL, S3/GCS/Azure storage, Redis and OpenTelemetry for scaled deployments
- **−** Custom license requires preserving Open WebUI branding; not a standard OSS license
- **−** Per-user isolated terminals are in the Enterprise edition only
- **−** Very broad feature set, so the many settings take time to configure
- **−** Does not run models itself; needs Ollama or an API unless using the :ollama image

<sub>GPU optional · Docker + Compose · Needs Ollama or OpenAI-compatible API, Docker (optional), PostgreSQL (optional), Redis (optional) · Models: Ollama, OpenAI-compatible APIs, vLLM, LMStudio, GroqCloud · port 8080 · [Repo](https://github.com/open-webui/open-webui) · [📖 Docs ↗](https://docs.openwebui.com/) · [🌐 Site ↗](https://openwebui.com/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/open-webui/)</sub>

<a name="librechat"></a>
### 🥉 [LibreChat](https://github.com/librechat-ai/librechat) <sub>score [88](../README.md#-how-we-rank "Score 88/100. Adoption: widely used (91) · Freshness: active (100) · Maintenance: healthy (87) · Agent-ready: minimal (45) (each out of 100, weighted). Click for how we rank.") · ⭐ 49k · MIT · Dec 2026</sub>

**Self-hosted multi-provider chat UI with agents, MCP tools and multi-user auth.**

LibreChat is a ChatGPT-style web interface that connects to Anthropic, OpenAI, Azure, Google, AWS Bedrock, Ollama and any OpenAI-compatible endpoint. It adds multi-user login (OAuth2, LDAP, email), conversation search and branching, no-code agents with MCP tools, a sandboxed code interpreter, artifacts and web search. An admin panel manages users, roles and settings.

- **+** Many providers in one UI, plus custom OpenAI-compatible endpoints without a proxy
- **+** Multi-user auth via OAuth2, LDAP and email, with admin panel and token spend tools
- **+** Agents with MCP servers, Skills, subagents, file search and code execution
- **+** Resumable streams and Redis support for horizontally scaled deployments
- **−** Large feature surface; the README lists many components to configure and operate
- **−** Some features, such as attached code workspaces, are marked highly experimental
- **−** Code interpreter relies on a separate ClickHouse/code-interpreter service
- **−** README gives no RAM or hardware requirements and no default port

<sub>no GPU · Docker + Compose · Needs Docker Compose (optional), Redis (for scaled deployments), ClickHouse/code-interpreter (for code execution), LibreChat RAG API (for file chat) · Models: Anthropic, OpenAI, Azure OpenAI, Google, Vertex AI · [Repo](https://github.com/librechat-ai/librechat) · [📖 Docs ↗](https://www.librechat.ai/docs) · [🌐 Site ↗](https://librechat.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/librechat/)</sub>

<a name="assistant-ui"></a>
### #&#8288;4 [assistant-ui](https://github.com/assistant-ui/assistant-ui) <sub>score [88](../README.md#-how-we-rank "Score 88/100. Adoption: popular (79) · Freshness: active (100) · Maintenance: healthy (99) · Agent-ready: minimal (45) (each out of 100, weighted). Click for how we rank.") · ⭐ 14k · MIT · Dec 2026</sub>

**React library of chat UI primitives for building AI chat interfaces.**

assistant-ui is a TypeScript/React library that provides composable chat primitives (Thread, Message, Composer, ThreadList, ActionBar) and an optional shadcn/ui-based starter that a CLI copies into your project. It connects to backends through runtime adapters for the Vercel AI SDK, LangGraph, AG-UI, A2A, Google ADK and custom data-stream endpoints. It handles streaming, attachments, tool-call rendering and inline human approval in the UI.

- **+** Unstyled primitives let you build custom chat layouts instead of one fixed component
- **+** Runtime adapters for AI SDK, LangGraph, AG-UI, A2A, Google ADK and custom backends
- **+** Renders tool calls as React components with inline human approval
- **+** CLI scaffolds a Next.js app or adds components to an existing project
- **−** Frontend only: you supply the model backend and API routes yourself
- **−** React and TypeScript only; no other UI framework is listed
- **−** Managed thread history and file storage need the separate Assistant Cloud service
- **−** Not a ready-to-run chat app with user accounts

<sub>no GPU · Needs Node.js, React, Vercel AI SDK (default runtime), Assistant Cloud (optional) · Models: OpenAI, Anthropic, Google Gemini, Mistral, Perplexity · [Repo](https://github.com/assistant-ui/assistant-ui) · [📖 Docs ↗](https://www.assistant-ui.com/docs) · [🌐 Site ↗](https://www.assistant-ui.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/assistant-ui/)</sub>

<a name="lobehub"></a>
### #&#8288;5 [LobeHub](https://github.com/lobehub/lobehub) <sub>score [87](../README.md#-how-we-rank "Score 87/100. Adoption: widely used (96) · Freshness: active (100) · Maintenance: fair (78) · Agent-ready: minimal (45) (each out of 100, weighted). Click for how we rank.") · ⭐ 87k · custom license · Dec 2026</sub>

**Multi-agent chat workspace connected to team IM apps and 40+ model providers.**

LobeHub is a TypeScript (Next.js plus Vite SPA) web app for running agents and agent teams that take tasks from chat apps such as Discord, Slack, Telegram and Feishu. It includes memory, a resource library, scheduled tasks and a marketplace of agents, MCP servers and skills, and can bring in external agents like Claude Code and Codex. Self-hosting uses Docker Compose with PostgreSQL, Redis, RustFS, SearXNG and an agent gateway, or Vercel.

- **+** Compose stack bundles Postgres, Redis, file storage and SearXNG search
- **+** Setup guides for 40+ model providers, including local models
- **+** Channels connect agents to Discord, Slack, Telegram, LINE, QQ, WeChat, Feishu, Lark
- **+** Marketplace for agents, MCP servers and SKILL.md skills; agent teams run in several modes
- **−** Self-hosting needs several services; Vercel deploy needs Postgres and S3-compatible storage
- **−** README says the project is under active development
- **−** License is reported as NOASSERTION, so terms need checking in the repo
- **−** README leads with the hosted cloud; self-host sizing is not given

<sub>no GPU · Docker + Compose · Needs PostgreSQL, Redis, RustFS, SearXNG · Models: 40+ providers, local models · port 3210 · [Repo](https://github.com/lobehub/lobehub) · [📖 Docs ↗](https://lobehub.com/docs/usage/start) · [🌐 Site ↗](https://lobehub.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/lobehub/)</sub>

<a name="anything-llm"></a>
### #&#8288;6 [AnythingLLM](https://github.com/mintplex-labs/anything-llm) <sub>score [87](../README.md#-how-we-rank "Score 87/100. Adoption: widely used (93) · Freshness: active (100) · Maintenance: healthy (97) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 70k · MIT · Dec 2026</sub>

**Chat-with-your-documents app with agents, workspaces and multi-user support.**

AnythingLLM ingests documents (PDF, TXT, DOCX and others) into workspaces and answers questions with source citations against a local or hosted LLM. It ships as a desktop app and as a Docker server, built from a React frontend and Node.js server and collector. It also includes a no-code agent builder, MCP compatibility, scheduled tasks and a developer API.

- **+** Supports dozens of LLM providers plus a built-in llama.cpp/Lemonade local engine
- **+** Default LanceDB vector store needs no setup; PGVector, Qdrant, Milvus and others selectable
- **+** Built-in agents, no-code agent flows, MCP support and a developer API
- **+** Ships as desktop app (Mac, Windows, Linux) and as a Docker server
- **−** Multi-user, white-labeling and embeddable chat widget are Docker version only
- **−** Anonymous telemetry is on by default and must be disabled manually
- **−** Three Node services (frontend, server, collector) make running from source heavier
- **−** Speech-to-text is limited to the browser built-in option

<sub>GPU optional · Docker + Compose · Needs Docker (for server install), LLM provider (local or API) · Models: llama.cpp-compatible models, OpenAI, Anthropic, Azure OpenAI, AWS Bedrock · [Repo](https://github.com/mintplex-labs/anything-llm) · [📖 Docs ↗](https://docs.anythingllm.com) · [🌐 Site ↗](https://anythingllm.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/anything-llm/)</sub>

<a name="sillytavern"></a>
### #&#8288;7 [SillyTavern](https://github.com/sillytavern/sillytavern) <sub>score [87](../README.md#-how-we-rank "Score 87/100. Adoption: widely used (89) · Freshness: active (100) · Maintenance: healthy (91) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 37k · AGPL-3.0 · Dec 2026</sub>

**Local chat front end for role-play across many LLM backends.**

SillyTavern is a locally installed Node.js 20+ interface for text-generation LLMs, image generators and TTS, aimed at character and role-play chat. One UI covers KoboldAI/KoboldCpp, Horde, NovelAI, oobabooga, TabbyAPI, OpenAI, OpenRouter, Claude and Mistral, with Visual Novel Mode, AUTOMATIC1111 and ComfyUI image generation, WorldInfo lorebooks and third-party extensions. No hosted service, no tracking.

- **+** Runs on anything that can run Node.js 20; no GPU needed for the UI itself
- **+** Backends: KoboldCpp, Horde, NovelAI, oobabooga, TabbyAPI, OpenAI, OpenRouter, Claude, Mistral
- **+** WorldInfo lorebooks and deep prompt controls for long-form character chat
- **+** No hosted service and no telemetry; 300+ contributors over 3 years
- **−** AGPL-3.0 license
- **−** Single-user local tool; no accounts or team features
- **−** Maintainers describe the learning curve as steep
- **−** Installation and Docker instructions live only on the docs site

<sub>no GPU · Docker + Compose · Models: KoboldAI/KoboldCpp, Horde, NovelAI, oobabooga, TabbyAPI · [Repo](https://github.com/sillytavern/sillytavern) · [📖 Docs ↗](https://docs.sillytavern.app/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/sillytavern/)</sub>

<a name="big-agi"></a>
### #&#8288;8 [big-AGI](https://github.com/enricoros/big-agi) <sub>score [83](../README.md#-how-we-rank "Score 83/100. Adoption: popular (65) · Freshness: active (100) · Maintenance: healthy (90) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 7.2k · MIT · Dec 2026</sub>

**Multi-model chat web app that sends one prompt to several LLMs.**

Big-AGI Open is a TypeScript web chat client for many LLM providers (README claims 20+ services, 500+ models), used with your own API keys. Its main feature is Beam, which sends a prompt to several models and merges the results. It also has personas, web search with citations, image generation, voice calls and a request inspector. Cross-device sync is a paid feature of the hosted big-agi.com.

- **+** Beam and Merge compares several models on one prompt and combines the outputs
- **+** Supports 20+ providers plus local backends such as Ollama, LM Studio and LocalAI
- **+** API keys can be set in the UI or on the backend; no usage charges from the app
- **+** Docker image and Vercel deploy are both documented
- **−** Cross-device Sync is only in the paid Pro tier on big-agi.com
- **−** SSO and shared prompts for teams are not in the open edition
- **−** README is heavy on marketing claims and light on setup details
- **−** Hosted free tier gets improved Beam and new Personas, per the README

<sub>no GPU · Docker + Compose · Needs LLM provider API keys or a local model server · Models: OpenAI, Anthropic, Google Gemini, Ollama, LM Studio · [Repo](https://github.com/enricoros/big-agi) · [▶️ Demo ↗](https://big-agi.com) · [📖 Docs ↗](https://github.com/enricoros/big-AGI/blob/main/docs/README.md) · [🌐 Site ↗](https://big-agi.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/big-agi/)</sub>

<a name="hermes-webui"></a>
### #&#8288;9 [Hermes WebUI](https://github.com/nesquena/hermes-webui) <sub>score [82](../README.md#-how-we-rank "Score 82/100. Adoption: widely used (84) · Freshness: active (100) · Maintenance: fair (79) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 20k · MIT · Dec 2026</sub>

**Browser UI for Hermes Agent with sessions, workspace file browser and profiles.**

Web front-end for Nous Research's Hermes Agent, written in Python with vanilla JS and no build step. It runs the agent in-process from your HERMES_HOME config and provides streaming chat, tool call cards, a session sidebar, a workspace file browser and a settings panel. Intended to be reached over an SSH tunnel; installs through bootstrap.py, start.sh or ctl.sh, with Docker and Nix options.

- **+** No build step or bundler: Python backend plus vanilla JS frontend
- **+** Reuses existing Hermes agent config, models and CLI sessions, which appear in the sidebar
- **+** Workspace file browser with preview, editing, rename and git branch badge
- **+** Install options include bootstrap.py, ctl.sh daemon wrapper, Docker and a Nix flake
- **−** Only a front-end for Hermes Agent; it does not work standalone with other agents
- **−** Native Windows is unsupported by bootstrap; WSL2 or a community guide is needed
- **−** Full agent-loop delegation to an external Hermes gateway is not yet shipped
- **−** Voice input relies on browser Web Speech API unless server transcription is set up

<sub>Docker + Compose · Needs Hermes Agent, Python 3 · Models: OpenAI, Anthropic, Google, DeepSeek, Nous Portal · port 8787 · [Repo](https://github.com/nesquena/hermes-webui) · [📖 Docs ↗](https://github.com/nesquena/hermes-webui/blob/master/docs/onboarding.md) · [🌐 Site ↗](https://get-hermes.ai/setup/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/hermes-webui/)</sub>

<a name="cherry-studio-app"></a>
### #&#8288;10 [cherry-studio-app](https://github.com/cherryhq/cherry-studio-app) <sub>score [81](../README.md#-how-we-rank "Score 81/100. Adoption: known (47) · Freshness: active (100) · Maintenance: healthy (93) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.1k · AGPL-3.0 · Dec 2026</sub>

**Mobile AI chat and agent app for iOS and Android.**

Cherry Studio Mobile is an Expo and React Native app for iOS and Android that connects to multiple AI providers for chat, with streaming Markdown and image or text attachments. It supports agents with their own instructions, default models and tools, extended through plugins and MCP servers, and includes image generation. It can pair with Cherry Studio Desktop to import provider configurations and models. The README marks it as in development.

- **+** Native iOS and Android app with system share sheet and light/dark themes
- **+** Agents with per-agent instructions, default models and tools, plus approval for tool actions
- **+** Supports plugins and MCP servers for extending agents
- **+** Imports provider configs and models from Cherry Studio Desktop
- **−** README marks status as in development
- **−** Needs a custom development client to build; not runnable in Expo Go
- **−** Pairing with Desktop excludes conversation history and remote agent control
- **−** AGPL-3.0 license imposes network copyleft obligations

<sub>no GPU · Needs Node.js 24, pnpm 12.2.1, Expo development client, AI provider account or API key · Models: Multiple AI providers via API, Image generation models, MCP servers · [Repo](https://github.com/cherryhq/cherry-studio-app) · [📖 Docs ↗](https://github.com/CherryHQ/cherry-studio-app/blob/main/docs/README.md) · [🌐 Site ↗](https://cherry-ai.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/cherry-studio-app/)</sub>

<a name="ekko-studio"></a>
### #&#8288;11 [ekko-studio](https://github.com/ekkolearnai/ekko-studio) <sub>score [80](../README.md#-how-we-rank "Score 80/100. Adoption: popular (76) · Freshness: active (100) · Maintenance: healthy (80) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 12k · MIT · Dec 2026</sub>

**Web and desktop console for Hermes and 14 coding-agent CLIs.**

Ekko Studio (formerly Hermes Web UI) is an Electron desktop app and self-hosted web console for Hermes Agent, a built-in Ekko Agent, and 14 coding-agent CLIs such as Claude Code and Codex. It offers streaming chat with SQLite-backed sessions, group chat rooms, a Vue Flow workflow editor with approval gates, a file browser and a web terminal. It installs from a desktop installer, npm or Docker.

- **+** One UI for Hermes plus 14 coding-agent CLIs, shared across chat, group chat and workflows
- **+** Visual workflows with conditions, loops, approval gates, run budgets and execution history
- **+** Multi-profile and multi-user auth; regular admins only see profiles assigned to them
- **+** Ships as desktop app, npm CLI and Docker image; configures 10 messaging platforms
- **−** Coding-agent CLIs must be installed on the backend host; some need manual install
- **−** Default bootstrap login is admin / 123456 until changed after first login
- **−** License is detected as NOASSERTION, so reuse terms need checking in the repo
- **−** Wide scope (kanban, voice, devices, mobile relay) means a large configuration surface

<sub>no GPU · Docker + Compose · Needs Hermes Agent (bundled in desktop and Docker; discovered for npm installs), Node.js/npm, Coding-agent CLIs (optional) · Models: OpenAI-compatible providers, OAuth: OpenAI Codex, Nous Portal, xAI, Claude, GitHub Copilot, Models depend on selected agent runtime · [Repo](https://github.com/ekkolearnai/ekko-studio) · [📖 Docs ↗](https://ekkostudio.xyz/#/docs/getting-started) · [🌐 Site ↗](https://ekkostudio.xyz) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/ekko-studio/)</sub>

<a name="odysseus"></a>
### #&#8288;12 [odysseus](https://github.com/odysseus-dev/odysseus) <sub>score [77](../README.md#-how-we-rank "Score 77/100. Adoption: widely used (98) · Freshness: active (100) · Maintenance: patchy (49) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 97k · AGPL-3.0 · Dec 2026</sub>

**Self-hosted workspace for chat, agents, email, documents and calendar.**

Odysseus is a self-hosted web workspace that combines chat with local or API models, tool-using agents, deep research, a document editor, an IMAP/SMTP email client and a CalDAV-synced calendar. Agents can use MCP, files, shell, skills and memory. It runs through Docker Compose on port 7011 and prints the first admin password to the container logs.

- **+** Covers chat, agents, email, documents, notes, tasks and calendar in one app
- **+** Agents support MCP, shell, files, skills and memory
- **+** Includes blind side-by-side model comparison and a hardware-aware model cookbook
- **+** Official multi-arch image with immutable version-plus-SHA tags for pinning
- **−** Agents have shell and local tool access, so auth must stay enabled
- **−** AGPL-3.0 license limits closed-source network deployments
- **−** No tagged releases; default dev branch gets the newest changes first
- **−** README gives no RAM or GPU requirements

<sub>GPU optional · Docker + Compose · Needs Docker, Docker Compose · Models: local models, API models, MCP · port 7011 · [Repo](https://github.com/odysseus-dev/odysseus) · [▶️ Demo ↗](https://odysseus-dev.github.io/odysseus/) · [📖 Docs ↗](https://github.com/odysseus-dev/odysseus/blob/dev/website/setup.md) · [🌐 Site ↗](https://odysseus-dev.github.io/odysseus/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/odysseus/)</sub>

<a name="page-assist"></a>
### #&#8288;13 [page-assist](https://github.com/n4ze3m/page-assist) <sub>score [77](../README.md#-how-we-rank "Score 77/100. Adoption: popular (68) · Freshness: active (100) · Maintenance: healthy (88) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 8.4k · MIT · Dec 2026</sub>

**Browser extension with a sidebar and web UI for local models.**

Page Assist is a browser extension for Chromium browsers and Firefox that adds a sidebar and a full-tab chat UI for talking to a local model. It connects to Ollama, Chrome AI (Gemini Nano) or any OpenAI-compatible endpoint such as LM Studio or llamafile, and can answer questions about the page you are viewing. Chat data is stored in browser storage.

- **+** Sidebar opens on any page via Ctrl+Shift+Y, with a chat-with-current-page mode
- **+** Works with Ollama, Chrome AI (Gemini Nano) and OpenAI-compatible endpoints
- **+** Data stays in browser storage; only the optional share feature contacts a server
- **+** Published for Chrome, Firefox and Edge stores; supports Brave, Vivaldi, LibreWolf and Zen
- **−** Sidebar and chat-with-webpage do not work in Opera or Arc; only the Web UI does
- **−** You must run a model backend separately; the extension does not include one
- **−** Roadmap lists customization and UI/UX improvements as still open
- **−** No multi-user accounts; history is local to one browser profile

<sub>Needs Ollama or an OpenAI-compatible endpoint, Bun (manual build only) · Models: Ollama, Chrome AI (Gemini Nano), OpenAI-compatible endpoints (LM Studio, llamafile) · [Repo](https://github.com/n4ze3m/page-assist) · [▶️ Demo ↗](https://www.youtube.com/watch?v=8VTjlLGXA4s) · [📖 Docs ↗](https://docs.pageassist.xyz) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/page-assist/)</sub>

<a name="chat-demo"></a>
### #&#8288;14 [chat-demo](https://github.com/deepseek-ai/chat-demo) <sub>score [74](../README.md#-how-we-rank "Score 74/100. Adoption: popular (58) · Freshness: active (100) · Maintenance: healthy (89) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 5.9k · MIT · Nov 2026</sub>

**Static browser chat client for the DeepSeek API, no backend.**

A TypeScript single-page chat app that calls the DeepSeek API directly from the browser, with no application backend. The API key and settings live in localStorage and conversations in IndexedDB. It supports branching conversations, streaming, search and link reading, attachments, voice input, and ZIP history import and export.

- **+** Fully static build; can be opened from dist/index.html with no server
- **+** Message branching, prompt editing and regeneration, with ZIP history import and export
- **+** Markdown with syntax highlighting, KaTeX and Mermaid rendering
- **+** Hosted online copy and prebuilt release archive for trying it without a build
- **−** Needs an API service that supports the DeepSeek-specific search, link reading and title extensions
- **−** API key is kept in browser localStorage, with no server-side protection
- **−** No user accounts; history is local to one browser profile and origin
- **−** Opening via file:// needs an API that allows those cross-origin requests

<sub>no GPU · Needs DeepSeek API or compatible service, Node.js 22.12+ and pnpm (to build) · Models: deepseek-flash (Anthropic-compatible Messages/Files API) · port 8090 · [Repo](https://github.com/deepseek-ai/chat-demo) · [▶️ Demo ↗](https://deepseek-ai.github.io/chat-demo/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/chat-demo/)</sub>

<a name="chatgptbox"></a>
### #&#8288;15 [chatgptbox](https://github.com/chatgptbox-dev/chatgptbox) <sub>score [73](../README.md#-how-we-rank "Score 73/100. Adoption: popular (72) · Freshness: active (100) · Maintenance: fair (62) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 11k · MIT · Dec 2026</sub>

**Browser extension that adds an LLM chat panel and selection tools to any page.**

ChatGPTBox is a JavaScript browser extension that opens a chat dialog on any page (Ctrl+B), summarizes pages from the right-click menu, and adds selection tools for translation, polishing and code explanation. It connects to ChatGPT web APIs, GPT-3.5/4, Claude, Moonshot, Azure and self-hosted endpoints, and reaches Ollama, LiteLLM or OpenRouter through its Custom Model mode.

- **+** Installs on Chrome, Edge, Firefox, Safari and Android
- **+** Site integrations for search engines, Reddit, YouTube, GitHub, GitLab, StackOverflow, Zhihu and Bilibili
- **+** Custom Model mode works with OpenAI-compatible backends such as Ollama
- **+** Sends prompts only when an AI feature is triggered; few fetch calls to audit
- **−** Does not run models itself; needs an external API or local server
- **−** No user accounts or server-side chat history; it is a client-side extension
- **−** Other providers need a proxy such as LiteLLM or one-api to use Custom Model
- **−** Safari and Android installs follow manual steps on the wiki

<sub>no GPU · Needs Browser (Chrome, Edge, Firefox, Safari or Android), LLM API key or endpoint · Models: ChatGPT web API, GPT-3.5, GPT-4, Claude, New Bing · [Repo](https://github.com/chatgptbox-dev/chatgptbox) · [📖 Docs ↗](https://github.com/ChatGPTBox-dev/chatGPTBox/wiki/Guide) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/chatgptbox/)</sub>

<a name="jupyter-ai"></a>
### #&#8288;16 [jupyter-ai](https://github.com/jupyterlab/jupyter-ai) <sub>score [71](../README.md#-how-we-rank "Score 71/100. Adoption: known (50) · Freshness: active (100) · Maintenance: fair (76) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.5k · BSD-3-Clause · Dec 2026</sub>

**JupyterLab chat extension that connects ACP coding agents to notebooks.**

Jupyter AI adds a chat panel to JupyterLab that talks to external agents over the Agent Client Protocol, including Claude, Codex, GitHub Copilot, Gemini, Goose, Kiro, Mistral Vibe and OpenCode. Agents can read and write files, run terminal commands and edit notebooks through a built-in Jupyter MCP server, with approval prompts before writes and commands. Custom MCP servers and personas can be added.

- **+** Supports many agents via ACP, auto-detected once their dependencies are installed
- **+** Agents must request approval before writing files or running commands
- **+** Drag and drop files or notebook cells into chat as context
- **+** Real-time shared chats between users on the same server
- **−** Does not run models itself; requires installing a separate agent
- **−** Tied to JupyterLab, not usable outside it
- **−** Project is still under incubation in the JupyterLab organization

<sub>Needs JupyterLab, An ACP-compatible agent (e.g. Claude, Codex, Gemini, OpenCode) · Models: Claude, Codex, GitHub Copilot, Gemini, Goose · [Repo](https://github.com/jupyterlab/jupyter-ai) · [📖 Docs ↗](https://jupyter-ai.readthedocs.io/en/stable/getting-started.html) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/jupyter-ai/)</sub>

<a name="synaplan"></a>
### #&#8288;17 [synaplan](https://github.com/metadist/synaplan) <sub>score [70](../README.md#-how-we-rank "Score 70/100. Adoption: niche (26) · Freshness: active (100) · Maintenance: healthy (99) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.8k · Apache-2.0 · Dec 2026</sub>

**Team AI platform that answers on web, WhatsApp, email and Outlook from your files.**

Synaplan is a Symfony and Vue application for chat over your own documents, with the same assistant reachable through a site widget, WhatsApp, email, Outlook, Nextcloud and ownCloud. It mixes local Ollama models with OpenAI, Anthropic, Google, Mistral or EU providers, shows model and price on each answer, and requires human approval before mail or tickets are sent. It also ships an MCP server and client and a plugin system.

- **+** Per-answer model and cost shown in chat
- **+** Same assistant on widget, WhatsApp, email, Outlook and Nextcloud
- **+** Mixes Ollama with OpenAI, Anthropic, Google, Mistral and EU providers
- **+** Apache-2.0 self-hosted edition, said to be the same software as the cloud
- **−** Multi-container stack needing 8 GB RAM; first start takes 5-15 minutes
- **−** README says a plain chat window is faster with Open WebUI or LibreChat
- **−** Desktop app has no installer yet; must be built from source
- **−** Hosted version needs a paid plan or invitation code

<sub>RAM ≥ 8 GB · GPU optional · Compose · Needs Docker Compose v2, MariaDB VECTOR or Qdrant, Redis, Ollama (optional) · Models: Ollama, OpenAI, Anthropic, Google, Mistral · port 5173 · [Repo](https://github.com/metadist/synaplan) · [▶️ Demo ↗](https://web.synaplan.com/) · [📖 Docs ↗](https://docs.synaplan.com/) · [🌐 Site ↗](https://www.synaplan.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/synaplan/)</sub>

<a name="risuai"></a>
### #&#8288;18 [risuai](https://github.com/kwaroran/risuai) <sub>score [68](../README.md#-how-we-rank "Score 68/100. Adoption: niche (29) · Freshness: active (100) · Maintenance: healthy (86) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.9k · GPL-3.0 · Dec 2026</sub>

**Roleplay-oriented chat client for many LLM APIs, with lorebooks and regex scripts.**

Risuai is a Svelte and Tauri chat application for character-based conversations, available as a web app, desktop build and Docker image. It connects to hosted and self-run backends such as OpenAI, Claude, Gemini, DeepInfra, Ooba and OpenRouter. It adds lorebooks, group chats, emotion images, regex output scripts, translation, TTS, plugins and memory compression (HypaMemory, SupaMemory).

- **+** Supports OpenAI, Claude, Gemini, DeepInfra, Ooba and OpenRouter backends
- **+** Lorebooks, group chats and emotion images suit character roleplay
- **+** Regex scripts and plugins let users change output and add providers
- **+** Ships as web app, desktop release and Docker Compose on port 6001
- **−** Focused on character roleplay, not document chat or general team use
- **−** Documentation is a work-in-progress wiki
- **−** No stated multi-user accounts or server-side auth in the README
- **−** Does not run models itself; needs an external API or backend

<sub>no GPU · Docker + Compose · Needs LLM API or backend (OpenAI, Claude, Gemini, Ooba, etc.) · Models: OpenAI, Claude, Gemini, DeepInfra, Ooba · port 6001 · [Repo](https://github.com/kwaroran/risuai) · [▶️ Demo ↗](https://risuai.net) · [📖 Docs ↗](https://github.com/kwaroran/Risuai/wiki) · [🌐 Site ↗](https://risuai.net) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/risuai/)</sub>

<a name="huggingface-chat-ui"></a>
### #&#8288;19 [HuggingChat UI](https://github.com/huggingface/chat-ui) <sub>score [67](../README.md#-how-we-rank "Score 67/100. Adoption: popular (74) · Freshness: active (96) · Maintenance: patchy (37) · Agent-ready: partly (55) (each out of 100, weighted). Click for how we rank.") · ⭐ 11k · Apache-2.0 · Dec 2026</sub>

**SvelteKit chat front-end for OpenAI-compatible APIs, the code behind HuggingChat.**

Chat UI is a SvelteKit web app that talks to any OpenAI-compatible endpoint set through OPENAI_BASE_URL, discovering models from the /models route. It stores chats, users and settings in MongoDB, with an embedded MongoDB fallback for local development. It supports MCP tool calling, an optional local heuristic router ("Omni") that picks models per request, and an experimental ML Intern mode for Hugging Face Hub work.

- **+** Works with any OpenAI-compatible server: llama.cpp, Ollama, OpenRouter, HF router, Poe
- **+** Embedded MongoDB fallback when MONGODB_URL is unset; chat-ui-db image bundles MongoDB
- **+** MCP server support with per-user servers, health check and tool call display
- **+** Same codebase that runs HuggingChat on hf.co/chat
- **−** Only OpenAI-compatible APIs; provider-specific integrations, GGUF discovery and embeddings were removed
- **−** Requires MongoDB 6/7 for history, users and files
- **−** Omni router needs a routes JSON you write yourself; no sample file ships
- **−** Older features live only on the legacy branch

<sub>no GPU · Docker + Compose · Needs MongoDB 6/7 (embedded fallback for dev), OpenAI-compatible API endpoint · Models: OpenAI-compatible API, Hugging Face Inference Providers router, llama.cpp server, Ollama, OpenRouter · port 3000 · [Repo](https://github.com/huggingface/chat-ui) · [▶️ Demo ↗](https://huggingface.co/chat) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/huggingface-chat-ui/)</sub>

<a name="deeix-chat"></a>
### #&#8288;20 [deeix-chat](https://github.com/deeix-ai/deeix-chat) <sub>score [67](../README.md#-how-we-rank "Score 67/100. Adoption: niche (22) · Freshness: active (100) · Maintenance: healthy (100) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.7k · Apache-2.0 · Nov 2026</sub>

**Multi-provider chat platform with model routing, billing, and admin console.**

DEEIX Chat is a Go backend serving a static Next.js chat UI and admin console from one runtime. It routes requests across OpenAI, Anthropic, Google, xAI, OpenRouter and OpenAI-compatible upstreams with priorities, weights and circuit breaking. It adds file RAG, MCP tools, token and per-call billing with Stripe, SSO/OIDC, 2FA and audit logs, on SQLite or PostgreSQL.

- **+** Single Go runtime serves API and frontend; SQLite profile needs only one container
- **+** Route bindings with priority, weights and circuit breaking across several upstream providers
- **+** Built-in billing (Stripe, EPay), usage ledgers, audit logs, roles, SSO/OIDC and TOTP 2FA
- **+** Optional heavy extractors (Tika, Docling, OCR) keep the base deployment light
- **−** SQLite with in-memory cache is single-process only; multi-node needs PostgreSQL and Redis
- **−** Default development config requires local PostgreSQL and Redis
- **−** Aimed at hosted provider APIs; local model runtimes are not mentioned
- **−** Broad scope (billing, payments, admin) adds configuration burden for personal use

<sub>no GPU · Docker + Compose · Needs PostgreSQL + pgvector (optional), Redis (optional), S3-compatible storage (optional), Apache Tika / Docling / OCR (optional) · Models: OpenAI, Anthropic, Google/Gemini, xAI, OpenRouter · port 8080 · [Repo](https://github.com/deeix-ai/deeix-chat) · [📖 Docs ↗](https://deeix.com/docs/deeix-chat/quickstart) · [🌐 Site ↗](https://deeix.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/deeix-chat/)</sub>

<a name="ollama-gui"></a>
### #&#8288;21 [ollama-gui](https://github.com/helgesverre/ollama-gui) <sub>score [67](../README.md#-how-we-rank "Score 67/100. Adoption: niche (11) · Freshness: active (100) · Maintenance: healthy (100) · Agent-ready: minimal (40) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.3k · MIT · Dec 2026</sub>

**Browser chat UI for local Ollama models with versioned replies.**

Ollama GUI is a single-page Vue app that calls the Ollama API directly from the browser, with no backend of its own. Chats are stored in IndexedDB. It supports streaming chat with edit, regenerate and branching, reasoning display for thinking models, image and text attachments, and pulling or deleting models from within the app.

- **+** No backend; chats stay in browser IndexedDB and only reach the Ollama server you set
- **+** Edits and regenerations kept as switchable versions, with branching into new chats
- **+** Shows collapsible reasoning for thinking models such as qwen3, deepseek-r1 and gpt-oss
- **+** Docker image for amd64 and arm64 with nginx proxying /api, so no CORS setup
- **−** Works only with Ollama; no other API providers are listed
- **−** No user accounts; history is per browser origin and not shared across devices
- **−** No document RAG; text files are just added to the message
- **−** Changing origin or port loses history unless exported and imported manually

<sub>GPU optional · Docker + Compose · Needs Ollama · Models: Ollama models, vision models (llava, gemma3), thinking models (qwen3, deepseek-r1, gpt-oss) · port 5173 · [Repo](https://github.com/helgesverre/ollama-gui) · [▶️ Demo ↗](https://ollama-gui.vercel.app) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/ollama-gui/)</sub>

<a name="generative-ai-use-cases"></a>
### #&#8288;22 [generative-ai-use-cases](https://github.com/aws-samples/generative-ai-use-cases) <sub>score [66](../README.md#-how-we-rank "Score 66/100. Adoption: niche (15) · Freshness: active (100) · Maintenance: fair (77) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.4k · MIT-0 · Dec 2026</sub>

**AWS CDK web app with business generative AI use cases on Amazon Bedrock.**

GenU is a web application deployed to your AWS account with CDK. It provides chat, summarization, translation, meeting minutes, image and video generation, voice chat, RAG chat over Bedrock Knowledge Bases, and agents, all backed by Amazon Bedrock. Cognito handles sign-in, with optional SAML, IP restriction and a closed-network VPC mode.

- **+** Many ready-made use cases: chat, minutes, translation, RAG, voice chat, image and video generation
- **+** Per-user token and cost tracking, admin page with CSV export, CloudWatch dashboard
- **+** SAML auth, IP restrictions and closed-network VPC mode for internal rollout
- **+** Use Case Builder and Agent Builder create custom tools without code changes
- **−** Tied to AWS: Bedrock, Cognito and CDK; no local or non-AWS model backends listed
- **−** Deployment takes about 20 minutes and incurs pay-as-you-go AWS costs
- **−** RAG relies on Bedrock Knowledge Bases; Kendra option closed to new customers
- **−** Main branch may hold unreleased changes; deploying a release tag is recommended

<sub>no GPU · Compose · Needs AWS account, Amazon Bedrock, AWS CDK, Amazon Cognito, Node.js/npm · Models: Amazon Bedrock models · [Repo](https://github.com/aws-samples/generative-ai-use-cases) · [📖 Docs ↗](https://aws-samples.github.io/generative-ai-use-cases/index.html) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/generative-ai-use-cases/)</sub>

<a name="chat-ollama"></a>
### #&#8288;23 [chat-ollama](https://github.com/sugarforever/chat-ollama) <sub>score [65](../README.md#-how-we-rank "Score 65/100. Adoption: known (43) · Freshness: active (100) · Maintenance: fair (64) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.5k · custom license · Dec 2026</sub>

**Self-hosted chat app with knowledge bases and MCP tools on SQLite.**

ChatOllama is a SvelteKit/TypeScript chat workspace that runs as one Node.js service with SQLite and local file storage. It talks to any OpenAI-compatible chat and embedding endpoint (Ollama included), supports PDF, Markdown and text knowledge bases with cited answers, and connects stdio or Streamable HTTP MCP servers. Runs continue after the browser closes or the process restarts.

- **+** No separate database or vector service; SQLite and local files hold all data
- **+** Chat and embedding endpoints are configured independently, including Ollama via its OpenAI-compatible API
- **+** Active runs survive browser close and app restart on an intact data volume
- **+** Per-conversation provider/model switching and selectable knowledge bases and MCP servers
- **−** No application login; anyone with network access can use the app and its tools
- **−** MCP tools run without per-call approval
- **−** No OCR; scanned PDFs need external text extraction, 10 MiB per file limit
- **−** Cannot open databases or indexes from the older ChatOllama; no migration or export/import

<sub>no GPU · Docker + Compose · Needs OpenAI-compatible chat endpoint, OpenAI-compatible embedding endpoint (for knowledge bases), Node.js 24.22.2 and pnpm 10.8.1 (non-Docker install) · Models: OpenAI-compatible APIs, Ollama (via /v1), ChatGPT/Claude subscriptions · port 3000 · [Repo](https://github.com/sugarforever/chat-ollama) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/chat-ollama/)</sub>

<a name="hollama"></a>
### #&#8288;24 [hollama](https://github.com/fmaclen/hollama) <sub>score [65](../README.md#-how-we-rank "Score 65/100. Adoption: niche (8) · Freshness: active (100) · Maintenance: healthy (98) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.2k · MIT · Dec 2026</sub>

**Browser-based chat client for Ollama and OpenAI servers.**

Hollama is a TypeScript chat front-end that runs in the browser and connects to Ollama and OpenAI servers, with several servers configurable at once. Sessions are stored locally in the browser and can be imported or exported. It also ships as desktop downloads for macOS, Windows and Linux, and can be self-hosted with Docker.

- **+** Data stays in the browser; no account or server-side database needed
- **+** Multiple Ollama and OpenAI servers, text, vision and reasoning models
- **+** Pulls Ollama models from the UI; renders Markdown, KaTeX, highlighted code
- **+** Public live demo plus desktop builds for macOS, Windows and Linux
- **−** Only Ollama and OpenAI server types are listed as supported
- **−** Browser-local storage means no cross-device history without manual export/import
- **−** No user accounts or multi-user features listed
- **−** Knowledge feature shows in a screenshot but is not described in the README

<sub>no GPU · Docker · Needs Ollama or OpenAI server · Models: Ollama, OpenAI · [Repo](https://github.com/fmaclen/hollama) · [▶️ Demo ↗](https://hollama.fernando.is) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/hollama/)</sub>

<a name="sourceweft"></a>
### #&#8288;25 [sourceweft](https://github.com/sourceweft/sourceweft) <sub>score [62](../README.md#-how-we-rank "Score 62/100. Adoption: niche (1) · Freshness: active (100) · Maintenance: healthy (94) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 792 · custom license · Dec 2026</sub>

**Self-hosted AI workspace with sub-agents, cited knowledge sources and MCP tools.**

SourceWeft is a ChatGPT/NotebookLM-style workstation with a web app and macOS, Windows and Linux desktop clients. Agents and sub-agents use skills, MCP servers, web search and an optional sandbox, and answer from ingested sources with citations. The release bundle runs the web app, API, background jobs, database and file storage, with shared workspaces and roles for teams.

- **+** Ingests PDFs, web pages, YouTube, Notion, Google Drive, GitHub, Jira and Slack, with citations
- **+** Sub-agents, custom skills and MCP servers extend what agents can do
- **+** Web app plus desktop installers for macOS (Apple Silicon), Windows x64 and Linux x64
- **+** Team workspaces with roles and access controls; bring your own provider API keys
- **−** Sandboxed execution needs a separately configured runtime and approval
- **−** Billing UI sits in an enterprise/ directory under a separate license
- **−** Chat and indexing do not work until a model provider or API key is configured
- **−** Desktop builds listed only for Apple Silicon macOS and x64 Windows and Linux

<sub>Docker + Compose · Needs Docker, Model provider or API key · Models: BYOK via supported model providers · port 3000 · README: alternative to ChatGPT, NotebookLM · [Repo](https://github.com/sourceweft/sourceweft) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/sourceweft/)</sub>

<a name="nextchat"></a>
### #&#8288;26 [NextChat](https://github.com/chatgptnextweb/nextchat) <sub>score [61](../README.md#-how-we-rank "Score 61/100. Adoption: widely used (97) · Freshness: recent (72) · Maintenance: patchy (34) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 89k · MIT · Dec 2026</sub>

**Web and desktop chat client for OpenAI, Claude, Gemini and other model APIs.**

NextChat is a Next.js chat front-end that talks to hosted APIs (OpenAI, Azure, Anthropic, Google, DeepSeek, Baidu, ByteDance, Alibaba and others) and to self-hosted backends such as LocalAI and RWKV-Runner. Chat history is stored in the browser, with optional sync via UpStash or WebDAV. It runs as a Vercel or Docker deployment on port 3000 and as a Tauri desktop client, with prompt templates (masks), plugins, artifacts and optional MCP support.

- **+** Supports many providers via env vars, including Azure, Anthropic, Gemini, DeepSeek and SiliconFlow
- **+** Chat data stays in the browser by default; no database required
- **+** Deploys via one-click Vercel or a single Docker container
- **+** Also ships a Tauri desktop client of about 5MB for Linux, Windows and macOS
- **−** Access control is a shared password list (CODE), not per-user accounts
- **−** Admin panel, permissions, knowledge base and auditing are only in the paid Enterprise Edition
- **−** Local knowledge base is unchecked on the roadmap
- **−** Last release is 2025-07-29; README docs partly Chinese-only or marked deprecated

<sub>no GPU · Docker + Compose · Needs OpenAI or other LLM API key, Node.js >= 18, Docker >= 20 (optional), UpStash (optional, chat sync) · Models: OpenAI, Azure OpenAI, Anthropic Claude, Google Gemini, DeepSeek · port 3000 · [Repo](https://github.com/chatgptnextweb/nextchat) · [▶️ Demo ↗](https://app.nextchat.club) · [🌐 Site ↗](https://nextchat.club) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/nextchat/)</sub>

<a name="sqlchat"></a>
### #&#8288;27 [sqlchat](https://github.com/sqlchat/sqlchat) <sub>score [61](../README.md#-how-we-rank "Score 61/100. Adoption: popular (57) · Freshness: active (100) · Maintenance: patchy (34) · Agent-ready: minimal (40) (each out of 100, weighted). Click for how we rank.") · ⭐ 5.9k · MIT · Dec 2026</sub>

**Chat-based SQL client that turns natural language into database queries.**

SQL Chat is a Next.js web app that connects to MySQL, PostgreSQL, MSSQL, TiDB Cloud and OceanBase and lets you query or modify data in natural language through OpenAI models. It can be self-hosted with a single Docker command, and OPENAI_API_ENDPOINT can point at an Ollama endpoint. An optional Postgres database enables accounts, per-user quotas and payment.

- **+** Supports MySQL, PostgreSQL, MSSQL, TiDB Cloud and OceanBase connections
- **+** Runs without its own database for single-user self-hosting
- **+** Configurable OpenAI endpoint, so Ollama can be used instead of OpenAI
- **+** Hosted instance at sqlchat.ai for trying it without setup
- **−** Docker command needs an OpenAI key by default; local models need extra endpoint setup
- **−** Hosted version requires allowing 0.0.0.0 in the database IP whitelist
- **−** Docker example is pinned to linux/amd64
- **−** Accounts, quotas and payment require a separate Postgres instance

<sub>no GPU · Docker · Needs OpenAI API or compatible endpoint, PostgreSQL (optional, for accounts and quotas) · Models: OpenAI API, Ollama (via OPENAI_API_ENDPOINT) · port 3000 · [Repo](https://github.com/sqlchat/sqlchat) · [▶️ Demo ↗](https://sqlchat.ai) · [🌐 Site ↗](https://sqlchat.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/sqlchat/)</sub>

<a name="bedrock-chat"></a>
### #&#8288;28 [bedrock-chat](https://github.com/aws-samples/bedrock-chat) <sub>score [61](../README.md#-how-we-rank "Score 61/100. Adoption: niche (13) · Freshness: active (100) · Maintenance: healthy (89) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.3k · MIT-0 · Dec 2026</sub>

**Multi-user chat app on Amazon Bedrock with RAG bots and agents.**

Bedrock Chat is a React and FastAPI chat application deployed to your AWS account with CDK. It talks to Amazon Bedrock models (Claude, Nova, Mistral, Llama, DeepSeek), lets approved users build custom bots backed by Bedrock Knowledge Bases, share them in a bot store, and publish them as APIs. Agents can call external tools and split tasks into steps.

- **+** Runs entirely on AWS managed services; model calls stay inside AWS via Bedrock
- **+** Cognito auth with WAF IP limits, signup email-domain allowlist and self-signup toggle
- **+** Custom RAG bots can be shared in a bot store or published as standalone APIs
- **+** Multi-tenant mode shares one Knowledge Base across bots, avoiding the 100-per-account limit
- **−** Locked to AWS and Bedrock; no local models or other providers
- **−** No Docker or compose setup; deployment is through CodeBuild or CDK
- **−** Initial deployment takes about 35 minutes
- **−** V2 to V3 upgrade makes existing V2 bots unusable without following the migration guide

<sub>no GPU · Needs AWS account, Amazon Bedrock, Amazon Cognito, DynamoDB, Lambda and API Gateway, CloudFront and S3, OpenSearch Serverless, Bedrock Knowledge Bases · Models: Claude, Amazon Nova, Mistral, DeepSeek R1, Meta Llama · [Repo](https://github.com/aws-samples/bedrock-chat) · [📖 Docs ↗](https://github.com/aws-samples/bedrock-chat/blob/v3/docs/ADMINISTRATOR.md) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/bedrock-chat/)</sub>

<a name="chatgpt-web-midjourney-proxy"></a>
### #&#8288;29 [chatgpt-web-midjourney-proxy](https://github.com/dooy/chatgpt-web-midjourney-proxy) <sub>score [59](../README.md#-how-we-rank "Score 59/100. Adoption: popular (62) · Freshness: active (100) · Maintenance: patchy (35) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 6.8k · MIT · Nov 2026</sub>

**Web chat with image, video, and music generation.**

The web interface connects to OpenAI or a custom API endpoint for chat, with image uploads for vision models and support for OpenAI Realtime. It uses backend APIs for Midjourney image editing, Luma video generation from text or images, and Suno music generation with lyric and style controls.

- **+** Accepts a custom API key, base URL, and model list.
- **+** Midjourney controls include inpainting, 1.5× and 2× zoom, and 2× and 4× upscaling.
- **+** Stores images locally in the browser with localForage.
- **−** Midjourney features require a separate Midjourney proxy.
- **−** Vercel deployments lack built-in password protection and Cloudflare R2 uploads.

<sub>Docker + Compose · Needs OpenAI or custom API endpoint, Midjourney proxy for Midjourney features, Suno-API for Suno features, Luma-API for Luma features · Models: gpt-3.5-turbo, gpt-4o, gpt-4-vision-preview, GPTs, Whisper · port 6015 · [Repo](https://github.com/dooy/chatgpt-web-midjourney-proxy) · [▶️ Demo ↗](https://vercel.ddaiai.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/chatgpt-web-midjourney-proxy/)</sub>

<a name="mirrai"></a>
### #&#8288;30 [mirrai](https://github.com/ch1rpys/mirrai) <sub>score [59](../README.md#-how-we-rank "Score 59/100. Adoption: niche (9) · Freshness: active (100) · Maintenance: fair (78) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.2k · MIT · Dec 2026</sub>

**Rebuilds a person's chat persona from uploaded logs, with a built-in goodbye flow.**

Mirrai takes uploaded chat logs and photos, runs a multi-stage distillation pipeline to build a structured persona, and lets you chat with it in a web UI, WeChat (ClawBot) or Feishu. It adds a six-state emotion machine, visible memory recall, a safety layer, and a graduation flow that ends with a farewell letter. Stack is React 19, Express, tRPC and PostgreSQL, with 12 LLM providers including Ollama.

- **+** Supports 12 LLM providers, including Ollama for fully local inference
- **+** Official WeChat ClawBot channel and Feishu long-connection channel, no public IP needed for Feishu
- **+** Ships an eval harness (n-gram likelihood, overlap) plus a deterministic CI fidelity gate
- **+** macOS and Windows installers bundle Node and PostgreSQL; Docker compose also provided
- **−** README and UI are mainly Chinese; full internationalization is still unchecked on the roadmap
- **−** Persona fidelity depends on real chat logs; consent of the person modeled is left to the user
- **−** Source install needs PostgreSQL 14+ and Node 24+, plus Python 3.9+ for the distillation engine
- **−** Phase 4 and 5 roadmap items are described as not yet implemented

<sub>GPU optional · Docker + Compose · Needs PostgreSQL 14+, Node.js 24+, pnpm, Python 3.9+ (optional), Redis (optional) · Models: OpenAI, Claude, DeepSeek, Kimi, Qwen (Tongyi) · port 3000 · [Repo](https://github.com/ch1rpys/mirrai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/mirrai/)</sub>

<a name="aidea"></a>
### #&#8288;31 [aidea](https://github.com/mylxsw/aidea) <sub>score [57](../README.md#-how-we-rank "Score 57/100. Adoption: popular (63) · Freshness: recent (70) · Maintenance: patchy (33) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 6.9k · MIT · Dec 2026</sub>

**Flutter client for chatting with LLMs and generating images.**

AIdea is a Flutter app for mobile, macOS and Windows that gives one interface to several large language models and image generation models. This repo holds the client only; the Go backend lives in aidea-server, with a separate aidea-docker repo. The main branch is v2 and under active development, and the README directs self-hosters to the v1.x branch.

- **+** Single Flutter codebase with screenshots for mobile, macOS and Windows
- **+** Client, Go server and Docker deployment are separate MIT-licensed repos
- **+** Covers both chat and image generation in one app
- **−** Self-hosting needs the separate aidea-server repo and the older v1.x branch
- **−** Default v2 branch is under active development; last release is 2025-02-20
- **−** README gives no list of supported models or providers
- **−** README says Flutter builds often fail as versions change

<sub>Docker · Needs aidea-server (Go backend) · [Repo](https://github.com/mylxsw/aidea) · [📖 Docs ↗](https://github.com/mylxsw/aidea-server/blob/main/docs/deploy.md) · [🌐 Site ↗](https://aidea.aicode.cc) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/aidea/)</sub>

<a name="chathub"></a>
### #&#8288;32 [chathub](https://github.com/chathub-dev/chathub) <sub>score [53](../README.md#-how-we-rank "Score 53/100. Adoption: popular (71) · Freshness: active (100) · Maintenance: weak (7) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 11k · GPL-3.0 · Oct 2026</sub>

**Browser extension that chats with several AI chatbots side by side.**

ChatHub is a Chromium browser extension that puts multiple chatbots in one window so their answers to the same prompt can be compared. It supports ChatGPT and Claude via web app or API, plus Gemini, Grok, DeepSeek, Qianwen and Llama. Conversation history is stored locally, with a prompt library and data export and import.

- **+** Sends one prompt to several chatbots at once for side-by-side comparison
- **+** Conversation history stored locally, with export and import of all data
- **+** Supports both web app and API access for ChatGPT and Claude
- **+** Includes a prompt library and a shortcut to open it from any page
- **−** Chromium browsers only (Chrome, Edge); no other platforms listed
- **−** No self-hosted server, user accounts or Docker image
- **−** Bot list in the README is open-ended and partly unspecified
- **−** No tagged releases; install from the web store or build from source

<sub>no GPU · Needs Chromium-based browser, Node.js with corepack and yarn (build only) · Models: ChatGPT, Gemini, Claude, Grok, DeepSeek · [Repo](https://github.com/chathub-dev/chathub) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/chathub/)</sub>

<a name="better-chatbot"></a>
### #&#8288;33 [better-chatbot](https://github.com/keinsaasforever/better-chatbot) <sub>score [52](../README.md#-how-we-rank "Score 52/100. Adoption: niche (6) · Freshness: active (100) · Maintenance: fair (56) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.2k · MIT · Nov 2026</sub>

**Self-hosted chat UI with agents, MCP tools, workflows and pgvector document search.**

keinsaas Navigator Community Edition (formerly better-chatbot) is a Next.js chat and agent app backed by Postgres with pgvector. It supports @-mentioned agents, skills, a visual workflow builder, MCP servers over HTTP or stdio, scheduled tasks and project document retrieval. Models go through the Vercel AI Gateway by default, or through Ollama, LM Studio and other OpenAI-compatible endpoints.

- **+** Project documents are chunked, embedded and searched in Postgres with pgvector, no external service
- **+** Connects Ollama, LM Studio or any OpenAI-compatible server per account
- **+** Visual workflow editor publishes workflows as tools callable from chat
- **+** MIT licensed with no usage caps or telemetry stated for this edition
- **−** Default model access needs a Vercel AI Gateway key; per-provider keys were removed in 2.0
- **−** Team workspaces, per-member budgets, billing and Slack bot are only in the hosted edition
- **−** Upgrade from 1.x is a one-way migration; backup is required

<sub>no GPU · Docker + Compose · Needs Postgres with pgvector, Vercel AI Gateway (AI_GATEWAY_API_KEY), Supabase (file uploads, optional), Redis (optional), Inngest (optional), E2B (optional), Exa (optional), AssemblyAI (optional), Composio (optional) · Models: Vercel AI Gateway (Anthropic, OpenAI, Google, Mistral, xAI, DeepSeek, Moonshot), Ollama, LM Studio, OpenAI-compatible endpoints, TensorX · port 3000 · [Repo](https://github.com/keinsaasforever/better-chatbot) · [📖 Docs ↗](https://github.com/keinsaasforever/better-chatbot/blob/main/docs/self-hosting.md) · [🌐 Site ↗](https://keinsaas.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/better-chatbot/)</sub>

<a name="geekai"></a>
### #&#8288;34 [geekai](https://github.com/yangjian102621/geekai) <sub>score [51](../README.md#-how-we-rank "Score 51/100. Adoption: popular (52) · Freshness: active (95) · Maintenance: weak (0) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.7k · Apache-2.0 · Sep 2026</sub>

**Multi-user web app for AI chat, image, music and video generation with billing.**

GeekAI is a Go (Gin) backend with a Vue 3 front end that wraps chat models and third-party generation services in one web app. It covers chat with ChatGPT and Claude, image generation through MidJourney, DALL-E and others, Suno music, Luma/KeLing/Veo3 video, and mind maps. It includes user registration, credit top-ups, per-use or subscription billing, and an admin console.

- **+** Chat, image, music, video and mind-map tools in one app
- **+** Built-in user accounts, credit top-ups, and per-use or subscription billing
- **+** Stores output on Qiniu, Aliyun OSS, Tencent COS or Minio
- **+** Separate admin backend; separate desktop and mobile UIs (Element Plus, Vant)
- **−** Generation relies on external services such as MidJourney, Suno and Luma
- **−** Requires MySQL and Redis alongside the Go backend
- **−** Private deployments cannot be upgraded in place; manual upgrade required
- **−** README is Chinese only, with unsourced claims such as an 80% speedup

<sub>Compose · Needs MySQL, Redis, Object storage (Qiniu, Aliyun OSS, Tencent COS or Minio) · Models: ChatGPT, Claude, MidJourney, DALL-E, Nano-Banana · [Repo](https://github.com/yangjian102621/geekai) · [▶️ Demo ↗](https://chat.geekai.me) · [📖 Docs ↗](https://docs.geekai.me) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/geekai/)</sub>

<a name="lollms-webui"></a>
### #&#8288;35 [LoLLMs WebUI](https://github.com/parisneo/lollms-webui) <sub>score [50](../README.md#-how-we-rank "Score 50/100. Adoption: popular (53) · Freshness: recent (70) · Maintenance: patchy (42) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.8k · Apache-2.0 · Dec 2026</sub>

**Web UI for chatting with local and API LLMs, plus image and music generation.**

LoLLMs WebUI is a Python web interface that connects to many LLM backends (GGUF, ExLlamaV2, Hugging Face, Ollama, vLLM, OpenAI, Anthropic, OpenRouter and others) through installable bindings. It adds selectable personalities, local discussion storage, image, video and music generation, and prompt routing across models by cost or speed. The README says the project has minimal support and will be replaced by the newer lollms project.

- **+** Many bindings: GGUF, ExLlamaV2, Hugging Face, Ollama, vLLM, OpenAI, Anthropic, OpenRouter, Gemini, Groq
- **+** Covers text, image, video and music generation in one UI
- **+** Smart routing can pick a model per prompt by cost or speed
- **+** Install via scripts, manual venv or Docker; chats kept in a local database
- **−** Maintainer states minimal support; being replaced by the separate lollms project
- **−** No built-in user authentication; remote use needs a tunnel and headless mode
- **−** Last release is 2024-11-11, though commits continue
- **−** README gives no hardware requirements and no docs link

<sub>GPU optional · Docker + Compose · Needs Python 3.11, git submodules · Models: GGUF/GGML, ExLlamaV2, Hugging Face, Ollama, vLLM · port 9600 · [Repo](https://github.com/parisneo/lollms-webui) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/lollms-webui/)</sub>

<a name="ptero"></a>
### #&#8288;36 [ptero](https://github.com/ptero-ai/ptero) <sub>score [48](../README.md#-how-we-rank "Score 48/100. Adoption: niche (18) · Freshness: active (100) · Maintenance: patchy (41) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.6k · Apache-2.0 · Dec 2026</sub>

**WordPress plugin that embeds a multi-model AI chat interface via shortcode.**

Ptero is a PHP and JavaScript chat front-end that lets users pick between several hosted language models from a dropdown. It also ships as a WordPress plugin, embedded with the [mlp_ai_chat] shortcode. Conversations are kept in the browser, except project chats, which are stored on the server.

- **+** Hosted instance usable without signup or account
- **+** Embeds in any WordPress page with one shortcode
- **+** Model switching in the UI to compare responses
- **+** Project workspaces and file uploads inside chats
- **−** Project chats are stored on the server, which weakens the privacy claim
- **−** README says GPL v2 or later, but detected license is Apache-2.0
- **−** No Docker setup or standalone self-hosting instructions
- **−** Supported models and providers are not listed; no local model support described

<sub>no GPU · Needs WordPress, PHP, hosted model API (ModelRunner, minirouter) · [Repo](https://github.com/ptero-ai/ptero) · [▶️ Demo ↗](https://ptero.pro) · [📖 Docs ↗](https://docs.ptero.pro/) · [🌐 Site ↗](https://ptero.pro) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/ptero/)</sub>

<a name="claraverse"></a>
### #&#8288;37 [ClaraVerse](https://github.com/claraverse-space/claraverse) <sub>score [47](../README.md#-how-we-rank "Score 47/100. Adoption: known (45) · Freshness: active (82) · Maintenance: weak (17) · Agent-ready: minimal (40) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.9k · custom license · Aug 2026</sub>

**Private AI workspace with chat, agent crews, workflows and Telegram.**

ClaraVerse is a Go and React workspace (Docker Compose, port 3000) that auto-detects Ollama and LM Studio and also uses OpenAI, Claude, Gemini or any OpenAI-compatible endpoint. It combines chat with Crew multi-agent teams with human review, a visual workflow builder with 200+ integrations, layered AES-256-GCM encrypted memory, knowledge bases, a Telegram channel and the claracli terminal agent.

- **+** Auto-detects Ollama and LM Studio every 2 minutes and imports their models
- **+** Per-user AES-256-GCM encrypted memory with pinned and decaying recall tiers
- **+** 150+ built-in integrations shared across chat, workflows, crew and routines
- **+** AGPL-3.0 with no branding clause or user cap
- **−** Full stack runs MySQL, MongoDB, Redis, SearXNG, Qdrant and an embeddings sidecar
- **−** Single-container mode cannot use knowledge bases or search_knowledge
- **−** 4 GB RAM minimum, 8 GB recommended
- **−** Conversations live in browser IndexedDB by default; sync is optional

<sub>RAM ≥ 4 GB · Docker + Compose · Needs MySQL, MongoDB, Redis, SearXNG, Qdrant (knowledge bases) · Models: Ollama, LM Studio, llama.cpp, OpenAI, Anthropic · port 3000 · [Repo](https://github.com/claraverse-space/claraverse) · [🌐 Site ↗](https://claraverse.space) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/claraverse/)</sub>

<a name="g0dm0d3"></a>
### #&#8288;38 [g0dm0d3](https://github.com/elder-plinius/g0dm0d3) <sub>score [46](../README.md#-how-we-rank "Score 46/100. Adoption: popular (78) · Freshness: recent (71) · Maintenance: weak (4) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 14k · AGPL-3.0 · Jul 2026</sub>

**Browser chat UI that races many models and scores their responses.**

G0DM0D3 is a single-file HTML chat interface that sends one prompt to many models through OpenRouter, Venice, or a local OpenAI-compatible server (Ollama, LM Studio, llama.cpp, vLLM). It scores the parallel responses on a 100-point composite metric and returns the winner. It also includes a prompt-perturbation engine with 33 techniques and per-query sampling tuning, aimed at red-teaming and refusal research.

- **+** Standalone index.html, no build step or package install
- **+** Chat history stays in browser localStorage; no account system
- **+** Local-only mode excludes OpenRouter and Venice calls and disables telemetry
- **+** Data flows are documented in a per-field privacy table
- **−** App telemetry is on by default and must be disabled in settings
- **−** Chat history has no sync or backup; clearing browser data deletes it
- **−** Optional API server has no PII scrubber for the opt-in public dataset
- **−** Racing up to 60 models multiplies API cost across providers

<sub>GPU optional · Docker + Compose · Needs OpenRouter, Venice, Ollama, Cloudflare Pages (telemetry), Hugging Face (telemetry) · Models: OpenRouter models, Venice models, OpenAI-compatible local servers, Ollama, LM Studio · port 8000 · [Repo](https://github.com/elder-plinius/g0dm0d3) · [▶️ Demo ↗](https://godmod3.ai) · [📖 Docs ↗](https://github.com/elder-plinius/G0DM0D3/blob/main/API.md) · [🌐 Site ↗](https://godmod3.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/g0dm0d3/)</sub>

<a name="chuanhuchatgpt"></a>
### #&#8288;39 [chuanhuchatgpt](https://github.com/gaizhenbiao/chuanhuchatgpt) <sub>score [45](../README.md#-how-we-rank "Score 45/100. Adoption: widely used (81) · Freshness: recent (69) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 15k · GPL-3.0 · Sep 2026</sub>

**Gradio web chat UI for OpenAI, Claude, Gemini, DeepSeek and local LLMs.**

Chuanhu Chat is a Python and Gradio web interface for hosted APIs (OpenAI, Azure OpenAI, Gemini, Claude, DeepSeek, MiniMax and others) and locally loaded models such as ChatGLM, LLaMA and Qwen. It adds saved per-user chat history, file-based Q&A, web search, an AutoGPT-style assistant and GPT-3.5 fine-tuning. Setup is pip install plus a config.json holding API keys.

- **+** Covers many providers, including Chinese ones such as iFlytek Spark, Inspur Yuan and MiniMax
- **+** Chat history with regex search, renaming, LLM auto-titling and per-user isolation
- **+** Multiple API keys with load balancing, plus custom api-host and proxy settings
- **+** Installable as a PWA with a mobile-friendly layout
- **−** Local model list is older (ChatGLM, LLaMA, StableLM, MOSS, Qwen); no GGUF or Ollama mentioned
- **−** Last release was 2025-08-15, and the main README is in Chinese
- **−** Built on Gradio, so the UI is bounded by that framework
- **−** GPL-3.0 license restricts use in closed-source derivative products

<sub>GPU optional · Docker · Needs Python, Gradio, API keys for hosted providers · Models: OpenAI, Azure OpenAI, Google Gemini, Claude, DeepSeek · [Repo](https://github.com/gaizhenbiao/chuanhuchatgpt) · [▶️ Demo ↗](https://huggingface.co/spaces/JohnSmith9982/ChuanhuChatGPT) · [📖 Docs ↗](https://github.com/GaiZhenbiao/ChuanhuChatGPT/wiki) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/chuanhuchatgpt/)</sub>

<a name="chatgpt-discord-bot"></a>
### #&#8288;40 [chatgpt-discord-bot](https://github.com/zero6992/chatgpt-discord-bot) <sub>score [40](../README.md#-how-we-rank "Score 40/100. Adoption: known (37) · Freshness: active (95) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.7k · GPL-2.0 · Sep 2026</sub>

**Discord bot that chats through hosted APIs, local servers or CLI accounts.**

A Python Discord bot that routes slash commands to official provider APIs (OpenAI, Anthropic, Gemini, xAI, DeepSeek), local OpenAI-compatible servers such as Ollama, LM Studio and vLLM, or isolated Codex, Claude Code and Grok CLI sessions. Conversations are stored in SQLite, scoped per user, channel and private/public audience. Model aliases, access and retention are set in TOML, with optional image, video and image-search commands.

- **+** Per-user, per-channel history in SQLite survives restarts; defaults are 100 turns and 30 days
- **+** New model aliases are added in TOML without Python changes
- **+** Provider failures never silently fall back to another model or billing mode
- **+** Covers five hosted providers plus Ollama, LM Studio and vLLM
- **−** Text-only chat: no vision, audio, streaming or general agent tools
- **−** CLI backends need a rootless Docker runtime and cannot run under the provided Compose setup
- **−** Image generation, image search and Veo paths lack live verification
- **−** Config changes require a restart; Windows users must use WSL

<sub>no GPU · Docker + Compose · Needs Discord bot token, Python 3.12-3.14, SQLite, Docker (optional), Node.js 22+ (tests only) · Models: OpenAI, Anthropic Claude, Google Gemini, xAI Grok, DeepSeek · [Repo](https://github.com/zero6992/chatgpt-discord-bot) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/chatgpt-discord-bot/)</sub>

<a name="gpt-academic"></a>
### #&#8288;41 [gpt_academic](https://github.com/binary-husky/gpt_academic) <sub>score [39](../README.md#-how-we-rank "Score 39/100. Adoption: widely used (94) · Freshness: quiet (6) · Maintenance: weak (29) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 72k · GPL-3.0 · Jan 2026</sub>

**Gradio web UI with plugins for translating and polishing papers and code.**

GPT Academic is a Python Gradio app that sends text to OpenAI, Azure, Qwen, GLM, ERNIE, Spark and local models such as ChatGLM and MOSS. It adds one-click buttons and hot-reloadable Python plugins for polishing, translating arXiv, LaTeX and PDF papers, summarizing, code analysis and mermaid diagrams. Configuration is read from config.py, config_private.py or environment variables.

- **+** Plugins for arXiv, LaTeX and PDF paper translation, proofreading and summarization
- **+** Many backends: OpenAI, Azure, Qwen, GLM4, ERNIE, Spark, local ChatGLM and MOSS
- **+** Plugins are plain Python files with hot reload; buttons are defined in core_functional.py
- **+** Several API keys can be listed together in one setting
- **−** Documentation is mostly Chinese; the English README is a separate translated file
- **−** Gradio compatibility issues; requirements.txt versions must be used exactly
- **−** Full-capability Docker image bundles CUDA and LaTeX and is large
- **−** No user accounts mentioned; last tagged release is December 2024

<sub>GPU optional · Docker + Compose · Needs Python 3.9-3.11, Gradio, LaTeX (for LaTeX plugins), Docker (optional) · Models: OpenAI GPT, Azure, Qwen, ChatGLM, GLM4 · [Repo](https://github.com/binary-husky/gpt_academic) · [▶️ Demo ↗](https://huggingface.co/spaces/qingxu98/gpt-academic) · [📖 Docs ↗](https://github.com/binary-husky/gpt_academic/wiki) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/gpt-academic/)</sub>

<a name="web-llm-chat"></a>
### #&#8288;42 [web-llm-chat](https://github.com/mlc-ai/web-llm-chat) <sub>score [38](../README.md#-how-we-rank "Score 38/100. Adoption: niche (5) · Freshness: active (100) · Maintenance: weak (23) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.2k · Apache-2.0 · Nov 2026</sub>

**Browser-based LLM chat UI that runs models locally via WebGPU.**

WebLLM Chat is a Next.js chat interface, built on NextChat, that runs WebLLM built-in models inside the browser using WebGPU. After the initial model download it works offline, and it accepts image uploads for vision models. It can also point at an MLC-LLM REST API endpoint to use custom models hosted on your own machine.

- **+** Inference runs in the browser via WebGPU; no server-side backend needed
- **+** Works offline after the initial model download
- **+** Can be built as a static site with yarn export
- **+** Connects to a local MLC-LLM REST API for custom models
- **−** Needs a WebGPU-capable browser and enough local GPU memory for the chosen model
- **−** No user accounts or server-side chat history described
- **−** Model choice limited to WebLLM built-ins unless MLC-LLM is hosted separately
- **−** No tagged releases

<sub>GPU required · Docker · Needs WebGPU-capable browser, MLC-LLM (optional, for custom models) · Models: WebLLM built-in models, MLC-format models via MLC-LLM REST API, vision models · port 3000 · [Repo](https://github.com/mlc-ai/web-llm-chat) · [▶️ Demo ↗](https://chat.webllm.ai/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/web-llm-chat/)</sub>

<a name="tavernai-v1"></a>
### #&#8288;43 [tavernai-v1](https://github.com/tavernai/tavernai-v1) <sub>score [37](../README.md#-how-we-rank "Score 37/100. Adoption: known (36) · Freshness: recent (70) · Maintenance: weak (16) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.7k · MIT · Dec 2026</sub>

**Legacy Node.js chat and story frontend for Kobold, OpenAI, Claude.**

TavernAI v1 is a Node.js web frontend for character chat and story writing. It connects to backends such as KoboldAI, KoboldCpp, Horde, Oobabooga, OpenAI, NovelAI, Claude and Ollama. The README marks this repository as legacy and points to TavernAI 2 as the current version.

- **+** Supports Kobold, Oobabooga, OpenAI, NovelAI, Claude and Ollama backends
- **+** Group chat, world info, story mode and message swiping
- **+** Starts with Start.bat, start-linux.sh, or npm install and node server.js
- **+** Picture recognition with GPT and Claude models
- **−** README labels this a legacy repository; TavernAI 2 is the successor
- **−** Last release was 2024-03-05
- **−** No user accounts or multi-user support mentioned
- **−** Install links point to Node.js 20 and 21 builds

<sub>no GPU · Docker + Compose · Needs Node.js, A model backend (KoboldAI, Oobabooga, OpenAI, NovelAI, Claude or Ollama) · Models: KoboldAI, KoboldCpp, Horde, Oobabooga Text Generation Web UI, OpenAI · [Repo](https://github.com/tavernai/tavernai-v1) · [📖 Docs ↗](https://github.com/TavernAI/TavernAI/wiki/How-to-install) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/tavernai-v1/)</sub>

<a name="chatgpt-ui"></a>
### #&#8288;44 [ChatGPT UI](https://github.com/wongsaang/chatgpt-ui) <sub>score [29](../README.md#-how-we-rank "Score 29/100. Adoption: niche (20) · Freshness: recent (70) · Maintenance: weak (7) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.6k · MIT · Oct 2026</sub>

**Multi-user ChatGPT web client with multilingual UI and selectable database backends.**

A Vue front-end for ChatGPT-style chat that supports multiple users, multiple interface languages and several database connections for persisting data. It needs the separate chatgpt-ui-server project as its backend. The README is short and defers setup, model and provider details to the external documentation site.

- **+** Multi-user accounts with persistent chat data
- **+** Supports multiple database connections for storage
- **+** Multilingual interface with English and Chinese docs
- **+** MIT license
- **−** Requires a separate backend repository (chatgpt-ui-server)
- **−** Last release is 2023-09-07
- **−** README lacks supported models, ports and resource requirements
- **−** Setup details only on external docs site

<sub>Docker + Compose · Needs chatgpt-ui-server · [Repo](https://github.com/wongsaang/chatgpt-ui) · [📖 Docs ↗](https://wongsaang.github.io/chatgpt-ui/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/chatgpt-ui/)</sub>

<a name="chatgpt-web"></a>
### #&#8288;45 [chatgpt-web](https://github.com/chatgpt-web-dev/chatgpt-web) <sub>score [28](../README.md#-how-we-rank "Score 28/100. Adoption: niche (27) · Freshness: slowing (36) · Maintenance: weak (20) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.9k · MIT · Mar 2026</sub>

**Multi-user ChatGPT web UI with MongoDB-backed history, admin panel and usage limits.**

A Vue frontend with a Node backend that talks to the OpenAI API or a compatible endpoint, including vLLM. It is a fork of Chanzhaoyu/chatgpt-web that adds MongoDB storage, registration with 2FA, synced history, user management and per-user conversation quotas with redeem codes. Optional Tavily web search and auth-proxy SSO are included.

- **+** Registration, login, password reset and 2FA with admin-side user management
- **+** Per-user conversation limits and redeem codes, plus multiple API keys picked at random
- **+** Auth proxy mode allows SSO via authelia or oauth2-proxy (LDAP/OIDC/SAML)
- **+** Per-conversation toggles for web search, context window and vLLM thinking mode
- **−** Requires MongoDB for accounts and history; the compose example runs it alongside the app
- **−** Web search depends on a paid Tavily API key
- **−** Thinking-mode switch works only with a vLLM backend
- **−** README and setup docs are primarily in Chinese

<sub>no GPU · Docker + Compose · Needs MongoDB, OpenAI-compatible API, Tavily API (optional) · Models: OpenAI API, vLLM API · port 3002 · [Repo](https://github.com/chatgpt-web-dev/chatgpt-web) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/chatgpt-web/)</sub>

<a name="aidea-server"></a>
### #&#8288;46 [aidea-server](https://github.com/mylxsw/aidea-server) <sub>score [26](../README.md#-how-we-rank "Score 26/100. Adoption: niche (24) · Freshness: recent (70) · Maintenance: weak (26) · Agent-ready: none (0) (each out of 100, weighted). Penalty: no license. Click for how we rank.") · ⭐ 1.8k · no license · Dec 2026</sub>

**Go backend for the AIdea mobile chat and image-generation app.**

Go server that backs the AIdea client app, wrapping multiple LLM and image-generation providers behind one chat-stream interface. It also exposes an OpenAI-compatible API for third-party clients, with billing, payment, SMS and rate-limiting modules built in. Data access goes through the author's Eloquent ORM (MySQL), and the code includes a Redis package and a task queue.

- **+** Exposes an OpenAI-compatible API usable by any client that speaks that protocol
- **+** Includes user accounts, coin-based billing, payments and rate limiting in the codebase
- **+** Wraps several chat and image model providers behind one chat-stream interface
- **+** MIT license, with example config, nginx and systemd files in the repo
- **−** README says code comments and technical documentation are limited
- **−** Built for the separate AIdea client app; no web UI in this repo
- **−** Integrations lean on Chinese services (Alipay, Aliyun, Tencent, Qiniu, Youdao)
- **−** Last release is April 2024; no docker compose file in this repo

<sub>Docker · Needs MySQL, Redis, Qiniu Cloud Storage · Models: OpenAI-compatible API, multiple hosted LLM providers, image generation models · [Repo](https://github.com/mylxsw/aidea-server) · [▶️ Demo ↗](https://aidea.aicode.cc) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/aidea-server/)</sub>

<a name="chatany"></a>
### #&#8288;47 [chatany](https://github.com/chatanyteam/chatany) <sub>score [25](../README.md#-how-we-rank "Score 25/100. Adoption: popular (60) · Freshness: quiet (23) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 6.5k · MIT · Apr 2026</sub>

**ChatGPT-Next-Web fork adding Midjourney and Stability AI image generation.**

ChatAny is a web chat client forked from ChatGPT-Next-Web that adds an image generation view for Midjourney and Stability AI (Stable Image Ultra, Core, Stable Diffusion 3). Midjourney access goes through a self-hosted midjourney-proxy or a third-party relay API. The README states the project is no longer maintained and points to the desktop client AQBot.

- **+** Midjourney operations supported: Imagine, Upscale, Variation, Zoom, Pan, Reroll, Describe, Blend, Vary Region
- **+** Shows generation progress percentage and live image preview
- **+** Keeps all ChatGPT-Next-Web features, plus Stability AI models
- **+** Deploys via Docker, Vercel, Railway, Sealos or npm build
- **−** README marks the project as no longer maintained; last release was 2024-10-30
- **−** Midjourney needs a separate midjourney-proxy service or third-party relay
- **−** Midjourney support is unofficial and depends on the proxy
- **−** Operations features such as plans and invites are only in the separate PRO version

<sub>no GPU · Docker + Compose · Needs midjourney-proxy (for Midjourney), OpenAI-compatible API · Models: OpenAI API, Midjourney (via proxy), Stable Image Ultra, Stable Image Core, Stable Diffusion 3 · port 3000 · [Repo](https://github.com/chatanyteam/chatany) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/chatany/)</sub>

<sub>Written from each project README and checked facts; see [how this works](../README.md#-how-this-works). Wrong? [Tell us](https://github.com/archestack/best-of-ai/issues/new/choose).</sub>
