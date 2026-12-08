# 📚 RAG, knowledge and search reviews · Best of Open-Source AI

Document Q&A, knowledge bases and private search over your own files and the web, with queries kept on your host. Back to the [leaderboard](../README.md#-rag-knowledge-and-search).

<sub>🌐 Also on the web: [RAG, knowledge and search on archestack.com](https://archestack.com/best-of-ai/rag-knowledge/), each project on its own page.</sub>

<a name="lightrag"></a>
### 🥇 [LightRAG](https://github.com/hkuds/lightrag) <sub>score [94](../README.md#-how-we-rank "Score 94/100. Adoption: widely used (96) · Freshness: active (100) · Maintenance: healthy (95) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 41k · MIT · Dec 2026</sub>

**Graph-based RAG framework with a REST server and WebUI.**

LightRAG indexes documents into both a knowledge graph and vector embeddings, then answers queries with dual-level retrieval over entities and concepts. It ships as a Python library and as lightrag-server, which provides a REST API and a WebUI for inserting, querying and visualizing the graph. Storage defaults to local files, with PostgreSQL, Neo4j, MongoDB and OpenSearch as options.

- **+** Runs with local file storage by default; no database required
- **+** Pluggable backends: PostgreSQL, Neo4j, MongoDB, OpenSearch, any OpenAI-compatible LLM
- **+** Optional reranker, citations, document deletion with KG regeneration, RAGAS and Langfuse
- **+** Separate LLM settings for extraction, query, keywords and VLM roles
- **−** Entity extraction makes one LLM call per chunk, raising indexing time and cost
- **−** Server binds 0.0.0.0 with authentication off by default
- **−** Changing the embedding model requires re-indexing every document
- **−** Source install needs bun to build the WebUI; PyPI package avoids this

<sub>no GPU · Docker + Compose · Needs OpenAI-compatible LLM and embedding API, Optional: PostgreSQL, Neo4j, MongoDB, OpenSearch, Milvus, Optional: MinerU or Docling for multimodal parsing · Models: OpenAI-compatible APIs, Open-source LLMs such as Qwen3-30B-A3B · port 9621 · [Repo](https://github.com/hkuds/lightrag) · [📖 Docs ↗](https://github.com/HKUDS/LightRAG/blob/main/docs/ExploreLightRAG.md) · [🌐 Site ↗](https://github.com/HKUDS/LightRAG) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/lightrag/)</sub>

<a name="open-notebook"></a>
### 🥈 [Open Notebook](https://github.com/lfnovo/open-notebook) <sub>score [93](../README.md#-how-we-rank "Score 93/100. Adoption: widely used (96) · Freshness: active (100) · Maintenance: healthy (90) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 43k · MIT · Dec 2026</sub>

**Self-hosted NotebookLM alternative for research notebooks, chat, and podcasts.**

Open Notebook organizes PDFs, videos, audio, web pages and Office docs into notebooks, with full-text and vector search, cited chat, notes and custom transformations. It also generates podcasts with 1-4 speakers. It runs as a Next.js UI plus FastAPI backend on SurrealDB, and connects to 20+ providers or local servers such as Ollama and LM Studio.

- **+** 20+ providers plus Ollama and OpenAI-compatible servers, configured in the UI
- **+** Podcast generation with 1-4 speakers and custom episode profiles
- **+** Full REST API on port 5055 and MCP integration docs
- **+** Answers cite the sources, notes and insights they used
- **−** No password by default; UI and API bind to all interfaces
- **−** Multi-user support is only a direction under consideration, not shipped
- **−** Needs a separate SurrealDB container alongside the app
- **−** Anthropic and Groq lack embedding models, so a second provider is required

<sub>GPU optional · Docker + Compose · Needs SurrealDB, Docker Compose, LLM provider API key or Ollama · Models: OpenAI, Anthropic, Google, Mistral, Groq · port 8502 · README: alternative to NotebookLM · [Repo](https://github.com/lfnovo/open-notebook) · [🌐 Site ↗](https://www.open-notebook.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/open-notebook/)</sub>

<a name="maxkb"></a>
### 🥉 [MaxKB](https://github.com/1panel-dev/maxkb) <sub>score [92](../README.md#-how-we-rank "Score 92/100. Adoption: widely used (89) · Freshness: active (100) · Maintenance: healthy (94) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 23k · GPL-3.0 · Dec 2026</sub>

**Enterprise knowledge-base agent platform with RAG, workflows and MCP tools.**

MaxKB runs as one Docker container (port 8080, state in one volume) with a RAG pipeline that uploads or crawls documents, a workflow engine with function library and MCP tool use, and zero-code embedding into other systems. It works with private models (DeepSeek, Llama, Qwen) and public APIs (OpenAI, Claude, Gemini, MiniMax) and handles text, image, audio and video. Built on Django, LangChain and PostgreSQL.

- **+** Single docker run with all data under one mounted volume
- **+** Workflow engine with function library and MCP tool calling
- **+** Crawls online documents into the knowledge base automatically
- **+** Multimodal input and output: text, image, audio, video
- **−** GPL-3.0 limits bundling into proprietary products
- **−** Ships with default admin password MaxKB@123..
- **−** README gives no hardware guidance or provider configuration detail
- **−** Detailed docs are on maxkb.cn, partly in Chinese

<sub>no GPU · Models: OpenAI, Claude, Gemini, MiniMax, DeepSeek, Llama, Qwen as private models · port 8080 · [Repo](https://github.com/1panel-dev/maxkb) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/maxkb/)</sub>

<a name="surfsense"></a>
### #&#8288;4 [SurfSense](https://github.com/modsetter/surfsense) <sub>score [92](../README.md#-how-we-rank "Score 92/100. Adoption: widely used (84) · Freshness: active (100) · Maintenance: healthy (94) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 17k · Apache-2.0 · Nov 2026</sub>

**Desktop NotebookLM-style agent that researches and edits local documents.**

SurfSense is a desktop app for Windows, macOS (Apple Silicon) and Linux that answers questions over your files with citations and can also create, edit and convert PDF, Word, Excel and PowerPoint documents. The index stays on disk and there is no account. You choose the model: any OpenAI-compatible API or a local one. Edits always produce a new copy.

- **+** Index stays on your disk; no account required
- **+** Edits PDF, Word and Excel files as copies, never altering originals
- **+** Transcribes audio locally and reads scanned pages via OCR
- **+** Works with any OpenAI-compatible API or a local model
- **−** Built-in plugins (Google Search, Web Crawl, etc.) need a SurfSense license; trial is 30 days
- **−** Word and PowerPoint to PDF needs LibreOffice, not included in the installer
- **−** Image generation needs a model you configure; none is chosen by default
- **−** Hosted web app is being sunset; only the desktop app remains

<sub>GPU optional · Docker + Compose · Needs LibreOffice (optional, for Office conversion) · Models: OpenAI-compatible APIs, local models · README: alternative to NotebookLM · [Repo](https://github.com/modsetter/surfsense) · [🌐 Site ↗](https://www.surfsense.com/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/surfsense/)</sub>

<a name="ragflow"></a>
### #&#8288;5 [RAGFlow](https://github.com/infiniflow/ragflow) <sub>score [90](../README.md#-how-we-rank "Score 90/100. Adoption: widely used (99) · Freshness: active (100) · Maintenance: healthy (91) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 95k · Apache-2.0 · Dec 2026</sub>

**RAG engine with document parsing, agentic retrieval and citations.**

RAGFlow ingests Word, PowerPoint, Excel, PDFs, scans, images and web pages, chunks them with selectable templates, and answers questions with traceable citations. It adds multi-step agentic retrieval with Low to Ultra thinking modes and knowledge compilation into wikis, graphs and mind maps. It runs as Go services (Admin, Ingestor, Syncer, API) with a React web UI, deployed through Docker Compose.

- **+** Template-based chunking with visualization so humans can inspect and edit chunks
- **+** Citations trace answers back to source chunks
- **+** Agentic retrieval with four thinking modes for multi-step questions
- **+** Handles scanned files, Office formats and PDFs; DeepDoc runs on CPU
- **−** Many services to run: MySQL, MinIO, NATS, Kvrocks and a document engine
- **−** Recommended start is 4 cores, 16 GB RAM and 50 GB disk
- **−** macOS is not currently supported for the Docker image
- **−** Source build needs Go 1.27, Clang 20, CMake 4 and native libraries

<sub>RAM ≥ 16 GB · no GPU · Docker + Compose · Needs Docker, MySQL, MinIO, NATS, Kvrocks, Elasticsearch or Infinity · Models: Configurable LLM, embedding and reranker models via provider page · port 80 · [Repo](https://github.com/infiniflow/ragflow) · [▶️ Demo ↗](https://cloud.ragflow.io) · [📖 Docs ↗](https://ragflow.io/docs/dev/) · [🌐 Site ↗](https://ragflow.io/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/ragflow/)</sub>

<a name="deeptutor"></a>
### #&#8288;6 [deeptutor](https://github.com/hkuds/deeptutor) <sub>score [89](../README.md#-how-we-rank "Score 89/100. Adoption: widely used (98) · Freshness: active (100) · Maintenance: healthy (89) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 66k · Apache-2.0 · Dec 2026</sub>

**Tutoring workspace with knowledge bases, guided learning, memory and quizzes.**

DeepTutor is a Python tutoring application that builds a learning workspace around your documents. It offers knowledge bases with several retrieval engines (LightRAG, PageIndex, GraphRAG, FAISS), guided learning with mastery gates, quizzes, generated books and deep research. It also has layered memory, Partner agents reachable over IM channels, MCP services and a CLI. It runs from source, Docker Compose, or desktop installers for macOS and Windows.

- **+** Multiple retrieval backends (LightRAG, PageIndex, GraphRAG, FAISS) and several document parsing engines
- **+** Learning features beyond chat: mastery paths, question bank, quizzes, Anki and calendar export
- **+** Multi-user accounts with per-user isolation; Docker Compose and desktop installers available
- **+** Active releases, latest v1.7.2 on 2026-11-06
- **−** Very large feature surface; many settings to configure before it is useful
- **−** Fast release cadence, including a breaking front/back-end refactor in v1.6.3
- **−** Needs an external LLM and embedding provider; hardware sizing is not documented
- **−** Recent release notes describe desktop builds as previews

<sub>Docker + Compose · Needs LLM provider or local model endpoint, Embedding model provider · Models: OpenAI-compatible providers, Anthropic, Gemini, OpenAI Codex OAuth, NVIDIA NIM · [Repo](https://github.com/hkuds/deeptutor) · [📖 Docs ↗](https://deeptutor.info) · [🌐 Site ↗](https://deeptutor.info) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/deeptutor/)</sub>

<a name="morphic"></a>
### #&#8288;7 [Morphic](https://github.com/miurla/morphic) <sub>score [89](../README.md#-how-we-rank "Score 89/100. Adoption: popular (74) · Freshness: active (100) · Maintenance: healthy (99) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 9.4k · Apache-2.0 · Dec 2026</sub>

**AI answer engine with cited search results and generative UI components.**

Morphic is a Next.js (TypeScript) AI search app that answers queries with cited sources and renders results as inline components streamed from a JSON spec. It supports OpenAI, Anthropic, Google, Ollama, Vercel AI Gateway and OpenAI-compatible models, with Tavily, SearXNG, Brave or Exa for search. Chat history lives in PostgreSQL, and Docker Compose bundles Postgres, Redis and SearXNG.

- **+** Docker Compose bundles SearXNG, so no search API key is required
- **+** Many model providers, including local Ollama and OpenAI-compatible endpoints
- **+** Four search backends: Tavily, SearXNG, Brave, Exa
- **+** Built-in accounts via Better Auth or Supabase Auth, plus guest mode and shareable result URLs
- **−** Compose stack needs PostgreSQL, Redis and SearXNG alongside the app
- **−** Needs at least one model provider API key or a local Ollama setup
- **−** Local development requires Bun; RAM and GPU requirements are not stated
- **−** Chat history, auth and file upload need extra configuration beyond the quick start

<sub>no GPU · Docker + Compose · Needs PostgreSQL, Redis, SearXNG, Tavily, Brave, Exa, Supabase · Models: OpenAI, Anthropic, Google, Ollama, Vercel AI Gateway · port 3000 · [Repo](https://github.com/miurla/morphic) · [📖 Docs ↗](https://github.com/miurla/morphic/blob/main/docs/CONFIGURATION.md) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/morphic/)</sub>

<a name="quivr"></a>
### #&#8288;8 [quivr](https://github.com/the-vibe-company/quivr) <sub>score [87](../README.md#-how-we-rank "Score 87/100. Adoption: widely used (95) · Freshness: active (100) · Maintenance: healthy (81) · Agent-ready: minimal (45) (each out of 100, weighted). Click for how we rank.") · ⭐ 40k · MIT · Dec 2026</sub>

**Headless engine that stores, searches and alerts on incoming documents.**

Quivr 2 is a Go service that ingests documents (articles, emails, posts, PDFs) sent to its HTTP API or pulled from RSS, Microsoft 365 mailboxes and X lists. It keeps every version in PostgreSQL and object storage, offers keyword and semantic search with passage-level citations, and matches new documents against saved alerts, delivered by read API or signed webhooks. It has no UI of its own; `quivr mcp` exposes search to agents.

- **+** Keeps every document version; withdrawn documents leave search at once and alerts are told
- **+** Results cite the exact passage, document and version
- **+** Formats, sources, embeddings, ranking and alerts are HTTP plugins in any language
- **+** /v0 API stays compatible across 2.x releases
- **−** No user interface; the web demo is a separate app on the public API
- **−** Local setup needs Docker Compose v2, Go, Python 3.12, jq and about 1 GB download
- **−** Not a document chat tool; the application layer is yours to build
- **−** Local dev stack supports only Linux x86_64 and Apple Silicon Macs

<sub>Docker + Compose · Needs PostgreSQL, Object storage, Docker Compose · Models: Pluggable embedding models · [Repo](https://github.com/the-vibe-company/quivr) · [📖 Docs ↗](https://docs.quivr.thevibecompany.co) · [🌐 Site ↗](https://www.thevibecompany.co) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/quivr/)</sub>

<a name="gpt-researcher"></a>
### #&#8288;9 [GPT Researcher](https://github.com/assafelovic/gpt-researcher) <sub>score [86](../README.md#-how-we-rank "Score 86/100. Adoption: widely used (92) · Freshness: active (100) · Maintenance: healthy (97) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 31k · Apache-2.0 · Nov 2026</sub>

**Research agent that writes cited reports from web and local documents.**

GPT Researcher uses a planner agent to split a query into research questions, then execution agents scrape sources in parallel and a publisher assembles a cited report. It runs as a FastAPI server with a static or Next.js frontend, as a pip package, or as a LangGraph/AG2 multi-agent workflow. It can also research local files and connect to MCP data sources.

- **+** Works on web sources and local PDF, Word, Excel, CSV, PowerPoint and Markdown files
- **+** Usable as a web app, a pip package, or a Claude skill
- **+** Recursive deep research mode with configurable depth and breadth, about $0.4 per run
- **+** Context filter falls back to local BM25 keyword ranking when no key is set
- **−** Needs an LLM API key and a search key such as Tavily; no offline setup documented
- **−** Default context filter (Jev) is a hosted service requiring TYPESAFE_API_KEY
- **−** Deep research takes about 5 minutes per run
- **−** Non-Docker install requires Python 3.12 or later

<sub>no GPU · Docker + Compose · Needs OpenAI API key, Tavily API key, TypeSafe API key (optional, Jev filter), Google API key (optional, image generation), LangSmith (optional) · Models: OpenAI, OpenAI-compatible APIs via OPENAI_BASE_URL, Google Gemini · port 8000 · [Repo](https://github.com/assafelovic/gpt-researcher) · [📖 Docs ↗](https://docs.gptr.dev) · [🌐 Site ↗](https://gptr.dev) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/gpt-researcher/)</sub>

<a name="rag-anything"></a>
### #&#8288;10 [rag-anything](https://github.com/hkuds/rag-anything) <sub>score [86](../README.md#-how-we-rank "Score 86/100. Adoption: widely used (90) · Freshness: active (100) · Maintenance: healthy (97) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 26k · MIT · Dec 2026</sub>

**Python library for RAG over PDFs, Office files, images, tables and equations.**

RAG-Anything is a Python framework built on LightRAG. It parses mixed-content documents with MinerU (or Docling), analyzes images, tables and equations with dedicated processors, and indexes them in a multimodal knowledge graph. Queries combine vector search with graph traversal, and a VLM-enhanced mode can pass document images to a vision model.

- **+** Indexes images, tables and LaTeX equations as graph entities, not just text chunks
- **+** Parses PDF, DOC/DOCX, PPT/PPTX, XLS/XLSX and images; accepts pre-parsed content lists
- **+** Hybrid retrieval combines vector similarity with knowledge graph traversal
- **+** Installs from PyPI, with optional extras for image and text formats
- **−** Default MinerU parser needs MinerU 3.x and Python 3.10-3.13; MinerU 4.x is unsupported
- **−** Office documents require a separate LibreOffice installation
- **−** Library only; README shows no bundled web UI or user accounts
- **−** LLM, vision and embedding models must be configured by the user

<sub>Docker + Compose · Needs MinerU 3.x, LibreOffice (Office files), LightRAG, Docling (optional, for Python 3.14) · Models: User-supplied LLM function, Vision language models, Embedding models · [Repo](https://github.com/hkuds/rag-anything) · [🌐 Site ↗](https://github.com/HKUDS/RAG-Anything) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/rag-anything/)</sub>

<a name="wrenai"></a>
### #&#8288;11 [wrenai](https://github.com/canner/wrenai) <sub>score [86](../README.md#-how-we-rank "Score 86/100. Adoption: widely used (85) · Freshness: active (100) · Maintenance: healthy (93) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 18k · custom license · Dec 2026</sub>

**Semantic layer and context engine that lets agents write governed SQL.**

WrenAI is a CLI and Python SDK (pip install wrenai) that gives agents such as Claude Code, Cursor and LangChain a semantic layer written in MDL, plus Git-versioned YAML and Markdown context. Agents generate SQL planned against that layer, validated by dry-plan, and run on an Apache DataFusion engine across 22+ data sources. The earlier Docker chat-style GenBI app is archived on a legacy branch.

- **+** Business definitions are YAML and Markdown in Git, reviewable as pull-request diffs
- **+** Dry-plan validation, row limits and structured errors constrain agent-written SQL
- **+** Connects 22+ sources, including BigQuery, Snowflake, PostgreSQL, ClickHouse and DuckDB
- **+** Ships LangChain and Pydantic AI SDKs, an MCP server and agent skills
- **−** GenBI UI, dashboards, row/column security and user groups are commercial only
- **−** Docker chat BI app moved to legacy/v1 with no new features or security fixes
- **−** Needs an external agent or LLM client; it is not a standalone chat UI
- **−** Detected license is NOASSERTION, though the README states Apache 2.0

<sub>Needs Python (pip), A supported data source such as Postgres, BigQuery or Snowflake, An AI agent such as Claude Code or Cursor · Models: Agent-agnostic: Claude Code, Cursor, Cline, Codex, MCP clients, LangChain · [Repo](https://github.com/canner/wrenai) · [📖 Docs ↗](https://docs.getwren.ai) · [🌐 Site ↗](https://getwren.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/wrenai/)</sub>

<a name="docsgpt"></a>
### #&#8288;12 [docsgpt](https://github.com/arc53/docsgpt) <sub>score [85](../README.md#-how-we-rank "Score 85/100. Adoption: widely used (85) · Freshness: active (100) · Maintenance: healthy (88) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 18k · MIT · Dec 2026</sub>

**Document-grounded AI agents and visual workflows with cited answers.**

DocsGPT ingests PDFs, Office files, web pages and synced sources such as Google Drive, Confluence, GitHub and S3, then builds agents that answer with citations. Agents can be chained in a drag-and-drop workflow builder and exposed through a chat widget, an OpenAI-compatible API or an MCP server. The backend is Python with Postgres, Redis and a Celery worker, and it works with cloud or local models.

- **+** Answers cite source documents; connectors keep Drive, SharePoint, Confluence, GitHub and S3 in sync
- **+** Embeds via script-tag widget, React package, OpenAI-compatible /v1 API or MCP server
- **+** SSO (OIDC, SCIM), roles, audit log and usage quotas are included under MIT
- **+** Supports FAISS, pgvector, Elasticsearch, Qdrant, Milvus or MongoDB as vector store
- **−** Full stack needs API, worker, Postgres and Redis, heavier than a single-binary tool
- **−** One-command installer pipes a script from curl to bash and requires Docker
- **−** Broad scope (agents, workflows, connectors, guardrails) means more to configure and secure

<sub>GPU optional · Docker + Compose · Needs Docker, PostgreSQL, Redis, Vector store (FAISS, pgvector, Elasticsearch, Qdrant, Milvus or MongoDB) · Models: OpenAI, Anthropic, Google, Groq, OpenRouter · port 7091 · [Repo](https://github.com/arc53/docsgpt) · [▶️ Demo ↗](https://app.docsgpt.cloud/) · [📖 Docs ↗](https://docs.docsgpt.cloud/) · [🌐 Site ↗](https://www.docsgpt.cloud) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/docsgpt/)</sub>

<a name="local-deep-research"></a>
### #&#8288;13 [Local Deep Research](https://github.com/learningcircuit/local-deep-research) <sub>score [85](../README.md#-how-we-rank "Score 85/100. Adoption: popular (75) · Freshness: active (100) · Maintenance: healthy (80) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 9.8k · MIT · Dec 2026</sub>

**Agentic deep-research tool that writes cited reports from web, academic and local sources.**

Local Deep Research runs multi-step research on a question using an LLM (Ollama or any OpenAI-compatible endpoint) and search engines such as SearXNG, arXiv and PubMed, then produces a report with citations. Sources can be downloaded into an encrypted per-user library that is indexed and searched in later runs. It ships a Flask web UI on port 5000 and a per-run egress scope setting to limit where traffic goes.

- **+** Per-user SQLCipher (AES-256) databases, with API keys stored inside the user's own database
- **+** LangGraph agent strategy; README reports ~95% SimpleQA (n=500) on a single RTX 3090 with Qwen3.6-27B
- **+** Searches web, academic engines (arXiv, PubMed, Semantic Scholar) and your own indexed library together
- **+** Egress scopes (Private only, Strict, etc.) and signed Docker images with SBOMs
- **−** Needs separate LLM backend and SearXNG running; a full setup is three services
- **−** Egress scope is a guard rail only; a local proxy to a hosted model can still send prompts out
- **−** Local SearXNG counts as public, so it is unavailable under Private only scope
- **−** Requires an AVX-capable x86-64 CPU; older CPUs crash with Illegal instruction

<sub>GPU optional · Docker + Compose · Needs Ollama or OpenAI-compatible LLM endpoint, SearXNG, SQLCipher · Models: Ollama, OpenAI-compatible endpoints · port 5000 · [Repo](https://github.com/learningcircuit/local-deep-research) · [📖 Docs ↗](https://github.com/LearningCircuit/local-deep-research/blob/main/docs/installation.md) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/local-deep-research/)</sub>

<a name="weknora"></a>
### #&#8288;14 [WeKnora](https://github.com/tencent/weknora) <sub>score [84](../README.md#-how-we-rank "Score 84/100. Adoption: widely used (94) · Freshness: active (100) · Maintenance: healthy (87) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 39k · custom license · Dec 2026</sub>

**Document Q&A, agent and wiki framework for team knowledge bases.**

WeKnora is a Go knowledge framework from Tencent that ingests documents (PDF, Word, images, Excel, XMind) and answers questions over them with hybrid retrieval and citations. The same knowledge bases also feed a tool-using agent with sandboxed skills, MCP tools and long-term memory, plus a generated wiki. It deploys via Docker Compose, Helm, or a Lite single binary with SQLite.

- **+** Syncs from Feishu, Confluence, GitLab, Notion, Yuque, DingTalk, Seafile and RSS
- **+** Multi-workspace RBAC with audit log, scoped API keys and Langfuse tracing
- **+** Built-in MCP server exposes knowledge bases to Cursor, Claude and other tools
- **+** Lite single-binary mode uses SQLite and needs no external services
- **−** Full stack is multi-service; Neo4j, MinIO and Langfuse are optional compose profiles
- **−** Desktop app has no published installer; must be built from source
- **−** Detected license is NOASSERTION while README badge says MIT; verify before use
- **−** Releases carry breaking changes; upgrades need backups and reading notes

<sub>GPU optional · Docker + Compose · Needs Docker, Docker Compose, Ollama (optional), Neo4j (optional), MinIO (optional), Langfuse (optional) · Models: OpenAI, DeepSeek, Qwen, Zhipu, Hunyuan · port 80 · [Repo](https://github.com/tencent/weknora) · [📖 Docs ↗](https://weknora.weixin.qq.com/docs/) · [🌐 Site ↗](https://weknora.weixin.qq.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/weknora/)</sub>

<a name="txtai"></a>
### #&#8288;15 [txtai](https://github.com/neuml/txtai) <sub>score [84](../README.md#-how-we-rank "Score 84/100. Adoption: widely used (81) · Freshness: active (100) · Maintenance: healthy (99) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 14k · Apache-2.0 · Dec 2026</sub>

**Python embeddings database with pipelines, workflows and agents for search and RAG.**

txtai is a Python library built around an embeddings database that combines sparse and dense vector indexes, graph networks and relational storage. On top of it sit LLM pipelines, workflows, RAG and agents (built on smolagents), exposed through a FastAPI web API and an MCP API. LLMs can come from Hugging Face, llama.cpp or LiteLLM.

- **+** Embeddings database combines vector indexes, graph analysis and SQL queries in one library
- **+** Pipelines for transcription, translation, summarization and labeling, not only LLM prompts
- **+** Web API from a YAML config via uvicorn; bindings for JavaScript, Java, Rust and Go
- **+** Over 70 example notebooks plus quickstart scripts for search, RAG, agents and workflows
- **−** Code-first library with no built-in chat UI or visual workflow builder
- **−** No Docker or compose files detected in the repo; container docs are linked separately
- **−** Hardware requirements are not stated; the recommended LLM in the model guide is 31B
- **−** Agent layer is built on smolagents, so its behavior follows that upstream project

<sub>GPU optional · Docker · Needs Python 3.11+, Hugging Face Transformers, Sentence Transformers, FastAPI · Models: Hugging Face models, llama.cpp, LiteLLM (OpenAI, Claude, AWS Bedrock) · port 8000 · [Repo](https://github.com/neuml/txtai) · [📖 Docs ↗](https://neuml.github.io/txtai/) · [🌐 Site ↗](https://neuml.github.io/txtai/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/txtai/)</sub>

<a name="aihot"></a>
### #&#8288;16 [aihot](https://github.com/kkkkhazix/aihot) <sub>score [81](../README.md#-how-we-rank "Score 81/100. Adoption: popular (79) · Freshness: active (100) · Maintenance: fair (67) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 12k · MIT · Dec 2026</sub>

**Self-hosted site that scores, clusters and summarizes news feeds into daily digests.**

Engine behind aihot.news. It ingests RSS, web lists, JSON APIs, X accounts and WeChat accounts, pre-filters with an LLM, scores each item twice, and writes Chinese titles and summaries. Reports of the same event are clustered and ranked by heat, and daily, weekly and monthly editions are compiled. Prompts and thresholds are editable files, so the site can be retargeted to another industry.

- **+** Selection and writing prompts and admission thresholds are published and editable without code changes
- **+** Event clustering with per-source heat scoring, so repeated coverage from one outlet counts once
- **+** Exposes RSS, public API, MCP, llms.txt and an /agent page for agent consumers
- **+** Admin panel with source test-fetch, per-step model choice, budget cutoff and a calibration script
- **−** Synced from the live site, not a polished generic framework; upstream sync not guaranteed
- **−** Needs an OpenAI-compatible LLM API key, so token costs recur
- **−** Ships only 18 demo overseas AI sources; you must build your own source list
- **−** Default output and docs are Chinese-oriented; AI-specific features stay on aihot.news only

<sub>no GPU · Docker + Compose · Needs PostgreSQL 17, Node.js 24, Docker Compose, OpenAI-compatible LLM API · Models: OpenAI-compatible APIs (DeepSeek, Qwen, Zhipu) · port 3000 · [Repo](https://github.com/kkkkhazix/aihot) · [🌐 Site ↗](https://aihot.news) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/aihot/)</sub>

<a name="niubigeo"></a>
### #&#8288;17 [niubigeo](https://github.com/albert-weasker/niubigeo) <sub>score [81](../README.md#-how-we-rank "Score 81/100. Adoption: popular (77) · Freshness: active (100) · Maintenance: healthy (94) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 11k · Apache-2.0 · Nov 2026</sub>

**Self-hosted tool that tests how AI models describe and cite your brand.**

NiubiGEO runs domain and keyword prompts against several models via OpenRouter, direct provider APIs or custom OpenAI-compatible endpoints. It stores the original answers, mentions, competitors and citations, so each observation can be traced back to the response. Keyword monitoring (beta) schedules hourly, daily or weekly runs and compares snapshots in a Diff View.

- **+** Every result links to the original model answer and returned citations
- **+** Mixes OpenRouter, direct provider APIs and custom OpenAI-compatible endpoints in one test
- **+** Keyword history with UTC date/model filters and CSV/JSON export
- **+** 20 documented real-domain cases viewable without installing
- **−** Keyword Monitoring is labeled beta; no separate competitor detection dashboard
- **−** Scheduled runs need a separate monitoring worker process
- **−** Needs paid model API keys; prompts are sent to external providers
- **−** Custom endpoint search support is labeled unverified

<sub>no GPU · Docker + Compose · Needs Node.js 22.13+, OpenRouter API key or other model provider API keys · Models: OpenRouter, direct provider APIs, custom OpenAI-compatible endpoints, Ollama · port 8787 · [Repo](https://github.com/albert-weasker/niubigeo) · [📖 Docs ↗](https://github.com/Albert-Weasker/niubigeo/blob/main/docs/how-it-works.md) · [🌐 Site ↗](https://niubigeo.ai/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/niubigeo/)</sub>

<a name="autorag"></a>
### #&#8288;18 [autorag](https://github.com/marker-inc-korea/autorag) <sub>score [81](../README.md#-how-we-rank "Score 81/100. Adoption: popular (68) · Freshness: active (100) · Maintenance: healthy (91) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 6.9k · Apache-2.0 · Dec 2026</sub>

**Librarian agent that searches local files, mail and chats in place.**

AutoRAG Agent (@autorag/librarian, TypeScript, Node 24+ or Bun) is a single-model agent built on the Pi framework. It searches local files, mail, Slack, Telegram, Discord and KakaoTalk without copying them into a central vector database. It combines SPLADE sparse, local vector and hybrid retrieval through MinSync with direct file reads via bash, and returns answers with numbered citations. It ships a CLI, TUI, MCP server and TypeScript API; the original Python RAG AutoML tool now lives in legacy/.

- **+** Searches data in place across files, mail and chat apps, keeping source-native identities
- **+** Local embeddings (Qwen3-Embedding-0.6B via MinSync); no remote embedder unless configured
- **+** Surfaces: CLI, Pi-based TUI, MCP server, TypeScript API, Telegram/Discord/WhatsApp
- **+** Parses HWP/HWPX, PDF, DOCX and XLSX in-process, no Java needed
- **−** Desktop app is a separate repo under Fair Source FSL-1.1-MIT, not Apache-2.0
- **−** Needs a configured model provider or hosted plan; no bundled LLM
- **−** Downloads MinSync and filee-cli (~85 MB) on first run
- **−** SPLADE ranks exact identifiers among look-alike files less reliably than BM25

<sub>Needs Node.js >= 24 or Bun >= 1.2, MinSync, Pi coding agent, filee-cli, Jikji (optional, Rust), fsearch-cli (optional) · Models: Provider-configured LLMs via Pi, Qwen3-Embedding-0.6B (local embeddings), KURE-Sparse-nano (SPLADE) · [Repo](https://github.com/marker-inc-korea/autorag) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/autorag/)</sub>

<a name="pipeshub"></a>
### #&#8288;19 [PipesHub](https://github.com/pipeshub-ai/pipeshub-ai) <sub>score [81](../README.md#-how-we-rank "Score 81/100. Adoption: popular (56) · Freshness: active (100) · Maintenance: healthy (85) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.2k · custom license · Dec 2026</sub>

**Permission-aware search and cited answers across Slack, Drive, GitHub and 50+ systems.**

PipesHub indexes content from 50+ business systems such as Slack, Google Drive, GitHub, Microsoft 365 and Notion. It answers questions with block-level citations, filtered by each user's source-system permissions. The same context is exposed to your own agents through an MCP server, Python, TypeScript and Go SDKs, and a no-code agent builder.

- **+** Answers carry block-level citations to the original documents
- **+** Access checks follow source-system permissions per user, resolved at query time
- **+** 50+ connectors with real-time and scheduled indexing
- **+** MCP server plus Python, TypeScript and Go SDKs; any LLM provider or Ollama
- **−** Stack needs Neo4j or ArangoDB, Qdrant, MongoDB and Redis, plus Kafka at larger scale
- **−** Audio and video can be stored but are not indexed yet
- **−** Hosted PipesHub Cloud is only a waitlist

<sub>GPU optional · Docker + Compose · Needs Docker Compose v2, Neo4j or ArangoDB, Qdrant, MongoDB, Redis, Kafka (larger deployments) · Models: any LLM provider, Ollama, local embedding server, multimodal LLM for scanned PDF OCR · port 3000 · [Repo](https://github.com/pipeshub-ai/pipeshub-ai) · [▶️ Demo ↗](https://youtu.be/VgyND38QZ7w) · [📖 Docs ↗](https://docs.pipeshub.com/) · [🌐 Site ↗](https://www.pipeshub.com/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/pipeshub/)</sub>

<a name="pageindex"></a>
### #&#8288;20 [pageindex](https://github.com/vectifyai/pageindex) <sub>score [80](../README.md#-how-we-rank "Score 80/100. Adoption: widely used (95) · Freshness: active (100) · Maintenance: fair (72) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 41k · MIT · Dec 2026</sub>

**Vectorless RAG that builds a tree index of a document and searches it with an LLM.**

PageIndex builds a hierarchical tree index from each long PDF and has an LLM reason its way through that tree to answer questions, with no vector database and no chunking. The Python SDK runs in local mode with your own LLM API key, or against PageIndex Cloud, which adds OCR, image understanding and an MCP server. Local mode handles text-based PDFs only and cites at page level.

- **+** No vector DB or chunking; retrieval is traceable to tree nodes and page references
- **+** Local indexing costs about $0.001 per page; 9 to 1,098 pages took 13 seconds to 4.5 minutes
- **+** Reports 98.7% on FinanceBench; the repo documents a separate OSS benchmark with a runner
- **+** Same client switches between local and cloud; supports agent SDK integration
- **−** Local mode handles text-based PDFs only; OCR and image understanding require the paid Cloud
- **−** Metadata, folders, MCP server and File System for large corpora are Cloud-only
- **−** Query accuracy depends on a strong chat model, which raises per-question cost
- **−** Needs an external LLM API for indexing and chat; no fully offline setup is described

<sub>no GPU · Needs LLM API key (OpenAI or other supported provider), PageIndex API key (Cloud mode only) · Models: OpenAI models, Claude via Claude Code subscription, PageIndex Cloud compatible models · [Repo](https://github.com/vectifyai/pageindex) · [▶️ Demo ↗](https://app.pageindex.ai) · [📖 Docs ↗](https://docs.pageindex.ai) · [🌐 Site ↗](https://pageindex.ai/developer) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/pageindex/)</sub>

<a name="db-gpt"></a>
### #&#8288;21 [DB-GPT](https://github.com/eosphoros-ai/db-gpt) <sub>score [80](../README.md#-how-we-rank "Score 80/100. Adoption: widely used (87) · Freshness: active (100) · Maintenance: fair (57) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 20k · MIT · Dec 2026</sub>

**Data agent platform that turns questions into SQL, reports and dashboards.**

DB-GPT connects to databases such as MySQL, PostgreSQL, ClickHouse and DuckDB, and runs data-query, analysis and SQL-optimization agents against them. A Semantic Center holds versioned metric definitions so agents work from explicit business meanings. Output is query tables, reports and editable dashboards, with a visual workflow editor, Skills, MCP connectors and knowledge bases.

- **+** Semantic Center keeps versioned metric formulas and table/column meanings for agents
- **+** Produces saved dashboards and reports that can be edited, previewed and reused
- **+** Many data sources: MySQL, PostgreSQL, DuckDB, ClickHouse, Doris, StarRocks, Oracle, Neo4j, TuGraph
- **+** Visual workflow editor, Skills and MCP connectors; installs by script or pip
- **−** Local execution is not container isolation; sandboxing must be configured separately
- **−** Catalog entries do not prove working connections; drivers and credentials are on the user
- **−** PyPI, main and feature branches differ, so available features vary by install method
- **−** Catalog flags are not row- or column-level authorization

<sub>Docker + Compose · Needs Python 3.10+, uv, model provider (e.g. OpenAI proxy), database drivers for target sources · Models: OpenAI-compatible proxy providers, local models · port 5670 · [Repo](https://github.com/eosphoros-ai/db-gpt) · [📖 Docs ↗](http://docs.dbgpt.cn/docs/overview/) · [🌐 Site ↗](http://dbgpt.cn/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/db-gpt/)</sub>

<a name="utopia"></a>
### #&#8288;22 [utopia](https://github.com/deeplethe/utopia) <sub>score [80](../README.md#-how-we-rank "Score 80/100. Adoption: popular (72) · Freshness: active (100) · Maintenance: healthy (94) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 9.0k · Apache-2.0 · Dec 2026</sub>

**Bitemporal knowledge graph with ontology, review queue and MCP access.**

Utopia ingests documents and database tables into a bitemporal knowledge graph, tracking when each fact held and when the system learned it. It adds an editable ontology, entity resolution, conflict detection and a human review queue. Search and chat use Tantivy full-text and pgvector with citations, and each knowledge base is exposed over MCP. It runs as one Rust binary plus Postgres.

- **+** Bitemporal facts: corrections close old versions instead of overwriting, so past beliefs stay queryable
- **+** Only a Rust binary and Postgres with pgvector; full-text search is embedded
- **+** Any OpenAI-compatible endpoint (Ollama, vLLM, DeepSeek, Qwen) works, so it can run air-gapped
- **+** Per-knowledge-base MCP server with scoped permissions; agent writes go to human review
- **−** Version 0.1: schema changes between versions, migrations only roll forward
- **−** Chat and embedding models must be configured before extraction works
- **−** Decision reasoning, execution gate, OIDC SSO and backup commands are still roadmap items
- **−** Scanned documents need a MinerU service or a Volcengine Ark vision model

<sub>no GPU · Docker + Compose · Needs Postgres with pgvector, OpenAI-compatible chat model endpoint, OpenAI-compatible embedding endpoint, MinerU or Volcengine Ark (optional, for scans) · Models: OpenAI-compatible endpoints, DeepSeek, Qwen, GLM, Ollama · port 1516 · [Repo](https://github.com/deeplethe/utopia) · [🌐 Site ↗](https://utopia.bi) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/utopia/)</sub>

<a name="paperless-ai"></a>
### #&#8288;23 [Paperless-AI](https://github.com/clusterzx/paperless-ai) <sub>score [80](../README.md#-how-we-rank "Score 80/100. Adoption: popular (66) · Freshness: active (100) · Maintenance: healthy (99) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 6.2k · MIT · Dec 2026</sub>

**AI metadata tagging and archive Q&A extension for Paperless-ngx.**

Paperless-AI is a Node.js (TypeScript) service that connects to Paperless-ngx 2.x and 3.x and fills in title, tags, correspondent, document type, date and custom fields using an LLM. It also provides "Ask your archive", a hybrid BM25 plus vector search with streamed, cited answers. Providers include OpenAI, Anthropic, Ollama, Azure OpenAI and OpenAI-compatible APIs.

- **+** Runs as one Node.js process; README cites ~135 MB image and 80–150 MB idle RAM
- **+** Works fully local with Ollama and a built-in offline CPU embedding model
- **+** History with undo restores original values in Paperless; settings apply without restart
- **+** Webhook from a Paperless workflow triggers processing on document add
- **−** Only works with Paperless-ngx; not a general document search tool
- **−** Versions before 4.0 had an unauthenticated setup wizard that is being exploited
- **−** Local embedding model needs ~0.5 GB RAM while indexing and a ~120 MB first download
- **−** Upgrading from 3.x on an exposed instance may require a fresh data volume

<sub>GPU optional · Docker + Compose · Needs Paperless-ngx, Docker, Ollama or a cloud LLM API · Models: OpenAI, Anthropic, Ollama, Azure OpenAI, OpenAI-compatible APIs · port 3000 · [Repo](https://github.com/clusterzx/paperless-ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/paperless-ai/)</sub>

<a name="graphrag"></a>
### #&#8288;24 [graphrag](https://github.com/microsoft/graphrag) <sub>score [78](../README.md#-how-we-rank "Score 78/100. Adoption: widely used (93) · Freshness: active (100) · Maintenance: fair (69) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 37k · MIT · Nov 2026</sub>

**Pipeline that builds knowledge graphs from text for LLM question answering.**

GraphRAG is a Python data pipeline from Microsoft Research that uses an LLM to extract structured data from unstructured text and form a knowledge graph. That graph is used to build context for question answering over private data. It runs from a command line (`graphrag init`, indexing, querying) with configurable settings and tunable prompts. The project is in maintenance mode: bug fixes and dependency updates only.

- **+** Backed by a published paper (arXiv 2404.16130) and a Microsoft Research blog post
- **+** Prompt tuning guide for adapting extraction to your own data
- **+** Installable from PyPI, with a CLI quickstart and hosted documentation
- **+** MIT license, with a release in September 2026
- **−** Maintenance mode: no new features and no new PRs accepted
- **−** Indexing can be expensive in LLM calls; README advises starting small
- **−** Not an officially supported Microsoft offering; code is a demonstration
- **−** Config format changes between versions require re-running `graphrag init --force`

<sub>Needs LLM provider · [Repo](https://github.com/microsoft/graphrag) · [📖 Docs ↗](https://microsoft.github.io/graphrag) · [🌐 Site ↗](https://www.microsoft.com/en-us/research/blog/graphrag-unlocking-llm-discovery-on-narrative-private-data/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/graphrag/)</sub>

<a name="pandawiki"></a>
### #&#8288;25 [pandawiki](https://github.com/chaitin/pandawiki) <sub>score [78](../README.md#-how-we-rank "Score 78/100. Adoption: popular (77) · Freshness: active (100) · Maintenance: fair (74) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 11k · AGPL-3.0 · Dec 2026</sub>

**Knowledge base and docs site builder with AI writing, Q&A and search.**

PandaWiki builds documentation sites, FAQs and blogs from an admin console, and adds AI-assisted writing, question answering and search over the stored documents. Content can be imported from a URL, sitemap, RSS or offline files, and a published site can be embedded as a web widget or connected to DingTalk, Feishu and WeCom bots. It installs on Linux through a shell script and needs an LLM configured before the AI features work.

- **+** Imports from web URL, sitemap, RSS and offline files
- **+** Exports to Word, PDF and Markdown; editor accepts Markdown and HTML
- **+** Creates a separate wiki site for each knowledge base
- **+** Web widget and DingTalk, Feishu, WeCom bot integrations
- **−** AI writing, Q&A and search do not work until a model is configured
- **−** Install is a curl-piped root shell script; no compose file is documented
- **−** README is Chinese only; English docs availability is unknown
- **−** AGPL-3.0 requires publishing source of modified network-served versions

<sub>no GPU · Needs Docker 20.x or newer, Linux server with root access, LLM provider (Baizhi Cloud model square suggested) · Models: unknown · port 2443 · [Repo](https://github.com/chaitin/pandawiki) · [📖 Docs ↗](https://pandawiki.docs.baizhi.cloud/node/01971602-bb4e-7c90-99df-6d3c38cfd6d5) · [🌐 Site ↗](https://ly.safepoint.cloud/Br48PoX) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/pandawiki/)</sub>

<a name="private-gpt"></a>
### #&#8288;26 [PrivateGPT](https://github.com/zylon-ai/private-gpt) <sub>score [77](../README.md#-how-we-rank "Score 77/100. Adoption: widely used (98) · Freshness: active (100) · Maintenance: fair (61) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 58k · Apache-2.0 · Dec 2026</sub>

**Anthropic-style messages API with RAG, tools and MCP over local models.**

PrivateGPT is a Python API server that sits in front of any OpenAI-compatible inference server (Ollama, llama.cpp, vLLM) and adds a Claude/Anthropic-style messages API. It provides file ingestion, retrieval with citations, web search and fetch, code execution, custom tools, MCP connectors, and database and CSV querying. It does not run models itself, and ships a workbench UI at /ui for testing and demos.

- **+** Follows the Anthropic API spec, so Claude-compatible clients can point at local models
- **+** Works with any server exposing /v1/chat/completions and /v1/models
- **+** Built-in retrieval with citations, database and CSV querying, web search, and MCP connectors
- **+** Installs via brew or uv tool, with pinned and offline install options
- **−** Runs no models itself; a separate inference server and embedding endpoint are required
- **−** No prompt caching and no OAuth or organizations support
- **−** Skills support is basic
- **−** LDAP/AD, RBAC, SIEM audit logs and connectors are only in the paid Zylon product

<sub>Docker · Needs OpenAI-compatible LLM server (Ollama, llama.cpp, vLLM), OpenAI-compatible embedding server, Python 3.11, uv · Models: Any model served via OpenAI-compatible API, Ollama, llama.cpp, vLLM · port 8080 · [Repo](https://github.com/zylon-ai/private-gpt) · [📖 Docs ↗](https://docs.privategpt.dev/) · [🌐 Site ↗](https://zylon.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/private-gpt/)</sub>

<a name="ultrarag"></a>
### #&#8288;27 [ultrarag](https://github.com/openbmb/ultrarag) <sub>score [77](../README.md#-how-we-rank "Score 77/100. Adoption: popular (64) · Freshness: active (100) · Maintenance: fair (67) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 5.8k · Apache-2.0 · Nov 2026</sub>

**MCP-based RAG framework with YAML pipelines and a visual pipeline builder.**

UltraRAG splits RAG components such as retriever and generation into independent MCP servers, and an MCP client orchestrates them from YAML files with sequence, loop and conditional-branch control. It includes a web UI for building pipelines on a canvas or in code, managing knowledge bases, and turning a pipeline into a chat interface, plus built-in evaluation workflows and benchmark datasets for research.

- **+** Loops and conditional branches in RAG pipelines are defined in YAML, not Python
- **+** Each component is an MCP server, so new tools register at function level
- **+** Built-in evaluation workflows and public benchmark datasets for reproducible RAG experiments
- **+** Pipeline Builder syncs canvas and code editing, and exports a pipeline as a chat UI
- **−** Aimed at research and prototyping; production hardening is not documented in the README
- **−** Full install pins Linux GPU dependencies to CUDA 12.9 with vLLM
- **−** Docker latest tags are moving nightly builds; pinning a digest is needed for reproducibility
- **−** Some docs, such as the debugging guide, are Chinese-only

<sub>GPU optional · Docker · Needs uv, Milvus, Docker, NVIDIA Container Toolkit · Models: vLLM, AgentCPM-Report, MiniCPM-Embedding-Light · port 5050 · [Repo](https://github.com/openbmb/ultrarag) · [📖 Docs ↗](https://ultrarag.openbmb.cn/pages/en/getting_started/introduction) · [🌐 Site ↗](https://ultrarag.github.io/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/ultrarag/)</sub>

<a name="hyper-extract"></a>
### #&#8288;28 [hyper-extract](https://github.com/yifanfeng97/hyper-extract) <sub>score [77](../README.md#-how-we-rank "Score 77/100. Adoption: popular (57) · Freshness: active (100) · Maintenance: healthy (100) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.4k · custom license · Dec 2026</sub>

**CLI that extracts knowledge graphs from documents using LLMs and YAML templates.**

Hyper-Extract is a Python CLI (`he`) and library that parses documents such as PDF, Word, HTML and Markdown into structured knowledge: lists, graphs, hypergraphs and temporal or spatial graphs. It ships 80+ YAML templates and several extraction methods, including GraphRAG, LightRAG and KG-Gen. Results can be searched, visualized, exported to Obsidian, or exposed over an MCP server.

- **+** 80+ YAML templates across finance, legal, medical and general domains need no code
- **+** Incremental feed with per-source provenance, rollback and re-feed of updated documents
- **+** Works with OpenAI, Anthropic, Gemini, DeepSeek, Bailian or local vLLM endpoints
- **+** Exports to Obsidian, GraphML, CSV, JSON-LD and Cypher; includes an MCP server
- **−** Requires a model with tool/function calling; extraction quality depends on that model
- **−** Anthropic, Gemini and DeepSeek have no embeddings path, so a second embedder is needed
- **−** PDF, Word and other non-text formats need the optional ingest extra
- **−** Hosted APIs bill per page extracted; local vLLM use needs a GPU

<sub>GPU optional · Needs LLM provider API or local vLLM, OpenAI-compatible embedding endpoint, uv or pipx · Models: OpenAI, Anthropic, Google Gemini, DeepSeek, Alibaba Bailian · [Repo](https://github.com/yifanfeng97/hyper-extract) · [📖 Docs ↗](https://yifanfeng97.github.io/Hyper-Extract/latest/) · [🌐 Site ↗](https://yifanfeng97.github.io/Hyper-Extract/latest/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/hyper-extract/)</sub>

<a name="githubstarsmanager"></a>
### #&#8288;29 [githubstarsmanager](https://github.com/amintacccp/githubstarsmanager) <sub>score [76](../README.md#-how-we-rank "Score 76/100. Adoption: popular (55) · Freshness: active (100) · Maintenance: healthy (99) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.0k · MIT · Dec 2026</sub>

**Organizes your GitHub stars with AI summaries, semantic search and release tracking.**

Syncs your starred GitHub repositories and uses an LLM to generate summaries, tags, platforms and categories, with locked categories the AI will not overwrite. It adds semantic search through Cloudflare Vectorize (with a no-vector AI fallback), commit-pinned Q&A on single repos, release tracking with OS-matched downloads, and a local MCP server. Ships as an Electron desktop app and as a Docker self-hosted backend.

- **+** Works with OpenAI, Anthropic, Ollama, DeepSeek, OpenRouter or custom endpoints
- **+** Semantic search has a no-vector fallback when Vectorize is not enabled
- **+** Release inbox filters installers by your OS and CPU architecture
- **+** Local MCP server with per-profile endpoints for multi-account use
- **−** Vector search depends on Cloudflare Vectorize, an external hosted service
- **−** Plugins run only in the Electron client, not in browser or Docker builds
- **−** Repo Q&A does not index every file and may return incomplete evidence
- **−** Worker plugins run as Node.js processes and are not a security sandbox

<sub>no GPU · Docker + Compose · Needs GitHub API, LLM provider (OpenAI, Anthropic, Ollama, etc.), Cloudflare Vectorize (optional), aria2 (optional), WebDAV (optional) · Models: OpenAI, Anthropic, Ollama, DeepSeek, OpenRouter · [Repo](https://github.com/amintacccp/githubstarsmanager) · [📖 Docs ↗](https://github.com/AmintaCCCP/GithubStarsManager/wiki/Plugin-Usage-EN) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/githubstarsmanager/)</sub>

<a name="horizon"></a>
### #&#8288;30 [horizon](https://github.com/thysrael/horizon) <sub>score [74](../README.md#-how-we-rank "Score 74/100. Adoption: widely used (83) · Freshness: active (100) · Maintenance: fair (64) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 16k · MIT · Dec 2026</sub>

**Daily AI-curated news briefings from RSS, Hacker News, Reddit and more.**

Horizon pulls items from RSS, Hacker News, Reddit, Telegram, X, GitHub and other sources, then scores, deduplicates and summarizes them with an LLM using configurable profiles. It writes English and Chinese Markdown briefings and publishes them to GitHub Pages or sends them by email, webhook or WeChat. It runs as a Python CLI, with an MCP server and an agent skill for driving it from an assistant.

- **+** Profiles set per-source scoring rubrics, thresholds and output format, usually without code changes
- **+** Ten source types, including HN, Reddit, Telegram, GitHub, GDELT and Google News
- **+** Delivers via Markdown, GitHub Pages, email, webhooks (Feishu, Slack, Discord) and WeChat
- **+** Exposes pipeline stages through an MCP server and an installable agent skill
- **−** Needs an LLM provider key or ChatGPT sign-in; Ollama appears only as a badge
- **−** Twitter/X source depends on Apify and a Playwright setup the Dockerfile lacks
- **−** Batch CLI run on a schedule, not a persistent app with search over past items
- **−** No tagged releases

<sub>no GPU · Docker + Compose · Needs LLM provider API key (OpenAI, Gemini, etc.), uv or pip, SMTP/IMAP for email delivery (optional), Apify for X source (optional) · Models: OpenAI, Gemini, Claude, DeepSeek, Doubao · [Repo](https://github.com/thysrael/horizon) · [▶️ Demo ↗](https://thysrael.github.io/Horizon/) · [📖 Docs ↗](https://thysrael.github.io/Horizon/configuration) · [🌐 Site ↗](https://www.horizon1123.top/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/horizon/)</sub>

<a name="pixelrag"></a>
### #&#8288;31 [pixelrag](https://github.com/startrail-org/pixelrag) <sub>score [74](../README.md#-how-we-rank "Score 74/100. Adoption: popular (78) · Freshness: active (100) · Maintenance: fair (55) · Agent-ready: minimal (40) (each out of 100, weighted). Click for how we rank.") · ⭐ 11k · Apache-2.0 · Dec 2026</sub>

**Retrieval over rendered page screenshots instead of parsed text.**

PixelRAG renders web pages, PDFs and images to screenshot tiles with Playwright/CDP, embeds them with a LoRA-fine-tuned Qwen3-VL-Embedding model, and serves search from a FAISS or Qdrant index through a FastAPI endpoint. Tables, charts and layout survive because nothing is parsed to text. A hosted index of 8.28M Wikipedia pages is available, and the renderer also ships as a Claude Code skill and an opencode plugin.

- **+** Keeps tables, charts and layout by embedding screenshots rather than parsed text
- **+** Hosted search API over 8.28M Wikipedia pages, no API key required
- **+** Stages install separately (pixelshot, embed, index, serve); optional Qdrant backend
- **+** Indexes build on CUDA or Apple Silicon; LoRA adapters and training set are released
- **−** Pre-built base Wikipedia index is about 217G to download
- **−** Docker image is not built in CI and may drift
- **−** Container runs as root with Chrome sandbox disabled; unsafe for untrusted pages
- **−** Training is a separate uv project with pinned torch 2.9.1+cu129

<sub>GPU optional · Docker + Compose · Needs Playwright/Chromium, poppler (PDF rendering), FAISS, Qdrant (optional) · Models: Qwen/Qwen3-VL-Embedding-2B, LoRA-tuned Qwen3-VL-Embedding · port 8000 · [Repo](https://github.com/startrail-org/pixelrag) · [▶️ Demo ↗](https://pixelrag.ai) · [📖 Docs ↗](https://pixelrag.ai/docs) · [🌐 Site ↗](https://pixelrag.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/pixelrag/)</sub>

<a name="paperless-gpt"></a>
### #&#8288;32 [paperless-gpt](https://github.com/icereed/paperless-gpt) <sub>score [74](../README.md#-how-we-rank "Score 74/100. Adoption: known (42) · Freshness: active (100) · Maintenance: healthy (80) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.9k · MIT · Oct 2026</sub>

**LLM-based OCR, titles, tags and document linking for paperless-ngx.**

paperless-gpt is a Go service that sits next to paperless-ngx and uses an LLM to generate titles, tags, correspondents, created dates and custom fields. It also re-runs OCR through a vision LLM, Google Document AI, Azure Document Intelligence or a Docling server, and can produce searchable PDFs. Suggestions can be reviewed in a web UI or applied automatically via trigger tags.

- **+** Supports OpenAI, Azure OpenAI, Mistral, Anthropic and Ollama, so it can run fully local
- **+** Four OCR backends: vision LLM, Google Document AI, Azure Document Intelligence, Docling
- **+** Links related documents via exact reference lookup and leaves ambiguous matches unlinked
- **+** Editable prompts and per-document-type AI workflows, with manual review or auto processing
- **−** No built-in authentication; needs a reverse proxy or VPN in front
- **−** Only works with paperless-ngx; tested against 2.20.x and a 3.0 beta
- **−** Version-mode PDF upload requires paperless-ngx 3.0 or later
- **−** Local OCR quality and speed depend on the Ollama model and hardware; sizing unknown

<sub>GPU optional · Docker + Compose · Needs paperless-ngx, OpenAI, Anthropic, Mistral or Ollama LLM provider, Docker · Models: OpenAI, Azure OpenAI, Mistral, Anthropic, Ollama · port 8080 · [Repo](https://github.com/icereed/paperless-gpt) · [📖 Docs ↗](https://github.com/icereed/paperless-gpt/blob/main/docs/workflows.md) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/paperless-gpt/)</sub>

<a name="llm-wiki-compiler"></a>
### #&#8288;33 [llm-wiki-compiler](https://github.com/atomicstrata/llm-wiki-compiler) <sub>score [74](../README.md#-how-we-rank "Score 74/100. Adoption: known (35) · Freshness: active (100) · Maintenance: healthy (88) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.3k · MIT · Dec 2026</sub>

**CLI that compiles source documents into a cited, interlinked markdown wiki.**

llmwiki ingests files and URLs, then runs a two-phase LLM pipeline that extracts concepts and writes typed markdown pages (concept, entity, comparison, overview) with source line-range citations. It adds a read-only local viewer, hybrid retrieval (semantic chunks, BM25, wikilink expansion), lint and eval commands, an MCP server and a TypeScript SDK. Optional lifecycle profiles and templates (autosci, newsroom) define domain-specific page types and review gates.

- **+** Citations point to source files and line ranges, and lint validates them
- **+** Same wiki is usable from the CLI, an MCP server and a TypeScript SDK
- **+** Review queue can hold generated pages; OKF imports are staged for review by default
- **+** Works with Anthropic, OpenAI, Ollama, Copilot and OpenAI-compatible servers
- **−** Compile step needs LLM calls, so cost and latency scale with source volume
- **−** Sources are top-level Markdown files by default; nested folders need config
- **−** Viewer is read-only; edits happen in markdown files or through the CLI
- **−** README says it is a poor fit for fast-changing raw logs

<sub>no GPU · Needs Node.js 24 or newer, LLM provider API key or local CLI login (Anthropic by default) · Models: Anthropic, OpenAI, Ollama, OpenAI-compatible servers, GitHub Copilot · [Repo](https://github.com/atomicstrata/llm-wiki-compiler) · [📖 Docs ↗](https://llmwiki.atomicstrata.ai) · [🌐 Site ↗](https://llmwiki.atomicstrata.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/llm-wiki-compiler/)</sub>

<a name="nao"></a>
### #&#8288;34 [nao](https://github.com/getnao/nao) <sub>score [74](../README.md#-how-we-rank "Score 74/100. Adoption: niche (30) · Freshness: active (100) · Maintenance: healthy (88) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.1k · custom license · Dec 2026</sub>

**Chat agent that answers warehouse questions from a data-team-maintained context layer.**

nao is an analytics agent that answers questions over your data warehouse using context files (warehouse metadata, dbt, docs, RULES.md) synced by the nao-core CLI. Users ask from the web app, Slack, Teams or MCP clients, and `nao test` scores the agent's SQL against expected queries before context changes ship. It is built on Fastify, Drizzle and tRPC, and the chat UI serves on port 5005.

- **+** `nao test` compares agent SQL to expected queries, so context changes can be checked offline
- **+** Reachable from web UI, Slack, Teams, Telegram, WhatsApp, Mattermost or any MCP client
- **+** Shows the SQL and context files behind each answer; bring your own LLM key
- **+** Ships skills for Claude Code, Codex and Cursor to scaffold a project
- **−** Row-level security, Entra ID/OIDC SSO and LLM budgets need the paid Enterprise license
- **−** Open source edition caps user groups at 3 and has no multi-project support
- **−** Mixed licensing: Apache 2.0 core, but some files fall under a commercial license
- **−** Needs a configured warehouse and someone to maintain the context files

<sub>no GPU · Docker + Compose · Needs Data warehouse, LLM provider API key, PostgreSQL (optional, for Cloud Run deployment) · Models: Any LLM provider via your own API key · port 5005 · [Repo](https://github.com/getnao/nao) · [📖 Docs ↗](https://docs.getnao.io) · [🌐 Site ↗](https://getnao.io) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/nao/)</sub>

<a name="audiomuse-ai"></a>
### #&#8288;35 [audiomuse-ai](https://github.com/neptunehub/audiomuse-ai) <sub>score [73](../README.md#-how-we-rank "Score 73/100. Adoption: known (46) · Freshness: active (100) · Maintenance: healthy (97) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.1k · AGPL-3.0 · Dec 2026</sub>

**Self-hosted sonic analysis and playlist generation for Navidrome, Jellyfin and Plex.**

AudioMuse-AI analyzes the audio in your music library on your own server and uses the results for clustering, similarity playlists, a 2D music map, and text, lyrics and 20-second recording search. It connects to Navidrome, Jellyfin, LMS, Lyrion, Emby and Plex, including several at once with cross-server duplicate detection. It runs as Flask and worker containers on PostgreSQL 15, or as native packages for macOS, Linux and Windows.

- **+** Supports Navidrome, Jellyfin, LMS, Lyrion, Emby and Plex, several servers in one deployment
- **+** Analysis runs locally without metadata or external APIs; no ads or paywalls
- **+** Native packages bundle embedded PostgreSQL, web UI and workers; no Docker needed
- **+** Swagger API docs at /apidocs/ and AMD64/ARM64 images, with NVIDIA GPU variants
- **−** Requires PostgreSQL v15; other versions may cause errors
- **−** Needs AVX2 CPU; VMs must pass through host CPU, noavx2 images are experimental
- **−** Native apps are unsigned; macOS build is Apple Silicon only, Windows x86_64 only
- **−** Major or minor releases can require re-running the full library analysis

<sub>RAM ≥ 8 GB · GPU optional · Docker + Compose · Needs PostgreSQL 15, Navidrome, Jellyfin, LMS, Lyrion, Emby or Plex server · port 8000 · [Repo](https://github.com/neptunehub/audiomuse-ai) · [📖 Docs ↗](https://github.com/NeptuneHub/AudioMuse-AI/tree/main/docs) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/audiomuse-ai/)</sub>

<a name="knowhere"></a>
### #&#8288;36 [knowhere](https://github.com/ontos-ai/knowhere) <sub>score [72](../README.md#-how-we-rank "Score 72/100. Adoption: popular (57) · Freshness: active (100) · Maintenance: fair (73) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.3k · Apache-2.0 · Dec 2026</sub>

**Document parsing and retrieval backend that builds navigable memory for agents.**

Knowhere ingests PDFs, slides, Office files, images and audio, then builds hierarchy-aware chunks, a cross-document entity graph and page-grounded citations. PDF and PowerPoint go through vision-model parsing, other formats are parsed natively, and agents query the result through built-in retrieval, MCP or a REST tools endpoint. It is a Python API plus worker that needs Postgres, Redis and S3-compatible storage.

- **+** Progressive ingestion makes documents searchable before background enrichment finishes
- **+** Citations keep source document, section path, page number and rendered page image
- **+** External agents can call the same corpus tools via MCP or POST /v2/retrieval/tools/invoke
- **+** Model-agnostic: DeepSeek, OpenAI, Qwen, GLM or any compatible provider
- **−** Setup needs Postgres, Redis, S3-compatible storage and several external API keys
- **−** PDF and PowerPoint parsing depends on a vision-capable model provider
- **−** Anonymous PostHog telemetry is on by default in self-hosted installs
- **−** Benchmark figures come from an internal evaluation, not independent runs

<sub>Docker + Compose · Needs PostgreSQL, Redis, S3-compatible storage, LLM provider API key, Vision-capable model provider, VERCEL_KEY for embeddings, uv · Models: DeepSeek, OpenAI, Qwen, GLM, Volcengine · port 5005 · [Repo](https://github.com/ontos-ai/knowhere) · [📖 Docs ↗](https://docs.knowhereto.ai/) · [🌐 Site ↗](https://knowhereto.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/knowhere/)</sub>

<a name="flashrag"></a>
### #&#8288;37 [flashrag](https://github.com/ruc-nlpir/flashrag) <sub>score [72](../README.md#-how-we-rank "Score 72/100. Adoption: popular (51) · Freshness: active (100) · Maintenance: healthy (89) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.6k · MIT · Dec 2026</sub>

**Python toolkit for reproducing and building RAG pipelines on benchmarks.**

FlashRAG is a Python library for RAG research. It provides retrievers, rerankers, generators and compressors that can be assembled into pipelines, with 36 pre-processed benchmark datasets and 23 implemented RAG algorithms, 7 of them reasoning-based. It includes index-building scripts for Faiss, BM25s, Pyserini and SPLADE (Seismic), plus a UI for configuring and evaluating methods.

- **+** 36 pre-processed RAG benchmark datasets and 23 algorithms with reported results
- **+** Dense (Faiss), BM25 (bm25s or Pyserini) and SPLADE retrieval via Seismic
- **+** Custom pipelines by subclassing BasicPipeline, configured through YAML or dict
- **+** Optional vLLM for faster generation; multimodal RAG and OpenAI generators supported
- **−** Research-oriented; not a ready-made document Q&A app for end users
- **−** Faiss has to be installed through conda because the pip package is incompatible
- **−** faiss-gpu is Linux x86_64 only; latest Faiss unavailable on some systems
- **−** Roadmap still lists API-based retriever (vLLM server) support as not done

<sub>GPU optional · Needs Faiss, PyTorch, vLLM (optional), Pyserini or bm25s, sentence-transformers (optional), Serper API key (web search retriever) · Models: OpenAI models, vLLM, FastChat, Hugging Face embedding models (E5, BGE), Llava, Qwen, InternVL (multimodal) · [Repo](https://github.com/ruc-nlpir/flashrag) · [📖 Docs ↗](https://ruc-nlpir.github.io/FlashRAG/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/flashrag/)</sub>

<a name="ai-knowledge-graph"></a>
### #&#8288;38 [ai-knowledge-graph](https://github.com/robert-mcdermott/ai-knowledge-graph) <sub>score [72](../README.md#-how-we-rank "Score 72/100. Adoption: known (47) · Freshness: active (100) · Maintenance: healthy (94) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.1k · Apache-2.0 · Dec 2026</sub>

**Turns documents into an interactive knowledge graph using an LLM.**

Python CLI that splits text, PDF or DOCX input into chunks, has an OpenAI-compatible LLM extract typed subject-predicate-object triples, standardizes entity names, and adds capped inferred edges. Output is a self-contained HTML explorer plus JSON, CSV, GraphML and Cypher exports. Optional graph-chat answers questions with cited facts, and graph-serve runs a local web UI on port 8008.

- **+** Every extracted edge keeps its source sentence; inferred edges record their method and are capped
- **+** Exports to JSON, CSV, GraphML (Gephi, yEd, Cytoscape) and a Neo4j Cypher script
- **+** Works with any OpenAI-compatible endpoint, including Ollama, LM Studio, vLLM, OpenAI and Gemini
- **+** On-disk LLM response cache makes re-running the same input free
- **−** graph-serve has no authentication; it binds to 127.0.0.1 by default
- **−** Graph quality depends on the chosen LLM; reasoning models need a large max_tokens
- **−** Needs a reachable LLM endpoint to build new graphs; only samples browse without one
- **−** No Docker or compose files; install is via uv or pip

<sub>GPU optional · Needs OpenAI-compatible LLM endpoint, Python 3.11+, networkx, jinja2, requests, FastAPI and uvicorn (web extra) · Models: Ollama, LM Studio, vLLM, OpenAI, Gemini · port 8008 · [Repo](https://github.com/robert-mcdermott/ai-knowledge-graph) · [▶️ Demo ↗](https://robert-mcdermott.github.io/ai-knowledge-graph/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/ai-knowledge-graph/)</sub>

<a name="sag"></a>
### #&#8288;39 [sag](https://github.com/zleap-ai/sag) <sub>score [72](../README.md#-how-we-rank "Score 72/100. Adoption: known (45) · Freshness: active (100) · Maintenance: healthy (95) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.1k · MIT · Nov 2026</sub>

**Self-hosted knowledge base with event-entity retrieval and cited agent answers.**

SAG ingests documents (Markdown, text, PDF, Office, web), chunks and embeds them, and extracts one event and several entities per chunk into SQLite and LanceDB. Retrieval expands from seed events through SQL joins on shared entities, then returns the original chunks for search, graph views and cited chat. It exposes REST/OpenAPI, an OpenAI-compatible endpoint, MCP and a Python package.

- **+** Starts on SQLite and LanceDB; no external database needed
- **+** Every result and citation opens the original source chunk
- **+** Exposes REST/OpenAPI, OpenAI-compatible chat, MCP, and a CLI for Codex and Claude Code
- **+** Desktop installers for macOS (Apple Silicon) and Windows bundle backend and UI
- **−** Single-user by design; no multi-user support
- **−** Indexing needs an embedding model and an LLM endpoint for event extraction
- **−** Benchmark claims come from the authors' own paper and repo
- **−** Changing the embedding model requires deleting and re-importing documents

<sub>no GPU · Compose · Needs LLM and embedding API (302.AI, DeepSeek, Zhipu, Alibaba Bailian, or OpenAI-compatible), MinerU (optional, for PDF parsing) · Models: OpenAI-compatible, OpenAI Responses API, Azure, Bedrock, DeepSeek · port 3000 · [Repo](https://github.com/zleap-ai/sag) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/sag/)</sub>

<a name="llm-for-zotero"></a>
### #&#8288;40 [llm-for-zotero](https://github.com/yilewang/llm-for-zotero) <sub>score [71](../README.md#-how-we-rank "Score 71/100. Adoption: popular (53) · Freshness: active (100) · Maintenance: healthy (83) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.7k · AGPL-3.0 · Dec 2026</sub>

**Zotero plugin for chatting with papers and running an agent over your library.**

A Zotero add-on (.xpi) that adds an LLM sidebar to the PDF reader for Q&A with citations that jump to the source passage, figure screenshots, and multi-paper comparison. An optional Agent Mode searches and edits the library (tags, metadata, imports, notes) with confirmation and undo. Backends include API providers, local OpenAI-compatible models, ChatGPT WebChat, Codex App Server and Claude Code.

- **+** Citations in answers jump to the matching passage in the Zotero PDF reader
- **+** Agent write actions use confirmation cards and can be undone from the conversation
- **+** Saves notes to Zotero or local Markdown folders such as Obsidian and Logseq
- **+** Supports responses_api, openai_chat_compat, anthropic_messages and gemini_native protocols
- **−** Agent Mode is labelled beta and is disabled by default
- **−** Web search requires a separate Tavily key
- **−** Works only inside Zotero; no standalone web or server deployment
- **−** AGPL-3.0 license may limit use in proprietary products

<sub>no GPU · Needs Zotero, LLM provider API key or local OpenAI-compatible server, Tavily API key (optional, web search), MinerU (optional, PDF parsing) · Models: OpenAI Responses API, OpenAI-compatible chat, Anthropic Messages, Gemini native, Codex App Server · [Repo](https://github.com/yilewang/llm-for-zotero) · [📖 Docs ↗](https://yilewang.github.io/llm-for-zotero) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/llm-for-zotero/)</sub>

<a name="edgequake"></a>
### #&#8288;41 [edgequake](https://github.com/raphaelmansuy/edgequake) <sub>score [71](../README.md#-how-we-rank "Score 71/100. Adoption: known (36) · Freshness: active (100) · Maintenance: healthy (90) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.3k · Apache-2.0 · Nov 2026</sub>

**Rust implementation of LightRAG that builds a knowledge graph from documents.**

EdgeQuake ingests documents, extracts entities and relationships with an LLM, and stores embeddings in pgvector and the graph in Apache AGE on PostgreSQL. Queries combine vector search with graph traversal in six modes (naive, local, global, hybrid, mix, bypass) and return answers with sources. It ships a REST API, web UI, MCP server and multi-language SDKs, and works with cloud or local LLM providers.

- **+** Postgres is the only datastore; no separate vector or graph database
- **+** Per-workspace model roles across OpenAI, Anthropic, Gemini, Mistral, Ollama, llama.cpp and others
- **+** Multi-tenant isolation, built-in auth, OIDC SSO and audit logging
- **+** Publishes benchmark vs LightRAG: accuracy tied, warm query p50 82 ms vs 993 ms
- **−** Evidence recall trails Python LightRAG (0.932 vs 0.949) in its own benchmark
- **−** Graph extraction needs LLM calls per chunk, adding ingestion cost and time
- **−** Quickstart requires Docker; Ollama path pulls multiple GB of models
- **−** Upgrades need an explicit `edgequake migrate`; the API never migrates

<sub>GPU optional · Docker + Compose · Needs PostgreSQL 16/17/18, pgvector, Apache AGE, Docker · Models: OpenAI, Anthropic, Gemini, Mistral, Ollama · port 3000 · [Repo](https://github.com/raphaelmansuy/edgequake) · [📖 Docs ↗](https://github.com/raphaelmansuy/edgequake/blob/edgequake-main/docs/README.md) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/edgequake/)</sub>

<a name="smart-second-brain"></a>
### #&#8288;42 [smart-second-brain](https://github.com/s2b-dev/smart-second-brain) <sub>score [71](../README.md#-how-we-rank "Score 71/100. Adoption: niche (15) · Freshness: active (100) · Maintenance: healthy (94) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.4k · MIT · Dec 2026</sub>

**Obsidian plugin adding hybrid search, a topic graph and an AI agent.**

Smart Second Brain is an Obsidian community plugin that adds keyword plus semantic search, a graph that groups notes into topics from links, tags and content, and an agent that reads and writes notes. Search and the graph work without any AI provider; an embedding model and a provider unlock semantic features and the agent. Agents support skills, memory, MCP and live widgets such as charts and dashboards.

- **+** Search and Smart Graph work immediately with no AI provider configured
- **+** No telemetry; notes only go to providers you configure
- **+** Runs on both Obsidian desktop and mobile
- **+** Agent supports MCP, skills, memory and integrations with other plugins
- **−** Requires Obsidian; not usable on plain Markdown folders without it
- **−** Daily update check contacts GitHub unless disabled in settings
- **−** README names no supported providers or local model backends
- **−** Much of the code is written with AI coding agents

<sub>Needs Obsidian, Embedding model (optional), AI provider (optional, for agent) · [Repo](https://github.com/s2b-dev/smart-second-brain) · [📖 Docs ↗](https://smartsecondbrain.dev/start/installation/) · [🌐 Site ↗](https://smartsecondbrain.dev) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/smart-second-brain/)</sub>

<a name="sag-wiki"></a>
### #&#8288;43 [sag-wiki](https://github.com/zleap-ai/sag-wiki) <sub>score [70](../README.md#-how-we-rank "Score 70/100. Adoption: niche (25) · Freshness: active (100) · Maintenance: healthy (99) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.8k · MIT · Dec 2026</sub>

**Local file knowledge base with LLM-free indexing and cited Q&A.**

SAG-Wiki is a Tauri desktop app and Rust CLI that indexes local folders into a SQLite-backed index without embeddings or LLM calls, then searches them with its own SAG2 retrieval method. Cited Q&A uses a decision model and an answer model you configure. A bundled Skill lets Claude Code, Codex and OpenCode query the same index, and the CLI can serve a browser UI on Linux.

- **+** Indexing needs no embeddings or LLM calls; README claims about 200 ms per million characters
- **+** No separate database to install; index is local SQLite
- **+** CLI works without the desktop app and ships an agent Skill for three agents
- **+** Imports Notion, GitHub, GitLab, Feishu, RSS and chat or note exports, plus local files
- **−** In-depth retrieval and Q&A send passages to external model providers you configure
- **−** Desktop installers are for macOS and Windows only; Linux uses the CLI and web service
- **−** OCR, image recognition and audio/video transcription are optional downloads
- **−** Linux web service uses plain HTTP; access code is off by default

<sub>no GPU · Needs Node.js 18+ (npm CLI), Jev-compatible decision model, Answer LLM API · Models: Jev-compatible decision model (custom base URL), Configurable answer model via provider API key · port 24681 · [Repo](https://github.com/zleap-ai/sag-wiki) · [📖 Docs ↗](https://github.com/Zleap-AI/SAG-Wiki/blob/main/docs/en/README.md) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/sag-wiki/)</sub>

<a name="data-analysis-agent"></a>
### #&#8288;44 [data-analysis-agent](https://github.com/zafer-liu/data-analysis-agent) <sub>score [69](../README.md#-how-we-rank "Score 69/100. Adoption: known (40) · Freshness: active (100) · Maintenance: healthy (92) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.6k · custom license · Dec 2026</sub>

**Flask app that turns plain-language questions into SQL, charts and reports.**

Python/Flask web app where you upload Excel or CSV files, or connect SQLite, MySQL, PostgreSQL or SQL Server, and ask questions in plain language. It generates SQL, streams progress over SSE, picks from 41 chart types, and exports Excel, Word or PowerPoint. Models are any OpenAI-compatible API, with MCP tools, a knowledge base and slash commands such as /sql, /kmeans and /tree.

- **+** Supports Excel/CSV uploads plus SQLite, MySQL, PostgreSQL and SQL Server connections
- **+** 41 chart types and export to Excel, Word and PowerPoint
- **+** Built-in statistics commands: K-Means, decision tree, winsorizing, trimming
- **+** Runs from source with python app.py, no cloud login required
- **−** License is CC BY-NC 4.0, non-commercial, so not usable for commercial deployments
- **−** Windows installer v1.5.0 still depends on a retired cloud login service
- **−** DuckDB and Spark support are only planned; GPU compute is labelled Planned
- **−** README carries several sponsor promotions and affiliate links

<sub>no GPU · Docker + Compose · Needs Python 3.10+, LLM API (OpenAI-compatible) · Models: OpenAI, DeepSeek, AtlasCloud, OpenAI-compatible APIs, local OpenAI-compatible services · port 5001 · [Repo](https://github.com/zafer-liu/data-analysis-agent) · [🌐 Site ↗](https://sage-agent.online/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/data-analysis-agent/)</sub>

<a name="llmware"></a>
### #&#8288;45 [llmware](https://github.com/llmware-ai/llmware) <sub>score [67](../README.md#-how-we-rank "Score 67/100. Adoption: widely used (82) · Freshness: active (100) · Maintenance: patchy (40) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 15k · Apache-2.0 · Oct 2026</sub>

**Python framework for RAG pipelines with a catalog of 300+ local models.**

llmware is a Python library that combines a model catalog (300+ models in GGUF, OpenVINO, ONNXRuntime, PyTorch and Hugging Face formats, plus OpenAI, Anthropic and Google APIs) with a RAG pipeline. The pipeline parses mixed document types into libraries, embeds them into a chosen vector DB, and runs text, semantic or hybrid queries. It also ships its own 1-7B BLING, DRAGON and SLIM models for laptop-scale inference.

- **+** One ModelCatalog interface across GGUF, OpenVINO, ONNXRuntime, PyTorch and cloud APIs
- **+** Ingests pdf, docx, pptx, xlsx, csv, html, wav and images through one add_files call
- **+** Mix and match embedding models and vector DBs per library, such as Milvus or ChromaDB
- **+** Includes post-inference evidence checks against the attached source material
- **−** Library only; no web UI or server is described in the README
- **−** Needs a text-collection database and vector DB; setup details are not in the excerpt
- **−** RAG examples lean on llmware's own finetuned 1-7B models, so quality on other models is unknown
- **−** No Docker or compose files detected in the repository

<sub>GPU optional · Needs Milvus, ChromaDB · Models: GGUF, OpenVINO, ONNXRuntime, ONNXRuntime-QNN, PyTorch · [Repo](https://github.com/llmware-ai/llmware) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/llmware/)</sub>

<a name="opendeepwiki"></a>
### #&#8288;46 [opendeepwiki](https://github.com/aidotnet/opendeepwiki) <sub>score [67](../README.md#-how-we-rank "Score 67/100. Adoption: popular (52) · Freshness: active (100) · Maintenance: patchy (48) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.7k · MIT · Dec 2026</sub>

**Generates wiki-style docs and chat for Git repos, with per-repo MCP endpoints.**

OpenDeepWiki ingests Git URLs, ZIP archives or local directories and uses configured LLMs to generate READMEs, wiki catalogs, document pages, translations and mind maps. The ASP.NET Core (.NET 10) backend and Next.js 16 frontend publish the result as a public site and reuse it for a chat assistant, embedded chat and repository-scoped MCP endpoints. An admin console manages users, roles, API keys and AI providers.

- **+** Accepts Git URLs, ZIP uploads and approved local directories as sources
- **+** Per-repo MCP endpoints at /api/mcp/{owner}/{repo}
- **+** Separate model bindings for catalog, content and translation; translation falls back to content model
- **+** SQLite by default, PostgreSQL supported via compose.pgsql.yaml
- **−** Needs an external LLM API key; local model setup is not documented beyond optional Graphify Ollama
- **−** Seeded default admin credentials must be changed manually before real use
- **−** Several moving parts: .NET backend, Next.js web app, background workers
- **−** Enterprise support and pricing exist; the split with the MIT edition is unclear

<sub>no GPU · Compose · Needs LLM API (OpenAI-compatible endpoint), SQLite or PostgreSQL, Docker Compose · Models: OpenAI-compatible APIs, Ollama (Graphify only) · port 3000 · [Repo](https://github.com/aidotnet/opendeepwiki) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/opendeepwiki/)</sub>

<a name="synthadoc"></a>
### #&#8288;47 [synthadoc](https://github.com/axoviq-ai/synthadoc) <sub>score [67](../README.md#-how-we-rank "Score 67/100. Adoption: niche (29) · Freshness: active (100) · Maintenance: healthy (96) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.0k · AGPL-3.0 · Dec 2026</sub>

**LLM wiki engine that compiles documents into cited, self-maintaining Markdown.**

Synthadoc ingests PDFs, spreadsheets, slides, web pages, images, video and Word files, and has an LLM synthesize them into a cross-linked Markdown wiki usable in Obsidian. Claims carry ^[file:L-L] source-line citations, contradictions are flagged at ingest, and every ingest, query and cost event is logged to an audit database. It exposes a CLI, REST API, web UI and a 12-tool MCP server, and works with Gemini, Anthropic, OpenAI, DeepSeek, Ollama and others.

- **+** Source-line citations on claims, with an on-demand check that cited lines support them
- **+** Contradiction detection at ingest; active pages are protected from being overwritten
- **+** Immutable audit.db plus soft-warn and hard-gate cost thresholds and a 3-layer cache
- **+** Output is plain Markdown with YAML frontmatter, readable without the tool running
- **−** AGPL-3.0 license may restrict embedding in proprietary products
- **−** Citation quality depends on the model; weaker models trigger missing-citation warnings
- **−** Needs an LLM API or local Ollama; synthesis cost is paid at ingest
- **−** Labelled Community Edition, but the README excerpt does not say what other editions add

<sub>GPU optional · Docker · Needs Python 3.11+, LLM provider API or local Ollama, Obsidian (optional) · Models: Gemini, Anthropic Claude, OpenAI, DeepSeek, MiniMax · [Repo](https://github.com/axoviq-ai/synthadoc) · [📖 Docs ↗](https://github.com/axoviq-ai/synthadoc/blob/main/docs/user-quick-start-guide.md) · [🌐 Site ↗](https://axoviq.com/resources/synthadoc) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/synthadoc/)</sub>

<a name="helix-foundry"></a>
### #&#8288;48 [helix-foundry](https://github.com/helixdb/helix-foundry) <sub>score [66](../README.md#-how-we-rank "Score 66/100. Adoption: known (36) · Freshness: active (100) · Maintenance: fair (60) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.4k · Apache-2.0 · Dec 2026</sub>

**Knowledge graph builder that turns company data into a queryable ontology.**

Helix Foundry connects databases, SaaS tools and documents, has an agent draft an ontology over them, and loads it into HelixDB as one graph. Each value links back to its source row or document quote, and an Analyst answers questions with cited sources and charts. Runs hosted on Helix Cloud or locally via Docker Compose, with a Go backend and Next.js site.

- **+** Every loaded value traces back to a table row or document quote
- **+** Connectors for PostgreSQL, MySQL, S3, Stripe, GitHub, Slack, Notion and more
- **+** Incremental syncs, with change capture for PostgreSQL and MySQL where allowed
- **+** Works with Claude, OpenAI, Bedrock, Ollama, LM Studio or any OpenAI-compatible server
- **−** Local install has no sign-in; single-user and must not be exposed
- **−** Drafting, uploads and questions do nothing until an AI provider is configured
- **−** Ontology agent drafts need manual review before a version is made current
- **−** docker compose down -v deletes data and the key sealing stored credentials

<sub>GPU optional · Docker + Compose · Needs Docker Compose v2, HelixDB, MySQL, Ollama or LM Studio or a cloud LLM API key · Models: Claude, OpenAI, Azure OpenAI, Amazon Bedrock, Cohere · port 3000 · [Repo](https://github.com/helixdb/helix-foundry) · [▶️ Demo ↗](https://foundry.helix-db.com/login?return_to=%2Fontology%2Fsample) · [📖 Docs ↗](https://docs.helix-db.com/foundry) · [🌐 Site ↗](https://foundry.helix-db.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/helix-foundry/)</sub>

<a name="company-research-agent"></a>
### #&#8288;49 [company-research-agent](https://github.com/guy-hartstein/company-research-agent) <sub>score [66](../README.md#-how-we-rank "Score 66/100. Adoption: known (35) · Freshness: active (100) · Maintenance: healthy (83) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.3k · Apache-2.0 · Oct 2026</sub>

**Turns a company name into a source-backed research briefing with PDF export.**

FastAPI backend and React UI that run a research graph (analyzers, collector, curator, briefing, editor) over a company name. It uses Tavily for search and relevance scoring, and an LLM from OpenRouter, OpenAI or Gemini for queries, briefings and editing. Progress streams to the browser over server-sent events, and finished reports can be exported as PDF.

- **+** Any OpenRouter model selectable in Settings, with direct OpenAI/Gemini keys as fallback
- **+** REST API with SSE progress stream and a PDF generation endpoint
- **+** MongoDB is optional; the tool runs without a database
- **+** Includes setup.sh and docker compose for the API (8000) and UI (5174)
- **−** Requires a Tavily API key and a hosted LLM key; no local model path described
- **−** Single-purpose company briefings, not general document Q&A or search
- **−** Without MongoDB, jobs and reports are not persisted
- **−** Location autocomplete needs a separate Google Maps API key

<sub>no GPU · Docker + Compose · Needs Tavily API, OpenRouter or OpenAI API, MongoDB (optional), Google Maps API (optional) · Models: OpenRouter catalog, OpenAI, Gemini · port 5174 · [Repo](https://github.com/guy-hartstein/company-research-agent) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/company-research-agent/)</sub>

<a name="docling-serve"></a>
### #&#8288;50 [Docling Serve](https://github.com/docling-project/docling-serve) <sub>score [66](../README.md#-how-we-rank "Score 66/100. Adoption: niche (28) · Freshness: active (100) · Maintenance: healthy (83) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.0k · MIT · Dec 2026</sub>

**HTTP API server that converts documents to structured text using Docling.**

Docling Serve wraps the Docling document conversion toolkit in a FastAPI service. You POST sources, such as HTTP URLs, to a v1 endpoint like /v1/convert/source and get converted documents back. It installs via pip or container images for CPU, CUDA 12.8 and CUDA 13.0, and includes OpenAPI docs and an optional UI playground.

- **+** Published images for CPU, CUDA 12.8 and CUDA 13.0, on ghcr.io and quay.io
- **+** Ships OpenAPI docs at /docs and an optional /ui playground for testing conversions
- **+** Installs with pip install docling-serve or runs as a single container on port 5001
- **+** Stable v1 API with a documented migration guide
- **−** Container images are large: 4.4 GB CPU, 11.4 GB for the CUDA 12.8 build
- **−** CUDA images have no latest tag, so versions must be pinned explicitly
- **−** Slim images without bundled model weights are only announced as coming soon

<sub>GPU optional · Docker · Needs Docling, PyTorch · port 5001 · [Repo](https://github.com/docling-project/docling-serve) · [📖 Docs ↗](https://github.com/docling-project/docling-serve/blob/main/docs/README.md) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/docling-serve/)</sub>

<a name="deepwiki-open"></a>
### #&#8288;51 [DeepWiki-Open](https://github.com/asyncfuncai/deepwiki-open) <sub>score [65](../README.md#-how-we-rank "Score 65/100. Adoption: widely used (86) · Freshness: active (100) · Maintenance: patchy (32) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 19k · MIT · Nov 2026</sub>

**Generates browsable wikis with diagrams from Git repositories.**

DeepWiki-Open takes a GitHub, GitLab or Bitbucket repository, analyzes the code structure, and generates documentation, diagrams and a navigable wiki, plus a codemap for guided tours. The README documents a Helm chart that runs the published ghcr.io image, reads provider keys (Google, OpenAI) from a Secret and keeps ~/.adalflow on a PVC.

- **+** Accepts GitHub, GitLab and Bitbucket repositories as input
- **+** Produces diagrams and a codemap, not only text documentation
- **+** Helm chart and published container image for Kubernetes
- **+** MIT licensed, with Docker and Compose files included
- **−** README gives no local setup steps beyond the Helm chart
- **−** Helm example needs external provider API keys (Google, OpenAI)
- **−** README lists no supported models or hardware requirements
- **−** README points to a separate 2.0 version at grok-wiki.com

<sub>Docker + Compose · Needs GOOGLE_API_KEY, OPENAI_API_KEY, Kubernetes (optional, Helm) · Models: Google, OpenAI · port 3000 · [Repo](https://github.com/asyncfuncai/deepwiki-open) · [🌐 Site ↗](https://grok-wiki.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/deepwiki-open/)</sub>

<a name="sentrysearch"></a>
### #&#8288;52 [sentrysearch](https://github.com/ssrajadh/sentrysearch) <sub>score [65](../README.md#-how-we-rank "Score 65/100. Adoption: popular (59) · Freshness: active (100) · Maintenance: fair (57) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.6k · Apache-2.0 · Nov 2026</sub>

**Semantic search over video footage that returns trimmed clips from text or image queries.**

SentrySearch splits videos into overlapping chunks, embeds them with Gemini, Alibaba DashScope, LiteLLM or a local Qwen3-VL-Embedding model, and stores vectors in a local ChromaDB. Text or image queries are matched against the chunks, and the top match is trimmed from the source file with ffmpeg. It also offers anomaly-based highlights, VLM reranking, and MLX support on Apple Silicon.

- **+** Several backends: Gemini, qwen-cloud, LiteLLM, local PyTorch, and MLX for Apple Silicon
- **+** Fully local option keeps footage on your machine; vectors stored in local ChromaDB
- **+** Auto-trims matching clips; supports image queries, reranking and anomaly highlights
- **+** Backend and model auto-detected from the index; separate indexes avoid mixing embeddings
- **−** Default Gemini backend sends video chunks to a cloud API and costs money
- **−** Requires Python 3.11 or 3.12; PyTorch wheels block 3.13+
- **−** Local backend is impractical on CPU-only or Intel Macs
- **−** MLX backend does not support --rerank; LiteLLM backend also lacks it

<sub>GPU optional · Needs ffmpeg, ChromaDB, uv, Gemini API (default backend) · Models: Gemini Embedding, Qwen3-VL-Embedding 2B/8B, qwen3-vl-embedding (DashScope), LiteLLM gateways, MLX 4-bit · [Repo](https://github.com/ssrajadh/sentrysearch) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/sentrysearch/)</sub>

<a name="morphik"></a>
### #&#8288;53 [Morphik](https://github.com/morphik-org/morphik-core) <sub>score [64](../README.md#-how-we-rank "Score 64/100. Adoption: popular (52) · Freshness: active (100) · Maintenance: patchy (47) · Agent-ready: minimal (40) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.7k · custom license · Nov 2026</sub>

**Multimodal retrieval engine for visually rich PDFs, images and video.**

Morphik Core is a retrieval engine for visually rich documents: it embeds page images with ColPali so charts, tables and diagrams are searchable through one endpoint covering PDFs, images and video, and extracts metadata such as bounding boxes and labels by rules. It is used via a Python SDK, REST API, MCP or the Console web UI. Self-hosting is documented separately and offered with limited support.

- **+** ColPali retrieval over page images instead of extracted text
- **+** One search endpoint for images, PDFs and video
- **+** Rule-based metadata extraction with bounding boxes and classification
- **+** Python SDK, REST API and MCP access
- **−** BSL 1.1: commercial use above US $2,000 per month revenue needs a paid key
- **−** Self-hosted deployments get no full support from the maintainers
- **−** README centers on the hosted dev.morphik.ai service, not self-hosting
- **−** Parent company now focuses on back-office AI workers; Core is a side product

<sub>no GPU · Docker + Compose · Compose runs Redis, PostgreSQL, Ollama · Models: ColPali multimodal embeddings · [Repo](https://github.com/morphik-org/morphik-core) · [▶️ Demo ↗](https://dev.morphik.ai) · [📖 Docs ↗](https://dev.morphik.ai/docs) · [🌐 Site ↗](https://morphik.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/morphik/)</sub>

<a name="orcah-studio"></a>
### #&#8288;54 [orcah-studio](https://github.com/iliashad/orcah-studio) <sub>score [64](../README.md#-how-we-rank "Score 64/100. Adoption: niche (27) · Freshness: active (100) · Maintenance: healthy (87) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.9k · AGPL-3.0 · Nov 2026</sub>

**Self-hosted video library indexer with natural-language scene search.**

Orcah Studio (formerly Edit Mind) watches a folder of video files and indexes them with Whisper transcription, face recognition, object and text detection, and scene analysis. Embeddings go into ChromaDB, so you can search whole videos or single scenes in natural language. It runs as a Docker Compose stack with a React Router web app, a BullMQ job service, a Python ML service and PostgreSQL. The README says it is not yet production-ready.

- **+** Searches by spoken words, objects, faces and text, down to individual scenes
- **+** Folder watcher queues new video files automatically for analysis
- **+** Uses local Ollama or Gemini for the NLP step, or neither
- **+** Installer script and a CUDA compose file are provided
- **−** README states it is in active development and not production-ready
- **−** Runs several services: web app, job service, ML service, ChromaDB, PostgreSQL
- **−** AGPL-3.0 license adds obligations for network-hosted modified versions
- **−** Native macOS app is a separate paid product at orcah.app

<sub>GPU optional · Docker + Compose · Needs Docker Compose, PostgreSQL, ChromaDB, Ollama or Gemini API (optional) · Models: OpenAI Whisper, Ollama (qwen2.5:7b-instruct), Google Gemini · port 3745 · [Repo](https://github.com/iliashad/orcah-studio) · [🌐 Site ↗](https://orcah.app) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/orcah-studio/)</sub>

<a name="opencontracts"></a>
### #&#8288;55 [opencontracts](https://github.com/open-source-legal/opencontracts) <sub>score [63](../README.md#-how-we-rank "Score 63/100. Adoption: niche (20) · Freshness: active (100) · Maintenance: fair (75) · Agent-ready: minimal (40) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.6k · MIT · Dec 2026</sub>

**Document corpus platform with annotation, citation graph, extraction and MCP server.**

OpenContracts organizes documents into versioned corpuses, resolves citations between them into a graph, and lets teams annotate PDFs and text with custom label schemas. It adds PydanticAI-based agents, Celery-driven structured extraction into a spreadsheet-style grid, and an MCP server at /mcp/. A GraphQL and REST API and a React frontend sit on the same data.

- **+** Exposes each corpus over MCP (/mcp/, /mcp/me/) with search, annotation and citation tools
- **+** Fieldset extraction runs across a corpus on Celery workers, with approve/reject per cell
- **+** Pluggable parser, embedder and thumbnailer; PDF text mapped to coordinates via PAWLS
- **+** Versioned, forkable corpuses with folder hierarchy and fine-grained permissions
- **−** Full stack needs several services (Django, Postgres, Celery, frontend) via docker compose
- **−** Collects anonymous usage telemetry by default; backend opt-out is required
- **−** Heavier than a simple chat-with-PDF tool; built around annotation workflows

<sub>GPU optional · Needs Docker Compose, PostgreSQL, Celery, Gotenberg · Models: PydanticAI-based agents · port 3000 · [Repo](https://github.com/open-source-legal/opencontracts) · [▶️ Demo ↗](https://contracts.opensource.legal) · [📖 Docs ↗](https://open-source-legal.github.io/OpenContracts/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/opencontracts/)</sub>

<a name="trustgraph"></a>
### #&#8288;56 [trustgraph](https://github.com/trustgraph-ai/trustgraph) <sub>score [62](../README.md#-how-we-rank "Score 62/100. Adoption: known (50) · Freshness: active (100) · Maintenance: fair (57) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.5k · Apache-2.0 · Dec 2026</sub>

**Ontology-grounded GraphRAG runtime with SHACL query policies and PROV-O audit trails.**

TrustGraph extracts RDF triples from documents using your OWL ontology, stores them in named graphs with PROV-O lineage, and serves them through GraphRAG, SPARQL 1.1, a REST/WebSocket API and an MCP server. Access policies are written as SHACL-AF shapes and evaluated per node on each query. It runs as a set of containers backed by Cassandra, Qdrant and a message queue (Pulsar or RabbitMQ).

- **+** Built on W3C standards: RDF, OWL, SHACL, PROV-O, SPARQL 1.1, Turtle/TriG export
- **+** Per-query SHACL-AF policy filtering with audit events (Allowed, Filtered, Violation)
- **+** Extraction validated against ontology domain, range and subclass constraints
- **+** Supports many LLM providers, including Ollama, vLLM, llama.cpp, Bedrock and Azure
- **−** Multi-service stack: needs Cassandra, Qdrant, Pulsar or RabbitMQ and object storage
- **−** Not a full OWL reasoner; ontologies only guide extraction and constraint checks
- **−** Kafka messaging backend is marked experimental
- **−** Deployment goes through generated compose or Kubernetes files, not a single binary

<sub>GPU optional · Docker · Needs Cassandra, Qdrant, Apache Pulsar or RabbitMQ, S3-compatible object storage, Docker, Podman or Kubernetes · Models: OpenAI-compatible, Claude, Gemini, AWS Bedrock, Azure · [Repo](https://github.com/trustgraph-ai/trustgraph) · [📖 Docs ↗](https://docs.trustgraph.ai) · [🌐 Site ↗](https://trustgraph.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/trustgraph/)</sub>

<a name="papersgpt-for-zotero"></a>
### #&#8288;57 [papersgpt-for-zotero](https://github.com/papersgpt/papersgpt-for-zotero) <sub>score [62](../README.md#-how-we-rank "Score 62/100. Adoption: known (41) · Freshness: active (100) · Maintenance: fair (65) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.7k · AGPL-3.0 · Dec 2026</sub>

**Zotero plugin for chatting with PDFs and searching your whole library.**

PapersGPT is a Zotero plugin (.xpi) that indexes PDFs locally and answers questions over a single paper, a selection, or the entire library, with click-to-jump citations. It adds Literature Radar for daily digests from arXiv, PubMed and other sources, AutoPilot for batch-reading collections into Zotero Notes, and an MCP server. Models can be 30+ cloud LLMs, built-in local models, Ollama, or any OpenAI-compatible endpoint.

- **+** Parsing, indexing and search run locally; local LLMs work fully offline
- **+** Benchmark: 10,000 PDFs indexed in about 7 minutes, 19.5 ms average query
- **+** Works with Ollama, custom OpenAI-compatible endpoints, or built-in Hugging Face local models
- **+** Exposes the Zotero library to Claude Desktop, Cursor and other clients via MCP
- **−** Tied to Zotero 7 to 10; unusable outside Zotero
- **−** README points to 'Professional' capabilities on the website, so free versus paid scope is unclear
- **−** Indexing 10,000 PDFs used 2.21 GB RSS and 901 MB of index
- **−** Download links in the README point to different versions (v2.1.0 and v2.2.0)

<sub>GPU optional · Needs Zotero 7+, Ollama (optional) · Models: OpenAI, Claude, Gemini, DeepSeek, Grok · [Repo](https://github.com/papersgpt/papersgpt-for-zotero) · [📖 Docs ↗](https://www.papersgpt.com/quickstart) · [🌐 Site ↗](https://www.papersgpt.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/papersgpt-for-zotero/)</sub>

<a name="bm25s"></a>
### #&#8288;58 [bm25s](https://github.com/xhluca/bm25s) <sub>score [62](../README.md#-how-we-rank "Score 62/100. Adoption: niche (26) · Freshness: active (100) · Maintenance: healthy (82) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.8k · MIT · Dec 2026</sub>

**Python BM25 library using eagerly computed sparse scores in NumPy.**

bm25s is a Python library for BM25 lexical ranking. It precomputes scores for every document token into sparse matrices, so queries are fast, and it needs only NumPy, with no Java or PyTorch. It includes a tokenizer with stemming and stopwords, five BM25 variants, a CLI, mmap index loading and Hugging Face Hub save/load.

- **+** Only NumPy required; no Java or PyTorch dependency
- **+** Supports Lucene, Robertson, ATIRE, BM25L and BM25+ variants
- **+** mmap loading keeps large indices out of RAM
- **+** Includes CLI, CSV/JSONL loading and Hugging Face Hub index sharing
- **−** Lexical matching only; no embeddings or hybrid search built in
- **−** Library only; no server, UI or REST API
- **−** Retrieval is position-based, so corpus order must match the index
- **−** Scores are precomputed at index time, so changes mean re-indexing

<sub>no GPU · Needs numpy, PyStemmer (optional), numba (optional), huggingface_hub (optional) · [Repo](https://github.com/xhluca/bm25s) · [🌐 Site ↗](https://bm25s.github.io) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/bm25s/)</sub>

<a name="llm-wiki-agent"></a>
### #&#8288;59 [llm-wiki-agent](https://github.com/samuraigpt/llm-wiki-agent) <sub>score [61](../README.md#-how-we-rank "Score 61/100. Adoption: popular (53) · Freshness: active (100) · Maintenance: weak (26) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.8k · MIT · Dec 2026</sub>

**Coding-agent skill that builds an interlinked markdown wiki from ingested documents.**

A set of schema files (CLAUDE.md, AGENTS.md, GEMINI.md) and Claude Code slash commands that make a coding agent ingest documents from raw/ into a markdown wiki with source, entity, concept and synthesis pages. It also lints for orphans and contradictions, and builds a vis.js graph.html from wikilinks plus agent-inferred edges. Non-markdown files are converted with markitdown.

- **+** Output is plain markdown in a git repo, browsable in Obsidian
- **+** Works with Claude Code, Codex, OpenCode and Gemini CLI via per-agent schema files
- **+** Flags contradictions at ingest and lints for orphans and broken links
- **+** Graph build is SHA256-cached and outputs a self-contained graph.html, no server
- **−** Requires a separate coding agent; the skill does nothing on its own
- **−** Standalone tools/ scripts need ANTHROPIC_API_KEY; no other provider is documented
- **−** Wiki quality depends on the agent's reading; no accuracy figures given
- **−** No published release and no multi-user or web UI

<sub>no GPU · Needs Claude Code, Codex, OpenCode or Gemini CLI, markitdown, NetworkX, ANTHROPIC_API_KEY (standalone tools/ scripts) · Models: Claude, Codex, Gemini CLI · [Repo](https://github.com/samuraigpt/llm-wiki-agent) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/llm-wiki-agent/)</sub>

<a name="pyserini"></a>
### #&#8288;60 [pyserini](https://github.com/castorini/pyserini) <sub>score [61](../README.md#-how-we-rank "Score 61/100. Adoption: known (33) · Freshness: active (100) · Maintenance: fair (69) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.2k · Apache-2.0 · Dec 2026</sub>

**Python toolkit for reproducible sparse and dense retrieval research.**

Pyserini is a Python toolkit for first-stage retrieval in IR research. It wraps Anserini (Lucene) for BM25 and learned sparse models such as uniCOIL and SPLADE, and Faiss for dense models such as DPR, Contriever and BGE, with hybrid fusion. It ships prebuilt indexes, queries, relevance judgments and evaluation scripts for MS MARCO, BEIR and other collections, and offers a REST API and an MCP server.

- **+** Prebuilt indexes and two-click reproductions for MS MARCO, BEIR, BRIGHT, MIRACL and more
- **+** BM25, learned sparse, dense and hybrid retrieval behind one Python API
- **+** Can index your own corpus as BM25, sparse vector or dense vector indexes
- **+** Ships a REST API and MCP server, plus Index Reader, Analyzer and Query Builder APIs
- **−** Needs Java 21 and Python 3.12, with PyTorch and Faiss installed separately
- **−** Research-oriented first-stage retrieval; no built-in answer generation or chat UI
- **−** README notes dependency version mismatches as a source of install problems
- **−** Some prebuilt corpora are large, up to 72 GB for MS MARCO V2 doc uniCOIL

<sub>GPU optional · Needs Java 21, Anserini (Lucene 10.5.0), Faiss, PyTorch · Models: BM25, uniCOIL, SPLADE, DPR, Contriever · [Repo](https://github.com/castorini/pyserini) · [📖 Docs ↗](https://castorini.github.io/pyserini/2cr/beir.html) · [🌐 Site ↗](http://anserini.io/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/pyserini/)</sub>

<a name="academic-commercialization-agent"></a>
### #&#8288;61 [academic-commercialization-agent](https://github.com/shuxiachai/academic-commercialization-agent) <sub>score [61](../README.md#-how-we-rank "Score 61/100. Adoption: niche (1) · Freshness: active (100) · Maintenance: fair (77) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 800 · MIT · Dec 2026</sub>

**Multi-agent pipeline that scores a paper's commercialization readiness, with citations.**

Takes a research topic or paper PDF and runs deterministic source retrieval, then six LLM stages (academic, patent, market, writer, reviewer, scorer) over a frozen source registry. It outputs a scorecard for TRL, MRL, patents, market access and evidence confidence, with the weighted total computed by code. Built on CrewAI and FastAPI, with a browser UI, a CLI, checkpoint resume and published benchmark protocols.

- **+** Weighted score is computed by code; LLM stages only reason over a frozen source registry
- **+** Interrupted runs resume from the last validated checkpoint as a new linked run
- **+** Publishes benchmark protocols and failures, including TRL scores compressed toward 7
- **+** Hosted sample reports can be read without a key or sign-up
- **−** Needs your own LLM key plus a Tavily or Serper key; runs incur provider cost
- **−** Must run as a single application replica with one Uvicorn worker
- **−** A valid citation ID does not show the source supports the claim
- **−** Held-out TRL checks landed 21/30 and 25/30 in range, so scores are coarse

<sub>no GPU · Docker + Compose · Needs Tavily or Serper search API key, LLM provider API key, uv, Python 3.11 or 3.12 · Models: Qwen (DashScope), DeepSeek, Anthropic, OpenAI · port 8000 · [Repo](https://github.com/shuxiachai/academic-commercialization-agent) · [▶️ Demo ↗](https://academic-agent.cc/samples) · [📖 Docs ↗](https://github.com/shuxiachai/academic-commercialization-agent/blob/main/docs/README.md) · [🌐 Site ↗](https://academic-agent.cc) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/academic-commercialization-agent/)</sub>

<a name="vane"></a>
### #&#8288;62 [Vane](https://github.com/itzcrazykns/vane) <sub>score [60](../README.md#-how-we-rank "Score 60/100. Adoption: widely used (93) · Freshness: active (95) · Maintenance: weak (13) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 38k · MIT · Dec 2026</sub>

**Self-hosted AI answering engine with cited web search via SearxNG.**

Vane answers questions by running web searches through SearxNG and passing the results to a local model (Ollama, Lemonade, OpenAI-compatible servers) or a cloud model (OpenAI, Claude, Gemini, Groq). Answers come with cited sources. It has Speed, Balanced and Quality modes, source selection (web, discussions, academic), file upload Q&A, image and video search, and an HTTP search API. It is a Next.js app that keeps search history locally.

- **+** Default Docker image bundles SearxNG, so one command starts a working instance
- **+** Works with Ollama, OpenAI-compatible servers, OpenAI, Claude, Gemini and Groq
- **+** Answers include cited sources; three search modes trade speed for depth
- **+** Exposes an HTTP search API and a browser search-engine shortcut
- **−** Authentication is listed as an upcoming feature, so no built-in user accounts
- **−** Tavily and Exa search backends are not yet supported; SearxNG only
- **−** Own SearxNG needs JSON format and Wolfram Alpha enabled
- **−** Local model connections from Docker need manual host URL and bind address fixes

<sub>GPU optional · Docker + Compose · Needs SearxNG (bundled in default Docker image), Ollama or a cloud LLM provider API · Models: Ollama, Lemonade, OpenAI-compatible servers, OpenAI, Anthropic Claude · port 3000 · [Repo](https://github.com/itzcrazykns/vane) · [📖 Docs ↗](https://github.com/ItzCrazyKns/Vane/tree/master/docs/installation) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/vane/)</sub>

<a name="obsidian-smart-connections"></a>
### #&#8288;63 [obsidian-smart-connections](https://github.com/brianpetro/obsidian-smart-connections) <sub>score [60](../README.md#-how-we-rank "Score 60/100. Adoption: popular (64) · Freshness: active (100) · Maintenance: patchy (38) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 5.6k · custom license · Nov 2026</sub>

**Obsidian plugin that finds related notes using local embeddings.**

Smart Connections is an Obsidian community plugin that indexes a vault with a bundled local embedding model and lists notes semantically related to the current one. It also has a Lookup view for semantic search, drag-to-link results, and a Send to Smart Context action that copies connected note content for use in any AI chat. Inline connections, configurable ranking and Bases integration are in paid Pro plugins.

- **+** Bundled local embedding model; no API key, extra app or CLI required
- **+** Embeddings are created locally by default, and it works offline
- **+** Works on Obsidian mobile as well as desktop
- **+** Connections view supports pinning, hiding and dragging results in as links
- **−** Inline and footer connections, ranking algorithms and Bases integration require paid Pro
- **−** Core is source-available, not a standard open-source license
- **−** Runs only inside Obsidian; not a standalone search tool
- **−** Semantic matching can omit notes that contain the exact query text

<sub>no GPU · Needs Obsidian · Models: bundled local embedding model · [Repo](https://github.com/brianpetro/obsidian-smart-connections) · [📖 Docs ↗](https://smartconnections.app/smart-connections/) · [🌐 Site ↗](https://smartconnections.app/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/obsidian-smart-connections/)</sub>

<a name="deep-research-web-ui"></a>
### #&#8288;64 [deep-research-web-ui](https://github.com/anotiawang/deep-research-web-ui) <sub>score [60](../README.md#-how-we-rank "Score 60/100. Adoption: known (33) · Freshness: active (100) · Maintenance: healthy (100) · Agent-ready: none (0) (each out of 100, weighted). Penalty: no license. Click for how we rank.") · ⭐ 2.2k · no license · Dec 2026</sub>

**Web UI that turns a question into a cited research report.**

Nuxt app that has an LLM plan web searches, reads source pages, and writes a cited report alongside a search tree. Citations open an evidence panel, and follow-ups update the affected passages as a new history entry. It runs in Client Mode (keys in the browser) or Server Mode (keys in env vars, Docker image on port 3000).

- **+** Uses plain prompts, so OpenAI-compatible, Ollama, LiteLLM and DeepSeek endpoints work
- **+** Citation inspection with matched source excerpts; follow-ups keep the original report in history
- **+** Client Mode keeps keys and requests in the browser and can be deployed statically
- **+** Server Mode adds access password, search key rotation and HTTP/SOCKS outbound proxy
- **−** Needs an external web search provider such as Tavily, Firecrawl or Google PSE
- **−** History is stored only in the browser; export is manual
- **−** Public Server Mode exposes your keys unless NUXT_ACCESS_PASSWORD is set
- **−** SOCKS proxies do not cover the Tavily, Firecrawl and CRW SDKs

<sub>no GPU · Docker · Needs LLM provider API, Web search API (Tavily, Firecrawl, fastCRW, Google PSE, You.com, Serply or Parallel) · Models: OpenAI-compatible, SiliconFlow, DeepSeek, OpenRouter, Requesty · port 3000 · [Repo](https://github.com/anotiawang/deep-research-web-ui) · [▶️ Demo ↗](https://deep-research.ataw.top) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/deep-research-web-ui/)</sub>

<a name="ragent"></a>
### #&#8288;65 [ragent](https://github.com/nageoffer/ragent) <sub>score [59](../README.md#-how-we-rank "Score 59/100. Adoption: popular (58) · Freshness: active (100) · Maintenance: patchy (37) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.6k · Apache-2.0 · Dec 2026</sub>

**Java Agentic RAG platform with hybrid retrieval, MCP tools and admin console.**

Ragent is a Spring Boot 4 and React 18 application for document ingestion and question answering, built as seven Maven modules. It has two paths: a fixed workflow (query rewrite, intent tree, multi-channel retrieval) and an AgentScope ReAct agent that uses retrieval, MCP tools and skills. It adds model failover, Redis request queuing, Langfuse tracing, and user and admin UIs, and is positioned as a source-level reference for Java developers.

- **+** Vector, keyword, graph and web retrieval run in parallel, merged with RRF and rerank
- **+** Model tiers with first-packet probing, three-state circuit breaker and candidate failover
- **+** Agent write actions can require user confirmation; tools discovered via MCP servers
- **+** Includes user chat UI, admin console, trace viewer and Langfuse integration
- **−** README is in Chinese and much of it targets interview and résumé preparation
- **−** No Docker or compose files detected; setup follows a separate local-dev guide
- **−** Needs several services (Redis, RocketMQ, vector store); versions not listed in README
- **−** Two parallel pipelines (v1 workflow, v2 agent) add code to learn

<sub>Needs Redis, RocketMQ, Langfuse, MCP servers, vector database, object storage · Models: Chat, Embedding, Rerank, VLM, MCP tools · [Repo](https://github.com/nageoffer/ragent) · [▶️ Demo ↗](https://nageoffer.com/ragent/demo/) · [📖 Docs ↗](https://nageoffer.com/ragent/local-dev/) · [🌐 Site ↗](https://nageoffer.com/ragent) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/ragent/)</sub>

<a name="pagelm"></a>
### #&#8288;66 [pagelm](https://github.com/caviraoss/pagelm) <sub>score [59](../README.md#-how-we-rank "Score 59/100. Adoption: known (30) · Freshness: active (100) · Maintenance: fair (67) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.1k · custom license · Dec 2026</sub>

**Study app that turns documents into notes, flashcards, quizzes and podcasts.**

PageLM is a Node.js/TypeScript and React app, loosely modeled on NotebookLM. It takes uploaded PDF, DOCX, Markdown or TXT files and generates Cornell-style notes, flashcards, quizzes and TTS podcasts, with chat over the documents. It also has voice transcription, a homework planner, exam simulation and a debate mode. LLMs and embeddings are configurable across hosted providers and Ollama, with JSON file storage by default.

- **+** Works with many LLM providers, including Ollama, OpenRouter and a self-hosted LiteLLM gateway
- **+** Produces notes, flashcards, quizzes and podcasts from the same uploaded document
- **+** Default JSON storage, so no database is needed to start
- **+** Several TTS options for podcasts, including Edge TTS, ElevenLabs and Google TTS
- **−** Custom community license: commercial use or resale needs written permission
- **−** No tagged releases; setup is by cloning and running npm scripts
- **−** Podcast audio requires ffmpeg installed on the host
- **−** VoxCPM TTS integration uses the default voice only; no reference-audio cloning

<sub>GPU optional · Compose · Needs Node.js 21.18+, ffmpeg, Docker (optional), LLM or TTS provider API keys · Models: Ollama, OpenAI, Anthropic Claude, Google Gemini, xAI Grok · port 5173 · [Repo](https://github.com/caviraoss/pagelm) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/pagelm/)</sub>

<a name="ktx"></a>
### #&#8288;67 [ktx](https://github.com/kaelio/ktx) <sub>score [58](../README.md#-how-we-rank "Score 58/100. Adoption: niche (23) · Freshness: active (100) · Maintenance: patchy (49) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.7k · Apache-2.0 · Dec 2026</sub>

**Builds a semantic layer and wiki so agents query your warehouse accurately.**

ktx is a TypeScript CLI that ingests warehouse metadata, dbt/Looker/Metabase models and wiki content, then builds a semantic layer (YAML) and Markdown wiki. Agents query it through an MCP server or CLI, with full-text and semantic search. Metrics compile to read-only SQL, using a join graph that resolves fan and chasm traps.

- **+** Supports PostgreSQL, Snowflake, BigQuery, ClickHouse, MySQL, SQL Server, DuckDB, Athena, MongoDB and more
- **+** Ingests dbt, MetricFlow, LookML, Looker, Metabase, Sigma, Notion and Google Drive
- **+** Read-only warehouse connections; runs locally with no hosted service
- **+** Context is plain YAML and Markdown files that can be committed to git
- **−** Requires an LLM provider (Anthropic, Vertex AI, AI Gateway, Claude Code or Codex sign-in)
- **−** No local open-weight model backend listed among supported LLMs
- **−** Needs an existing SQL warehouse; not useful for one-off queries
- **−** Collects usage telemetry by default; opt-out is documented separately

<sub>no GPU · Needs Node.js/npm, LLM provider API or local Claude Code/Codex sign-in, SQL warehouse, Embeddings provider · Models: Anthropic API, Google Vertex AI, AI Gateway, Claude Code session, Codex · [Repo](https://github.com/kaelio/ktx) · [📖 Docs ↗](https://docs.kaelio.com/ktx/docs/) · [🌐 Site ↗](https://www.kaelio.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/ktx/)</sub>

<a name="seagoat"></a>
### #&#8288;68 [seagoat](https://github.com/kantord/seagoat) <sub>score [58](../README.md#-how-we-rank "Score 58/100. Adoption: niche (12) · Freshness: active (100) · Maintenance: healthy (81) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.3k · MIT · Dec 2026</sub>

**Local semantic and regex code search over your repository.**

SeaGOAT runs a local server that indexes a git repository into ChromaDB using its default embedding model, and answers natural-language or regex queries through the `gt` / `seagoat` CLI. Results combine vector matches with ripgrep keyword matches. An optional `--generative` flag sends results to an LLM: a local Ollama server by default, or OpenAI or MiniMax if configured.

- **+** Embeddings and vector store run locally; no remote API needed for search
- **+** Queries work during indexing, with regex results available immediately
- **+** One server instance serves multiple repositories and respects .gitignore
- **+** Cloud LLM providers are opt-in and read only from the global config
- **−** Indexes only a hard-coded list of file types (txt, md, py, C/C++, TS/JS, Go, Java, PHP, Ruby, HTML)
- **−** No built-in authentication; remote access needs a VPN or similar
- **−** macOS only partly tested; Windows support is listed as help needed
- **−** Indexing is deliberately throttled, so large repositories take a long time

<sub>no GPU · Needs Python 3.11-3.14, ripgrep, bat (optional), Ollama (optional, for --generative) · Models: ChromaDB default embedding model, Ollama (deepseek-r1:8b default), OpenAI (gpt-4o-mini default), MiniMax (MiniMax-M2.5 default) · port 31134 · [Repo](https://github.com/kantord/seagoat) · [📖 Docs ↗](https://kantord.github.io/SeaGOAT/latest/configuration/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/seagoat/)</sub>

<a name="open-glean"></a>
### #&#8288;69 [open-glean](https://github.com/hydra-db/open-glean) <sub>score [57](../README.md#-how-we-rank "Score 57/100. Adoption: niche (21) · Freshness: active (100) · Maintenance: patchy (47) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.6k · Apache-2.0 · Nov 2026</sub>

**Next.js workspace that answers with citations over a Hydra DB knowledge base.**

Open Glean is a Next.js front-end for Hydra DB. It retrieves context from your memories, files, saved webpages and connector-synced apps, then streams an answer with inline citations through any OpenAI-compatible LLM. It also has a Deep Research mode that plans a DAG of sub-questions, collection scoping, a knowledge-graph mindmap and in-app connector setup.

- **+** Deep Research splits questions into a DAG of sub-queries and merges sources into one citation list
- **+** Hydra keys sit in an AES-256-GCM httpOnly cookie, never in browser state
- **+** Works with any OpenAI-compatible endpoint, including local Ollama or LM Studio via an opt-in flag
- **+** Retrieval can be scoped to chosen databases and collections from the top bar
- **−** Requires a Hydra DB account and API key; retrieval runs on api.hydradb.com
- **−** No default LLM model; answers are unavailable until one is configured
- **−** Chat persistence needs MongoDB, otherwise it falls back to browser localStorage
- **−** No published release; the Docker image must be built locally

<sub>no GPU · Docker · Needs Hydra DB (api.hydradb.com), OpenRouter or other OpenAI-compatible LLM, MongoDB (optional) · Models: OpenRouter, OpenAI-compatible endpoints, Ollama, LM Studio · port 3000 · [Repo](https://github.com/hydra-db/open-glean) · [🌐 Site ↗](https://hydradb.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/open-glean/)</sub>

<a name="paper-qa"></a>
### #&#8288;70 [paper-qa](https://github.com/future-house/paper-qa) <sub>score [56](../README.md#-how-we-rank "Score 56/100. Adoption: popular (75) · Freshness: active (100) · Maintenance: weak (11) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 9.8k · Apache-2.0 · Oct 2026</sub>

**Python RAG package and CLI for cited answers from scientific papers.**

PaperQA2 indexes local PDFs, text files, Office documents and source code, fetches paper metadata from Crossref and Semantic Scholar, and answers questions with in-text citations. An LLM agent runs paper search, evidence gathering with re-ranking and contextual summarization, then answer generation. It is used through the `pqa` CLI or a Python library, with any LiteLLM-supported model.

- **+** Answers carry in-text citations with page ranges, built from re-ranked, LLM-summarized chunks
- **+** Fetches citation counts and retraction checks from multiple metadata providers
- **+** Any LiteLLM provider, local Sentence Transformers embeddings, and external vector DBs supported
- **+** Bundled settings (fast, high_quality, contracrow) and index reuse across CLI runs
- **−** Defaults to OpenAI embeddings and models, so queries leave the host unless reconfigured
- **−** CalVer since December 2025 removes backward-compatibility guarantees between releases
- **−** No web UI or server; use is limited to the CLI and Python API
- **−** Indexing 100+ papers needs Crossref and Semantic Scholar keys to avoid rate limits

<sub>GPU optional · Needs Python 3.11+, OpenAI API key or other LiteLLM provider, Crossref API, Semantic Scholar API, tantivy · Models: OpenAI, LiteLLM providers, llamafile, Sentence Transformers · [Repo](https://github.com/future-house/paper-qa) · [🌐 Site ↗](https://paper.wikicrow.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/paper-qa/)</sub>

<a name="asreview"></a>
### #&#8288;71 [asreview](https://github.com/asreview/asreview) <sub>score [55](../README.md#-how-we-rank "Score 55/100. Adoption: niche (6) · Freshness: active (100) · Maintenance: fair (78) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.1k · Apache-2.0 · Dec 2026</sub>

**Active-learning screening tool for systematic reviews and large text datasets.**

ASReview LAB is a Python web app that prioritizes records for screening in systematic reviews. A model learns from each Relevant or Not Relevant label and reorders the remaining records. It imports CSV, RIS and XLSX, hides duplicates automatically in v3, and includes a simulation toolkit for testing models on fully labeled datasets.

- **+** Methodology published in Nature Machine Intelligence (2021)
- **+** Simulation toolkit evaluates model performance on fully labeled datasets
- **+** Installs with pip; Python 3.10 or later
- **+** Pre-configured ELAS models, with support for custom components
- **−** Built for record screening, not general document Q&A or chat
- **−** Docker setup is only linked to external docs, with no compose file
- **−** Requires a human to label records; it does not decide automatically

<sub>Docker · Needs Python 3.10+ · Models: ELAS pre-configured models, custom model components · [Repo](https://github.com/asreview/asreview) · [▶️ Demo ↗](https://asreview.app) · [📖 Docs ↗](https://asreview.readthedocs.io/) · [🌐 Site ↗](https://asreview.nl/download) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/asreview/)</sub>

<a name="localgpt"></a>
### #&#8288;72 [localgpt](https://github.com/promtengineer/localgpt) <sub>score [54](../README.md#-how-we-rank "Score 54/100. Adoption: widely used (88) · Freshness: active (93) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 22k · MIT · Aug 2026</sub>

**Private document Q&A with hybrid search and reranking over Ollama models.**

LocalGPT indexes PDF, DOCX, HTML, Markdown and TXT files with Docling and answers questions over them using LanceDB hybrid search (dense vectors plus full-text, fused with RRF) and a Qwen3 cross-encoder reranker. A router chooses between RAG and a direct LLM answer, and generation runs through Ollama. It ships a Next.js UI, a REST backend on port 8000 and a RAG API on port 8001.

- **+** Hybrid retrieval: LanceDB vector plus full-text, RRF fusion, reranking on by default
- **+** Defaults chosen from documented ablations in eval/decisions; late chunking and verification are optional
- **+** Every UI action is an HTTP call; CLI and scripts can also build indexes
- **+** Embedding and reranking pick CUDA, then Apple MPS, then CPU automatically
- **−** Needs Python, Node.js 20+ and Ollama, running four separate services
- **−** Reranker is about 7.5 GB and downloads on the first reranked query
- **−** Changing the embedding model invalidates existing indexes; they must be rebuilt
- **−** Vision and multimodal models are not integrated; scanned PDFs rely on OCR engines

<sub>RAM ≥ 8 GB · GPU optional · Docker + Compose · Needs Ollama, Python 3.10+, Node.js 20+, LanceDB, Docling, SQLite · Models: Ollama models (qwen3.5:9b default), HuggingFace embedding models, Qwen3-Reranker, watsonx · port 3000 · [Repo](https://github.com/promtengineer/localgpt) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/localgpt/)</sub>

<a name="local-deep-researcher"></a>
### #&#8288;73 [local-deep-researcher](https://github.com/langchain-ai/local-deep-researcher) <sub>score [54](../README.md#-how-we-rank "Score 54/100. Adoption: popular (74) · Freshness: active (100) · Maintenance: weak (7) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 9.4k · MIT · Oct 2026</sub>

**Iterative web research agent that runs on Ollama or LM Studio models.**

Takes a topic, has a local LLM write a search query, summarizes the results, reflects on knowledge gaps and searches again for a configurable number of loops (default 3). The output is a markdown summary with cited sources, stored in LangGraph state. It runs as a LangGraph graph that you inspect through LangGraph Studio.

- **+** DuckDuckGo search by default, so no API key is needed to start
- **+** Supports Ollama and LM Studio, with SearXNG, Tavily and Perplexity as search options
- **+** Final markdown report cites all sources gathered during the loops
- **+** Fallback handling for models that fail structured JSON output
- **−** No standalone UI; interaction goes through LangGraph Studio, opened via smith.langchain.com
- **−** Small models such as DeepSeek R1 1.5B and 7B struggle with required JSON output
- **−** Docker image does not include Ollama; it must be run and configured separately
- **−** Safari shows mixed-content warnings with Studio; Firefox is recommended

<sub>GPU optional · Docker · Needs Ollama or LM Studio, LangGraph CLI, uv, DuckDuckGo, SearXNG, Tavily or Perplexity for search · Models: Ollama models (default llama3.2), LM Studio OpenAI-compatible server, DeepSeek R1 distills, qwen_qwq-32b · port 2024 · [Repo](https://github.com/langchain-ai/local-deep-researcher) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/local-deep-researcher/)</sub>

<a name="graphrag-sdk"></a>
### #&#8288;74 [graphrag-sdk](https://github.com/falkordb/graphrag-sdk) <sub>score [54](../README.md#-how-we-rank "Score 54/100. Adoption: niche (4) · Freshness: active (100) · Maintenance: fair (75) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.0k · Apache-2.0 · Dec 2026</sub>

**Python SDK for building FalkorDB knowledge graphs and answering questions with citations.**

GraphRAG-SDK is a Python library that extracts entities and relations from text or PDFs with an LLM and stores them in FalkorDB. It answers questions using vector search, full-text search, Cypher and relationship expansion. It supports optional ontologies, incremental document updates, and provenance edges linking entities to source chunks. LLMs and embedders are set up through LiteLLM or a custom provider.

- **+** Incremental updates via update, delete_document and apply_changes, with SHA-256 no-op detection
- **+** MENTIONED_IN edges and return_context=True expose the retrieval trail for citation and abstention
- **+** Optional ontology constrains extraction; supports discovery, evolution and JSON round-trip
- **+** Graph tools for agents and a graphrag-mcp server are documented
- **−** Requires a FalkorDB server 4.20 or later; no other graph backend
- **−** Entity extraction and cross-document dedup call an LLM, so indexing has per-document cost
- **−** Text-to-Cypher retrieval is marked experimental
- **−** Benchmark lead is self-run on two datasets with gpt-4o-mini; competitor scores copied

<sub>no GPU · Compose · Needs FalkorDB 4.20+, LLM provider API (e.g. OpenAI via LiteLLM), Embedding model · Models: LiteLLM providers, OpenAI, Azure OpenAI, custom LLM and embedder providers · [Repo](https://github.com/falkordb/graphrag-sdk) · [📖 Docs ↗](https://docs.falkordb.com/graphrag) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/graphrag-sdk/)</sub>

<a name="deep-searcher"></a>
### #&#8288;75 [deep-searcher](https://github.com/zilliztech/deep-searcher) <sub>score [53](../README.md#-how-we-rank "Score 53/100. Adoption: popular (71) · Freshness: active (100) · Maintenance: weak (7) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 8.4k · Apache-2.0 · Sep 2026</sub>

**Python library for multi-step research reports over private documents in Milvus.**

DeepSearcher is a Python package that loads local files (and web pages via Firecrawl) into a Milvus vector database, then answers questions by running iterative search and reasoning steps with an LLM to produce a written report. LLM, embedding model and vector store are chosen through set_provider_config calls, with many hosted providers and Ollama supported.

- **+** Many LLM providers: OpenAI, DeepSeek, Anthropic, Gemini, Grok, Bedrock, watsonx, Ollama
- **+** Local embedding options via Ollama, FastEmbed and Pymilvus models
- **+** Installs with pip; optional extras such as deepsearcher[ollama]
- **+** Produces long-form reports rather than single-shot answers
- **−** Milvus is the only vector database; other backends are marked under development
- **−** Web crawling needs a Firecrawl API key and is described as under development
- **−** Quick start defaults to OpenAI and requires OPENAI_API_KEY
- **−** Python API only; no bundled web UI documented in the visible README

<sub>GPU optional · Docker · Needs Milvus or Zilliz Cloud, LLM API key or local Ollama, Firecrawl (optional, web crawling) · Models: OpenAI, DeepSeek, Anthropic, Gemini, xAI Grok · [Repo](https://github.com/zilliztech/deep-searcher) · [📖 Docs ↗](https://deepwiki.com/zilliztech/deep-searcher) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/deep-searcher/)</sub>

<a name="trace-moe"></a>
### #&#8288;76 [trace.moe](https://github.com/soruly/trace.moe) <sub>score [53](../README.md#-how-we-rank "Score 53/100. Adoption: popular (61) · Freshness: active (100) · Maintenance: weak (16) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 5.1k · MIT · Sep 2026</sub>

**Reverse image search that identifies the anime, episode and timestamp of a screenshot.**

Index repo for the trace.moe system, which matches an anime screenshot to its title, episode and the moment it appears. Self-hosting uses a compose.yml that runs the web server and API server, with Postgres and Milvus storing hashes of your own video files. The repo itself is mostly a pointer to sub-repos (API, www, Telegram bot, MCP server, browser extension, image-vector library).

- **+** Returns anime, episode and exact timestamp for a screenshot
- **+** Compose file brings up web and API; scans VIDEO_PATH every minute for new files
- **+** Pre-hashed database dump available on Hugging Face to skip indexing
- **+** Separate API, Telegram bot and MCP server repos for integrations
- **−** This repo is an index page; code lives in separate repositories
- **−** Full pre-hashed dataset needs about 140GB RAM to load into memory
- **−** Loading hashes into Milvus may take 24 hours, optimization days more
- **−** Only .mp4, .mkv and .webm files indexed, organized by anilist ID folders

<sub>Compose · Needs Docker Compose, PostgreSQL, Milvus, zstd (for database dump) · Models: .mp4, .mkv, .webm · port 3000 · [Repo](https://github.com/soruly/trace.moe) · [▶️ Demo ↗](https://trace.moe) · [📖 Docs ↗](https://soruly.github.io/trace.moe-api/) · [🌐 Site ↗](https://trace.moe) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/trace-moe/)</sub>

<a name="scira"></a>
### #&#8288;77 [scira](https://github.com/zaidmukaddam/scira) <sub>score [51](../README.md#-how-we-rank "Score 51/100. Adoption: popular (80) · Freshness: active (90) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 12k · AGPL-3.0 · Aug 2026</sub>

**AI search engine that plans multi-step research and answers with inline citations.**

Scira is a Next.js app that takes a question, uploaded file or URL, breaks it into sub-tasks, searches live sources and returns an answer with clickable citations. It has 17 search modes (web, academic, Reddit, X, YouTube, stocks, crypto and others) and 28 tools, and it routes to hosted models from xAI, OpenAI, Anthropic, Google and others through the Vercel AI SDK. Self-hosting needs API keys for many third-party services.

- **+** 17 search modes, including academic, Reddit, YouTube, stocks and prediction markets
- **+** Every answer carries inline citations linked to the retrieved sources
- **+** Many hosted model families via one SDK, including Claude, GPT, Gemini, Qwen and DeepSeek
- **+** Scheduled recurring research agents (Lookouts) email updates on tracked topics
- **−** Depends on many third-party APIs (Exa, Firecrawl, Tavily, Valyu, Supadata, Daytona)
- **−** README lists no local model support such as Ollama or GGUF
- **−** Connectors, Memory, Voice and XQL modes are marked Pro
- **−** README is inconsistent on which API keys are required to run it

<sub>no GPU · Docker + Compose · Needs Exa, Firecrawl, Tavily, Parallel, Valyu, Supadata, Daytona, Upstash Redis, Cloudflare R2, Supermemory, Cohere, ElevenLabs, Database (DATABASE_URL), Better Auth · Models: xAI Grok, OpenAI GPT, Anthropic Claude, Google Gemini, Qwen · port 3000 · [Repo](https://github.com/zaidmukaddam/scira) · [▶️ Demo ↗](https://scira.ai) · [🌐 Site ↗](https://scira.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/scira/)</sub>

<a name="llm-graph-builder"></a>
### #&#8288;78 [llm-graph-builder](https://github.com/neo4j-labs/llm-graph-builder) <sub>score [51](../README.md#-how-we-rank "Score 51/100. Adoption: popular (63) · Freshness: active (100) · Maintenance: weak (7) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 5.3k · Apache-2.0 · Oct 2026</sub>

**Turns PDFs, web pages and videos into a Neo4j knowledge graph.**

A FastAPI backend and React frontend that ingest local files, S3 or GCS objects, YouTube, Wikipedia and web pages. An LLM called through LangChain extracts entities and relationships, which are written to Neo4j. It previews graphs in Bloom and offers chat over the graph with several retrieval modes. It is an experimental Neo4j Labs project, not a supported Neo4j product.

- **+** Ingests local files, S3, GCS, YouTube, Wikipedia and web pages into one graph
- **+** Chat modes include vector, graph, fulltext, entity_vector and global_vector, with source metadata
- **+** Custom node and relationship schema can be set before extraction
- **+** Extraction works with OpenAI, Gemini, Diffbot, Anthropic, Bedrock, Groq and Ollama
- **−** Experimental Neo4j Labs project, not part of Neo4j's supported products
- **−** Requires Neo4j 5.23+ with APOC; no other graph store
- **−** Docker Compose not supported with Neo4j Desktop; run backend and frontend separately
- **−** Most non-OpenAI providers are labelled dev deployed version

<sub>GPU optional · Compose · Needs Neo4j 5.23+ with APOC, LLM API key (OpenAI, Diffbot, etc.) or Ollama, YouTube transcript proxy key · Models: OpenAI, Gemini, Diffbot, Anthropic, Azure OpenAI · [Repo](https://github.com/neo4j-labs/llm-graph-builder) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/llm-graph-builder/)</sub>

<a name="queryweaver"></a>
### #&#8288;79 [queryweaver](https://github.com/falkordb/queryweaver) <sub>score [51](../README.md#-how-we-rank "Score 51/100. Adoption: niche (6) · Freshness: active (100) · Maintenance: patchy (42) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.1k · AGPL-3.0 · Dec 2026</sub>

**Text2SQL over PostgreSQL and MySQL using a FalkorDB schema graph.**

QueryWeaver loads a PostgreSQL or MySQL schema into FalkorDB as a graph, then uses an LLM to turn plain-English questions into SQL and run it. It ships as a web app, a streaming REST API, a built-in MCP endpoint at /mcp, and a Python SDK that works without a web server. Destructive statements require an explicit confirmation step.

- **+** Web UI, REST API, MCP endpoint and embeddable Python SDK in one project
- **+** INSERT/UPDATE/DELETE statements need explicit confirmation before they execute
- **+** Supports OpenAI, Gemini, Anthropic and Azure keys, with per-request model overrides in the SDK
- **+** Data-source credentials are supplied per request and never stored
- **−** Requires a running FalkorDB instance and will not start without it
- **−** Only PostgreSQL and MySQL are listed as target databases
- **−** AGPL-3.0 license limits use in closed-source network services
- **−** Streaming API uses a custom message boundary string that clients must parse

<sub>no GPU · Docker + Compose · Needs FalkorDB, PostgreSQL or MySQL target database, LLM provider API key (OpenAI, Gemini, Anthropic or Azure) · Models: OpenAI, Gemini, Anthropic, Azure OpenAI · port 5000 · [Repo](https://github.com/falkordb/queryweaver) · [▶️ Demo ↗](https://app.queryweaver.ai) · [📖 Docs ↗](https://app.queryweaver.ai/docs) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/queryweaver/)</sub>

<a name="bertopic"></a>
### #&#8288;80 [bertopic](https://github.com/maartengr/bertopic) <sub>score [50](../README.md#-how-we-rank "Score 50/100. Adoption: popular (70) · Freshness: active (81) · Maintenance: weak (17) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 8.0k · MIT · Aug 2026</sub>

**Python topic modeling library using transformer embeddings and c-TF-IDF.**

BERTopic is a Python library that groups documents into topics. By default it embeds text with sentence-transformers, reduces dimensions with UMAP, clusters with HDBSCAN, and extracts topic words with c-TF-IDF. Each step can be swapped. It also covers guided, supervised, dynamic, hierarchical, online, multimodal and zero-shot variants, plus optional LLM-generated topic labels.

- **+** Each pipeline stage (embedding, UMAP, HDBSCAN, vectorizer, representation) can be replaced or removed
- **+** Many variants in one API: guided, supervised, online, dynamic, hierarchical, multimodal, zero-shot
- **+** Built-in visualizations: topic map, hierarchy, heatmap, topics over time
- **+** Representation models include KeyBERTInspired and OpenAI-based topic labeling
- **−** Library only: no web UI or server, so you write Python
- **−** Default HDBSCAN puts many documents in outlier topic -1 that need extra handling
- **−** Default install pulls in transformers, UMAP and HDBSCAN; lightweight setup is separate

<sub>GPU optional · Needs sentence-transformers, UMAP, HDBSCAN, scikit-learn · Models: sentence-transformers, Flair, Gensim, spaCy, Universal Sentence Encoder · [Repo](https://github.com/maartengr/bertopic) · [📖 Docs ↗](https://maartengr.github.io/BERTopic/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/bertopic/)</sub>

<a name="kotaemon"></a>
### #&#8288;81 [Kotaemon](https://github.com/cinnamon/kotaemon) <sub>score [49](../README.md#-how-we-rank "Score 49/100. Adoption: widely used (90) · Freshness: recent (73) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 26k · Apache-2.0 · May 2026</sub>

**Gradio RAG UI with hybrid retrieval, citations and multi-user login.**

Kotaemon is a Gradio web app for question answering over uploaded documents, with hybrid full-text plus vector retrieval, reranking, citations shown in an in-browser PDF viewer and ReAct or ReWOO agents. It supports OpenAI, Azure, Cohere, Groq, Ollama and GGUF via llama-cpp-python, with Elasticsearch, LanceDB, ChromaDB, Milvus or Qdrant storage. Docker images come in lite, full and ollama variants on port 7860.

- **+** Hybrid retriever plus reranking by default, with low-relevance warnings
- **+** Citations open in a PDF viewer with highlights and relevance scores
- **+** Multi-user login with private and public collections
- **+** GraphRAG options: nano-graphrag, LightRAG or Microsoft GraphRAG
- **−** Default login is admin/admin
- **−** GraphRAG extras cause hnswlib version conflicts that need manual pip fixes
- **−** Only PDF, HTML, MHTML and XLSX without the larger full image
- **−** Last commit 2026-05-30; MS GraphRAG indexing works only with OpenAI or Ollama

<sub>no GPU · Docker · Needs Elasticsearch, LanceDB, ChromaDB, Milvus or Qdrant (optional stores), Unstructured (optional, for .doc/.docx and more) · Models: OpenAI, Azure OpenAI, Cohere, Groq, Ollama · port 7860 · [Repo](https://github.com/cinnamon/kotaemon) · [▶️ Demo ↗](https://huggingface.co/spaces/cin-model/kotaemon-demo) · [📖 Docs ↗](https://cinnamon.github.io/kotaemon/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/kotaemon/)</sub>

<a name="kag"></a>
### #&#8288;82 [kag](https://github.com/openspg/kag) <sub>score [49](../README.md#-how-we-rank "Score 49/100. Adoption: popular (73) · Freshness: recent (71) · Maintenance: weak (20) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 9.2k · Apache-2.0 · Nov 2026</sub>

**Knowledge-graph Q&A framework with logic-form reasoning, built on OpenSPG.**

KAG builds a knowledge graph from structured and unstructured data on the OpenSPG engine, then answers multi-hop questions with planning, retrieval and reasoning steps guided by logical forms. Graph entities and source text chunks are indexed against each other. Version 0.8.0 adds MCP integration and several built-in index types. It ships as a web product and as a Python toolkit.

- **+** Graph and text chunks are mutually indexed, so answers can link back to source passages
- **+** Schema-constrained extraction supports domain-specific entity and event types
- **+** Solver combines retrieval, graph reasoning, language reasoning and numeric calculation
- **+** MCP support for public data sources and for use inside agent workflows
- **−** Requires the OpenSPG engine and its Docker Compose stack before any use
- **−** The kag-model component is not yet open-sourced
- **−** Detailed usage guides are hosted on Yuque, not in the repo
- **−** Last release was 2025-06-28; RAM and GPU needs are not stated

<sub>Needs OpenSPG engine, Docker, Docker Compose, LLM provider · Models: KAG-Thinker · port 8887 · [Repo](https://github.com/openspg/kag) · [📖 Docs ↗](https://openspg.yuque.com/ndx6g9/docs_en) · [🌐 Site ↗](https://openspg.github.io/v2/docs_en) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/kag/)</sub>

<a name="jonex"></a>
### #&#8288;83 [jonex](https://github.com/yuezhiai/jonex) <sub>score [49](../README.md#-how-we-rank "Score 49/100. Adoption: niche (28) · Freshness: active (100) · Maintenance: patchy (34) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.9k · custom license · Dec 2026</sub>

**Ontology-backed knowledge search over parsed documents, audio and video.**

Jonex ingests files, REST APIs and S3-compatible sources, parses documents, audio and video (ASR, keyframes, VLM), and compiles an ontology and knowledge graph on top of vector indexes. It serves source-grounded answers through a gateway API, including an ontology-first search endpoint with an optional reasoning trace. It is a multi-service Compose stack with a React frontend and FastAPI backend, using any OpenAI-compatible LLM and embedding endpoint.

- **+** Ontology-first search returns answers with structured source references and optional reasoning trace
- **+** Parses documents, audio and video via ASR, keyframes and VLM
- **+** Any OpenAI-compatible LLM, embedding, rerank, VLM and ASR endpoint can be plugged in
- **+** Multi-tenant, with a single gateway API and independently scalable parsing workers
- **−** Heavy stack: PostgreSQL, Redis, Milvus, etcd, MinIO and Neo4j for the full setup
- **−** Custom Jonex license (Apache 2.0 plus extra conditions), not plain Apache 2.0
- **−** Ships default admin/admin123 credentials that must be changed before exposure
- **−** No tagged release; first build downloads RAG models and takes a while

<sub>GPU optional · Docker + Compose · Needs Docker Compose v2 with Buildx, PostgreSQL 15, Redis 7, Milvus, etcd, MinIO, Neo4j, OpenAI-compatible LLM and embedding endpoint · Models: OpenAI-compatible LLM, OpenAI-compatible embeddings, VLM, ASR, reranking · port 80 · [Repo](https://github.com/yuezhiai/jonex) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/jonex/)</sub>

<a name="ebook-to-mindmap"></a>
### #&#8288;84 [ebook-to-mindmap](https://github.com/ssshooter/ebook-to-mindmap) <sub>score [49](../README.md#-how-we-rank "Score 49/100. Adoption: niche (17) · Freshness: active (100) · Maintenance: patchy (43) · Agent-ready: none (15) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.5k · MIT · Dec 2026</sub>

**Turns EPUB and PDF books into chapter summaries and interactive mind maps.**

React and TypeScript app that parses EPUB and PDF files, extracts chapters, and sends them to Google Gemini or OpenAI models to produce text summaries, per-chapter mind maps, or one whole-book mind map. It runs as a web app or as a Tauri 2 desktop app. In bring-your-own-key mode, requests go from the browser straight to the provider.

- **+** Three modes: text summary, per-chapter mind map, whole-book mind map
- **+** BYOK requests go directly from browser to provider, with no relay server
- **+** Caches AI results so interrupted runs resume and processed books open offline
- **+** Custom prompts, with an option to replace the system prompt in summary mode
- **−** Only Google Gemini and OpenAI are listed as providers; no local model support documented
- **−** Whole-book mind map fails when the book exceeds the model context
- **−** Web version can hit CORS blocks with some providers; desktop app needed
- **−** Built-in hosted models need a Mind Elixir account and paid star balance

<sub>no GPU · Docker + Compose · Needs Google Gemini or OpenAI API key, Node.js 20+, pnpm 9+, Rust (desktop build only) · Models: Google Gemini, OpenAI GPT · port 5173 · [Repo](https://github.com/ssshooter/ebook-to-mindmap) · [▶️ Demo ↗](https://ebook2me-next.mind-elixir.com/) · [🌐 Site ↗](https://app.mind-elixir.com/zh/ebook-to-mindmap) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/ebook-to-mindmap/)</sub>

<a name="agentset"></a>
### #&#8288;85 [agentset](https://github.com/agentset-ai/agentset) <sub>score [48](../README.md#-how-we-rank "Score 48/100. Adoption: known (31) · Freshness: active (100) · Maintenance: weak (25) · Agent-ready: none (15) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.1k · MIT · Oct 2026</sub>

**RAG platform with ingestion, evaluation, chat playground and API.**

Agentset is a TypeScript/Next.js platform for building RAG applications. It handles ingestion, chunking, embeddings and retrieval, and adds a chat playground with citations, hosted preview links with custom domains, and a typed API with an OpenAPI spec. It runs as a hosted cloud service or can be self-hosted.

- **+** Covers ingestion, chunking, embeddings and retrieval in one codebase
- **+** Model agnostic: choice of LLM, embeddings and vector DB
- **+** Built-in multi-tenancy, typed SDKs and OpenAPI spec
- **+** Chat playground with message editing and citations
- **−** No Docker or Compose files detected; self-hosting follows a multi-step guide
- **−** Stack depends on Supabase, Prisma and Trigger.dev, which adds services to run
- **−** No tagged releases
- **−** README gives no benchmark numbers behind its performance claim

<sub>Needs Supabase, Prisma, Trigger.dev, Bun · Models: model-agnostic LLMs, embedding models, configurable vector DBs · [Repo](https://github.com/agentset-ai/agentset) · [📖 Docs ↗](https://docs.agentset.ai) · [🌐 Site ↗](https://agentset.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/agentset/)</sub>

<a name="controllable-rag-agent"></a>
### #&#8288;86 [controllable-rag-agent](https://github.com/nirdiamant/controllable-rag-agent) <sub>score [48](../README.md#-how-we-rank "Score 48/100. Adoption: niche (22) · Freshness: active (100) · Maintenance: weak (23) · Agent-ready: minimal (45) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.6k · Apache-2.0 · Oct 2026</sub>

**LangGraph RAG agent that plans, retrieves and verifies answers over PDFs.**

A reference implementation of a deterministic LangGraph agent for multi-step question answering over PDF documents. It anonymizes the question, builds a plan, runs retrieve or answer tasks against FAISS stores of chunks, chapter summaries and quotes, then checks answers for grounding and re-plans. The demo uses the first Harry Potter book and evaluates with Ragas metrics; a Streamlit app visualizes the run.

- **+** Verification step checks answers against retrieved context and re-plans remaining tasks
- **+** Question anonymization reduces reliance on the LLM's pre-trained knowledge
- **+** Ragas evaluation covers correctness, faithfulness, relevancy, context recall and similarity
- **+** Streamlit app shows agent steps live; Docker Compose setup included
- **−** Demo is built around one book; custom PDFs need pipeline adjustments
- **−** Primarily a notebook and demo, not a packaged service or library
- **−** Requires a paid LLM API key (OpenAI or Groq) by default
- **−** Many multi-step LLM calls per question add latency and cost

<sub>no GPU · Docker + Compose · Needs Python 3.11+, LangChain, LangGraph, FAISS, Streamlit, Ragas, OpenAI or Groq API key · Models: OpenAI, Groq, LangChain-compatible chat models · port 8501 · [Repo](https://github.com/nirdiamant/controllable-rag-agent) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/controllable-rag-agent/)</sub>

<a name="daily-arxiv-ai-enhanced"></a>
### #&#8288;87 [daily-arxiv-ai-enhanced](https://github.com/dw-dengwei/daily-arxiv-ai-enhanced) <sub>score [47](../README.md#-how-we-rank "Score 47/100. Adoption: known (45) · Freshness: active (100) · Maintenance: weak (11) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.1k · custom license · Dec 2026</sub>

**Daily arXiv crawler that adds LLM-written summaries, hosted on GitHub Pages.**

A GitHub Actions workflow crawls arXiv daily (cs.CV, cs.GR, cs.CL, cs.AI, cs.CE, cs.GT, cs.IT, cs.LG by default) and summarizes each paper with DeepSeek in Chinese. Results are published as a static GitHub Pages site with keyword and author highlighting, date filtering, and preferences stored locally in the browser. Forks can change categories, model and language through repository variables.

- **+** Runs on GitHub Actions and Pages, so no server to host
- **+** Categories, model name and language set via repository variables
- **+** README states cost of about 0.2 CNY per day with DeepSeek
- **+** Optional ACCESS_PASSWORD secret to restrict who can view the page
- **−** Needs an OpenAI-compatible API key and base URL as repository secrets
- **−** Full workflow run can take about one hour
- **−** License is not a recognized SPDX type (NOASSERTION)
- **−** Default hosted site summarizes in Chinese only; other languages require a fork

<sub>no GPU · Needs GitHub Actions, GitHub Pages, OpenAI-compatible LLM API (e.g. DeepSeek), arXiv · Models: DeepSeek, OpenAI-compatible APIs · [Repo](https://github.com/dw-dengwei/daily-arxiv-ai-enhanced) · [▶️ Demo ↗](https://dw-dengwei.github.io/daily-arXiv-ai-enhanced/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/daily-arxiv-ai-enhanced/)</sub>

<a name="deep-research"></a>
### #&#8288;88 [dzhng/deep-research](https://github.com/dzhng/deep-research) <sub>score [45](../README.md#-how-we-rank "Score 45/100. Adoption: widely used (87) · Freshness: slowing (45) · Maintenance: weak (17) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 20k · MIT · Apr 2026</sub>

**Iterative deep-research agent that searches, reads and writes a markdown report.**

A TypeScript CLI that takes a query, asks follow-up questions, then runs recursive search rounds through Firecrawl and an LLM, controlled by breadth and depth parameters. Each round extracts learnings and new research directions, and the result is written to report.md or answer.md. The code is kept deliberately small (target under 500 lines) so it can be read and extended.

- **+** Small codebase, targeted at under 500 lines, easy to read and fork
- **+** Breadth and depth parameters give direct control over research scope
- **+** Works with OpenAI-compatible endpoints, local servers, or Fireworks DeepSeek R1
- **+** Supports self-hosted Firecrawl via FIRECRAWL_BASE_URL
- **−** Requires a Firecrawl key or self-hosted Firecrawl for search and scraping
- **−** CLI only; no web UI or API server described
- **−** Free Firecrawl tier can hit rate limits, forcing concurrency down to 1
- **−** No tagged releases; Docker setup steps are manual

<sub>no GPU · Docker + Compose · Needs Firecrawl API or self-hosted Firecrawl, OpenAI API key or OpenAI-compatible endpoint, Node.js · Models: OpenAI o3-mini, DeepSeek R1 via Fireworks, OpenAI-compatible endpoints (OpenRouter, Gemini, local servers) · [Repo](https://github.com/dzhng/deep-research) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/deep-research/)</sub>

<a name="autoflow"></a>
### #&#8288;89 [autoflow](https://github.com/pingcap/autoflow) <sub>score [45](../README.md#-how-we-rank "Score 45/100. Adoption: known (44) · Freshness: recent (70) · Maintenance: patchy (38) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.0k · Apache-2.0 · Dec 2026</sub>

**Graph RAG knowledge base with conversational search, built on TiDB Vector.**

AutoFlow is a knowledge base tool that builds a knowledge graph from crawled sites and documents and answers questions through a Perplexity-style conversational search page. It uses TiDB Vector for storage, LlamaIndex for RAG and DSPy for prompting, with a Next.js frontend. An embeddable JavaScript snippet adds the search widget to your own website.

- **+** Graph RAG over a knowledge graph rather than plain vector retrieval
- **+** Built-in crawler that ingests sites via sitemap URLs
- **+** Embeddable JavaScript widget for adding search to an existing site
- **+** Public live demo and deployment docs available
- **−** README warns it is in early development and may become a Python package
- **−** Depends on TiDB (Vector) for storage, so no lighter database option
- **−** Last tagged release is from January 2025

<sub>RAM ≥ 8 GB · Compose · Needs TiDB, LlamaIndex, DSPy · [Repo](https://github.com/pingcap/autoflow) · [▶️ Demo ↗](https://tidb.ai) · [📖 Docs ↗](https://autoflow.tidb.ai/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/autoflow/)</sub>

<a name="node-deepresearch"></a>
### #&#8288;90 [node-deepresearch](https://github.com/jina-ai/node-deepresearch) <sub>score [44](../README.md#-how-we-rank "Score 44/100. Adoption: popular (62) · Freshness: recent (70) · Maintenance: weak (13) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 5.3k · Apache-2.0 · Nov 2026</sub>

**Iterative web search, read and reason loop that returns short, cited answers.**

A TypeScript agent that loops through search, page reading and reasoning until it finds an answer or exhausts a token budget. It runs as a CLI or as an OpenAI-compatible server exposing /v1/chat/completions on port 3000, with streamed <think> blocks. Reasoning uses Gemini, OpenAI or a local OpenAI-style endpoint, and search and page reading go through Jina Reader.

- **+** OpenAI-compatible server works with clients such as CherryStudio and Chatbox
- **+** Supports Gemini, OpenAI and local endpoints such as Ollama or LMStudio
- **+** Token budget caps the loop, with a final-answer fallback called Beast Mode
- **+** Hosted UI and API run the same codebase, so you can test before installing
- **−** Search and page reading depend on the Jina Reader API and a Jina key
- **−** Local LLMs must handle structured output well; not every model works
- **−** Built for short answers, not long-form research reports
- **−** Last release was 2025-02-12, and the npm package is not recommended

<sub>no GPU · Docker + Compose · Needs Jina Reader API key, Gemini or OpenAI API key, or a local OpenAI-compatible LLM endpoint, Node.js · Models: Gemini (gemini-2.0-flash), OpenAI, Ollama / LMStudio via OpenAI-compatible endpoint (e.g. qwen2.5-7b) · port 3000 · [Repo](https://github.com/jina-ai/node-deepresearch) · [▶️ Demo ↗](https://search.jina.ai) · [📖 Docs ↗](https://jina.ai/news/a-practical-guide-to-implementing-deepsearch-deepresearch) · [🌐 Site ↗](https://jina.ai/deepsearch) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/node-deepresearch/)</sub>

<a name="u14app-deep-research"></a>
### #&#8288;91 [u14app/deep-research](https://github.com/u14app/deep-research) <sub>score [42](../README.md#-how-we-rank "Score 42/100. Adoption: popular (60) · Freshness: recent (69) · Maintenance: weak (0) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.7k · MIT · Jun 2026</sub>

**Next.js app that runs multi-step web research and writes a Markdown report.**

Deep Research takes a topic, asks clarifying questions, drafts a research plan, then runs rounds of search queries and compiles a Markdown report using separate thinking and task models. It works with many LLM providers (Gemini, OpenAI, Anthropic, Ollama, OpenRouter and others) and search backends (Searxng, Tavily, Firecrawl, Exa, Brave). It also exposes an SSE API and an MCP server.

- **+** Supports many LLM providers, including Ollama and any OpenAI-compatible endpoint
- **+** Pluggable search: Searxng, Tavily, Firecrawl, Exa, Bocha, or the model's own search
- **+** Exposes /api/sse and an MCP server (streamable-http and SSE) for use from other tools
- **+** Research history and local knowledge base from uploaded files, stored in the browser in local mode
- **−** Calling Ollama or Searxng from the browser can hit CORS errors; server proxy mode needed
- **−** Custom model list works only in proxy mode
- **−** MCP clients need long timeouts (README example uses 600) because runs are slow
- **−** Docker image can lag the latest release by one to two days

<sub>no GPU · Docker + Compose · Needs LLM API key or Ollama, Search provider (Searxng, Tavily, Firecrawl, Exa, Brave, or model search), Node.js 18.18+ for development · Models: Gemini, OpenAI, Anthropic, DeepSeek, Grok · port 3000 · [Repo](https://github.com/u14app/deep-research) · [▶️ Demo ↗](https://research.u14.app/) · [📖 Docs ↗](https://github.com/u14app/deep-research/blob/main/docs/deep-research-api-doc.md) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/u14app-deep-research/)</sub>

<a name="aix-db"></a>
### #&#8288;92 [aix-db](https://github.com/apconw/aix-db) <sub>score [42](../README.md#-how-we-rank "Score 42/100. Adoption: known (34) · Freshness: active (95) · Maintenance: patchy (30) · Agent-ready: minimal (40) (each out of 100, weighted). Penalty: no license. Click for how we rank.") · ⭐ 2.3k · no license · Nov 2026</sub>

**Text2SQL chat interface that answers data questions and renders charts.**

Aix-DB turns natural-language questions into SQL against connected databases, runs the query and draws ECharts/AntV charts. It uses LangChain/LangGraph with hybrid Embedding + BM25 retrieval and a Neo4j graph for schema context, plus MCP and Skill modes. Backend is Sanic (Python 3.11), frontend is Vue 3; a CLI is published on npm.

- **+** Text2SQL with hybrid Embedding + BM25 retrieval and Neo4j graph for table schema context
- **+** Covers MySQL, PostgreSQL, Oracle, SQL Server, ClickHouse, Doris, StarRocks, DM, CSV and Excel
- **+** Works with OpenAI, Anthropic, DeepSeek, Qwen and Ollama models
- **+** Ships a npm CLI (aix-db-cli) for querying data sources from the terminal
- **−** Dashboards, report center and the wider database list are in the separate Pro edition
- **−** Single container bundles PostgreSQL, MinIO and nginx, exposing four host ports
- **−** Default login admin/123456 and database password are documented and must be changed
- **−** README is mostly Chinese and heavy with sponsor and recruiting content

<sub>no GPU · Docker + Compose · Needs PostgreSQL, MinIO, Neo4j, LLM API or Ollama · Models: OpenAI, Anthropic, DeepSeek, Qwen, Ollama · port 18080 · [Repo](https://github.com/apconw/aix-db) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/aix-db/)</sub>

<a name="embedanything"></a>
### #&#8288;93 [embedanything](https://github.com/starlightsearch/embedanything) <sub>score [42](../README.md#-how-we-rank "Score 42/100. Adoption: niche (14) · Freshness: active (100) · Maintenance: weak (27) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.4k · Apache-2.0 · Nov 2026</sub>

**Rust embedding pipeline that ingests files and streams vectors to a vector database.**

EmbedAnything is a Rust library with Python bindings that reads PDFs, text, Markdown, images and WAV audio, chunks them, runs embedding models locally and writes results to a vector database through adapters. It runs Candle and ONNX backends without PyTorch and supports dense, sparse (Splade), late-interaction (ColBERT, ColPali), Model2Vec and reranker models, plus Cohere cloud embeddings. Ingestion, inference and indexing run on separate threads to cut latency.

- **+** No PyTorch dependency; Candle and ONNX backends, installed with pip install embed-anything
- **+** Covers dense, sparse, late-interaction, Model2Vec and reranker models, plus Cohere cloud
- **+** Built-in semantic and late chunking; vector streaming across separate threads
- **+** Vector database adapters, S3 import and a prebuilt server Docker image
- **−** Candle backend trades some speed for compatibility with any Hugging Face model
- **−** ONNX support is limited to BERT-style models and ColPali
- **−** Benchmarks against other frameworks are listed as coming soon
- **−** Audio input limited to .WAV; macOS Metal can fail on older-SDK Python builds

<sub>GPU optional · Docker · Needs Hugging Face model hub, Vector database (optional, via adapters), Cohere API (optional) · Models: Candle (Hugging Face), ONNX, BERT, Jina, CLIP · [Repo](https://github.com/starlightsearch/embedanything) · [📖 Docs ↗](https://embed-anything.com/references/) · [🌐 Site ↗](https://embed-anything.com/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/embedanything/)</sub>

<a name="jamaibase"></a>
### #&#8288;94 [jamaibase](https://github.com/embeddedllm/jamaibase) <sub>score [40](../README.md#-how-we-rank "Score 40/100. Adoption: niche (7) · Freshness: recent (70) · Maintenance: patchy (32) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.1k · Apache-2.0 · Nov 2026</sub>

**RAG backend with spreadsheet-style tables over SQLite and LanceDB.**

JamAI Base is a RAG backend that stores data in embedded SQLite and LanceDB and exposes it as spreadsheet-like tables, where columns can be filled by LLM prompts. It provides Generative, Action, Knowledge and Chat tables, with built-in embedding, reranking, query rewriting and hybrid search, reachable through a web UI and a REST API. It can be used on the hosted cloud or self-hosted.

- **+** Embedded SQLite and LanceDB, so no separate database server is listed
- **+** Built-in hybrid search, reranking and query rewriting without assembling a RAG pipeline
- **+** Spreadsheet-style UI plus a REST API
- **+** Supports multiple LLM providers, including OpenAI, Anthropic and Llama models
- **−** Self-hosting steps live in external docs; README has no Docker or compose instructions
- **−** Last release is 2025-02-13, while commits continue into 2026-10
- **−** Existing v1 installs need a migration to v2
- **−** Contributing guide link in the README is a placeholder

<sub>Docker + Compose · Needs SQLite, LanceDB · Models: OpenAI GPT-4, Anthropic Claude 3, Meta Llama 3, BGE M3 embeddings · [Repo](https://github.com/embeddedllm/jamaibase) · [▶️ Demo ↗](https://cloud.jamaibase.com/) · [📖 Docs ↗](https://docs.jamaibase.com) · [🌐 Site ↗](https://cloud.jamaibase.com/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/jamaibase/)</sub>

<a name="swirl-search"></a>
### #&#8288;95 [swirl-search](https://github.com/swirlai/swirl-search) <sub>score [38](../README.md#-how-we-rank "Score 38/100. Adoption: known (44) · Freshness: active (82) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.0k · Apache-2.0 · Jun 2026</sub>

**Federated search and RAG that queries your apps live, without copying data.**

SWIRL Community runs a query against 100+ connected sources at request time, re-ranks the merged results with spaCy/NLTK cosine similarity, and can generate a cited answer using your OpenAI key. It needs no vector database or ETL, and exposes federation through a REST API and the Galaxy web UI. Results are stored in SQLite or Postgres for post-processing.

- **+** No vector database or ETL; sources are queried live and data stays in place
- **+** Ships with Galaxy UI and default Arxiv, European PMC and Google News sources
- **+** Synchronous or asynchronous federation over REST; Connector and Mixer objects are extensible
- **+** Microsoft 365 integration via OAuth2
- **−** Community ranking is cosine similarity only; three-pass reranker is Enterprise
- **−** MCP server, canonical answers and hallucination warning are Enterprise only
- **−** Docker setup loses data and configuration on shutdown
- **−** Default login is admin/password; RAG documented only with OpenAI keys

<sub>no GPU · Docker + Compose · Needs Docker, SQLite or Postgres, OpenAI API key (optional, for RAG) · Models: OpenAI · port 8000 · [Repo](https://github.com/swirlai/swirl-search) · [📖 Docs ↗](https://docs.swirlaiconnect.com/) · [🌐 Site ↗](https://www.swirlaiconnect.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/swirl-search/)</sub>

<a name="langchain-chatchat"></a>
### #&#8288;96 [langchain-chatchat](https://github.com/chatchat-space/langchain-chatchat) <sub>score [37](../README.md#-how-we-rank "Score 37/100. Adoption: widely used (94) · Freshness: quiet (0) · Maintenance: weak (30) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 39k · Apache-2.0 · Nov 2025</sub>

**Local knowledge-base Q&A and agent app built on LangChain.**

Chatchat answers questions over your own files by splitting, embedding and retrieving text, then passing the top-k matches to an LLM. It does not load models itself: it connects to Xinference, Ollama, LocalAI, FastChat or One API through OpenAI-compatible endpoints. It ships a FastAPI backend and a Streamlit WebUI, and installs with pip install langchain-chatchat.

- **+** Connects to Xinference, Ollama, LocalAI, FastChat and One API via OpenAI-compatible endpoints
- **+** FAISS by default, other vector stores selectable in kb_settings.yaml
- **+** YAML config reloads without restart (0.3.1+)
- **+** Also has agent tools, search-engine chat, database chat and image chat with qwen-vl-chat
- **−** Needs a separate model server running before the knowledge base can be built
- **−** Last release 2024-07-12; README Docker image tag is dated 2024-08-29
- **−** Default bind is 127.0.0.1; remote access requires editing basic_settings.yaml
- **−** 0.3.x differs a lot from 0.2.x; migration is not guaranteed to work

<sub>GPU optional · Docker + Compose · Needs Xinference, Ollama, LocalAI, FastChat or One API, FAISS (default vector store), SQLite (default database) · Models: GLM-4-Chat, Qwen2-Instruct, Llama3, bge-large-zh-v1.5, qwen-vl-chat · [Repo](https://github.com/chatchat-space/langchain-chatchat) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/langchain-chatchat/)</sub>

<a name="raglite"></a>
### #&#8288;97 [raglite](https://github.com/superlinear-ai/raglite) <sub>score [37](../README.md#-how-we-rank "Score 37/100. Adoption: niche (9) · Freshness: active (98) · Maintenance: weak (7) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.2k · MPL-2.0 · Oct 2026</sub>

**Python RAG toolkit with hybrid search on DuckDB or PostgreSQL.**

RAGLite is a Python library for retrieval-augmented generation that keeps chunks, keyword and vector indexes in DuckDB or PostgreSQL. It converts PDFs to Markdown, applies semantic chunking with late chunking, hybrid search, FlashRank reranking and adaptive retrieval, using any LiteLLM provider or local llama-cpp-python models. It also ships an MCP server and an optional Chainlit chat frontend.

- **+** Can run fully local: DuckDB file plus llama-cpp-python GGUF models, no database server
- **+** Hybrid search uses the database's native FTS+VSS or tsvector+pgvector
- **+** No PyTorch or LangChain dependency; only lightweight permissive dependencies
- **+** Built-in MCP server exposing search_knowledge_base, plus optional Chainlit frontend
- **−** Library, not an app; you write Python to configure it and insert documents
- **−** Non-PDF formats need the pandoc extra; Mistral OCR needs a separate package
- **−** Precompiled llama-cpp-python binaries exist only for some Python, CUDA and OS combinations
- **−** Chat UI is an optional Chainlit extra, with no user management described

<sub>GPU optional · Docker + Compose · Needs DuckDB or PostgreSQL (pgvector), LiteLLM, llama-cpp-python (local models), Chainlit (optional), Pandoc (optional) · Models: LiteLLM providers, llama.cpp GGUF, rerankers (FlashRank, Cohere) · [Repo](https://github.com/superlinear-ai/raglite) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/raglite/)</sub>

<a name="atomspace"></a>
### #&#8288;98 [atomspace](https://github.com/opencog/atomspace) <sub>score [36](../README.md#-how-we-rank "Score 36/100. Adoption: niche (3) · Freshness: active (100) · Maintenance: weak (16) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.0k · custom license · Nov 2026</sub>

**In-RAM typed metagraph database with a pattern-matching query and rewriting engine.**

AtomSpace is OpenCog's in-memory knowledge representation database. It stores immutable, typed s-expressions (Atoms) as a metagraph, with mutable key-value Values attached to each Atom. Queries are themselves graphs, run by a pattern engine that supports graph rewriting, and graphs can be executed as Atomese. It is a platform for AGI research, not an end-user app.

- **+** Queries are stored as graphs, enabling inverted searches and rule engines built on the database
- **+** Pattern engine handles unordered sets, globs, negation as failure and for-all predicates
- **+** Attached Values can be dynamic streams, so graphs describe data flows
- **+** Callbacks into Scheme, Python or Haskell; disk and network storage via add-on modules
- **−** README admits a steep learning curve and unconventional APIs versus JSON, SQL or property graphs
- **−** Whole database lives in RAM; persistence needs separate add-on repos
- **−** Several dependent projects are listed as zombie or dead, including PLN and the opencog repo
- **−** No LLM, embedding or model integration described in the README

<sub>no GPU · [Repo](https://github.com/opencog/atomspace) · [📖 Docs ↗](https://wiki.opencog.org/w/AtomSpace) · [🌐 Site ↗](https://wiki.opencog.org/w/AtomSpace) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/atomspace/)</sub>

<a name="siftly"></a>
### #&#8288;99 [siftly](https://github.com/viperrcrypto/siftly) <sub>score [35](../README.md#-how-we-rank "Score 35/100. Adoption: known (46) · Freshness: recent (55) · Maintenance: weak (0) · Agent-ready: minimal (40) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.1k · MIT · Apr 2026</sub>

**X bookmark manager with AI tagging and search.**

Siftly imports Twitter/X bookmarks into a local SQLite database, extracts text from images, and assigns each bookmark to 1–3 categories. Search combines SQLite FTS5 with Claude reranking across tweet text, image OCR, and tags, and an interactive mindmap lets you browse bookmarks by category. The app uses TypeScript 5 and Next.js 16 and runs on port 3000.

- **+** Re-import skips duplicates, and interrupted AI processing resumes where it stopped.
- **+** Exports bookmarks as CSV or JSON and bundles category media in ZIP files.
- **+** Keeps bookmarks in a local SQLite file and supports Anthropic-compatible local endpoints.
- **−** Import requires exporting JSON from a logged-in X browser session and uploading it.
- **−** Automatic Claude Code sign-in detection works only on macOS.
- **−** AI processing sends tweet text and image data to the configured endpoint.

<sub>no GPU · Docker + Compose · Needs Node.js 18+, npm · Models: Anthropic Haiku 4.5 (default), Sonnet 4.6, Opus 4.6, OpenAI GPT-4.1 Mini, GPT-4.1 Nano, GPT-4.1, o4-mini, o3, MiniMax M2.7 (1M context), M2.5, M2.5-highspeed, Anthropic-compatible endpoints · port 3000 · [Repo](https://github.com/viperrcrypto/siftly) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/siftly/)</sub>

<a name="searchat"></a>
### #&#8288;100 [searchat](https://github.com/yokingma/searchat) <sub>score [34](../README.md#-how-we-rank "Score 34/100. Adoption: niche (5) · Freshness: active (96) · Maintenance: weak (0) · Agent-ready: minimal (40) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.1k · MIT · Sep 2026</sub>

**Conversational AI search engine with a LangGraph-based Deep Research mode.**

SearChat is a Vue 3 and Koa (TypeScript) web app that answers questions by querying a search backend and passing results to an LLM through OpenAI, Anthropic, Gemini or Vertex AI APIs. It supports SearXNG, Bing, Google, Tavily, Exa, Bocha and ChatGLM search. A Deep Research mode runs iterative searches on LangChain/LangGraph and writes cited reports; it is also published as the npm package `deepsearcher`.

- **+** Many search backends, including self-hosted SearXNG that needs no API key
- **+** Deep Research mode is reusable as the standalone `deepsearcher` npm package
- **+** Chat history stays in the browser (IndexedDB/LocalStorage), not on the server
- **+** Providers and models set in one model.json, with a separate intent-analysis model
- **−** Needs a model with tool calling for good results
- **−** No local model runtime; relies on external LLM APIs or compatible endpoints
- **−** MCP support, image search and file parsing are listed as TODO
- **−** No user accounts; history is per-browser and not shared across devices

<sub>no GPU · Docker + Compose · Needs LLM API key (OpenAI, Anthropic, Gemini or Vertex AI), Search backend (SearXNG, Bing, Google, Tavily, Exa, Bocha or ChatGLM), Node.js >= 20 for local development · Models: OpenAI-compatible, Anthropic, Google Gemini, Google Vertex AI · port 3000 · [Repo](https://github.com/yokingma/searchat) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/searchat/)</sub>

<a name="beever-atlas"></a>
### #&#8288;101 [beever-atlas](https://github.com/beever-ai/beever-atlas) <sub>score [34](../README.md#-how-we-rank "Score 34/100. Adoption: niche (0) · Freshness: active (80) · Maintenance: patchy (33) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 454 · Apache-2.0 · Jul 2026</sub>

**Builds a cited per-channel wiki from Slack, Discord, Teams and Mattermost chats.**

Beever Atlas syncs team chat history from Slack, Discord, Microsoft Teams and Mattermost, extracts atomic facts with a 6-stage Google ADK pipeline, and stores them in Weaviate (semantic) and Neo4j (graph). It generates a per-channel wiki with topics, people and decisions, and answers questions with citations to source messages. Access is through a React dashboard or a 28-tool MCP server for Claude Code and Cursor.

- **+** Answers cite the source chat messages; wiki claims link back to them
- **+** Query router chooses semantic or graph retrieval per question
- **+** MCP server with 28 tools, per-agent auth, plus a stdio mode
- **+** Many LLM and embedding providers, including Ollama for local use
- **−** Needs four datastores (Weaviate, Neo4j, MongoDB, Redis) plus three app services
- **−** Default setup uses Gemini and Jina API keys, so chat data goes to external APIs
- **−** Dev-default tokens ship in .env.example and must be rotated before production
- **−** Sources are chat platforms and file imports; no general document ingestion described

<sub>no GPU · Docker + Compose · Needs Weaviate, Neo4j, MongoDB, Redis, Google Gemini API, Jina API · Models: Google Gemini, OpenAI, Anthropic, Mistral, DeepSeek · port 3000 · [Repo](https://github.com/beever-ai/beever-atlas) · [📖 Docs ↗](https://docs.beever.ai/atlas) · [🌐 Site ↗](https://beever.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/beever-atlas/)</sub>

<a name="rag-web-ui"></a>
### #&#8288;102 [rag-web-ui](https://github.com/rag-web-ui/rag-web-ui) <sub>score [31](../README.md#-how-we-rank "Score 31/100. Adoption: known (48) · Freshness: recent (55) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.3k · Apache-2.0 · Apr 2026</sub>

**Knowledge-base Q&A web app with FastAPI backend and Next.js frontend.**

RAG Web UI lets you upload PDF, DOCX, Markdown and text files, chunks and embeds them asynchronously, and answers questions with cited references in a chat interface. The backend is FastAPI with LangChain, MySQL, MinIO and a ChromaDB or Qdrant vector store. It works with OpenAI, DeepSeek, MiniMax or Ollama models and exposes an OpenAPI interface for retrieving knowledge-base context.

- **+** Switchable vector store: ChromaDB or Qdrant via VECTOR_STORE_TYPE
- **+** Chat answers include reference citations to source chunks
- **+** Supports OpenAI, DeepSeek, MiniMax and local Ollama for chat and embeddings
- **+** API key management and OpenAPI endpoints for retrieving context from outside the UI
- **−** README says it is not production-ready and asks users not to use it commercially
- **−** Needs MySQL, MinIO and a vector store alongside the app, so many services to run
- **−** Document formats limited to PDF, DOCX, Markdown and text
- **−** Defaults look inconsistent: MySQL user postgres, Ollama embedding model deepseek-r1:7b

<sub>RAM ≥ 8 GB · GPU optional · Compose · Needs MySQL, MinIO, ChromaDB or Qdrant, Docker Compose · Models: OpenAI, DeepSeek, MiniMax, Ollama, DashScope embeddings · [Repo](https://github.com/rag-web-ui/rag-web-ui) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/rag-web-ui/)</sub>

<a name="deepbi"></a>
### #&#8288;103 [deepbi](https://github.com/deepinsight-ai/deepbi) <sub>score [31](../README.md#-how-we-rank "Score 31/100. Adoption: known (38) · Freshness: recent (67) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.4k · MIT · Aug 2026</sub>

**Conversational BI tool that turns questions into SQL queries and dashboards.**

DeepBI is a data analysis platform where an LLM answers questions about connected databases, generates persistent queries and visualizations from chat, and assembles them into dashboards. It connects to MySQL, PostgreSQL, Doris, StarRocks, MongoDB and CSV/Excel imports. It installs via a Docker script, a Windows exe or an Ubuntu script, with the web UI on port 8338.

- **+** Supports MySQL, PostgreSQL, Doris, StarRocks, MongoDB and CSV/Excel sources
- **+** Chat-generated queries are saved and can be placed on dashboards
- **+** Low minimum footprint: 1 core and 2 GB RAM, 2 core 4 GB recommended
- **+** Install options include Docker, a Windows exe and an Ubuntu script
- **−** Automated analysis reports are listed as still to be developed
- **−** Last tagged release is from October 2024
- **−** Ubuntu install needs Python 3.8, PostgreSQL 16 and Redis
- **−** UI and manual are limited to English and Chinese

<sub>RAM ≥ 2 GB · Docker + Compose · Needs Redis, PostgreSQL 16, Python 3.8 · port 8338 · [Repo](https://github.com/deepinsight-ai/deepbi) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/deepbi/)</sub>

<a name="aperag"></a>
### #&#8288;104 [aperag](https://github.com/apecloud/aperag) <sub>score [30](../README.md#-how-we-rank "Score 30/100. Adoption: niche (13) · Freshness: recent (70) · Maintenance: weak (18) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.3k · Apache-2.0 · Oct 2026</sub>

**RAG platform combining graph, vector and full-text search with built-in agents.**

ApeRAG is a self-hosted RAG platform with a FastAPI backend and React frontend. It indexes documents into five index types (vector, full-text, graph, summary, vision), using a modified LightRAG for the knowledge graph with entity merging. It includes agents with MCP tool support, an MCP server endpoint, and optional MinerU-based parsing for complex documents.

- **+** Five index types in one retrieval pipeline, including graph and vision indexes
- **+** Exposes an MCP server at /mcp/ with API-key auth for external assistants
- **+** Helm chart and KubeBlocks scripts deploy PostgreSQL, Redis, Qdrant, Elasticsearch
- **+** Optional MinerU parsing service with GPU profile for tables and formulas
- **−** Needs PostgreSQL, Redis, Qdrant and Elasticsearch, so heavier than single-binary tools
- **−** Last tagged release is March 2025, while commits continue into 2026
- **−** Optional doc-ray parsing service needs 4+ CPU cores and 8GB+ RAM on Kubernetes
- **−** Graph RAG is a fork of LightRAG, so upstream fixes need manual merging

<sub>RAM ≥ 4 GB · GPU optional · Docker + Compose · Needs PostgreSQL, Redis, Qdrant, Elasticsearch, Neo4j (optional), Docker Compose or Kubernetes with Helm · Models: unknown · port 3000 · [Repo](https://github.com/apecloud/aperag) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/aperag/)</sub>

<a name="videorag"></a>
### #&#8288;105 [videorag](https://github.com/hkuds/videorag) <sub>score [29](../README.md#-how-we-rank "Score 29/100. Adoption: popular (50) · Freshness: slowing (36) · Maintenance: weak (11) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.5k · custom license · Mar 2026</sub>

**Desktop app and algorithm for question answering over very long videos.**

Vimo is an Electron desktop app backed by a Python VideoRAG server. It indexes videos into a multi-modal knowledge graph and answers natural-language questions about them. The VideoRAG algorithm (arXiv 2502.01549) builds on nano-graphrag, LightRAG and ImageBind, and the repo includes the LongerVideos benchmark and evaluation scripts. Prebuilt app releases are not available yet, so setup is from source.

- **+** Targets videos of hundreds of hours on a single RTX 3090 (24GB)
- **+** Includes LongerVideos benchmark (164 videos, ~134.6 hours) with reproduction scripts
- **+** Reports 60.2% on Video-MME long track versus 51.8% to 56.3% for MiniCPM baselines
- **+** Supports queries across multiple videos
- **−** No downloadable release yet; macOS Apple Silicon beta is only announced
- **−** Must run a Python backend and Electron frontend from source
- **−** License is not detected (NOASSERTION), so reuse terms are unclear
- **−** Main README gives no model provider list; setup details live in subfolders

<sub>GPU required · Needs Python, Electron, Conda, ImageBind, nano-graphrag, LightRAG · Models: MiniCPM-o, MiniCPM-V, ImageBind · [Repo](https://github.com/hkuds/videorag) · [▶️ Demo ↗](https://www.youtube.com/watch?v=D5vsxcp4QZI) · [🌐 Site ↗](https://arxiv.org/abs/2502.01549) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/videorag/)</sub>

<a name="memfree"></a>
### #&#8288;106 [memfree](https://github.com/memfreeme/memfree) <sub>score [28](../README.md#-how-we-rank "Score 28/100. Adoption: niche (18) · Freshness: recent (76) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.5k · MIT · Jul 2026</sub>

**AI search engine over your bookmarks, files and the web, plus a UI page generator.**

MemFree is a Next.js/TypeScript hybrid search app that answers queries from your own files and bookmarks as well as web results from Google (via Serper) or Exa. It calls OpenAI, Claude or Gemini for answers and includes a separate generator that produces React, Tailwind and Shadcn UI pages from text or images. Self-hosting runs a frontend and a vector service with Bun, backed by Upstash Redis and external API keys.

- **+** Searches local files (PDF, Docx, PPTX, Markdown, text) and web results in one query
- **+** Syncs and indexes Chrome bookmarks, with a Chrome Web Store extension
- **+** Supports OpenAI, Claude and Gemini models, with Google, Exa and vector search backends
- **+** Many deploy paths documented: Vercel, Netlify, Railway, Zeabur, Fly.io, Cloudflare Pages
- **−** Self-hosting needs Upstash Redis plus OpenAI and Serper API keys; no local-model path described
- **−** No Docker or compose files; frontend and vector service are started separately with Bun
- **−** Queries go to third-party APIs, so they do not stay on your host
- **−** Search and page generator are bundled, which widens scope beyond private document Q&A

<sub>no GPU · Needs Bun, Upstash Redis, OpenAI API key, Serper API key · Models: OpenAI, Claude, Gemini · [Repo](https://github.com/memfreeme/memfree) · [▶️ Demo ↗](https://www.memfree.me) · [📖 Docs ↗](https://www.memfree.me/docs/one-click-deploy-ai-search) · [🌐 Site ↗](https://www.memfree.me) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/memfree/)</sub>

<a name="metascreener"></a>
### #&#8288;107 [metascreener](https://github.com/chaokunhong/metascreener) <sub>score [26](../README.md#-how-we-rank "Score 26/100. Adoption: niche (14) · Freshness: recent (74) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.3k · Apache-2.0 · Jun 2026</sub>

**Multi-LLM ensemble that screens systematic review papers with calibrated confidence.**

MetaScreener screens titles and abstracts for systematic reviews by sending each paper to 4+ open-source LLMs through OpenRouter. It applies rule checks, calibrates and aggregates confidence, and routes uncertain papers to human review. A Vue 3 web UI on a FastAPI backend also covers full-text screening, PDF data extraction and risk-of-bias assessment.

- **+** Four-tier router sends low-confidence or disputed papers to human review
- **+** Per-element PICO agreement scoring plus Platt/isotonic calibration, with Brier and WSS@95 metrics
- **+** Fixed temperature 0.0 and seed 42, with an audit trail logged per decision
- **+** Imports RIS, BibTeX, CSV and XLSX; exports CSV, Excel, JSON and RIS
- **−** Requires an OpenRouter API key; models run remotely, so abstracts leave your host
- **−** Per-paper cost of about $0.003-0.009 adds up on large result sets
- **−** Only OpenRouter is documented as a provider; no local model backend
- **−** Papers are processed one by one, which may be slow on large sets

<sub>no GPU · Docker · Needs OpenRouter API key, Python 3.11+, Tesseract OCR · Models: DeepSeek V3, Qwen 3, Kimi K2.5, Llama 4 Maverick, GLM 5 · port 8000 · [Repo](https://github.com/chaokunhong/metascreener) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/metascreener/)</sub>

<a name="kernel-memory"></a>
### #&#8288;108 [kernel-memory](https://github.com/dluc/kernel-memory) <sub>score [24](../README.md#-how-we-rank "Score 24/100. Adoption: known (32) · Freshness: slowing (46) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.2k · MIT · Jun 2026</sub>

**.NET RAG service that ingests documents and answers questions with citations.**

Kernel Memory is a Microsoft reference implementation of document memory for RAG. It runs as a web service on port 9001 or as an embedded .NET library. Ingestion extracts text, chunks it, creates embeddings and stores them in a vector DB. Queries return answers with source citations and tag filters. The README marks the repository as an archived research project with no support.

- **+** Many vector stores: Azure AI Search, Postgres, Qdrant, Elasticsearch, Redis, MongoDB Atlas, SQL Server
- **+** Runs as an HTTP service for any language or as an in-process .NET library
- **+** Answers include cited sources, token usage report and tag-based filters
- **+** Custom ingestion pipelines through pluggable handlers
- **−** README calls it an archived research project, not production software, with no support
- **−** Embedded mode and client libraries are .NET only; other languages use raw HTTP
- **−** Last release is 2025-05-09, well before the latest commit
- **−** Default setup needs an external LLM and embedding provider such as OpenAI

<sub>GPU optional · Docker · Needs OpenAI or Azure OpenAI API key (default setup), Vector store such as Azure AI Search, Qdrant or Postgres, Optional: RabbitMQ or Azure Queues, AWS S3 or Azure Blob · Models: OpenAI, Azure OpenAI, Ollama, ONNX, Anthropic · port 9001 · [Repo](https://github.com/dluc/kernel-memory) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/kernel-memory/)</sub>

<a name="r2r"></a>
### #&#8288;109 [r2r](https://github.com/sciphi-ai/r2r) <sub>score [23](../README.md#-how-we-rank "Score 23/100. Adoption: popular (70) · Freshness: quiet (0) · Maintenance: weak (0) · Agent-ready: none (15) (each out of 100, weighted). Click for how we rank.") · ⭐ 8.1k · MIT · Nov 2025</sub>

**RAG server with REST API, hybrid search, knowledge graphs and a research agent.**

R2R is a retrieval-augmented generation server built around a RESTful API, with Python and JavaScript SDKs. It ingests documents (txt, pdf, json, png, mp3), runs hybrid semantic and keyword search with reciprocal rank fusion, and extracts entities and relationships into knowledge graphs. A Deep Research agent does multi-step reasoning over your knowledge base and optionally the web.

- **+** Hybrid search combines semantic and keyword results with reciprocal rank fusion
- **+** Python and JavaScript SDKs over one REST API (examples use port 7272)
- **+** Includes user auth, collections and document management
- **+** Light mode runs from pip install; full mode uses Docker Compose with Postgres
- **−** Last release was 2025-06-06; later commits are unreleased
- **−** README gives no RAM or hardware requirements
- **−** Examples assume hosted LLMs (OpenAI, Anthropic); local model setup not shown
- **−** No bundled chat UI described in the README

<sub>Compose · Needs OpenAI API key (default in quick start), Postgres (full mode via Docker Compose) · Models: OpenAI, Anthropic · port 7272 · [Repo](https://github.com/sciphi-ai/r2r) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/r2r/)</sub>

<a name="enterprise-deep-research"></a>
### #&#8288;110 [enterprise-deep-research](https://github.com/salesforceairesearch/enterprise-deep-research) <sub>score [22](../README.md#-how-we-rank "Score 22/100. Adoption: niche (10) · Freshness: recent (64) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.2k · Apache-2.0 · Jun 2026</sub>

**Multi-agent deep research system that writes cited reports with steerable planning.**

Enterprise Deep Research is a LangGraph-based multi-agent system from Salesforce AI Research. A master planning agent decomposes a query and dispatches general, academic, GitHub and LinkedIn search agents, then a reflection step finds knowledge gaps and loops, optionally with human steering. It runs as a FastAPI backend with a React frontend on port 8000, plus a CLI for benchmark runs, and calls hosted LLM APIs.

- **+** Four specialized search agents: general, academic, GitHub, LinkedIn
- **+** Reflection loop with optional human-in-the-loop steering during a run
- **+** Supports OpenAI, Anthropic, Google, Groq and SambaNova models
- **+** Ships benchmark scripts and the EDR-200 dataset of 201 research trajectories
- **−** Requires a Tavily API key for search, a hosted third-party service
- **−** No local model backend listed; only hosted LLM providers are supported
- **−** Manual setup: Python venv plus Node build; no compose file
- **−** Enterprise claims are validated on internal datasets, which cannot be reproduced

<sub>no GPU · Docker · Needs Tavily API, Python 3.11+, Node.js 20.9.0+, LLM provider API key · Models: OpenAI, Anthropic, Google Gemini, Groq, SambaNova · port 8000 · [Repo](https://github.com/salesforceairesearch/enterprise-deep-research) · [📖 Docs ↗](https://deepwiki.com/SalesforceAIResearch/enterprise-deep-research) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/enterprise-deep-research/)</sub>

<a name="unblink"></a>
### #&#8288;111 [unblink](https://github.com/zapdos-labs/unblink) <sub>score [19](../README.md#-how-we-rank "Score 19/100. Adoption: niche (19) · Freshness: slowing (33) · Maintenance: weak (0) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.5k · AGPL-3.0 · Mar 2026</sub>

**Camera monitoring with VLM frame summaries, chat and video search.**

Unblink is a camera monitoring app written in Go. A node on your local network proxies RTSP and MJPEG cameras to a publicly reachable server, which handles auth and stores config in PostgreSQL. Qwen3-VL summarizes frames, and a SolidJS frontend lets you chat with your feeds or search recorded frames in plain language.

- **+** Node proxies cameras from a private network, so camera ports stay unexposed
- **+** Prebuilt node binaries for Linux and Windows on x86_64 and ARM64
- **+** Handles RTSP, MJPEG and WebRTC streams through go2rtc
- **+** Natural-language search over recorded frames and chat with camera feeds
- **−** Needs a publicly reachable server plus PostgreSQL, so setup is more than one binary
- **−** No tagged release; README installs the node from the main branch
- **−** AGPL-3.0 license restricts use in closed-source hosted services

<sub>Docker + Compose · Needs PostgreSQL, go2rtc · Models: Qwen3-VL · [Repo](https://github.com/zapdos-labs/unblink) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/unblink/)</sub>

<a name="graph-rag-agent"></a>
### #&#8288;112 [graph-rag-agent](https://github.com/1517005260/graph-rag-agent) <sub>score [18](../README.md#-how-we-rank "Score 18/100. Adoption: known (37) · Freshness: quiet (0) · Maintenance: weak (0) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.4k · MIT · Nov 2025</sub>

**GraphRAG reimplementation with DeepSearch and plan-execute-report agents on Neo4j.**

Builds a Neo4j knowledge graph from TXT, PDF, MD, DOCX, CSV, JSON and YAML files using LLM entity extraction, then answers questions with local, global, hybrid and deep-research search. A FusionGraphRAGAgent plans tasks, runs retrieval workers and writes long cited reports. Ships a FastAPI backend, a web frontend with reasoning traces, and an evaluation suite.

- **+** Incremental graph updates with entity disambiguation and alignment
- **+** Community detection with Leiden and SLLPA, plus community summaries
- **+** Debug UI shows LangGraph trace, matched graph nodes and source documents
- **+** Evaluation module covers answer, retrieval, graph and deep-research metrics
- **−** README and sample output are in Chinese; quick-start is in a separate file
- **−** Sample multi-agent query took about 159 seconds
- **−** Sample run's own consistency check flagged factual and citation errors
- **−** No tagged releases; last commit 2025-11-05

<sub>Compose · Needs Neo4j, LLM API · [Repo](https://github.com/1517005260/graph-rag-agent) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/graph-rag-agent/)</sub>

<a name="maestro"></a>
### #&#8288;113 [murtaza-nasir/maestro](https://github.com/murtaza-nasir/maestro) <sub>score [18](../README.md#-how-we-rank "Score 18/100. Adoption: niche (18) · Freshness: slowing (43) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.5k · AGPL-3.0 · Apr 2026</sub>

**Multi-agent research platform that writes long reports from documents and web.**

Planning, Research, Reflection and Writing agents run research missions over uploaded PDF, Word and Markdown documents and web search, producing long reports with visible agent steps. Retrieval uses BGE-M3 embeddings in PostgreSQL with pgvector; any OpenAI-compatible API, including Azure OpenAI, can serve the models. Docker Compose stack on http://localhost with CPU and NVIDIA variants.

- **+** Mission checkpoints allow pause, resume and writing-phase recovery
- **+** Local embeddings (BGE-M3) and pgvector; local LLMs via OpenAI-compatible API
- **+** Search providers: Tavily, LinkUp, Jina and SearXNG
- **+** CPU-only compose file plus automatic NVIDIA GPU detection
- **−** 16 GB RAM minimum (32 GB recommended) and 30 GB disk
- **−** Alpha (v0.1.10-alpha); last commit April 2026
- **−** Dual-licensed AGPLv3 or commercial; proprietary use needs a paid license
- **−** First startup takes 5 to 10 minutes while models download

<sub>RAM ≥ 16 GB · GPU optional · Compose · Needs Docker Compose v2+, API key for an AI provider or an OpenAI-compatible endpoint, PostgreSQL with pgvector (in compose) · Models: OpenAI-compatible APIs, Azure OpenAI (GPT-5), BGE-M3 embeddings · port 80 · [Repo](https://github.com/murtaza-nasir/maestro) · [📖 Docs ↗](https://murtaza-nasir.github.io/maestro/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/maestro/)</sub>

<a name="flashrank"></a>
### #&#8288;114 [flashrank](https://github.com/prithivirajdamodaran/flashrank) <sub>score [17](../README.md#-how-we-rank "Score 17/100. Adoption: niche (2) · Freshness: recent (55) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.0k · Apache-2.0 · Jul 2026</sub>

**Python library that reranks search results with small cross-encoder or LLM models.**

FlashRank adds a reranking step to existing search and RAG pipelines in Python, without requiring Torch or Transformers. It ships pairwise cross-encoder models (default ms-marco-TinyBERT-L-2-v2, about 4MB) that run on CPU, plus an optional listwise LLM reranker, rank_zephyr_7b_v1_full, as a 4-bit GGUF of about 4GB. Passages go in as dicts with id, text and meta, and come back sorted with scores.

- **+** No Torch or Transformers dependency; default ~4MB model runs on CPU
- **+** Several models: MiniLM-L-12 (~34MB), rank-T5-flan, multilingual MultiBERT, Arabic reranker
- **+** Small package suits serverless; cache_dir option documented for read-only AWS Lambda
- **+** Simple API: Ranker and RerankRequest, with passage ids and metadata passed through
- **−** Cross-encoder models cap at 512 tokens; longer passages need the listwise LLM model
- **−** rank_zephyr integration handles at most 20 passages per pass; no sliding window
- **−** Last release was 2024-11-29; detailed benchmarking is marked TBD in the README
- **−** Library only, no server; you wrap it in your own service

<sub>no GPU · Models: ms-marco-TinyBERT-L-2-v2, ms-marco-MiniLM-L-12-v2, rank-T5-flan, ms-marco-MultiBERT-L-12, ce-esci-MiniLM-L12-v2 · [Repo](https://github.com/prithivirajdamodaran/flashrank) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/flashrank/)</sub>

<a name="trieve"></a>
### #&#8288;115 [trieve](https://github.com/devflowinc/trieve) <sub>score [16](../README.md#-how-we-rank "Score 16/100. Adoption: known (41) · Freshness: quiet (12) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.7k · MIT · Jan 2026</sub>

**Search, recommendation and RAG API server built on Qdrant and Postgres.**

Trieve is a Rust server that indexes text chunks and exposes dense vector search, SPLADE sparse search, hybrid search with cross-encoder re-ranking, recommendations and RAG routes through a REST API. It uses Qdrant for vectors, OpenAI or Jina embeddings, and OpenRouter for LLM access, with optional bring-your-own models. It ships a dashboard, search and chat frontends, plus TypeScript and Python SDKs.

- **+** Hybrid search combines dense vectors, SPLADE sparse vectors and bge-reranker-large re-ranking
- **+** Filters by date, tag, numeric and substring; groups chunks by file; recency biasing
- **+** OpenAPI spec, TypeScript and Python SDKs, self-hosting guides for Compose, AWS, GCP, Kubernetes
- **+** Embedding, SPLADE, reranker and LLM models can be replaced with your own
- **−** Local setup spans Rust workers, several frontends, Qdrant, Postgres and embedding servers
- **−** Last tagged release is March 2025, well behind recent commits
- **−** Default embedding and RAG paths assume OpenAI, Jina or OpenRouter API keys
- **−** Self-hosting instructions live in external docs, not the README

<sub>GPU optional · Docker + Compose · Needs Qdrant, PostgreSQL, Docker Compose, OpenAI or Jina embeddings, OpenRouter · Models: OpenAI embeddings, Jina embeddings, naver/efficient-splade-VI-BT-large-query, BAAI/bge-reranker-large, OpenRouter LLMs · port 8090 · [Repo](https://github.com/devflowinc/trieve) · [▶️ Demo ↗](https://dashboard.trieve.ai) · [📖 Docs ↗](https://docs.trieve.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/trieve/)</sub>

<a name="huixiangdou"></a>
### #&#8288;116 [huixiangdou](https://github.com/internlm/huixiangdou) <sub>score [15](../README.md#-how-we-rank "Score 15/100. Adoption: known (39) · Freshness: quiet (13) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.5k · BSD-3-Clause · Nov 2025</sub>

**RAG assistant that answers technical questions in group chats without flooding.**

HuixiangDou builds a knowledge base from documents (pdf, word, excel, ppt, html, markdown, txt) and answers through a three-stage pipeline of preprocess, rejection and response. The rejection stage lets it stay silent on off-topic messages in group chats such as WeChat and Lark. It calls remote LLM APIs or a local vLLM server, and ships a Gradio UI, an HTTP server on port 23333, and a web front end and back end.

- **+** Rejection stage filters off-topic group messages, tuned with good and bad question lists
- **+** Runs CPU-only via a hosted API, or with 2GB or 10GB GPU configs
- **+** Hybrid retrieval: dense for documents, sparse for code, knowledge graph, web search, image-text
- **+** Includes WeChat, Lark, Gradio, HTTP API and multi-tenant web integrations
- **−** WeChat integration needs a paid wkteam service or an Android accessibility workaround
- **−** Many integration docs are in Chinese only
- **−** Setup needs a long apt package list and a Hugging Face login for the BCE model
- **−** Authors point to HuixiangDou2 for GraphRAG, so this repo is the older version

<sub>GPU optional · Needs Hugging Face login (BCE embedding model), faiss, LLM API or vLLM server, apt packages (antiword, tesseract-ocr, poppler-utils, ffmpeg) · Models: DeepSeek, InternLM, GLM, KIMI, StepFun · port 23333 · [Repo](https://github.com/internlm/huixiangdou) · [▶️ Demo ↗](https://openxlab.org.cn/apps/detail/tpoisonooo/huixiangdou-web) · [📖 Docs ↗](https://huixiangdou.readthedocs.io/en/latest/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/huixiangdou/)</sub>

<a name="rocketnotes"></a>
### #&#8288;117 [rocketnotes](https://github.com/fynnfluegge/rocketnotes) <sub>score [14](../README.md#-how-we-rank "Score 14/100. Adoption: niche (17) · Freshness: quiet (18) · Maintenance: weak (0) · Agent-ready: minimal (40) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.5k · Apache-2.0 · Feb 2026</sub>

**Markdown note-taking app with AI chat, semantic search and agentic filing.**

Rocketnotes is a web and Electron Markdown notes app with a nested document tree, Katex and Mermaid support, and code highlighting. AI features include chat over your documents, Copilot-style text completion, voice-to-text, semantic search, and an inbox where an agent files snippets into relevant existing documents. It runs hosted on AWS or fully locally with Docker, using Ollama and ChromaDB.

- **+** Local Docker mode uses Ollama and ChromaDB, so AI processing stays on your machine
- **+** Exposes the knowledge base as an MCP server for other LLM apps
- **+** Agentic Zettelkasten inbox files snippets into existing documents automatically
- **+** Cloud LLM options: OpenAI, Anthropic and Together AI, switchable per use
- **−** Hosted version depends on AWS stack (Cognito, DynamoDB, S3, S3 Vectors)
- **−** macOS dmg is not signed with an Apple developer license; needs manual override
- **−** Local setup details live in separate INSTALLATION.md, not in the README
- **−** Mixed Go, Python and Angular backend and frontend adds moving parts to self-host

<sub>GPU optional · Docker + Compose · Needs Ollama, ChromaDB, AWS (DynamoDB, S3, Cognito, S3 Vectors) for hosted version · Models: Ollama, OpenAI, Anthropic, Together AI · [Repo](https://github.com/fynnfluegge/rocketnotes) · [▶️ Demo ↗](https://app.takeniftynotes.net) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/rocketnotes/)</sub>

<a name="wikichat"></a>
### #&#8288;118 [wikichat](https://github.com/stanford-oval/wikichat) <sub>score [11](../README.md#-how-we-rank "Score 11/100. Adoption: niche (21) · Freshness: quiet (14) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.6k · Apache-2.0 · Jan 2026</sub>

**Chatbot that grounds LLM answers in Wikipedia retrieval through a 7-stage pipeline.**

WikiChat answers questions by retrieving passages from 25 language Wikipedias and running a multi-stage LLM pipeline (claim extraction, verification, reranking) to produce responses with inline citations. It works with 100+ LLMs via LiteLLM and uses Qdrant with Snowflake Arctic embeddings for search. Retrieval defaults to a free rate-limited hosted API, or you can build your own index from Wikipedia dumps or custom JSONL documents.

- **+** Inline citations and multi-stage fact checking aimed at reducing hallucination
- **+** Works with 100+ LLMs via LiteLLM, including OpenAI-compatible local endpoints
- **+** Hosted Wikipedia search API in 25 languages works with no local setup
- **+** Indexing scripts for custom JSONL documents and Wikipedia HTML dumps
- **−** Each answer takes several LLM calls, raising latency and API cost
- **−** Tested only on Ubuntu 20.04 with Python 3.11; Windows and macOS may need troubleshooting
- **−** Local indexing needs a GPU with at least 13GB memory, plus Docker, Redis and Qdrant
- **−** Multi-user web deployment stores conversations in Azure Cosmos DB by default

<sub>GPU optional · Needs Docker, Redis Stack, Qdrant, Text Embedding Inference, pixi, Chainlit, Azure Cosmos DB (optional) · Models: OpenAI, Azure, Anthropic, Mistral, Together.ai · [Repo](https://github.com/stanford-oval/wikichat) · [▶️ Demo ↗](https://wikichat.genie.stanford.edu) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/wikichat/)</sub>

<a name="ai-search-hub"></a>
### #&#8288;119 [ai-search-hub](https://github.com/minsight-ai-info/ai-search-hub) <sub>score [9](../README.md#-how-we-rank "Score 9/100. Adoption: niche (13) · Freshness: recent (51) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Penalty: no license. Click for how we rank.") · ⭐ 1.3k · no license · Apr 2026</sub>

**Agent skill that sends one query to Gemini, Grok, Doubao, Kimi and others via Chrome.**

An agent skill that drives the web chat UIs of eight AI platforms (Gemini, Grok, Doubao, Yuanbao, LongCat, Qwen, MiniMax, Kimi) through a Chrome debug session. It runs `scripts/run_web_chat.py` with a site and prompt, writes the reply to a text file, and routes queries by platform strength per ROUTING.md. The aim is reaching WeChat, Douyin, Weibo and X content through those platforms instead of writing scrapers.

- **+** Covers eight platforms, including Chinese ones that reach WeChat and Douyin content
- **+** Simple CLI: --site, --prompt, --output per run, easy to call from any agent
- **+** Ships an agent config for Claude Code, Codex CLI, Cursor, OpenClaw and others
- **+** Routing guide maps question types to the platform whose data source fits
- **−** Depends on browser automation of consumer chat sites, which can break when pages change
- **−** Needs logins on each platform; captchas and rate limits remain the user's problem
- **−** Queries go to third-party services, so nothing stays private to your host
- **−** No license file detected, though a badge claims MIT; no release or Docker setup

<sub>no GPU · Needs Python 3, Chrome with remote debugging, Accounts on the target AI platforms · Models: Gemini, Grok, Doubao, Yuanbao, LongCat · [Repo](https://github.com/minsight-ai-info/ai-search-hub) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/ai-search-hub/)</sub>

<a name="minima"></a>
### #&#8288;120 [minima](https://github.com/minima-ai-inc/minima) <sub>score [6](../README.md#-how-we-rank "Score 6/100. Adoption: niche (5) · Freshness: quiet (16) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.1k · MPL-2.0 · Jan 2026</sub>

**Local document RAG with Ollama, OpenAI-compatible LLMs, ChatGPT or MCP front ends.**

Minima indexes a local folder (pdf, xls, docx, txt, md, csv) into Qdrant using Sentence Transformer embeddings, then answers questions over it. It runs in four modes: fully local with Ollama and a BAAI reranker, a custom OpenAI-compatible LLM endpoint, a ChatGPT custom GPT, or an MCP server for Claude Desktop and GitHub Copilot. A chat UI is served on port 3000, and an Electron app is available for the local mode.

- **+** Four modes, from fully offline to ChatGPT or Claude as the front end
- **+** Custom LLM mode works with vLLM, TGI, LiteLLM, LocalAI or any OpenAI-compatible endpoint
- **+** MCP server for Claude Desktop and GitHub Copilot over stdio
- **+** Recursive indexing of a local folder covering pdf, xls, docx, txt, md and csv
- **−** Only Sentence Transformer embedding models are supported; tested mainly with all-mpnet-base-v2
- **−** Custom LLM mode skips reranking and uses direct vector search only
- **−** ChatGPT mode needs a Firebase-backed account and OTP login, so it is not offline
- **−** No tagged release, and last commit was in January 2026

<sub>Needs Docker Compose, Qdrant, Ollama (local mode), uv and Python >=3.10 (MCP), Node.js and npm (Electron app) · Models: Ollama models, OpenAI-compatible LLMs (vLLM, TGI, LocalAI, LiteLLM), Sentence Transformers embeddings, BAAI rerankers, ChatGPT · port 3000 · [Repo](https://github.com/minima-ai-inc/minima) · [🌐 Site ↗](https://mnma.ai/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/minima/)</sub>

<a name="webwhiz"></a>
### #&#8288;121 [webwhiz](https://github.com/webwhiz-ai/webwhiz) <sub>score [3](../README.md#-how-we-rank "Score 3/100. Adoption: niche (4) · Freshness: quiet (6) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.0k · AGPL-3.0 · Dec 2025</sub>

**Chatbot builder that crawls your website and answers questions from its content.**

WebWhiz crawls a website URL or pasted content, builds embeddings, and serves a support chatbot that is embedded with a script tag. The stack is a NestJS API, a JS Celery worker for crawling and embeddings, and a Python worker for similarity and HTML/PDF extraction, backed by MongoDB and Redis. It requires an OpenAI key, and embeddings are held in Redis.

- **+** Docker Compose setup brings up the UI on port 3030 and the API on 3000
- **+** Embeds on a site with a small script tag or an npm SDK
- **+** Accepts pasted custom content alongside crawled pages
- **+** API, JS worker and Python worker run as separate processes
- **−** Only OpenAI is documented as the model provider; no local models
- **−** Embeddings live in Redis; a dedicated vector database is not supported out of the box
- **−** Last tagged release is from 2023-08-22
- **−** AGPL-3.0 license obliges source sharing for modified network-hosted versions

<sub>no GPU · Docker + Compose · Needs OpenAI API, MongoDB 6, Redis 7, Node 18, Python 3.6+ · Models: OpenAI · port 3030 · [Repo](https://github.com/webwhiz-ai/webwhiz) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/webwhiz/)</sub>

<sub>Written from each project README and checked facts; see [how this works](../README.md#-how-this-works). Wrong? [Tell us](https://github.com/archestack/best-of-ai/issues/new/choose).</sub>
