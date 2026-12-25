# 🧰 Agent frameworks and SDKs reviews · Best of Open-Source AI

Libraries for building agents and LLM apps in code: tool calling, planning, multi-agent setups and browser control. Back to the [leaderboard](../README.md#-agent-frameworks-and-sdks).

<sub>🌐 Also on the web: [Agent frameworks and SDKs on archestack.com](https://archestack.com/best-of-ai/agent-frameworks/), each project on its own page.</sub>

<a name="ppt-master"></a>
### 🥇 [ppt-master](https://github.com/hugohe3/ppt-master) <sub>score [96](../README.md#-how-we-rank "Score 96/100. Adoption: widely used (99) · Freshness: active (100) · Maintenance: healthy (98) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 87k · MIT · Dec 2026</sub>

**Agent skill that turns documents into natively editable PowerPoint decks.**

PPT Master is a workflow ("skill") that runs inside an agent-capable AI tool such as Claude Code, Cursor or Codex CLI. Given a PDF, DOCX, web page or topic, it plans the argument and exports a .pptx with native shapes, data-backed charts, tables and slide masters rather than images. It can also fill an existing .pptx, extract templates from references, and add transitions, animations and narration.

- **+** Exports native PowerPoint objects: shapes, charts, tables and slide masters stay editable
- **+** Runs locally; only model, search, image and speech calls leave the machine
- **+** Works with any agent-capable tool and models like Claude, GPT, Gemini and Kimi
- **+** Also fills existing .pptx files and adds transitions, animations and narration
- **−** Output quality depends on the driving model; cheaper models need more manual polish
- **−** Needs a separate agent tool and model access; it is not a standalone app
- **−** SmartArt is deliberately unsupported
- **−** Recommended setup (~1M-token context model plus image generation API) adds usage cost

<sub>no GPU · Needs Python 3.10+, agent-capable AI tool (Claude Code, Cursor, Codex CLI, etc.), pandoc (only for legacy formats like .doc, .rtf), image generation API (optional) · Models: Kimi K3, Claude, GPT, Gemini, gpt-image-2 · [Repo](https://github.com/hugohe3/ppt-master) · [▶️ Demo ↗](https://hugohe3.github.io/ppt-master-examples/) · [📖 Docs ↗](https://github.com/hugohe3/ppt-master/blob/main/docs/getting-started.md) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/ppt-master/)</sub>

<a name="openai-agents-python"></a>
### 🥈 [openai-agents-python](https://github.com/openai/openai-agents-python) <sub>score [95](../README.md#-how-we-rank "Score 95/100. Adoption: widely used (92) · Freshness: active (100) · Maintenance: healthy (100) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 32k · MIT · Dec 2026</sub>

**Python SDK for multi-agent workflows with handoffs, guardrails and tracing.**

Python library from OpenAI for building agents with instructions, tools, guardrails and handoffs between agents. It supports the OpenAI Responses and Chat Completions APIs and, per the README, 100+ other LLMs. It also includes sandbox agents, realtime and voice agents, sessions for conversation history, human-in-the-loop controls and built-in tracing.

- **+** Small API: Agent and Runner cover a text agent in a few lines
- **+** Tools can be Python functions, MCP servers or hosted tools
- **+** Built-in tracing, guardrails, sessions and human-in-the-loop support
- **+** Includes sandbox, realtime and voice agents; MIT license, Python 3.10+
- **−** Examples assume OPENAI_API_KEY; non-OpenAI models go through optional LiteLLM or any-llm
- **−** Pull requests limited to repository collaborators
- **−** Python only; JS/TS version is a separate repository
- **−** Realtime agents use gpt-realtime-2.1, an OpenAI-hosted model

<sub>no GPU · Needs OpenAI API key, Python 3.10+, optional: Redis, optional: SQLAlchemy, optional: websockets, optional: LiteLLM or any-llm, optional: Docker · Models: OpenAI Responses API, OpenAI Chat Completions API, 100+ other LLMs via LiteLLM or any-llm · [Repo](https://github.com/openai/openai-agents-python) · [📖 Docs ↗](https://openai.github.io/openai-agents-python/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/openai-agents-python/)</sub>

<a name="mastra"></a>
### 🥉 [mastra](https://github.com/mastra-ai/mastra) <sub>score [94](../README.md#-how-we-rank "Score 94/100. Adoption: widely used (92) · Freshness: active (100) · Maintenance: healthy (94) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 30k · custom license · Dec 2026</sub>

**TypeScript framework for building AI agents, workflows and MCP servers.**

Mastra is a TypeScript framework for building agents and graph-based workflows, with model routing across 40+ providers. It adds suspend/resume with stored state, memory, RAG, evals and observability, and runs inside React, Next.js or Node apps or as a standalone server. A local Studio on port 4111 is used to build and test agents, workflows and tools.

- **+** Graph workflow engine with .then(), .branch() and .parallel() control flow
- **+** Suspend and resume agents or workflows, with execution state kept in storage
- **+** Built-in evals, observability, memory and RAG alongside agents
- **+** Can author MCP servers exposing agents and tools
- **−** TypeScript only; no other language SDKs mentioned
- **−** Code in ee/ directories needs an enterprise license for production use
- **−** Pull requests limited to collaborators
- **−** No Docker or compose files in the repo

<sub>no GPU · Needs Node.js, LLM provider API key · Models: OpenAI, Anthropic, Gemini, xAI, 40+ providers via model router · port 4111 · [Repo](https://github.com/mastra-ai/mastra) · [📖 Docs ↗](https://mastra.ai/docs) · [🌐 Site ↗](https://mastra.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/mastra/)</sub>

<a name="copilotkit"></a>
### #&#8288;4 [copilotkit](https://github.com/copilotkit/copilotkit) <sub>score [93](../README.md#-how-we-rank "Score 93/100. Adoption: widely used (94) · Freshness: active (100) · Maintenance: healthy (86) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 39k · MIT · Dec 2026</sub>

**React and Angular SDK for adding agent chat and generative UI to apps.**

CopilotKit is a TypeScript SDK and runtime that connects an existing agent (LangGraph, CrewAI, Mastra, Google ADK, PydanticAI and others) to a frontend over the AG-UI protocol. It provides chat components, generative UI, shared agent/UI state, human-in-the-loop approvals and frontend tools for React, Angular, Vue, React Native, Slack and Teams. A separate Intelligence layer adds memory, thread persistence and Continual Learning.

- **+** Works with many agent backends: LangGraph, CrewAI, Mastra, Google ADK, PydanticAI, Strands, LlamaIndex
- **+** Covers React, Angular, Vue, React Native, plus Slack and Teams channels
- **+** Three generative UI modes: registered components, A2UI specs, sandboxed MCP Apps
- **+** Hooks such as useAgent give programmatic control beneath the prebuilt chat components
- **−** Memory, persistent threads and Continual Learning sit in Intelligence, not the MIT SDK
- **−** Slack and Teams are GA only on cloud-hosted Intelligence
- **−** Needs a separately built agent or the built-in agent plus an LLM API key
- **−** Angular, Vue and React Native are listed as supported, while React/Next.js is the GA surface

<sub>no GPU · Needs Node.js/npm, LLM provider API key (e.g. OpenAI) · Models: OpenAI (built-in agent), LangGraph, CrewAI, Mastra, Google ADK · [Repo](https://github.com/copilotkit/copilotkit) · [📖 Docs ↗](https://docs.copilotkit.ai) · [🌐 Site ↗](https://www.copilotkit.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/copilotkit/)</sub>

<a name="browser-use"></a>
### #&#8288;5 [browser-use](https://github.com/browser-use/browser-use) <sub>score [91](../README.md#-how-we-rank "Score 91/100. Adoption: widely used (99) · Freshness: active (100) · Maintenance: healthy (80) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 124k · MIT · Dec 2026</sub>

**Python browser agent that drives Chrome through a REPL and raw CDP.**

Browser Use runs a model-driven agent that completes tasks in a real browser by writing Python in a persistent REPL, using browser-harness helpers and raw Chrome DevTools Protocol. It ships as a Python library, a CLI and MCP server, and a hosted cloud API. The library can drive a local Chrome or Chromium, or a Browser Use Cloud browser, with several model providers.

- **+** Drives local Chrome with your logins, a temp Chromium profile, or a cloud browser
- **+** Works with OpenAI, Anthropic, Google, Pydantic AI strings, or Ollama via OpenAI-compatible URL
- **+** Typed output schemas, custom tool actions, file upload and download, domain allow and block lists
- **+** Also usable as a CLI skill and as an MCP server exposing one browser_exec tool
- **−** Default model and browser need a Browser Use Cloud key; a login flow starts without one
- **−** README warns releases can break APIs and requires exact version pinning
- **−** Local debugging port has no authentication; unsafe on shared machines
- **−** Secret masking and domain restrictions are not a sandbox; model code can read values

<sub>no GPU · Docker · Needs Python 3.11+, Chrome or Chromium (local mode), Browser Use Cloud API key (default model and browser) · Models: bu-4.0 (Browser Use gateway), OpenAI, Anthropic, Google, Pydantic AI models · [Repo](https://github.com/browser-use/browser-use) · [▶️ Demo ↗](https://browser-use.com/showcase) · [📖 Docs ↗](https://docs.browser-use.com) · [🌐 Site ↗](https://browser-use.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/browser-use/)</sub>

<a name="haystack"></a>
### #&#8288;6 [haystack](https://github.com/deepset-ai/haystack) <sub>score [91](../README.md#-how-we-rank "Score 91/100. Adoption: widely used (90) · Freshness: active (100) · Maintenance: healthy (91) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 27k · Apache-2.0 · Dec 2026</sub>

**Python framework for building RAG pipelines and agents from modular components.**

Haystack is a Python framework for composing LLM applications as pipelines of components covering retrieval, routing, memory, tool calling and generation. One Pipeline runs sync or async and streams tokens, and the Agent class supports lifecycle hooks and concurrent tool calls. It integrates with OpenAI, Anthropic, Mistral, Cohere, Hugging Face, Google, Azure OpenAI, AWS Bedrock and local models.

- **+** Pipelines support loops, branches and conditional routing, so context flow is explicit and traceable
- **+** Agent hooks (before_llm, before_tool, on_exit) plus step_count and token_usage tracking
- **+** Model-agnostic: many hosted providers and local models, swappable without rewriting pipelines
- **+** Installs with pip install haystack-ai; Apache-2.0 licensed
- **−** Collects anonymous component-usage telemetry by default; opt-out is documented separately
- **−** Serving as REST or MCP needs the separate Hayhooks project
- **−** Governance, access controls and managed observability are in the paid Enterprise Platform
- **−** Many integrations live in a separate haystack-core-integrations repo

<sub>GPU optional · Docker · Needs Python, LLM provider or local model · Models: OpenAI, Anthropic, Mistral, Cohere, Hugging Face · [Repo](https://github.com/deepset-ai/haystack) · [📖 Docs ↗](https://docs.haystack.deepset.ai) · [🌐 Site ↗](https://haystack.deepset.ai/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/haystack/)</sub>

<a name="agent-browser"></a>
### #&#8288;7 [agent-browser](https://github.com/vercel-labs/agent-browser) <sub>score [90](../README.md#-how-we-rank "Score 90/100. Adoption: widely used (97) · Freshness: active (100) · Maintenance: healthy (94) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 57k · Apache-2.0 · Dec 2026</sub>

**Native Rust CLI that lets AI agents drive a browser via accessibility snapshots.**

agent-browser is a Rust CLI that controls Chrome over the DevTools Protocol through a background daemon. `snapshot` returns the page as compact text with refs like `@e1`, and the agent clicks or fills those refs one shell command at a time. It also ships version-matched skills for agent harnesses and an MCP server over stdio.

- **+** Compact ref-based accessibility snapshots keep each agent step to one short shell call
- **+** Clicks fail explicitly when the target is hidden, disabled, or covered by a banner
- **+** Attaches to running Chrome, Lightpanda, Obscura, iOS Simulator, or cloud providers like Browserbase
- **+** Native binaries for macOS, Linux (glibc and musl) and Windows; also exposes an MCP server
- **−** Refs go stale after navigation or DOM changes, so agents must re-snapshot
- **−** Default setup downloads Chrome for Testing; Linux needs extra system libraries
- **−** Headless daemon exits after one hour idle by default, unless session persistence is configured
- **−** Command-line only; no Python or in-process library API is described

<sub>no GPU · Docker + Compose · Needs Chrome for Testing, Node.js (npm install) · [Repo](https://github.com/vercel-labs/agent-browser) · [📖 Docs ↗](https://agent-browser.dev) · [🌐 Site ↗](https://agent-browser.dev) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/agent-browser/)</sub>

<a name="pydantic-ai"></a>
### #&#8288;8 [pydantic-ai](https://github.com/pydantic/pydantic-ai) <sub>score [90](../README.md#-how-we-rank "Score 90/100. Adoption: widely used (86) · Freshness: active (100) · Maintenance: healthy (86) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 22k · MIT · Dec 2026</sub>

**Typed Python SDK for building LLM agents across many model providers.**

Pydantic AI is a Python agent framework built on Pydantic validation. Agents take typed dependencies, tools and output models, and the provider is chosen with a model string such as 'openai:...' or 'anthropic:...', with fallback models supported. It also covers MCP, durable execution on engines like Temporal, DBOS and Prefect, realtime voice, image generation and embeddings. Evals and Graph ship as separate packages.

- **+** Structured outputs, tools and dependency injection are typed and validated before your code runs
- **+** Switch providers with a model string, with fallback models when a provider fails
- **+** Durable execution integrations for Temporal, DBOS, Prefect, Restate and others
- **+** OpenTelemetry instrumentation works with any backend, not only Logfire
- **−** Python only
- **−** Memory, guardrails, sub-agents and the coding agent live in the separate Harness package
- **−** Evals, Graph and Monty are separate packages to install and learn
- **−** README promotes paid Logfire and AI Gateway products alongside the SDK

<sub>no GPU · Needs Model provider API key or local model server such as Ollama, Optional: Temporal, DBOS or Prefect for durable execution, Optional: Logfire or any OpenTelemetry backend · Models: OpenAI, Anthropic, Google, Bedrock, Azure AI Foundry · [Repo](https://github.com/pydantic/pydantic-ai) · [📖 Docs ↗](https://pydantic.dev/docs/ai/) · [🌐 Site ↗](https://pydantic.dev/docs/ai/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/pydantic-ai/)</sub>

<a name="gradio"></a>
### #&#8288;9 [gradio](https://github.com/gradio-app/gradio) <sub>score [89](../README.md#-how-we-rank "Score 89/100. Adoption: widely used (96) · Freshness: active (100) · Maintenance: healthy (85) · Agent-ready: minimal (45) (each out of 100, weighted). Click for how we rank.") · ⭐ 44k · Apache-2.0 · Dec 2026</sub>

**Python library for building web UIs around ML models and functions.**

Gradio wraps any Python function in a browser UI using Interface, Blocks for custom layouts, or ChatInterface for chatbots, with more than 30 built-in components. It can create a temporary public gradio.live URL via share=True while computation stays on the local machine. Python and JavaScript clients can query running apps programmatically.

- **+** Few lines of Python give a working UI; no JavaScript or CSS needed
- **+** share=True creates a public gradio.live link while compute stays local
- **+** Python and JavaScript clients can call any Gradio app programmatically
- **+** Hot reload mode via `gradio app.py` speeds up iteration
- **−** Blocks layouts are limited to Gradio's component set unless you write custom components
- **−** Not a hosted chat product; no user accounts or chat history described
- **−** Requires Python 3.10 or higher
- **−** Shared links depend on Gradio's relay service rather than your own hosting

<sub>no GPU · Needs Python 3.10+ · Models: any Python function, Hugging Face models · port 7860 · [Repo](https://github.com/gradio-app/gradio) · [📖 Docs ↗](https://gradio.app/docs/) · [🌐 Site ↗](https://gradio.app) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/gradio/)</sub>

<a name="agent-desktop"></a>
### #&#8288;10 [agent-desktop](https://github.com/vercel-labs/agent-desktop) <sub>score [89](../README.md#-how-we-rank "Score 89/100. Adoption: widely used (91) · Freshness: active (100) · Maintenance: healthy (94) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 30k · Apache-2.0 · Dec 2026</sub>

**Desktop app control for AI agents via the OS accessibility tree.**

agent-desktop is a Rust CLI and C library that reads a desktop app's accessibility tree (AX API on macOS, UI Automation on Windows, AT-SPI on Linux) and returns it as JSON with a ref per actionable element. The calling agent clicks or types on refs and re-reads the UI to verify; no model is bundled. It also serves its commands as MCP tools over stdio.

- **+** Uses accessibility tree refs instead of screenshots or pixel matching
- **+** Runs on macOS 13+, Windows 10 1809+, and Ubuntu 24.04+
- **+** Ref actions are headless by default, without moving the pointer or taking focus
- **+** Ships a CLI, a C library, and an MCP server (agent-desktop mcp)
- **−** No model or agent loop included; you must supply and drive the agent
- **−** Refs go stale when the UI changes, so snapshots must be retaken
- **−** Four commands (key-down, key-up, mouse-down, mouse-up) refuse to run without a daemon
- **−** Linux support is documented only for Ubuntu 24.04 or later

<sub>no GPU · Needs OS accessibility permissions · [Repo](https://github.com/vercel-labs/agent-desktop) · [📖 Docs ↗](https://agent-browser.dev/desktop) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/agent-desktop/)</sub>

<a name="ai"></a>
### #&#8288;11 [vercel/ai](https://github.com/vercel/ai) <sub>score [89](../README.md#-how-we-rank "Score 89/100. Adoption: widely used (90) · Freshness: active (100) · Maintenance: healthy (92) · Agent-ready: minimal (45) (each out of 100, weighted). Click for how we rank.") · ⭐ 29k · custom license · Dec 2026</sub>

**Provider-agnostic TypeScript toolkit for text, structured output, agents and chat UIs.**

The AI SDK is a TypeScript library with one API for generating text and structured data across model providers such as OpenAI, Anthropic and Google. It includes a ToolLoopAgent for tool-calling agents and UI hooks (useChat) for React, Svelte, Vue and Angular. Model strings route through the Vercel AI Gateway by default, or you can install per-provider @ai-sdk packages.

- **+** Single generateText API across OpenAI, Anthropic, Google and other providers
- **+** Typed structured output via Output.object with Zod schemas
- **+** UI hooks for React, Svelte, Vue and Angular, with Next.js route helpers
- **+** Direct provider packages available, so the Vercel gateway is optional
- **−** TypeScript and JavaScript only; requires Node.js 22+
- **−** Default model-string path goes through the Vercel AI Gateway, a hosted service
- **−** Library only: no hosted UI, no model serving, no local inference of its own
- **−** License is not stated in the README; detection reports NOASSERTION

<sub>no GPU · Needs Node.js 22+, Vercel AI Gateway or provider API keys · Models: OpenAI, Anthropic, Google · [Repo](https://github.com/vercel/ai) · [📖 Docs ↗](https://ai-sdk.dev/docs) · [🌐 Site ↗](https://ai-sdk.dev) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/ai/)</sub>

<a name="sandcastle"></a>
### #&#8288;12 [sandcastle](https://github.com/mattpocock/sandcastle) <sub>score [89](../README.md#-how-we-rank "Score 89/100. Adoption: popular (72) · Freshness: active (100) · Maintenance: healthy (97) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 9.6k · MIT · Dec 2026</sub>

**TypeScript library that runs coding agents in isolated sandboxes on git branches.**

Sandcastle is a TypeScript library where a single `sandcastle.run()` call starts an AI coding agent inside a sandbox, works on a configurable branch strategy, and merges the resulting commits back. Sandbox providers include Bubblewrap (Linux, WSL2), Seatbelt (macOS), Docker, Podman, and cloud options (Daytona, E2B, Fly.io Sprites, Modal, Vercel), plus custom ones.

- **+** Native OS sandboxes (Bubblewrap, Seatbelt) need no container runtime
- **+** Many providers: Docker, Podman, Daytona, E2B, Fly.io Sprites, Modal, Vercel
- **+** Branch strategies and merge-back suit parallel agents and review pipelines
- **+** Custom sandbox providers can be written; hooks and structured output are documented
- **−** Library only: no UI, you write TypeScript to orchestrate runs
- **−** Cloud providers require accounts with third-party services
- **−** No Windows-native sandbox listed; Windows users need WSL2

<sub>no GPU · Needs Node.js, Bubblewrap (Linux/WSL2), Docker or Podman (optional), Daytona, E2B, Fly.io Sprites, Modal or Vercel (optional) · [Repo](https://github.com/mattpocock/sandcastle) · [📖 Docs ↗](https://www.aihero.dev/sandcastle) · [🌐 Site ↗](https://www.aihero.dev/sandcastle) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/sandcastle/)</sub>

<a name="crewai"></a>
### #&#8288;13 [crewai](https://github.com/crewaiinc/crewai) <sub>score [88](../README.md#-how-we-rank "Score 88/100. Adoption: widely used (98) · Freshness: active (100) · Maintenance: healthy (86) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 62k · MIT · Dec 2026</sub>

**Python framework for multi-agent workflows with role-based Crews and event-driven Flows.**

CrewAI is a Python framework for building multi-agent workflows. Crews are role-based agents with goals, tools and tasks, run sequentially or under a hierarchical manager. Flows are event-driven workflows with typed state, branching and routing that can call Crews. A CLI scaffolds JSON-defined projects, with a classic YAML scaffold still available.

- **+** Autonomous Crews and deterministic Flows with Pydantic state can be combined in one app
- **+** CLI scaffolds projects with agents and tasks defined in JSONC or classic YAML
- **+** Supports tools, memory, knowledge, checkpointing, async execution, human input, MCP and A2A
- **+** MIT license; commit and release both dated 2026-11-18
- **−** Requires Python >=3.10 and <3.14
- **−** Managed deployment, governance and enterprise support are in the commercial AMP Suite
- **−** Default project layout moved from YAML to JSONC; older tutorials use the classic scaffold
- **−** Web search in the example needs a separate Serper.dev API key

<sub>no GPU · Needs Python >=3.10,<3.14, uv, LLM provider API key, Serper.dev API key (optional, for web search) · Models: OpenAI (openai/gpt-4o in examples), other providers via LLM setup docs · [Repo](https://github.com/crewaiinc/crewai) · [📖 Docs ↗](https://docs.crewai.com) · [🌐 Site ↗](https://crewai.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/crewai/)</sub>

<a name="agno"></a>
### #&#8288;14 [agno](https://github.com/agno-agi/agno) <sub>score [88](../README.md#-how-we-rank "Score 88/100. Adoption: widely used (95) · Freshness: active (100) · Maintenance: fair (76) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 44k · Apache-2.0 · Dec 2026</sub>

**Python SDK and runtime for building and serving agents and workflows.**

Agno is a Python framework for building agents, teams and workflows, plus AgentOS, a runtime that serves them as a REST API and MCP server. AgentOS adds authentication, role-based access, scheduling, human approvals, tracing and durable background execution, using PostgreSQL storage in the starter templates. Company OS organizes work into projects, tasks and recurring routines.

- **+** Serves agents over REST API and MCP, with Slack and other chat interfaces
- **+** Built-in durable execution, scheduling, human approval and resume/replay
- **+** Deployment templates for Docker, AWS, GCP, Azure, Railway, Fly.io, Render, Modal, Helm
- **+** Role-based access and per-user data isolation in the runtime
- **−** Management UI is the hosted os.agno.com, not a bundled self-hosted frontend
- **−** Sends a telemetry event per agent unless AGNO_TELEMETRY=false is set
- **−** Setup runs through external templates and coding-agent prompts, not this repo alone
- **−** Company OS and AgentOS add concepts beyond a plain agent SDK

<sub>Needs PostgreSQL · Models: Agno SDK, Claude Agent SDK, Codex SDK · [Repo](https://github.com/agno-agi/agno) · [📖 Docs ↗](https://docs.agno.com) · [🌐 Site ↗](https://agno.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/agno/)</sub>

<a name="deepagents"></a>
### #&#8288;15 [deepagents](https://github.com/langchain-ai/deepagents) <sub>score [88](../README.md#-how-we-rank "Score 88/100. Adoption: widely used (93) · Freshness: active (100) · Maintenance: healthy (90) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 32k · MIT · Dec 2026</sub>

**Python agent harness on LangGraph with sub-agents, filesystem and context management.**

Deep Agents is a Python library whose create_deep_agent() call returns a preconfigured LangGraph agent for long, multi-step tasks. It bundles planning, sub-agents with isolated context, a pluggable filesystem backend, shell access, context summarization, skills, human-in-the-loop approval and MCP tool support. It works with any tool-calling LangChain chat model, including Ollama, vLLM and llama.cpp.

- **+** Sub-agents run with isolated context windows; any LangGraph CompiledStateGraph can be a sub-agent
- **+** Works with any tool-calling LangChain chat model, including Ollama, vLLM and llama.cpp
- **+** Filesystem and memory backends are pluggable: local, sandboxed or remote
- **+** Human approval can gate tool calls; tools can be custom functions or MCP servers
- **−** Follows a trust-the-LLM model; boundaries must be enforced in tools or sandbox
- **−** Tracing, evaluation and deployment integrations point to LangSmith, a separate product
- **−** Built on the LangChain and LangGraph stack; no standalone runtime or UI
- **−** Python only here; the JavaScript version is a separate repository

<sub>GPU optional · Needs LangGraph, LangChain, LLM provider or local model server, LangSmith (optional) · Models: OpenAI, Anthropic, Google, Baseten, Fireworks · [Repo](https://github.com/langchain-ai/deepagents) · [📖 Docs ↗](https://docs.langchain.com/oss/python/deepagents/overview) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/deepagents/)</sub>

<a name="browseros"></a>
### #&#8288;16 [browseros](https://github.com/browseros-ai/browseros) <sub>score [88](../README.md#-how-we-rank "Score 88/100. Adoption: widely used (81) · Freshness: active (100) · Maintenance: healthy (84) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 15k · AGPL-3.0 · Dec 2026</sub>

**Chromium fork that lets coding agents browse in your signed-in session.**

BrowserOS neo is a Chromium-based desktop browser that exposes itself over MCP, so agents such as Claude Code, Codex, Cursor, VS Code and Zed can drive it with your real logins. Each agent gets its own tab group, sessions can be watched live or replayed, and pages are read as short text rather than screenshots. Sessions and history stay on your machine; anonymous usage events are sent unless turned off in Settings.

- **+** Works with any MCP agent; one-click setup for Claude Code, Codex, Cursor, OpenCode, VS Code, Zed
- **+** Agents use logins imported from Chrome, avoiding the blank-profile sign-in problem
- **+** Per-agent tab groups let several agents run while your own tabs stay untouched
- **+** Live view, session replay, and a hand-off notification when an agent hits a login
- **−** Benchmark figures are approximate and the full write-up is not yet published
- **−** Agents act in your real accounts, so mistakes affect live data
- **−** AGPL-3.0 license may limit use inside proprietary products
- **−** Building the browser itself needs about 100 GB of disk

<sub>no GPU · Needs An MCP-capable agent such as Claude Code, Codex or Cursor · Models: Any MCP-capable agent · [Repo](https://github.com/browseros-ai/browseros) · [📖 Docs ↗](https://docs.browseros.com) · [🌐 Site ↗](https://www.browseros.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/browseros/)</sub>

<a name="langchain"></a>
### #&#8288;17 [langchain-ai/langchain](https://github.com/langchain-ai/langchain) <sub>score [87](../README.md#-how-we-rank "Score 87/100. Adoption: widely used (100) · Freshness: active (100) · Maintenance: healthy (81) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 151k · MIT · Dec 2026</sub>

**Python framework for building LLM agents and apps from interoperable components.**

LangChain is a Python library that gives a standard interface to chat models, embeddings, vector stores and tools, so providers can be swapped with little code change. Models load through init_chat_model with a provider:model string. For lower-level agent orchestration it points to LangGraph, and for tracing and evals to LangSmith.

- **+** Common interface across model providers, embeddings and vector stores
- **+** Large integrations library covering tools, retrievers and vector stores
- **+** Companions: LangGraph for orchestration, Deep Agents for planning and subagents
- **+** MIT license; JS/TS counterpart available as LangChain.js
- **−** Observability, evals and managed deployment sit in LangSmith, a separate product
- **−** Controllable stateful agent workflows need LangGraph, not core LangChain
- **−** README gives no hardware requirements or list of supported providers
- **−** Abstraction layer is another API to learn on top of provider SDKs

<sub>Needs Model provider API or other model backend · Models: OpenAI (README example), Other providers via integrations · [Repo](https://github.com/langchain-ai/langchain) · [📖 Docs ↗](https://docs.langchain.com/oss/python/langchain/overview) · [🌐 Site ↗](https://www.langchain.com/langsmith) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/langchain/)</sub>

<a name="langgraph"></a>
### #&#8288;18 [langgraph](https://github.com/langchain-ai/langgraph) <sub>score [87](../README.md#-how-we-rank "Score 87/100. Adoption: widely used (96) · Freshness: active (100) · Maintenance: healthy (85) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 47k · MIT · Dec 2026</sub>

**Python framework for building long-running, stateful agents as graphs.**

LangGraph is a low-level Python library for orchestrating stateful agents and workflows as graphs, inspired by Pregel and Apache Beam. It provides durable execution that resumes after failures, human-in-the-loop interrupts to inspect and edit state, and short-term and long-term memory. It can be used without LangChain; tracing and managed deployment go through the separate LangSmith products.

- **+** Durable execution resumes agents from where they stopped after a failure
- **+** Interrupts allow inspecting and modifying agent state mid-run
- **+** Built-in short-term and long-term memory across sessions
- **+** Usable without LangChain; a JS/TS port (LangGraph.js) also exists
- **−** Low-level API; higher-level agent building is pushed to the separate Deep Agents package
- **−** Tracing UI and managed deployment rely on LangSmith, a commercial LangChain product
- **−** No visual builder in this repo; agents are defined in code only
- **−** README gives no RAM, storage or persistence backend requirements

<sub>no GPU · Models: model-agnostic; LangChain integrations optional · [Repo](https://github.com/langchain-ai/langgraph) · [📖 Docs ↗](https://docs.langchain.com/oss/python/langgraph/overview) · [🌐 Site ↗](https://www.langchain.com/langgraph) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/langgraph/)</sub>

<a name="openai-python"></a>
### #&#8288;19 [openai-python](https://github.com/openai/openai-python) <sub>score [87](../README.md#-how-we-rank "Score 87/100. Adoption: widely used (93) · Freshness: active (100) · Maintenance: healthy (88) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 32k · Apache-2.0 · Dec 2026</sub>

**Official Python client for the OpenAI REST API, sync and async.**

Typed Python 3.10+ SDK for the OpenAI API, generated from the OpenAPI spec. It covers the Responses and Chat Completions APIs, streaming, Realtime over WebSocket, file uploads, pagination, webhook verification and workload identity auth. Sync and async clients run on HTTPX2, with an optional aiohttp transport.

- **+** Type definitions for all request params; responses are Pydantic models
- **+** Sync and async clients with identical interfaces, plus optional aiohttp transport
- **+** Workload identity auth for Kubernetes, Azure, GCP and X.509 mTLS instead of static keys
- **+** Auto-paginating iterators and built-in webhook signature verification
- **−** Client for OpenAI's hosted API; it does not run or serve models locally
- **−** Requires an OpenAI API key or workload identity credentials
- **−** Custom HTTP clients need migration to HTTPX2 per the migration guide
- **−** X.509 workload identity supports HTTP only, not Realtime or WebSockets

<sub>no GPU · Needs OpenAI API, HTTPX2, websockets (Realtime), aiohttp (optional) · Models: OpenAI hosted models via Responses API, Chat Completions API, Realtime API · [Repo](https://github.com/openai/openai-python) · [📖 Docs ↗](https://platform.openai.com/docs/api-reference) · [🌐 Site ↗](https://platform.openai.com/docs/api-reference) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/openai-python/)</sub>

<a name="adk-python"></a>
### #&#8288;20 [adk-python](https://github.com/google/adk-python) <sub>score [87](../README.md#-how-we-rank "Score 87/100. Adoption: widely used (87) · Freshness: active (100) · Maintenance: healthy (86) · Agent-ready: minimal (45) (each out of 100, weighted). Click for how we rank.") · ⭐ 23k · Apache-2.0 · Dec 2026</sub>

**Code-first Python framework for building and deploying multi-agent apps.**

Google's Agent Development Kit lets you define agents in Python with instructions, tools and a model, then compose them into hierarchies or graph-based Workflows with routing, loops, retry and human-in-the-loop. It ships a CLI (adk run, web, eval, deploy) and a dev UI. Optimized for Gemini but model-agnostic, with deploy commands for Docker and Cloud Run.

- **+** Graph Workflow runtime with fan-out/fan-in, loops, retry, nested workflows and human-in-the-loop
- **+** CLI covers running, web UI testing, eval sets and deployment
- **+** Tools from plain functions, OpenAPI specs and MCP, plus a tool confirmation flow
- **+** Sibling SDKs for Java, Kotlin, Go and TypeScript; roughly bi-weekly releases
- **−** Documented deploy paths and defaults lean toward Gemini and Google Cloud
- **−** Requires Python 3.11 or newer
- **−** Optional integrations need the separate google-adk[extensions] install
- **−** Several overlapping concepts (Agent, Workflow, Task API, Agent Config) to learn

<sub>no GPU · Needs Python 3.11+, LLM provider (Gemini by default) · Models: Gemini, other providers (model-agnostic) · [Repo](https://github.com/google/adk-python) · [📖 Docs ↗](https://adk.dev/) · [🌐 Site ↗](https://adk.dev/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/adk-python/)</sub>

<a name="chatterbot"></a>
### #&#8288;21 [chatterbot](https://github.com/gunthercox/chatterbot) <sub>score [87](../README.md#-how-we-rank "Score 87/100. Adoption: widely used (81) · Freshness: active (100) · Maintenance: healthy (98) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 15k · BSD-3-Clause · Dec 2026</sub>

**Python library for retrieval-based chatbots trained on example conversations.**

ChatterBot is a Python library that builds a conversational engine from collections of known conversations. It stores each input and the statement it responded to, then replies by finding the closest known statement and returning the most frequent response to it. It ships training corpora for over a dozen languages and installs with pip.

- **+** Installs with pip; a basic bot takes a few lines of Python
- **+** Bundled corpus training data for over a dozen languages
- **+** Language-independent design, trainable on custom conversation data
- **+** BSD-3-Clause license; last release 2026-08-25
- **−** Replies come from matching past statements, not an LLM; no generative output
- **−** Untrained bot has no knowledge; quality depends on training data volume
- **−** README mentions no tool calling or LLM provider integration
- **−** No web UI or server included; README shows library usage only

<sub>no GPU · Models: ChatterBot corpus training data · [Repo](https://github.com/gunthercox/chatterbot) · [📖 Docs ↗](https://docs.chatterbot.us) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/chatterbot/)</sub>

<a name="agent-native"></a>
### #&#8288;22 [agent-native](https://github.com/builderio/agent-native) <sub>score [87](../README.md#-how-we-rank "Score 87/100. Adoption: popular (67) · Freshness: active (100) · Maintenance: healthy (94) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 7.9k · MIT · Dec 2026</sub>

**TypeScript framework for agents that share actions and state with an app UI.**

Agent-Native is a TypeScript framework where each capability is defined once as a zod-validated action. The agent calls it as a tool, and the React UI calls it through hooks such as useActionQuery. The same action is also exposed over HTTP, MCP, A2A and CLI. It ships agent chat, auth and permissions, skills and memory, scheduled automations, and PostgreSQL storage (PGlite for local development).

- **+** One action definition serves agent tool, UI call, HTTP, MCP, A2A and CLI
- **+** Agent and UI share validation, permissions, data and current UI state
- **+** Includes auth, memory, automations and agent teams out of the box
- **+** Sample apps (Mail, Calendar, Slides, Analytics and others) to fork as starting points
- **−** Examples and hooks are React-oriented; other front-ends are not documented in the README
- **−** No Docker or compose setup shown in the README
- **−** Production database is PostgreSQL only, per the README

<sub>Docker · Needs Node.js, PostgreSQL (production), PGlite (local development), LLM provider · [Repo](https://github.com/builderio/agent-native) · [📖 Docs ↗](https://agent-native.com/docs) · [🌐 Site ↗](https://agent-native.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/agent-native/)</sub>

<a name="open-connector"></a>
### #&#8288;23 [open-connector](https://github.com/oomol-lab/open-connector) <sub>score [87](../README.md#-how-we-rank "Score 87/100. Adoption: popular (62) · Freshness: active (100) · Maintenance: healthy (99) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 6.5k · custom license · Dec 2026</sub>

**Connector gateway exposing 1,000+ SaaS providers to agents via MCP, HTTP and SDK.**

OpenConnector stores user credentials for third-party apps (API key, OAuth2, custom, no-auth) and exposes a shared catalog of 1,000+ providers and 10,000+ prebuilt Actions through MCP, HTTP/OpenAPI, a TypeScript SDK and the oo CLI. Provider secrets stay inside the runtime; agents get schemas, scopes and results. It runs on Node.js or Docker with SQLite or PostgreSQL, on Helm, or on Cloudflare, with a web console for debugging and run logs.

- **+** Large catalog: 1,000+ providers and 10,000+ Actions with inspectable request/response schemas and scopes
- **+** Built-in OAuth 2.1 server with PKCE S256 and revocable, policy-scoped tokens for remote MCP clients
- **+** Many deployment targets: Docker, Node.js, Helm, Cloudflare Workers, SQLite or PostgreSQL 15+
- **+** Action allow/block policies and redacted run logs keep provider credentials out of the agent process
- **−** Modified Apache-2.0 license: offering it to third parties as a hosted service needs a commercial license
- **−** Self-hosting requires registering your own OAuth apps per provider; managed OAuth is only on OOMOL hosted
- **−** PostgreSQL migrations must be run manually with npm run runtime:migrate before upgrading
- **−** Requires recent Node.js (22.23.4+, 24.22.1+ or 26.12.1+) outside Docker

<sub>no GPU · Docker + Compose · Needs Node.js 22+, SQLite or PostgreSQL 15+, S3-compatible storage (optional), Docker (optional) · port 3000 · [Repo](https://github.com/oomol-lab/open-connector) · [📖 Docs ↗](https://oomol.com/docs/openconnector-self-hosting/) · [🌐 Site ↗](https://oomol.com/apps) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/open-connector/)</sub>

<a name="tradingagents"></a>
### #&#8288;24 [tradingagents](https://github.com/tauricresearch/tradingagents) <sub>score [86](../README.md#-how-we-rank "Score 86/100. Adoption: widely used (99) · Freshness: active (100) · Maintenance: healthy (86) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 127k · Apache-2.0 · Dec 2026</sub>

**Multi-agent LLM framework that simulates a trading firm's analysis process.**

TradingAgents is a LangGraph-based Python framework in which LLM agents act as analysts, bull and bear researchers, trader, risk team and portfolio manager to produce a trading decision for a ticker and date. It runs from an interactive or flag-driven CLI or from Python via TradingAgentsGraph.propagate(), and saves reports including one HTML page. It is described as research software, not financial advice.

- **+** Many providers: OpenAI, Anthropic, Google, DeepSeek, Qwen, Bedrock, Azure, Ollama, OpenAI-compatible
- **+** Past-dated runs read SEC EDGAR statements as filed, which avoids look-ahead in backtests
- **+** Separate provider and model for quick-think and deep-think tiers
- **+** Non-interactive CLI flags and TRADINGAGENTS_* env vars suit scheduled jobs
- **−** Approved orders go only to a simulated exchange; no live broker execution is described
- **−** Research use only; results vary with model, temperature and data quality
- **−** Non-US fundamentals come from Yahoo Finance and are withheld for past-dated runs
- **−** Needs an LLM API key or ChatGPT plan unless run on local models

<sub>GPU optional · Needs LLM provider API key or Ollama, Yahoo Finance, SEC EDGAR, FRED (optional), Alpha Vantage (optional) · Models: OpenAI, Anthropic, Google Gemini, xAI Grok, DeepSeek · [Repo](https://github.com/tauricresearch/tradingagents) · [▶️ Demo ↗](https://www.youtube.com/watch?v=90gr5lwjIho) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/tradingagents/)</sub>

<a name="ag-ui"></a>
### #&#8288;25 [ag-ui](https://github.com/ag-ui-protocol/ag-ui) <sub>score [86](../README.md#-how-we-rank "Score 86/100. Adoption: widely used (88) · Freshness: active (100) · Maintenance: fair (76) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 24k · MIT · Dec 2026</sub>

**Event-based protocol connecting agent backends to user-facing apps.**

AG-UI defines about 16 standard event types that agent backends emit during a run, plus a simple input format, so front-ends can render streaming chat, shared state, generative UI and frontend tool calls. It works over any transport (SSE, WebSockets, webhooks) and ships a reference HTTP implementation and a default connector. Integrations cover LangGraph, CrewAI, Microsoft Agent Framework, Google ADK, Mastra, Pydantic AI and others.

- **+** Transport-agnostic: SSE, WebSockets or webhooks, with loose event format matching
- **+** Many framework integrations: LangGraph, CrewAI, Google ADK, Mastra, Pydantic AI, Agno
- **+** Community SDKs for Kotlin, Go, Dart, Java, Rust, Ruby, C++ and .NET
- **+** Dojo viewer shows each building block in 50-200 lines of code
- **−** A protocol, not an agent runtime; you still need an agent framework and a UI client
- **−** OpenAI Agents SDK, AWS Bedrock Agents, Nim, Flowise and Langflow integrations are still in progress
- **−** Docs and many integrations are hosted under CopilotKit, tying the ecosystem to one vendor
- **−** Non-TypeScript SDKs are listed as community-maintained

<sub>no GPU · Needs Node.js (npx create-ag-ui-app), An agent framework or backend · [Repo](https://github.com/ag-ui-protocol/ag-ui) · [▶️ Demo ↗](https://dojo.ag-ui.com/) · [📖 Docs ↗](https://docs.ag-ui.com/) · [🌐 Site ↗](https://ag-ui.com/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/ag-ui/)</sub>

<a name="eliza"></a>
### #&#8288;26 [eliza](https://github.com/elizaos/eliza) <sub>score [86](../README.md#-how-we-rank "Score 86/100. Adoption: widely used (85) · Freshness: active (100) · Maintenance: healthy (92) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 20k · MIT · Dec 2026</sub>

**Specification workspace for Eliza v4, an on-device agent OS built on Vibestack.**

This repository holds the Eliza v4 specification for Vibestack: requirements, Quint models and generated contracts for the kernel, agent host, device image, cloud services and assistant plugins. Agents run on the device, while the cloud handles identity, billing and model access. Implementation is in VibeLang and Effect, with verification through Quint, Dafny and Bombadil.

- **+** Formal specs with Quint models and Dafny proofs of safety obligations
- **+** Generated contracts and replay checks run through pnpm check and pnpm verify
- **+** MIT licensed, with recent commits and a release in November 2026
- **−** README covers specification and contributor workflow, not installing or running an assistant
- **−** Requires Node 26, pnpm 10.24.0 and Dafny 4.11, a narrow toolchain
- **−** Depends on the VibeLang and Vibestack toolchain, which is niche
- **−** Contribution rules are strict: full verify suite and before/after evidence required

<sub>Needs Node 26, pnpm 10.24.0, Dafny 4.11, Vibestack toolchain, Android 15+ emulator (password tests only) · [Repo](https://github.com/elizaos/eliza) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/eliza/)</sub>

<a name="parlant"></a>
### #&#8288;27 [parlant](https://github.com/emcie-co/parlant) <sub>score [86](../README.md#-how-we-rank "Score 86/100. Adoption: widely used (84) · Freshness: active (100) · Maintenance: healthy (88) · Agent-ready: minimal (45) (each out of 100, weighted). Click for how we rank.") · ⭐ 18k · Apache-2.0 · Nov 2026</sub>

**Python framework for customer-facing agents that follow policies.**

Parlant is a Python SDK and server for building customer-facing conversational agents. On each turn it selects the relevant policies, runs allowed tools, and writes a reply guided by canned responses, with optional checks on tool calls and messages. It includes a chat widget, human handoff, simulated test sessions, and a hosted Dashboard for monitoring.

- **+** Plain-language policies; only the relevant ones are put in front of the model each turn
- **+** Optional validation of replies and of tool calls such as refunds before they run
- **+** Supports OpenRouter, OpenAI, Anthropic, Gemini, LiteLLM and custom providers, no inference markup
- **+** Ships chat widget, human handoff, simulated test sessions and per-reply traceability
- **−** Agent behavior must be written in Python; other stacks reach it only over HTTP
- **−** Hosting, testing and analytics Dashboard is a flat monthly fee beyond development use
- **−** Aimed at customer-facing agents; README points to other frameworks for internal or coding agents
- **−** README centers a coding-agent workflow; hand-written setup gets a short example

<sub>no GPU · Needs LLM provider API key (OpenRouter by default), Parlant Dashboard project token · Models: OpenRouter, OpenAI, Anthropic, Gemini, LiteLLM · [Repo](https://github.com/emcie-co/parlant) · [📖 Docs ↗](https://www.parlant.io/docs/sdk/overview) · [🌐 Site ↗](https://www.parlant.io) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/parlant/)</sub>

<a name="nanobrowser"></a>
### #&#8288;28 [nanobrowser](https://github.com/nanobrowser/nanobrowser) <sub>score [86](../README.md#-how-we-rank "Score 86/100. Adoption: widely used (81) · Freshness: active (100) · Maintenance: healthy (81) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 15k · Apache-2.0 · Dec 2026</sub>

**Chrome and Edge extension that lets an LLM agent operate your browser tabs.**

Nanobrowser is a Chrome and Edge extension that runs a browser agent from a side panel. It reads pages, clicks, types and switches tabs using your own API key or a local model, and asks before it submits, sends, deletes or uploads. Actions go through chrome.debugger, with Puppeteer used to track frames, and each task runs in its own tab group.

- **+** Ask and Auto modes, plus per-site Allow, Ask or Block rules in Settings
- **+** Works with Anthropic, OpenAI, Gemini, Bedrock, OpenRouter, Ollama, LM Studio and OpenAI-compatible endpoints
- **+** Deterministic control layer: element IDs go stale instead of pointing at a different element
- **+** Runs several tasks side by side, each in its own tab group
- **−** Only Chrome and Edge are supported; Firefox, Safari, Brave, Arc and Opera are untested
- **−** Models must support tool calling; local models suit only simple tasks
- **−** README says prompt-injection protection is partial
- **−** Sends anonymous daily user and usage counts to the project

<sub>GPU optional · Needs Chrome or Edge, LLM API key or local model server (Ollama, LM Studio), Node.js 24 and pnpm 10 (build from source only) · Models: Anthropic, OpenAI, Google Gemini, AWS Bedrock, OpenRouter · [Repo](https://github.com/nanobrowser/nanobrowser) · [🌐 Site ↗](https://chromewebstore.google.com/detail/nanobrowser/imbddededgmcgfhfpcjmijokokekbkal) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/nanobrowser/)</sub>

<a name="camofox-browser"></a>
### #&#8288;29 [camofox-browser](https://github.com/jo-inc/camofox-browser) <sub>score [86](../README.md#-how-we-rank "Score 86/100. Adoption: popular (78) · Freshness: active (100) · Maintenance: healthy (100) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 13k · MIT · Nov 2026</sub>

**REST API browser server for agents, built on the Camoufox anti-detection Firefox fork.**

Wraps Camoufox, a Firefox fork that spoofs fingerprints at the C++ level, in a REST API for agents. It returns accessibility snapshots with stable element refs (e1, e2) instead of raw HTML, and offers search macros, cookie import, proxy with GeoIP, and per-user session isolation. It also ships as an OpenClaw plugin with 31 MCP/OpenClaw tools mirroring the HTTP API.

- **+** Fingerprint spoofing at Firefox C++ level rather than JS stealth shims
- **+** Accessibility snapshots with stable element refs, claimed ~90% smaller than raw HTML
- **+** Idle shutdown keeps memory near 40MB; runs on a Raspberry Pi or small VPS
- **+** Per-user session isolation, persisted cookies/localStorage, optional Playwright trace capture
- **−** Sends anonymized crash and hang telemetry by default; opt out via env variable
- **−** Docker build needs make or build.ps1; plain docker build is unsupported
- **−** First run downloads about 300MB Camoufox binary
- **−** Playwright video recording unavailable on Firefox; traces are the substitute

<sub>no GPU · Docker · Needs Camoufox, yt-dlp (optional), Docker (optional) · port 9377 · [Repo](https://github.com/jo-inc/camofox-browser) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/camofox-browser/)</sub>

<a name="spring-ai-alibaba"></a>
### #&#8288;30 [spring-ai-alibaba](https://github.com/alibaba/spring-ai-alibaba) <sub>score [86](../README.md#-how-we-rank "Score 86/100. Adoption: popular (76) · Freshness: active (100) · Maintenance: healthy (89) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 11k · Apache-2.0 · Dec 2026</sub>

**Java framework for multi-agent and graph workflow apps on Spring AI.**

Spring AI Alibaba is a Java framework built on Spring Boot and Spring AI. It provides a ReactAgent framework, built-in multi-agent patterns (Sequential, Parallel, Routing, Loop) and a graph runtime with checkpointing and streaming. It also supports A2A through Nacos and MCP, and includes an embedded debugging Studio.

- **+** Native Spring Boot and Spring AI integration via Maven BOMs and starters
- **+** Graph runtime with persistence, streaming, nested graphs and Mermaid/PlantUML export
- **+** ReactAgent has human approval, tool call limits and context compaction built in
- **+** A2A and MCP support with Nacos integration for distributed agents
- **−** Java only; needs JDK 17+ and Spring Boot 4.2.0
- **−** Quick-start example needs a DashScope (Bailian) API key
- **−** Admin visual platform lives in a separate repository
- **−** Contact channels listed are DingTalk and WeChat only

<sub>no GPU · Needs JDK 17+, Spring Boot 4.2.0, DashScope API key (for the example), Nacos (for A2A and dynamic config) · Models: DashScope, OpenAI · port 8080 · [Repo](https://github.com/alibaba/spring-ai-alibaba) · [📖 Docs ↗](https://java2ai.com/docs/overview) · [🌐 Site ↗](https://java2ai.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/spring-ai-alibaba/)</sub>

<a name="agentscope"></a>
### #&#8288;31 [agentscope](https://github.com/agentscope-ai/agentscope) <sub>score [85](../README.md#-how-we-rank "Score 85/100. Adoption: widely used (94) · Freshness: active (100) · Maintenance: healthy (89) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 38k · Apache-2.0 · Dec 2026</sub>

**Python framework for building tool-using agents, with a FastAPI service and web UI.**

AgentScope 2.0 is a Python 3.11+ SDK for composing ReAct agents from a toolkit (Python tools, MCP servers, skills), model clients, context middleware, memory and sandboxed workspaces. It also ships an agent service, a FastAPI backend with a pre-built web UI, adding multi-tenancy, multi-session isolation, agent teams, IM channels, a RAG service and scheduled tasks. The design relies on model reasoning rather than strict orchestration.

- **+** Many model providers: OpenAI, Anthropic, Gemini, DashScope, DeepSeek, Moonshot, Volcengine, xAI, Ollama
- **+** Sandbox backends include Docker, Bubblewrap, E2B, Daytona, K8s and Apple Container
- **+** Agent service adds multi-tenancy, SQL/NoSQL persistence, scheduling and Feishu/Discord channels
- **+** Permission system with human-in-the-loop confirmation and composable middleware hooks
- **−** Realtime voice and SOP features are marked experimental
- **−** Web UI needs a separate pnpm dev server; service is run from the examples folder
- **−** No Docker or compose files for the agent service
- **−** Quickstart uses a DashScope API key; local-only setup is not shown

<sub>no GPU · Needs Python 3.11+, pnpm (web UI), LLM provider API key or Ollama · Models: OpenAI, Anthropic, Gemini, DashScope, DeepSeek · [Repo](https://github.com/agentscope-ai/agentscope) · [📖 Docs ↗](https://docs.agentscope.io/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/agentscope/)</sub>

<a name="ego-lite"></a>
### #&#8288;32 [ego-lite](https://github.com/citrolabs/ego-lite) <sub>score [85](../README.md#-how-we-rank "Score 85/100. Adoption: widely used (91) · Freshness: active (100) · Maintenance: fair (77) · Agent-ready: minimal (45) (each out of 100, weighted). Click for how we rank.") · ⭐ 30k · MIT · Dec 2026</sub>

**Desktop browser that AI agents drive through isolated per-agent Spaces.**

ego lite is a Chromium-based desktop browser for macOS and Windows that gives each AI agent its own isolated Space, so agents work in the background while you keep browsing. Agents such as Claude Code, Codex or Cursor connect through the `ego-browser` skill, which exposes snapshot, fill, click, wait, navigate and capture as in-page JavaScript functions. The repository holds the MIT-licensed skill and docs; the browser itself is a separate free download.

- **+** Per-agent Spaces let several agents run in parallel without taking over your tabs
- **+** Agent writes one JavaScript snippet per multi-step task, not a command-by-command loop
- **+** Optional Chrome data migration gives agents your existing logins, cookies and extensions
- **+** Works with any agent CLI that supports skills, installable via npx skills add
- **−** Runs on macOS and Windows only; Linux is just on the roadmap
- **−** Browser binary is a separate download, not built from this MIT repository
- **−** Benchmark of 31 tasks is self-run by the authors against four other tools
- **−** Experience-accumulation reusable skills feature is marked coming soon

<sub>Needs Agent CLI (Claude Code, Codex, Cursor or custom), ego lite desktop browser app · Models: Model-agnostic; depends on the agent CLI · [Repo](https://github.com/citrolabs/ego-lite) · [📖 Docs ↗](https://lite.ego.app/document/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/ego-lite/)</sub>

<a name="pipecat"></a>
### #&#8288;33 [pipecat](https://github.com/pipecat-ai/pipecat) <sub>score [85](../README.md#-how-we-rank "Score 85/100. Adoption: widely used (84) · Freshness: active (100) · Maintenance: healthy (84) · Agent-ready: minimal (45) (each out of 100, weighted). Click for how we rank.") · ⭐ 18k · BSD-2-Clause · Dec 2026</sub>

**Python framework for real-time voice and multimodal agent pipelines.**

Pipecat is a Python framework that chains speech-to-text, LLM, text-to-speech and speech-to-speech services into streaming pipelines, using transports such as WebSockets and WebRTC. It also supports multi-agent setups with handoff, parallel fan-out and distributed workers, plus Pipecat Flows for structured conversations. Client SDKs, a CLI, a debugger and telephony examples surround the core library.

- **+** Many pluggable providers: about 25 STT, 27 LLM and 35 TTS services listed
- **+** Client SDKs for JavaScript, React, React Native, Swift, Kotlin, C++ and ESP32
- **+** Telephony examples for Twilio, Telnyx, Plivo, Vonage, Genesys and Daily SIP
- **+** Includes Pipecat Flows, a CLI, the Whisker debugger and the Tail terminal dashboard
- **−** Most listed STT, LLM and TTS services are hosted APIs needing separate keys
- **−** Library only: no ready-made end-user app or chat UI included
- **−** CLI and skills steer production deployment toward Pipecat Cloud

<sub>GPU optional · Needs Python, STT, LLM and TTS provider APIs · Models: Ollama, OpenAI, Anthropic, Gemini, Whisper · [Repo](https://github.com/pipecat-ai/pipecat) · [📖 Docs ↗](https://docs.pipecat.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/pipecat/)</sub>

<a name="stickman-video-director"></a>
### #&#8288;34 [stickman-video-director](https://github.com/kaomei/stickman-video-director) <sub>score [85](../README.md#-how-we-rank "Score 85/100. Adoption: popular (80) · Freshness: active (100) · Maintenance: healthy (100) · Agent-ready: none (15) (each out of 100, weighted). Click for how we rank.") · ⭐ 14k · MIT · Dec 2026</sub>

**Agent Skill that turns a topic or script into stickman explainer videos.**

An installable Skill for AI assistants (Codex, Claude Code, Cursor and similar) that plans stickman videos from a topic, link or script. Director Mode produces a treatment, storyboards and per-scene prompts for an external video generator such as Google Flow, Runway, Luma or Kling. Autopilot Mode runs inside a coding agent to generate illustrated scenes, voiceover, captions and sound effects, then renders a finished video.

- **+** Two workflows: prompt-only Director Mode and end-to-end Autopilot rendering for 10+ minute videos
- **+** Ten visual styles, each with animated example clips
- **+** Supports 9:16, 16:9 and 1:1 aspect ratios and a choice of narration language
- **+** Script and 20-second preview approval steps before the full render
- **−** Director Mode clips must be generated in third-party video tools, then edited by hand
- **−** Autopilot needs a coding agent with file and terminal access; results vary by agent
- **−** Image generation and voiceover providers are not named in the visible README
- **−** Author recommends Codex; other agents may differ from the showcase output

<sub>Needs Codex, Claude Code, Cursor or similar coding agent, Google Flow, Runway, Luma or Kling (Director Mode), CapCut or Premiere (Director Mode editing) · [Repo](https://github.com/kaomei/stickman-video-director) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/stickman-video-director/)</sub>

<a name="harness-sdk"></a>
### #&#8288;35 [harness-sdk](https://github.com/strands-agents/harness-sdk) <sub>score [85](../README.md#-how-we-rank "Score 85/100. Adoption: popular (71) · Freshness: active (100) · Maintenance: healthy (84) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 9.6k · Apache-2.0 · Dec 2026</sub>

**Python and TypeScript SDK for building agents with a built-in agent loop.**

Strands Agents is a monorepo with Python and TypeScript SDKs that run the agent loop in your own process, with no hosted control plane. It covers tools, MCP, structured output, multi-agent patterns, sessions, memory, guardrails, tracing and evals. A higher-level harness package (create_harness / createHarness) assembles an agent with preset defaults for model, tools, memory and context management.

- **+** Same agent API in Python (3.10+) and TypeScript (Node.js 22+)
- **+** Providers include Bedrock, Anthropic, OpenAI, Gemini and Ollama, plus custom ones
- **+** Turn limits, token budgets, cancellation and hooks to intercept each loop step
- **+** Harness gives a preassembled agent in one call; SDK lets you own the loop
- **−** TypeScript SDK defaults to Amazon Bedrock, so AWS credentials or another model are needed
- **−** Two layers (harness and SDK) in one monorepo add choices to learn
- **−** Bidirectional streaming is documented for Python only
- **−** Some integration tests need AWS resources provisioned through a CDK stack

<sub>no GPU · Needs Model provider credentials (Amazon Bedrock by default in TypeScript SDK) · Models: Amazon Bedrock, Anthropic, OpenAI, Gemini, Ollama · [Repo](https://github.com/strands-agents/harness-sdk) · [📖 Docs ↗](https://strandsagents.com/docs/user-guide/quickstart/overview/) · [🌐 Site ↗](https://strandsagents.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/harness-sdk/)</sub>

<a name="adk-go"></a>
### #&#8288;36 [adk-go](https://github.com/google/adk-go) <sub>score [85](../README.md#-how-we-rank "Score 85/100. Adoption: popular (70) · Freshness: active (100) · Maintenance: healthy (91) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 9.1k · Apache-2.0 · Dec 2026</sub>

**Code-first Go toolkit for building and orchestrating multi-agent applications.**

ADK Go is Google's Agent Development Kit for Go, installed as the module google.golang.org/adk/v2. Agent logic, tools and multi-agent composition are defined directly in Go code. It is optimized for Gemini but described as model-agnostic and deployment-agnostic, with containerized deployment aimed at Google Cloud Run.

- **+** Agents, tools and orchestration are plain Go, so they can be tested and versioned like other code
- **+** Composes multiple specialized agents into larger systems
- **+** Sibling ADKs exist for Python, Java, Kotlin and TypeScript
- **+** Apache-2.0 licensed, with recent commits and a release in October 2026
- **−** README names no model providers besides Gemini optimization
- **−** Requires a very recent Go toolchain (1.26.10 or later)
- **−** README has no code example or quickstart, only links to docs and samples
- **−** Deployment guidance in the README centers on Google Cloud Run

<sub>Needs Go 1.26.10+ · Models: Gemini · [Repo](https://github.com/google/adk-go) · [📖 Docs ↗](https://google.github.io/adk-docs/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/adk-go/)</sub>

<a name="stagehand"></a>
### #&#8288;37 [stagehand](https://github.com/browserbase/stagehand) <sub>score [84](../README.md#-how-we-rank "Score 84/100. Adoption: widely used (89) · Freshness: active (100) · Maintenance: healthy (82) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 26k · MIT · Dec 2026</sub>

**Playwright-style SDK that drives browsers with act, observe and extract calls.**

Stagehand is an SDK for TypeScript, Python and Go that drives Chrome through Playwright-style methods plus natural-language act(), observe() and extract() calls. extract() returns schema-validated data, and observe() returns real selectors so credentials can be filled without reaching the model. It runs on a local Chrome or on the hosted Browserbase service.

- **+** Same browser driver API in TypeScript, Python and Go
- **+** observe() returns selectors, so login credentials stay out of model prompts
- **+** extract() validates output against Zod, Pydantic or Go types
- **+** Runs on a local Chrome with a persistent user data directory
- **−** Caching, model gateway, proxies and session recordings need the Browserbase service
- **−** Local runs need Chrome installed and an LLM provider API key
- **−** Hosted MCP server requires a Browserbase API key
- **−** Speed and self-healing claims come without benchmarks in the README

<sub>no GPU · Needs Chrome, LLM provider API key, Browserbase (optional) · Models: OpenAI (openai/gpt-5.4-mini in examples), Browserbase Model Gateway · [Repo](https://github.com/browserbase/stagehand) · [📖 Docs ↗](https://docs.stagehand.dev) · [🌐 Site ↗](https://stagehand.dev) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/stagehand/)</sub>

<a name="runanywhere-sdks"></a>
### #&#8288;38 [runanywhere-sdks](https://github.com/runanywhereai/runanywhere-sdks) <sub>score [84](../README.md#-how-we-rank "Score 84/100. Adoption: popular (74) · Freshness: active (100) · Maintenance: fair (78) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 10k · custom license · Dec 2026</sub>

**On-device LLM, speech, vision and RAG SDKs for mobile, web and desktop.**

Eight SDKs (Swift, Kotlin, Flutter, React Native, Web, Electron, Python, and the wally CLI) over one C++ core. A capability registry picks an engine per device: QHexRT on Snapdragon Hexagon NPU, MLX on Apple silicon, llama.cpp, sherpa + ONNX, or Core ML. It covers LLM chat, VLM, STT, TTS, voice agents, embeddings, RAG and image generation, all run locally.

- **+** One API across Swift, Kotlin, Flutter, React Native, Web, Electron and Python
- **+** Engine routing per device: Hexagon NPU, MLX, llama.cpp (Metal, CUDA opt-in, WebGPU)
- **+** Covers LLM, VLM, STT, TTS, VAD, embeddings, RAG, structured output and tool calling
- **+** wally CLI serves an OpenAI-compatible API on :8080
- **−** Maturity varies: Flutter, React Native and Web are beta, Electron preview, Python alpha
- **−** Python SDK has stubs for voice agent, image generation and LoRA
- **−** Wake-word detection is not implemented in any SDK
- **−** Custom license (NOASSERTION detected); terms need review before commercial use

<sub>GPU optional · Models: GGUF, safetensors (MLX), ONNX, Core ML · port 8080 · [Repo](https://github.com/runanywhereai/runanywhere-sdks) · [📖 Docs ↗](https://docs.runanywhere.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/runanywhere-sdks/)</sub>

<a name="flue"></a>
### #&#8288;39 [flue](https://github.com/withastro/flue) <sub>score [84](../README.md#-how-we-rank "Score 84/100. Adoption: popular (70) · Freshness: active (100) · Maintenance: healthy (99) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 8.8k · Apache-2.0 · Dec 2026</sub>

**TypeScript framework for building autonomous agents with sandboxes, skills and tools.**

Flue is a TypeScript agent harness where an agent is a function that composes a model, a sandbox, skills and tools through hooks such as useModel and useSandbox. It provides sessions, subagents, MCP tool connections, durable recovery of accepted work and channel events from Slack, Teams, Discord and GitHub. Agents run locally via CLI or deploy to Node.js, Cloudflare Workers, GitHub Actions, GitLab CI/CD, Daytona or Render.

- **+** Agent defined as a single function composing model, sandbox, skills and tools
- **+** Deploys to Node.js, Cloudflare Workers, GitHub Actions, GitLab CI/CD, Daytona and Render
- **+** Durable recovery of accepted work after failures and restarts
- **+** OpenTelemetry, Braintrust and Sentry observability; optional Postgres persistence adapter
- **−** TypeScript only; no other language runtimes mentioned
- **−** No Docker image or compose file in the repository
- **−** Example uses a hosted Anthropic model; local model support is not shown
- **−** Split across several packages (runtime, vite, cli, sdk, postgres), adding setup surface

<sub>no GPU · Needs Node.js, Postgres (optional persistence adapter) · Models: Anthropic (claude-sonnet-4-6 in example) · [Repo](https://github.com/withastro/flue) · [📖 Docs ↗](https://flueframework.com/docs/guide/building-agents/) · [🌐 Site ↗](https://flueframework.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/flue/)</sub>

<a name="open-multi-agent"></a>
### #&#8288;40 [open-multi-agent](https://github.com/open-multi-agent/open-multi-agent) <sub>score [84](../README.md#-how-we-rank "Score 84/100. Adoption: popular (65) · Freshness: active (100) · Maintenance: healthy (93) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 7.2k · MIT · Dec 2026</sub>

**TypeScript runtime for multi-agent teams with approval gates and offline run review.**

OMA is a TypeScript library that coordinates teams of agents. In runTeam(), one model call plans a task graph, a deterministic scheduler executes it, and a second call writes the final answer. It adds durable human approvals, a run journal checked offline with verifyRun(), and an offline Run Viewer. It has no telemetry or hosted backend.

- **+** Three modes: runAgent, runTasks for explicit pipelines, runTeam for goal-planned task graphs
- **+** Approval gates before plans, tasks or tool calls; persistent storage lets restarts resume
- **+** Offline Run Viewer and run journal; no telemetry or hosted control plane
- **+** Egress policy (offline or allowlist) checked before built-in adapters connect
- **−** TypeScript and Node.js only; Node 20 is upstream-EOL and slated for removal
- **−** Approval UI and notifications must be built by the application
- **−** verifyRun() checks consistency only; it does not prove the journal was never edited
- **−** Process and ACP external-agent backends sit outside the egress policy

<sub>no GPU · Needs Node.js 20+ · Models: Anthropic, OpenAI, Azure OpenAI, Bedrock, Gemini · [Repo](https://github.com/open-multi-agent/open-multi-agent) · [📖 Docs ↗](https://open-multi-agent.com/getting-started/introduction/?utm_source=github&utm_medium=readme) · [🌐 Site ↗](https://open-multi-agent.com/?utm_source=github&utm_medium=readme) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/open-multi-agent/)</sub>

<a name="ruby-llm"></a>
### #&#8288;41 [ruby_llm](https://github.com/crmne/ruby_llm) <sub>score [84](../README.md#-how-we-rank "Score 84/100. Adoption: popular (52) · Freshness: active (100) · Maintenance: healthy (99) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.5k · MIT · Dec 2026</sub>

**Ruby library for chat, tools, agents and evals across 23 LLM providers.**

RubyLLM is a Ruby gem with one API for chat, streaming, attachments, structured output, embeddings, and image, video and audio calls across 23 providers plus any OpenAI-compatible endpoint. It adds tools, agents, MCP, evaluations and a Rails integration with Active Record persistence, Hotwire streaming and an optional generated chat UI. Version 2.2 adds sandboxed code execution and skills.

- **+** One API covers 23 providers, including Ollama and OpenAI-compatible endpoints
- **+** Rails generators give Active Record chat persistence and a working chat UI
- **+** Built-in evaluations, cost tracking and OpenTelemetry tracing
- **+** Embeddings, reranking, OCR, moderation, image, video and speech share the same API
- **−** Ruby only; no bindings for other languages
- **−** OCR, video and reranking need API keys from specific providers
- **−** Rails is the documented persistence path; non-Rails storage is not described
- **−** Large 2.2 feature surface means more to learn than a thin client

<sub>no GPU · Docker · Needs Ruby, Provider API keys, Rails (optional) · Models: OpenAI, Anthropic, Gemini, VertexAI, Bedrock · [Repo](https://github.com/crmne/ruby_llm) · [📖 Docs ↗](https://rubyllm.com/getting-started/) · [🌐 Site ↗](https://rubyllm.com/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/ruby-llm/)</sub>

<a name="agent-s"></a>
### #&#8288;42 [agent-s](https://github.com/simular-ai/agent-s) <sub>score [83](../README.md#-how-we-rank "Score 83/100. Adoption: popular (79) · Freshness: active (100) · Maintenance: fair (74) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 13k · Apache-2.0 · Dec 2026</sub>

**Computer-use agent that clicks and types in desktop apps from plain-English tasks.**

Agent S takes a plain-English task, reads the screen, and completes it by clicking, typing and scrolling in ordinary desktop and web apps on macOS, Windows and Linux. It ships as a Python library (gui-agents, current agent Agent S3) and as a macOS app for Apple Silicon with a Linux VM sandbox. Inference can run on-device through Ollama or go to hosted models such as OpenRouter.

- **+** Runs on macOS, Windows and Linux via the gui-agents Python library
- **+** macOS app can run fully on-device with a Linux VM sandbox and local Ollama model
- **+** Documents benchmark results: Agent S3 at 72.60% on OSWorld, with papers for each version
- **+** Multiple agent generations (S1 to S4) kept in the repo with separate READMEs
- **−** Desktop app is macOS only, requiring Apple Silicon and macOS 14 or later
- **−** The production agent (Sai) and the Simular API are hosted services, not in this repo
- **−** Versions are split across several subdirectories, so setup differs per agent

<sub>Needs Ollama (optional, for on-device inference), OpenRouter (optional, hosted inference), Linux VM sandbox (macOS app) · Models: Ollama local models, OpenRouter, Claude Code, DeepSeek, Qwen3.8-27B (Agent S4) · [Repo](https://github.com/simular-ai/agent-s) · [📖 Docs ↗](https://platform.simular.ai/documentation) · [🌐 Site ↗](https://www.simular.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/agent-s/)</sub>

<a name="praisonai"></a>
### #&#8288;43 [praisonai](https://github.com/mervinpraison/praisonai) <sub>score [83](../README.md#-how-we-rank "Score 83/100. Adoption: popular (74) · Freshness: active (100) · Maintenance: healthy (93) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 11k · MIT · Dec 2026</sub>

**Python multi-agent framework with bots, coding agent, MCP server and fine-tuning.**

PraisonAI is a Python framework for building agents and multi-agent flows (AgentFlow, AgentTeam, YAML workflows) with memory, knowledge, tools and MCP. Companion packages add a Telegram/Discord/Slack/WhatsApp bot, a terminal coding agent, an MCP server for Cursor and Claude Desktop, and a fine-tuning tool. Agents run on cloud providers or local models via Ollama, vLLM or LM Studio, and tools can run in Docker, E2B, Modal and other sandboxes.

- **+** Runs fully offline with Ollama, vLLM or LM Studio, no API key needed
- **+** Flow patterns: route, parallel, loop, repeat, handoffs, also expressible in YAML
- **+** Tools can execute in Docker, E2B, Modal, Daytona, Fly.io, SSH or subprocess
- **+** Separate pip packages for core, bot, code, MCP and train; install only what you need
- **−** Broad scope across many packages; the README spreads over several products
- **−** Private AI handover for regulated teams is early access, via contact form
- **−** Whole-agent run_on hosting is limited to some runtimes; e2b cannot host an agent loop

<sub>GPU optional · Docker + Compose · Needs Ollama (optional, for local models), Docker (optional, for sandboxes) · Models: OpenAI, Anthropic, Ollama, vLLM, LM Studio · [Repo](https://github.com/mervinpraison/praisonai) · [📖 Docs ↗](https://praison.ai/docs) · [🌐 Site ↗](https://praison.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/praisonai/)</sub>

<a name="eve"></a>
### #&#8288;44 [vercel/eve](https://github.com/vercel/eve) <sub>score [83](../README.md#-how-we-rank "Score 83/100. Adoption: popular (61) · Freshness: active (100) · Maintenance: healthy (93) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 6.3k · Apache-2.0 · Dec 2026</sub>

**TypeScript framework for durable agents defined as files in an agent/ directory.**

eve is a TypeScript framework where an agent is defined by a conventional directory: instructions.md, typed tools, on-demand skills, message channels (HTTP, Slack, Discord) and cron schedules. It scaffolds with `npx eve@latest init` and picks models by AI Gateway model ID. Web Chat can be added with Vercel sign-in, and `eve deploy` publishes the agent.

- **+** Agent layout is plain files: instructions.md, tools/, skills/, channels/, schedules/
- **+** Tools are typed functions defined with defineTool and Zod input schemas
- **+** Built-in channels for HTTP, Slack and Discord, plus cron schedules
- **+** Package ships its docs in node_modules/eve/docs for coding agents
- **−** Models are selected by AI Gateway model ID, tying setup to that gateway
- **−** Web Chat sign-in and deploy flow are built around Vercel projects
- **−** No Docker or compose files provided for self-hosting
- **−** Local model support is not described in the README

<sub>no GPU · Needs Node.js and npm, Vercel AI Gateway, Vercel project (for Web Chat and deploy) · Models: AI Gateway model IDs (e.g. openai/gpt-5.6-terra) · [Repo](https://github.com/vercel/eve) · [📖 Docs ↗](https://eve.dev/docs) · [🌐 Site ↗](https://eve.dev/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/eve/)</sub>

<a name="dspy"></a>
### #&#8288;45 [dspy](https://github.com/stanfordnlp/dspy) <sub>score [82](../README.md#-how-we-rank "Score 82/100. Adoption: widely used (95) · Freshness: active (100) · Maintenance: fair (79) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 40k · MIT · Dec 2026</sub>

**Python framework for building LM programs and optimizing their prompts and weights.**

DSPy lets you write LM pipelines as modular Python code instead of hand-written prompts. It includes optimizers that tune prompts and weights against a metric, covering use cases from classifiers to RAG pipelines and agent loops. LM access goes through bundled native lm15 engines, with no LiteLLM dependency.

- **+** Optimizers tune prompts and weights from code and metrics, replacing manual prompt editing
- **+** Compositional Python modules for classifiers, RAG pipelines and agent loops
- **+** Backed by published papers, including GEPA and MIPRO
- **+** Installs with a single pip command, MIT licensed
- **−** README defers nearly all usage detail to the external docs site
- **−** LM layer moved off LiteLLM to lm15, with breaking changes to provider options
- **−** Custom LMs, text completions and embeddings need migration per the guide
- **−** Declarative module and optimizer model has a learning curve versus plain prompting

<sub>Needs Python, lm15 (bundled) · Models: provider LMs via bundled lm15 engines · [Repo](https://github.com/stanfordnlp/dspy) · [📖 Docs ↗](https://dspy.ai) · [🌐 Site ↗](https://dspy.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/dspy/)</sub>

<a name="smolagents"></a>
### #&#8288;46 [smolagents](https://github.com/huggingface/smolagents) <sub>score [82](../README.md#-how-we-rank "Score 82/100. Adoption: widely used (92) · Freshness: active (100) · Maintenance: fair (71) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 31k · Apache-2.0 · Dec 2026</sub>

**Python library for agents that write their actions as code.**

smolagents is a Python library from Hugging Face for building agents. Its CodeAgent writes tool calls as Python snippets inside a ReAct loop, and a ToolCallingAgent using JSON actions is also included. Core logic in agents.py is under 1,000 lines. Models can be local (transformers, Ollama, llama.cpp), Hub providers, LiteLLM or OpenAI-compatible APIs.

- **+** Core agent logic is under 1,000 lines, so it is easy to read and modify
- **+** Works with transformers, llama.cpp, LiteLLM, OpenAI-compatible, Azure and Bedrock models
- **+** Imports tools from MCP servers, LangChain and Hub Spaces; agents can be pushed to the Hub
- **+** Sandboxed code execution via E2B, Blaxel, Modal or Docker
- **−** Built-in LocalPythonExecutor is not a security boundary; a sandbox is needed for untrusted code
- **−** Managed sandbox options (E2B, Blaxel, Modal) are third-party cloud services
- **−** Code-action advantage over JSON tool calls rests on the project's own cited papers
- **−** Python only; no bundled web UI or server for deployment

<sub>GPU optional · Docker · Needs E2B, Blaxel, Modal or Docker (sandboxed execution), LLM provider or local model · Models: transformers, Ollama, llama.cpp, Hugging Face Inference Providers, LiteLLM · [Repo](https://github.com/huggingface/smolagents) · [📖 Docs ↗](https://huggingface.co/docs/smolagents) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/smolagents/)</sub>

<a name="semantic-kernel"></a>
### #&#8288;47 [semantic-kernel](https://github.com/microsoft/semantic-kernel) <sub>score [82](../README.md#-how-we-rank "Score 82/100. Adoption: widely used (91) · Freshness: active (100) · Maintenance: healthy (82) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 29k · MIT · Dec 2026</sub>

**Model-agnostic SDK for building agents and plugins in C#, Python and Java.**

Semantic Kernel is a Microsoft SDK for building LLM agents and multi-agent systems in Python, .NET and Java. It provides chat-completion agents, plugins (native functions, prompt templates, OpenAPI, MCP), vector store connectors and a process framework for workflows. The README states it has been succeeded by Microsoft Agent Framework 1.0 and links a migration guide.

- **+** Same agent and plugin model across Python, .NET and Java
- **+** Connectors for OpenAI, Azure OpenAI, Hugging Face, NVIDIA, Ollama, LMStudio and ONNX
- **+** Plugins from native code, prompt templates, OpenAPI specs or MCP
- **+** Vector store integrations include Azure AI Search, Elasticsearch and Chroma
- **−** README says Microsoft Agent Framework is the successor, so new work points elsewhere
- **−** Java support lives in a separate repository with its own build steps
- **−** Examples use Azure OpenAI and OpenAI; local model setup is not shown
- **−** Requires .NET 10+ or Python 3.11 to 3.14, which excludes older runtimes

<sub>no GPU · Needs OpenAI or Azure OpenAI API key, or a local model runtime · Models: OpenAI, Azure OpenAI, Hugging Face, NVIDIA, Ollama · [Repo](https://github.com/microsoft/semantic-kernel) · [📖 Docs ↗](https://learn.microsoft.com/en-us/semantic-kernel/get-started/quick-start-guide) · [🌐 Site ↗](https://aka.ms/sk/learn) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/semantic-kernel/)</sub>

<a name="mobilerun"></a>
### #&#8288;48 [mobilerun](https://github.com/droidrun/mobilerun) <sub>score [82](../README.md#-how-we-rank "Score 82/100. Adoption: popular (74) · Freshness: active (100) · Maintenance: healthy (89) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 10k · MIT · Dec 2026</sub>

**LLM agent framework that drives real Android and iOS devices.**

Mobilerun runs LLM agents that operate Android and iOS devices by reading accessibility trees and screenshots, then tapping, swiping and typing. It is used through a `mobilerun run "<task>"` CLI, a terminal UI, Docker or a Python API, with an optional manager-executor reasoning mode and structured output. Local control goes through a Portal app on the device; a separate Mobilerun Cloud offers hosted phones.

- **+** Supports Android devices and emulators, iPhones over USB, and the iOS Simulator
- **+** Works with OpenAI, Anthropic, Gemini, xAI, Ollama, DeepSeek, OpenRouter and OpenAI-compatible APIs
- **+** Vision-only mode handles apps that expose no accessibility tree
- **+** Traces with Arize Phoenix or Langfuse; custom tools and structured output
- **−** Requires ADB, USB debugging and a Portal app installed on the device
- **−** Python 3.14 is not supported; needs >=3.11,<3.14
- **−** Hosted phones, scheduling and fleet features are in the Cloud product
- **−** iOS real-device control depends on a separate mobilerun-ios component

<sub>no GPU · Docker · Needs ADB, Mobilerun Portal app, mobilerun-ios (iPhone), LLM provider API or Ollama · Models: OpenAI, Anthropic, Gemini, xAI, Ollama · [Repo](https://github.com/droidrun/mobilerun) · [📖 Docs ↗](https://docs.mobilerun.ai) · [🌐 Site ↗](https://mobilerun.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/mobilerun/)</sub>

<a name="rig"></a>
### #&#8288;49 [rig](https://github.com/0xplaygrounds/rig) <sub>score [82](../README.md#-how-we-rank "Score 82/100. Adoption: popular (71) · Freshness: active (100) · Maintenance: healthy (94) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 9.5k · MIT · Dec 2026</sub>

**Rust library for LLM apps, plus a terminal coding agent.**

Rig is a Rust library that puts over 20 model providers and a dozen vector stores behind one interface, with agents, tools, streaming, typed hooks and OpenTelemetry GenAI tracing. It also ships `rig`, a terminal coding agent whose tools, commands and sessions are Bevy plugins. rig-core and rig-agent build for browser WASM.

- **+** Over 20 providers and a dozen vector stores behind one Rust interface
- **+** Covers completion, embedding, transcription, audio and image models
- **+** MCP tools via rig-rmcp; local models via rig-candle and local embeddings via rig-fastembed
- **+** rig-core and rig-agent compile to browser WASM
- **−** Pre-1.0: releases break APIs, so upgrades need MIGRATING.md
- **−** Rust only; no bindings for other languages are listed
- **−** Coding agent needs Rust 1.97.1+ and runs on Linux and macOS only
- **−** First `cargo install rig` builds the agent, which takes several minutes

<sub>GPU optional · Needs Rust 1.97.1+ (coding agent), Provider API key such as OPENAI_API_KEY · Models: OpenAI, 20+ providers, AWS Bedrock, Vertex AI, Gemini gRPC · [Repo](https://github.com/0xplaygrounds/rig) · [📖 Docs ↗](https://docs.rs/rig) · [🌐 Site ↗](https://rig.rs/docs) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/rig/)</sub>

<a name="flowgram-ai"></a>
### #&#8288;50 [flowgram.ai](https://github.com/bytedance/flowgram.ai) <sub>score [82](../README.md#-how-we-rank "Score 82/100. Adoption: popular (69) · Freshness: active (100) · Maintenance: fair (76) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 8.7k · MIT · Dec 2026</sub>

**TypeScript toolkit for embedding visual workflow editors in your own product.**

FlowGram is a set of TypeScript packages for building a node-based workflow editor: free-layout and fixed-layout canvases, a node form engine, and a variable scope engine with type inference. It includes prebuilt nodes such as LLM, Condition and Code Editor. A separate FlowGram Desktop preview for macOS and Windows builds and runs workflows through chat and a canvas.

- **+** Two canvas modes: free layout and fixed layout with branch and loop nodes
- **+** Form engine covers validation, linkage and side effects for node config
- **+** Variable engine provides scope chains and type inference across nodes
- **+** Scaffold with npx @flowgram.ai/create-app; MIT license; used by Coze Studio
- **−** Front-end toolkit, not a hosted workflow server; you build the platform around it
- **−** Desktop app is a preview; installers are unsigned and macOS builds not notarized
- **−** Desktop installers listed only for macOS and Windows, no Linux build

<sub>no GPU · Needs Node.js, npm · port 3000 · [Repo](https://github.com/bytedance/flowgram.ai) · [▶️ Demo ↗](https://codesandbox.io/p/github/louisyoungx/flowgram-demo/main) · [📖 Docs ↗](https://flowgram.ai/guide/getting-started/introduction.html) · [🌐 Site ↗](https://flowgram.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/flowgram-ai/)</sub>

<a name="openai-agents-js"></a>
### #&#8288;51 [openai-agents-js](https://github.com/openai/openai-agents-js) <sub>score [82](../README.md#-how-we-rank "Score 82/100. Adoption: known (49) · Freshness: active (100) · Maintenance: healthy (100) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.2k · MIT · Dec 2026</sub>

**TypeScript SDK for multi-agent workflows with handoffs, guardrails and tracing.**

OpenAI's TypeScript SDK for building agents in code. It covers text agents, sandbox agents with a filesystem workspace, and realtime voice agents, with tools (functions, MCP, hosted), handoffs, guardrails, human-in-the-loop, sessions and built-in tracing. It is described as provider-agnostic and runs on Node.js 22+, Deno and Bun.

- **+** Built-in tracing, guardrails, sessions and human-in-the-loop without extra libraries
- **+** Realtime agents connect browser microphone and audio output via WebRTC
- **+** Sandbox agents can use local Unix, Docker or hosted sandbox clients
- **+** Runs on Node.js 22+, Deno and Bun; MIT licensed
- **−** Cloudflare Workers support is experimental and needs nodejs_compat
- **−** Pull requests accepted only from repository collaborators
- **−** UnixLocalSandboxClient works only on macOS and Linux; Windows needs Docker or hosted
- **−** Examples and defaults center on OpenAI APIs and an OPENAI_API_KEY

<sub>no GPU · Needs Node.js 22+, zod, OPENAI_API_KEY · Models: OpenAI APIs, other providers (unspecified) · [Repo](https://github.com/openai/openai-agents-js) · [📖 Docs ↗](https://openai.github.io/openai-agents-js) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/openai-agents-js/)</sub>

<a name="langchainjs"></a>
### #&#8288;52 [langchainjs](https://github.com/langchain-ai/langchainjs) <sub>score [81](../README.md#-how-we-rank "Score 81/100. Adoption: widely used (84) · Freshness: active (100) · Maintenance: fair (76) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 18k · MIT · Dec 2026</sub>

**TypeScript framework for building LLM apps and agents with swappable model integrations.**

LangChain.js is a TypeScript library that gives agents, chat models, embeddings, vector stores and retrievers a common interface, with integrations for many providers. It runs on Node.js 20, 22 and 24, Cloudflare Workers, Deno, Bun, Vercel/Next.js and in the browser. Deep Agents (higher-level) and LangGraph.js (lower-level orchestration) are separate packages built on or alongside it.

- **+** Runs on Node.js (ESM and CommonJS), Deno, Bun, Cloudflare Workers, Supabase Edge and browsers
- **+** Common interface across models, embeddings, vector stores and retrievers makes providers swappable
- **+** Large integration library covering model providers, tools and vector stores
- **+** Pairs with LangGraph.js for orchestration and Deep Agents for planning and subagents
- **−** Monitoring and evaluation depend on LangSmith, a separate hosted product
- **−** Abstraction layers add indirection over direct provider SDK calls
- **−** Advanced orchestration requires learning a second package, LangGraph.js
- **−** README gives no resource requirements or version-compatibility details for integrations

<sub>no GPU · Needs Node.js 20/22/24 or Deno/Bun, LLM provider API · Models: Multiple providers via integrations · [Repo](https://github.com/langchain-ai/langchainjs) · [📖 Docs ↗](https://docs.langchain.com/oss/javascript/langchain/overview) · [🌐 Site ↗](https://www.langchain.com/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/langchainjs/)</sub>

<a name="instructor"></a>
### #&#8288;53 [instructor](https://github.com/567-labs/instructor) <sub>score [81](../README.md#-how-we-rank "Score 81/100. Adoption: widely used (80) · Freshness: active (100) · Maintenance: fair (76) · Agent-ready: minimal (40) (each out of 100, weighted). Click for how we rank.") · ⭐ 14k · MIT · Nov 2026</sub>

**Python library that returns Pydantic-validated structured output from LLM calls.**

Instructor wraps LLM provider clients so a chat completion call takes a Pydantic `response_model` and returns a validated, typed object. Failed validations are retried with the error message fed back to the model, and partial objects can be streamed. One `from_provider` interface covers OpenAI, Anthropic, Google, Groq and Ollama, with ports in TypeScript, Ruby, Go, Elixir and Rust.

- **+** Same `response_model` call across OpenAI, Anthropic, Google, Groq and Ollama
- **+** Automatic retries on Pydantic validation failure via `max_retries`
- **+** Streams partial objects with `Partial[Model]`
- **+** Installs with pip, uv or poetry; no server to run
- **−** Extraction only; README points to PydanticAI for agents, tools and evals
- **−** No built-in observability or tracing
- **−** Retries add extra LLM calls, raising cost and latency on failures
- **−** Other language ports are listed as separate implementations with their own docs

<sub>no GPU · Needs Pydantic, LLM provider API or local Ollama · Models: OpenAI, Anthropic, Google, Groq, Ollama · [Repo](https://github.com/567-labs/instructor) · [📖 Docs ↗](https://python.useinstructor.com) · [🌐 Site ↗](https://python.useinstructor.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/instructor/)</sub>

<a name="baml"></a>
### #&#8288;54 [baml](https://github.com/boundaryml/baml) <sub>score [81](../README.md#-how-we-rank "Score 81/100. Adoption: popular (72) · Freshness: active (100) · Maintenance: healthy (82) · Agent-ready: minimal (45) (each out of 100, weighted). Click for how we rank.") · ⭐ 9.7k · Apache-2.0 · Dec 2026</sub>

**Typed programming language for writing LLM functions and agents.**

BAML is a statically typed language with TypeScript-like syntax, implemented in Rust, for defining agent logic and LLM calls. It has a type system that persists at runtime, typed errors, green-thread concurrency, and a built-in test and eval framework. It can run standalone or be called from TypeScript, Python, Go, C# and Java.

- **+** Can be adopted incrementally by calling BAML functions from TS, Python, Go, C#, Java
- **+** Built-in test and eval framework plus a stdlib for agents
- **+** Typed, statically analyzed errors and no `any` type
- **+** Installs via Homebrew, with IDE and agent install commands
- **−** Requires learning a new language and toolchain instead of a library in your existing one
- **−** Claims of faster compiles than Go are given without benchmarks
- **−** Only a Homebrew install is shown; other platforms are not described in the README
- **−** Needs a separate editor extension and tooling setup for IDE support

<sub>[Repo](https://github.com/boundaryml/baml) · [📖 Docs ↗](https://boundaryml.com/quickstart) · [🌐 Site ↗](https://www.boundaryml.com/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/baml/)</sub>

<a name="agentscope-java"></a>
### #&#8288;55 [agentscope-java](https://github.com/agentscope-ai/agentscope-java) <sub>score [81](../README.md#-how-we-rank "Score 81/100. Adoption: popular (63) · Freshness: active (100) · Maintenance: healthy (85) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 6.7k · Apache-2.0 · Dec 2026</sub>

**Java framework for building multi-tenant agents with sandboxes and tool approvals.**

AgentScope Java 2.0 is a JDK 17+ library for building agents on a ReAct core. Its HarnessAgent layer adds workspace files, layered memory, subagents and context compaction. It streams 32 typed events, gates tool calls with allow, approve or deny rules, and runs tools in local, Docker, Kubernetes or E2B sandboxes. Session state can live in Redis, MySQL or PostgreSQL for stateless scaling.

- **+** Three-state tool permission engine with human approval built into the event stream
- **+** Session state in Redis, MySQL or PostgreSQL allows cross-replica recovery
- **+** Sandbox options: local subprocess, Docker, Kubernetes and E2B, with snapshot and resume
- **+** Separate model modules for DashScope, OpenAI, Anthropic, Gemini and Ollama
- **−** Library only: requires JDK 17+ and Maven, no standalone app or UI
- **−** Quickstart uses DashScope and the docs link Aliyun pages, leaning on that ecosystem
- **−** Some features, such as OpenAI Decisions, are only in 2.1.0-SNAPSHOT builds
- **−** No Docker image or compose file provided

<sub>no GPU · Needs JDK 17+, Maven, Redis (optional), MySQL (optional), PostgreSQL (optional), Docker or Kubernetes (optional sandbox) · Models: DashScope, OpenAI, Anthropic, Gemini, Ollama · [Repo](https://github.com/agentscope-ai/agentscope-java) · [📖 Docs ↗](https://java.agentscope.io/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/agentscope-java/)</sub>

<a name="llm"></a>
### #&#8288;56 [llm](https://github.com/simonw/llm) <sub>score [80](../README.md#-how-we-rank "Score 80/100. Adoption: popular (78) · Freshness: active (100) · Maintenance: fair (80) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 13k · Apache-2.0 · Dec 2026</sub>

**Command-line tool and Python library for prompting local and hosted LLMs.**

LLM is a Python CLI and library that sends prompts to OpenAI, Anthropic, Gemini and other models, including local ones installed through plugins. It logs prompts and responses to SQLite and supports attachments, tools, schema-based structured extraction, templates, fragments and embeddings. Providers such as Gemini, Anthropic and Ollama are added through plugins like llm-gemini, llm-anthropic and llm-ollama.

- **+** Logs prompts and responses to SQLite, with a setting to turn logging off
- **+** Plugins add remote providers, local models, tools, fragments and embedding models
- **+** Installs with pip, pipx, uv or Homebrew; uvx runs it without installing
- **+** Talks to any OpenAI-compatible endpoint, such as LM Studio, with one command
- **−** Anthropic, Gemini and Ollama access each need a separate plugin installed
- **−** Terminal and Python API only; no web UI in the main package
- **−** Local inference relies on plugins or external servers such as Ollama
- **−** Homebrew install carries a documented warning about PyTorch-based plugins

<sub>Needs Python, SQLite, provider API key or local model plugin · Models: OpenAI, Anthropic (plugin), Gemini (plugin), Ollama (plugin), OpenAI-compatible endpoints · [Repo](https://github.com/simonw/llm) · [▶️ Demo ↗](https://www.youtube.com/watch?v=QUXQNi6jQ30) · [📖 Docs ↗](https://llm.datasette.io/en/stable/) · [🌐 Site ↗](https://llm.datasette.io) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/llm/)</sub>

<a name="ten-framework"></a>
### #&#8288;57 [ten-framework](https://github.com/ten-framework/ten-framework) <sub>score [80](../README.md#-how-we-rank "Score 80/100. Adoption: popular (76) · Freshness: active (100) · Maintenance: fair (67) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 11k · custom license · Dec 2026</sub>

**Framework for building real-time voice and multimodal conversational agents.**

TEN is a framework for real-time multimodal conversational agents, built from extensions for STT, LLM and TTS that are wired together in a graph. The repo ships example agents: a voice assistant over RTC or WebSocket, speech-to-speech, speaker diarization, lip-sync avatars, SIP calls, transcription and an ESP32-S3 board demo. A TMAN Designer UI on port 49483 edits extension properties.

- **+** Many working voice examples: SIP calls, diarization, Live2D avatars, ESP32-S3 hardware
- **+** Companion projects for VAD and turn detection, plus a memory extension example
- **+** TMAN Designer lets you set STT, LLM and TTS keys in a graph UI
- **+** Frontend and backend can be split, e.g. UI on Vercel or Netlify, backend on port 8080
- **−** License is Apache 2.0 with additional restrictions, not plain Apache 2.0
- **−** Quick start needs Agora credentials plus OpenAI, Deepgram and ElevenLabs keys
- **−** Quick start builds in a dev container and takes about 5-8 minutes
- **−** Examples are mostly tied to hosted APIs; local-model setup is not documented in the README

<sub>RAM ≥ 4 GB · no GPU · Needs Docker, Node.js 18, Agora App ID and Certificate, OpenAI API key, Deepgram API key, ElevenLabs API key · Models: OpenAI, Deepgram, ElevenLabs · port 3000 · [Repo](https://github.com/ten-framework/ten-framework) · [📖 Docs ↗](https://theten.ai/docs) · [🌐 Site ↗](https://theten.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/ten-framework/)</sub>

<a name="openui"></a>
### #&#8288;58 [thesysdev/openui](https://github.com/thesysdev/openui) <sub>score [79](../README.md#-how-we-rank "Score 79/100. Adoption: widely used (89) · Freshness: active (100) · Maintenance: fair (76) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 25k · MIT · Dec 2026</sub>

**Generative UI framework that streams model-written UI via a compact language.**

OpenUI defines OpenUI Lang, a compact streaming-first language that models emit to describe UI, and renders it progressively as tokens arrive. You register a component library, generate a system prompt from it, and a renderer for React, Vue, Svelte or Angular draws the output. React also gets prebuilt chat layouts and two component libraries. The README reports up to 67% fewer tokens than equivalent JSON formats.

- **+** Renderers for React, Vue, Svelte and Angular on a framework-agnostic core
- **+** System prompt is generated from the component library you allow
- **+** Benchmarked at 4800 tokens vs 10180 for Vercel JSON-Render across seven scenarios
- **+** Scaffold CLI plus LangChain, assistant-ui and A2UI integrations
- **−** Prebuilt chat UI and component libraries ship for React only
- **−** Requires adopting a new language that models must be prompted to emit
- **−** Benchmark and comparison figures come from the project itself
- **−** Hosted observability package depends on the Thesys console and gateway

<sub>no GPU · Needs Node.js, LLM provider · Models: unknown · [Repo](https://github.com/thesysdev/openui) · [▶️ Demo ↗](https://www.openui.com/playground) · [📖 Docs ↗](https://openui.com) · [🌐 Site ↗](https://www.openui.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/openui/)</sub>

<a name="claude-trading-skills"></a>
### #&#8288;59 [claude-trading-skills](https://github.com/tradermonty/claude-trading-skills) <sub>score [79](../README.md#-how-we-rank "Score 79/100. Adoption: popular (76) · Freshness: active (100) · Maintenance: fair (64) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 11k · MIT · Dec 2026</sub>

**Claude Skills for market review, trade planning and journaling by individual investors.**

A collection of Claude Skills (SKILL.md folders with Python helpers) for market breadth checks, dividend and swing screeners, position sizing, trade journaling and post-trade review. Workflow manifests in workflows/ chain skills into daily, weekly and monthly routines. It installs into Claude Code's skills directory or uploads as .skill packages to the Claude web app. It is not a signal service and does not place orders.

- **+** Workflow YAML manifests name exact skills, decision gates and artifacts in order
- **+** Five-skill starter path needs no paid market-data API
- **+** skills-index.yaml is a validator-enforced canonical index of every skill
- **+** Supports Python 3.11-3.13 on Linux, Windows and macOS, checked in CI
- **−** Requires Claude (web or Code); not usable with other models
- **−** Many screeners require an FMP key; some workflows need FINVIZ Elite or Alpaca
- **−** US-equity focused, built around one author's Core + Satellite style
- **−** No GitHub release yet; web app users may need to build packages locally

<sub>no GPU · Needs Claude (web app or Claude Code), Python 3.11-3.13, FMP API (optional), FINVIZ Elite (optional), Alpaca (optional) · Models: Claude · [Repo](https://github.com/tradermonty/claude-trading-skills) · [📖 Docs ↗](https://tradermonty.github.io/claude-trading-skills/) · [🌐 Site ↗](https://tradermonty.github.io/claude-trading-skills/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/claude-trading-skills/)</sub>

<a name="voltagent"></a>
### #&#8288;60 [voltagent](https://github.com/voltagent/voltagent) <sub>score [79](../README.md#-how-we-rank "Score 79/100. Adoption: popular (75) · Freshness: active (100) · Maintenance: fair (66) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 11k · MIT · Dec 2026</sub>

**TypeScript framework for building multi-agent apps, with a companion observability console.**

VoltAgent is an MIT-licensed TypeScript framework for defining agents with tools, memory, workflows, guardrails and supervisor/sub-agent coordination. It connects to providers such as OpenAI, Anthropic and Google, and to MCP servers. A separate VoltOps Console, available as cloud or self-hosted, adds tracing, evals, prompt editing and deployment.

- **+** Typed workflow engine with suspend/resume for human-in-the-loop steps
- **+** Provider swap by config; MCP client and Zod-typed tool registry built in
- **+** Pluggable memory adapters, e.g. LibSQL file storage in the starter
- **+** Scaffold with `npm create voltagent-app@latest` and a local server on port 3141
- **−** Code-first only; the framework has no visual builder
- **−** Console features like deployment and managed knowledge base are tied to VoltOps
- **−** TypeScript/Node only, no Python SDK mentioned
- **−** Starter chat flow points to the hosted console.voltagent.dev

<sub>no GPU · Needs Node.js, LLM provider API key (e.g. OpenAI), VoltOps Console (optional, cloud or self-hosted) · Models: OpenAI, Anthropic, Google, other providers via AI SDK · port 3141 · [Repo](https://github.com/voltagent/voltagent) · [▶️ Demo ↗](https://console.voltagent.dev/demo) · [📖 Docs ↗](https://voltagent.dev/docs/) · [🌐 Site ↗](https://voltagent.dev/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/voltagent/)</sub>

<a name="genkit"></a>
### #&#8288;61 [genkit](https://github.com/genkit-ai/genkit) <sub>score [79](../README.md#-how-we-rank "Score 79/100. Adoption: popular (63) · Freshness: active (100) · Maintenance: healthy (89) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 6.7k · Apache-2.0 · Dec 2026</sub>

**Multi-language SDK for building LLM flows, tools and agents, with a local dev UI.**

Genkit is a framework from Google's Firebase team for adding model calls, structured output, tool calling, RAG and multi-step flows to server-side apps. It has SDKs for JavaScript/TypeScript and Go (production-ready), Python (Beta) and Dart (Preview), with plugins for Google, OpenAI, Anthropic and Ollama. A local CLI and Developer UI run flows, show execution traces and review evaluations.

- **+** Same API across TypeScript, Go, Python and Dart SDKs
- **+** Local Developer UI with playgrounds, execution traces and evaluation results
- **+** Provider plugins for Google, OpenAI, Anthropic and Ollama behind one interface
- **+** Deploys to Firebase, Cloud Run or any host that runs the chosen language
- **−** Python is Beta and Dart is Preview; only JS/TS and Go are production-ready
- **−** Production monitoring dashboard is described in the Firebase console, tying it to Google
- **−** Anthropic plugin is linked from a third-party docs site, not the main docs
- **−** Library only: no hosted UI, user accounts or ready-made agent app

<sub>no GPU · Needs Model provider API key (e.g. Google, OpenAI, Anthropic) or local Ollama · Models: Google Gemini, OpenAI, Anthropic, Ollama, Vertex AI · [Repo](https://github.com/genkit-ai/genkit) · [▶️ Demo ↗](https://examples.genkit.dev) · [📖 Docs ↗](https://genkit.dev/docs/js/get-started/) · [🌐 Site ↗](https://genkit.dev) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/genkit/)</sub>

<a name="paperspine"></a>
### #&#8288;62 [paperspine](https://github.com/wubing2023/paperspine) <sub>score [79](../README.md#-how-we-rank "Score 79/100. Adoption: popular (63) · Freshness: active (100) · Maintenance: healthy (89) · Agent-ready: minimal (40) (each out of 100, weighted). Click for how we rank.") · ⭐ 6.7k · MIT · Dec 2026</sub>

**Agent skill that drafts research papers with analysis, figures and review.**

PaperSpine is a set of agent Skills, invoked as $paper-spine in a chat host such as Codex, that take a research question, data or a draft and produce an editable manuscript with analysis code, vector figures and review notes. It ships as a full-workflow Skill, a pack of five stage Skills, and an optional Windows x64 web workbench. A Python 3.12+ install manager verifies ZIPs by SHA-256.

- **+** Five stage Skills can be called separately, e.g. followwriting to revise one section
- **+** Example papers ship with public data, analysis code and editable source ZIPs
- **+** Install manager checks SHA-256 and supports update, rollback and uninstall
- **+** Review step saves critique and figures with the manuscript, plus a record of changes
- **−** Current release is a V6 beta (6.0.0-beta.2)
- **−** Web workbench is Windows x64 only and requires the Codex CLI
- **−** Needs a host agent and model; no standalone model support is documented
- **−** Example papers were all produced with GPT-6.1 Sol; other hosts are not shown

<sub>Needs Python 3.12+, Codex CLI (web workbench), agent host such as Codex · Models: GPT-6.1 Sol (used in example runs) · [Repo](https://github.com/wubing2023/paperspine) · [📖 Docs ↗](https://wubing2023.github.io/PaperSpine/v6/llms.txt) · [🌐 Site ↗](https://wubing2023.github.io/PaperSpine/v6/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/paperspine/)</sub>

<a name="atomic-agents"></a>
### #&#8288;63 [atomic-agents](https://github.com/eigenwise/atomic-agents) <sub>score [79](../README.md#-how-we-rank "Score 79/100. Adoption: popular (61) · Freshness: active (100) · Maintenance: healthy (86) · Agent-ready: minimal (45) (each out of 100, weighted). Click for how we rank.") · ⭐ 6.4k · MIT · Dec 2026</sub>

**Python framework for building agents from typed Pydantic input and output schemas.**

Atomic Agents is a Python library for composing LLM agents and tools from small components, each with Pydantic input and output schemas, built on Instructor. Agents combine a system prompt, history and runtime context providers, and chain by matching one component's output schema to another's input schema. A CLI, Atomic Assembler, downloads tools from the Atomic Forge collection.

- **+** Schema-typed inputs and outputs make agents and tools swappable and chainable
- **+** Works with providers Instructor supports, including OpenAI, Anthropic, Gemini, Groq and Ollama
- **+** Every agent and tool run is an OpenTelemetry span, usable with Phoenix, Langfuse or OTLP
- **+** Atomic Forge provides ready tools such as SearXNG, Tavily, PDF Reader and Calculator
- **−** Code-only: no visual builder or hosted runtime
- **−** Version 2.0 has breaking changes for v1.x users
- **−** CLI downloads only tools; agents and pipelines are listed as coming later
- **−** Non-OpenAI providers need separate Instructor extras installed

<sub>no GPU · Needs Instructor, Pydantic, LLM provider API or local model server · Models: OpenAI, Anthropic, Gemini, Groq, Ollama · [Repo](https://github.com/eigenwise/atomic-agents) · [📖 Docs ↗](https://eigenwise.github.io/atomic-agents/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/atomic-agents/)</sub>

<a name="dimos"></a>
### #&#8288;64 [dimos](https://github.com/dimensionalos/dimos) <sub>score [79](../README.md#-how-we-rank "Score 79/100. Adoption: popular (55) · Freshness: active (100) · Maintenance: healthy (97) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.9k · Apache-2.0 · Dec 2026</sub>

**Python runtime and SDK for controlling robots with agents and MCP skills.**

DimOS is a Python runtime for robots (quadrupeds, humanoids, arms, drones) built from modules that exchange typed streams and are wired together with composable blueprints. It ships navigation, mapping, perception, spatial memory and manipulation primitives that an LLM agent can call as MCP tools, driven through a `dimos` CLI. Replay and MuJoCo simulation modes run without hardware; a hosted teleop service (dimTELE) is optional.

- **+** Replay and MuJoCo simulation modes run blueprints without robot hardware
- **+** Hardware list with stability tiers: Unitree Go2, xArm and Piper marked stable
- **+** Agent skills exposed over MCP and callable from the dimos CLI
- **+** Transports include Zenoh, LCM, DDS and ROS 2; C++, Lua, TypeScript interop examples
- **−** Most hardware support is beta, alpha or experimental; only a few platforms are stable
- **−** Ubuntu is the CI-tested platform; macOS is alpha and Nix is not CI-tested
- **−** dimTELE teleop depends on a hosted broker and an API key from Dimensional
- **−** License is reported as NOASSERTION, so terms need checking in the repo

<sub>Docker + Compose · Needs Python 3.12, Git LFS (replay data), MuJoCo (simulation), Ollama (optional, local LLM) · Models: LLM agents via MCP, Ollama (local LLM) · [Repo](https://github.com/dimensionalos/dimos) · [📖 Docs ↗](https://docs.dimensional.org) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/dimos/)</sub>

<a name="aurelio-labs-semantic-router"></a>
### #&#8288;65 [aurelio-labs/semantic-router](https://github.com/aurelio-labs/semantic-router) <sub>score [79](../README.md#-how-we-rank "Score 79/100. Adoption: known (49) · Freshness: active (100) · Maintenance: healthy (93) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.1k · MIT · Dec 2026</sub>

**Python library that routes queries to predefined routes by embedding similarity.**

Semantic Router is a Python library that decides which predefined route a user message belongs to by comparing embeddings of example utterances, instead of waiting on an LLM generation. Routers can be calibrated with labelled queries so the confidence threshold acts as a probability and can return no match. The 1.x line also adds a DecisionRouter backed by small decision models, plus Chain and Merge for combining routers.

- **+** Runs fully locally with FastEmbed, no API keys needed
- **+** Calibration via fit() turns scores into probabilities and allows a none-of-these result
- **+** Swappable encoders (OpenAI, Cohere, Hugging Face) and indexes (Pinecone, Qdrant, Postgres)
- **+** Supports hybrid sparse search, image routing, and saving routers to YAML or JSON
- **−** 1.x changes the API from 0.x; 0.x gets bug fixes only and needs migration
- **−** Routing quality depends on hand-written example utterances and labelled calibration data
- **−** DecisionRouter relies on TypeSafe's Jev, Laya or Von models, not general LLMs
- **−** Only decides which route applies; tool execution and agent logic are left to you

<sub>Compose · Needs Pinecone (optional), Qdrant (optional), Postgres (optional) · Models: FastEmbed (BAAI/bge-small-en-v1.5), OpenAI embeddings, Cohere embeddings, Hugging Face encoders, TypeSafe Jev, Laya, Von decision models · [Repo](https://github.com/aurelio-labs/semantic-router) · [📖 Docs ↗](https://docs.aurelio.ai/docs/semantic-router/v1/get-started/introduction) · [🌐 Site ↗](https://aurelio.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/aurelio-labs-semantic-router/)</sub>

<a name="copilot-sdk"></a>
### #&#8288;66 [copilot-sdk](https://github.com/github/copilot-sdk) <sub>score [78](../README.md#-how-we-rank "Score 78/100. Adoption: popular (75) · Freshness: active (100) · Maintenance: healthy (87) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 11k · MIT · Dec 2026</sub>

**SDKs that embed the GitHub Copilot CLI agent runtime in your own apps.**

Official SDKs for Python, TypeScript, Go, .NET, Java and Rust that drive the Copilot CLI agent runtime over JSON-RPC, so an application can run planning, tool calls and file edits without building its own orchestration. Custom agents, skills and tools can be defined, and an experimental in-process transport loads the native runtime through a C ABI instead of spawning the CLI. Requires a Copilot subscription unless you use BYOK with your own provider keys.

- **+** Six official language SDKs: Node.js, Python, Go, .NET, Java, Rust
- **+** Node.js, .NET and Rust bundle the CLI; Python downloads it on first use
- **+** BYOK mode supports OpenAI, Microsoft Foundry and Anthropic keys without GitHub auth
- **+** Per-SDK permission handler lets the app approve or deny tool calls
- **−** Standard use needs a GitHub Copilot subscription; usage counts against Copilot allowance
- **−** Go and Java do not bundle the CLI; it must be embedded or installed manually
- **−** BYOK is key-only; Entra ID and managed identities are not supported
- **−** In-process transport is experimental; elicitation schema handling differs across languages

<sub>no GPU · Needs GitHub Copilot CLI, GitHub Copilot subscription or BYOK API key · Models: Models available via Copilot CLI, BYOK: OpenAI, BYOK: Microsoft Foundry, BYOK: Anthropic · [Repo](https://github.com/github/copilot-sdk) · [📖 Docs ↗](https://github.com/github/copilot-sdk/blob/main/docs/README.md) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/copilot-sdk/)</sub>

<a name="spring-ai"></a>
### #&#8288;67 [spring-ai](https://github.com/spring-projects/spring-ai) <sub>score [78](../README.md#-how-we-rank "Score 78/100. Adoption: popular (72) · Freshness: active (100) · Maintenance: fair (77) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 9.8k · Apache-2.0 · Dec 2026</sub>

**Spring-style Java API for chat models, embeddings, vector stores and tool calling.**

Spring AI is a Java library that gives Spring Boot applications a portable API over model providers such as Anthropic, OpenAI, Amazon Bedrock, Google, Ollama, Mistral AI and DeepSeek. It covers chat, embedding, image, transcription, speech and moderation models, plus vector stores, tool calling, structured output to POJOs, chat memory, RAG and MCP starters. Version 2.x targets Spring Boot 4.x; 1.1.x targets Boot 3.5.x.

- **+** Portable ChatClient API across many providers, with sync and streaming modes
- **+** Boot starters and auto-configuration for models and vector stores
- **+** About 20 vector stores behind one SQL-like metadata filter API
- **+** MCP client and server starters with STDIO, SSE and Streamable-HTTP transports
- **−** Java and Spring Boot only; no support for other languages or frameworks
- **−** 2.x requires Spring Boot 4; Boot 3.5 users must stay on 1.1.x
- **−** A library, not a runnable app: no UI or hosted agent runtime
- **−** Major-version split means upgrades need migration work per the upgrade notes

<sub>no GPU · Needs Spring Boot, Maven, Model provider API or local runtime such as Ollama, Optional vector store · Models: Anthropic, OpenAI, Amazon Bedrock, Google, Ollama · [Repo](https://github.com/spring-projects/spring-ai) · [📖 Docs ↗](https://docs.spring.io/spring-ai/reference/getting-started.html) · [🌐 Site ↗](https://docs.spring.io/spring-ai/reference/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/spring-ai/)</sub>

<a name="go-sdk"></a>
### #&#8288;68 [go-sdk](https://github.com/modelcontextprotocol/go-sdk) <sub>score [78](../README.md#-how-we-rank "Score 78/100. Adoption: popular (57) · Freshness: active (100) · Maintenance: healthy (93) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 5.5k · custom license · Dec 2026</sub>

**Official Go SDK for building MCP clients and servers.**

Go implementation of the Model Context Protocol, maintained under the modelcontextprotocol organization. The mcp package provides Server and Client types, typed tool registration with JSON schema derived from Go structs, and stdio and command transports. Separate jsonrpc, auth and oauthex packages cover custom transports and OAuth primitives. Version v1.7.0+ targets the 2026-07-28 spec and still supports earlier specs back to 2024-11-05.

- **+** Official SDK; v1.7.0+ supports five MCP spec versions, 2024-11-05 through 2026-07-28
- **+** Typed tool handlers with input and output schemas taken from Go struct tags
- **+** Separate jsonrpc package lets you write custom transports
- **+** Feature docs in docs/ map the MCP spec to the packages
- **−** Client-side OAuth is marked experimental for the 2025-11-25 spec
- **−** Roots, sampling and logging are deprecated in spec 2026-07-28; kept only for a compatibility window
- **−** v1.2.0 to v1.3.1 only partly support the 2025-11-25 spec
- **−** License is mixed: Apache 2.0 for new contributions, MIT for existing code

<sub>no GPU · Needs Go · [Repo](https://github.com/modelcontextprotocol/go-sdk) · [📖 Docs ↗](https://pkg.go.dev/github.com/modelcontextprotocol/go-sdk/mcp) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/go-sdk/)</sub>

<a name="langchain4j"></a>
### #&#8288;69 [langchain4j](https://github.com/langchain4j/langchain4j) <sub>score [77](../README.md#-how-we-rank "Score 77/100. Adoption: popular (79) · Freshness: active (100) · Maintenance: fair (79) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 14k · Apache-2.0 · Dec 2026</sub>

**Java library for building LLM apps and agents with tools, RAG and memory.**

LangChain4j is a Java library (Java 17+) that wraps 20+ LLM providers and 40+ embedding stores behind one API. You declare an AI Service as a Java interface and it handles tool calls, chat memory, RAG, structured outputs, guardrails and agent workflows. It integrates with Quarkus, Spring Boot, Helidon, Micronaut and Jakarta EE. It is independent of the Python LangChain.

- **+** Interface-based AI Services with annotated tools and typed structured outputs, in plain Java
- **+** 20+ LLM providers and 40+ vector stores behind one API
- **+** Official integrations for Quarkus, Spring Boot, Helidon, Micronaut and Jakarta EE
- **+** Includes MCP, A2A, guardrails, observability and mock-model testing support
- **−** JVM only: Java 17 or newer, with Kotlin coroutine support as the one other language
- **−** Modules marked -beta and @Experimental APIs can change between releases
- **−** Minor releases about every three weeks, so version alignment through the BOM is needed
- **−** Feature support such as tool calling and multimodal input varies by provider integration

<sub>no GPU · Needs Java 17+, Maven or Gradle, LLM provider API or local model such as Ollama · Models: OpenAI, Anthropic, Google Gemini, Amazon Bedrock, Azure OpenAI · [Repo](https://github.com/langchain4j/langchain4j) · [▶️ Demo ↗](https://chat.langchain4j.dev/) · [📖 Docs ↗](https://docs.langchain4j.dev/get-started) · [🌐 Site ↗](https://docs.langchain4j.dev) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/langchain4j/)</sub>

<a name="langchaingo"></a>
### #&#8288;70 [langchaingo](https://github.com/tmc/langchaingo) <sub>score [77](../README.md#-how-we-rank "Score 77/100. Adoption: popular (73) · Freshness: active (100) · Maintenance: healthy (83) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 9.8k · MIT · Dec 2026</sub>

**Go port of LangChain for building LLM applications.**

LangChainGo is the Go implementation of LangChain, a library for composing LLM calls in Go programs. The README shows an OpenAI example using the llms package and points to a docs site, a pkg.go.dev reference and an examples directory. Provider, vector store and feature coverage are not listed in the README.

- **+** Native Go library that compiles into your service binary
- **+** MIT license with a docs site, API reference and examples directory
- **+** Common llms interface across providers, shown with OpenAI in the README
- **+** Linked blog posts cover Gemini and Ollama usage from Go
- **−** README says development is moving to a community effort and seeks maintainers
- **−** README shows only a basic completion example, no agents or RAG

<sub>no GPU · Needs Go toolchain, LLM provider API (e.g. OpenAI) · Models: OpenAI, Gemini, Ollama · [Repo](https://github.com/tmc/langchaingo) · [📖 Docs ↗](https://tmc.github.io/langchaingo/docs/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/langchaingo/)</sub>

<a name="langroid"></a>
### #&#8288;71 [langroid](https://github.com/langroid/langroid) <sub>score [77](../README.md#-how-we-rank "Score 77/100. Adoption: known (49) · Freshness: active (100) · Maintenance: healthy (89) · Agent-ready: partly (55) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.2k · MIT · Dec 2026</sub>

**Python framework for multi-agent LLM apps with tools and RAG.**

Langroid is a Python library where Agents, each optionally holding an LLM, a vector store and tools, are wrapped in Tasks and solve problems by exchanging messages. It includes DocChatAgent for RAG, SQLChatAgent, function-calling via ToolMessage, and an MCP tool adapter. It works with OpenAI-compatible APIs and local models such as Ollama, and does not depend on LangChain.

- **+** Small Agent and Task abstractions; a 2-agent loop takes about 20 lines
- **+** Supports several vector stores: Qdrant, Milvus, pgvector, Pinecone, Weaviate
- **+** MCP tool adapter converts server tools into ToolMessage instances
- **+** No LangChain dependency; parsers and most vector DBs are optional extras
- **−** Pull requests accepted by invitation only, tied to real application use
- **−** OpenAIAssistant class removed in 0.68.0 after the Assistants API sunset
- **−** Vector-store env-var naming changed in 0.67.0, requiring migration
- **−** Code-only; no visual builder or hosted deployment layer

<sub>GPU optional · Docker · Needs LLM provider or local OpenAI-compatible server (e.g. Ollama), Optional vector store (Qdrant, Milvus, pgvector, etc.) · Models: OpenAI, Ollama, Gemini, DeepSeek, OpenRouter · [Repo](https://github.com/langroid/langroid) · [📖 Docs ↗](https://langroid.github.io/langroid/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/langroid/)</sub>

<a name="page-agent"></a>
### #&#8288;72 [page-agent](https://github.com/alibaba/page-agent) <sub>score [76](../README.md#-how-we-rank "Score 76/100. Adoption: widely used (91) · Freshness: active (100) · Maintenance: patchy (39) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 30k · MIT · Nov 2026</sub>

**In-page JavaScript agent that operates a web page from natural language.**

Page Agent is a TypeScript library that embeds an LLM-driven agent in a web page and operates it through text-based DOM manipulation, with no screenshots or multimodal model. It loads by script tag or npm and connects to an OpenAI-style baseURL and API key, including locally deployed models. An optional Chrome extension handles multi-page tasks, and a beta MCP server lets external clients drive the browser.

- **+** Runs as in-page JavaScript; no Python, headless browser or extension required
- **+** Text-based DOM control, so no screenshots or vision-capable model needed
- **+** Bring your own LLM via baseURL and apiKey, including local models
- **+** Optional Chrome extension and beta MCP server for multi-tab and external control
- **−** Single-page scope by default; multi-page tasks need the Chrome extension
- **−** Designed for client-side page enhancement, not server-side automation
- **−** Demo CDN script uses a free testing LLM API, for evaluation only
- **−** MCP server is marked Beta

<sub>no GPU · Needs LLM API endpoint, Zod (peer dependency) · Models: OpenAI-compatible APIs, Qwen via DashScope, locally deployed models · [Repo](https://github.com/alibaba/page-agent) · [▶️ Demo ↗](https://alibaba.github.io/page-agent/) · [📖 Docs ↗](https://alibaba.github.io/page-agent/docs/introduction/overview) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/page-agent/)</sub>

<a name="ag2"></a>
### #&#8288;73 [ag2](https://github.com/ag2ai/ag2) <sub>score [76](../README.md#-how-we-rank "Score 76/100. Adoption: popular (56) · Freshness: active (100) · Maintenance: healthy (89) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 5.2k · Apache-2.0 · Dec 2026</sub>

**Python framework for building single agents and multi-agent networks.**

AG2 v1.0 is an async Python library (import ag2) where an Agent calls a model provider, runs @tool functions and returns a reply. Multiple agents coordinate through a Network: a Hub with a write-ahead log and typed channels (conversation, consulting, discussion, workflow). Optional harness pieces add a knowledge store, memory injection and history compaction. The older autogen API now lives in ag2-classic.

- **+** Typed Network channels with a hub write-ahead log and audit trail for multi-agent runs
- **+** Opt-in knowledge store and summarizing history compaction, with disk-backed persistence
- **+** Human-in-the-loop via context.input() inside tools, with a pluggable hitl_hook
- **+** Provider extras for OpenAI, Anthropic, Gemini and Ollama; minimal default dependencies
- **−** v1.0 is not a drop-in upgrade from the autogen-based classic API
- **−** Requires Python 3.11 or newer
- **−** Async-only API; no synchronous entry point shown
- **−** Maintained by volunteers across organizations, per the README

<sub>no GPU · Needs Python >= 3.11, LLM provider API key (OpenAI, Anthropic, Gemini) or Ollama · Models: OpenAI, Anthropic, Gemini, Ollama · [Repo](https://github.com/ag2ai/ag2) · [▶️ Demo ↗](https://playground.ag2.ai) · [📖 Docs ↗](https://docs.ag2.ai/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/ag2/)</sub>

<a name="embabel-agent"></a>
### #&#8288;74 [embabel-agent](https://github.com/embabel/embabel-agent) <sub>score [76](../README.md#-how-we-rank "Score 76/100. Adoption: popular (52) · Freshness: active (100) · Maintenance: healthy (88) · Agent-ready: minimal (40) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.6k · Apache-2.0 · Dec 2026</sub>

**JVM framework for agents that plan actions toward goals, in Kotlin or Java.**

Embabel is a Kotlin framework, usable from Java, for writing agent flows on Spring Boot. Developers declare actions, goals and conditions over a typed domain model, and the platform plans the action sequence with Goal Oriented Action Planning (or Utility AI) and replans after each step. LLM calls and plain code mix in one flow, and each action can use a different model.

- **+** Non-LLM planner (GOAP, Utility AI option) picks action order and replans after each action
- **+** Typed domain model and Spring injection; unit and end-to-end agent testing supported
- **+** Per-action model selection, so cheaper or local models can handle point tasks
- **+** Java and Kotlin templates, an examples repo and the Tripper sample app
- **−** JVM and Spring only; no Python or TypeScript SDK
- **−** Natural-language actions, evolving mode and federation are described as future work
- **−** Open mode is the least deterministic and can choose paths developers did not foresee
- **−** Quick start assumes an OpenAI API key and Maven; docs link is a 1.5.0-SNAPSHOT guide

<sub>no GPU · Needs Maven, Spring Boot, OpenAI API key (quick start) · Models: OpenAI, local models (unspecified) · [Repo](https://github.com/embabel/embabel-agent) · [▶️ Demo ↗](https://hub.embabel.com) · [📖 Docs ↗](https://docs.embabel.com/embabel-agent/guide/1.5.0-SNAPSHOT/) · [🌐 Site ↗](https://hub.embabel.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/embabel-agent/)</sub>

<a name="vision-agents"></a>
### #&#8288;75 [vision-agents](https://github.com/getstream/vision-agents) <sub>score [75](../README.md#-how-we-rank "Score 75/100. Adoption: popular (68) · Freshness: active (100) · Maintenance: fair (67) · Agent-ready: minimal (45) (each out of 100, weighted). Click for how we rank.") · ⭐ 8.3k · Apache-2.0 · Dec 2026</sub>

**Go backend for text, voice and video agents defined in YAML folders.**

Stream Agents is a Go backend (as of 0.7) for building text, voice and video agents. Each agent is a folder with agent.yaml, routing.yaml, instructions.md, guardrail.md, knowledge and skills. Backend SDKs cover Python, Go, Node, Ruby, PHP, .NET and Rust, and client SDKs cover Swift, Kotlin, React, Flutter and React Native. It adds connectors, telephony, simulations and spend limits, and can be self-hosted or run on Stream's hosted service.

- **+** Agents defined as folder plus YAML, with a CLI to scaffold and test them
- **+** Built-in connectors: Slack, WhatsApp, SMS, Gmail, Notion, Linear, GitHub, Salesforce and more
- **+** Inbound and outbound telephony plus scripted caller simulations for regression testing
- **+** Spend limits in USD per org, API key, user, app or team
- **−** Rewritten in Go for 0.7; Python is now an SDK rather than the core
- **−** Edge acceleration and dashboard are tied to Stream's hosted service
- **−** Benchmarks are listed as coming soon, so performance claims are unverified
- **−** Hosted usage beyond the free tier is billed per minute and message

<sub>Compose · Needs Stream API key (hosted) · Models: frontier LLM providers via routing, open or self-run models · [Repo](https://github.com/getstream/vision-agents) · [📖 Docs ↗](https://getstream.io/agents/docs/) · [🌐 Site ↗](https://getstream.io/agents/pricing/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/vision-agents/)</sub>

<a name="rivet"></a>
### #&#8288;76 [rivet-dev/rivet](https://github.com/rivet-dev/rivet) <sub>score [75](../README.md#-how-we-rank "Score 75/100. Adoption: popular (65) · Freshness: active (100) · Maintenance: healthy (87) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 7.1k · Apache-2.0 · Dec 2026</sub>

**Stateful Actor runtime with SQLite and WebSockets for durable agents and realtime apps.**

Rivet runs long-lived Actors with in-memory state, a per-Actor SQLite database, WebSockets and scheduling, one per agent, user or session. A Rust control plane schedules and persists them, using an S3-compatible bucket as the only dependency. Actors are written with the RivetKit TypeScript library (Rust SDK also available) on plain Node.js or Bun, and the project pitches them as a lighter place to run agent loops than per-agent sandboxes.

- **+** Only external dependency is an S3-compatible bucket; no Postgres, NATS or FoundationDB
- **+** Runs on stock Node.js or Bun, not a custom runtime
- **+** Per-Actor SQLite, hibernation, cron scheduling and Actor-to-Actor calls built in
- **+** Self-host on Docker Compose, Kubernetes, VMs, or use Rivet Cloud or BYOC
- **−** General actor platform; agent features come from optional libraries, not core
- **−** Headline latency and memory figures are vendor benchmarks against E2B and Durable Objects
- **−** Python and Swift clients are experimental; Dynamic Apps is in preview
- **−** Running the control plane adds operational work compared with an in-process library

<sub>no GPU · Docker · Needs S3-compatible object storage (S3, GCS, Azure Blob, MinIO, R2); local filesystem backend for single-machine trials · Models: Vercel AI SDK (README example uses OpenAI) · [Repo](https://github.com/rivet-dev/rivet) · [📖 Docs ↗](https://www.rivet.dev/docs) · [🌐 Site ↗](https://www.rivet.dev) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/rivet/)</sub>

<a name="agency-swarm"></a>
### #&#8288;77 [agency-swarm](https://github.com/vrsen/agency-swarm) <sub>score [75](../README.md#-how-we-rank "Score 75/100. Adoption: popular (53) · Freshness: active (100) · Maintenance: fair (74) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.7k · MIT · Dec 2026</sub>

**Python multi-agent framework built on the OpenAI Agents SDK.**

Agency Swarm is a Python framework for building multi-agent applications on top of the OpenAI Agents SDK and Responses API. Agents get roles, instructions and Pydantic-typed tools, and an Agency object defines which agents may start conversations with which using directional communication flows (`ceo > dev`). Thread persistence is handled through save/load callbacks, and agencies can be run via a web demo, a terminal UI or async code.

- **+** Explicit directional communication_flows control which agents can message each other
- **+** Tools can be written with @function_tool, BaseTool or generated from OpenAPI schemas
- **+** Non-OpenAI models (Claude, Gemini, Grok, OpenRouter) reachable through LiteLLM
- **+** Built-in web demo, terminal UI and async API for running agencies
- **−** Tied to the OpenAI Agents SDK and Responses API; other providers go through LiteLLM
- **−** Requires Python 3.12 or newer
- **−** v1.x is a breaking rewrite from v0.x; existing projects need migration
- **−** Persistence is manual: you implement the load and save thread callbacks

<sub>no GPU · Needs OpenAI API key, OpenAI Agents SDK, LiteLLM (for non-OpenAI models) · Models: OpenAI GPT-5 family, GPT-4o, Anthropic Claude via LiteLLM, Google Gemini via LiteLLM, xAI Grok via LiteLLM · [Repo](https://github.com/vrsen/agency-swarm) · [📖 Docs ↗](https://agency-swarm.ai/welcome/installation) · [🌐 Site ↗](https://agency-swarm.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/agency-swarm/)</sub>

<a name="llama-index"></a>
### #&#8288;78 [llama_index](https://github.com/run-llama/llama_index) <sub>score [74](../README.md#-how-we-rank "Score 74/100. Adoption: widely used (96) · Freshness: active (100) · Maintenance: fair (52) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 53k · MIT · Dec 2026</sub>

**Python framework for RAG and agent apps over your own data.**

LlamaIndex is a Python toolkit that loads data from files, APIs and SQL, builds indices such as a vector store index, and exposes query engines and retrievers for LLM apps. The llama-index-core package is extended by over 300 integration packages for LLMs, embeddings and vector stores. The maintainers say their main focus has moved to the commercial LlamaParse platform, while the framework stays available as open source.

- **+** Over 300 integration packages for LLM, embedding and vector store providers
- **+** Small core package plus a starter bundle; install only the integrations needed
- **+** High-level API indexes and queries a directory in a few lines
- **+** Works with local models, e.g. Ollama LLMs and Hugging Face embeddings
- **−** README says company focus has shifted to the paid LlamaParse platform
- **−** README is noted as less up to date than the documentation
- **−** Index storage is in-memory by default; persistence to ./storage is manual
- **−** Library only: no UI, server or Docker setup included

<sub>GPU optional · Needs Python, LLM provider API key or local Ollama, LlamaParse account (optional) · Models: OpenAI, Ollama, Hugging Face embeddings · [Repo](https://github.com/run-llama/llama_index) · [📖 Docs ↗](https://developers.llamaindex.ai/python/framework/) · [🌐 Site ↗](https://llamaindex.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/llama-index/)</sub>

<a name="koog"></a>
### #&#8288;79 [koog](https://github.com/jetbrains/koog) <sub>score [74](../README.md#-how-we-rank "Score 74/100. Adoption: popular (53) · Freshness: active (100) · Maintenance: fair (65) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.7k · Apache-2.0 · Dec 2026</sub>

**Kotlin framework for building tool-calling AI agents on JVM and multiplatform.**

Koog is a Kotlin library for writing AI agents with a type-safe DSL, usable from Kotlin and Java. It supports graph-based workflows, custom tools, MCP and ACP, history compression, agent state persistence, and OpenTelemetry export to W&B Weave and Langfuse. It integrates with Spring Boot and Ktor and targets JVM, JS, WasmJS and iOS.

- **+** Idiomatic Kotlin DSL with Java API, plus Spring Boot and Ktor integrations
- **+** Multiplatform targets: JVM, JS, WasmJS and iOS from one codebase
- **+** Agent persistence, retries and history compression for long-running agents
- **+** Switch LLM providers mid-conversation while keeping history
- **−** Kotlin and Java only; no Python or TypeScript SDK
- **−** Requires JDK 17+ and Kotlin 2.3.10+ in existing projects
- **−** Additions module is published as a beta version (1.3.0-beta)
- **−** Library only: no UI, server or hosted runtime included

<sub>no GPU · Needs JDK 17+, Kotlin 2.3.10+, Gradle or Maven · Models: OpenAI, Anthropic, Google, DeepSeek, OpenRouter · [Repo](https://github.com/jetbrains/koog) · [📖 Docs ↗](https://docs.koog.ai/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/koog/)</sub>

<a name="anthropic-sdk-python"></a>
### #&#8288;80 [anthropic-sdk-python](https://github.com/anthropics/anthropic-sdk-python) <sub>score [74](../README.md#-how-we-rank "Score 74/100. Adoption: known (50) · Freshness: active (100) · Maintenance: healthy (83) · Agent-ready: minimal (40) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.2k · Apache-2.0 · Dec 2026</sub>

**Official Python client for the Claude API.**

Python client library for the Anthropic Claude API, installed with pip install anthropic. It exposes the messages endpoint through a client object that reads ANTHROPIC_API_KEY from the environment. Requires Python 3.10+ and is licensed Apache-2.0, with earlier releases under MIT.

- **+** Maintained by Anthropic; last release matches the latest commit date
- **+** Installs from PyPI with a short client setup
- **+** Apache-2.0 license, with a v1 migration guide for 0.x users
- **+** Full documentation hosted on platform.claude.com
- **−** Only talks to Claude models through the hosted Anthropic API
- **−** Requires an Anthropic API key and network access
- **−** README is minimal; other features are documented only on the external docs site
- **−** Thin API client; planning and orchestration must be built on top

<sub>no GPU · Needs Anthropic API key, Python 3.10+ · Models: Claude (via Anthropic API) · [Repo](https://github.com/anthropics/anthropic-sdk-python) · [📖 Docs ↗](https://platform.claude.com/docs/en/api/sdks/python) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/anthropic-sdk-python/)</sub>

<a name="ax-llm-ax"></a>
### #&#8288;81 [ax-llm/ax](https://github.com/ax-llm/ax) <sub>score [74](../README.md#-how-we-rank "Score 74/100. Adoption: known (40) · Freshness: active (100) · Maintenance: healthy (97) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.0k · Apache-2.0 · Dec 2026</sub>

**DSPy-style typed LLM signatures, agents and flows for TypeScript and ports.**

Ax is a TypeScript library for typed LLM programs. You declare a signature as a string, an f() builder or a Standard Schema validator (Zod, Valibot, ArkType), and it handles prompting, parsing, retries and streaming validation. It adds agents with a sandboxed JS runtime, typed flows, GEPA optimizers, and generated Python, Java, C++, Go and Rust ports.

- **+** Typed signatures via string DSL, f() builder, or Zod/Valibot/ArkType with retry on constraint failure
- **+** Same provider-profile API across OpenAI, Anthropic, Gemini, Together, Fireworks, DeepSeek, Grok and others
- **+** Includes GEPA and few-shot optimizers plus typed flows with branches, loops and parallel nodes
- **+** Published packages on npm, PyPI, crates.io and Maven Central; Go via go get
- **−** Python, Java, C++, Go and Rust libraries are generated from the TypeScript source
- **−** C++ port is source build via CMake FetchContent only
- **−** JS runtime is defense-in-depth for LLM code, not a container or VM boundary
- **−** Agent features such as RLM, context maps and memory need hands-on tuning of options

<sub>no GPU · Needs LLM provider API key (OpenAI, Anthropic, Gemini, etc.), Node, Bun, Deno or browser for the TypeScript package · Models: OpenAI, Anthropic, Google Gemini, Meta, Together · [Repo](https://github.com/ax-llm/ax) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/ax-llm-ax/)</sub>

<a name="eino"></a>
### #&#8288;82 [eino](https://github.com/cloudwego/eino) <sub>score [73](../README.md#-how-we-rank "Score 73/100. Adoption: popular (80) · Freshness: active (100) · Maintenance: fair (57) · Agent-ready: none (15) (each out of 100, weighted). Click for how we rank.") · ⭐ 14k · Apache-2.0 · Dec 2026</sub>

**Go framework for building LLM agents and graph-based workflows.**

Eino is a Go framework for LLM applications, modeled on LangChain and Google ADK but following Go conventions. It provides component interfaces (ChatModel, Tool, Retriever, Embedding), an Agent Development Kit with ReAct agents, a multi-agent DeepAgent and interrupt/resume, and a compose package for typed graphs and workflows. Component implementations live in the separate eino-ext repo.

- **+** Typed graph and workflow composition, with graphs exposable as agent tools
- **+** Handles stream concatenation, merging and copying between nodes automatically
- **+** Interrupt/resume with checkpoints for human-in-the-loop agents
- **+** Official integrations for OpenAI, Claude, Gemini, Ark, Ollama and Elasticsearch
- **−** Go only; no Python or TypeScript bindings
- **−** Component implementations are in a separate eino-ext repository
- **−** README documentation links point to the Chinese-language manual path
- **−** No built-in UI; visual debugging is a separate devops module

<sub>no GPU · Needs Go 1.18+ · Models: OpenAI, Claude, Gemini, Ark, Ollama · [Repo](https://github.com/cloudwego/eino) · [📖 Docs ↗](https://www.cloudwego.io/zh/docs/eino/) · [🌐 Site ↗](https://www.cloudwego.io/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/eino/)</sub>

<a name="client"></a>
### #&#8288;83 [client](https://github.com/openai-php/client) <sub>score [73](../README.md#-how-we-rank "Score 73/100. Adoption: popular (59) · Freshness: active (100) · Maintenance: healthy (83) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 5.8k · MIT · Dec 2026</sub>

**PHP client library for the OpenAI API, with typed responses and streaming.**

Community-maintained PHP client for the OpenAI API, installed with Composer and requiring PHP 8.2+. It covers Responses, Conversations, Chat, Audio, Embeddings, Files, Images, Vector Stores, Batches and Fine-tuning, plus newer Agents, Skills and Containers resources. A factory sets base URI, organization, project, headers and a custom PSR-18 HTTP client, and an Azure service is listed.

- **+** Covers Responses, Conversations, Containers, Skills, Agents, Vaults, Batches and Realtime ephemeral keys
- **+** Streaming supported via createStreamed and retrieveStreamed methods
- **+** Factory accepts custom base URI, headers, query params and any PSR-18 HTTP client
- **+** Response objects expose typed properties and a toArray() method
- **−** Targets the OpenAI API; other providers only via a custom base URI or the Azure service
- **−** Requires PHP 8.2+ and a PSR-18 HTTP client such as Guzzle
- **−** Hosted shell and containers run on OpenAI; local command execution is left to your app
- **−** Several resources (Assistants, Threads, FineTunes, Edits, Completions) are deprecated or legacy

<sub>no GPU · Needs PHP 8.2+, Composer, PSR-18 HTTP client (e.g. guzzlehttp/guzzle), OpenAI API key · Models: OpenAI API models · [Repo](https://github.com/openai-php/client) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/client/)</sub>

<a name="behaviortree-cpp"></a>
### #&#8288;84 [behaviortree.cpp](https://github.com/behaviortree/behaviortree.cpp) <sub>score [73](../README.md#-how-we-rank "Score 73/100. Adoption: popular (51) · Freshness: active (100) · Maintenance: fair (80) · Agent-ready: minimal (40) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.4k · MIT · Dec 2026</sub>

**C++17 library for building behavior trees for robots and game AI.**

BehaviorTree.CPP 4.9 is a C++17 library for defining behavior trees in XML and loading them at run time. Custom nodes can be linked statically or loaded as plugins. It targets robotics, with ROS2 builds through colcon, but also suits game AI or replacing finite state machines. It has no LLM features.

- **+** Asynchronous, non-blocking actions are first-class, with reactive concurrent execution
- **+** Tree structure lives in XML loaded at run time, not hard-coded in C++
- **+** Type-safe dataflow between nodes; custom nodes can be run-time plugins
- **+** Built-in logging and profiling to record, replay and analyze state transitions
- **−** No LLM, model or tool-calling integration; fits the agent category only loosely
- **−** Requires a C++17 compiler; Conan builds need CMake 3.23 or newer
- **−** Graphical editing needs the separate Groot2 tool
- **−** Commercial support is only by contacting the primary author

<sub>no GPU · Needs C++17 compiler, CMake, Conan, ZeroMQ, SQLite · [Repo](https://github.com/behaviortree/behaviortree.cpp) · [📖 Docs ↗](https://www.behaviortree.dev/) · [🌐 Site ↗](https://www.behaviortree.dev/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/behaviortree-cpp/)</sub>

<a name="rust-sdk"></a>
### #&#8288;85 [rust-sdk](https://github.com/modelcontextprotocol/rust-sdk) <sub>score [73](../README.md#-how-we-rank "Score 73/100. Adoption: popular (50) · Freshness: active (100) · Maintenance: healthy (92) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.3k · custom license · Dec 2026</sub>

**Official Rust SDK for building MCP servers and clients on tokio.**

RMCP is the official Rust implementation of the Model Context Protocol, built on tokio and serde. It provides the `rmcp` core crate and `rmcp-macros`, whose `#[tool]`, `#[prompt]` and router macros generate tool and prompt handlers with JSON Schema 2020-12 schemas via schemars. It implements MCP 2026-07-28 and stays compatible with 2025-11-25 and earlier, and covers tools, resources, prompts, sampling, elicitation, tasks, and OAuth.

- **+** Official SDK from the modelcontextprotocol org, tracking the 2026-07-28 spec and older versions
- **+** Proc macros derive tool and prompt schemas from typed Rust structs
- **+** Supports stdio, child-process and streamable HTTP transports, including stateless HTTP
- **+** Client lifecycle modes allow discover, legacy initialize, or automatic fallback
- **−** 3.x release has breaking changes; upgrading from earlier versions requires the migration guide
- **−** Requires tokio; no other async runtime is mentioned
- **−** Library only; no ready-made server, so you write and build your own binary
- **−** License is reported as NOASSERTION by detection, so terms need checking

<sub>no GPU · Needs tokio, serde, schemars · [Repo](https://github.com/modelcontextprotocol/rust-sdk) · [📖 Docs ↗](https://docs.rs/rmcp/latest/rmcp) · [🌐 Site ↗](https://modelcontextprotocol.io/specification/2026-07-28) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/rust-sdk/)</sub>

<a name="beeai-framework"></a>
### #&#8288;86 [beeai-framework](https://github.com/i-am-bee/beeai-framework) <sub>score [73](../README.md#-how-we-rank "Score 73/100. Adoption: known (44) · Freshness: active (100) · Maintenance: healthy (99) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.5k · Apache-2.0 · Dec 2026</sub>

**Python and TypeScript library for building multi-agent systems.**

BeeAI Framework is a library for building agents and multi-agent systems in Python (pip install beeai-framework) or TypeScript (npm install beeai-framework). It covers agents, a unified chat and embedding backend, tools, memory, workflows, caching, serialization, and serving agents over A2A and MCP. A RequirementAgent lets you set rules the agent must follow, such as forcing a tool call at a given step.

- **+** Same toolkit in Python and TypeScript, installable from pip and npm
- **+** RequirementAgent enforces rules such as forced tool calls at a given step
- **+** Can serve agents over A2A and MCP, and use MCP tools
- **+** Built-in tools, memory, caching, serialization and RAG modules in one library
- **−** RequirementAgent is described as experimental in the README
- **−** IBM states it will not maintain or support the code as a product
- **−** README changelog stops at 2025 and some observability links are empty
- **−** Example assumes a local Ollama install with a granite model

<sub>GPU optional · Needs Ollama (for the example) · Models: Ollama, watsonx, DeepSeek R1, LLaMa 3.3, Granite · [Repo](https://github.com/i-am-bee/beeai-framework) · [📖 Docs ↗](https://framework.beeai.dev/introduction/welcome) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/beeai-framework/)</sub>

<a name="openai"></a>
### #&#8288;87 [macpaw/openai](https://github.com/macpaw/openai) <sub>score [73](../README.md#-how-we-rank "Score 73/100. Adoption: known (40) · Freshness: active (100) · Maintenance: fair (75) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.0k · MIT · Dec 2026</sub>

**Swift client library for the OpenAI API and compatible providers.**

A community-maintained Swift package that wraps the OpenAI REST API: Responses, Chat Completions, images, audio, embeddings, moderations, Assistants, files and models. It supports async/await, closures and Combine, plus streaming and request cancellation. A configurable host, base path and a relaxed parsing mode let it talk to other OpenAI-compatible providers such as Gemini, DeepSeek, Perplexity and OpenRouter.

- **+** Covers Responses, Chat Completions, audio, images, embeddings, Assistants and MCP tools in one package
- **+** Offers async/await, closure and Combine APIs, with request cancellation for each
- **+** Configurable host, port, base path and headers, with a relaxed parsing mode for other providers
- **+** Installs through Swift Package Manager with Xcode or Package.swift
- **−** Swift and Apple-platform oriented; no support for other languages
- **−** Needs a hosted API key; the README warns against embedding it in client apps
- **−** Compatibility with non-OpenAI providers depends on their API matching OpenAI's
- **−** Some documented image limits (256x256 to 1024x1024, DALL-E era) look dated

<sub>no GPU · Needs OpenAI API key or OpenAI-compatible provider, Swift Package Manager · Models: OpenAI Responses API, OpenAI Chat Completions API, OpenAI-compatible providers (Gemini, DeepSeek, Perplexity, OpenRouter) · [Repo](https://github.com/macpaw/openai) · [📖 Docs ↗](https://platform.openai.com/docs/api-reference) · [🌐 Site ↗](https://swiftpackageindex.com/MacPaw/OpenAI) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/openai/)</sub>

<a name="evolver"></a>
### #&#8288;88 [evolver](https://github.com/evomap/evolver) <sub>score [72](../README.md#-how-we-rank "Score 72/100. Adoption: popular (69) · Freshness: active (100) · Maintenance: fair (69) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 8.7k · GPL-3.0 · Dec 2026</sub>

**CLI that turns agent logs into reusable Gene and Capsule evolution prompts.**

Evolver is a Node.js CLI that scans a project's memory/ logs, selects a matching Gene or Capsule from a local asset store, and prints a protocol-bound GEP prompt to stdout. It records an EvolutionEvent for audit and does not edit source code itself. Hooks exist for Cursor, Claude Code, Codex, Kiro and opencode; connecting to the EvoMap Hub is optional.

- **+** Core features run fully offline; the EvoMap Hub connection is optional
- **+** setup-hooks wires into Cursor, Claude Code, Codex, Kiro and opencode
- **+** Every cycle writes an auditable EvolutionEvent, with a --review confirmation mode
- **+** Strategy presets (balanced, innovate, harden, repair-only) set the intent mix
- **−** Only generates prompts; it does not patch code or run changes itself
- **−** Requires a git repository; fails in non-git directories
- **−** Maintainers say future releases move from GPL-3.0 to source-available
- **−** Loop mode output is not picked up by a live host agent session

<sub>no GPU · Needs Node.js >= 18, Git · [Repo](https://github.com/evomap/evolver) · [📖 Docs ↗](https://evomap.ai/wiki) · [🌐 Site ↗](https://evomap.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/evolver/)</sub>

<a name="gepa"></a>
### #&#8288;89 [gepa](https://github.com/gepa-ai/gepa) <sub>score [72](../README.md#-how-we-rank "Score 72/100. Adoption: popular (67) · Freshness: active (100) · Maintenance: patchy (44) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 8.0k · MIT · Dec 2026</sub>

**Python library that evolves prompts and other text artifacts using LLM reflection.**

GEPA (Genetic-Pareto) optimizes text parameters such as prompts, code and agent configurations against a metric you supply. An LLM reads full execution traces to diagnose failures, proposes mutations, and keeps a Pareto frontier of candidates. It exposes gepa.optimize, a general optimize_anything API, adapters for DSPy, MCP, RAG and LangChain, and is also available as dspy.GEPA.

- **+** Reads full execution traces, not just a scalar score, to guide each mutation
- **+** README reports 100-500 evaluations versus 5,000-25,000+ for GRPO
- **+** Built-in adapters for DSPy, MCP, generic RAG, LangChain and TerminalBench
- **+** Integrated in DSPy, MLflow, Opik, Pydantic AI and Google ADK
- **−** Needs a measurable evaluator and a dataset or metric to optimize against
- **−** Reflection step depends on a strong LLM (examples use openai/gpt-5), adding API cost
- **−** Optimizes text artifacts only; no weight fine-tuning
- **−** Benchmark claims in the README come from the authors and partners

<sub>no GPU · Needs LLM API for task and reflection models (e.g. OpenAI) · Models: OpenAI-style provider/model strings, any LLM via adapter, DSPy programs, LangChain pipelines · [Repo](https://github.com/gepa-ai/gepa) · [📖 Docs ↗](https://gepa-ai.github.io/gepa/guides/quickstart/) · [🌐 Site ↗](https://gepa-ai.github.io/gepa/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/gepa/)</sub>

<a name="llamasharp"></a>
### #&#8288;90 [llamasharp](https://github.com/scisharp/llamasharp) <sub>score [72](../README.md#-how-we-rank "Score 72/100. Adoption: known (47) · Freshness: active (100) · Maintenance: healthy (93) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.8k · MIT · Dec 2026</sub>

**C# library for running GGUF models locally via llama.cpp bindings.**

LLamaSharp is a .NET library that wraps llama.cpp so C# applications can load GGUF models and run inference on CPU or GPU. It ships NuGet backend packages for CPU, CUDA 12, CUDA 13 and Vulkan, with Metal on Mac through the CPU package. Higher-level APIs cover chat sessions, executors and RAG, and the repo includes console and ASP.NET examples.

- **+** Prebuilt NuGet backends for CPU, CUDA 12/13, Vulkan and Metal; no C++ build needed
- **+** Native C# API with streaming chat sessions, executors and GPU layer offload
- **+** Includes LLaVA multimodal examples and RAG support
- **+** MIT license; releases are mapped to specific llama.cpp commits
- **−** Each release is tied to one llama.cpp commit; mismatched backends or old GGUF files crash
- **−** Only loads GGUF; PyTorch or Hugging Face weights need manual conversion
- **−** Bundled ASP.NET project is a demo, not a documented production server
- **−** Integrations such as BotSharp and LangChain live in separate repositories

<sub>GPU optional · Needs llama.cpp native backend NuGet packages, .NET · Models: GGUF, LLaMA, Mixtral, Phi-2, LLaVA · [Repo](https://github.com/scisharp/llamasharp) · [📖 Docs ↗](https://scisharp.github.io/LLamaSharp/latest/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/llamasharp/)</sub>

<a name="agentsociety"></a>
### #&#8288;91 [agentsociety](https://github.com/tsinghua-fib-lab/agentsociety) <sub>score [72](../README.md#-how-we-rank "Score 72/100. Adoption: niche (16) · Freshness: active (100) · Maintenance: healthy (100) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.5k · Apache-2.0 · Dec 2026</sub>

**Python framework for simulating LLM agent societies in social science research.**

AgentSociety is a Python framework for running social science experiments with LLM-driven agents. Version 2 runs agents as stateless records on Ray, with pluggable environment modules, several reasoning routers (CodeGen, ReAct, Plan-Execute) and DuckDB-backed experiment replay. A VS Code extension provides a research assistant for configuring and running experiments, and the legacy 1.x package covers city-scale simulation.

- **+** Ray-based runtime for running many simulated agents in parallel
- **+** Five reasoning routers: CodeGen, ReAct, Plan-Execute, Two-Tier and Search
- **+** JSONL experiment replay with DuckDB reads and distributed tracing
- **+** Works with any litellm-supported provider, plus MCP tool integration
- **−** Two parallel packages (v1 and v2) with different APIs add confusion
- **−** React web console keeps older API contracts; v2 workbench needs VS Code
- **−** Aimed at social science research, not general-purpose agent apps
- **−** The v1 `commercial` folder is excluded from the Apache-2.0 license

<sub>no GPU · Docker · Needs Ray, DuckDB, LLM API key (OpenAI, Anthropic or litellm provider), VS Code (for the extension) · Models: OpenAI, Anthropic, litellm-supported providers · [Repo](https://github.com/tsinghua-fib-lab/agentsociety) · [📖 Docs ↗](https://agentsociety2.readthedocs.io/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/agentsociety/)</sub>

<a name="marvin"></a>
### #&#8288;92 [marvin](https://github.com/prefecthq/marvin) <sub>score [71](../README.md#-how-we-rank "Score 71/100. Adoption: popular (60) · Freshness: active (100) · Maintenance: fair (63) · Agent-ready: minimal (40) (each out of 100, weighted). Click for how we rank.") · ⭐ 6.2k · Apache-2.0 · Dec 2026</sub>

**Python framework for structured LLM outputs and task-based agent workflows.**

Marvin is a Python library that turns LLM calls into typed results (extract, cast, classify, generate) and runs agentic workflows built from tasks, agents and threads. Version 3.0 ports the ControlFlow engine and uses Pydantic AI for model access, so it works with the providers Pydantic AI supports. Thread and message history is stored in SQLite.

- **+** Typed, validated results via Pydantic types, e.g. result_type=int or custom models
- **+** Works with all Pydantic AI model providers; OpenAI is the default
- **+** Small API: run, Task, Agent, Thread, plus extract, cast, classify, generate
- **+** Threads share context and history across tasks; marvin.plan breaks goals into tasks
- **−** No database migrations yet; README says to expect resetting data on updates
- **−** README's tool example runs untrusted shell commands; no sandboxing described
- **−** 3.0 renamed ControlFlow concepts (Flow to Thread, @flow removed), so migration is needed
- **−** No web UI or deployment tooling in README; observability is console output

<sub>no GPU · Needs LLM provider API key (OpenAI by default), SQLite (thread history) · Models: OpenAI, Anthropic, All Pydantic AI models · [Repo](https://github.com/prefecthq/marvin) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/marvin/)</sub>

<a name="fast-agent"></a>
### #&#8288;93 [fast-agent](https://github.com/evalstate/fast-agent) <sub>score [71](../README.md#-how-we-rank "Score 71/100. Adoption: known (48) · Freshness: active (100) · Maintenance: fair (79) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.0k · Apache-2.0 · Dec 2026</sub>

**Python framework and CLI for building MCP-enabled agents and workflows.**

fast-agent is a Python framework and CLI for defining agents with decorators and connecting them to MCP servers. It provides chain, parallel, router, orchestrator, evaluator-optimizer and MAKER workflows. It also runs as an interactive shell-enabled coding agent or as an ACP-compatible agent. Native providers are Anthropic, OpenAI and Google, plus Azure, Ollama and others via TensorZero.

- **+** Covers MCP features: sampling, elicitations, OAuth with keyring storage, Streamable HTTP diagnostics
- **+** Agents defined with short decorators; prompts and config live in plain files for version control
- **+** Built-in workflows: chain, parallel, router, orchestrator, evaluator-optimizer, MAKER, agents-as-tools
- **+** Passthrough and Playback LLMs let you test glue code without calling a real model
- **−** CLI-first; no web UI or visual workflow builder
- **−** Python only; setup instructions assume the uv package manager
- **−** No Docker or compose files provided
- **−** Providers beyond the native ones depend on TensorZero as an intermediary

<sub>no GPU · Needs uv, MCP servers, LLM provider API or local model server (Ollama, llama.cpp) · Models: Anthropic, OpenAI, Google, Azure, Ollama · [Repo](https://github.com/evalstate/fast-agent) · [📖 Docs ↗](https://fast-agent.ai) · [🌐 Site ↗](https://fast-agent.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/fast-agent/)</sub>

<a name="java-sdk"></a>
### #&#8288;94 [java-sdk](https://github.com/modelcontextprotocol/java-sdk) <sub>score [71](../README.md#-how-we-rank "Score 71/100. Adoption: known (46) · Freshness: active (100) · Maintenance: healthy (81) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.8k · MIT · Dec 2026</sub>

**Official Java SDK for building MCP clients and servers.**

Java implementation of the Model Context Protocol, covering both client and server sides with synchronous and asynchronous APIs. The core module ships STDIO, JDK HttpClient and Jakarta Servlet transports, with Jackson for JSON behind a pluggable abstraction. Spring WebClient, WebFlux and WebMVC transports live in Spring AI 2.0+.

- **+** Reactive Streams API on Project Reactor, with a blocking synchronous facade
- **+** Modular artifacts: BOM, core, Jackson 2 and Jackson 3 bindings, bundled `mcp`
- **+** Server conformance suite passes 40/40 at conformance version 0.1.15
- **+** Transport-agnostic APIs with pluggable authorization hooks for servers
- **−** No built-in authorization; it must be supplied by the application or Spring
- **−** Client conformance 3/4 scenarios; Spring auth suite 12/14 scenarios fully passing
- **−** Spring transports are not in this repo; they require Spring AI 2.0+
- **−** Running the tests requires Docker and npx

<sub>no GPU · Needs Java 17+, Maven, Project Reactor, Jackson, SLF4J · [Repo](https://github.com/modelcontextprotocol/java-sdk) · [📖 Docs ↗](https://java.sdk.modelcontextprotocol.io/latest/quickstart/) · [🌐 Site ↗](https://modelcontextprotocol.io/docs/concepts/architecture) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/java-sdk/)</sub>

<a name="a2a"></a>
### #&#8288;95 [a2a](https://github.com/a2aproject/a2a) <sub>score [70](../README.md#-how-we-rank "Score 70/100. Adoption: widely used (90) · Freshness: active (97) · Maintenance: patchy (45) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 27k · Apache-2.0 · Dec 2026</sub>

**Open protocol for agent-to-agent communication over JSON-RPC and HTTP.**

A2A is a specification, not an application, for letting agents built on different frameworks talk to each other. It uses JSON-RPC 2.0 over HTTP(S), with Agent Cards for discovery, plus SSE streaming and asynchronous push notifications. SDKs exist for Python, Go, JavaScript, Java, .NET and Rust, and the project is hosted by the Linux Foundation.

- **+** SDKs in six languages: Python, Go, JS, Java, .NET, Rust
- **+** Agents collaborate without exposing internal memory, tools or logic
- **+** Supports sync requests, SSE streaming and async push notifications
- **+** Linux Foundation project with a written specification and docs site
- **−** Protocol spec only; this repo has no runnable agent or server
- **−** Roadmap still lists open items such as authorization schemes in AgentCard
- **−** Interoperability depends on each framework implementing the protocol correctly
- **−** SDKs and samples live in separate repositories

<sub>no GPU · [Repo](https://github.com/a2aproject/a2a) · [📖 Docs ↗](https://a2a-protocol.org/latest/specification/) · [🌐 Site ↗](https://a2a-protocol.org) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/a2a/)</sub>

<a name="spectrum-ts"></a>
### #&#8288;96 [spectrum-ts](https://github.com/photon-hq/spectrum-ts) <sub>score [70](../README.md#-how-we-rank "Score 70/100. Adoption: known (32) · Freshness: active (100) · Maintenance: healthy (92) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.2k · Apache-2.0 · Dec 2026</sub>

**TypeScript SDK for connecting agents to iMessage, Slack, Telegram and WhatsApp.**

Spectrum is a TypeScript framework that exposes an agent as an async stream of (space, message) pairs from messaging platforms, with reply and typing-indicator helpers. Providers ship as separate npm packages for iMessage, WhatsApp Business, Telegram, Slack and Terminal, and custom platforms can be added with definePlatform. The quickest path uses Photon's hosted Spectrum Cloud; standalone setups are possible, including local iMessage.

- **+** One message-loop API across iMessage, WhatsApp Business, Telegram, Slack and Terminal
- **+** Scoped provider packages allow a smaller install than the batteries-included spectrum-ts
- **+** Custom platforms can be added via definePlatform
- **+** Startup accepts an AbortSignal and cleans up already-created providers on failure
- **−** Fastest path depends on hosted Spectrum Cloud and a Photon account for project ID and secret
- **−** Local iMessage requires a separate explicit package install
- **−** Messaging transport only; no model, memory or planning layer is described
- **−** Examples use Bun; Node support is not stated

<sub>no GPU · Needs Spectrum Cloud (app.photon.codes) for hosted providers, Bun or npm · [Repo](https://github.com/photon-hq/spectrum-ts) · [📖 Docs ↗](https://docs.photon.codes) · [🌐 Site ↗](https://photon.codes) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/spectrum-ts/)</sub>

<a name="adk-java"></a>
### #&#8288;97 [adk-java](https://github.com/google/adk-java) <sub>score [70](../README.md#-how-we-rank "Score 70/100. Adoption: niche (26) · Freshness: active (100) · Maintenance: healthy (85) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.8k · Apache-2.0 · Dec 2026</sub>

**Java library for building and orchestrating LLM agents in code.**

Google's Agent Development Kit for Java lets you define agents, tools and multi-agent hierarchies directly in Java, published to Maven Central as google-adk. It ships a built-in dev UI for testing and debugging, supports OpenAPI-based and custom function tools, and integrates with the A2A protocol. It mirrors the Python ADK and is aimed at Google Cloud and Gemini setups.

- **+** Agents, tools and orchestration defined in plain Java, so they can be unit tested and versioned
- **+** Composes specialized agents into hierarchies for multi-agent applications
- **+** Optional google-adk-dev artifact adds a UI for testing and debugging agents
- **+** A2A protocol integration for talking to remote agents
- **−** Agent evaluation is listed as 'Coming soon', so no built-in eval yet
- **−** Tool ecosystem is oriented toward Google services, such as GoogleSearchTool and Gemini
- **−** Java only; the README points to a separate Python ADK for feature parity
- **−** README gives no example of non-Google model providers

<sub>Needs Maven, Java · Models: Gemini · [Repo](https://github.com/google/adk-java) · [📖 Docs ↗](https://google.github.io/adk-docs/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/adk-java/)</sub>

<a name="rlm"></a>
### #&#8288;98 [rlm](https://github.com/alexzhang13/rlm) <sub>score [69](../README.md#-how-we-rank "Score 69/100. Adoption: popular (59) · Freshness: active (100) · Maintenance: fair (60) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 5.8k · MIT · Dec 2026</sub>

**Python library that lets an LLM recursively call itself from a REPL.**

rlms replaces a plain llm.completion call with rlm.completion. The prompt is loaded as a variable in a REPL, and the model writes code to inspect it and launch sub-LM calls. It supports OpenAI, Anthropic, OpenRouter and Portkey clients, plus local models through vLLM's OpenAI interface. The repo also includes a verifiers/prime-rl training environment and a trajectory visualizer.

- **+** Handles long contexts by keeping the prompt as a REPL variable with recursive sub-calls
- **+** REPL backends: local, ipython, docker, modal, prime, daytona, e2b
- **+** Includes a prime-rl/verifiers training setup with an OOLONG example
- **+** JSONL trajectory logging with a local visualizer for inspecting sub-calls
- **−** Default local REPL runs Python exec in the host process; README says not for production
- **−** Prime Sandboxes are beta, with slow runtimes noted as an open issue
- **−** Cloud sandbox environments need separate accounts and API keys (Modal, Prime, Daytona, E2B)
- **−** Training harness uses unsandboxed local REPL, which the README says is not ideal for safety

<sub>no GPU · Needs Python 3.11+, LLM API or vLLM server, Docker (optional), Modal/Prime/Daytona/E2B (optional), Node.js (visualizer) · Models: OpenAI, Anthropic, OpenRouter, Portkey, vLLM · port 3001 · [Repo](https://github.com/alexzhang13/rlm) · [📖 Docs ↗](https://alexzhang13.github.io/rlm/) · [🌐 Site ↗](https://alexzhang13.github.io/blog/2025/rlm/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/rlm/)</sub>

<a name="x"></a>
### #&#8288;99 [x](https://github.com/ant-design/x) <sub>score [69](../README.md#-how-we-rank "Score 69/100. Adoption: popular (54) · Freshness: active (100) · Maintenance: fair (75) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.9k · MIT · Dec 2026</sub>

**React component library for building LLM chat and agent interfaces.**

Ant Design X is a set of npm packages for building AI front-ends in React on top of Ant Design. It includes UI components for conversation stages, an SDK for managing model data streams, a streaming Markdown renderer, and an A2UI-based card renderer for agent-generated interfaces. A separate skill package supplies agent skills for developing with the library.

- **+** Split into packages: components, SDK, Markdown renderer, card renderer, skills
- **+** Markdown renderer supports streaming formulas, code highlighting and mermaid
- **+** Card renderer builds interfaces from A2UI structured JSON message streams
- **+** Used in AI interfaces inside Ant Group, per the README
- **−** Front-end library only; no model serving or backend included
- **−** Tied to React and the Ant Design ecosystem
- **−** No license detected in the repository metadata

<sub>no GPU · Needs React, Ant Design, npm · [Repo](https://github.com/ant-design/x) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/x/)</sub>

<a name="csharp-sdk"></a>
### #&#8288;100 [csharp-sdk](https://github.com/modelcontextprotocol/csharp-sdk) <sub>score [69](../README.md#-how-we-rank "Score 69/100. Adoption: popular (54) · Freshness: active (100) · Maintenance: fair (78) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.7k · custom license · Dec 2026</sub>

**Official C# SDK for building MCP clients and servers on .NET.**

Official .NET implementation of the Model Context Protocol, split into NuGet packages: Core for client and low-level server APIs, a hosting/DI package, and an ASP.NET Core package for HTTP-based servers. Extension packages cover MCP Apps, Skills and Tasks. It also supports the Identity Assertion Authorization Grant flow via IdentityAssertionGrantProvider.

- **+** Maintained under the modelcontextprotocol organization as the official C# SDK
- **+** Modular packages: Core has minimal dependencies, separate hosting and ASP.NET Core packages
- **+** Extension packages for MCP Apps, Skills and long-running Tasks
- **+** Covers both client and server roles, including HTTP servers via ASP.NET Core
- **−** Choosing among six NuGet packages requires reading the docs first
- **−** Limited to .NET; no other language bindings
- **−** Repository license is detected as NOASSERTION although README cites Apache 2.0
- **−** README has no code examples; usage lives in external docs and samples

<sub>no GPU · Needs .NET, NuGet, ASP.NET Core (HTTP servers) · [Repo](https://github.com/modelcontextprotocol/csharp-sdk) · [📖 Docs ↗](https://csharp.sdk.modelcontextprotocol.io/) · [🌐 Site ↗](https://modelcontextprotocol.io/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/csharp-sdk/)</sub>

<a name="open-ai"></a>
### #&#8288;101 [open-ai](https://github.com/orhanerday/open-ai) <sub>score [69](../README.md#-how-we-rank "Score 69/100. Adoption: known (34) · Freshness: active (100) · Maintenance: healthy (97) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.4k · MIT · Oct 2026</sub>

**PHP client for the OpenAI REST API with streaming support.**

A community-maintained PHP library that wraps the OpenAI REST API: chat completions, Responses, images, embeddings, audio, files, fine-tuning, vector stores and batches. It needs PHP 7.4+ with cURL and JSON, and has no third-party runtime dependencies. A generic request() method covers endpoints without dedicated methods, and the base URL can be changed for OpenAI-compatible providers.

- **+** No third-party runtime dependencies; only PHP cURL and JSON extensions
- **+** Generic request() reaches Containers, Evals and admin endpoints without dedicated methods
- **+** setBaseURL() and setApiVersion() allow OpenAI-compatible providers such as ByteDance Ark
- **+** Streaming callbacks receive raw SSE chunks for Chat and Responses
- **−** Methods return raw JSON strings by default; callers must json_decode themselves
- **−** HTTP 4xx/5xx errors do not throw unless setThrowOnError(true) is enabled
- **−** No WebSocket support; a separate client is needed for that
- **−** tts() and translate() wrap endpoints whose documented models are deprecated or limited

<sub>no GPU · Needs PHP 7.4+, cURL extension, JSON extension, OpenAI API key · Models: OpenAI API models, OpenAI-compatible APIs · [Repo](https://github.com/orhanerday/open-ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/open-ai/)</sub>

<a name="brainlid-langchain"></a>
### #&#8288;102 [brainlid/langchain](https://github.com/brainlid/langchain) <sub>score [69](../README.md#-how-we-rank "Score 69/100. Adoption: niche (8) · Freshness: active (100) · Maintenance: healthy (100) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.2k · custom license · Dec 2026</sub>

**Elixir library for calling LLMs, tools and chains from Elixir apps.**

Elixir LangChain is a library that lets Elixir applications call LLM providers through one interface, centered on LangChain.Chains.LLMChain. It has chat model modules for Anthropic, OpenAI, Gemini, Vertex AI, xAI, Ollama, Mistral, Bumblebee and any OpenAI-compatible endpoint. Elixir functions can be exposed to the model as tools, and LangChain.Trajectory records tool-call sequences for evaluation.

- **+** Many providers behind one LLMChain API, including Anthropic, OpenAI, Gemini, xAI, Ollama and Bedrock Mantle
- **+** ChatOpenAICompatible targets vLLM, SGLang, LM Studio, Groq and OpenRouter endpoints
- **+** LangChain.Function exposes app functions to the model with a per-call context for permissions
- **+** Trajectory module captures tool-call sequences for regression tests of agent behavior
- **−** Elixir only; does not aim for parity with the Python or JS LangChain libraries
- **−** Bumblebee function calling works only with Llama 3.1; Llama 2, Mistral and Zephyr lack it
- **−** Gemini context caching needs a separate call that the library does not support
- **−** Live-call tests use real API keys and create billable events

<sub>GPU optional · Needs Elixir 1.17+, Req, LLM provider API keys or a self-hosted model server · Models: Anthropic Claude, OpenAI, xAI Grok, Google Gemini, Vertex AI · [Repo](https://github.com/brainlid/langchain) · [▶️ Demo ↗](https://github.com/brainlid/langchain_demo) · [📖 Docs ↗](https://hexdocs.pm/langchain) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/brainlid-langchain/)</sub>

<a name="react-native-executorch"></a>
### #&#8288;103 [react-native-executorch](https://github.com/software-mansion/react-native-executorch) <sub>score [68](../README.md#-how-we-rank "Score 68/100. Adoption: niche (26) · Freshness: active (100) · Maintenance: healthy (92) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.8k · custom license · Dec 2026</sub>

**On-device model inference library for React Native apps, built on ExecuTorch.**

React Native ExecuTorch runs ExecuTorch `.pte` models directly on iOS and Android phones with no network calls after the model download. It provides `use<Task>` hooks for LLMs, computer vision, speech and embeddings, plus a lower-level TypeScript runtime for custom pipelines. Pre-exported models are published in a Hugging Face collection, and custom PyTorch models can be exported to `.pte`.

- **+** Hardware backends: XNNPACK (CPU), Core ML and MLX (Apple), Vulkan (Android GPU)
- **+** Task hooks like useLLMChatSession handle model download, caching and lifecycle
- **+** Inference runs offline on the device; no user data leaves the phone
- **+** Accepts custom .pte models and low-level TypeScript pipelines with worklet threading
- **−** Requires New Architecture, React Native 0.83+ or Expo SDK 55+ dev builds; Expo Go unsupported
- **−** Needs iOS 17+ or Android 8+ (minSdkVersion 26) and react-native-worklets 0.10 to below 0.14
- **−** Pre-exported model downloads send an anonymous event unless telemetry is disabled
- **−** License is reported as NOASSERTION, so terms need manual checking

<sub>GPU optional · Needs react-native-worklets, react-native-blob-util, React Native 0.83+ or Expo SDK 55+ · Models: ExecuTorch .pte, LLMs, computer vision, text-to-speech, transcription · [Repo](https://github.com/software-mansion/react-native-executorch) · [📖 Docs ↗](https://docs.swmansion.com/react-native-executorch/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/react-native-executorch/)</sub>

<a name="osworld"></a>
### #&#8288;104 [osworld](https://github.com/xlang-ai/osworld) <sub>score [67](../README.md#-how-we-rank "Score 67/100. Adoption: known (43) · Freshness: active (100) · Maintenance: fair (80) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.3k · Apache-2.0 · Dec 2026</sub>

**Benchmark and VM environment for testing computer-use agents on desktop tasks.**

OSWorld is a benchmark and execution environment for multimodal agents that operate a full Ubuntu or Windows desktop. Its Python DesktopEnv launches VMs through VMware, VirtualBox, Docker, AWS, Modal or Daytona, runs tasks with per-task evaluators, and reports success by domain. A baseline agent and a parallel runner are included, and the environment can be installed alone with pip install desktop-env.

- **+** Many VM providers: VMware, VirtualBox, Docker with KVM, AWS, Modal, Daytona
- **+** Parallel runs via run_multienv.py; AWS can cut a full evaluation to about an hour
- **+** Saves screenshots, actions and video per task; show_result.py scores by domain
- **+** Environment installable on its own as the desktop-env pip package
- **−** Some tasks need Google OAuth setup and proxies, or scores drop
- **−** Published Ubuntu qcow2 guest image may lag the repo, per README notice
- **−** Verified leaderboard needs a meeting with maintainers and disclosing agent code
- **−** Docker path needs KVM, which macOS hosts generally lack

<sub>no GPU · Needs Python >= 3.10, VMware Workstation Pro/Fusion, VirtualBox, Docker, AWS, Modal or Daytona, OpenAI API key for the baseline agent · Models: GPT-4o baseline (OpenAI-compatible endpoint via OPENAI_BASE_URL) · [Repo](https://github.com/xlang-ai/osworld) · [▶️ Demo ↗](https://os-world.github.io/explorer.html) · [📖 Docs ↗](https://timothyxxx.github.io/OSWorld/) · [🌐 Site ↗](https://os-world.github.io/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/osworld/)</sub>

<a name="webbrain"></a>
### #&#8288;105 [webbrain](https://github.com/webbrain-one/webbrain) <sub>score [67](../README.md#-how-we-rank "Score 67/100. Adoption: niche (28) · Freshness: active (100) · Maintenance: healthy (97) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.9k · custom license · Dec 2026</sub>

**Browser extension with a side-panel agent that reads and acts on web pages.**

WebBrain is a Chrome, Firefox and Edge extension that adds an agent to a side panel. It answers questions about the current page, or clicks, types and navigates through multi-step tasks in Ask, Act or Dev mode. It connects to local OpenAI-compatible servers (llama.cpp, Ollama, vLLM, LM Studio), cloud APIs, or a managed default model.

- **+** Works with local servers (llama.cpp, Ollama, vLLM) or 129 built-in cloud provider cards on Chromium
- **+** Ask, Act and Dev modes limit what the agent may do; plans can be approved first
- **+** Saved workflows, /schedule and /watch let successful runs be repeated or polled
- **+** Ships an MCP server to delegate browser tasks from Claude Code, Codex and Cursor
- **−** Firefox build lacks shadow-DOM piercing, trusted mouse events and CDP screenshots
- **−** Small local models need large context; 16k is a fallback and Compact may not fit 8k
- **−** Default WebBrain Compass model is managed, so page content may go to a hosted service
- **−** README states GPL-3.0-or-later, but the detected license is NOASSERTION

<sub>GPU optional · Needs Chrome, Firefox or Edge browser, LLM provider (local server or cloud API) · Models: llama.cpp, Ollama, vLLM, SGLang, LM Studio · [Repo](https://github.com/webbrain-one/webbrain) · [📖 Docs ↗](https://github.com/webbrain-one/webbrain/tree/main/docs) · [🌐 Site ↗](https://webbrain.one) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/webbrain/)</sub>

<a name="opengui"></a>
### #&#8288;106 [opengui](https://github.com/core-mate/opengui) <sub>score [67](../README.md#-how-we-rank "Score 67/100. Adoption: niche (25) · Freshness: active (100) · Maintenance: fair (75) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.8k · custom license · Nov 2026</sub>

**Android GUI agent framework that operates real phones via screenshots.**

OpenGUI lets a vision-capable model see Android screens and perform taps, swipes, typing and navigation on real devices or emulators, for phone tasks and app testing. It ships as a WorkBuddy plugin (macOS), a DeepSeek Harness plugin, or a full self-hosted stack with a backend, Android client, CLI and IM dispatch via Feishu, Telegram and Discord. The source is under BUSL-1.1, so production use needs a commercial license.

- **+** Plugin install for WorkBuddy or DeepSeek Harness avoids deploying the full backend
- **+** Full stack adds CLI, REST API, and Feishu, Telegram and Discord task dispatch
- **+** Works on real devices over USB debugging, or on a local Android emulator
- **+** Routes to Claude, GPT, Gemini, Kimi, MiniMax or compatible models
- **−** BUSL-1.1 license: production and commercial use require a paid license; not OSI open source
- **−** WorkBuddy plugin is macOS only and is a public-testing prerelease
- **−** OpenGUI SMS sign-in currently requires a mainland-China phone number
- **−** Android only; needs a model with image input and tool calling

<sub>no GPU · Needs Android device with USB debugging or emulator, ADB / scrcpy, Node.js 22.19+ or 24+ (DSH plugin), WorkBuddy 5.5.3+ or DeepSeek Harness, Redis and PostgreSQL (full stack) · Models: Claude, GPT, Gemini, Kimi, MiniMax · [Repo](https://github.com/core-mate/opengui) · [📖 Docs ↗](https://github.com/core-mate/opengui/blob/main/docs/get-started.md) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/opengui/)</sub>

<a name="ollamasharp"></a>
### #&#8288;107 [ollamasharp](https://github.com/awaescher/ollamasharp) <sub>score [67](../README.md#-how-we-rank "Score 67/100. Adoption: niche (15) · Freshness: active (100) · Maintenance: healthy (99) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.4k · MIT · Dec 2026</sub>

**.NET client library for the Ollama API with streaming and tool support.**

OllamaSharp wraps every Ollama API endpoint in awaitable C# methods, covering chat, generate, embeddings, and model listing, pulling and creation, with response streaming and progress reporting. It also implements Microsoft.Extensions.AI's IChatClient and IEmbeddingGenerator, so Ollama can sit behind that abstraction. A Chat class tracks message history, and tool calling uses source generators.

- **+** Covers every Ollama API endpoint, including model pull, create and embeddings
- **+** Implements IChatClient and IEmbeddingGenerator from Microsoft.Extensions.AI
- **+** Streaming responses and pull progress reporting via IAsyncEnumerable
- **+** Opt-in Native AOT support and source-generated tool calling
- **−** Ollama only; other providers need Microsoft.Extensions.AI or Semantic Kernel
- **−** Not an agent framework: no planning, memory or multi-agent orchestration
- **−** Requires a running Ollama server, local or remote
- **−** C#/.NET only

<sub>Needs Ollama server, .NET · Models: Ollama models, vision models, Ollama cloud models · [Repo](https://github.com/awaescher/ollamasharp) · [📖 Docs ↗](https://awaescher.github.io/OllamaSharp) · [🌐 Site ↗](https://www.nuget.org/packages/OllamaSharp) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/ollamasharp/)</sub>

<a name="agent-governance-toolkit"></a>
### #&#8288;108 [agent-governance-toolkit](https://github.com/microsoft/agent-governance-toolkit) <sub>score [66](../README.md#-how-we-rank "Score 66/100. Adoption: popular (64) · Freshness: active (98) · Maintenance: patchy (48) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 6.9k · MIT · Dec 2026</sub>

**Policy enforcement, identity and audit for AI agent tool calls.**

Intercepts agent tool calls, messages and delegations in application code and checks them against YAML, OPA or Cedar policies before they execute. Adds agent identity (SPIFFE/DID/mTLS), tamper-evident audit logs, privilege-ring sandboxing, SRE controls such as a kill switch, and an OWASP compliance CLI. SDKs exist for Python, TypeScript, .NET, Rust and Go, with adapters for LangGraph, CrewAI, AutoGen and others.

- **+** Deterministic deny at tool-call level, not prompt-level; two-line `govern()` wrapper to start
- **+** SDKs in Python, TypeScript, .NET, Rust and Go, plus Claude Code and Copilot CLI plugins
- **+** Adapters for Semantic Kernel, LangGraph, CrewAI, OpenAI Agents SDK, LlamaIndex, Haystack and others
- **+** RFC 2119 specs with conformance tests; `agt verify` checks OWASP compliance in CI
- **−** Public preview; README warns of breaking changes before GA
- **−** Python has the full stack; other language SDKs cover only core governance
- **−** Packaging is in flux: 45 packages consolidated into 5, old names deprecated or stubbed
- **−** Only governs actions routed through its hooks; unwrapped tools are not covered

<sub>no GPU · Docker + Compose · Needs Python 3.11+ (quick start), Optional Azure credentials for Azure features · Models: Model-agnostic; governs tool calls for any agent framework · [Repo](https://github.com/microsoft/agent-governance-toolkit) · [📖 Docs ↗](https://microsoft.github.io/agent-governance-toolkit) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/agent-governance-toolkit/)</sub>

<a name="jeff"></a>
### #&#8288;109 [jeff](https://github.com/firelex/jeff) <sub>score [66](../README.md#-how-we-rank "Score 66/100. Adoption: niche (20) · Freshness: active (100) · Maintenance: healthy (100) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.6k · MIT · Nov 2026</sub>

**Typed decision functions with calibrated confidence, run locally or via hosted API.**

Jeff is a library of narrow decision functions, such as detecting prompt injection in text. Each call returns a typed Decision with a calibrated confidence and can abstain when confidence is low. Functions run on small adapters over a base model (about 1.7 GB download) on Apple silicon or NVIDIA GPUs, or through the jeffhub.ai API, with SDKs for Python, Node, Rust, C# and Java.

- **+** Returns typed value, confidence and abstain flag, so low-confidence cases can be routed
- **+** Same call works locally or against the hosted API; only client creation changes
- **+** SDKs in five languages, plus a plain HTTP /v1/decide endpoint
- **+** After the first model download, local mode needs no network
- **−** Local mode requires Apple silicon or Linux with an NVIDIA GPU
- **−** Python SDK needs Python 3.13 or later
- **−** Adapter and base model weights carry separate licences from the MIT code

<sub>GPU optional · Needs uv (for local mode in non-Python SDKs), Hugging Face (model download), jeffhub.ai API (remote mode) · Models: Jeff adapters on a base model (Hugging Face), Apple silicon, NVIDIA CUDA · [Repo](https://github.com/firelex/jeff) · [📖 Docs ↗](https://jeffhub.ai/docs/guides/introduction) · [🌐 Site ↗](https://jeffhub.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/jeff/)</sub>

<a name="mirascope"></a>
### #&#8288;110 [mirascope](https://github.com/mirascope/mirascope) <sub>score [66](../README.md#-how-we-rank "Score 66/100. Adoption: niche (18) · Freshness: active (100) · Maintenance: healthy (92) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.5k · MIT · Dec 2026</sub>

**Python and TypeScript library for calling LLMs through one interface.**

Mirascope is a library that calls LLMs through a single decorator-based interface, selecting the model with a provider/model string such as "anthropic/claude-sonnet-5-5". It supports Pydantic structured output, tool calling with a resume loop for agents, streaming and async. The monorepo holds Python and TypeScript implementations plus shared docs.

- **+** Single provider/model string selects the model
- **+** Pydantic models give typed structured output via format= and .parse()
- **+** Tools are plain decorated functions with an explicit resume loop
- **+** MIT license, with Python and TypeScript implementations
- **−** Tool-call agent loop is written by hand; no built-in orchestration
- **−** Library only: no UI, hosting or deployment tooling
- **−** Streaming and async docs live on the external website

<sub>no GPU · Needs LLM provider API key · Models: Anthropic · [Repo](https://github.com/mirascope/mirascope) · [📖 Docs ↗](https://mirascope.com/docs) · [🌐 Site ↗](https://mirascope.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/mirascope/)</sub>

<a name="jev-ultrafast"></a>
### #&#8288;111 [jev-ultrafast](https://github.com/browser-use/jev-ultrafast) <sub>score [65](../README.md#-how-we-rank "Score 65/100. Adoption: widely used (88) · Freshness: active (100) · Maintenance: weak (17) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 25k · MIT · Nov 2026</sub>

**Browser agent that picks an operation and numbered page element per request.**

Jev Ultrafast is an experimental Python browser agent that reads a numbered table of page elements and asks TypeSafe's Jev model for an operation (CLICK, TYPE_TEXT, SELECT, SCROLL, WAIT, DONE, BLOCKED) and a target in one request. A small LLM writes text only for TYPE_TEXT. The README reports a 7.1 s Zürich to London Google Flights search; the project is now built into Browser Use as ultrafast mode.

- **+** One network round trip per decision, with operation and target heads sharing state
- **+** Default loop uses structured DOM state, not screenshots
- **+** Executor rechecks page freshness and click occlusion; model output never becomes selectors or JS
- **+** Small codebase with a file-by-file guide and offline tests
- **−** Superseded by ultrafast mode in Browser Use; this repo is kept as an experiment
- **−** Needs TypeSafe and text-model API keys; live examples make paid calls
- **−** Shadow roots, frames, canvas, uploads and pop-up tabs are unsupported
- **−** Benchmark is three repeats of one task on one browser profile

<sub>no GPU · Needs TypeSafe API, OpenRouter or other OpenAI-compatible text model, Chrome, Browser Harness, uv · Models: TypeSafe Jev, inception/mercury-2.5, Gemini, GLM, DeepSeek · port 8766 · [Repo](https://github.com/browser-use/jev-ultrafast) · [📖 Docs ↗](https://docs.typesafe.ai/introduction) · [🌐 Site ↗](https://browser-use.com/ultrafast) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/jev-ultrafast/)</sub>

<a name="skill-recorder"></a>
### #&#8288;112 [skill-recorder](https://github.com/microsoft/skill-recorder) <sub>score [65](../README.md#-how-we-rank "Score 65/100. Adoption: popular (60) · Freshness: active (100) · Maintenance: fair (58) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 6.0k · MIT · Nov 2026</sub>

**Electron app that turns a screen recording into an agent skill.**

Skill Recorder captures a screen session (window switches, browser URLs, clipboard previews, optional recorded terminal and narration), or imports an MP4/WebM file. GitHub Copilot CLI then reconstructs an intent and ordered steps, from which it generates a SKILL.md or a scheduled automation that prefers native tools over UI replay. Capture and Whisper transcription run locally; analysis sends data to GitHub's cloud.

- **+** Generates SKILL.md files or scheduled automations from a single recorded demonstration
- **+** Narration is transcribed on-device with Whisper, covering 99 languages
- **+** Imports MP4/WebM recordings, so no live capture or screen permission is needed
- **+** Fixture-based eval suite for the describer and builders (npm run eval)
- **−** Analysis requires a GitHub account with Copilot access; no other model provider is documented
- **−** Analyze uploads frames, URLs, clipboard previews and terminal output to GitHub's cloud
- **−** Source release only: installer builds the app locally and takes several minutes
- **−** Import limited to 512 MiB, 15 minutes and 4K; peak memory about 4.6 GB measured

<sub>no GPU · Needs GitHub Copilot CLI 1.0.78 (bundled), GitHub account with Copilot access, Node.js 24 (development only) · Models: GitHub Copilot, Whisper (local transcription) · [Repo](https://github.com/microsoft/skill-recorder) · [📖 Docs ↗](https://github.com/microsoft/skill-recorder/blob/main/INSTALL.md) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/skill-recorder/)</sub>

<a name="lazyllm"></a>
### #&#8288;113 [lazyllm](https://github.com/lazyagi/lazyllm) <sub>score [65](../README.md#-how-we-rank "Score 65/100. Adoption: known (47) · Freshness: active (100) · Maintenance: fair (70) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.9k · Apache-2.0 · Dec 2026</sub>

**Python framework for building multi-agent and RAG apps with local or hosted models.**

LazyLLM is a Python library for assembling multi-agent LLM applications from modules (TrainableModule, OnlineChatModule, ServerModule, WebModule) and flows such as pipeline, parallel, switch and loop. It wraps local inference (lightllm, vllm), fine-tuning (collie, peft) and online providers behind one interface, and includes RAG components: Document, Retriever, Reranker. A built-in WebModule serves a chat UI, and launchers target bare metal, Slurm and SenseCore.

- **+** Same code path for local models and online providers such as OpenAI, Kimi, Zhipu, Qwen
- **+** Flow primitives (pipeline, parallel, diverter, loop, switch) compose RAG and agent graphs briefly
- **+** Fine-tuning and inference frameworks share one API, with automatic framework selection
- **+** CLI shortcuts `lazyllm run chatbot` and `lazyllm run rag` start a working app
- **−** Local inference limited to lightllm and vllm; fine-tuning limited to collie and peft
- **−** Online fine-tuning only for GPT, SenseNova and Tongyi Qianwen
- **−** No Dockerfile or compose file detected; image packaging is described but not shipped
- **−** Built-in components and examples lean toward Chinese models and providers

<sub>GPU optional · Needs lightllm or vllm (local inference), collie or peft (fine-tuning), online provider API key (e.g. OpenAI) · Models: internlm2-chat-7b, OpenAI, SenseNova, Kimi, Zhipu GLM · [Repo](https://github.com/lazyagi/lazyllm) · [📖 Docs ↗](https://docs.lazyllm.ai/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/lazyllm/)</sub>

<a name="forge"></a>
### #&#8288;114 [forge](https://github.com/antoinezambelli/forge) <sub>score [65](../README.md#-how-we-rank "Score 65/100. Adoption: known (33) · Freshness: active (100) · Maintenance: healthy (84) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.3k · MIT · Dec 2026</sub>

**Guardrails proxy and library that make local LLM tool-calling more reliable.**

Forge validates tool calls from self-hosted models, rescues malformed ones (JSON in code fences, Mistral and Qwen formats), and retries with corrective messages. It runs as an OpenAI/Anthropic-compatible proxy in front of llama-server, Ollama, Llamafile, vLLM or Anthropic, as a Python WorkflowRunner, or as middleware inside your own loop. The README reports an 8B local model rising to 84% on its 26-scenario eval suite.

- **+** Proxy speaks OpenAI chat-completions and Anthropic /v1/messages; opencode, aider, Claude Code work unchanged
- **+** Rescue parsing handles code-fenced JSON, Mistral [TOOL_CALLS] and Qwen <tool_call> XML output
- **+** Supports llama-server, Ollama, Llamafile, vLLM and Anthropic backends, managed or external
- **+** Ships an eval harness and a published run-level results dataset on Hugging Face
- **−** Proxy mode skips prerequisite enforcement, step ordering and context compaction
- **−** Not an orchestrator: no multi-agent graphs or DAG planning
- **−** Proxy does not authenticate callers; it is a per-operator sidecar
- **−** Anthropic results were measured on v0.6.0, not re-run for v0.7.0

<sub>GPU optional · Docker · Needs A running LLM backend (llama-server, Ollama, Llamafile, vLLM, or Anthropic API), Python 3.12+ for the library · Models: GGUF, OpenAI-compatible endpoints, Ollama, vLLM AWQ/GPTQ, Anthropic · port 8081 · [Repo](https://github.com/antoinezambelli/forge) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/forge/)</sub>

<a name="trpc-agent-go"></a>
### #&#8288;115 [trpc-agent-go](https://github.com/trpc-group/trpc-agent-go) <sub>score [65](../README.md#-how-we-rank "Score 65/100. Adoption: niche (29) · Freshness: active (100) · Maintenance: fair (77) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.0k · Apache-2.0 · Dec 2026</sub>

**Go framework for LLM agents, graph workflows, tools, memory and evaluation.**

tRPC-Agent-Go is a Go library for building agent services. It provides LLM agents, chain, parallel and cycle multi-agent runners, a typed graph workflow engine (GraphAgent), in-memory and Redis memory services, knowledge retrieval, MCP tools, SKILL.md skills, evaluation sets, and OpenTelemetry tracing. It also integrates with the AG-UI and A2A protocols.

- **+** Go-native runner with streaming events and context cancellation of runs
- **+** GraphAgent offers typed state and multi-conditional fan-out routing, modeled on LangGraph
- **+** Built-in evaluation sets and OpenTelemetry tracing, with Langfuse examples
- **+** Supports AG-UI, A2A and MCP for frontends, agent interop and tools
- **−** Go only; no Python or TypeScript SDK
- **−** No visual builder or hosted UI; agents are defined in code
- **−** Needs an external LLM provider API key such as OpenAI or DeepSeek
- **−** Wide feature surface means docs are spread across many examples

<sub>no GPU · Needs LLM provider API key (OpenAI, DeepSeek, etc.), Redis (optional, for memory service) · Models: OpenAI-compatible APIs, DeepSeek · [Repo](https://github.com/trpc-group/trpc-agent-go) · [📖 Docs ↗](https://trpc-group.github.io/trpc-agent-go/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/trpc-agent-go/)</sub>

<a name="bub"></a>
### #&#8288;116 [bub](https://github.com/bubbuild/bub) <sub>score [65](../README.md#-how-we-rank "Score 65/100. Adoption: niche (23) · Freshness: active (100) · Maintenance: healthy (85) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.7k · Apache-2.0 · Dec 2026</sub>

**Python agent kernel and app with plugins, skills, and channel integrations.**

Bub is a Python agent kernel (`bub.core.Agent`) where you choose the model, tools, instructions, and conversation storage, plus an application built on that kernel. The app adds configuration, plugins, skills, and channel integration, and starts with `bub chat`. The kernel can be embedded in your own service, for example behind FastAPI.

- **+** Same kernel serves both SDK use and the packaged app
- **+** Model, tools, instructions and conversation storage are all selectable
- **+** Install scripts for macOS, Linux and Windows; `uv add bub` for the SDK
- **+** Documented FastAPI path for serving an agent over HTTP
- **−** SDK use requires Python 3.12+
- **−** App features need the `bub[app]` extra, separate from the base package
- **−** README has no code sample; setup detail lives in external docs

<sub>Docker + Compose · Needs Python 3.12+, uv · [Repo](https://github.com/bubbuild/bub) · [📖 Docs ↗](https://bub.build/docs/getting-started/) · [🌐 Site ↗](https://bub.build) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/bub/)</sub>

<a name="mobileagent"></a>
### #&#8288;117 [mobileagent](https://github.com/x-plug/mobileagent) <sub>score [64](../README.md#-how-we-rank "Score 64/100. Adoption: popular (71) · Freshness: active (100) · Maintenance: patchy (41) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 9.5k · MIT · Dec 2026</sub>

**GUI agents and GUI-Owl models that operate phones and PCs from screenshots.**

Research monorepo from Alibaba Tongyi Lab holding the Mobile-Agent series (v1 to v3.5), PC-Agent, UI-S1 and GUI-Critic-R1. The agents use vision-language models, including the GUI-Owl family built on Qwen3-VL, to read screens and act on Android, desktop and browser tasks. Each subproject has its own code, paper and evaluation setup, including OSWorld and AndroidWorld.

- **+** Open GUI-Owl weights from 2B to 235B, Instruct and Thinking variants
- **+** Covers mobile, PC and browser automation in one repository
- **+** Includes evaluation code for OSWorld and AndroidWorld
- **+** Every version has a paper and code under an MIT license
- **−** Research monorepo: setup differs per subproject, root README has no install steps
- **−** Hosted demos and API run on Alibaba Cloud ModelScope and Bailian
- **−** No tagged releases, so versions are tracked by subfolder

<sub>Needs Android device or emulator, Alibaba Cloud Bailian API (optional) · Models: GUI-Owl-1.5 (2B/4B/8B/32B/235B), GUI-Owl-7B, GUI-Owl-32B, Qwen3-VL · [Repo](https://github.com/x-plug/mobileagent) · [▶️ Demo ↗](http://modelscope.cn/studios/MobileAgentTest/computer_use) · [📖 Docs ↗](https://github.com/X-PLUG/MobileAgent/tree/main/Mobile-Agent-v3.5) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/mobileagent/)</sub>

<a name="swarms"></a>
### #&#8288;118 [swarms](https://github.com/kyegomez/swarms) <sub>score [64](../README.md#-how-we-rank "Score 64/100. Adoption: popular (66) · Freshness: recent (70) · Maintenance: fair (55) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 7.5k · Apache-2.0 · Dec 2026</sub>

**Python framework for orchestrating multi-agent workflows with MCP support.**

Swarms is a Python library for building LLM agents and combining them into multi-agent structures such as sequential, concurrent, DAG-based, hierarchical and mixture-of-agents workflows. Agents can use MCP servers via mcp_url, and MCPDeployer can serve an agent or swarm as an authenticated MCP server. The README claims 60+ multi-agent structures and a SwarmRouter that switches between them.

- **+** Prebuilt structures: Sequential, Concurrent, GraphWorkflow (DAG), Hierarchical, MixtureOfAgents, GroupChat
- **+** SwarmRouter switches swarm type through one swarm_type parameter
- **+** MCP client via mcp_url, plus MCPDeployer to serve agents as MCP servers with auth
- **+** Official Docker image for linux/amd64 and linux/arm64 on Python 3.13
- **−** Last tagged release is 2024-12-27, so the PyPI package may lag master
- **−** README examples use hosted model APIs; local model setup is not shown
- **−** Environment config lists a SWARMS_TELEMETRY_ON variable
- **−** Enterprise-grade and production-ready claims come with no benchmarks in the README

<sub>no GPU · Docker · Needs LLM provider API key (OpenAI, Anthropic or Groq), RouteHub or litellm (optional, swarms[fast]), rustworkx (optional) · Models: OpenAI, Anthropic, Groq · [Repo](https://github.com/kyegomez/swarms) · [📖 Docs ↗](https://docs.swarms.world) · [🌐 Site ↗](https://swarms.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/swarms/)</sub>

<a name="llphant"></a>
### #&#8288;119 [llphant](https://github.com/llphant/llphant) <sub>score [64](../README.md#-how-we-rank "Score 64/100. Adoption: niche (23) · Freshness: active (100) · Maintenance: healthy (81) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.7k · MIT · Dec 2026</sub>

**PHP library for LLM calls, RAG and vector stores, for Symfony and Laravel.**

LLPhant is a Composer package that gives PHP 8.1+ applications a client layer for LLM providers including OpenAI, Anthropic, Mistral, Ollama, LM Studio and OpenAI-compatible servers such as LocalAI. It also covers vector database integrations for retrieval-augmented generation and works with Symfony and Laravel. Recent additions include JevClassifier for typed classification and prompt-injection detection in QuestionAnswering.

- **+** Native PHP 8.1+ library installed with one Composer command
- **+** Supports hosted providers and local backends such as Ollama, LM Studio and LocalAI
- **+** Works with Symfony and Laravel
- **+** MIT license, with docs on Read the Docs
- **−** PHP only, so it does not fit Python or JavaScript stacks
- **−** Prompt-injection detection relies on the external Jev API and needs an API key
- **−** Uses the OpenAI PHP SDK as its main client
- **−** Needs the GD extension, or install with --ignore-platform-req=ext-gd

<sub>no GPU · Docker + Compose · Needs PHP 8.1+, Composer, OpenAI PHP SDK · Models: OpenAI, Anthropic, Mistral, Ollama, LM Studio · [Repo](https://github.com/llphant/llphant) · [📖 Docs ↗](https://llphant.readthedocs.org) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/llphant/)</sub>

<a name="pinchtab"></a>
### #&#8288;120 [pinchtab](https://github.com/pinchtab/pinchtab) <sub>score [63](../README.md#-how-we-rank "Score 63/100. Adoption: popular (74) · Freshness: active (100) · Maintenance: patchy (36) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 11k · MIT · Sep 2026</sub>

**HTTP server and CLI that lets AI agents drive Chrome with compact snapshots.**

PinchTab is a single Go binary (about 30 MB) that runs a control-plane HTTP server on port 9867 and manages headless or headed Chrome instances with persistent profiles. Agents navigate, snapshot the accessibility tree, click by stable element refs and extract text through a CLI or REST API. It also ships site audit and visual compare commands, and an agent skill for Claude, Cursor, Windsurf and Codex.

- **+** Text extraction at about 800 tokens per page, versus roughly 10,000 for raw output
- **+** Persistent named profiles keep logins across restarts; multiple isolated instances run in parallel
- **+** Binds to 127.0.0.1 by default, with sensitive endpoints off and a local-only site allowlist
- **+** CLI and HTTP API, plus audit and compare commands usable as a CI gate
- **−** Needs a locally installed Chrome or Chromium; none is bundled in the binary
- **−** Not designed for multi-tenant or public-internet exposure; remote setups must be secured manually
- **−** Default allowlist blocks public websites until the operator widens it
- **−** Windows support is limited and less tested; the daemon workflow is not recommended there

<sub>no GPU · Docker + Compose · Needs Chrome or Chromium, Docker (optional) · port 9867 · [Repo](https://github.com/pinchtab/pinchtab) · [📖 Docs ↗](https://pinchtab.com/docs) · [🌐 Site ↗](https://pinchtab.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/pinchtab/)</sub>

<a name="sensenova-skills"></a>
### #&#8288;121 [sensenova-skills](https://github.com/opensensenova/sensenova-skills) <sub>score [63](../README.md#-how-we-rank "Score 63/100. Adoption: popular (60) · Freshness: active (100) · Maintenance: patchy (50) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 6.1k · MIT · Dec 2026</sub>

**Agent Skills for office tasks: infographics, PPT, Excel analysis, deep research.**

A collection of SKILL.md-based skills that extend agent runtimes such as OpenClaw and hermes-agent with office workflows: image and infographic generation, HTML/PPTX slide decks, Excel analysis, multi-source deep research, code-driven video, and project tracking. They are designed to pair with the SenseNova Platform API and are installed by copying skill directories into the agent's skills folder.

- **+** Follows the Agent Skills convention; each skill is a self-contained directory with SKILL.md
- **+** Covers a full chain: Excel analysis, deep research, then PPT generation, with an end-to-end example
- **+** Install is a plain copy into ~/.openclaw/skills/ or ~/.hermes/skills/
- **+** Search skills aggregate ArXiv, Semantic Scholar, PubMed, GitHub, Stack Overflow, Reddit and YouTube
- **−** Needs a separate agent runtime (OpenClaw or hermes-agent); not usable standalone
- **−** Recommended LLM is the SenseNova Platform API, which needs a regional API key
- **−** Proactive agent still requires a model-configured Hermes CLI for background processing
- **−** Per-category Python dependencies and keys are scattered across separate docs pages

<sub>Needs OpenClaw or hermes-agent, SenseNova Platform API key, Python, Node Playwright and Chromium (PPT export) · Models: SenseNova Platform API, SenseNova U1.5 Lite, SenseNova 6.7 Flash · [Repo](https://github.com/opensensenova/sensenova-skills) · [▶️ Demo ↗](https://office.xiaohuanxiong.com/home) · [📖 Docs ↗](https://platform.sensenova.ai/docs) · [🌐 Site ↗](https://sensenova.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/sensenova-skills/)</sub>

<a name="griptape"></a>
### #&#8288;122 [griptape](https://github.com/griptape-ai/griptape) <sub>score [63](../README.md#-how-we-rank "Score 63/100. Adoption: known (36) · Freshness: active (100) · Maintenance: fair (73) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.6k · Apache-2.0 · Dec 2026</sub>

**Python framework for building LLM agents, pipelines, workflows and RAG apps.**

Griptape is a Python library that structures LLM applications around Agents, Pipelines and Workflows made of Tasks. Provider-specific behavior sits behind swappable Drivers for prompts, embeddings, vector stores, web search, image generation and observability. It also ships built-in Tools, a modular RAG Engine, and conversation and task memory that keeps large outputs out of the prompt.

- **+** Driver abstraction lets you swap LLM, vector store or search providers with little code change
- **+** Pipelines (sequential) and Workflows (parallel) are separate structures with child task wiring
- **+** Task Memory keeps large or sensitive tool outputs out of the LLM prompt
- **+** Built-in RAG, extraction, summary and eval engines, plus pydantic output schemas
- **−** Python only; no server, UI or deployment tooling in this repo
- **−** No-code builder is a separate product (Griptape Nodes), not part of this library
- **−** Examples default to OpenAI, so a hosted API key is the assumed path

<sub>no GPU · Needs LLM provider API (e.g. OpenAI) · Models: OpenAI chat models, pluggable prompt drivers · [Repo](https://github.com/griptape-ai/griptape) · [📖 Docs ↗](https://docs.griptape.ai/) · [🌐 Site ↗](https://www.griptapenodes.com/griptape-nodes-desktop) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/griptape/)</sub>

<a name="npcpy"></a>
### #&#8288;123 [npcpy](https://github.com/npc-worldwide/npcpy) <sub>score [63](../README.md#-how-we-rank "Score 63/100. Adoption: niche (18) · Freshness: active (100) · Maintenance: healthy (91) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.5k · MIT · Dec 2026</sub>

**Python library for building agents that call tools and coordinate in teams.**

npcpy builds multimodal agents that call Python tools and run model requests in parallel across a team. It supports local backends including llama.cpp, LM Studio, Ollama and omlx, plus hosted providers such as OpenAI and Gemini. It can also serve an agent team over a Flask REST API and update a knowledge graph as new text arrives.

- **+** Returns labels, yes/no probabilities and rubric scores in a consistent shape across providers.
- **+** Parses streamed responses through the same interface for Ollama and Gemini.
- **+** Attaches custom Python functions as tools through ToolAgent.
- **−** CodingAgent automatically executes code blocks returned by the model.
- **−** Custom debate rounds require code to pass each agent the others' responses.

<sub>Needs Flask for REST serving · Models: llama.cpp, LM Studio, Ollama, omlx, OpenAI · [Repo](https://github.com/npc-worldwide/npcpy) · [📖 Docs ↗](https://npcpy.readthedocs.io/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/npcpy/)</sub>

<a name="langchain-rust"></a>
### #&#8288;124 [langchain-rust](https://github.com/abraxas-365/langchain-rust) <sub>score [63](../README.md#-how-we-rank "Score 63/100. Adoption: niche (14) · Freshness: active (100) · Maintenance: healthy (97) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.4k · MIT · Dec 2026</sub>

**Rust port of LangChain with chains, agents, vector stores and loaders.**

A Rust crate implementing LangChain concepts: LLM chains, conversational and retrieval chains, tool-using and ReAct agents, memory, and output parsers. It connects to OpenAI, Azure OpenAI, Ollama and Anthropic Claude, and to about a dozen vector stores (Postgres, Qdrant, Pinecone, MongoDB Atlas, Redis and others) selected through Cargo feature flags. Document loaders cover PDF, Pandoc, HTML, CSV, git commits and source code.

- **+** Native Rust crate with async APIs and tracing spans for LLM calls, tools and agent steps
- **+** Vector stores such as Postgres, Qdrant, Redis and Milvus are opt-in Cargo features
- **+** Includes ReAct agent for models without tool calling, plus streaming events and cancellation
- **+** Local embeddings via FastEmbed and Ollama allow running without a hosted API
- **−** Only four LLM providers listed: OpenAI, Azure OpenAI, Ollama, Anthropic
- **−** SQLite vector search needs separately downloaded sqlite-vss or sqlite-vec libraries
- **−** Library only, with no UI, server or deployment tooling
- **−** README has no API reference; docs are on docs.rs and in example files

<sub>no GPU · Needs serde_json, OpenAI, Azure OpenAI or Anthropic API key, or Ollama, optional vector store backend, Pandoc (for PandocLoader) · Models: OpenAI, Azure OpenAI, Ollama, Anthropic Claude · [Repo](https://github.com/abraxas-365/langchain-rust) · [📖 Docs ↗](https://docs.rs/langchain-rust) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/langchain-rust/)</sub>

<a name="node-llama-cpp"></a>
### #&#8288;125 [node-llama-cpp](https://github.com/withcatai/node-llama-cpp) <sub>score [62](../README.md#-how-we-rank "Score 62/100. Adoption: known (31) · Freshness: active (100) · Maintenance: fair (76) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.2k · MIT · Dec 2026</sub>

**Node.js bindings for llama.cpp to run GGUF models locally from TypeScript.**

node-llama-cpp is an npm package that wraps llama.cpp so Node.js apps can load GGUF models and run chat sessions in-process. It supports Metal, CUDA and Vulkan, JSON-schema constrained output, function calling, embedding and reranking. It also ships a CLI, run with `npx -y node-llama-cpp chat`, for chatting with a model without writing code.

- **+** Pre-built binaries for macOS, Linux and Windows; source fallback needs cmake, not node-gyp or Python
- **+** Metal, CUDA and Vulkan backends, with hardware detected automatically
- **+** Can force output to valid JSON or a given JSON schema
- **+** Full TypeScript types, plus function calling, embedding and reranking APIs
- **−** Library for embedding in Node.js apps; the README describes no built-in HTTP server
- **−** Models are loaded from local file paths; the README example uses a GGUF file
- **−** Tied to llama.cpp, so limited to the models and formats it supports

<sub>GPU optional · Needs Node.js, cmake (only when building from source) · Models: GGUF · [Repo](https://github.com/withcatai/node-llama-cpp) · [📖 Docs ↗](https://node-llama-cpp.withcat.ai/guide/) · [🌐 Site ↗](https://node-llama-cpp.withcat.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/node-llama-cpp/)</sub>

<a name="anyjev"></a>
### #&#8288;126 [anyjev](https://github.com/nokia-applied-research/anyjev) <sub>score [62](../README.md#-how-we-rank "Score 62/100. Adoption: niche (23) · Freshness: active (100) · Maintenance: fair (75) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.7k · Apache-2.0 · Oct 2026</sub>

**Typed decisions with real probabilities from any open LLM's logits.**

AnyJev reads choice, yes/no and score questions from a model's next-token distribution instead of parsing generated text. The training-free Decider (L0) averages out option-order bias over rotations and divides out the label prior, with no labels. Tacit checkpoints (1.7B to 9B) are self-distilled to answer in one forward pass, with optional capped escalation to reasoning.

- **+** Returns a probability per option; no output parsing, so decisions cannot fail to parse
- **+** L0 on Qwen3-8B cut order-flip rate from 0.230 to 0.073 with no labels
- **+** Backends for transformers, vLLM, SGLang and llama.cpp (GGUF); Tacit runs on stock vllm serve
- **+** Escalation to reasoning is capped (default 20% of last 1,000) and reported per decision
- **−** Needs log-prob access, so hosted APIs without logits are not usable
- **−** HTTP gateway listens on 127.0.0.1 and has no authentication
- **−** Escalation results for Tacit-8B, 2B and 1.7B are not yet published
- **−** Narrow scope: classification-style decisions, not open-ended generation or agent loops

<sub>GPU optional · Needs transformers, vLLM, SGLang or llama.cpp, Hugging Face Tacit checkpoints · Models: Hugging Face transformers causal LMs, vLLM, SGLang, llama.cpp GGUF, Tacit 1.7B/2B/4B/8B/9B · port 8100 · [Repo](https://github.com/nokia-applied-research/anyjev) · [📖 Docs ↗](https://github.com/nokia-applied-research/AnyJev/blob/main/docs/levels.md) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/anyjev/)</sub>

<a name="camel"></a>
### #&#8288;127 [camel-ai/camel](https://github.com/camel-ai/camel) <sub>score [61](../README.md#-how-we-rank "Score 61/100. Adoption: widely used (84) · Freshness: active (92) · Maintenance: weak (29) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 18k · Apache-2.0 · Dec 2026</sub>

**Python framework for multi-agent systems, role-playing and synthetic data generation.**

CAMEL is a Python library, installed with pip install camel-ai, for building LLM agents and multi-agent societies. It provides ChatAgent, role-playing and workforce modules, toolkits, memory, retrievers, interpreters and benchmarks, plus data generation pipelines such as CoT, Self-Instruct and Source2Synth. It is run by a research community studying agent scaling behavior.

- **+** Covers agents, societies, memory, retrievers, interpreters and benchmarks in one package
- **+** Built-in synthetic data generation: CoT, Self-Instruct, Source2Synth, self-improving CoT
- **+** Cookbooks and Hugging Face datasets published (AI Society, Code, Math, Physics)
- **+** Installs from PyPI with optional extras such as web_tools
- **−** Research-oriented; production deployment guidance is not in the README
- **−** Quick start example uses OpenAI and needs an API key
- **−** Claim of simulating up to 1M agents is given without numbers or benchmarks
- **−** No Docker image or compose file

<sub>no GPU · Needs Python, LLM provider API key (e.g. OpenAI) · Models: OpenAI, multiple LLM backends via ModelFactory · [Repo](https://github.com/camel-ai/camel) · [▶️ Demo ↗](https://colab.research.google.com/drive/1AzP33O8rnMW__7ocWJhVBXjKziJXPtim?usp=sharing) · [📖 Docs ↗](https://docs.camel-ai.org) · [🌐 Site ↗](https://www.camel-ai.org/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/camel/)</sub>

<a name="ai-scientist"></a>
### #&#8288;128 [ai-scientist](https://github.com/sakanaai/ai-scientist) <sub>score [61](../README.md#-how-we-rank "Score 61/100. Adoption: widely used (82) · Freshness: active (100) · Maintenance: weak (22) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 15k · custom license · Dec 2026</sub>

**Pipeline where LLMs propose ideas, run experiments and write LaTeX papers.**

Runs an end-to-end loop in which an LLM generates research ideas, checks novelty via Semantic Scholar or OpenAlex, edits and runs experiment code, and writes a LaTeX paper. It also includes an LLM-based paper reviewer. Three templates ship (NanoGPT, 2D diffusion, grokking), plus community-contributed ones.

- **+** Covers idea generation, experiments, paper write-up and automated review in one pipeline
- **+** Supports OpenAI, Anthropic (including Bedrock and Vertex), DeepSeek, OpenRouter and Gemini
- **+** README cites typical cost under $15 per paper with Claude Sonnet 3.5
- **+** Custom templates follow a documented file layout (experiment.py, plot.py, prompt.json)
- **−** Executes LLM-written code; README says to containerize and restrict web access yourself
- **−** Needs Linux, NVIDIA GPU with CUDA and a full texlive install; CPU-only is impractical
- **−** Ideas limited to those expressible in code; only three templates are maintained
- **−** Custom license requires disclosing AI use in resulting manuscripts

<sub>GPU required · Needs PyTorch, CUDA, texlive-full, conda, Semantic Scholar API (optional), OpenAlex (optional) · Models: OpenAI GPT-4o, OpenAI o1, Claude Sonnet 3.5, DeepSeek, Llama 3.1 via OpenRouter · [Repo](https://github.com/sakanaai/ai-scientist) · [🌐 Site ↗](https://sakana.ai/ai-scientist/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/ai-scientist/)</sub>

<a name="oasis"></a>
### #&#8288;129 [oasis](https://github.com/camel-ai/oasis) <sub>score [61](../README.md#-how-we-rank "Score 61/100. Adoption: popular (58) · Freshness: active (100) · Maintenance: patchy (46) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 5.6k · Apache-2.0 · Dec 2026</sub>

**LLM-agent social media simulator for Twitter and Reddit-style platforms.**

OASIS is a Python library that simulates Twitter and Reddit-like platforms populated by LLM-driven agents, storing state in a database file. Agents choose from 23 actions (post, comment, follow, repost, search and others) and see content ranked by interest-based or hot-score recommenders. It targets research on information spread, polarization and herd behavior, with a stated scale of up to one million agents.

- **+** 23 agent actions, including follow, repost, quote, group chat and interview
- **+** Interest-based and hot-score recommendation algorithms built into the simulated platform
- **+** Per-agent model, tools and prompt customization, with a PettingZoo-style env interface
- **+** Installs from PyPI as camel-oasis; paper, dataset and docs site published
- **−** Token cost grows with agents and steps: 100 agents, one step used about 336k input tokens
- **−** Quick start only shows OpenAI; other providers go through CAMEL's model factory
- **−** Multi-modal platform support is still an open issue, not shipped
- **−** Last tagged release is December 2025, well behind the latest commits

<sub>no GPU · Needs camel-ai, LLM API key (OpenAI in quick start) · Models: OpenAI GPT-4o-mini, Qwen (via CAMEL), OpenAI embeddings for Twhin-Bert recommender · [Repo](https://github.com/camel-ai/oasis) · [▶️ Demo ↗](https://www.youtube.com/watch?v=lprGHqkApus&t=2s) · [📖 Docs ↗](https://docs.oasis.camel-ai.org/) · [🌐 Site ↗](https://www.camel-ai.org/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/oasis/)</sub>

<a name="adalflow"></a>
### #&#8288;130 [adalflow](https://github.com/sylphai-inc/adalflow) <sub>score [61](../README.md#-how-we-rank "Score 61/100. Adoption: known (50) · Freshness: active (100) · Maintenance: fair (53) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.2k · MIT · Nov 2026</sub>

**PyTorch-style Python library for building and auto-optimizing LLM pipelines and agents.**

AdalFlow is a Python library for building LLM task pipelines (chatbots, RAG, agents) with model-agnostic clients that can be switched via config. Its distinguishing feature is a training loop that treats a workflow as an auto-differentiation graph and optimizes prompts through textual gradients and few-shot bootstrapping. It also ships an Agent and Runner API with sync, async and streaming modes, plus tracing and human-in-the-loop support.

- **+** Textual gradient descent and few-shot bootstrap share one Trainer loop
- **+** Agent Runner offers sync, async and streaming calls with step history and tool events
- **+** Model-agnostic clients; switching providers is a config change
- **+** MIT licensed, installs with pip; tracing has an MLflow integration
- **−** Optimization needs Parameter, Generator, AdalComponent and Trainer concepts, a steeper learning curve
- **−** Accuracy claims versus other prompt optimizers come from the authors' own research
- **−** Quickstart calculator tool runs eval() on model-generated input, unsafe outside demos
- **−** Library only: no UI, server or deployment tooling

<sub>no GPU · Needs LLM provider API key (OPENAI_API_KEY in the quickstart) · Models: OpenAI, other providers via model clients · [Repo](https://github.com/sylphai-inc/adalflow) · [▶️ Demo ↗](https://colab.research.google.com/drive/1_YnD4HshzPRARvishoU4IA-qQuX9jHrT?usp=sharing) · [📖 Docs ↗](https://adalflow.sylph.ai/) · [🌐 Site ↗](https://sylph.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/adalflow/)</sub>

<a name="uagents"></a>
### #&#8288;131 [uagents](https://github.com/fetchai/uagents) <sub>score [61](../README.md#-how-we-rank "Score 61/100. Adoption: niche (21) · Freshness: active (100) · Maintenance: healthy (82) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.6k · Apache-2.0 · Dec 2026</sub>

**Python library for agents that run on schedules and message each other.**

uAgents is a Python library from Fetch.ai for building agents with decorators such as on_interval, which run handlers on a schedule or in response to events. Each agent has a cryptographically secured identity and registers on the Almanac, a smart contract on the Fetch.ai blockchain, so agents can find and message each other. Agents registered on Agentverse report start/stop, message and error events to its dashboard.

- **+** Decorator API: a scheduled agent is about ten lines of Python
- **+** Agent identities and messages are cryptographically signed, with seed-based fixed addresses
- **+** Installs with pip on Python 3.10 to 3.13, Apache-2.0 licensed
- **+** Optional telemetry to the Agentverse dashboard, toggled with report_events
- **−** Agent discovery depends on the Fetch.ai Almanac contract and Agentverse ecosystem
- **−** README shows no LLM integration beyond a link to an ASI:One example
- **−** Private keys go to a local private_keys.json unless a seed is set
- **−** Examples and integrations live in a separate uAgent-Examples repository

<sub>no GPU · Needs Fetch.ai blockchain (Almanac contract), Agentverse (optional) · [Repo](https://github.com/fetchai/uagents) · [📖 Docs ↗](https://uagents.fetch.ai/docs) · [🌐 Site ↗](https://fetch.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/uagents/)</sub>

<a name="shinkaevolve"></a>
### #&#8288;132 [shinkaevolve](https://github.com/sakanaai/shinkaevolve) <sub>score [61](../README.md#-how-we-rank "Score 61/100. Adoption: niche (20) · Freshness: active (100) · Maintenance: healthy (83) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.6k · Apache-2.0 · Dec 2026</sub>

**LLM-driven evolutionary search that improves programs against a verifier.**

ShinkaEvolve keeps a population of programs and uses an ensemble of LLMs as mutation operators (diff, full rewrite and crossover patches). Each candidate is scored by a user-supplied evaluate.py. Evaluations run locally or on Slurm (Conda or Docker), models are picked by a UCB bandit, and runs log to SQLite with a WebUI. Installed with pip as shinka-evolve.

- **+** Parallel async evaluation locally or on Slurm via Conda or Docker jobs
- **+** UCB bandit picks among multiple LLMs with cost weighting and a max_api_costs cap
- **+** Examples in Python, Julia, Fortran, Wolfram and Verilog, plus a Colab tutorial
- **+** Results go to SQLite and a WebUI, with optional Weights & Biases logging
- **−** Every task needs a programmatic verifier or score function
- **−** Default models are hosted APIs (OpenAI, Gemini); local models need extra setup
- **−** Some examples need extra toolchains, e.g. iverilog, yosys and OpenSTA for RTLLM
- **−** Run cost scales with LLM calls; no budget cap unless max_api_costs is set

<sub>Needs Python >=3.10, LLM API provider or local OpenAI-compatible server, Slurm (optional), Weights & Biases (optional) · Models: OpenAI, Gemini, local OpenAI-compatible endpoints, Headless CLI agents (Codex, Claude) · [Repo](https://github.com/sakanaai/shinkaevolve) · [▶️ Demo ↗](https://colab.research.google.com/github/SakanaAI/ShinkaEvolve/blob/main/examples/shinka_tutorial.ipynb) · [📖 Docs ↗](https://sakanaai.github.io/ShinkaEvolve/) · [🌐 Site ↗](https://sakana.ai/shinka-evolve/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/shinkaevolve/)</sub>

<a name="leancopilot"></a>
### #&#8288;133 [leancopilot](https://github.com/lean-dojo/leancopilot) <sub>score [61](../README.md#-how-we-rank "Score 61/100. Adoption: niche (13) · Freshness: active (100) · Maintenance: healthy (91) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.4k · MIT · Dec 2026</sub>

**Lean 4 package for LLM tactic suggestion, proof search and premise selection.**

Lean Copilot is a Lean 4 package that runs LLMs inside the prover. It adds the tactics `suggest_tactics`, `search_proof` (LLM tactics combined with aesop) and `select_premises` (LeanDojo retriever over a fixed mathlib4 snapshot). Built-in ByT5-small models run locally through CTranslate2 via FFI, and external models can be plugged in through an HTTP API spec.

- **+** Native Lean tactics; suggestions are clickable in the editor
- **+** Built-in models run locally via CTranslate2, with or without a GPU
- **+** Bring-your-own models via external API spec or Lean interfaces
- **+** Integrates with aesop for multi-tactic proof search
- **−** Requires Lean 4.3.0-rc2 or newer, and a version matching mathlib
- **−** Premise selection uses a fixed mathlib4 snapshot, not your current version
- **−** search_proof can emit proofs failing termination checks; rename theorem as workaround
- **−** Linux lean_exe targets need extra libstdc++ linker flags

<sub>GPU optional · Docker · Needs Lean 4, Git LFS, CTranslate2, OpenBLAS, CMake >= 3.7 (source builds), CUDA/cuDNN (optional) · Models: ByT5-small (CTranslate2), External models via HTTP API, Hugging Face downloads · [Repo](https://github.com/lean-dojo/leancopilot) · [🌐 Site ↗](https://leandojo.org/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/leancopilot/)</sub>

<a name="video-use"></a>
### #&#8288;134 [video-use](https://github.com/browser-use/video-use) <sub>score [60](../README.md#-how-we-rank "Score 60/100. Adoption: widely used (93) · Freshness: active (100) · Maintenance: weak (8) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 33k · MIT · Oct 2026</sub>

**Agent skill that edits raw video footage into a finished cut via ffmpeg.**

A skill for Claude Code, Codex and similar shell-capable agents that turns a folder of raw takes into edit/final.mp4. It transcribes each source with ElevenLabs Scribe, packs word-level transcripts into a text file the LLM reads, and renders cuts with ffmpeg. Filler removal, color grading, subtitles and animation overlays are included, followed by a self-evaluation pass on the rendered output.

- **+** Works from a ~12KB text transcript plus on-demand timeline images instead of dumping frames
- **+** Cuts on word boundaries with 30ms audio fades and silence-gap detection
- **+** Self-eval loop re-checks rendered cut boundaries and re-renders up to 3 times
- **+** Session notes persist in project.md so work resumes across sessions
- **−** Requires an ElevenLabs API key; transcription is a cloud call
- **−** Needs a separate agent such as Claude Code or Codex; not standalone
- **−** No release published; install is a git clone plus symlink
- **−** Animation overlays depend on extra tools like HyperFrames, Remotion or Manim

<sub>no GPU · Needs ffmpeg, ElevenLabs API (Scribe), Claude Code or Codex, uv or pip, yt-dlp (optional) · Models: Claude Code, Codex, Hermes, Openclaw · [Repo](https://github.com/browser-use/video-use) · [🌐 Site ↗](https://video-use.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/video-use/)</sub>

<a name="adk-js"></a>
### #&#8288;135 [adk-js](https://github.com/google/adk-js) <sub>score [60](../README.md#-how-we-rank "Score 60/100. Adoption: niche (19) · Freshness: active (100) · Maintenance: healthy (80) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.6k · Apache-2.0 · Dec 2026</sub>

**Code-first TypeScript SDK for building multi-agent LLM workflows.**

Google's Agent Development Kit for TypeScript lets you define agents, tools and orchestration in code, with Zod-validated tool parameters. It composes agents into sequential, parallel, loop and routed workflows, delegates to remote agents over A2A, and connects MCP servers. A CLI handles scaffolding, local runs, a dev web UI and Cloud Run deployment.

- **+** Ships ESM, CommonJS and web bundles; agents run in Node.js or the browser
- **+** Sequential, parallel, loop and routed workflows, plus A2A remote agents
- **+** Dev UI and CLI cover scaffolding, local runs and Cloud Run deploy
- **+** Tool parameters typed with Zod v3 and v4 schemas
- **−** Built-in tools centre on Google services: Search, Maps, Vertex AI Search
- **−** README examples only use Gemini; other model providers are not documented
- **−** Requires Node.js 20.19 or newer
- **−** Only Cloud Run is shown as a deployment target

<sub>no GPU · Needs Node.js 20.19+, Google AI Studio API key or Vertex AI · Models: Gemini · [Repo](https://github.com/google/adk-js) · [📖 Docs ↗](https://adk.dev/get-started/typescript) · [🌐 Site ↗](https://adk.dev) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/adk-js/)</sub>

<a name="clearai-dsh"></a>
### #&#8288;136 [clearai-dsh](https://github.com/clearailhc/clearai-dsh) <sub>score [60](../README.md#-how-we-rank "Score 60/100. Adoption: niche (2) · Freshness: active (100) · Maintenance: healthy (98) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 646 · Apache-2.0 · Nov 2026</sub>

**DSH plugin that builds a domain ontology from agent research sessions.**

ClearAI is a plugin for the DSH agent host that adds an "epistemic loop" preset: goals, hypotheses with refutation conditions, tests, and independent evaluation before a conclusion is committed. Results accumulate as a domain ontology with vocabulary, evidence-linked assertions and graphs, shown in Explore and Ontology panes. In the README's supply-chain case it took longer and used more tokens than native DSH.

- **+** Independent evaluator must verify L3/L4 claims; the model cannot declare a step complete
- **+** Refuted hypotheses and failed rounds are kept as records, not deleted
- **+** Ontology and lessons from earlier sessions can be retrieved by concept in later rounds
- **+** Installs as a prebuilt npm package via the DSH plugin manager, no build step
- **−** Requires DSH 0.2.2-rc.1 or later; unusable without that host
- **−** Supply-chain case: 2/3 stages in 109.91 min vs native DSH 3/3 in 20.30
- **−** Known processed tokens 78.64M vs 11.36M for native DSH in the same case
- **−** Integrity receipts are not a sandbox; shell commands can still write files

<sub>Needs DSH >= 0.2.2-rc.1, pnpm, Node.js · [Repo](https://github.com/clearailhc/clearai-dsh) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/clearai-dsh/)</sub>

<a name="risk-aware-trading-agents"></a>
### #&#8288;137 [risk-aware-trading-agents](https://github.com/jackson-cmd/risk-aware-trading-agents) <sub>score [60](../README.md#-how-we-rank "Score 60/100. Adoption: niche (1) · Freshness: active (100) · Maintenance: healthy (100) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 574 · MIT · Dec 2026</sub>

**Benchmark and paper-trading agents for US stocks, with news replayed by minute.**

Python package that benchmarks LLM trading agents (Llama, GPT, Claude, Gemini) on three frozen markets: the 2020 crash, the 2022 bear market and 2026. News is replayed at its publication minute and orders fill at the next open. It also includes rule-based US-stock agents with regime detection and a 30% cash floor, plus a dashboard, CLI and MCP server. The licensed headlines are not distributed, so replay needs your own news source.

- **+** Backtests fill at next open with news replayed by minute, plus a look-ahead check on each run
- **+** Public leaderboard of six models, blind and named modes, three seeds each
- **+** Core commands need no account or API key; LLM review can use Claude, Codex or Gemini CLI plans
- **+** Dashboard, CLI, Python API and MCP server; paper and live trading on 10 brokers
- **−** Licensed headlines behind the leaderboard are not distributed; replay needs 8-K filings, an API key or CSV
- **−** Built-in agent earned less than SPY from 2018 to 2026 (10.4% vs 14.1% a year)
- **−** Aimed at US stocks over days to weeks; no intraday trading
- **−** Live trading is supported, so misconfiguration can lose real money

<sub>no GPU · Docker + Compose · Needs Python 3.10+, Tailscale (optional, phone access), Broker account (optional) · Models: OpenAI GPT, Claude, Gemini, Ollama local models, OpenAI-compatible APIs (DeepSeek, Qwen) · port 8501 · [Repo](https://github.com/jackson-cmd/risk-aware-trading-agents) · [🌐 Site ↗](https://jackson-cmd.github.io/risk-aware-trading-agents/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/risk-aware-trading-agents/)</sub>

<a name="aisuite"></a>
### #&#8288;138 [aisuite](https://github.com/andrewyng/aisuite) <sub>score [59](../README.md#-how-we-rank "Score 59/100. Adoption: widely used (83) · Freshness: active (98) · Maintenance: weak (17) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 16k · MIT · Sep 2026</sub>

**Python library with one chat API across LLM providers, plus an agents layer.**

aisuite is a Python library that exposes an OpenAI-style Chat Completions interface across providers such as OpenAI, Anthropic, Google, Mistral, Ollama and AWS, selected with a "provider:model" string. On top of that it adds tool calling from plain Python functions with max_turns, an Agents API with a Runner, toolkits for files, git and shell, and MCP server support. The desktop app OpenWorker now lives in a separate repository.

- **+** Switch providers by changing one model string, e.g. openai:gpt-4o to anthropic:...
- **+** Plain Python functions become tools; schemas generated and calls executed automatically via max_turns
- **+** Agents API includes tool policies, state stores (memory, file, Postgres) and tracing
- **+** Native MCP client support and streaming, with async variant
- **−** Library only, no server, proxy, UI, rate limiting or caching
- **−** Streaming is limited to some providers and cannot be combined with max_turns
- **−** Provider SDKs and API keys are installed and managed separately by you
- **−** OpenWorker app moved out; only an archived snapshot remains in this repo

<sub>no GPU · Needs Provider API keys, Provider SDKs (optional extras), Node/npx for some MCP servers · Models: OpenAI, Anthropic, Google, Mistral, Hugging Face · [Repo](https://github.com/andrewyng/aisuite) · [📖 Docs ↗](https://github.com/andrewyng/aisuite/blob/main/docs/chat-completions-quickstart.md) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/aisuite/)</sub>

<a name="cuawright"></a>
### #&#8288;139 [cuawright](https://github.com/microsoft/cuawright) <sub>score [59](../README.md#-how-we-rank "Score 59/100. Adoption: popular (60) · Freshness: active (100) · Maintenance: weak (26) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 6.1k · MIT · Oct 2026</sub>

**Coding-model agent that writes Playwright scripts and runs desktop tasks in a VM.**

CUAWright gives a coding model a terminal to automate browsers and desktop applications. The browser runtime (formerly Webwright) writes and debugs Playwright scripts, with OpenAI, Anthropic and OpenRouter backends. The desktop runtime runs custom or official OSWorld-V2 tasks in an Ubuntu VM through a Responses-compatible API. It also ships Claude Code and Codex plugin manifests.

- **+** Browser runs leave reusable Playwright scripts, with trajectories and screenshots saved to disk
- **+** Reports 88.1% on Online-Mind2Web and 67.9% partial score on OSWorld-V2
- **+** Plugin manifests for Claude Code and Codex reuse the host agent, no extra API key
- **+** Browser core is small: httpx, pydantic, playwright and typer, with three model backends
- **−** Desktop mode needs Python 3.12+, Docker and gated Hugging Face task and asset access
- **−** Desktop runs do not export screenshot files or copy VM files to the host
- **−** Persistent live-browser config depends on a Browserbase cloud account
- **−** Desktop runtime is Apache-2.0 while the rest is MIT, so licensing is split

<sub>no GPU · Needs Python 3.10+ (3.12+ for desktop), Playwright Chromium, Docker (desktop), Hugging Face gated datasets (desktop), Browserbase (live-browser config) · Models: OpenAI, Anthropic, OpenRouter, Responses-compatible APIs · [Repo](https://github.com/microsoft/cuawright) · [📖 Docs ↗](https://arxiv.org/abs/2610.04116) · [🌐 Site ↗](https://microsoft.github.io/CUAWright/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/cuawright/)</sub>

<a name="mobile-use"></a>
### #&#8288;140 [mobile-use](https://github.com/minitap-ai/mobile-use) <sub>score [59](../README.md#-how-we-rank "Score 59/100. Adoption: known (44) · Freshness: active (100) · Maintenance: fair (51) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.5k · Apache-2.0 · Dec 2026</sub>

**LLM agent that operates Android and iOS devices from natural-language commands.**

Python agent that drives an Android device, emulator or iOS simulator through ADB or idb. It reads the UI accessibility tree and acts on a plain-language task. It can return scraped app data in a format you describe, such as a JSON list. It works with OpenAI, Google, xAI, OpenRouter, MiniMax and Anthropic, or any OpenAI-compatible endpoint.

- **+** Reports 100% on AndroidWorld, with a paper describing the multi-agent task decomposition
- **+** --output-description returns scraped app data in a shape you specify
- **+** LLM set per agent node in llm-config.override.jsonc, including OpenAI-compatible local models
- **+** Docker quick-launch script for Android; manual setup uses uv
- **−** Physical iOS devices are not supported; iOS works only on simulators on macOS
- **−** Limited effectiveness with games, which expose no accessibility tree data
- **−** Docker quickstart is Android-only and needs the device on the same Wi-Fi network
- **−** Last release is January 2026, while commits continue through November 2026

<sub>no GPU · Docker + Compose · Needs Android Debug Bridge (ADB), Xcode and fb-idb idb_companion (iOS, macOS only), uv, Python 3.12+, LLM provider API key · Models: OpenAI, Google, Google Vertex AI, xAI, OpenRouter · [Repo](https://github.com/minitap-ai/mobile-use) · [🌐 Site ↗](https://minitap.ai/benchmark) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/mobile-use/)</sub>

<a name="seedance-2-0"></a>
### #&#8288;141 [seedance-2.0](https://github.com/emily2040/seedance-2.0) <sub>score [58](../README.md#-how-we-rank "Score 58/100. Adoption: popular (69) · Freshness: active (100) · Maintenance: weak (24) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 8.7k · MIT · Sep 2026</sub>

**Agent skill that turns ideas into shot-by-shot Seedance 2.0 video prompts.**

Seedance 2.0 Skill OS is an agent skill that plans shots, binds reference assets and continues from an accepted clip, producing structured prompts for the Seedance 2.0 video model. Each prompt is rendered from a published shot table and passes a moderation pre-screen. Generation and its costs stay with your video provider.

- **+** Prompts ship with a shot table, so camera and eye-line geometry can be checked before paying for a render
- **+** Includes a moderation pre-screen step for prompts before submission
- **+** Example prompts in English, Chinese, Korean, Japanese and Russian; docs in six languages
- **+** MIT licensed, versioned (v6.7.0) with a changelog
- **−** Targets one video model, Seedance 2.0; other generators are not covered
- **−** Needs a separate video provider account; generation costs are paid there
- **−** Showcase clips shown are marked not rendered yet, with slates in their place
- **−** Prompts are long and prescriptive, repeating a lock line in every shot

<sub>no GPU · Needs Seedance 2.0 video provider account · Models: Seedance 2.0 · [Repo](https://github.com/emily2040/seedance-2.0) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/seedance-2-0/)</sub>

<a name="agent-squad"></a>
### #&#8288;142 [agent-squad](https://github.com/2fastlabs/agent-squad) <sub>score [58](../README.md#-how-we-rank "Score 58/100. Adoption: popular (67) · Freshness: active (100) · Maintenance: weak (26) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 7.8k · Apache-2.0 · Dec 2026</sub>

**Routes queries to specialized agents in Python, TypeScript and Swift.**

Agent Squad classifies each user query, picks the most suitable agent from those you register, and keeps conversation context across agents and sessions. It ships pre-built agents (Bedrock, Anthropic, OpenAI, Lex, Lambda), classifiers, storage, a SupervisorAgent for parallel team coordination, and a GroundedAgent that separates tool calling from answer writing. Python and TypeScript have feature parity; a Swift runtime targets iOS 16+ and macOS 14+.

- **+** Same orchestration model in Python 3.11+, TypeScript and on-device Swift
- **+** Classifier routing, streaming and non-streaming responses, pluggable storage and retrievers
- **+** SupervisorAgent queries sub-agents in parallel; GroundedAgent limits replies to fetched tool output
- **+** Swift runtime supports MCP tools, realtime voice and OTLP tracing
- **−** Pre-built agents and examples lean toward AWS (Bedrock, Lex, Lambda)
- **−** JevClassifier needs a TypeSafe AI API key and a paid external service
- **−** Swift quick start pins the main branch, not a tagged version
- **−** Moved from awslabs and renamed from multi-agent-orchestrator; old links and dependencies break

<sub>no GPU · Needs LLM provider API (Bedrock, Anthropic or OpenAI), TypeSafe AI API key (JevClassifier only) · Models: Amazon Bedrock, Anthropic, OpenAI, Amazon Lex, AWS Lambda · [Repo](https://github.com/2fastlabs/agent-squad) · [📖 Docs ↗](https://2fastlabs.github.io/agent-squad/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/agent-squad/)</sub>

<a name="researchstudio"></a>
### #&#8288;143 [researchstudio](https://github.com/microsoft/researchstudio) <sub>score [58](../README.md#-how-we-rank "Score 58/100. Adoption: known (48) · Freshness: active (100) · Maintenance: patchy (45) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.1k · MIT · Dec 2026</sub>

**Agent skills that take a research direction to idea card, poster, video and blog.**

ResearchStudio is a set of skills for Claude Code and Codex covering both ends of a paper. ResearchStudio-Idea turns an under-specified research direction into a reviewer-defensible idea card, grounded in a taxonomy induced from ICLR, ICML and NeurIPS submissions. ResearchStudio-Reel turns a finished paper PDF into a poster, narrated video, bilingual blog post and interactive reel viewer.

- **+** Covers pre-paper ideation and post-paper deliverables (poster, video, blog, reel) in one suite
- **+** Each half has an arXiv paper and a live demo page
- **+** Installs via install.sh or an interactive npx installer that writes .env
- **+** MIT licensed, active commits
- **−** Runs only inside Claude Code or Codex, so it needs an account with one of them
- **−** Recommends claude-opus-4.6 or gpt-5.5 or newer, which limits local model use
- **−** No tagged releases

<sub>Needs Claude Code or Codex, Python 3.10+, conda or uv, npx (optional installer), API keys (written to .env) · Models: claude-opus-4.6 or newer, gpt-5.5 · [Repo](https://github.com/microsoft/researchstudio) · [▶️ Demo ↗](https://microsoft.github.io/ResearchStudio/reel-page/) · [🌐 Site ↗](https://aka.ms/ResearchStudio) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/researchstudio/)</sub>

<a name="tuyaopen"></a>
### #&#8288;144 [tuyaopen](https://github.com/tuya/tuyaopen) <sub>score [58](../README.md#-how-we-rank "Score 58/100. Adoption: niche (29) · Freshness: active (100) · Maintenance: fair (53) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.0k · custom license · Dec 2026</sub>

**C/C++ SDK for building AI voice and agent hardware on Tuya, ESP32 and others.**

TuyaOpen is a cross-platform C/C++ SDK for firmware on Tuya T2/T3/T5 modules, ESP32 variants, LN882H, BK7231N and Ubuntu hosts. It covers speech features (ASR, KWS, TTS, STT) and connects devices to Tuya Cloud for remote control, OTA updates and hosted LLM workflows. Cloud-side models named in the README include ChatGPT, Gemini, Claude, Qwen, Doubao and Deepseek.

- **+** Targets real MCU hardware: Tuya T2/T3/T5, ESP32/C3/S3, LN882H, BK7231N
- **+** Can also be built for Ubuntu hosts, which helps with development
- **+** Ships speech building blocks (ASR, KWS, TTS, STT) plus Arduino and Lua companion projects
- **+** Documents debug serial ports and supported modules for each target platform
- **−** AI agent workflows and OTA depend on Tuya Cloud, not a fully self-hosted stack
- **−** Aimed at hardware firmware; not a general LLM app or agent library
- **−** Tuya modules are the primary targets; other chips have less documented support
- **−** README links to third-party submodules that may lag behind upstream

<sub>Docker · Needs Tuya Cloud · Models: ChatGPT, Gemini, Claude, Qwen, Doubao · [Repo](https://github.com/tuya/tuyaopen) · [📖 Docs ↗](https://tuyaopen.ai/docs/about-tuyaopen) · [🌐 Site ↗](https://tuyaopen.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/tuyaopen/)</sub>

<a name="yomo"></a>
### #&#8288;145 [yomo](https://github.com/yomorun/yomo) <sub>score [58](../README.md#-how-we-rank "Score 58/100. Adoption: niche (28) · Freshness: active (100) · Maintenance: healthy (97) · Agent-ready: none (0) (each out of 100, weighted). Penalty: no license. Click for how we rank.") · ⭐ 1.9k · no license · Dec 2026</sub>

**Framework for building LLM agents that call serverless functions.**

YoMo runs a Rust server that lets LLM agents call serverless tools. The quickstart uses Ollama with the ornith model and serves chat completions on port 9001. The development example defines a tool in TypeScript and shows how to invoke it directly over HTTP.

- **+** Provides HTTP endpoints for chat completions and direct tool calls.
- **+** Scaffolds a TypeScript tool project through the CLI.
- **+** Uses TLS 1.3 for agent communications.
- **−** The quickstart requires a separate Ollama installation and model download.
- **−** The quickstart starts the server and tool in separate processes.

<sub>Needs Ollama · Models: ornith via Ollama · port 9001 · [Repo](https://github.com/yomorun/yomo) · [📖 Docs ↗](https://yomo.run/) · [🌐 Site ↗](https://yomo.run/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/yomo/)</sub>

<a name="agently"></a>
### #&#8288;146 [agently](https://github.com/agentera/agently) <sub>score [58](../README.md#-how-we-rank "Score 58/100. Adoption: niche (22) · Freshness: active (100) · Maintenance: fair (72) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.7k · Apache-2.0 · Dec 2026</sub>

**Python framework for structured LLM output, actions, and event-driven workflows.**

Agently is a Python library for building AI service backends. It provides schema-based structured output with retries and key validation, streaming of partial structured fields, an Action runtime for local functions and MCP servers, and TriggerFlow, a signal-driven workflow engine with pause/resume. Models are reached through OpenAI-compatible endpoints, including hosted APIs and local Ollama.

- **+** Output schemas with required keys, parser feedback, retries and validation, not only provider JSON mode
- **+** Instant streaming mode exposes structured fields while the model is still generating
- **+** TriggerFlow workflows support pause/resume, save/load, sub-flows and close snapshots
- **+** Model pool with API key pools, round-robin selection and failover on 401/403/429
- **−** Python only; 4.2 will raise the minimum from Python 3.10 to 3.11
- **−** README is dense with release notes and states conflicting versions (4.1.4.8 and 4.1.4.11)
- **−** Sandbox providers (gVisor, Seatbelt, Landlock) stay inactive until selected and need external mechanisms
- **−** Content accuracy and business completion still need application-level review, per the README

<sub>no GPU · Needs Python >=3.10, OpenAI-compatible model endpoint (e.g. DeepSeek, Ollama) · Models: OpenAI-compatible chat endpoints, DeepSeek, Ollama · [Repo](https://github.com/agentera/agently) · [📖 Docs ↗](https://agently.tech/docs) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/agently/)</sub>

<a name="deepagentsjs"></a>
### #&#8288;147 [deepagentsjs](https://github.com/langchain-ai/deepagentsjs) <sub>score [58](../README.md#-how-we-rank "Score 58/100. Adoption: niche (22) · Freshness: active (100) · Maintenance: fair (71) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.7k · MIT · Dec 2026</sub>

**TypeScript agent harness with planning, filesystem tools and sub-agents on LangGraph.**

Deep Agents is a TypeScript package whose createDeepAgent() returns a ready-to-run agent with a write_todos planner, filesystem tools (read_file, write_file, edit_file, ls, glob, grep) and a task tool for sub-agents with isolated context. The result is a compiled LangGraph graph, so streaming, checkpointers and Studio work. It accepts any tool-calling chat model, custom tools and system prompts.

- **+** Working agent from one createDeepAgent() call with built-in planning, file and sub-agent tools
- **+** Returns a compiled LangGraph graph, so streaming and checkpointers carry over
- **+** Works with any tool-calling chat model; model, tools and prompt are swappable
- **+** Separate Node.js and browser entrypoints (deepagents/browser)
- **−** Tied to the LangChain and LangGraph stack, installed as peer dependencies
- **−** Yarn users must add six LangChain peer packages by hand
- **−** No built-in sandbox; the README says boundaries must be enforced at tool level
- **−** Library only, with no UI or hosted runtime included

<sub>no GPU · Needs @langchain/core, @langchain/langgraph, @langchain/langgraph-checkpoint, @langchain/langgraph-sdk, langchain, langsmith · Models: Any tool-calling LangChain chat model (e.g. ChatOpenAI) · [Repo](https://github.com/langchain-ai/deepagentsjs) · [📖 Docs ↗](https://docs.langchain.com/oss/javascript/deepagents/overview) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/deepagentsjs/)</sub>

<a name="agenui"></a>
### #&#8288;148 [agenui](https://github.com/agenui/agenui) <sub>score [58](../README.md#-how-we-rank "Score 58/100. Adoption: niche (10) · Freshness: active (100) · Maintenance: healthy (83) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.3k · Apache-2.0 · Dec 2026</sub>

**Native iOS, Android and HarmonyOS renderer for streamed A2UI generative UI.**

AGenUI is a mobile SDK that implements Google's A2UI v0.9 protocol. A shared C++ core parses streamed LLM output, keeps a virtual component tree and diffs changes, and native renderers on iOS, Android and HarmonyOS draw 22 built-in components. It also ships a catalog JSON schema, an agent skill for generating A2UI messages, and a local bring-your-own-key studio.

- **+** One C++ core shared across iOS, Android and HarmonyOS renderers
- **+** Implements A2UI v0.9 with 18 protocol components plus 4 SDK extensions
- **+** Custom component and function-call APIs let the LLM emit app-specific components
- **+** Ships a freestanding catalog schema and an installable A2UI generation skill
- **−** Mobile only; no web or desktop renderer is mentioned
- **−** Building from source needs Android Studio with NDK, Xcode with CocoaPods, or DevEco Studio
- **−** Output quality depends on the LLM chosen; README only advises testing several models
- **−** Chart, Markdown and Lottie components exist only in the playground, not the SDK

<sub>no GPU · Needs Android Studio Hedgehog+, NDK 27.3.13750724, Xcode 15+, CocoaPods, CMake, DevEco Studio 4.0+, ohpm · Models: DeepSeek, Qwen, GLM, OpenAI, Gemini · [Repo](https://github.com/agenui/agenui) · [📖 Docs ↗](https://github.com/AGenUI/AGenUI/blob/main/docs/QuickStart.md) · [🌐 Site ↗](https://genui.amap.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/agenui/)</sub>

<a name="outlines"></a>
### #&#8288;149 [outlines](https://github.com/dottxt-ai/outlines) <sub>score [57](../README.md#-how-we-rank "Score 57/100. Adoption: widely used (82) · Freshness: active (100) · Maintenance: weak (9) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 16k · Apache-2.0 · Nov 2026</sub>

**Python library that constrains LLM output to a type, schema or grammar.**

Outlines enforces structured output during generation: you pass a Python type (Literal, int, Pydantic model, Enum, Union, or a function signature) as `model(prompt, output_type)`. It wraps transformers and llama.cpp locally, vLLM and Ollama as servers, and OpenAI, Gemini and Dottxt as APIs. It also includes Jinja-based prompt templates.

- **+** Output type is a plain Python type or Pydantic model, passed as one argument
- **+** Same calling code across transformers, llama.cpp, vLLM, Ollama, OpenAI and Gemini
- **+** Can derive the output schema from a function signature for argument extraction
- **+** Built-in Jinja templates for reusable and few-shot prompts
- **−** Library only: no server, UI or CLI, you write Python to use it
- **−** Local use needs a separately loaded transformers or llama.cpp model
- **−** Returns JSON strings that you validate yourself with model_validate_json
- **−** README promotes the vendor's commercial services, such as schema audits and the Dottxt API

<sub>GPU optional · Needs transformers, pydantic · Models: transformers, llama.cpp, vLLM, Ollama, OpenAI · [Repo](https://github.com/dottxt-ai/outlines) · [📖 Docs ↗](https://dottxt-ai.github.io/outlines/latest/features/models/) · [🌐 Site ↗](https://dottxt.co) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/outlines/)</sub>

<a name="guardrails"></a>
### #&#8288;150 [guardrails-ai/guardrails](https://github.com/guardrails-ai/guardrails) <sub>score [57](../README.md#-how-we-rank "Score 57/100. Adoption: popular (66) · Freshness: active (92) · Maintenance: weak (20) · Agent-ready: minimal (40) (each out of 100, weighted). Click for how we rank.") · ⭐ 7.7k · Apache-2.0 · Aug 2026</sub>

**Python framework for validating LLM inputs and outputs and generating structured data.**

Guardrails is a Python library that wraps LLM calls with input and output guards built from validators, such as regex match, competitor check and toxic language. It also produces structured output from Pydantic models, using function calling or a schema added to the prompt. Guards run in-process or behind a Flask REST server started with `guardrails start`, which exposes an OpenAI SDK-compatible endpoint.

- **+** Several validators combine in one Guard, each with its own on_fail action
- **+** Structured output from Pydantic models via function calling or prompt schema
- **+** Guard server exposes an OpenAI SDK-compatible base URL for existing clients
- **+** Custom validators supported; works with proprietary and open-source LLMs
- **−** Hosted remote inferencing is being discontinued, planned cutoff August 25, 2026
- **−** Validators are moving to separate PyPI packages, so existing installs need migration
- **−** Hub validators need separate installs and `guardrails configure` setup
- **−** README examples use the legacy OpenAI completions API; one sample output is malformed

<sub>Needs Guardrails Hub validators (pip packages), LLM provider API (e.g. OpenAI) · Models: OpenAI, any LLM, proprietary or open-source · port 8000 · [Repo](https://github.com/guardrails-ai/guardrails) · [🌐 Site ↗](https://www.guardrailsai.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/guardrails/)</sub>

<a name="deep-chat"></a>
### #&#8288;151 [deep-chat](https://github.com/ovidijusparsiunas/deep-chat) <sub>score [57](../README.md#-how-we-rank "Score 57/100. Adoption: known (46) · Freshness: active (100) · Maintenance: patchy (38) · Agent-ready: none (15) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.8k · MIT · Dec 2026</sub>

**Embeddable web component that adds a chat UI to any website.**

Deep Chat is a front-end web component (<deep-chat>, installed via npm) that you embed in a page and point at your own backend or at one of 20+ AI APIs such as OpenAI and Claude. It handles file upload, webcam and microphone capture, speech-to-text, text-to-speech and Markdown rendering. It has examples for React, Vue, Svelte, Angular, Solid, Next and Nuxt, and can run a model in the browser through a separate web-llm module.

- **+** One custom element works across React, Vue, Svelte, Angular, Solid and plain JS
- **+** directConnection covers 20+ AI APIs, including OpenAI, Claude, Open WebUI, LiteLLM and Dify
- **+** Built-in camera, microphone, speech-to-text, text-to-speech and file upload
- **+** Server templates provided for Express, Nest, Flask, Spring, Go, SvelteKit and Next
- **−** Front-end component only; no user accounts or server-side chat history included
- **−** directConnection exposes the API key in the browser; README says prototyping only
- **−** Custom backends must match Deep Chat's request and response format, or use interceptors
- **−** In-browser model needs the separate deep-chat-web-llm module

<sub>GPU optional · Needs npm · Models: OpenAI, Claude, Open WebUI, LiteLLM, Dify · [Repo](https://github.com/ovidijusparsiunas/deep-chat) · [▶️ Demo ↗](https://deepchat.dev/playground) · [📖 Docs ↗](https://deepchat.dev/docs/connect) · [🌐 Site ↗](https://deepchat.dev/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/deep-chat/)</sub>

<a name="roast-room"></a>
### #&#8288;152 [roast-room](https://github.com/nateherkai/roast-room) <sub>score [57](../README.md#-how-we-rank "Score 57/100. Adoption: known (36) · Freshness: active (100) · Maintenance: patchy (35) · Agent-ready: partly (55) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.6k · custom license · Oct 2026</sub>

**Claude Code skill that runs a council of AI advisors on business decisions.**

Roast Room is a set of Claude Code skills and sub-agents that debate a business decision. Twelve advisor personas, each built from a person's public work, score your options in rounds, and the Chair writes a verdict to verdict.md plus a PDF. A zero-dependency Node app on localhost:4730 replays the sessions as a table view, and /newroaster builds additional advisors.

- **+** Runs on a Claude plan through Claude Code, no API key needed by default
- **+** Quotes are checked against each advisor's sources with check_quotes.py
- **+** /newroaster builds custom advisors from public or personal material
- **+** Web app has no npm dependencies and saves every session with PDF export
- **−** Full council uses 21 sub-agent runs for seven seats, a heavy bite of plan usage
- **−** Advisors are simulations of real people, not endorsed by them
- **−** Portrait generation needs a kie.ai key and opencv-python
- **−** License is reported as NOASSERTION; README says code is MIT

<sub>no GPU · Needs Claude Code, Node.js 20+, kie.ai API key (optional, portraits), yt-dlp (optional), pdftotext (optional), Anthropic API key (optional, api mode) · Models: Claude (via Claude Code), Anthropic API (optional) · port 4730 · [Repo](https://github.com/nateherkai/roast-room) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/roast-room/)</sub>

<a name="agent-framework"></a>
### #&#8288;153 [agent-framework](https://github.com/microsoft/agent-framework) <sub>score [57](../README.md#-how-we-rank "Score 57/100. Adoption: niche (0) · Freshness: active (100) · Maintenance: healthy (89) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 494 · MIT · Dec 2026</sub>

**Microsoft's Python and .NET framework for multi-agent workflows with checkpointing.**

Microsoft Agent Framework is a library for building agents and graph-based multi-agent workflows in Python and .NET, with a separate Go SDK. It supports sequential, concurrent, handoff and group orchestration, plus middleware, checkpointing, human-in-the-loop, OpenTelemetry tracing, YAML declarative agents and a DevUI. Providers include Microsoft Foundry, Azure OpenAI, OpenAI and the GitHub Copilot SDK.

- **+** Same agent and workflow APIs in Python and .NET, installed via pip or NuGet
- **+** Graph workflows with checkpointing, streaming, human-in-the-loop and time-travel
- **+** Built-in OpenTelemetry tracing and a middleware pipeline for request handling
- **+** Migration guides from Semantic Kernel and AutoGen
- **−** Quickstarts target Microsoft Foundry and Azure credentials first
- **−** Go SDK lives in a separate repository
- **−** Durable Task and Azure Functions samples are in a separate extension repo
- **−** Foundry hosted agents deployment ties hosting to Microsoft infrastructure

<sub>Needs Microsoft Foundry or other LLM provider credentials, Azure CLI (az login) for Azure auth · Models: Microsoft Foundry, Azure OpenAI, OpenAI, GitHub Copilot SDK · [Repo](https://github.com/microsoft/agent-framework) · [📖 Docs ↗](https://learn.microsoft.com/en-us/agent-framework/) · [🌐 Site ↗](https://devblogs.microsoft.com/agent-framework/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/agent-framework/)</sub>

<a name="unreal-agent"></a>
### #&#8288;154 [unreal-agent](https://github.com/unreallabsai/unreal-agent) <sub>score [56](../README.md#-how-we-rank "Score 56/100. Adoption: known (32) · Freshness: active (100) · Maintenance: fair (56) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.2k · MIT · Oct 2026</sub>

**Go library for async, crash-recoverable LLM agents, with a TUI and runner.**

Unreal Agent is a Go agent harness built around an append-only, forkable session store and idempotent inputs. A coordinator runs LLM turns and dispatches serializable operations to a swappable operation manager. The repo also ships a cloud agent runner and a terminal UI built on the library, plus benchmark runners.

- **+** Sessions are append-only, versioned, forkable, and recoverable after a crash
- **+** Inputs carry caller-supplied IDs, so redelivered events are deduplicated
- **+** Serializable operations let tools run in a remote sandbox via a proxy manager
- **+** Context builder, LLM adapter and operation manager are swappable interfaces
- **−** Built-in tool set is fixed to Bash, ViewImage and skill-use
- **−** Inbox deduplication is in-memory only and does not persist across restarts
- **−** No install steps, usage examples or provider list in the README
- **−** Session compatibility across versions is a stated goal, not a firm commitment

<sub>Docker · [Repo](https://github.com/unreallabsai/unreal-agent) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/unreal-agent/)</sub>

<a name="self-operating-computer"></a>
### #&#8288;155 [self-operating-computer](https://github.com/othersideai/self-operating-computer) <sub>score [55](../README.md#-how-we-rank "Score 55/100. Adoption: popular (73) · Freshness: recent (70) · Maintenance: patchy (41) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 10k · MIT · Dec 2026</sub>

**CLI that lets multimodal models control a computer through screenshots, mouse and keyboard.**

Python framework, installed with pip and run as `operate`, that sends screenshots to a multimodal model and executes the mouse and keyboard actions it returns until an objective is met. It supports GPT-4o, GPT-4.1, o1, Gemini Pro Vision, Claude 3, Qwen-VL and LLaVA via Ollama, with OCR and Set-of-Mark modes for locating click targets. Runs on macOS, Windows and Linux with X server.

- **+** Works with hosted models and a local LLaVA via Ollama, selected with the `-m` flag
- **+** OCR and Set-of-Mark modes ground clicks in on-screen text or detected buttons
- **+** Installs with `pip install self-operating-computer`; runs on macOS, Windows and Linux with X server
- **+** Optional voice input for the objective via `--voice`
- **−** README says LLaVA error rates are very high; local use is only a base to build on
- **−** Last release was 2025-02-28, and the README still lists older models like Claude 3
- **−** README says gpt-4o is required and needs $5 of OpenAI API spend to unlock
- **−** Needs Screen Recording and Accessibility permissions; no sandbox, actions run on the host

<sub>GPU optional · Needs OpenAI API key (default gpt-4o), Ollama (for LLaVA), portaudio (voice mode) · Models: GPT-4o, GPT-4.1, o1, Gemini Pro Vision, Claude 3 · [Repo](https://github.com/othersideai/self-operating-computer) · [▶️ Demo ↗](https://github.com/OthersideAI/self-operating-computer/assets/42594239/9e8abc96-c76a-46fb-9b13-03678b3c67e0) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/self-operating-computer/)</sub>

<a name="openai-kotlin"></a>
### #&#8288;156 [openai-kotlin](https://github.com/aallam/openai-kotlin) <sub>score [55](../README.md#-how-we-rank "Score 55/100. Adoption: niche (27) · Freshness: active (100) · Maintenance: fair (58) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.9k · MIT · Oct 2026</sub>

**Unofficial Kotlin Multiplatform client for the OpenAI API with coroutines.**

A Kotlin library that wraps OpenAI's REST API (responses, chat, embeddings, images, audio, realtime, batch, vector stores and more) using coroutines and Ktor. It targets Kotlin Multiplatform, and the JVM artifact also works from Maven projects. It is unofficial and not affiliated with OpenAI.

- **+** Kotlin Multiplatform: shared code in commonMain, with a Ktor engine chosen per target
- **+** Covers many endpoints: Responses, Realtime, Batch, Vector Stores, Webhooks, Containers, Skills
- **+** Bundled ProGuard/R8 rules and a BOM artifact for Gradle version alignment
- **+** MIT license, with guides, sample apps and mocked offline tests that need no API key
- **−** Unofficial library; it may lag behind or diverge from OpenAI API changes
- **−** You must add a Ktor engine dependency yourself; none is bundled
- **−** Retired APIs (Assistants, Threads, Runs, Fine-tunes) remain in the client but their endpoints are shut down
- **−** Targets OpenAI's API; the README does not mention other providers

<sub>no GPU · Needs OpenAI API key, Ktor client engine, Gradle · Models: OpenAI API models · [Repo](https://github.com/aallam/openai-kotlin) · [📖 Docs ↗](https://mouaad.aallam.com/openai-kotlin/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/openai-kotlin/)</sub>

<a name="octotools"></a>
### #&#8288;157 [octotools](https://github.com/octotools/octotools) <sub>score [55](../README.md#-how-we-rank "Score 55/100. Adoption: niche (17) · Freshness: active (100) · Maintenance: fair (65) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.5k · MIT · Dec 2026</sub>

**Python agent framework with a planner, executor and pluggable tool cards.**

OctoTools is a training-free Python framework in which a planner chooses steps and an executor runs tools described by standardized tool cards. It works with hosted LLM APIs (OpenAI, Anthropic, Gemini and others) and with local models through vLLM, Ollama or LiteLLM. It also includes benchmark scripts for the 16 tasks in its paper and a task-specific toolset optimization algorithm.

- **+** Tool cards let new tools be added without retraining or changing the framework
- **+** Many engines: OpenAI, Azure, Anthropic, Gemini, Grok, DeepSeek, TogetherAI, vLLM, Ollama, LiteLLM
- **+** Ships benchmark scripts to reproduce the paper's 16-task results
- **+** Installs from PyPI as octotoolkit; code-execution tool is left out of the default tool set
- **−** Python_Code_Generator_Tool runs model-generated code unsandboxed with the process's permissions
- **−** Benchmark scripts and tool tests need an editable install from GitHub
- **−** Google Search tool needs a Google API key and CX; other tools need extra keys
- **−** No GitHub release published; MCP tool support is commented out in the TODO list

<sub>GPU optional · Needs Python 3.11, LLM provider API key or local vLLM/Ollama server, Google Custom Search API (optional) · Models: OpenAI, Azure OpenAI, Anthropic, Gemini, Grok · [Repo](https://github.com/octotools/octotools) · [▶️ Demo ↗](https://huggingface.co/spaces/OctoTools/octotools) · [📖 Docs ↗](https://github.com/octotools/octotools/tree/main/tutorials) · [🌐 Site ↗](https://octotools.github.io/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/octotools/)</sub>

<a name="lightagent"></a>
### #&#8288;158 [lightagent](https://github.com/wanxingai/lightagent) <sub>score [55](../README.md#-how-we-rank "Score 55/100. Adoption: niche (9) · Freshness: active (100) · Maintenance: fair (75) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.3k · Apache-2.0 · Nov 2026</sub>

**Python agent framework with tools, memory, swarm routing and DAG workflows.**

LightAgent is a Python library for building agents with custom tools, MCP (stdio, SSE, Streamable HTTP), optional mem0-based user memory and OpenAI-compatible streaming. It adds LightSwarm for role-based delegation, LightFlow for deterministic multi-step workflows, and LightDAG for verified dynamic task graphs. An optional event-sourced runtime provides durable SQLite-backed sessions, approvals and recovery.

- **+** Covers routing, fixed workflows and dynamic verified DAGs in one library
- **+** Human approval hooks, guardrail templates and deterministic LightEvaluator regression cases
- **+** Works with any OpenAI-compatible endpoint, including vLLM and llama.cpp
- **+** Offline examples run without a model, API key or network
- **−** Many docs for the newest features are only in Chinese
- **−** Core ships no production UI; research panel is a separate extension
- **−** Arbitrary Python execution tools are blocked; a custom sandbox tool is needed
- **−** Large API surface across many layers; SharedMemoryPool is still a prototype

<sub>no GPU · Needs Python, mem0 (optional), MCP (optional), Langfuse (optional), LiteLLM (optional) · Models: OpenAI, OpenRouter, DeepSeek, Qwen, Zhipu ChatGLM · [Repo](https://github.com/wanxingai/lightagent) · [📖 Docs ↗](https://sufe-aiflm-lab.github.io/LightAgent/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/lightagent/)</sub>

<a name="openmanus"></a>
### #&#8288;159 [openmanus](https://github.com/foundationagents/openmanus) <sub>score [54](../README.md#-how-we-rank "Score 54/100. Adoption: widely used (97) · Freshness: recent (60) · Maintenance: weak (24) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 59k · MIT · Aug 2026</sub>

**Python agent that carries out terminal-entered tasks with LLM tools and a browser.**

OpenManus is a Python agent framework, an open reimplementation of Manus, that takes a task typed in the terminal and carries it out with tools. It drives a browser through the Browser Use CLI MCP server and calls an LLM endpoint configured in config.toml. Extra entry points cover an MCP tool version, an experimental multi-agent flow, and an optional data analysis agent.

- **+** Browser automation via Browser Use MCP server; local Chrome mode needs no API key
- **+** Separate entry points: main.py, run_mcp.py and run_flow.py for multi-agent
- **+** Simple config.toml with separate LLM and vision model settings
- **+** MIT license, active commits, and a Hugging Face demo space
- **−** Multi-agent flow is described by the README as unstable
- **−** Terminal-only interface, no web UI or user accounts
- **−** No tagged release since 2025-04-10
- **−** README shows only OpenAI-style API setup, no local model guidance

<sub>no GPU · Docker · Needs Python 3.12, uv or conda, LLM API key, Browser Use CLI (uvx), Chrome or Chromium, Playwright (BrowserGym) · Models: OpenAI-compatible API (gpt-4o in example config) · [Repo](https://github.com/foundationagents/openmanus) · [▶️ Demo ↗](https://huggingface.co/spaces/lyh-917/OpenManusDemo) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/openmanus/)</sub>

<a name="tree-of-thoughts"></a>
### #&#8288;160 [tree-of-thoughts](https://github.com/kyegomez/tree-of-thoughts) <sub>score [54](../README.md#-how-we-rank "Score 54/100. Adoption: popular (53) · Freshness: recent (70) · Maintenance: fair (58) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.6k · Apache-2.0 · Sep 2026</sub>

**Tree-search reasoning for LLMs with BFS/DFS, pruning and backtracking.**

Implements Tree of Thoughts, now shipped as `TreeOfThoughts` in the Swarms framework. The model proposes candidate steps, scores them by value or vote, prunes below a threshold, and searches breadth-first with a beam or depth-first with backtracking. Outputs are validated function calls against Pydantic schemas, and any LiteLLM model with function calling works. The repo holds examples in Game of 24, physics, logic and math, plus four copy-paste prompts.

- **+** BFS and DFS search, propose or sample generation, value or vote scoring, all configurable
- **+** Structured function-call outputs validated by Pydantic, so search never parses prose
- **+** Works with any LiteLLM provider that supports function calling
- **+** `max_expansions` caps cost; result object exposes steps, LLM calls and token usage
- **−** Standalone code now lives in Swarms; install requires the full `swarms` package
- **−** Monte Carlo tree search and tree visualization are unchecked on the roadmap
- **−** Cost grows with thoughts, breadth, depth and evaluator samples; many model calls per task
- **−** No tagged release since 2023-07-29

<sub>no GPU · Needs swarms, LiteLLM, Pydantic, LLM provider API key · Models: OpenAI, Anthropic, Groq, any LiteLLM function-calling model · [Repo](https://github.com/kyegomez/tree-of-thoughts) · [📖 Docs ↗](https://docs.swarms.world) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/tree-of-thoughts/)</sub>

<a name="burr"></a>
### #&#8288;161 [burr](https://github.com/apache/burr) <sub>score [54](../README.md#-how-we-rank "Score 54/100. Adoption: known (36) · Freshness: active (100) · Maintenance: patchy (44) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.6k · Apache-2.0 · Dec 2026</sub>

**Python state-machine library for stateful agents and chatbots, with a tracing UI.**

Apache Burr (incubating) lets you write LLM apps, agents and simulations as state machines built from plain Python functions with declared reads and writes. It ships a dependency-free core library, a local telemetry UI for tracing and debugging runs, and pluggable persisters for saving and loading application state. It does not prescribe how you call models or manage data.

- **+** Core library has no dependencies; actions are plain Python functions with declared reads/writes
- **+** Bundled UI traces and monitors execution in real time; started with the `burr` command
- **+** Pluggable persisters save and load state, e.g. for agent memory
- **+** Not tied to LLMs; examples include simulations and hyperparameter tuning
- **−** No asynchronous event-based orchestration, per its own comparison table
- **−** Retries and exception management are listed as planned, not built in
- **−** Hosted deployment and FastAPI integration are roadmap items; Burr Cloud is waitlist only
- **−** Python only; requires Python 3.10+

<sub>no GPU · Needs OpenAI API key (optional, for the demo chatbot) · Models: Any LLM via user code, OpenAI (demo chatbot) · [Repo](https://github.com/apache/burr) · [📖 Docs ↗](https://burr.apache.org/) · [🌐 Site ↗](https://burr.apache.org/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/burr/)</sub>

<a name="skillnet"></a>
### #&#8288;162 [skillnet](https://github.com/zjunlp/skillnet) <sub>score [54](../README.md#-how-we-rank "Score 54/100. Adoption: niche (18) · Freshness: active (100) · Maintenance: fair (62) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.5k · MIT · Dec 2026</sub>

**Search, create, evaluate and route reusable agent skills.**

SkillNet is a Python SDK and CLI (skillnet-ai) for managing agent skill folders containing SKILL.md. It searches a hosted catalog of 500K+ GitHub skills, downloads them, generates new ones from prompts, repos, documents or traces, and rates them on five quality dimensions. It also builds a relationship graph over local skills, routes tasks to a subset, and includes a local browser UI.

- **+** Search and public downloads need no API key; the REST search endpoint is public
- **+** Evaluation rates safety, completeness, executability, maintainability and cost without running skill scripts
- **+** Same six operations in SDK, CLI with --json output, and an installable agent skill
- **+** Create, evaluate and analyze accept any OpenAI-compatible Chat Completions endpoint
- **−** Routing needs an embedding endpoint plus a separate Claude, Codex or DeepSeek Harness SDK
- **−** Hosted search service defaults to a plain HTTP URL on openkg.cn
- **−** MCP server is a separate community repo needing Node.js and the Python package
- **−** Scientific demo notebook uses a predefined plan and simulated data in parts

<sub>no GPU · Needs Python 3.10+, OpenAI-compatible Chat Completions endpoint, Embedding endpoint (analyze, route), Claude, Codex or DeepSeek Harness SDK (route), GitHub (downloads) · Models: OpenAI-compatible chat API (default gpt-4o), Claude, Codex, DeepSeek Harness · port 8765 · [Repo](https://github.com/zjunlp/skillnet) · [📖 Docs ↗](https://github.com/zjunlp/skillnet/blob/main/skillnet-ai/README.md) · [🌐 Site ↗](http://skillnet.openkg.cn/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/skillnet/)</sub>

<a name="clawbench"></a>
### #&#8288;163 [clawbench](https://github.com/tiger-ai-lab/clawbench) <sub>score [54](../README.md#-how-we-rank "Score 54/100. Adoption: niche (15) · Freshness: active (100) · Maintenance: fair (50) · Agent-ready: minimal (45) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.4k · Apache-2.0 · Dec 2026</sub>

**Benchmark for AI browser agents on everyday tasks across live websites.**

ClawBench runs AI browser agents in isolated Docker or Podman containers with Chromium and records each run in five layers: video, requests, actions, screenshots and agent messages. Scoring is two-stage: a deterministic check that the final HTTP request matched the task, then an LLM judge (default deepseek-v4-pro). It covers 281 tasks across 163 live sites in V1 and V2, plus a 20-task Lite subset.

- **+** Five-layer recording per run, with public trace datasets on Hugging Face
- **+** Two-stage scoring: deterministic request interception, then lenient or strict LLM judge
- **+** Reproduce command checks published rows; README claims agreement within ±2 pp on V2
- **+** 20-task ClawBench-Lite subset allows a cheaper first run
- **−** Tasks run against live websites, so results can drift as sites change
- **−** Default judge needs an external API model; running without scoring is possible
- **−** Needs a running Docker or Podman engine plus API keys for each evaluated model
- **−** Codex and Claude Code runs on V2 are not yet in the published results

<sub>no GPU · Needs Docker or Podman, uv, Python 3.11+, LLM provider API keys, Chromium (in container) · Models: claude-opus-4-7, gpt-5.5, glm-5.1, deepseek-v4-pro, OpenRouter models · [Repo](https://github.com/tiger-ai-lab/clawbench) · [▶️ Demo ↗](https://claw-bench.com/leaderboard) · [📖 Docs ↗](https://github.com/TIGER-AI-Lab/ClawBench/blob/main/docs/README.md) · [🌐 Site ↗](https://claw-bench.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/clawbench/)</sub>

<a name="emilia-protocol"></a>
### #&#8288;164 [emilia-protocol](https://github.com/emiliaprotocol/emilia-protocol) <sub>score [54](../README.md#-how-we-rank "Score 54/100. Adoption: niche (1) · Freshness: active (92) · Maintenance: fair (63) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 517 · Apache-2.0 · Dec 2026</sub>

**Authorization gate that binds agent tool calls to exact, approved actions.**

EMILIA Gate sits in front of a protected tool, such as an MCP payment tool, and refuses calls unless signed evidence matches the exact action (amount, vendor, destination). Approvals are consumed once, so changed details, replay and forged receipts are rejected. The open protocol is published as IETF Internet-Drafts, with offline receipt verification, an MCP server, a scanner and LangChain and smolagents wrappers.

- **+** Binds approval to exact action fields; changed amount or destination is refused
- **+** Receipts verify offline; browser verifier uploads nothing
- **+** Ships runnable local demos, a conformance pack and a Tamarin formal model
- **+** Wrappers for MCP, LangChain, smolagents and a GitHub merge check
- **−** Demos use generated keys, in-memory state and mock tools; production needs durable shared state
- **−** Protects only fully mediated paths; bypass routes to the provider credential are not covered
- **−** Standards are individual Internet-Drafts, not adopted by any IETF working group
- **−** Managed Gate and Assurance Plane are a separate commercial offering

<sub>no GPU · Docker + Compose · Needs Node.js 20.19+, npm · [Repo](https://github.com/emiliaprotocol/emilia-protocol) · [▶️ Demo ↗](https://www.emiliaprotocol.ai/try) · [📖 Docs ↗](https://www.emiliaprotocol.ai/proof) · [🌐 Site ↗](https://www.emiliaprotocol.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/emilia-protocol/)</sub>

<a name="dexter"></a>
### #&#8288;165 [dexter](https://github.com/virattt/dexter) <sub>score [53](../README.md#-how-we-rank "Score 53/100. Adoption: widely used (90) · Freshness: active (99) · Maintenance: weak (11) · Agent-ready: minimal (30) (each out of 100, weighted). Penalty: no license. Click for how we rank.") · ⭐ 28k · no license · Sep 2026</sub>

**Terminal agent that plans and runs financial research using live market data.**

Dexter is a TypeScript agent that runs on Bun. It breaks a financial question into research steps, calls tools for income statements, balance sheets and cash flow data from Financial Datasets, and checks its own results before answering. It supports OpenAI, Anthropic, Google, xAI, OpenRouter and Ollama models, and can also be reached through a WhatsApp gateway.

- **+** Logs every tool call and agent step to JSONL scratchpad files for inspection
- **+** Includes loop detection and step limits against runaway execution
- **+** Eval suite with LangSmith tracking and LLM-as-judge scoring
- **+** Multiple model providers, including local Ollama
- **−** Needs a Financial Datasets API key, a third-party data service
- **−** Setup lists an OpenAI key as a prerequisite; fully local use is not documented
- **−** Focused on financial research, not a general-purpose agent library
- **−** README says it is not intended for real trading or investment

<sub>no GPU · Needs Bun, Financial Datasets API, Exa or Tavily (optional, web search), LangSmith (evals) · Models: OpenAI, Anthropic, Google, xAI, OpenRouter · [Repo](https://github.com/virattt/dexter) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/dexter/)</sub>

<a name="owl"></a>
### #&#8288;166 [owl](https://github.com/camel-ai/owl) <sub>score [53](../README.md#-how-we-rank "Score 53/100. Adoption: widely used (85) · Freshness: active (100) · Maintenance: weak (26) · Agent-ready: none (0) (each out of 100, weighted). Penalty: no license. Click for how we rank.") · ⭐ 20k · no license · Dec 2026</sub>

**Multi-agent framework on CAMEL for browser, search, code and document tasks.**

OWL is a Python multi-agent framework built on CAMEL-AI that runs a society of agents with toolkits for Playwright browser control, web search, document parsing, code execution and MCP servers. It reports a 69.09 average on the GAIA benchmark and ships example scripts for OpenAI, Claude, Gemini, Qwen, Deepseek and Ollama, plus a web UI. The README recommends OpenAI models and says other models score lower on complex tasks.

- **+** Reports 69.09 average on GAIA, with a separate branch for reproducing benchmark runs
- **+** Many built-in toolkits: Playwright browser, search engines, Office/PDF parsing, code execution, MCP
- **+** Example scripts for OpenAI, Claude, Gemini, Qwen, Deepseek, Azure and Ollama
- **+** Training dataset and model checkpoints released on Hugging Face
- **−** No license detected in the repository metadata
- **−** README says non-OpenAI models perform significantly worse on complex tasks
- **−** Needs models with strong tool calling; multimodal toolkits also need multimodal models
- **−** Training code is listed as coming soon; GAIA runs need separate branches

<sub>no GPU · Needs Python 3.10-3.12, CAMEL-AI, Playwright, Node.js (for MCP), LLM API key (e.g. OPENAI_API_KEY) · Models: OpenAI, Claude, Gemini, Qwen, Deepseek · [Repo](https://github.com/camel-ai/owl) · [🌐 Site ↗](https://www.camel-ai.org/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/owl/)</sub>

<a name="instagram-agent-skill"></a>
### #&#8288;167 [instagram-agent-skill](https://github.com/jakeschincariol/instagram-agent-skill) <sub>score [53](../README.md#-how-we-rank "Score 53/100. Adoption: widely used (80) · Freshness: active (95) · Maintenance: weak (2) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 14k · MIT · Sep 2026</sub>

**Thirteen Claude skills for writing Instagram Reels, captions, carousels and DMs.**

A set of thirteen Claude skills that draft Instagram content: Reel scripts from 26 hook formulas, captions, carousels, stories, profile rewrites, comments, replies and DMs. Five local Python scripts with no dependencies score hooks, time beat sheets, lint captions, strip AI tells from text and rank outlier reels. Nothing is posted; every skill ends with copy-ready text.

- **+** Five Python tools run locally with no dependencies, no network and no uploads
- **+** Author publishes measured results: hook scorer AUC 0.83 on bad hooks, 0.56 on winners
- **+** Caption linter previews the 125-character feed cutoff and enforces the five-hashtag cap
- **+** Humanizer lexicon in slop.json (154 terms) is editable; installs as skills or plugin
- **−** Hook scorer barely separates a creator's hits from misses (AUC 0.56)
- **−** Validated on 74 YouTube Shorts hooks, not Instagram Reels
- **−** Does not post, comment or DM; you publish everything manually
- **−** Full tooling needs Claude Code; pasted into plain chat it loses the Python tools

<sub>no GPU · Needs Claude Code, Python 3 · Models: Claude · [Repo](https://github.com/jakeschincariol/instagram-agent-skill) · [🌐 Site ↗](https://opusjake.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/instagram-agent-skill/)</sub>

<a name="youtube-agent-skill"></a>
### #&#8288;168 [youtube-agent-skill](https://github.com/jakeschincariol/youtube-agent-skill) <sub>score [53](../README.md#-how-we-rank "Score 53/100. Adoption: popular (77) · Freshness: active (96) · Maintenance: weak (4) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 11k · MIT · Sep 2026</sub>

**Eleven Claude skills for scripting, packaging and analyzing YouTube videos.**

A set of eleven Claude skills (/yt-script, /yt-package, /yt-edit, /yt-retention, /yt-viral and others) that draft scripts, lint title and thumbnail pairs, build edit decision lists and read retention exports. Six of them are backed by dependency-free Python 3 scripts, such as a hook scorer built on 21 hook formulas. Nothing is published; each skill outputs text for the creator to upload.

- **+** Six Python tools run on plain Python 3 with no dependencies
- **+** No API key or account connection needed; MIT licensed
- **+** Installs via git copy, Claude Code plugin, or pasted SKILL.md
- **+** README states hookscore.py limits: calibrated on 74 hooks, a heuristic only
- **−** Built for Claude; without Claude Code the Python tools are lost
- **−** Does not upload or publish; every output is copy-and-paste
- **−** Hook score separates bad hooks from real ones, not a creator's hits from misses
- **−** Needs a hand-written voice.md for good output

<sub>no GPU · Needs Claude, Claude Code, Python 3 · Models: Claude · [Repo](https://github.com/jakeschincariol/youtube-agent-skill) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/youtube-agent-skill/)</sub>

<a name="founder-skill"></a>
### #&#8288;169 [founder-skill](https://github.com/jakeschincariol/founder-skill) <sub>score [53](../README.md#-how-we-rank "Score 53/100. Adoption: popular (64) · Freshness: active (100) · Maintenance: weak (12) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 7.1k · MIT · Oct 2026</sub>

**Eleven Claude skills that test a business idea before launch.**

A set of eleven Claude skills (board, competitors, consumer panel, pricing, offer, CFO, marketing, brand, ops, launch, plan) that run in sequence and share files in a `founder/` folder. Four standard-library Python tools handle unit economics, persona dealing, Van Westendorp pricing and plan compilation. The consumer panel uses simulated buyer agents, and the README says to treat its buy rate as an upper bound.

- **+** Python tools use only the standard library and make no network calls
- **+** Plan verdict is computed from the numbers, not written by the model
- **+** Same seed gives the same persona cards from the panel tool
- **+** Works as a Claude Code plugin, copied folders, or a pasted SKILL.md
- **−** Simulated buyers lean agreeable, so panel buy rates overstate real demand
- **−** Sub-agents and Python tools need Claude Code; pasted SKILL.md loses both
- **−** Board lenses are summaries of three books, not the authors' own views
- **−** Output quality depends on user-supplied cost and customer inputs

<sub>no GPU · Needs Claude (Claude Code for sub-agents), Python 3.8+ · Models: Claude · [Repo](https://github.com/jakeschincariol/founder-skill) · [🌐 Site ↗](https://opusjake.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/founder-skill/)</sub>

<a name="skills"></a>
### #&#8288;170 [browser-act/skills](https://github.com/browser-act/skills) <sub>score [53](../README.md#-how-we-rank "Score 53/100. Adoption: popular (62) · Freshness: active (100) · Maintenance: weak (13) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 6.5k · MIT · Nov 2026</sub>

**Browser automation skill that gives coding agents stealth and local Chrome control.**

BrowserAct Skills adds a `browser-act` CLI and Skill that agents such as Claude Code, Cursor and Codex load to drive a real browser. It supports local Chrome profile reuse and stealth browsers with fingerprint and proxy handling, and exposes indexed page state (`state`, `click 3`, `input 2`). It also offers CAPTCHA solving, human handoff via `remote-assist`, and Skill Forge, which generates site-specific scraping Skills.

- **+** Indexed text page state lets agents click and type by number, without parsing the DOM
- **+** Three browser modes: local Chrome, stealth privacy, and stealth fixed identity
- **+** Sensitive actions like browser creation and proxy changes need fresh user approval, enforced in the Skill
- **+** Works with any agent that can run shell commands and load Skills; Windows, macOS, Linux
- **−** Stealth browsers, solve-captcha and remote-assist require a BrowserAct login
- **−** Managed proxies and more than 5 stealth browsers are paid
- **−** Anti-bot and CAPTCHA features depend on BrowserAct's hosted services, not only local code
- **−** Cloud scraping-Bot mode is a commercial product, separate from the MIT-licensed Skills

<sub>no GPU · Needs Chrome, BrowserAct account (for stealth features), AI agent that can run shell commands · [Repo](https://github.com/browser-act/skills) · [▶️ Demo ↗](https://www.youtube.com/watch?v=sTUD4drYYrk) · [📖 Docs ↗](https://docs.browseract.com) · [🌐 Site ↗](https://www.browseract.com/?co-from=github) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/skills/)</sub>

<a name="underthesea"></a>
### #&#8288;171 [underthesea](https://github.com/undertheseanlp/underthesea) <sub>score [53](../README.md#-how-we-rank "Score 53/100. Adoption: niche (26) · Freshness: active (96) · Maintenance: fair (54) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.8k · Apache-2.0 · Dec 2026</sub>

**Python toolkit for Vietnamese NLP plus a stdlib-only multi-provider LLM agent.**

Underthesea is a Python library with two parts: Vietnamese NLP pipelines (word segmentation, POS tagging, NER, sentiment, dependency parsing, translation, TTS) and, since v9.3.0, an agent module. The agent calls OpenAI, Azure OpenAI, Anthropic and Gemini using only urllib and json, supports tool calling and tracing, and can be served over A2A.

- **+** Agent module needs no openai, anthropic or google-genai packages; uses Python stdlib only
- **+** Covers many Vietnamese NLP tasks: tokenization, POS, NER, sentiment, diacritics restoration, translation
- **+** Local JSON tracing by default, with optional Langfuse tracer
- **+** Agents can be served over A2A as a raw ASGI app with a bundled chat UI
- **−** Agent providers are hosted APIs only; no local model backend is listed
- **−** Agent features are a recent addition beside an NLP library, so focus is split
- **−** Default tools include shell and Python exec; sandboxing is not described
- **−** NLP details live in a separate NLP.md rather than the main README

<sub>Needs OpenAI, Azure OpenAI, Anthropic or Gemini API key (for agent), Optional: uvicorn, starlette, httpx (agent-server extra), Optional: langfuse · Models: OpenAI, Azure OpenAI, Anthropic Claude, Google Gemini · port 8000 · [Repo](https://github.com/undertheseanlp/underthesea) · [▶️ Demo ↗](http://undertheseanlp.com/) · [📖 Docs ↗](https://undertheseanlp.github.io/underthesea/) · [🌐 Site ↗](http://undertheseanlp.com/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/underthesea/)</sub>

<a name="clawbio"></a>
### #&#8288;172 [clawbio](https://github.com/clawbio/clawbio) <sub>score [53](../README.md#-how-we-rank "Score 53/100. Adoption: niche (8) · Freshness: active (100) · Maintenance: fair (52) · Agent-ready: minimal (45) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.2k · custom license · Dec 2026</sub>

**Bioinformatics skill library for AI agents, with demo data and replay bundles.**

ClawBio packages genomics analyses (pharmacogenomics, GWAS lookup, polygenic risk scores, fine-mapping, ancestry PCA, single-cell, nf-core wrappers) as skills. Each skill is a SKILL.md spec plus Python code and demo data. Skills run through a `clawbio` CLI or Python API, or as Agent Skills folders in editors such as Cursor, VS Code, Codex and Zed. Many write a `reproducibility/` bundle with replay commands, environment.yml and SHA-256 checksums.

- **+** Skills ship demo data; many export commands.sh, environment.yml and SHA-256 checksums
- **+** Installs with pip or conda; skills also work as plain Agent Skills folders
- **+** Benchmark suite with ground truth and mock APIs; leaderboard reports 161/182 tests passing
- **+** Networked skills are listed in docs/data-handling.md, and a test enforces the list
- **−** Some skills send variants or sequences to public APIs or hosted models
- **−** MCP server was deprecated in 0.7.0 and is removed in 0.8.0
- **−** Reproducibility bundles vary by skill; some replays need the original external inputs
- **−** Genomic Intelligence skills depend on a hosted API and a shared hackathon key

<sub>Needs Python 3.12+, Galaxy, Ensembl VEP REST, Genomic Intelligence API · Models: Claude, ChatGPT, Ollama · [Repo](https://github.com/clawbio/clawbio) · [📖 Docs ↗](https://docs.clawbio.ai) · [🌐 Site ↗](https://clawbio.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/clawbio/)</sub>

<a name="typesafe-computer-use"></a>
### #&#8288;173 [typesafe-computer-use](https://github.com/awlevin/typesafe-computer-use) <sub>score [52](../README.md#-how-we-rank "Score 52/100. Adoption: niche (12) · Freshness: active (100) · Maintenance: patchy (36) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.3k · MIT · Sep 2026</sub>

**Computer-use agent that drives a Mac with a cheap decision classifier.**

Drives a Mac toward a plain-English goal by reading the screen with Vision OCR and the accessibility tree, then asking the TypeSafe classifier which action comes next. A writer model (Anthropic by default, or any OpenAI-compatible endpoint) is called only for free text and final answers. Runs are dry by default; `--act` takes over the real mouse and keyboard.

- **+** README reports about $0.003 per 12-step task and roughly 1.5 s per step end to end
- **+** Code computes dates, focus and URL state, so the classifier only picks from a list
- **+** Every run writes a run folder that can be replayed offline
- **+** Stops on low confidence or stalls; Ctrl-C or mouse to top-left corner aborts
- **−** Every decision needs a TypeSafe API key, a hosted paid service, so it is not fully local
- **−** Beta: settings and behavior may change between 0.x releases
- **−** Requires macOS 14+; Windows support is experimental
- **−** Reasoning a frontier model does unaided, such as date comparison, must be rebuilt as code

<sub>no GPU · Compose · Needs TypeSafe API, uv, Python 3.12+, Anthropic API (optional) · Models: TypeSafe decision model, Anthropic, OpenAI-compatible endpoints (LM Studio, Ollama) · [Repo](https://github.com/awlevin/typesafe-computer-use) · [📖 Docs ↗](https://docs.typesafe.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/typesafe-computer-use/)</sub>

<a name="promptflow"></a>
### #&#8288;174 [promptflow](https://github.com/microsoft/promptflow) <sub>score [51](../README.md#-how-we-rank "Score 51/100. Adoption: popular (76) · Freshness: recent (70) · Maintenance: weak (22) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 11k · MIT · Oct 2026</sub>

**Python toolkit for building, tracing and evaluating LLM flows from a CLI.**

Prompt flow defines LLM apps as executable flows in a flow.dag.yaml that link LLM calls, prompts and Python code. It provides a pf CLI for testing flows, managing OpenAI and Azure OpenAI connections, tracing LLM calls and batch-evaluating against datasets, plus a VS Code flow designer. Microsoft has announced retirement on April 20, 2027 and no longer recommends it for new development.

- **+** Flows are YAML DAGs linking LLM, prompt and Python nodes, runnable with `pf flow test`
- **+** Batch runs and evaluation over datasets can be wired into CI/CD
- **+** Built-in tracing of LLM interactions for debugging flows
- **+** VS Code extension offers a visual flow designer
- **−** Retirement announced for April 20, 2027; not recommended for new development
- **−** Runtime container images no longer receive security or package updates
- **−** Last release was 2025-01-09; migration to Microsoft Agent Framework is advised
- **−** Telemetry is on by default; opt out with `pf config set telemetry.enabled=false`

<sub>no GPU · Needs Python 3.9-3.11 recommended, OpenAI or Azure OpenAI API key · Models: OpenAI, Azure OpenAI · [Repo](https://github.com/microsoft/promptflow) · [📖 Docs ↗](https://microsoft.github.io/promptflow/index.html) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/promptflow/)</sub>

<a name="semif-openjev"></a>
### #&#8288;175 [semif-openjev](https://github.com/theoleecj/semif-openjev) <sub>score [51](../README.md#-how-we-rank "Score 51/100. Adoption: popular (56) · Freshness: active (99) · Maintenance: weak (6) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 5.1k · MIT · Sep 2026</sub>

**Reads typed option probabilities from a local LLM instead of generating text.**

SemIf scores runtime-defined decisions (routing, retry, evidence checks) by reading the logits of declared options in one forward pass, with no sampled answer or JSON parsing. It runs on CUDA, Apple Silicon (MLX or PyTorch/MPS) and CPU through llama.cpp GGUF, and can reuse a shared state across many criteria. It reproduces the interface pattern of TypeSafe's closed Jev service, not its model.

- **+** Direct logits took 1.023 s versus 5.332 s for a JSON array on 21 criteria
- **+** Shared-state mode reached 20.03 decisions/s on a 37x21 workload versus 2.33 fresh
- **+** Backends for CUDA, MLX, PyTorch/MPS and CPU-only llama.cpp GGUF
- **+** Fixtures, row-level outputs, prompt hashes and model revisions are committed, plus per-workload calibration
- **−** Prefix-reuse paths are experimental; BF16 changed 5-6 of 777 argmaxes
- **−** 4B baseline reaches 0.845 agreement on the TypeSafe subset versus 0.883 for Jev
- **−** Probabilities are conditional on the supplied options and need calibration per workload
- **−** Research baseline with no release and no server or API

<sub>GPU optional · Needs PyTorch, Hugging Face model weights, llama.cpp (CPU backend), MLX (Apple Silicon backend) · Models: Qwen3.5-4B, MiniCPM5-2B, Qwen3-0.6B, Qwen3.8-27B EXL3, GGUF (llama.cpp) · [Repo](https://github.com/theoleecj/semif-openjev) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/semif-openjev/)</sub>

<a name="kungfu"></a>
### #&#8288;176 [kungfu](https://github.com/kungfu-systems/kungfu) <sub>score [51](../README.md#-how-we-rank "Score 51/100. Adoption: popular (52) · Freshness: active (96) · Maintenance: weak (0) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.5k · Apache-2.0 · Sep 2026</sub>

**Durable Work layer that keeps tasks intact across coding agents and failures.**

Kungfu is a C++ CLI, TUI and GUI that stores a task (Work) outside any agent session, with its objective, progress, evidence and next action. It wraps agents such as Codex, Claude, OpenCode and Amp via `kungfu run <agent>`, records each Attempt including failures, and blocks a second live writer on the same Work. Completion is decided by independent review and settlement, not by the agent that did the work. Alpha.

- **+** Work state persists across agent switches, crashes and disconnects without copying chat context
- **+** Blocks a second live agent from writing to the same Work
- **+** Built-in deterministic Mock Agent needs no provider credentials to try recovery scenarios
- **+** Agent cannot mark its own work complete; independent review and settlement decide
- **−** Alpha prerelease; README says it is not stable or generally available
- **−** Regular onboarding still needs a supported real agent for independent review
- **−** Creates a project-local .kungfu/ directory with Git-staging rules you must follow
- **−** Heavy custom vocabulary (Project, Work, Attempt, KFD, Shifu) raises the learning curve

<sub>no GPU · Needs Codex, Claude, OpenCode or Amp (for real agent runs and review) · Models: Codex, Claude, OpenCode, Amp · [Repo](https://github.com/kungfu-systems/kungfu) · [📖 Docs ↗](https://libkungfu.dev) · [🌐 Site ↗](https://kungfu.tech) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/kungfu/)</sub>

<a name="open-intelligent-ui"></a>
### #&#8288;177 [open-intelligent-ui](https://github.com/thesysdev/open-intelligent-ui) <sub>score [51](../README.md#-how-we-rank "Score 51/100. Adoption: niche (11) · Freshness: active (100) · Maintenance: patchy (48) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.3k · MIT · Nov 2026</sub>

**Next.js demo that renders LLM-generated interactive UI from OpenUI Lang.**

Open-source recreation of ChatGPT's Intelligent UI. The model streams OpenUI Lang 1.0, and the app renders it with a component library (layout, inputs, charts, MapLibre maps, SVG, sandboxed HTML) plus 59 @functions, so answers work as small tools. It runs on OpenUI Cloud, any OpenAI-compatible API, or a local Ollama model, and includes Clash Royale and chess coach demos.

- **+** Model output renders as stateful UI; inputs bind to $variables and recompute without another model call
- **+** Works with OpenUI Cloud, any OpenAI-compatible endpoint, or local Ollama
- **+** /gallery renders hand-written programs without an API key; includes a model benchmark script
- **+** MIT license; component library extendable via library.extend
- **−** Default path needs an OpenUI Cloud key; local and direct APIs get no output correction
- **−** Ollama needs a larger context window; default 4,096 silently truncates the ~8,000-token prompt
- **−** Threads are kept only in browser localStorage; no server-side history or accounts
- **−** Chat is light theme only; street routes use the public OSRM demo server

<sub>GPU optional · Needs Node 24, OpenUI Cloud (Gateway) API key, or an OpenAI-compatible API, Ollama (optional), OSRM public demo server, Wikipedia and Wikimedia Commons · Models: OpenUI Cloud Gateway, OpenAI-compatible Chat Completions, OpenRouter, Ollama, LM Studio · port 3000 · [Repo](https://github.com/thesysdev/open-intelligent-ui) · [▶️ Demo ↗](https://www.openui.com/demo/intelligent-ui) · [🌐 Site ↗](https://openui.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/open-intelligent-ui/)</sub>

<a name="antomnievo"></a>
### #&#8288;178 [antomnievo](https://github.com/ant-research/antomnievo) <sub>score [51](../README.md#-how-we-rank "Score 51/100. Adoption: niche (8) · Freshness: active (100) · Maintenance: fair (61) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.2k · Apache-2.0 · Dec 2026</sub>

**Evolution loop where a coding agent rewrites skills, prompts and pipelines.**

AntOmniEvo optimizes a system's tunable artifacts, such as agent skills, prompts, workflow configs and single-file algorithms, kept as a directory of files. A coding-agent Proposer reads failure trajectories and edits those files, while the framework handles scheduling, budgets, selection and persistence. You supply a System, an Evaluator, data, a TunableArtifactSchema and initial artifacts.

- **+** Output is a plain file directory you can diff, review and deploy
- **+** Change lineage links each edit to the failure evidence behind it
- **+** Candidates persist to a CandidateStore, so runs can be interrupted and resumed
- **+** Target system need not contain an LLM
- **−** Needs a repeatable, reasonably cheap evaluator and train/val data you write yourself
- **−** Proposer must be a coding agent, adding agent cost to every run
- **−** Bundled skill targets the eddy runtime and is written in Chinese
- **−** No tagged release published

<sub>Needs coding-agent Proposer · [Repo](https://github.com/ant-research/antomnievo) · [📖 Docs ↗](https://github.com/ant-research/antomnievo/blob/main/docs/quickstart.md) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/antomnievo/)</sub>

<a name="upsonic"></a>
### #&#8288;179 [upsonic](https://github.com/upsonic/upsonic) <sub>score [50](../README.md#-how-we-rank "Score 50/100. Adoption: popular (67) · Freshness: recent (71) · Maintenance: weak (13) · Agent-ready: minimal (40) (each out of 100, weighted). Click for how we rank.") · ⭐ 8.0k · MIT · Jun 2026</sub>

**Python framework for building autonomous and tool-calling AI agents.**

Upsonic is a Python library with two agent types: an AutonomousAgent that works inside a restricted workspace directory (file and shell operations confined, path traversal and dangerous commands blocked), and a traditional Agent with custom tools via a @tool decorator and MCP support. It also ships a layered OCR pipeline supporting EasyOCR, RapidOCR, Tesseract, PaddleOCR and DeepSeek OCR.

- **+** Autonomous agent confines file and shell operations to a configured workspace
- **+** Plain Python tools via @tool decorator, plus MCP tool integration
- **+** Built-in OCR with six engines, including local ones like Tesseract and EasyOCR
- **+** Community-contributed prebuilt agents bundle a skill, system prompt and first message
- **−** README examples only show Anthropic model strings; other provider support is not listed
- **−** Isolated cloud execution needs an external sandbox provider (E2B)
- **−** No hardware requirements or deployment guidance in the README
- **−** Workspace restriction is described briefly; no detail on how dangerous commands are detected

<sub>Needs E2B (optional sandbox), LLM provider API (e.g. Anthropic) · Models: anthropic/claude-sonnet-4-5, DeepSeek OCR via Ollama · [Repo](https://github.com/upsonic/upsonic) · [📖 Docs ↗](https://docs.upsonic.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/upsonic/)</sub>

<a name="evoagentx"></a>
### #&#8288;180 [evoagentx](https://github.com/anative-lab/evoagentx) <sub>score [49](../README.md#-how-we-rank "Score 49/100. Adoption: known (44) · Freshness: active (100) · Maintenance: weak (20) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.5k · custom license · Oct 2026</sub>

**Python framework that generates, evaluates and optimizes multi-agent LLM workflows.**

EvoAgentX is a Python library that builds multi-agent workflows from a natural-language goal using WorkFlowGenerator, then runs them with AgentManager and WorkFlow. It includes evaluators and self-evolution algorithms that tune workflows against a dataset. It also ships toolkits (Python/Docker interpreters, search, databases, browser), short- and long-term memory, human-in-the-loop checkpoints and MCP tool support.

- **+** Generates a multi-agent workflow graph from one prompt; graphs can be saved and reloaded
- **+** Built-in evaluators and evolution algorithms optimize workflows against your dataset
- **+** Toolkits for Python/Docker interpreters, search, MongoDB, PostgreSQL, FAISS and browser automation
- **+** Human-in-the-loop approval gating via HITLManager; MCP tools supported
- **−** Library only; no web UI or server mentioned in the README
- **−** Local models only through LiteLLM; no native local runtime
- **−** Detected license is NOASSERTION while the README badge says MIT
- **−** Several toolkits need third-party API keys (Google, SerpAPI, Serper, OpenAI image)

<sub>no GPU · Needs Python 3.11, LLM API key (e.g. OPENAI_API_KEY) · Models: OpenAI, Qwen (Aliyun), LiteLLM, SiliconFlow, OpenRouter · [Repo](https://github.com/anative-lab/evoagentx) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/evoagentx/)</sub>

<a name="mini-agi"></a>
### #&#8288;181 [muellerberndt/mini-agi](https://github.com/muellerberndt/mini-agi) <sub>score [49](../README.md#-how-we-rank "Score 49/100. Adoption: known (39) · Freshness: active (100) · Maintenance: weak (23) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.9k · MIT · Nov 2026</sub>

**Minimal autonomous agent that runs shell and Python to reach a goal.**

MiniAGI is a Python command-line agent for GPT-3.5-Turbo and GPT-4. Given an objective, it loops through chain-of-thought steps, runs shell commands or Python code, searches the web and reads files, keeping short-term memory with summarization. An optional critic step adds self-review at the cost of extra API requests.

- **+** Small codebase: one script, installed with pip and a .env file
- **+** Optional critic step trades extra API calls for accuracy
- **+** Selectable web search: DuckDuckGo, Parallel (no key), Outcrawl, or none
- **+** PROMPT_USER confirmation lets you approve or redirect each action
- **−** Executes arbitrary shell and Python on the host; no sandbox described
- **−** Documented models are only GPT-3.5-Turbo and GPT-4; no local models mentioned
- **−** Sends data to third-party API providers such as OpenAI
- **−** No release published; some examples show the agent simulating tasks it could not do

<sub>no GPU · Docker · Needs Python 3.10+, OpenAI API · Models: GPT-3.5-Turbo, GPT-4 · [Repo](https://github.com/muellerberndt/mini-agi) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/mini-agi/)</sub>

<a name="symbolicai"></a>
### #&#8288;182 [symbolicai](https://github.com/extensityai/symbolicai) <sub>score [49](../README.md#-how-we-rank "Score 49/100. Adoption: niche (24) · Freshness: active (100) · Maintenance: patchy (39) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.8k · BSD-3-Clause · Oct 2026</sub>

**Python framework mixing LLM calls with operators and contract-validated outputs.**

SymbolicAI is a Python library that wraps values in `Symbol` objects whose operators (`==`, `+`, `&`, `.map()`, `.choice()`) run either as plain Python or through an LLM. It adds a `@contract` decorator that validates LLM input and output against Pydantic-compatible data models, with automatic retries and remedies. Engines for LLMs, embeddings, search, drawing, OCR and speech are set in `symai.config.json`.

- **+** Symbols switch between syntactic and semantic modes with .sem and .syn, so LLM calls are opt-in
- **+** @contract validates LLM output with retry, backoff and error accumulation on Pydantic-style models
- **+** Provider-prefixed model names (openai:, anthropic:, gemini:) over plain httpx, no provider SDKs needed
- **+** Engine tests run against a mock transport, so no API keys are needed to run them
- **−** A neurosymbolic engine must be configured before use; README examples show hosted providers
- **−** Some optional extras are described as experimental and may not work as expected
- **−** Overloaded Python operators with semantic meaning can surprise readers of the code
- **−** Config is a JSON file resolved across three locations with priority rules

<sub>Needs LLM provider API key (OpenAI, Anthropic or Gemini), Qdrant (optional indexing engine), WolframAlpha (optional symbolic engine) · Models: openai, anthropic, gemini · [Repo](https://github.com/extensityai/symbolicai) · [📖 Docs ↗](https://extensityai.gitbook.io/symbolicai) · [🌐 Site ↗](https://extensity.ai/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/symbolicai/)</sub>

<a name="arcade-mcp"></a>
### #&#8288;183 [arcade-mcp](https://github.com/arcadeai/arcade-mcp) <sub>score [49](../README.md#-how-we-rank "Score 49/100. Adoption: niche (5) · Freshness: active (100) · Maintenance: patchy (40) · Agent-ready: partly (55) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.1k · MIT · Dec 2026</sub>

**Python framework for building MCP servers and tools with OAuth handling.**

arcade-mcp is a Python framework with a decorator API for writing MCP servers, covering tools, resources, prompts, sampling, elicitation, progress and logging. Tools can declare OAuth scopes or secrets via requires_auth, and Arcade injects tokens at call time so the client and LLM never see them. It runs over stdio or HTTP locally, and `arcade deploy` hosts servers on Arcade Cloud.

- **+** Decorator API covers the full MCP spec, including sampling and elicitation
- **+** 23 built-in OAuth provider helpers plus a generic OAuth2 class
- **+** Runs standalone over stdio or HTTP with any MCP client
- **+** Includes `arcade evals` for testing tool-call accuracy against real LLMs
- **−** Managed OAuth and secret injection work through Arcade Cloud or Engine, a hosted service
- **−** Standalone use requires supplying your own access tokens for requires_auth tools
- **−** Elicitation is limited to tools/call on HTTP; resources and prompts deferred
- **−** Elicitation state survives restarts only with a shared ARCADE_WORKER_SECRET of 32+ bytes

<sub>no GPU · Needs Python 3.10+, uv, Arcade Cloud (optional, for managed OAuth and deploy) · Models: Any LLM via MCP clients · port 8000 · [Repo](https://github.com/arcadeai/arcade-mcp) · [📖 Docs ↗](https://docs.arcade.dev) · [🌐 Site ↗](https://arcade.dev) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/arcade-mcp/)</sub>

<a name="core"></a>
### #&#8288;184 [cheshire-cat-ai/core](https://github.com/cheshire-cat-ai/core) <sub>score [48](../README.md#-how-we-rank "Score 48/100. Adoption: known (41) · Freshness: active (85) · Maintenance: patchy (33) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.1k · GPL-3.0 · Jul 2026</sub>

**Python agent framework with a web UI and REST API, built for learning.**

Cheshire Cat AI (Stregatto) is a Python framework for building and studying AI agents, installed with uv and started with the `ccat` command. It serves a web UI on port 1865 and a REST API playground at /docs. The README says it is meant to be easy to understand and extend, mainly for education and research. Version 2 is marked unstable alpha.

- **+** Three-command install with uv, no Docker needed to start
- **+** Ships a web UI and REST API playground out of the box
- **+** Documentation site and contributor guide are published
- **+** Small, readable codebase is the stated design goal
- **−** Version 2 is unstable alpha with breaking changes expected
- **−** README advises against production use
- **−** GPL-3.0 license restricts embedding in closed-source products
- **−** README lists no supported models, providers or hardware needs

<sub>Needs uv · port 1865 · [Repo](https://github.com/cheshire-cat-ai/core) · [📖 Docs ↗](https://cheshire-cat-ai.github.io/docs/) · [🌐 Site ↗](https://cheshirecat.ai/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/core/)</sub>

<a name="microsoft-agents"></a>
### #&#8288;185 [microsoft/agents](https://github.com/microsoft/agents) <sub>score [47](../README.md#-how-we-rank "Score 47/100. Adoption: niche (5) · Freshness: active (100) · Maintenance: fair (51) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.1k · MIT · Dec 2026</sub>

**Entry repo for the Microsoft 365 Agents SDK in C#, JavaScript and Python.**

Landing repository for the Microsoft 365 Agents SDK, which provides an agent container with state, storage and activity/event handling that can be deployed to channels such as Microsoft 365 Copilot and Teams. The SDK does not tie you to a model or AI service. Library source lives in separate per-language repos; this repo holds samples, a config schema preview and coding-assistant plugins.

- **+** Same SDK available for C#/.NET, JavaScript and Python
- **+** Not tied to a specific model or AI service
- **+** Deploys to Teams, Microsoft 365 Copilot, web and custom apps via channel handling
- **+** Ships Claude Code and Copilot CLI plugins covering SDK APIs and Azure setup
- **−** This repo holds no library source; code is in three separate repos
- **−** No tagged release in this repo
- **−** Python plugin covers only observability, not building agents
- **−** Centered on Microsoft channels; some channels need a separate subscription

<sub>no GPU · Needs Azure (optional, for provisioning and identity), Microsoft Teams or Microsoft 365 Copilot (channel-dependent) · Models: Any model or AI service (SDK is AI-agnostic) · [Repo](https://github.com/microsoft/agents) · [📖 Docs ↗](https://aka.ms/M365-Agents-SDK-Docs) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/microsoft-agents/)</sub>

<a name="pocketflow"></a>
### #&#8288;186 [pocketflow](https://github.com/the-pocket/pocketflow) <sub>score [46](../README.md#-how-we-rank "Score 46/100. Adoption: popular (77) · Freshness: recent (77) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 11k · MIT · Jul 2026</sub>

**Python LLM framework built on a 100-line graph abstraction.**

Pocket Flow is a Python library whose core is a single 100-line file implementing a graph of nodes and flows. Agents, workflows, RAG, batch and map-reduce patterns are built on top of it. It ships no vendor or app-specific wrappers, so LLM calls and tools are written by the user, and a large cookbook shows the patterns.

- **+** Core is one 100-line file with zero dependencies; can be copied into a project
- **+** No vendor-specific wrappers, so no lock-in to a provider or vector store
- **+** Cookbook with about 40 runnable examples: agents, RAG, MCP, A2A, voice, parallel batch
- **+** Ports exist for TypeScript, Java, C++, Go, Rust and PHP
- **−** No built-in LLM, vector DB or tool integrations; you write each utility function
- **−** Size and line-count comparison table is the project's own, not independently verified
- **−** No tagged releases listed; installed from PyPI or by copying source
- **−** Minimal abstraction means no built-in tracing, UI or deployment tooling

<sub>no GPU · Models: any (user-written LLM calls) · [Repo](https://github.com/the-pocket/pocketflow) · [📖 Docs ↗](https://the-pocket.github.io/PocketFlow/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/pocketflow/)</sub>

<a name="browsergym"></a>
### #&#8288;187 [browsergym](https://github.com/servicenow/browsergym) <sub>score [46](../README.md#-how-we-rank "Score 46/100. Adoption: niche (16) · Freshness: active (87) · Maintenance: patchy (50) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.5k · custom license · Dec 2026</sub>

**Gymnasium environments for web agents, with ten browser benchmarks.**

BrowserGym wraps a Playwright-driven Chromium browser as a Gymnasium environment, so a web agent runs through the usual reset/step loop. It registers an open-ended task plus benchmarks such as MiniWoB, WebArena, VisualWebArena, WorkArena and AssistantBench. New benchmarks are added by subclassing AbstractBrowserTask. It is aimed at web agent research, not consumer use.

- **+** Ten benchmarks behind one gym.make interface, installable as separate pip packages
- **+** New benchmarks need only a subclass of AbstractBrowserTask
- **+** Includes a demo agent with an interactive chat mode and optional screenshots for VLMs
- **+** Agent traces from the accompanying paper are published on Hugging Face
- **−** Each benchmark needs its own extra setup, such as self-hosted sites or cloud accounts
- **−** Knows benchmark requires a Google account and Google Cloud service account
- **−** Environment only: agent logic is left to you, or to the separate AgentLab project
- **−** README says it is not a consumer product and to use with caution

<sub>Needs Playwright Chromium, OpenAI API key (demo agent only) · Models: OpenAI (demo agent, default gpt-4o-mini) · [Repo](https://github.com/servicenow/browsergym) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/browsergym/)</sub>

<a name="atlas-gic"></a>
### #&#8288;188 [atlas-gic](https://github.com/chrisworsey55/atlas-gic) <sub>score [45](../README.md#-how-we-rank "Score 45/100. Adoption: known (35) · Freshness: active (99) · Maintenance: weak (17) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.5k · custom license · Sep 2026</sub>

**Multi-agent LLM trading framework that rewrites its worst agent's prompt.**

ATLAS runs 25+ Claude-based agents in four layers (macro, sector, superinvestor, decision) that debate markets daily. The agent with the worst rolling Sharpe gets a prompt change, kept via git commit if Sharpe improves and reverted otherwise. The repo holds the architecture, loop design, backtest results and placeholder prompts. Trained prompts, weights and scorecards are not included.

- **+** Concrete self-improvement loop: worst agent by rolling Sharpe, 5-day trial, git commit or revert
- **+** Darwinian weights (0.3 to 2.5) scale each agent's influence on the CIO decision
- **+** Stated low cost: about $50-80 for the 18-month backtest, on a $20/month VM
- **+** Reports regime-specific cohorts and agent spawning with numbers, including losing cohorts
- **−** Trained prompts, weights and scorecards are proprietary and excluded; only placeholder prompts ship
- **−** Results are self-reported; several PRISM cohorts lost 13-30%
- **−** Depends on the Anthropic API plus market data feeds (FMP, Finnhub, Polygon, FRED)
- **−** License is unspecified (NOASSERTION), so reuse terms are unclear

<sub>no GPU · Needs Anthropic API, FMP, Finnhub, Polygon, FRED, MiroFish · Models: Claude Sonnet · [Repo](https://github.com/chrisworsey55/atlas-gic) · [🌐 Site ↗](https://generalintelligencecapital.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/atlas-gic/)</sub>

<a name="guidance"></a>
### #&#8288;189 [guidance](https://github.com/guidance-ai/guidance) <sub>score [44](../README.md#-how-we-rank "Score 44/100. Adoption: widely used (86) · Freshness: recent (59) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 22k · MIT · May 2026</sub>

**Python library for constrained generation and control flow with LLMs.**

Guidance is a Python library that constrains language model output with regex, select lists, JSON schemas (including Pydantic models) and context-free grammars. It interleaves Python control flow with generation and works with backends such as Transformers, llama.cpp and OpenAI. When a grammar fixes upcoming tokens, it inserts them without a model forward pass.

- **+** Regex, select, JSON schema and CFG constraints guarantee output syntax
- **+** Token fast-forwarding skips forward passes when the grammar fixes the next tokens
- **+** Mock model and grammar.match() allow offline grammar debugging without API calls
- **+** @guidance functions compose into larger grammars; model objects are immutable
- **−** Full CFG support depends on the backend; README does not list which qualify
- **−** Not a full agent framework: no orchestration, memory or deployment tooling
- **−** README gives no hardware requirements or benchmarks
- **−** Jupyter widget gives the richer view; command line output is plain text

<sub>GPU optional · Needs Python, pip, Transformers, llama.cpp or OpenAI backend · Models: Transformers, llama.cpp, OpenAI · [Repo](https://github.com/guidance-ai/guidance) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/guidance/)</sub>

<a name="demogpt"></a>
### #&#8288;190 [demogpt](https://github.com/melih-unsal/demogpt) <sub>score [44](../README.md#-how-we-rank "Score 44/100. Adoption: niche (27) · Freshness: recent (70) · Maintenance: patchy (49) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.9k · MIT · Dec 2026</sub>

**Python library of agents, tools and RAG, plus a Streamlit app generator.**

DemoGPT has two parts: an app generator that turns an instruction into a plan, tasks and LangChain code wrapped in a Streamlit app, and AgentHub, a Python library with ToolCallingAgent and ReactAgent. AgentHub ships built-in tools (Tavily, Wikipedia, Bash, Python, Arxiv, YOLO and others) and a BaseRAG class over Chroma, Pinecone or FAISS. Installs with pip install demogpt.

- **+** Built-in tools: Tavily, Wikipedia, Bash, Python, Arxiv, PubMed, YouTube, YOLO
- **+** BaseRAG supports Chroma, Pinecone and FAISS; ingests PDF, TXT, CSV, JSON
- **+** Custom tools only need a BaseTool subclass with a run method
- **+** MIT license, installable with pip
- **−** Last release was 2023-09-28, though commits continue
- **−** README examples use OpenAI models only; other providers are not shown
- **−** Generator relies on GPT-3.5-turbo to produce LangChain code
- **−** No Docker or compose files provided

<sub>Needs OpenAI API, Tavily API, Streamlit, LangChain, Chroma, Pinecone, FAISS · Models: OpenAI gpt-4o-mini, GPT-3.5-turbo, sentence-transformers/all-mpnet-base-v2 · [Repo](https://github.com/melih-unsal/demogpt) · [▶️ Demo ↗](https://demogpt.streamlit.app) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/demogpt/)</sub>

<a name="medrax"></a>
### #&#8288;191 [medrax](https://github.com/bowang-lab/medrax) <sub>score [44](../README.md#-how-we-rank "Score 44/100. Adoption: niche (10) · Freshness: active (100) · Maintenance: patchy (37) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.3k · Apache-2.0 · Nov 2026</sub>

**LangGraph agent that routes chest X-ray questions to medical imaging models.**

MedRAX is a research agent built on LangChain and LangGraph that uses GPT-4o with vision to call chest X-ray tools: CheXagent and LLaVA-Med for VQA, PSPNet segmentation, Maira-2 grounding, report generation, TorchXRayVision classification and RoentGen synthesis. It ships a Gradio interface and ChestAgentBench, a 2,500-query benchmark built from 675 cases. Tools can be enabled selectively, and OpenAI-compatible endpoints such as Ollama can replace the backbone LLM.

- **+** Bundles CheXagent, LLaVA-Med, Maira-2, PSPNet and TorchXRayVision behind one agent
- **+** Tools can be enabled or disabled individually in main.py
- **+** Includes ChestAgentBench: 2,500 queries across 7 categories, on Hugging Face
- **+** Backbone LLM swappable via OPENAI_BASE_URL (Ollama, LM Studio, DashScope)
- **−** Default backbone is GPT-4o, so it needs an OpenAI API key unless reconfigured
- **−** RoentGen weights require contacting the authors; MedSAM support is not yet added
- **−** Limited to chest X-rays; no stated clinical validation or deployment guidance
- **−** No Docker setup or tagged releases; model_dir must be edited in main.py

<sub>GPU optional · Needs OpenAI API key or OpenAI-compatible endpoint, Hugging Face model weights, LangChain, LangGraph, Gradio · Models: GPT-4o, Qwen3-VL via DashScope, Ollama and LM Studio via OpenAI-compatible API, CheXagent, LLaVA-Med · [Repo](https://github.com/bowang-lab/medrax) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/medrax/)</sub>

<a name="webcmd"></a>
### #&#8288;192 [webcmd](https://github.com/agentrhq/webcmd) <sub>score [43](../README.md#-how-we-rank "Score 43/100. Adoption: known (38) · Freshness: active (100) · Maintenance: weak (7) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.8k · Apache-2.0 · Oct 2026</sub>

**Browser CLI for agents that remembers how sites work.**

Webcmd is a Node.js CLI that lets coding agents drive a real browser (inspect, click, type, extract, capture network calls) through one installed skill, `webcmd-browser`. It records a sitemap of observed pages, actions and pitfalls as local memory, so later runs skip re-exploring the same sites. It supports named logged-in profiles and separate sessions. The README claims up to 90% lower token spend and reports 67% accuracy on BU Bench V1.

- **+** Named profiles hold logins, and separate sessions allow parallel agents
- **+** Sitemap memory is kept locally, and a memory failure does not block the task
- **+** `browser run` executes sandboxed Playwright-style programs against an explicit session
- **+** Benchmark report includes methodology and reproduction steps for BU Bench V1
- **−** First access may use a Webcmd Cloud seed, so it is not fully local
- **−** Webcmd Cloud is described as in active development and not yet stable
- **−** Benchmark is self-reported and uses a different judge than the original BU Bench
- **−** Needs an external agent harness and controller model; none is bundled

<sub>no GPU · Needs Node.js 20.6+, Agent harness (Claude, Codex or other) · [Repo](https://github.com/agentrhq/webcmd) · [▶️ Demo ↗](https://github.com/user-attachments/assets/bdb65307-9e2a-4d58-9175-45d59528ae37) · [📖 Docs ↗](https://webcmd.dev/docs) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/webcmd/)</sub>

<a name="sentry"></a>
### #&#8288;193 [sentry](https://github.com/nuglifeleoji/sentry) <sub>score [43](../README.md#-how-we-rank "Score 43/100. Adoption: niche (7) · Freshness: active (100) · Maintenance: patchy (37) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.2k · MIT · Nov 2026</sub>

**Runtime layer that detects and repairs LLM agent failures and learns lessons.**

Sentry runs beside an agent loop in Python. You submit each action-observation step, and it detects invalid actions, loops, drift and unsupported assumptions. It then issues a hard repair (retry in the required format) or a soft repair (guidance from playbook lessons), and saves verified soft recoveries as lessons for later tasks. The paper reports an 81.7% recovery rate across 939 detected failures.

- **+** Separates hard repair of invalid actions from playbook-guided soft repair of reasoning failures
- **+** Verifies recovery over following steps before saving a lesson to the playbook
- **+** Paper reports 1.54x base-agent token usage, versus 2.44x for AgentForesight
- **+** Model-agnostic via YAML provider templates, including OpenAI and local endpoints
- **−** Benchmark runner covers only AppWorld dev tasks; other paper benchmarks have no runners
- **−** You write the integration: action generation, execution and completion stay in your code
- **−** No tagged release; install is from a git clone with pip install -e
- **−** Quick start needs a live model API call, so even the demo costs tokens

<sub>no GPU · Needs Python 3.10+, LLM provider API or compatible endpoint · Models: OpenAI, local endpoint · [Repo](https://github.com/nuglifeleoji/sentry) · [🌐 Site ↗](https://arxiv.org/abs/2610.02994) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/sentry/)</sub>

<a name="julep"></a>
### #&#8288;194 [julep](https://github.com/julep-ai/julep) <sub>score [42](../README.md#-how-we-rank "Score 42/100. Adoption: popular (62) · Freshness: recent (79) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 6.6k · Apache-2.0 · Jul 2026</sub>

**Python library for durable agent flows that compile to a frozen IR.**

Julep 3 lets you write agents in Python with a define-by-construction `@flow` decorator. Tools, pure functions, reasoners, branches, fan-out, retries and timeouts compile to a frozen wire-format IR. Flows run locally with fake reasoners via `dry_run`, or durably on Temporal or DBOS/Postgres. A `julep` CLI handles lint, run, trace, plan and deploy.

- **+** Flows can crash and resume, with retries and timeouts declared per step
- **+** Tools are allow-listed: the model cannot call a tool not registered at deploy
- **+** dry_run executes locally with fake reasoners, so no API key is needed to test
- **+** Temporal and DBOS backends are optional; the base install needs only PyYAML
- **−** Ships as a release candidate; `--pre` is required until 3.0.0 is final
- **−** No migration path from Julep v1; the two are different products
- **−** Production deploy needs Temporal, Helm, kubectl and S3, which adds operational load
- **−** No Docker or compose setup in the repo

<sub>no GPU · Needs Temporal (optional), DBOS/Postgres (optional), Kubernetes, Helm, S3 (production deploy), Langfuse (optional) · Models: Anthropic (example), multi-provider via any-llm · [Repo](https://github.com/julep-ai/julep) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/julep/)</sub>

<a name="genai-processors"></a>
### #&#8288;195 [genai-processors](https://github.com/google-gemini/genai-processors) <sub>score [42](../README.md#-how-we-rank "Score 42/100. Adoption: known (30) · Freshness: active (91) · Maintenance: weak (13) · Agent-ready: none (15) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.1k · Apache-2.0 · Dec 2026</sub>

**Python library for streaming multimodal AI pipelines.**

GenAI Processors uses Python’s asyncio to run reusable processing steps in sequence or in parallel. Pipelines share a content format for text, images, audio, and custom JSON, and callers can consume results as they arrive or collect them at the end. Built-in processors handle turn-based Gemini calls and real-time Gemini Live sessions.

- **+** Compose sequential and parallel steps with the + and // operators.
- **+** Split, concatenate, and merge asynchronous content streams with built-in utilities.
- **+** Define custom processors with subclasses or function decorators.
- **−** Requires Python 3.10 or newer.
- **−** Built-in Gemini processors require access to Google's Gemini APIs.

<sub>Needs Python 3.10+, Gemini API for built-in model calls · Models: Gemini API, Gemini Live API · [Repo](https://github.com/google-gemini/genai-processors) · [▶️ Demo ↗](https://colab.research.google.com/github/google-gemini/genai-processors/blob/main/notebooks/live_processor_intro.ipynb) · [📖 Docs ↗](https://google-gemini.github.io/genai-processors/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/genai-processors/)</sub>

<a name="spacy-llm"></a>
### #&#8288;196 [spacy-llm](https://github.com/explosion/spacy-llm) <sub>score [42](../README.md#-how-we-rank "Score 42/100. Adoption: niche (14) · Freshness: active (92) · Maintenance: patchy (32) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.4k · MIT · Oct 2026</sub>

**spaCy component that runs LLM prompts for NER, text classification and more.**

spacy-llm adds an `llm` component to spaCy pipelines that prompts a hosted or Hugging Face model and parses the reply into structured spaCy annotations. Built-in tasks include NER, text classification, relation extraction, sentiment, summarization, entity linking and translation, configured through spaCy's config system. It targets prototyping without training data, with the option to swap in supervised components later.

- **+** Mixes LLM components with rule-based and supervised spaCy components in one pipeline
- **+** Ships tasks for NER, textcat, relation extraction, summarization, entity linking and translation
- **+** Custom tasks, parsers and models plug in through spaCy's registry
- **+** Map-reduce sharding splits prompts that exceed the model's context window
- **−** README calls the package experimental; interface changes may break in minor versions
- **−** Requires an existing spaCy install and familiarity with its config system
- **−** README says supervised models usually beat LLM prompting on accuracy and efficiency in production
- **−** Listed hosted-model providers include Google PaLM, which may be outdated

<sub>GPU optional · Needs spaCy, OpenAI/Cohere/Anthropic API key (for hosted models) · Models: OpenAI, Cohere, Anthropic, Google PaLM, Microsoft Azure AI · [Repo](https://github.com/explosion/spacy-llm) · [📖 Docs ↗](https://spacy.io/api/large-language-models) · [🌐 Site ↗](https://spacy.io) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/spacy-llm/)</sub>

<a name="zetta-embodiment"></a>
### #&#8288;197 [zetta-embodiment](https://github.com/air-embodied-brain/zetta-embodiment) <sub>score [42](../README.md#-how-we-rank "Score 42/100. Adoption: niche (13) · Freshness: active (100) · Maintenance: weak (28) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.4k · Apache-2.0 · Oct 2026</sub>

**Closed-loop harness that evolves critics and recovery code for frozen robot policies.**

Zetta wraps a frozen VLA policy (Pi0.5, Pi0, GR00T) in a campaign loop that clusters failed rollouts, diagnoses causes with an LLM, and writes code-based Critic and Recovery bundles. Candidates pass shadow replay, a paired same-seed gate and held-out seeds 1..20 before promotion. A Rollout Runtime splits simulator and model workers via Ray, with backends for LIBERO-Pro, RoboCasa, RoboTwin, Genie Sim, ManiSkill and BEHAVIOR.

- **+** Base policy stays frozen; only critics and recovery skills change, gated by preregistered held-out seeds
- **+** One runtime covers LIBERO-Pro, RoboCasa, RoboTwin, Genie Sim, ManiSkill and BEHAVIOR
- **+** FlashRT backend cuts Pi0.5 latency 9.9x model-only on a single RTX 4090
- **+** Contract tests run without a simulator or model
- **−** No license detected, so reuse terms are unclear
- **−** Offline campaign stages require a Codex-compatible LLM provider and API key
- **−** Simulator tracks need separate venvs; RoboCasa assets ~10GB, RoboTwin ~15GB
- **−** ManiSkill model validation pending; BEHAVIOR runtime only; Genie Sim single task

<sub>GPU required · Docker · Needs Ray, Codex-compatible LLM API, LIBERO-Pro, RoboCasa, RoboTwin, Isaac Sim 5.1, OmniGibson, FlashRT · Models: Pi0.5, Pi0, GR00T, Cosmos-Lite, Genie Sim G2 VLA · port 18730 · [Repo](https://github.com/air-embodied-brain/zetta-embodiment) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/zetta-embodiment/)</sub>

<a name="kalosm"></a>
### #&#8288;198 [kalosm](https://github.com/floneum/kalosm) <sub>score [40](../README.md#-how-we-rank "Score 40/100. Adoption: known (32) · Freshness: recent (70) · Maintenance: patchy (33) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.2k · Apache-2.0 · Oct 2026</sub>

**Rust library for running local language, audio and image models.**

Kalosm is a set of Rust crates for running pre-trained models in-process: Llama, Mistral and Phi chat models, Whisper transcription, Segment Anything and Bert embeddings. It adds constrained structured generation via `#[derive(Parse, Schema)]`, document context extraction, and vector database search. The repo also contains Fusor, an early-stage CPU and WebGPU runtime for GGUF models that backs Kalosm's model crates.

- **+** Typed structured generation from Rust structs, with regex and range constraints or custom grammars
- **+** Runs Llama, Mistral, Phi, Whisper, Segment Anything and Bert from one crate
- **+** Includes document extraction (txt/html/docx/md/pdf), chunking, and semantic search helpers
- **+** Quantized models with GPU acceleration listed for every supported model
- **−** Rust only; no bindings for other languages are mentioned
- **−** Last release is 2025-02-09, well behind recent commits
- **−** Fusor backend is labeled not ready for production use
- **−** Library, not a server; no HTTP API is described

<sub>GPU optional · Needs Rust toolchain · Models: Llama, Mistral, Phi, Whisper, Segment Anything · [Repo](https://github.com/floneum/kalosm) · [📖 Docs ↗](https://docs.rs/kalosm) · [🌐 Site ↗](https://floneum.com/kalosm/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/kalosm/)</sub>

<a name="mle-bench"></a>
### #&#8288;199 [mle-bench](https://github.com/openai/mle-bench) <sub>score [40](../README.md#-how-we-rank "Score 40/100. Adoption: niche (25) · Freshness: active (100) · Maintenance: weak (7) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.8k · custom license · Dec 2026</sub>

**Benchmark of 75 Kaggle competitions for scoring ML engineering agents.**

MLE-bench is the code behind the paper evaluating AI agents on ML engineering. It includes scripts that rebuild train/test splits for 75 Kaggle competitions, per-competition grading, a base Docker environment, and the agents the authors evaluated. A leaderboard reports Any Medal percentage across Low (lite, 22 competitions), Medium, High and All splits.

- **+** Grading CLI (mlebench grade, grade-sample) works with any agent that outputs CSV submissions
- **+** Lite split of 22 competitions (158GB) cuts cost versus the full 3.3TB set
- **+** Includes rule-violation and plagiarism detectors plus a public leaderboard with grading reports
- **+** Recommends a canonical setup: 3+ seeds, 24h runtime, 36 vCPU, 440GB RAM, one 24GB A10
- **−** Full dataset preparation takes about two days and needs Kaggle credentials
- **−** Leaderboard closed to new submissions since 2026-04-24
- **−** Several competitions have known leaks or prepare bugs, with fixes deferred to a v2
- **−** License is not identified (NOASSERTION), so terms need manual checking

<sub>RAM ≥ 440 GB · GPU optional · Needs Kaggle API credentials, Git-LFS, Docker · [Repo](https://github.com/openai/mle-bench) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/mle-bench/)</sub>

<a name="metagpt"></a>
### #&#8288;200 [metagpt](https://github.com/foundationagents/metagpt) <sub>score [38](../README.md#-how-we-rank "Score 38/100. Adoption: widely used (98) · Freshness: quiet (7) · Maintenance: weak (22) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 72k · MIT · Jan 2026</sub>

**Python multi-agent framework that turns one-line requirements into a software repo.**

MetaGPT assigns LLM-backed roles (product manager, architect, project manager, engineer) to follow predefined SOPs, turning a one-line requirement into user stories, designs, APIs and code. It runs as a CLI (`metagpt "Create a 2048 game"`) or a Python library, and also ships a Data Interpreter role for data analysis. LLM providers such as OpenAI, Azure, Ollama and Groq are set in `~/.metagpt/config2.yaml`.

- **+** Role and SOP model produces requirements, design docs and code repo from one prompt
- **+** Usable as CLI or Python library; pip install metagpt
- **+** Provider set in one YAML file: OpenAI, Azure, Ollama, Groq and others
- **+** MIT license with tutorials, agent and multi-agent guides, and research papers
- **−** Python 3.9 to below 3.12 only
- **−** Requires Node and pnpm installed before actual use
- **−** Last release was 2024-04-22; the PyPI package may lag the main branch
- **−** README calls the software-company schematic 'gradually implementing'

<sub>no GPU · Docker · Needs Python 3.9-3.11, Node.js, pnpm, LLM API key or local LLM endpoint · Models: OpenAI, Azure, Ollama, Groq · [Repo](https://github.com/foundationagents/metagpt) · [▶️ Demo ↗](https://huggingface.co/spaces/deepwisdom/MetaGPT-SoftwareCompany) · [📖 Docs ↗](https://docs.deepwisdom.ai/main/en/) · [🌐 Site ↗](https://mgx.dev/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/metagpt/)</sub>

<a name="swarm"></a>
### #&#8288;201 [swarm](https://github.com/openai/swarm) <sub>score [38](../README.md#-how-we-rank "Score 38/100. Adoption: widely used (87) · Freshness: slowing (40) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 22k · MIT · Apr 2026</sub>

**Educational Python library for multi-agent handoffs on Chat Completions.**

Swarm is a small Python library built around two primitives: Agents (instructions plus Python functions) and handoffs, where a function returns another Agent to take over. client.run() loops over completions, tool calls, agent switches and context variable updates, and keeps no state between calls. The README marks it experimental and educational, and says the OpenAI Agents SDK has replaced it.

- **+** Two primitives, Agent and handoff, keep the whole run loop easy to read
- **+** Python functions become tool JSON schemas from type hints and docstrings
- **+** Stateless client.run() with streaming, max_turns and an execute_tools switch
- **+** Examples cover airline, support bot and triage agents, with eval samples
- **−** Superseded by the OpenAI Agents SDK, which the README recommends for production
- **−** Built on the Chat Completions API; README mentions no other providers
- **−** No persistence or memory; caller must pass state back in each run
- **−** Installed from GitHub with pip; no release published

<sub>no GPU · Needs OpenAI API, Python 3.10+ · Models: OpenAI Chat Completions models (default gpt-4o) · [Repo](https://github.com/openai/swarm) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/swarm/)</sub>

<a name="xagent"></a>
### #&#8288;202 [xagent](https://github.com/openbmb/xagent) <sub>score [37](../README.md#-how-we-rank "Score 37/100. Adoption: popular (69) · Freshness: recent (55) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 8.5k · Apache-2.0 · Jul 2026</sub>

**Autonomous LLM agent that plans subtasks and runs tools in a sandbox.**

XAgent is an experimental autonomous agent from OpenBMB. A Dispatcher, Planner and Actor split a task into subtasks and execute them through a Docker-based ToolServer with a file editor, Python notebook, web browser, shell and Rapid API calls. It runs from a CLI (run.py) or a web UI on port 5173, and is configured for OpenAI GPT-4 models.

- **+** Tool actions run inside a Docker ToolServer container, separate from the host
- **+** Runs are recorded and replayable via record_dir; API keys are stripped from records
- **+** Can ask the user for help mid-task through an AskForHumanHelp tool
- **+** Includes a web UI and a CLI; new tools can be added to ToolServer
- **−** README configures OpenAI keys only; no local model support documented
- **−** Last release is 2023-11-22; README calls the project early-stage and experimental
- **−** Web UI ships with default credentials guest / xagent
- **−** Needs Docker plus a separate Python 3.10+ environment for the agent

<sub>no GPU · Docker + Compose · Needs Docker, docker-compose, OpenAI API key, Python 3.10+ · Models: gpt-4-32k, gpt-4, gpt-3.5-turbo-16k (backup) · port 5173 · [Repo](https://github.com/openbmb/xagent) · [📖 Docs ↗](https://xagent-doc.readthedocs.io/en/latest/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/xagent/)</sub>

<a name="open-autoglm"></a>
### #&#8288;203 [open-autoglm](https://github.com/zai-org/open-autoglm) <sub>score [36](../README.md#-how-we-rank "Score 36/100. Adoption: widely used (89) · Freshness: quiet (26) · Maintenance: weak (3) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 27k · Apache-2.0 · Mar 2026</sub>

**Phone-control agent for Android, HarmonyOS and iOS using ADB and a vision model.**

Open-AutoGLM is a Python framework that takes a natural-language task, screenshots the phone, sends it to the AutoGLM-Phone-9B vision-language model, and executes the returned actions (Launch, Tap, Type, Swipe, Take_over and others) over ADB or HDC. The model is reached through an OpenAI-compatible endpoint, either self-hosted with vLLM or SGLang or via Zhipu BigModel and ModelScope. It has a CLI, a Python API, and callbacks for sensitive-action confirmation and human takeover.

- **+** Supports Android via ADB and HarmonyOS NEXT via HDC, with iOS setup docs
- **+** Works with any OpenAI-compatible endpoint; hosted BigModel and ModelScope options avoid a local GPU
- **+** Built-in confirmation and Take_over callbacks for payments, logins and captchas
- **+** Remote debugging over WiFi, with per-device selection via --device-id
- **−** Tuned for Chinese apps; the README lists 50+ Android and 60+ HarmonyOS apps
- **−** Self-hosting needs a strict vLLM/SGLang flag set and an NVIDIA GPU (24GB+ suggested)
- **−** Android text input requires installing and enabling ADB Keyboard
- **−** No Docker setup for the agent itself, and no tagged releases

<sub>GPU optional · Needs Python 3.10+, ADB or HDC, ADB Keyboard (Android), vLLM or SGLang (self-hosted model), WebDriverAgent (iOS) · Models: AutoGLM-Phone-9B, AutoGLM-Phone-9B-Multilingual, OpenAI-compatible API, Zhipu BigModel, ModelScope · [Repo](https://github.com/zai-org/open-autoglm) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/open-autoglm/)</sub>

<a name="clawteam"></a>
### #&#8288;204 [clawteam](https://github.com/hkuds/clawteam) <sub>score [36](../README.md#-how-we-rank "Score 36/100. Adoption: popular (58) · Freshness: recent (56) · Maintenance: weak (0) · Agent-ready: none (15) (each out of 100, weighted). Click for how we rank.") · ⭐ 5.6k · MIT · May 2026</sub>

**CLI that lets a leader agent spawn and coordinate CLI coding agents.**

ClawTeam is a Python CLI (Typer) that lets a leader agent spawn worker agents such as Claude Code, Codex, nanobot or any CLI agent. Each worker gets its own git worktree, tmux window and identity. Coordination runs through CLI commands for tasks with dependencies and inbox messages, over a filesystem transport or optional ZeroMQ P2P, with a tmux board or web dashboard to watch progress.

- **+** Works with any CLI agent that runs in a directory, including Claude Code, Codex and nanobot
- **+** Each worker is isolated in a git worktree with real branches and diffs
- **+** No database or queue needed: filesystem and tmux, with optional ZeroMQ P2P
- **+** TOML team templates, e.g. a 7-agent hedge-fund team launched with one command
- **−** Requires tmux and a separately installed, working agent CLI; no Docker image
- **−** Headline results (8 H100 autoresearch run) are self-reported and need external GPUs
- **−** Leader behavior depends on the underlying agent following the injected skill and prompts
- **−** Last release v0.2.0 is from March 2026, while commits continue

<sub>no GPU · Needs Python 3.10+, tmux, git, a CLI coding agent (claude, codex, nanobot), ZeroMQ (optional, P2P) · Models: Claude Code, Codex, nanobot, OpenClaw, Cursor · port 8080 · [Repo](https://github.com/hkuds/clawteam) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/clawteam/)</sub>

<a name="sia"></a>
### #&#8288;205 [sia](https://github.com/hexo-ai/sia) <sub>score [36](../README.md#-how-we-rank "Score 36/100. Adoption: known (31) · Freshness: active (89) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.2k · MIT · Aug 2026</sub>

**Loop that rewrites a task agent's harness and weights against a benchmark.**

Official implementation of the SIA paper. A meta-agent generates a task-specific target agent, runs it, and a feedback agent reads the logs and rewrites it each generation, scoring against held-out data. It ships four built-in tasks (gpqa, lawbench, longcot-chess, spaceship-titanic), accepts custom task directories, and includes a web dashboard for inspecting runs.

- **+** Supports Claude Agent SDK, OpenHands and pydantic-ai agent impls; OpenRouter covers 400+ models
- **+** JSON provider and profile files add models or endpoints without code changes
- **+** Built-in dashboard on port 8000 shows per-generation code, scores and trajectories
- **+** Custom tasks need only a task directory with public/private data and an evaluate.py
- **−** Default sandbox mode runs agent-generated code with host access; Docker isolation is opt-in
- **−** Default meta agent uses Anthropic, so an Anthropic API key is needed out of the box
- **−** Every custom task needs a hand-written evaluator
- **−** Weight-update step is not documented in the README; only harness runs are shown

<sub>Needs Python 3.11+, Anthropic, OpenAI, Gemini or OpenRouter API key, Docker (optional, for sandbox), Kaggle API (optional, for MLE-Bench tasks) · Models: Claude, OpenAI, Gemini, OpenRouter models, OpenAI-compatible endpoints · port 8000 · [Repo](https://github.com/hexo-ai/sia) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/sia/)</sub>

<a name="agentdock"></a>
### #&#8288;206 [agentdock/agentdock](https://github.com/agentdock/agentdock) <sub>score [36](../README.md#-how-we-rank "Score 36/100. Adoption: niche (24) · Freshness: active (81) · Maintenance: weak (0) · Agent-ready: minimal (40) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.8k · MIT · Jul 2026</sub>

**TypeScript node-based framework for agents with a Next.js reference client.**

AgentDock Core is a backend-first TypeScript framework where agents, tools and custom logic are nodes, with session management, orchestration and pluggable storage. The repo also ships a Next.js client with example agents (research, reasoning, vision) that uses your own LLM provider keys. Workflows can mix LLM-driven tool choice with fixed execution paths.

- **+** Node-based design: tools and custom logic extend a single BaseNode class
- **+** Orchestration controls tool availability by context; fixed sub-workflows can run under an LLM agent
- **+** Core library usable independently of the bundled Next.js client
- **+** Key-value storage via Memory, Redis or Vercel KV; BYOK for five LLM providers
- **−** Vector storage and further storage backends are still in development
- **−** Visual workflow builder is in AgentDock Pro, which is not yet released
- **−** Requires pnpm; npm and yarn are not supported
- **−** Labeled Beta; sandboxed code playground is only planned

<sub>no GPU · Compose · Needs Node.js >= 20.11.0, pnpm >= 9.15.0, LLM provider API key, Serper API key (search tool), Firecrawl API key (deeper web search) · Models: Anthropic, OpenAI, Google Gemini, DeepSeek, Groq · [Repo](https://github.com/agentdock/agentdock) · [▶️ Demo ↗](https://hub.agentdock.ai) · [📖 Docs ↗](https://hub.agentdock.ai/docs) · [🌐 Site ↗](https://agentdock.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/agentdock/)</sub>

<a name="sprix-sage-router"></a>
### #&#8288;207 [sprix-sage-router](https://github.com/wang2122/sprix-sage-router) <sub>score [36](../README.md#-how-we-rank "Score 36/100. Adoption: niche (13) · Freshness: active (100) · Maintenance: weak (7) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.4k · MIT · Dec 2026</sub>

**Python router that picks continue, collaborate or hand off for in-flight A2A tasks.**

SAGE is a Python reference implementation of a routing layer between A2A agent discovery and task execution. Given a partially completed task DAG, it scores three routes (SELF, COLLABORATE, HANDOFF) under budget and deadline limits, using per-requirement trust and artifact reuse, and returns an auditable decision. It is a research preview, and its benchmarks use synthetic evaluators written with the project.

- **+** No runtime dependencies; Python 3.10+ and `python demo.py` to try it
- **+** Decision traces list excluded agents and alternatives, so routing choices are auditable
- **+** Learned trust state can be exported as versioned JSON snapshots
- **+** Deterministic seeded benchmarks with JSON output; README states their synthetic limits
- **−** Does not send tasks, authenticate endpoints or verify signatures; client handles A2A transport
- **−** Benchmarks use synthetic evaluators only; no real A2A endpoint evaluation yet
- **−** Real A2A adapters and signed Agent Card ingestion are unchecked on the roadmap
- **−** Labelled early-stage research preview with no production SLA

<sub>no GPU · [Repo](https://github.com/wang2122/sprix-sage-router) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/sprix-sage-router/)</sub>

<a name="omagent"></a>
### #&#8288;208 [omagent](https://github.com/om-ai-lab/omagent) <sub>score [34](../README.md#-how-we-rank "Score 34/100. Adoption: known (37) · Freshness: recent (70) · Maintenance: weak (7) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.7k · Apache-2.0 · Oct 2026</sub>

**Python library for building multimodal agents with graph workflows and VLM support.**

OmAgent is a Python library for defining agents as graph-based workflows, with worker orchestration and task queues handled internally. It includes VLM and video processing support, reusable operators such as CoT, ReAct and SC-CoT, and examples for video QA and a mobile assistant. Models can be OpenAI-compatible endpoints or local ones through Ollama or LocalAI.

- **+** Built-in multimodal support: VLMs, video processing, and mobile device connection
- **+** Reusable agent operators (CoT, SC-CoT, ReAct-Pro, POT) with published benchmark scores
- **+** Lite mode runs without deploying middleware; distributed mode available for scaling
- **+** Works with OpenAI-compatible endpoints or local models via Ollama and LocalAI
- **−** Last release was 2025-02-24, well behind recent commits
- **−** Setup requires generating container.yaml and editing LLM config YAML by hand
- **−** No Docker or compose files provided
- **−** Benchmark table only covers gpt-3.5-turbo on two math datasets

<sub>Compose · Needs Python >= 3.10, OpenAI-compatible LLM endpoint or Ollama/LocalAI · Models: OpenAI-compatible APIs, Ollama, LocalAI, VLMs · port 7860 · [Repo](https://github.com/om-ai-lab/omagent) · [📖 Docs ↗](https://om-ai-lab.github.io/OmAgentDocs/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/omagent/)</sub>

<a name="adala"></a>
### #&#8288;209 [adala](https://github.com/humansignal/adala) <sub>score [34](../README.md#-how-we-rank "Score 34/100. Adoption: niche (21) · Freshness: recent (70) · Maintenance: weak (24) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.7k · Apache-2.0 · Dec 2026</sub>

**Python framework for LLM agents that learn data labeling skills from ground truth.**

Adala is a Python library for building agents that label and process data. You supply a ground-truth dataset as the environment, define a skill such as classification, summarization or translation, and call agent.learn() to iteratively refine the skill's instructions against that data via a teacher LLM runtime. Runtimes use OpenAI by default, and any OpenAI-compatible endpoint such as OpenRouter works through a base_url.

- **+** Skills are tuned against a ground-truth dataset with an accuracy threshold
- **+** Ships skills for classification, summarization, QA, translation, text generation and ontology creation
- **+** Student and teacher runtimes can differ, and skills can be chained as skill sets
- **+** Works in pandas notebooks; installs with pip; Colab notebooks included
- **−** Last tagged release is 2023-11-30; install from GitHub for current code
- **−** README examples need an OpenAI or OpenRouter API key; local models are not documented
- **−** REST API, CLI, NER skill and multimodal skills are unchecked roadmap items
- **−** README lists Python 3.8 to 3.11 only

<sub>no GPU · Docker + Compose · Needs OpenAI API key or OpenRouter API key, pandas · Models: OpenAI (gpt-4o), OpenRouter (Claude, Gemini, other OpenAI-compatible models) · [Repo](https://github.com/humansignal/adala) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/adala/)</sub>

<a name="llmunity"></a>
### #&#8288;210 [llmunity](https://github.com/undreamai/llmunity) <sub>score [33](../README.md#-how-we-rank "Score 33/100. Adoption: niche (24) · Freshness: recent (52) · Maintenance: patchy (33) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.8k · Apache-2.0 · Apr 2026</sub>

**Unity package for running local llama.cpp LLM characters in games.**

LLM for Unity runs GGUF models inside the Unity engine through LlamaLib, a C++/C# wrapper around llama.cpp. It provides LLM and LLMAgent components for chat characters with system prompts, saved history, grammar-constrained output, LoRA loading, embeddings and a built-in RAG system. Models can run on the player's device (PC, mobile, VR) or on a remote server.

- **+** Runs GGUF models on-device via llama.cpp, with CPU, Nvidia, AMD and Apple Metal backends
- **+** LLM and LLMAgent components plus an async Chat call from C# scripts
- **+** Grammar (gbnf/JSON schema) output restriction enables simple function calling
- **+** Optional remote server mode, with a standalone server binary from LlamaLib
- **−** Tied to the Unity engine; not usable as a general-purpose LLM library
- **−** Mobile builds limited to roughly 1-2B parameter models
- **−** Function calling is grammar-based; no native tool-call API shown
- **−** Default model downloads are several GB each

<sub>GPU optional · Needs Unity 2021 LTS or newer, LlamaLib, llama.cpp · Models: GGUF, LoRA (GGUF) · [Repo](https://github.com/undreamai/llmunity) · [📖 Docs ↗](https://undream.ai/LLMUnity) · [🌐 Site ↗](https://undream.ai/LLMUnity) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/llmunity/)</sub>

<a name="openbrowser"></a>
### #&#8288;211 [openbrowser](https://github.com/ntegrals/openbrowser) <sub>score [32](../README.md#-how-we-rank "Score 32/100. Adoption: popular (72) · Freshness: slowing (35) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 9.6k · MIT · Mar 2026</sub>

**TypeScript library and CLI that lets an LLM drive a Playwright browser.**

Open Browser is a Bun/TypeScript monorepo where an agent sends page state to an LLM, which picks commands (click, type, scroll, extract, navigate) that run in a Playwright browser. It ships a core library, a CLI with an interactive REPL, and a sandbox package with timeout, memory and domain limits. OpenAI, Anthropic and Google models are supported through the Vercel AI SDK.

- **+** Library, CLI and interactive REPL share one codebase, with 25+ browser commands
- **+** Switches between OpenAI, Anthropic and Google models with a provider flag
- **+** Sandbox package sets timeout, memory limit, allowed domains and step limit
- **+** Includes stall detection, cost tracking and trace/recording output paths
- **−** Requires a third-party LLM API key; no local model provider is listed
- **−** No tagged release and no Docker setup; install is from source with Bun
- **−** README gives no benchmarks or task success rates
- **−** Step limit defaults conflict: CLI says 25, agent settings table says 100

<sub>no GPU · Needs Bun, Playwright, OpenAI, Anthropic or Google API key · Models: OpenAI, Anthropic, Google · [Repo](https://github.com/ntegrals/openbrowser) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/openbrowser/)</sub>

<a name="qwen-agent"></a>
### #&#8288;212 [qwen-agent](https://github.com/qwenlm/qwen-agent) <sub>score [31](../README.md#-how-we-rank "Score 31/100. Adoption: widely used (83) · Freshness: quiet (18) · Maintenance: weak (2) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 17k · Apache-2.0 · Mar 2026</sub>

**Python framework for building tool-using LLM agents on Qwen models.**

Qwen-Agent is a Python library for building agents on Qwen models, with function calling, MCP tools, RAG over documents and a Docker-based code interpreter. It talks to Alibaba DashScope or any OpenAI-compatible server such as vLLM or Ollama. It includes a Gradio web UI and example apps like BrowserQwen, and serves as the backend of Qwen Chat.

- **+** Built-in function calling with parallel calls, plus MCP server support
- **+** Works with DashScope or any OpenAI-compatible endpoint, including vLLM and Ollama
- **+** Gradio WebUI launches with one line around an existing agent
- **+** Includes RAG examples for question answering over very long documents
- **−** Tool-call templates and examples are tuned for Qwen models specifically
- **−** Code interpreter needs local Docker; README advises caution in production
- **−** GUI requires Python 3.10 or higher
- **−** Last release is 2025-05-29, well behind recent commits

<sub>GPU optional · Needs DashScope API or OpenAI-compatible model server (vLLM, Ollama), Docker (code interpreter), Node.js, uv (MCP examples) · Models: Qwen3.5, Qwen3, Qwen3-Coder, Qwen3-VL, Qwen2.5 · [Repo](https://github.com/qwenlm/qwen-agent) · [📖 Docs ↗](https://qwenlm.github.io/Qwen-Agent/en/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/qwen-agent/)</sub>

<a name="sgr-agent-core"></a>
### #&#8288;213 [sgr-agent-core](https://github.com/vamplabai/sgr-agent-core) <sub>score [31](../README.md#-how-we-rank "Score 31/100. Adoption: niche (5) · Freshness: active (97) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.1k · MIT · Sep 2026</sub>

**Python framework for research agents using Schema-Guided Reasoning.**

SGR Agent Core is a Python library with a BaseAgent interface and a two-phase design that has the LLM produce structured reasoning against a schema before picking a tool. It ships SGRAgent, ToolCallingAgent and SGRToolCallingAgent, plus search, reasoning and clarification tools. Agents can be served through an OpenAI-compatible REST API with SSE streaming, a sgrsh CLI, or an ACP stdio server.

- **+** Works with any OpenAI-compatible LLM, including local models
- **+** Core install is small: pydantic, PyYAML, openai, httpx; integrations are opt-in extras
- **+** Three entry points: OpenAI-compatible HTTP API, sgrsh CLI, and ACP over stdio
- **+** Reports 86.08% on SimpleQA with gpt-4.1-mini
- **−** Ready-made agents focus on research; other workflows need custom agents and tools
- **−** Web search and page extraction tools depend on Tavily
- **−** Docker quick start asks for chmod 777 on logs and reports directories
- **−** Benchmark covers only gpt-4.1-mini; no local-model results listed

<sub>no GPU · Docker + Compose · Needs Tavily (optional, for search), OpenAI-compatible LLM endpoint · Models: OpenAI-compatible APIs, local OpenAI-compatible servers · port 8010 · [Repo](https://github.com/vamplabai/sgr-agent-core) · [📖 Docs ↗](https://vamplabai.github.io/sgr-agent-core/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/sgr-agent-core/)</sub>

<a name="skydiscover"></a>
### #&#8288;214 [skydiscover](https://github.com/skydiscover-ai/skydiscover) <sub>score [31](../README.md#-how-we-rank "Score 31/100. Adoption: niche (2) · Freshness: active (96) · Maintenance: weak (7) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 801 · Apache-2.0 · Sep 2026</sub>

**Evolutionary program search and coding-agent system synthesis from UC Berkeley.**

SkyDiscover has two parts. Optimize evolves programs against a scoring function you supply, using search algorithms such as AdaEvolve and EvoX with an LLM API key. Synthesize installs a /skysynth skill into coding agents (Claude Code, Codex, Cursor, Pi) to build systems like key-value stores from a text description or a formal spec.

- **+** Optimize accepts any scoring function; AdaEvolve and EvoX are selected with a CLI flag
- **+** Synthesize has formal-proof (Rocq) and test-driven modes; an auditor adds tests for reward hacks
- **+** Checked-in runnable examples: key-value stores, LLM inference engines, model routers
- **+** Works with OpenAI, Anthropic and Gemini keys and several coding agents
- **−** Optimize requires you to write an evaluator; results depend on that scoring function
- **−** Benchmark and speedup claims come from the authors' papers, not independent runs
- **−** Requires Python 3.10 to 3.13 and uv; no Docker image or release tags
- **−** Synthesize needs a separate coding agent, so API or agent costs apply

<sub>Needs Python 3.10-3.13, uv, LLM API key (OpenAI, Anthropic or Gemini), Coding agent for Synthesize (Claude Code, Codex, Cursor, Pi) · Models: OpenAI-compatible models, OpenAI, Anthropic, Gemini · [Repo](https://github.com/skydiscover-ai/skydiscover) · [🌐 Site ↗](https://skydiscover-ai.github.io/blogs.html) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/skydiscover/)</sub>

<a name="magentic"></a>
### #&#8288;215 [magentic](https://github.com/jackmpcollins/magentic) <sub>score [30](../README.md#-how-we-rank "Score 30/100. Adoption: known (34) · Freshness: slowing (40) · Maintenance: weak (25) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.4k · MIT · Mar 2026</sub>

**Python decorators that turn LLM prompts into typed, structured-output functions.**

Magentic is a Python library where `@prompt`, `@chatprompt` and `@prompt_chain` decorators turn a function signature into an LLM call that returns pydantic models or built-in types. It supports streaming of structured output, function calling, asyncio and OpenTelemetry tracing. Backends include OpenAI (default), Anthropic, LiteLLM, Mistral and OpenAI-compatible servers such as Ollama.

- **+** Return type annotations drive structured output, including pydantic models and streamed Iterable items
- **+** Prompt functions can be passed as tools to other prompt functions, so parts can be tested alone
- **+** Backends: OpenAI, Anthropic, LiteLLM, Mistral, plus Ollama via an OpenAI-compatible base URL
- **+** OpenTelemetry observability with a Pydantic Logfire integration
- **−** APIs without tool-call support cannot return Python objects from prompt functions
- **−** LiteLLM backend may lack function calling, structured output or streaming for some models
- **−** Mistral backend does not stream tool calls or structured outputs; they arrive at once
- **−** Library only: no UI, deployment layer or multi-agent orchestration

<sub>no GPU · Needs OpenAI API key or other LLM provider, pydantic · Models: OpenAI, Anthropic, LiteLLM, Mistral, Ollama · [Repo](https://github.com/jackmpcollins/magentic) · [📖 Docs ↗](https://magentic.dev/configuration) · [🌐 Site ↗](https://magentic.dev) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/magentic/)</sub>

<a name="pandas-ai"></a>
### #&#8288;216 [pandas-ai](https://github.com/sinaptik-ai/pandas-ai) <sub>score [29](../README.md#-how-we-rank "Score 29/100. Adoption: widely used (88) · Freshness: quiet (8) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 24k · custom license · Oct 2025</sub>

**Python library for asking natural-language questions about DataFrames.**

PandasAI adds a chat method to DataFrames. It sends questions to an LLM through LiteLLM, runs the generated code, and returns answers or charts, including across multiple DataFrames. An optional pandasai-docker package runs the generated code in a Docker sandbox. The repo is MIT except the pandasai/ee directory, which has a separate license.

- **+** Two-line usage: read a CSV, then call df.chat() with a question
- **+** Handles questions across several DataFrames and generates charts
- **+** Optional Docker sandbox isolates execution of LLM-generated code
- **+** LLM backend is swappable via the pandasai-litellm package
- **−** Without the Docker sandbox, generated code runs in your own Python process
- **−** Python 3.8 to 3.11 only, per the README
- **−** pandasai/ee directory is under a separate license; managed and enterprise tiers are paid
- **−** Needs an LLM API key or provider; local model setup is not covered in the README

<sub>no GPU · Compose · Needs pandasai-litellm, LLM provider API key (e.g. OpenAI), Docker (optional, for sandbox via pandasai-docker) · Models: LiteLLM-supported providers, OpenAI gpt-4.1-mini (example) · [Repo](https://github.com/sinaptik-ai/pandas-ai) · [📖 Docs ↗](https://docs.pandas-ai.com/) · [🌐 Site ↗](https://pandas-ai.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/pandas-ai/)</sub>

<a name="autohedge"></a>
### #&#8288;217 [autohedge](https://github.com/the-swarm-corporation/autohedge) <sub>score [29](../README.md#-how-we-rank "Score 29/100. Adoption: popular (64) · Freshness: quiet (25) · Maintenance: weak (7) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 6.8k · MIT · Mar 2026</sub>

**Multi-agent Python pipeline that analyzes markets and trades on Solana.**

AutoHedge chains four agents (Director, Quant, Risk Manager, Execution) built on the Swarms framework. They generate a trading thesis, run technical analysis, size the position and place orders on Solana, with JSON-structured output and configurable logging. Coinbase and other exchanges are listed as planned, not available.

- **+** Clear four-stage pipeline: thesis, quant analysis, risk sizing, execution
- **+** Structured JSON output suitable for downstream systems
- **+** Installs with pip; built on the Swarms agent framework
- **+** Configurable logging for audit and debugging
- **−** Only Solana is supported; Coinbase and other exchanges are not yet available
- **−** Needs a wallet private key in environment variables to trade
- **−** Basic usage section is just `autohedge`, with no real code example
- **−** No backtesting or performance results documented

<sub>no GPU · Needs Swarms, Jupiter API key, OpenAI API key, Anthropic API key, Solana wallet private key · Models: OpenAI, Anthropic · [Repo](https://github.com/the-swarm-corporation/autohedge) · [🌐 Site ↗](https://swarms.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/autohedge/)</sub>

<a name="deepresearchagent"></a>
### #&#8288;218 [deepresearchagent](https://github.com/skyworkai/deepresearchagent) <sub>score [29](../README.md#-how-we-rank "Score 29/100. Adoption: known (45) · Freshness: recent (53) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.6k · MIT · May 2026</sub>

**Python runtime for agents that version resources and self-improve.**

Deep Research Agent defines two protocol layers: RSPL registers prompts, agents, tools, environments and memory as versioned resources, and SEPL proposes, assesses and commits changes with lineage and rollback. It ships a tool-calling agent plus optimizers (reflection, GRPO, Reinforce++), tracing and MMEngine-style configs. The README documents only one example script, run with an OpenRouter-style model name.

- **+** Versioned resources with rollback and auditable lineage for prompts, tools and memory
- **+** Pluggable optimizers including reflection, GRPO and Reinforce++
- **+** Structured traces and memory events help analyze failed runs
- **+** MMEngine-style configs compose agents, tools, environments and models
- **−** No Docker or compose files provided
- **−** README gives no benchmarks or results for the self-evolution loop
- **−** Protocol terminology raises the learning curve for simple agent use

<sub>Needs LLM provider API key (e.g. OpenRouter) · Models: openrouter/gpt-4o · [Repo](https://github.com/skyworkai/deepresearchagent) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/deepresearchagent/)</sub>

<a name="internagent"></a>
### #&#8288;219 [internagent](https://github.com/internscience/internagent) <sub>score [29](../README.md#-how-we-rank "Score 29/100. Adoption: niche (16) · Freshness: recent (79) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.5k · custom license · Jul 2026</sub>

**Agent framework for hypothesis-to-experiment loops and deep research in science.**

InternAgent-1.5 is a Python framework that generates research ideas and runs experiments on them through a coding-agent backend such as Claude Code. A memory module records outcomes across sessions. A separate deep research pipeline splits a question into subtasks, searches academic databases and the web, and writes an answer or report. It also includes algorithm discovery tasks and paper reproduction tasks.

- **+** Covers idea generation, experiment execution and a QA mode via launch.py or separate launchers
- **+** Memory module records past outcomes to avoid previously failed directions
- **+** AutoDebug toy task needs no dataset or model downloads, so setup is easy to verify
- **+** Works with OpenAI-compatible endpoints and OpenRouter through config files
- **−** Research-specific; each task has its own datasets and setup that the README does not detail
- **−** Needs external API keys (OpenAI-compatible, Anthropic or OpenRouter); no local model path described
- **−** No Docker or compose files; install is conda plus pip
- **−** License is not identified (NOASSERTION), which complicates reuse decisions

<sub>Needs Python 3.11, conda, OpenAI-compatible API, OpenRouter, Anthropic API, Claude Code · Models: OpenAI-compatible APIs, OpenRouter, Anthropic Claude · [Repo](https://github.com/internscience/internagent) · [🌐 Site ↗](https://discovery.intern-ai.org.cn) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/internagent/)</sub>

<a name="kaibanjs"></a>
### #&#8288;220 [kaibanjs](https://github.com/kaiban-ai/kaibanjs) <sub>score [28](../README.md#-how-we-rank "Score 28/100. Adoption: niche (17) · Freshness: recent (61) · Maintenance: weak (17) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.5k · MIT · May 2026</sub>

**JavaScript framework for multi-agent workflows with a Kanban-style task board.**

KaibanJS is a JavaScript/TypeScript library where you define Agents, Tasks and Teams, then run them in Node.js or in frontend apps such as React, Vue, Angular and Next.js. A Redux-style store exposes agent and task state, workflow logs, token usage and cost. A bundled Kaiban Board shows tasks moving from To Do to Done. Tools come from the LangchainJS ecosystem, and each agent can use a different LLM provider.

- **+** Runs in Node.js and in browser frameworks like React, Vue, Angular and Next.js
- **+** Workflow logs include token usage and cost, subscribable through the state store
- **+** Each agent can use a different provider, e.g. Google, Anthropic, OpenAI
- **+** Supports LangchainJS-compatible tools and deterministic WorkflowDrivenAgent steps
- **−** README badge marks stability as beta
- **−** JavaScript/TypeScript only; no Python SDK mentioned
- **−** README examples use hosted providers; local model setup is not shown
- **−** Kaiban Board is a dev UI; README mentions no auth or deployment features

<sub>no GPU · Needs Node.js, npm, LLM provider API key · Models: OpenAI, Anthropic, Google Gemini · [Repo](https://github.com/kaiban-ai/kaibanjs) · [▶️ Demo ↗](https://www.kaibanjs.com/playground) · [📖 Docs ↗](https://docs.kaibanjs.com/) · [🌐 Site ↗](https://www.kaibanjs.com/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/kaibanjs/)</sub>

<a name="paper2code"></a>
### #&#8288;221 [paper2code](https://github.com/going-doer/paper2code) <sub>score [27](../README.md#-how-we-rank "Score 27/100. Adoption: popular (56) · Freshness: slowing (33) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 5.1k · Apache-2.0 · Mar 2026</sub>

**Multi-agent pipeline that turns ML papers into code repositories.**

PaperCoder is the reference implementation of the Paper2Code ICLR 2026 paper. It takes a paper as PDF-derived JSON or LaTeX source and runs three LLM-agent stages (planning, analysis, code generation) to write a code repository. It works with the OpenAI API (o3-mini) or open models served through vLLM, and includes a benchmark dataset and a model-based evaluation script.

- **+** Runs against OpenAI API or local vLLM models, default DeepSeek-Coder-V2-Lite-Instruct
- **+** Accepts LaTeX source directly, skipping PDF conversion
- **+** Ships the Paper2Code benchmark on Hugging Face and reference-free and reference-based eval scripts
- **+** Saves planning, analyzing and coding artifacts per paper for inspection
- **−** PDF input needs a separate s2orc-doc2json and GROBID setup to produce JSON
- **−** Evaluation relies on o3-mini via the OpenAI API, so it is not fully local
- **−** Research code driven by shell scripts; no packaged CLI, release or Docker image
- **−** Scoped to ML papers; output quality varies by model and is not guaranteed

<sub>GPU optional · Needs OpenAI API, vLLM, s2orc-doc2json, GROBID, tiktoken · Models: OpenAI o3-mini, deepseek-ai/DeepSeek-Coder-V2-Lite-Instruct, vLLM-served open models · [Repo](https://github.com/going-doer/paper2code) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/paper2code/)</sub>

<a name="rasa"></a>
### #&#8288;222 [rasa](https://github.com/rasahq/rasa) <sub>score [26](../README.md#-how-we-rank "Score 26/100. Adoption: widely used (86) · Freshness: quiet (0) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 21k · Apache-2.0 · Dec 2025</sub>

**Python framework for building contextual text and voice assistants.**

Rasa Open Source is a Python framework for building contextual text and voice assistants, with connectors for Slack, Telegram, Twilio, Facebook Messenger, Microsoft Bot Framework and others. The repository is in maintenance mode. The README points new work to Hello Rasa, a browser playground built on the CALM engine, where an LLM handles dialogue understanding and flows enforce business logic.

- **+** Built-in connectors for Slack, Telegram, Twilio, Mattermost, Rocket.Chat, Webex and custom channels
- **+** Apache-2.0 license, installable from PyPI, buildable from source with Poetry
- **+** Handles layered multi-turn conversations with business logic kept in code
- **+** Semantic Versioning with a published release and maintenance policy
- **−** Maintenance mode; README directs new development to Hello Rasa and CALM
- **−** Last release is 2025-01-14, so releases have slowed
- **−** Hello Rasa is a hosted playground; scaling path leads to the Rasa Platform
- **−** README gives no hardware requirements, ports or supported model list

<sub>Docker + Compose · Needs Python, Poetry (for development) · [Repo](https://github.com/rasahq/rasa) · [▶️ Demo ↗](https://hello.rasa.ai/) · [📖 Docs ↗](https://rasa.com/docs/rasa/) · [🌐 Site ↗](https://rasa.com/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/rasa/)</sub>

<a name="eko"></a>
### #&#8288;223 [eko](https://github.com/fellouai/eko) <sub>score [26](../README.md#-how-we-rank "Score 26/100. Adoption: popular (55) · Freshness: slowing (32) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 5.0k · MIT · Mar 2026</sub>

**JavaScript framework for natural-language agent workflows in browsers and Node.js.**

Eko is a TypeScript/JavaScript framework that turns a natural-language task into a multi-step agent workflow. It runs in browser extensions, web apps and Node.js, with built-in browser and file agents, MCP tool support, and configurable LLM providers such as Anthropic, Google, OpenAI and OpenAI-compatible endpoints. Version 3.0 added dependency-aware parallel execution, plus pause, resume and interrupt controls.

- **+** Runs in browser extensions, web apps and Node.js through one API
- **+** Native MCP support and custom agents or tools
- **+** Parallel agent execution, pause/resume and task_snapshot workflow recovery
- **+** Works with Anthropic, Google, OpenAI and OpenAI-compatible endpoints like Qwen
- **−** Browser use needs a backend proxy to keep API keys out of frontend code
- **−** Observable chain and native A2A are listed as not yet implemented
- **−** Upgrading from 3.x requires regenerating saved workflows to the new schema
- **−** Comparison table in the README is self-reported and unsourced

<sub>no GPU · Needs Node.js, pnpm, Playwright (Node.js example), LLM provider API key · Models: Anthropic, Google Gemini, OpenAI, OpenAI-compatible (Qwen, Doubao) · [Repo](https://github.com/fellouai/eko) · [📖 Docs ↗](https://eko.fellou.ai/docs) · [🌐 Site ↗](https://eko.fellou.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/eko/)</sub>

<a name="promptify"></a>
### #&#8288;224 [promptify](https://github.com/promptslab/promptify) <sub>score [26](../README.md#-how-we-rank "Score 26/100. Adoption: popular (53) · Freshness: slowing (33) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.6k · Apache-2.0 · Mar 2026</sub>

**Python library for typed NLP tasks like NER and classification via LLMs.**

Promptify is a Python library that wraps LLM calls into task classes (NER, Classify, QA, Summarize, relation extraction, SQL generation) that return Pydantic objects. It routes requests through LiteLLM, so changing the model string switches between OpenAI, Anthropic, Ollama and other providers. It also includes batch and async calls, an evaluation module (precision, recall, F1, ROUGE) and token cost tracking.

- **+** Task classes return Pydantic objects instead of raw strings
- **+** LiteLLM backend: switching provider is a model string change, including ollama/
- **+** Built-in evaluation: precision, recall, F1, accuracy, exact match, ROUGE
- **+** Batch with max_concurrent, async acall(), and get_cost_summary() for token cost
- **−** No GitHub release published; install is from PyPI or a git URL
- **−** Evaluation metrics need the separate promptify[eval] extra
- **−** No web UI, server or hosted API; use is in-process Python only
- **−** No benchmark results given; accuracy depends on the chosen LLM

<sub>no GPU · Needs LiteLLM, Pydantic, LLM provider API key or local Ollama · Models: OpenAI, Anthropic, Google, Azure, Ollama · [Repo](https://github.com/promptslab/promptify) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/promptify/)</sub>

<a name="solana-agent-kit"></a>
### #&#8288;225 [solana-agent-kit](https://github.com/sendaifun/solana-agent-kit) <sub>score [26](../README.md#-how-we-rank "Score 26/100. Adoption: niche (25) · Freshness: slowing (37) · Maintenance: weak (10) · Agent-ready: minimal (40) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.8k · Apache-2.0 · May 2026</sub>

**TypeScript toolkit that lets LLM agents execute Solana transactions and DeFi actions.**

Solana Agent Kit is an npm library that exposes 60+ Solana actions (token deploys, Jupiter swaps, Drift perps and vaults, staking, compressed airdrops, deBridge and Wormhole bridging, NFTs) as tools for agents. Functionality is split into plugin packages (token, NFT, DeFi, misc, blinks), and tools can be generated for Vercel AI SDK, LangChain or OpenAI agents. It signs with a keypair or wallet adapter against a configurable RPC URL.

- **+** Modular plugins (token, NFT, DeFi, misc, blinks) so only needed actions are installed
- **+** Tool adapters for Vercel AI SDK, LangChain and OpenAI agents
- **+** Broad protocol coverage: Jupiter, Drift, Raydium, Orca, Meteora, Wormhole, deBridge
- **+** Apache-2.0 licensed, with hosted docs and a migration guide from V1
- **−** Agent holds a private key and can move real funds; the README shows no spending limits
- **−** Last tagged release is 2025-07-24, well behind recent commits
- **−** Many integrations depend on third-party APIs and RPC keys that you must supply
- **−** Quick start sample mixes up names, e.g. a LangChain comment on a Vercel tools call

<sub>no GPU · Needs Solana RPC URL, Solana wallet or keypair, OpenAI API key (for the examples) · Models: OpenAI, Vercel AI SDK models, LangChain models · [Repo](https://github.com/sendaifun/solana-agent-kit) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/solana-agent-kit/)</sub>

<a name="ai-data-science-team"></a>
### #&#8288;226 [ai-data-science-team](https://github.com/business-science/ai-data-science-team) <sub>score [25](../README.md#-how-we-rank "Score 25/100. Adoption: popular (57) · Freshness: quiet (23) · Maintenance: weak (2) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 5.5k · MIT · Jan 2026</sub>

**Python library of data science agents with a Streamlit pipeline app.**

A Python library of LangChain-based agents for data loading, cleaning, wrangling, feature engineering, visualization, SQL and H2O/MLflow modeling, plus a supervisor agent that coordinates them. It ships AI Pipeline Studio, a Streamlit app that records manual and AI steps as a visual pipeline with lineage and reproducible scripts. Works with OpenAI or local models through Ollama.

- **+** Agents cover the data science loop: cleaning, EDA, feature engineering, SQL, H2O modeling, MLflow
- **+** Pipeline Studio keeps lineage and exports reproducible scripts for each step
- **+** Runs with OpenAI or local Ollama models such as llama3.1:8b
- **+** Includes example apps: EDA Explorer, Pandas Data Analyst, Pipeline Studio
- **−** Beta status; README warns of breaking changes until 0.1.0
- **−** No Docker or compose files; install is a clone plus pip install -e
- **−** Model setup uses LangChain chat classes, so LangChain is required
- **−** Quickstart documents only OpenAI and Ollama as model providers

<sub>GPU optional · Needs Python 3.10+, Streamlit, OpenAI API key or Ollama, H2O, MLflow · Models: OpenAI, Ollama · [Repo](https://github.com/business-science/ai-data-science-team) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/ai-data-science-team/)</sub>

<a name="ruby-openai"></a>
### #&#8288;227 [ruby-openai](https://github.com/alexrudall/ruby-openai) <sub>score [24](../README.md#-how-we-rank "Score 24/100. Adoption: known (42) · Freshness: slowing (37) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.2k · MIT · May 2026</sub>

**Ruby client gem for the OpenAI API and compatible providers.**

ruby-openai is a Ruby gem that wraps the OpenAI REST API: chat, Responses API, embeddings, files, fine-tunes, vector stores, assistants, image generation, Whisper and Realtime. It is built on Faraday and can target Azure, Deepseek, Groq, Gemini or a local Ollama server by changing the base URI. Configuration is global through OpenAI.configure or per client.

- **+** Covers many OpenAI endpoints: chat, Responses, batches, vector stores, assistants, images, Whisper, Realtime
- **+** Base URI override works with Azure, Deepseek, Groq, Gemini and Ollama
- **+** Faraday middleware block allows custom logging, proxies and tools like Helicone
- **+** Streaming via a Proc that receives each chunk parsed as a Hash
- **−** Thin API wrapper; no agent loop, planning or multi-agent orchestration
- **−** Token counting is a rough estimate; accurate counts need tiktoken_ruby
- **−** Groq and Gemini are only broadly compatible, per the README
- **−** Some README examples use older models like gpt-4-vision-preview

<sub>no GPU · Needs OpenAI API key, Faraday · Models: OpenAI, Azure OpenAI, Deepseek, Groq, Gemini · [Repo](https://github.com/alexrudall/ruby-openai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/ruby-openai/)</sub>

<a name="latentmas"></a>
### #&#8288;228 [latentmas](https://github.com/gen-verse/latentmas) <sub>score [22](../README.md#-how-we-rank "Score 22/100. Adoption: niche (9) · Freshness: recent (64) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.2k · Apache-2.0 · Jun 2026</sub>

**Multi-agent LLM reasoning that passes latent states between agents instead of text.**

LatentMAS is the reference code for an ICML 2026 paper on multi-agent systems in which agents hand off latent thoughts and KV-cache working memory rather than text. It works with Hugging Face models, with an optional hybrid vLLM backend, and ships single-agent and text-based multi-agent baselines. The repo reproduces experiments on GSM8K, AIME24/25, GPQA, ARC, MBPP+, HumanEval+ and MedQA.

- **+** Baseline, TextMAS and LatentMAS methods side by side for comparison on nine benchmarks
- **+** Paper reports about 50-80% fewer tokens and 3x-7x faster wall-clock than text multi-agent baselines
- **+** Training-free; works with any Hugging Face model, with optional vLLM backend
- **+** Example logs include full agent interaction traces
- **−** Experiment runner (run.py), not an installable library or agent-building SDK
- **−** vLLM path relies on patched vLLM internals and can differ numerically from HF results
- **−** Recommended vLLM setup uses two GPUs
- **−** No release published; example commands only cover Qwen3 models

<sub>GPU required · Needs PyTorch, Hugging Face Transformers, vLLM (optional), conda · Models: Hugging Face models, Qwen3-4B, Qwen3-8B, Qwen3-14B, vLLM · [Repo](https://github.com/gen-verse/latentmas) · [📖 Docs ↗](https://arxiv.org/abs/2511.20639) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/latentmas/)</sub>

<a name="browserai"></a>
### #&#8288;229 [browserai](https://github.com/sauravpanda/browserai) <sub>score [21](../README.md#-how-we-rank "Score 21/100. Adoption: niche (15) · Freshness: recent (54) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.5k · MIT · Apr 2026</sub>

**TypeScript SDK for running LLMs, speech and audio models in the browser.**

BrowserAI is an npm package that loads and runs models client-side through WebGPU, with no server. It wraps MLC, Transformers.js, a Flare WASM engine for GGUF, and Demucs behind one API for text generation, JSON-schema output, speech recognition, text-to-speech and stem separation. Web Worker support and a built-in store for conversations and embeddings are included.

- **+** Single API across MLC, Transformers.js, Flare (GGUF via WASM) and Demucs engines
- **+** Inference runs fully in the browser, so no server infrastructure is needed
- **+** Covers text, JSON-schema output, Whisper STT, Kokoro TTS and Demucs stem separation
- **+** Public live demos for chat, voice chat and TTS
- **−** Requires a WebGPU browser (Chrome/Edge 113+); some models also need shader-f16
- **−** Model list is small, mostly 0.1B to 8B parameters
- **−** Flare GGUF support is limited to four small models
- **−** RAG, observability and security features are roadmap items, not shipped

<sub>GPU required · Needs WebGPU-capable browser · Models: MLC, Transformers.js, GGUF (Flare WASM), Demucs, Whisper · [Repo](https://github.com/sauravpanda/browserai) · [▶️ Demo ↗](https://chat.browserai.dev) · [📖 Docs ↗](https://docs.browserai.dev) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/browserai/)</sub>

<a name="openbiomed"></a>
### #&#8288;230 [openbiomed](https://github.com/pharmolix/openbiomed) <sub>score [21](../README.md#-how-we-rank "Score 21/100. Adoption: niche (5) · Freshness: recent (51) · Maintenance: weak (0) · Agent-ready: minimal (40) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.1k · MIT · May 2026</sub>

**Biomedical skill set and toolkit for drug discovery and protein work.**

OpenBioMed is a Python toolkit plus a collection of 45 Claude Code skills for biomedical research. The skills cover drug discovery, ADMET prediction, retrosynthesis, protein design, single-cell omics, and queries to PubChem, UniProt, ChEMBL, KEGG and STRING. It also ships 20+ deep-learning tools, including PharmolixFM, BioMedGPT-R1 and MutaPLM.

- **+** 45 task-specific skills across drug discovery, protein engineering, single-cell omics and database queries
- **+** Includes in-house models: PharmolixFM, BioMedGPT-R1, MutaPLM, CodeFP
- **+** Skill-creator and skill-router skills help add or find workflows
- **+** MIT license, with a hosted agent platform for trying workflows
- **−** Most skills are marked MVP; only a few are marked Refined
- **−** Skills are built around Claude Code, tying workflows to that agent
- **−** Many skills depend on third-party tools such as Boltz-2 and AiZynthFinder
- **−** No tagged release; some model weights are on Baidu or Google Drive

<sub>Docker · Needs Claude Code, PubChem, UniProt, ChEMBL, KEGG, STRING · Models: PharmolixFM, BioMedGPT-R1, BioMedGPT-Mol, MutaPLM, CodeFP · [Repo](https://github.com/pharmolix/openbiomed) · [▶️ Demo ↗](http://openbiomed.pharmolix.com) · [🌐 Site ↗](http://openbiomed.pharmolix.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/openbiomed/)</sub>

<a name="agentbench"></a>
### #&#8288;231 [agentbench](https://github.com/thudm/agentbench) <sub>score [19](../README.md#-how-we-rank "Score 19/100. Adoption: known (47) · Freshness: quiet (16) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.9k · Apache-2.0 · Feb 2026</sub>

**Benchmark suite for evaluating LLMs as agents across multi-turn environments.**

AgentBench evaluates LLMs acting as agents in environments such as OS, database, knowledge graph, house-holding and web shopping. The current branch is a function-calling version integrated with AgentRL, with Docker Compose deployment for five tasks (alfworld, dbbench, knowledgegraph, os_interaction, webshop). Older versions (v0.1, v0.2) cover eight environments and run via a Python controller, task workers and an assigner.

- **+** Covers 8 environments in the original version, including OS, DB, KG and web shopping
- **+** Docker Compose file starts controller, task workers, Redis and Freebase server together
- **+** Task workers are scalable per task and expose a controller-based task assignment flow
- **+** Extension guide documents how to add new tasks
- **−** Webshop needs about 16 GB RAM per worker; alfworld leaks memory and disk until restart
- **−** Knowledge graph task needs a separately downloaded Freebase dataset or an unstable online SPARQL service
- **−** Original version pins old dependencies such as numpy 1.23 and Python 3.9
- **−** Function-calling version supports only five of the original eight tasks

<sub>RAM ≥ 16 GB · no GPU · Needs Docker, Docker Compose, Redis 7+, MySQL 8, Freebase/Virtuoso data, Python 3.9 · Models: OpenAI API (gpt-3.5-turbo-0613 in quick start), function-calling LLMs · port 5000 · [Repo](https://github.com/thudm/agentbench) · [📖 Docs ↗](https://github.com/THUDM/AgentBench/blob/main/docs/Introduction_en.md) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/agentbench/)</sub>

<a name="baseai"></a>
### #&#8288;232 [baseai](https://github.com/commandcodeai/baseai) <sub>score [19](../README.md#-how-we-rank "Score 19/100. Adoption: niche (11) · Freshness: recent (52) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.3k · custom license · May 2026</sub>

**Archived TypeScript framework for local AI agent pipes with memory and tools.**

BaseAI is a TypeScript-first framework for defining AI agents as "pipes" with memory (RAG) and tools, run through a local dev server started with `npx baseai@latest dev`. Pipes are configured in code (model, parameters, system prompt) and called from an app via @baseai/core with streaming. The project is archived in favor of Langbase AI Primitives, which are exposed as APIs with TypeScript and Python SDKs.

- **+** Pipes, memory and tools live as plain TypeScript files in a `baseai` directory
- **+** Local dev server runs pipes and RAG without deploying
- **+** Provider keys supported for OpenAI, Anthropic, Google, Groq, Mistral, xAI and others
- **+** Streaming runner exposes connect, content, end and error events
- **−** Archived; authors recommend Langbase AI Primitives instead of this framework
- **−** TypeScript only; no Python or other language SDK in this project
- **−** Needs a Langbase API key, tying it to the Langbase service
- **−** No release published and license is not identified (NOASSERTION)

<sub>no GPU · Needs Node.js, Langbase API key, LLM provider API keys · Models: OpenAI, Anthropic, Cohere, Fireworks, Google · [Repo](https://github.com/commandcodeai/baseai) · [📖 Docs ↗](https://baseai.dev/docs) · [🌐 Site ↗](https://baseai.dev) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/baseai/)</sub>

<a name="graph-of-thoughts"></a>
### #&#8288;233 [graph-of-thoughts](https://github.com/spcl/graph-of-thoughts) <sub>score [18](../README.md#-how-we-rank "Score 18/100. Adoption: known (38) · Freshness: quiet (23) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.9k · custom license · Mar 2026</sub>

**Python framework that runs LLM reasoning as an executable graph of operations.**

Official implementation of the Graph of Thoughts paper (AAAI 2024). You model a problem as a Graph of Operations (Generate, Score, GroundTruth and others), and a Controller executes it with an LLM and writes an output graph as JSON. The same framework can express CoT and ToT style graphs, and the repo includes the paper's examples such as sorting and keyword counting.

- **+** Expresses CoT, ToT and GoT as graphs of operations in one framework
- **+** Includes the paper's examples (sorting, keyword counting) and results for replotting
- **+** Controller and Operations modules have their own documentation READMEs
- **+** Installable from PyPI with pip install graph_of_thoughts
- **−** Last release is 2023-09-26, so the PyPI package may lag the repo
- **−** Quick start only shows a ChatGPT backend with an OpenAI key in config.json
- **−** Prompter and parser classes must be written for each problem
- **−** License is not identified by GitHub (NOASSERTION)

<sub>no GPU · Needs Python 3.8+, LLM API access (OpenAI shown in quick start) · Models: OpenAI ChatGPT · [Repo](https://github.com/spcl/graph-of-thoughts) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/graph-of-thoughts/)</sub>

<a name="yeagerai-agent"></a>
### #&#8288;234 [yeagerai-agent](https://github.com/genlayerlabs/yeagerai-agent) <sub>score [18](../README.md#-how-we-rank "Score 18/100. Adoption: niche (1) · Freshness: recent (59) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 592 · MIT · Jun 2026</sub>

**Discontinued CLI for building LangChain agents and tools interactively.**

Yeager.ai Agent is a Python command-line tool, installed with pip, for creating and testing LangChain agents and tools interactively. It keeps session memory between runs and works with the LangChain ecosystem. The README marks the project as discontinued and points to genlayerlabs/subzeroclaw as its successor.

- **+** Installs with a single pip command and runs as an interactive CLI
- **+** Persists session memory across runs
- **+** Builds on LangChain, so agents and tools fit that ecosystem
- **−** Marked discontinued by the maintainers, with development moved to subzeroclaw
- **−** README says GPT-4 API access is required
- **−** Not tested on Windows, per the README
- **−** No tagged releases

<sub>no GPU · Needs OpenAI GPT-4 API, LangChain · Models: GPT-4 · [Repo](https://github.com/genlayerlabs/yeagerai-agent) · [📖 Docs ↗](https://yeagerai.gitbook.io/docs) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/yeagerai-agent/)</sub>

<a name="openroom"></a>
### #&#8288;235 [openroom](https://github.com/minimax-ai/openroom) <sub>score [17](../README.md#-how-we-rank "Score 17/100. Adoption: niche (10) · Freshness: slowing (34) · Maintenance: weak (0) · Agent-ready: minimal (40) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.3k · MIT · Mar 2026</sub>

**Browser-based desktop of apps that an LLM agent can operate.**

OpenRoom (README title: VibeApps) is a React and TypeScript web desktop with draggable windows and nine built-in apps, including Music, Chess, Email and Diary. An in-app chat agent, configured with your own LLM API key, operates these apps through a structured per-app Action system. Data is stored in IndexedDB with no backend, and a Claude Code `/vibe` workflow can generate new apps in the same format.

- **+** Runs fully in the browser; data stays in IndexedDB, no backend or accounts
- **+** Each app exposes typed actions the agent can call, with a documented app structure
- **+** Nine built-in apps, including Chess, Email, Music and Diary
- **+** `/vibe` workflow in Claude Code generates or modifies apps in six or four stages
- **−** Chat agent needs an external LLM API key; supported providers are not listed
- **−** App generation depends on Claude Code CLI, not the in-browser chat
- **−** No Docker image or release; run from source with Node 18+ and pnpm 9+
- **−** Built-in apps are demos; cloud storage mode is production-only and mocked in open source

<sub>no GPU · Needs Node.js 18+, pnpm 9+, LLM API key, Claude Code CLI (app generation) · port 3000 · [Repo](https://github.com/minimax-ai/openroom) · [🌐 Site ↗](https://www.openroom.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/openroom/)</sub>

<a name="miroflow"></a>
### #&#8288;236 [miroflow](https://github.com/miromindai/miroflow) <sub>score [16](../README.md#-how-we-rank "Score 16/100. Adoption: known (42) · Freshness: quiet (13) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.2k · Apache-2.0 · Jan 2026</sub>

**Python framework for multi-step web research agents with sub-agents and MCP tools.**

MiroFlow is a Python framework for building multi-step web research agents. It supports multi-turn conversations, hierarchical sub-agent orchestration, and tools implemented as MCP servers (audio transcription, Python, file reading, reasoning, Google search, VQA, E2B). It runs from the CLI with uv and uses OpenRouter by default. The README reports GAIA validation 82.4% and xBench-DeepSearch 72.0%, and links reproduction guides.

- **+** Reproduction guides for GAIA, HLE, BrowserComp, xBench-DeepSearch and FutureX results
- **+** Tools are MCP servers whose source is in the repo
- **+** Hierarchical sub-agents, with handling for rate-limited APIs and unstable networks
- **+** Quickstart needs only uv and an OpenRouter API key
- **−** No Docker or compose files; setup is uv on Linux or macOS only
- **−** No web UI in this repo; the Gradio demo is in the MiroThinker repo
- **−** No tagged releases; latest version named in the README is v0.3 (Sept 2025)
- **−** Benchmark figures are self-reported; some tools need extra keys such as search or E2B

<sub>GPU optional · Needs uv, Python 3.12+, OpenRouter API key, E2B, Google Search · Models: GPT, Claude, Gemini, Qwen, MiroThinker · [Repo](https://github.com/miromindai/miroflow) · [▶️ Demo ↗](https://dr.miromind.ai/) · [📖 Docs ↗](https://miromindai.github.io/MiroFlow/) · [🌐 Site ↗](https://miromind.ai/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/miroflow/)</sub>

<a name="deepagent"></a>
### #&#8288;237 [deepagent](https://github.com/ruc-nlpir/deepagent) <sub>score [14](../README.md#-how-we-rank "Score 14/100. Adoption: niche (6) · Freshness: slowing (40) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.1k · MIT · Apr 2026</sub>

**Research agent that finds and calls tools mid-reasoning, with memory folding.**

DeepAgent is the code for a WWW 2026 paper. A single reasoning model (QwQ, Qwen3) decides in one thought stream when to search a tool set, call a tool, or compress its history into episodic, working and tool memory. The repo runs benchmark scripts for ToolBench, API-Bank, TMDB, Spotify, ToolHop, ALFWorld, WebShop, GAIA and HLE, and has a vLLM-served model setup plus an RL method called ToolPO.

- **+** Tool retrieval over 16,000+ RapidAPIs happens inside the reasoning loop, not in a fixed pipeline
- **+** Memory folding compresses long histories into episodic, working and tool memory
- **+** Ships scripts and pre-processed data for nine benchmarks, with a built-in --eval flag
- **+** Works with any OpenAI-compatible endpoint, including vLLM-served Qwen3 4B to 235B
- **−** Research code driven by CLI and YAML config; no UI, packaging or deployment story
- **−** Needs several served models: reasoning, auxiliary, optional VQA, and a bge tool retriever
- **−** Deep research mode requires external Serper and Jina API keys
- **−** ToolBench data must be downloaded separately; the ToolBench demo used LLM-simulated API responses

<sub>Needs vLLM, Google Serper API, Jina Reader API, RapidAPI/ToolBench, bge-large-en-v1.5, conda · Models: QwQ-32B, DeepAgent-QwQ-32B, Qwen3-4B-Thinking, Qwen3-8B, Qwen3-30B-A3B-Thinking · [Repo](https://github.com/ruc-nlpir/deepagent) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/deepagent/)</sub>

<a name="autoprompt"></a>
### #&#8288;238 [autoprompt](https://github.com/eladlev/autoprompt) <sub>score [12](../README.md#-how-we-rank "Score 12/100. Adoption: known (40) · Freshness: quiet (0) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.0k · Apache-2.0 · Dec 2025</sub>

**Prompt optimizer that tunes prompts against synthetic edge-case benchmarks.**

AutoPrompt implements Intent-based Prompt Calibration. From an initial prompt and task description, it generates boundary-case samples, annotates them by human (Argilla) or LLM, scores the prompt, and has an LLM propose a revision. It has classification, generation (via a learned ranker prompt) and optimize-only modes on an existing CSV, with a USD or token budget cap.

- **+** Budget limit in USD or tokens; README says GPT-4 Turbo runs cost under $1
- **+** Optimize-only mode takes a CSV with text and annotation columns
- **+** Checkpoints let an interrupted optimization resume from a dump path
- **+** Optional Argilla human annotation and W&B progress tracking
- **−** Requires Python 3.10 or older
- **−** Argilla integration works only with V1, and Docker needs the v1.29.0 tag
- **−** Last release is March 2024; no Docker or compose files
- **−** Each iteration makes many long LLM calls, around a minute per step

<sub>no GPU · Needs OpenAI API key (GPT-4 recommended, GPT-3.5 default predictor), Argilla V1 (optional annotator), Weights & Biases (optional) · Models: OpenAI GPT-4, OpenAI GPT-3.5, other providers and open-source models via config · [Repo](https://github.com/eladlev/autoprompt) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/autoprompt/)</sub>

<a name="betalgo-openai"></a>
### #&#8288;239 [betalgo/openai](https://github.com/betalgo/openai) <sub>score [12](../README.md#-how-we-rank "Score 12/100. Adoption: known (40) · Freshness: quiet (1) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.0k · MIT · Dec 2025</sub>

**Community .NET client library for the OpenAI API.**

Betalgo.Ranul.OpenAI is a C# NuGet package that wraps OpenAI's HTTP API, including chat completions, images, function tools and the Realtime API. It can be constructed directly or registered through ASP.NET dependency injection with AddOpenAIService. The repo includes an OpenAI.Playground sample project, and a separate experimental Utilities package is published.

- **+** Dependency injection via AddOpenAIService, with options bound from secrets.json
- **+** Covers Realtime API, chat completions, images and function tool schemas
- **+** MIT license; OpenAI.Playground sample project for trying calls
- **+** Contracts project centralizes request/response models and enums
- **−** README admits not all methods are thoroughly tested or fully documented
- **−** Package ID and namespace changed from Betalgo.OpenAI to Betalgo.Ranul.OpenAI
- **−** Dropped .NET 6 and .NET 7 support in 9.0.0
- **−** Contracts migration is partial; image edit and variation still return legacy responses

<sub>no GPU · Needs OpenAI API key, .NET 9 · Models: OpenAI GPT-4o, OpenAI o1, OpenAI o3-mini · [Repo](https://github.com/betalgo/openai) · [📖 Docs ↗](https://github.com/betalgo/openai/wiki) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/betalgo-openai/)</sub>

<a name="sre"></a>
### #&#8288;240 [sre](https://github.com/smythos/sre) <sub>score [12](../README.md#-how-we-rank "Score 12/100. Adoption: niche (12) · Freshness: quiet (29) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.3k · MIT · Mar 2026</sub>

**TypeScript agent runtime and SDK with swappable LLM, storage and vector DB connectors.**

SmythOS SRE is a monorepo with a runtime (packages/core), a TypeScript SDK and a CLI for building agents in code or running .smyth workflow files exported from the SmythOS visual builder. Resources such as LLMs, storage, vector DBs, cache and vault sit behind one interface, so providers can be swapped without changing agent logic. Access to resources goes through a Candidate/ACL check.

- **+** Same API across providers: OpenAI, Anthropic, Bedrock, Groq; S3, GCS, Azure; Pinecone, Milvus
- **+** Loads and runs .smyth agents built in the visual studio, with stream and chat modes
- **+** Candidate/ACL access control on resource operations, plus Vault connectors for secrets
- **+** MIT license; scaffolding via `npm i -g @smythos/cli` then `sre create`
- **−** Vector DB connectors listed are only Pinecone, Milvus and an in-memory RAMVec
- **−** No tagged release; install is through npm packages
- **−** Visual builder is a separate repository, not part of this one
- **−** Claims such as 'battle-tested' and 'high performance' come with no benchmarks

<sub>no GPU · Needs Node.js, npm, Pinecone (optional), Redis (optional), S3 (optional) · Models: OpenAI, Anthropic, Google AI, AWS Bedrock, Groq · [Repo](https://github.com/smythos/sre) · [📖 Docs ↗](https://smythos.github.io/sre/sdk/) · [🌐 Site ↗](https://smythos.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/sre/)</sub>

<a name="kg-gen"></a>
### #&#8288;241 [kg-gen](https://github.com/stair-lab/kg-gen) <sub>score [9](../README.md#-how-we-rank "Score 9/100. Adoption: niche (11) · Freshness: slowing (35) · Maintenance: weak (17) · Agent-ready: none (0) (each out of 100, weighted). Penalty: no license. Click for how we rank.") · ⭐ 1.3k · no license · Mar 2026</sub>

**Python library that extracts knowledge graphs from text or chats using LLMs.**

kg-gen is a Python package that turns a string or a list of chat messages into a knowledge graph of entities, edges and relations. It calls models through LiteLLM and uses DSPy for structured output. It supports chunking large inputs, clustering similar entities and relations, merging graphs, and HTML visualization, and ships an MCP server (`kggen mcp`) for agent memory.

- **+** Works with any LiteLLM provider, including OpenAI, Anthropic, Gemini, Deepseek and local Ollama
- **+** Accepts plain strings or role-tagged message arrays, with chunk_size for large inputs
- **+** Entity and edge clustering, plus aggregate() to merge graphs from separate texts
- **+** Built-in visualize() HTML output; paper and MINE benchmark included
- **−** Extraction quality depends on the chosen model; every run needs LLM calls
- **−** No graph database integration or query layer described; output is in-memory graph objects
- **−** Chunking and clustering add model calls, so cost on large corpora is unclear
- **−** Last release (2025-11) predates the latest commit (2026-03)

<sub>GPU optional · Docker · Needs LiteLLM, DSPy · Models: OpenAI, Anthropic, Gemini, Deepseek, Ollama · [Repo](https://github.com/stair-lab/kg-gen) · [📖 Docs ↗](https://github.com/stair-lab/kg-gen/tree/main/mcp/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/kg-gen/)</sub>

<a name="webarena"></a>
### #&#8288;242 [webarena](https://github.com/web-arena-x/webarena) <sub>score [6](../README.md#-how-we-rank "Score 6/100. Adoption: niche (21) · Freshness: quiet (0) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.7k · Apache-2.0 · Nov 2025</sub>

**Self-hostable web environment and benchmark for evaluating browser-based agents.**

WebArena provides a Gym-style Playwright browser environment plus 812 test tasks run against self-hosted sites: shopping, shopping admin, a Reddit-like forum, GitLab, maps and Wikipedia. It includes baseline prompt-based agents, an evaluation harness and a run script. The README calls it the canonical implementation for reproducing the paper and recommends AgentLab/BrowserGym for new experiments.

- **+** 812 tasks across self-hosted sites, with per-task JSON configs and automated evaluation
- **+** Gym-like ScriptBrowserEnv API with accessibility-tree or HTML observations
- **+** Docker resources and a pre-installed Amazon Machine Image for hosting the sites
- **+** Leaderboard, execution traces and human trajectories available for comparison
- **−** README recommends AgentLab/BrowserGym over this repo for new experiments
- **−** Setup needs several separately hosted sites, auto-login cookies and a reset after each run
- **−** Last release is v0.2.0 from October 2023
- **−** Documented baseline run uses an OpenAI API key; other providers not documented

<sub>Needs Playwright, OpenAI API key, Self-hosted WebArena websites, Python 3.10 · Models: OpenAI GPT models (gpt-3.5-turbo in example) · [Repo](https://github.com/web-arena-x/webarena) · [🌐 Site ↗](https://webarena.dev/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/webarena/)</sub>

<a name="gptswarm"></a>
### #&#8288;243 [gptswarm](https://github.com/metauto-ai/gptswarm) <sub>score [6](../README.md#-how-we-rank "Score 6/100. Adoption: niche (4) · Freshness: quiet (15) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.1k · MIT · Feb 2026</sub>

**Python library that builds LLM agents as graphs and optimizes their connections.**

GPTSwarm is a Python library from an ICML 2024 paper (Language Agents as Optimizable Graphs). Agents are graph nodes, and an optimizer updates inter-agent edge probabilities against a benchmark score, pruning or creating connections. It has modules for environments, graphs, LLM backends with cost tracking, index-based memory and optimizers, and installs via pip or poetry.

- **+** Edge optimization prunes or creates inter-agent connections against a benchmark score
- **+** Backed by a peer-reviewed ICML 2024 paper, with an experiments directory
- **+** Colab notebooks cover a minimal swarm and a custom agent
- **+** Local inference through LM Studio via model_name='lmstudio'
- **−** No tagged releases, although pip install gptswarm is documented
- **−** README names OpenAI as the only hosted LLM backend
- **−** Local models need the LM Studio desktop app (Mac or Windows)
- **−** Web search tools need a separate Bing, Google or SearchAPI key

<sub>Needs OpenAI API key, Bing, Google or SearchAPI key (web search), LM Studio (optional, local models), Poetry, Python 3.10 · Models: OpenAI, LM Studio (local models) · [Repo](https://github.com/metauto-ai/gptswarm) · [▶️ Demo ↗](https://colab.research.google.com/github/metauto-ai/GPTSwarm/blob/main/notebooks/demo_swarm.ipynb) · [🌐 Site ↗](https://gptswarm.org) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/gptswarm/)</sub>

<a name="webthinker"></a>
### #&#8288;244 [webthinker](https://github.com/ruc-nlpir/webthinker) <sub>score [5](../README.md#-how-we-rank "Score 5/100. Adoption: niche (16) · Freshness: quiet (0) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.5k · MIT · Dec 2025</sub>

**Deep research agent where a reasoning model searches, browses and drafts reports.**

WebThinker lets a large reasoning model such as QwQ-32B run web searches, click through pages and draft report sections inside its own thinking process, instead of following a fixed RAG pipeline. It runs against vLLM-served main and auxiliary models, with Serper or Bing for search. Scripts cover single questions, report generation, benchmark runs and a Streamlit demo. Fine-tuned 7B, 14B and 32B models are on Hugging Face.

- **+** Model itself triggers search, page navigation and report edits during one generation
- **+** Report mode gives the model draft, check and edit tools for sections
- **+** Includes benchmark and evaluation scripts for GAIA, GPQA, WebWalkerQA and HLE
- **+** Fine-tuned WebThinker-R1 7B, 14B, 32B and QwQ-32B checkpoints on Hugging Face
- **−** Research code run through CLI scripts; no packaged server or Docker setup
- **−** Needs two served models (reasoning plus auxiliary) and a search API key
- **−** Demo requires manual edits to demo/settings.py
- **−** Bing Search API retires in August 2025, leaving Serper as the practical option

<sub>GPU required · Needs vLLM, Google Serper API or Bing Search API, Crawl4AI (recommended), Streamlit (demo) · Models: QwQ-32B, Qwen2.5-32B-Instruct, WebThinker-R1-7B/14B/32B, OpenAI-compatible APIs · [Repo](https://github.com/ruc-nlpir/webthinker) · [🌐 Site ↗](https://foremost-beechnut-8ed.notion.site/WebThinker-Empowering-Large-Reasoning-Models-with-Deep-Research-Capability-d13158a27d924a4b9df7f9ab94066b64) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/webthinker/)</sub>

<a name="fastagency"></a>
### #&#8288;245 [fastagency](https://github.com/ag2ai/fastagency) <sub>score [4](../README.md#-how-we-rank "Score 4/100. Adoption: niche (1) · Freshness: quiet (13) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 548 · Apache-2.0 · Dec 2025</sub>

**Deploys AG2 multi-agent workflows as Mesop web apps, FastAPI services or NATS workers.**

FastAgency wraps workflows written with AG2 (formerly AutoGen) so the same code runs under a console UI or a Mesop web chat UI. For production it serves workflows through a FastAPI REST adapter or a NATS.io message broker via FastStream. A Cookiecutter template generates the project, devcontainer, Docker scripts and Fly.io deploy via GitHub Actions.

- **+** Same workflow code runs under ConsoleUI, MesopUI, FastAPI or NATS adapters
- **+** Imports OpenAPI specs to give agents access to external APIs
- **+** Tester class for running workflow tests in CI
- **+** Cookiecutter template includes Docker scripts and Fly.io GitHub Actions deploy
- **−** AG2 is the only supported runtime; other frameworks are only planned
- **−** Only two UIs supported: console and Mesop
- **−** Docs examples assume an OpenAI API key by default
- **−** No visual workflow builder; workflows are written in Python

<sub>no GPU · Needs AG2 (autogen), OpenAI API key, NATS.io (optional), FastAPI, Mesop, Fly.io (optional) · Models: OpenAI (gpt-4o-mini in example), LLMs supported by AG2 · port 8000 · [Repo](https://github.com/ag2ai/fastagency) · [📖 Docs ↗](https://fastagency.ai/latest/) · [🌐 Site ↗](https://fastagency.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/fastagency/)</sub>

<a name="search-o1"></a>
### #&#8288;246 [search-o1](https://github.com/ruc-nlpir/search-o1) <sub>score [3](../README.md#-how-we-rank "Score 3/100. Adoption: niche (9) · Freshness: quiet (0) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.3k · MIT · Nov 2025</sub>

**Research code for reasoning models that search the web mid-reasoning.**

Search-o1 is the code for an EMNLP 2025 paper that lets a large reasoning model issue search queries during its chain of thought. Retrieved pages are condensed by a Reason-in-Documents step before being fed back into the reasoning. The repo has Python scripts for direct generation, naive RAG, agentic RAG and Search-o1, with evaluation on GPQA, MATH500, AIME, LiveCodeBench and multi-hop QA sets.

- **+** Includes baseline scripts (direct, naive RAG, agentic RAG) alongside Search-o1 for comparison
- **+** Batch generation with interleaved search across many sequences at once
- **+** Preprocessing notebook covers GPQA, MATH, AIME, LiveCodeBench, NQ, HotpotQA and others
- **+** MIT license with a peer-reviewed paper behind the method
- **−** Research scripts, not a packaged library or service; custom tasks need edits to several scripts
- **−** Requires Bing Search and Jina API keys for retrieval
- **−** Models are not trained for search, so a backoff to direct generation is needed
- **−** README to-do items (more backbones, tools, training) remain unchecked

<sub>Needs Bing Search API, Jina API, conda, Python 3.9+ · Models: Local reasoning models loaded from a model path · [Repo](https://github.com/ruc-nlpir/search-o1) · [🌐 Site ↗](https://search-o1.github.io/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/search-o1/)</sub>

<a name="labclaw"></a>
### #&#8288;247 [labclaw](https://github.com/wu-yc/labclaw) <sub>score [0](../README.md#-how-we-rank "Score 0/100. Adoption: niche (4) · Freshness: slowing (31) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Penalty: no license. Click for how we rank.") · ⭐ 1.1k · no license · Mar 2026</sub>

**Library of 240 biomedical SKILL.md files for OpenClaw agents.**

LabClaw is a collection of SKILL.md files that tell an OpenClaw-compatible agent when and how to use tools for biology, drug discovery, medicine, literature search and scientific plotting. Skills are grouped into bio, vision, pharma, med, general, literature and visualization folders, and many wrap libraries such as scanpy, RDKit and PyDESeq2 or ToolUniverse workflows. It is not runnable software; you install the whole set or copy individual skill folders.

- **+** Modular: copy only the skill folders relevant to your workflow
- **+** Broad domain coverage: single-cell, docking, clinical trials, literature, figures
- **+** Install by sending one message to OpenClaw with the repo URL
- **+** Skills reference named tools (scanpy, rdkit, diffdock, pydeseq2), so behavior is inspectable
- **−** Requires OpenClaw as the runtime; no standalone use
- **−** Skills are instructions only; the underlying tools and APIs must be set up separately
- **−** README counts conflict (bio listed as 86 in the table, 66 in the catalog)
- **−** No tagged releases, so skill versions are not pinned

<sub>Needs OpenClaw · [Repo](https://github.com/wu-yc/labclaw) · [🌐 Site ↗](https://labclaw-ai.github.io/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/labclaw/)</sub>

<sub>Written from each project README and checked facts; see [how this works](../README.md#-how-this-works). Wrong? [Tell us](https://github.com/archestack/best-of-ai/issues/new/choose).</sub>
