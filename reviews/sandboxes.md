# 🛡️ Sandboxes reviews · Best of Open-Source AI

Isolated runtimes where agents execute code, browse or use tools safely. Back to the [leaderboard](../README.md#%EF%B8%8F-sandboxes).

<sub>🌐 Also on the web: [Sandboxes on archestack.com](https://archestack.com/best-of-ai/sandboxes/), each project on its own page.</sub>

<a name="lightpanda"></a>
### 🥇 [Lightpanda](https://github.com/lightpanda-io/browser) <sub>score [94](../README.md#-how-we-rank "Score 94/100. Adoption: widely used (98) · Freshness: active (100) · Maintenance: healthy (92) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 44k · AGPL-3.0 · Dec 2026</sub>

**Headless browser written in Zig with CDP server, MCP server and agent mode.**

Lightpanda is a headless browser written from scratch in Zig, using V8 for JavaScript, libcurl for HTTP and html5ever for parsing. It serves CDP and WebDriver BiDi so Puppeteer and Playwright can connect, dumps pages as HTML, markdown or structured data, and includes an MCP server. An agent mode drives pages from an LLM and exports sessions as replayable PandaScript files.

- **+** README benchmark: 123MB peak and 5s for 100 pages versus Chrome's 2GB and 46s
- **+** Puppeteer and Playwright connect over CDP on port 9222; WebDriver BiDi also supported
- **+** Built-in MCP server over stdio or HTTP, with isolated per-session cookies and pages
- **+** Agent sessions export to deterministic PandaScript that replays without an LLM
- **−** No native Windows binary; requires WSL2
- **−** Linux binaries need glibc 2.35+ (2.38 on arm64), so Alpine images fail
- **−** Usage telemetry is on by default and must be disabled via environment variable
- **−** AGPL-3.0 license may restrict embedding in closed-source services

<sub>no GPU · Docker · Needs V8, libcurl, html5ever · Models: Anthropic, OpenAI, Gemini, Vertex AI, Mistral · port 9222 · [Repo](https://github.com/lightpanda-io/browser) · [📖 Docs ↗](https://lightpanda.io/docs/open-source/guides/mcp-server) · [🌐 Site ↗](https://lightpanda.io) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/lightpanda/)</sub>

<a name="openshell"></a>
### 🥈 [OpenShell](https://github.com/nvidia/openshell) <sub>score [92](../README.md#-how-we-rank "Score 92/100. Adoption: widely used (88) · Freshness: active (100) · Maintenance: healthy (89) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 23k · Apache-2.0 · Dec 2026</sub>

**Policy-enforced sandbox runtime for autonomous AI agents.**

OpenShell runs each agent in an isolated sandbox where kernel controls limit file access and system calls, and every outbound network connection passes a policy check. Credentials are injected only into requests to approved endpoints, so agents never see the real secrets. Policy changes are checked with formal verification before approval. It ships a CLI, a gateway, a Helm chart and SDKs for Python, TypeScript, Go and Rust.

- **+** Kernel-level enforcement of file, syscall and network policy per agent sandbox
- **+** Credentials are added only to requests bound for approved endpoints
- **+** Formal verification flags risky policy changes for human review
- **+** SDKs for Python, TypeScript, Go and Rust; gateway deploys on Kubernetes via Helm
- **−** Native Windows support is limited; WSL 2 is marked experimental
- **−** Default sandbox image has no agent installed; you set up the agent yourself
- **−** Kubernetes deployment requires a CNI that enforces NetworkPolicy
- **−** Repository is mid-move to the ai-openshell org and CNCF governance

<sub>GPU optional · Docker + Compose · Needs Docker, Podman or host virtualization, Kubernetes with NetworkPolicy-enforcing CNI (optional, for Helm) · [Repo](https://github.com/nvidia/openshell) · [▶️ Demo ↗](https://brev.nvidia.com/launchable/deploy/now?launchableID=env-3Ap3tL55zq4a8kew1AuW0FpSLsg) · [📖 Docs ↗](https://docs.nvidia.com/openshell/latest/index.html) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/openshell/)</sub>

<a name="obscura"></a>
### 🥉 [Obscura](https://github.com/h4ckf0r0day/obscura) <sub>score [91](../README.md#-how-we-rank "Score 91/100. Adoption: widely used (96) · Freshness: active (100) · Maintenance: healthy (83) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 44k · Apache-2.0 · Dec 2026</sub>

**Headless browser engine in Rust with V8 and a Chrome DevTools Protocol server.**

Obscura is a headless browser written in Rust that runs JavaScript through embedded V8 and exposes a CDP server (default port 9222), so Puppeteer and Playwright can connect to it instead of headless Chrome. It also has CLI commands for fetching pages, parallel scraping, screenshots, PDF export and DOM-to-Markdown. An optional stealth build adds fingerprint randomization and tracker blocking.

- **+** Puppeteer and Playwright connect over CDP, so existing scripts need little change
- **+** README reports ~30 MB memory and ~70 MiB binary, versus 200+ MB for headless Chrome
- **+** Renders CSS layout, screenshots and PDFs without Chromium
- **+** Blocks private-network fetches by default as SSRF protection
- **−** Independent rendering engine; long-tail CSS, some Web APIs and media playback differ from Chromium
- **−** Stealth transport needs a separate build or archive plus CMake and Clang to compile
- **−** Benchmark figures are the project's own; the full suite lives in a separate repo
- **−** Hosted Obscura Cloud is only a waitlist; self-hosting means running your own proxies

<sub>no GPU · Docker · port 9222 · [Repo](https://github.com/h4ckf0r0day/obscura) · [📖 Docs ↗](https://github.com/h4ckf0r0day/obscura/tree/main/docs) · [🌐 Site ↗](https://obscura.sh) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/obscura/)</sub>

<a name="nemoclaw"></a>
### #&#8288;4 [NemoClaw](https://github.com/nvidia/nemoclaw) <sub>score [91](../README.md#-how-we-rank "Score 91/100. Adoption: widely used (91) · Freshness: active (100) · Maintenance: healthy (98) · Agent-ready: minimal (45) (each out of 100, weighted). Click for how we rank.") · ⭐ 23k · Apache-2.0 · Dec 2026</sub>

**Reference stack for running AI agents inside OpenShell sandboxes.**

NemoClaw is NVIDIA's CLI-driven reference stack that installs and runs supported agents (OpenClaw by default, Hermes, LangChain Deep Agents Code) inside NVIDIA OpenShell sandboxes. It adds guided onboarding, managed inference, egress network policy with operator approval, managed integrations and state persistence. The README labels it alpha and points new projects to a separate Agent Configs line.

- **+** Runs three agents (OpenClaw, Hermes, Deep Agents Code) under one CLI and sandbox model
- **+** Network policy with baseline rules, operator approval flow and presets for egress control
- **+** Guided installer with express presets for supported DGX and WSL hosts
- **+** Apache-2.0, backed by NVIDIA with published docs and private security reporting
- **−** Alpha project; no guaranteed response times on issues, discussions or pull requests
- **−** README says new development focuses on Agent Configs, not this main-branch experience
- **−** Depends on NVIDIA OpenShell, so it is not a standalone sandbox
- **−** No tagged release; installation goes through a terminal installer

<sub>Needs NVIDIA OpenShell · [Repo](https://github.com/nvidia/nemoclaw) · [📖 Docs ↗](https://docs.nvidia.com/nemoclaw/latest/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/nemoclaw/)</sub>

<a name="opensandbox"></a>
### #&#8288;5 [opensandbox](https://github.com/opensandbox-group/opensandbox) <sub>score [90](../README.md#-how-we-rank "Score 90/100. Adoption: widely used (85) · Freshness: active (100) · Maintenance: healthy (91) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 19k · Apache-2.0 · Dec 2026</sub>

**Sandbox runtime and API for agents to run code, commands, files and browsers.**

OpenSandbox is a sandbox server with a unified lifecycle and execution API. Agents use it to run commands, write files, execute code and drive browsers or desktops in isolated environments. It runs locally on Docker or on Kubernetes, with an optional Firecracker + OverlayBD runtime for fast MicroVM sandboxes. SDKs exist for Python, Java/Kotlin, TypeScript, C# and Go, plus an `osb` CLI and an MCP server.

- **+** SDKs for Python, Java/Kotlin, TypeScript, C# and Go, plus CLI and MCP server
- **+** Same lifecycle API on local Docker and Kubernetes
- **+** Per-sandbox egress policies, ingress gateway and a credential vault for outbound calls
- **+** Fast Sandbox runtime reports 65.3 ms P50 create and pause/resume of memory and disk
- **−** Docker required locally; Fast Sandbox needs Kubernetes with Firecracker, a heavier setup
- **−** Umbrella releases have a tracked gap in image signing and provenance
- **−** Benchmark figures are project-reported for the Fast Sandbox runtime only
- **−** Local quick start requires Python 3.10+ to run the server

<sub>no GPU · Needs Docker, Kubernetes (optional), Python 3.10+ · [Repo](https://github.com/opensandbox-group/opensandbox) · [📖 Docs ↗](https://open-sandbox.ai) · [🌐 Site ↗](https://open-sandbox.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/opensandbox/)</sub>

<a name="cubesandbox"></a>
### #&#8288;6 [cubesandbox](https://github.com/tencentcloud/cubesandbox) <sub>score [85](../README.md#-how-we-rank "Score 85/100. Adoption: popular (79) · Freshness: active (100) · Maintenance: healthy (90) · Agent-ready: minimal (45) (each out of 100, weighted). Click for how we rank.") · ⭐ 14k · custom license · Dec 2026</sub>

**KVM MicroVM sandbox service for AI agents with an E2B-compatible API.**

CubeSandbox runs each agent sandbox in its own KVM MicroVM (RustVMM) with a dedicated kernel. It exposes an E2B-compatible REST API, so E2B SDK clients can switch over by changing an environment variable. Snapshot cloning and resource pooling give a reported sub-60ms creation time and under 5MB overhead per sandbox, on one node or a multi-node cluster.

- **+** E2B SDK compatible, so existing E2B clients need only an environment variable change
- **+** Dedicated-kernel MicroVM per sandbox, plus eBPF isolation and L7 egress proxy
- **+** Reported 60ms cold start at single concurrency, P99 137ms at 50 concurrent creates
- **+** Snapshot, clone and rollback; web console; Terraform and Kubernetes deploy options
- **−** Requires x86_64 Linux with KVM; the dev-environment path is marked poor performance
- **−** Cross-node snapshots, JuiceFS backend and Kubernetes deploy are labeled preview
- **−** License not detected as a standard SPDX id; README badge says Apache 2.0
- **−** Multi-component stack (CubeMaster, Cubelet, CubeVS, CubeEgress) is heavier to run than Docker

<sub>no GPU · Docker · Needs KVM, x86_64 Linux, S3 or JuiceFS (optional, cross-node snapshots), Prometheus/Grafana (optional) · port 12088 · [Repo](https://github.com/tencentcloud/cubesandbox) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/cubesandbox/)</sub>

<a name="monty"></a>
### #&#8288;7 [monty](https://github.com/pydantic/monty) <sub>score [81](../README.md#-how-we-rank "Score 81/100. Adoption: popular (74) · Freshness: active (100) · Maintenance: fair (80) · Agent-ready: minimal (45) (each out of 100, weighted). Click for how we rank.") · ⭐ 10.0k · MIT · Dec 2026</sub>

**Rust-based Python interpreter for safely running LLM-generated code.**

Monty is a Python 3.14 subset interpreter written in Rust, embedded as a package for Python, JavaScript/TypeScript and Rust. Code from a model runs with no filesystem, environment variables or network, and reaches the host only through functions and mounts you pass in. The README reports under 1ms to start a sandbox from a running pool, versus about 1500ms for a sandbox service.

- **+** Sandbox starts in under 1ms from a pool, per the README
- **+** No filesystem, env or network access unless the host passes functions or mounts
- **+** Installs as a library via uv, npm or cargo; no container needed
- **+** Documents resource limits and snapshots; used for Code Mode in Pydantic AI
- **−** Runs only a subset of Python, so arbitrary libraries and code may not work
- **−** Server mode over gRPC is a separate Commercial Support product
- **−** Go and Dart bindings are community-maintained, not official
- **−** Isolation is by interpreter design rather than OS-level containment

<sub>no GPU · [Repo](https://github.com/pydantic/monty) · [📖 Docs ↗](https://pydantic.dev/docs/monty/) · [🌐 Site ↗](https://pydantic.dev/docs/monty/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/monty/)</sub>

<a name="microsandbox"></a>
### #&#8288;8 [microsandbox](https://github.com/superradcompany/microsandbox) <sub>score [80](../README.md#-how-we-rank "Score 80/100. Adoption: popular (72) · Freshness: active (100) · Maintenance: healthy (85) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 9.6k · Apache-2.0 · Dec 2026</sub>

**Embeddable microVM sandboxes for running untrusted code and AI agents.**

Microsandbox boots OCI images inside hardware-isolated microVMs, with a stated average boot under 100 ms. It ships an `msb` CLI and SDKs for TypeScript, Rust, Python, Go and Ruby that spawn VMs as child processes, with no daemon or server. It supports forking and snapshotting running sandboxes, network allowlists, and secrets kept outside the VM. The README labels it beta.

- **+** Embeds in-process via SDKs; no setup server or long-running daemon
- **+** Fork live sandboxes and snapshot/restore running state
- **+** Runs standard OCI images with network allowlists and host-scoped secrets
- **+** Runs on Linux (KVM), macOS (Apple Silicon) and Windows (WHP)
- **−** README marks it beta: expect breaking changes and missing features
- **−** Needs KVM on Linux, WHP on Windows, or Apple Silicon on macOS
- **−** First create() pulls the image, which can be slow on a cold cache

<sub>no GPU · Docker · Needs KVM (Linux), WHP (Windows), OCI registry access · [Repo](https://github.com/superradcompany/microsandbox) · [📖 Docs ↗](https://docs.microsandbox.dev) · [🌐 Site ↗](https://microsandbox.dev) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/microsandbox/)</sub>

<a name="smolvm"></a>
### #&#8288;9 [smolvm](https://github.com/smol-machines/smolvm) <sub>score [80](../README.md#-how-we-rank "Score 80/100. Adoption: popular (61) · Freshness: active (100) · Maintenance: healthy (97) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 7.5k · Apache-2.0 · Dec 2026</sub>

**MicroVM runtime with live checkpoints and branching for agent sandboxes.**

smolvm runs each workload in its own libkrun microVM with a separate guest kernel, using Hypervisor.framework, KVM or Windows Hypervisor Platform. It boots any OCI image without a Docker daemon. It can checkpoint a running machine (RAM, CPU, disks), branch it copy-on-write, and pack it into a single .smolmachine executable. SDKs for Node, Python, Rust and Go embed it in-process.

- **+** Per-workload VM with own kernel; network off by default, egress limited to named hosts
- **+** Live checkpoint and copy-on-write branching of running machines, including RAM and CPU state
- **+** SDKs for Node, Python, Rust and Go run in-process with no daemon
- **+** Runs on macOS Apple Silicon, Linux (KVM) and Windows; packs to one .smolmachine file
- **−** No published macOS Intel build; that platform is untested
- **−** GPU acceleration is unavailable on Windows
- **−** Linux hosts need KVM (/dev/kvm); Windows needs Windows Hypervisor Platform enabled
- **−** SDK source and user docs live in separate repositories

<sub>GPU optional · Needs KVM (Linux), Hypervisor.framework (macOS), Windows Hypervisor Platform (Windows), libkrun · [Repo](https://github.com/smol-machines/smolvm) · [📖 Docs ↗](https://smolmachines.com/docs/) · [🌐 Site ↗](https://smolmachines.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/smolvm/)</sub>

<a name="substrate"></a>
### #&#8288;10 [substrate](https://github.com/agent-substrate/substrate) <sub>score [79](../README.md#-how-we-rank "Score 79/100. Adoption: popular (69) · Freshness: active (100) · Maintenance: healthy (83) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 9.3k · Apache-2.0 · Dec 2026</sub>

**Kubernetes runtime that sandboxes agents and suspends idle ones to snapshots.**

Agent Substrate maps a large set of stateful actors, such as agents, onto a smaller pool of warm worker pods on Kubernetes. Idle actors are snapshotted out of memory and restored on request, with a stated resume time under 500ms. Each actor runs in a gVisor or Cloud Hypervisor sandbox with a SPIFFE identity, default-deny networking and an egress gateway that injects credentials outside the sandbox.

- **+** Snapshots RAM and filesystem state, so actors resume intact on any worker in the pool
- **+** Egress gateway injects credentials, so sandboxed code never holds them
- **+** Per-actor SPIFFE certificates and default-deny networking; plain containers are not allowed
- **+** Runs standard OCI images; demos cover Claude Code and MCP servers
- **−** Requires a Kubernetes cluster; no standalone or single-host mode
- **−** Several components to operate: API server, atelet, controller, networking and router
- **−** README says the project is very young and may not merge off-roadmap contributions
- **−** Only gVisor and Cloud Hypervisor sandboxes are supported

<sub>Needs Kubernetes, gVisor (runsc), Cloud Hypervisor, Envoy, Go, kubectl, docker · [Repo](https://github.com/agent-substrate/substrate) · [📖 Docs ↗](https://github.com/agent-substrate/substrate/blob/main/docs/concepts/architecture.md) · [🌐 Site ↗](https://ate.dev) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/substrate/)</sub>

<a name="agent-sandbox"></a>
### #&#8288;11 [agent-sandbox](https://github.com/kubernetes-sigs/agent-sandbox) <sub>score [78](../README.md#-how-we-rank "Score 78/100. Adoption: known (50) · Freshness: active (100) · Maintenance: healthy (86) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 5.0k · Apache-2.0 · Dec 2026</sub>

**Kubernetes CRD and controller for stateful, singleton sandbox pods for agents.**

Defines a Sandbox custom resource that manages a single pod with stable hostname, persistent storage and a lifecycle (create, scheduled delete, pause, resume). Extensions add SandboxTemplate, SandboxClaim and SandboxWarmPool for pre-warmed sandboxes. It orchestrates only: isolation comes from runtimes such as gVisor or Kata Containers selected through RuntimeClass.

- **+** Warm pools of pre-created sandboxes cut startup time for claims
- **+** Delegates isolation to gVisor or Kata via RuntimeClass, vendor-neutral
- **+** Go and Python SDKs plus an optional HTTP sandbox router
- **+** Part of Kubernetes SIG Apps; release manifests and Helm chart provided
- **−** Requires an existing Kubernetes cluster, 1.25+ with CEL validation; 1.29+ recommended
- **−** Does not provide isolation itself; you must set up a sandbox runtime
- **−** Gateway-based client access needs Gateway API CRDs, which need Kubernetes 1.31+
- **−** Deep hibernation and memory sharing are listed as goals, not confirmed features

<sub>no GPU · Docker · Needs Kubernetes 1.25+, gVisor or Kata Containers (optional runtime), Gateway API CRDs (optional) · [Repo](https://github.com/kubernetes-sigs/agent-sandbox) · [📖 Docs ↗](https://agent-sandbox.sigs.k8s.io/docs/) · [🌐 Site ↗](https://agent-sandbox.sigs.k8s.io) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/agent-sandbox/)</sub>

<a name="nono"></a>
### #&#8288;12 [nono](https://github.com/nolabs-ai/nono) <sub>score [77](../README.md#-how-we-rank "Score 77/100. Adoption: popular (55) · Freshness: active (100) · Maintenance: fair (79) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 5.6k · Apache-2.0 · Dec 2026</sub>

**Kernel-enforced sandbox and policy layer for running AI coding agents.**

nono is a single unprivileged Rust binary that runs agents such as Claude Code, Codex, Goose or custom ones inside a kernel-enforced sandbox. Composable JSON profiles set filesystem, network, tool and credential rules, with proxy-based credential injection, Sigstore verification of skills and instruction files, tamper-evident audit logs and snapshot rollback. It runs on macOS, Linux and Windows via WSL2.

- **+** Single binary, no root needed; runs on laptops, CI, Kubernetes pods and microVMs
- **+** Per-tool rules, e.g. aws may use a credential while curl cannot
- **+** Credentials stay outside the sandbox via proxy injection and phantom tokens
- **+** Registry of ready-made profiles for popular agents, extendable as composable JSON
- **−** README says APIs are still stabilizing ahead of a 1.0 release
- **−** Windows support only through WSL2
- **−** Policy model has a learning curve; detail lives in external docs
- **−** No Docker image or compose file detected

<sub>no GPU · Docker · [Repo](https://github.com/nolabs-ai/nono) · [📖 Docs ↗](https://docs.nono.sh) · [🌐 Site ↗](https://nono.sh) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/nono/)</sub>

<a name="openenv"></a>
### #&#8288;13 [openenv](https://github.com/openenv/openenv) <sub>score [75](../README.md#-how-we-rank "Score 75/100. Adoption: known (36) · Freshness: active (100) · Maintenance: healthy (87) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.0k · BSD-3-Clause · Dec 2026</sub>

**Gymnasium-style API for building and serving RL environments for agents.**

OpenEnv is a Python framework for defining isolated agent execution environments behind a reset(), step() and state() API, sync or async over a WebSocket. Environments ship as Docker images that run locally, on a cloud sandbox or as Hugging Face Spaces, with 40+ prebuilt ones (coding, BrowserGym, OpenSpiel, TextArena, Harbor). It integrates with RL trainers such as TRL, Unsloth, SkyRL, ART and torchforge.

- **+** One reset/step/state API across all environments, with sync and async clients
- **+** 40+ prebuilt environments including coding sandbox, BrowserGym, OpenSpiel and TextArena
- **+** Documented integrations with TRL, Unsloth, SkyRL, ART, Oumi, torchforge and Miles
- **+** CLI scaffolds, validates and pushes new environments to Hugging Face Spaces
- **−** README says early development; APIs may still change
- **−** Not a trainer: you still need a separate RL framework and GPUs
- **−** `openenv serve` runs on the host without isolation; isolation needs Docker or Spaces
- **−** Quick start leans on Hugging Face Spaces for hosted environments

<sub>GPU optional · Needs Docker, Hugging Face Spaces · [Repo](https://github.com/openenv/openenv) · [📖 Docs ↗](https://huggingface.co/docs/openenv) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/openenv/)</sub>

<a name="steel-browser"></a>
### #&#8288;14 [Steel Browser](https://github.com/steel-dev/steel-browser) <sub>score [74](../README.md#-how-we-rank "Score 74/100. Adoption: popular (64) · Freshness: active (100) · Maintenance: healthy (81) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 8.2k · Apache-2.0 · Dec 2026</sub>

**Self-hostable browser API that runs Chrome sessions for agents and scrapers.**

Steel runs managed Chrome instances behind a REST API and exposes them over CDP, so Puppeteer, Playwright or Selenium can connect. It handles sessions with persistent cookies and local storage, proxy chains, Chrome extensions, stealth and fingerprint settings. It also has quick endpoints for scrape, screenshot and PDF, and an experimental Commands API for snapshot-and-click agent control.

- **+** Connects with Puppeteer, Playwright or Selenium, plus Node and Python SDKs
- **+** Session state, proxy chains, extensions and stealth plugins are built in
- **+** /scrape, /screenshot and /pdf endpoints return page content, images or PDFs
- **+** Same SDKs work against Steel Cloud and self-hosted instances
- **−** README labels it public beta, so APIs may change
- **−** Commands API for agents is experimental and off by default
- **−** Selenium sessions do not support all CDP session features
- **−** Node.js run needs a local Chrome install at a known path

<sub>no GPU · Docker + Compose · Needs Chrome, Docker · port 3000 · [Repo](https://github.com/steel-dev/steel-browser) · [📖 Docs ↗](https://docs.steel.dev/) · [🌐 Site ↗](https://steel.dev) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/steel-browser/)</sub>

<a name="mxc"></a>
### #&#8288;15 [mxc](https://github.com/microsoft/mxc) <sub>score [73](../README.md#-how-we-rank "Score 73/100. Adoption: known (39) · Freshness: active (100) · Maintenance: healthy (81) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.3k · MIT · Dec 2026</sub>

**Cross-platform sandbox SDK for running untrusted code from models and plugins.**

MXC is an embeddable SDK (Rust, .NET, Node) that launches untrusted workloads inside OS-level sandboxes or VMs, driven by JSON container requests with filesystem, network and UI policies. It picks a backend per platform: ProcessContainer on Windows, Bubblewrap on Linux, Seatbelt on macOS, with LXC, Hyperlight, WSLC and others as options. It also has an audit mode to help author policies.

- **+** Native backends on Windows, Linux and macOS behind one JSON request format
- **+** Separate filesystem, network and UI policies; Node sample sets egress default to deny
- **+** SDKs for Rust, .NET and Node, published on crates.io, NuGet and npm
- **+** Audit and debug modes help find access-denied failures when writing policy
- **−** Windows Sandbox, MicroVM, Hyperlight and IsolationSession backends are marked experimental
- **−** Official Microsoft builds send required telemetry on the 1.1.0-alpha contract
- **−** Network host filtering depends on the backend
- **−** macOS offers only the Seatbelt backend

<sub>no GPU · Needs Rust 1.93 (build from source), Node.js 24+ (build from source), Backend-specific tooling (Bubblewrap, LXC, WSLC) · [Repo](https://github.com/microsoft/mxc) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/mxc/)</sub>

<a name="boxlite"></a>
### #&#8288;16 [boxlite](https://github.com/boxlite-ai/boxlite) <sub>score [73](../README.md#-how-we-rank "Score 73/100. Adoption: known (32) · Freshness: active (100) · Maintenance: healthy (87) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.8k · Apache-2.0 · Dec 2026</sub>

**Embeddable micro-VM sandboxes that run OCI images for AI agents.**

BoxLite runs each sandbox ("Box") as a hardware-isolated micro-VM with its own kernel, booting any OCI image such as python:slim. It embeds as a library with no daemon or root, with SDKs for Python, Node.js, Go, Rust and C, plus a CLI and an optional REST server (`boxlite serve`). Boxes persist across stop/restart, and egress can be restricted with an allow-list.

- **+** Own kernel per box via KVM or Hypervisor.framework, plus seccomp/sandbox-exec layer
- **+** Daemonless library embed; also CLI, REST server and cloud deployment guides for AWS and GCP
- **+** Runs unmodified OCI images; boxes persist, can be cloned or exported as .boxlite archives
- **+** Egress allow-list and secret injection at host proxy keep real secrets out of the VM
- **−** Needs KVM on Linux; macOS limited to Apple Silicon, macOS 12+
- **−** Windows support only through WSL2 with KVM access
- **−** Go SDK requires CGO and Go 1.24+
- **−** Self-hosted cloud setup needs your own AWS account or GCP project

<sub>no GPU · Needs KVM (Linux), Hypervisor.framework (macOS), WSL2 (Windows) · port 8100 · [Repo](https://github.com/boxlite-ai/boxlite) · [🌐 Site ↗](https://boxlite.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/boxlite/)</sub>

<a name="sandbox-runtime"></a>
### #&#8288;17 [sandbox-runtime](https://github.com/anthropics/sandbox-runtime) <sub>score [71](../README.md#-how-we-rank "Score 71/100. Adoption: popular (66) · Freshness: active (100) · Maintenance: fair (69) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 8.5k · Apache-2.0 · Dec 2026</sub>

**OS-level filesystem and network sandbox for agents and arbitrary processes, no container.**

srt wraps any command in filesystem and network restrictions using sandbox-exec on macOS, bubblewrap on Linux, and a dedicated local user account with Windows Filtering Platform rules on Windows. Network traffic goes through host-side HTTP and SOCKS5 proxies that enforce domain allow and deny lists. It works as a CLI or a TypeScript library, and is aimed at sandboxing agents, local MCP servers and bash commands. It is labelled a beta research preview from Claude Code.

- **+** No container needed; uses native OS primitives on macOS, Linux and Windows
- **+** Deny-by-default network and write access, configured in ~/.srt-settings.json
- **+** Usable as CLI or library, with per-command allow lists and an ask callback
- **+** Config can be updated at runtime for network rules via --control-fd
- **−** Beta research preview; APIs and config formats may change
- **−** Reads are allowed everywhere by default unless denyRead is configured
- **−** Windows filters miss threads with swapped tokens and traffic carried by system services
- **−** Filesystem rules cannot change after the command starts

<sub>no GPU · Needs bubblewrap (Linux), sandbox-exec (macOS), Node.js/npm · [Repo](https://github.com/anthropics/sandbox-runtime) · [📖 Docs ↗](https://docs.claude.com/en/docs/claude-code/sandboxing) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/sandbox-runtime/)</sub>

<a name="notte"></a>
### #&#8288;18 [notte](https://github.com/nottelabs/notte) <sub>score [69](../README.md#-how-we-rank "Score 69/100. Adoption: niche (22) · Freshness: active (100) · Maintenance: healthy (83) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.1k · custom license · Dec 2026</sub>

**Python SDK for local and stealth cloud browser sessions used by agents.**

Notte provides a Playwright-based browser session API (observe, execute, scrape) that runs locally via patchright or on hosted cloud browsers with CAPTCHA solving and proxies. The hosted service adds Functions, credential vaults and email/phone personas. The agent loop was removed in 1.10, so it is browser infrastructure that agents, the CLI or an MCP server call into.

- **+** Local sessions need no API key and use the same observe/execute/scrape API as cloud
- **+** Cloud sessions expose a CDP endpoint usable from Playwright, Puppeteer or Selenium
- **+** Vault placeholders and act() variables keep credentials away from the LLM
- **+** Structured scraping accepts Pydantic models; LLM can be OpenRouter or any OpenAI-compatible endpoint
- **−** SSPL-1.0 license is not OSI-approved open source
- **−** Stealth, CAPTCHA solving, Functions, vaults and personas need the hosted Notte API
- **−** Built-in agent loop and workflows were removed in 1.10
- **−** Ollama support is stated as not live-tested

<sub>no GPU · Needs Chromium via patchright, Notte API key (cloud features), OpenRouter or OpenAI-compatible LLM (act, structured scraping) · Models: OpenRouter, OpenAI, Gemini, Ollama (untested) · [Repo](https://github.com/nottelabs/notte) · [📖 Docs ↗](https://docs.notte.cc) · [🌐 Site ↗](https://notte.cc) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/notte/)</sub>

<a name="open-terminal"></a>
### #&#8288;19 [Open Terminal](https://github.com/open-webui/open-terminal) <sub>score [67](../README.md#-how-we-rank "Score 67/100. Adoption: known (44) · Freshness: active (100) · Maintenance: fair (79) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.8k · MIT · Dec 2026</sub>

**REST API shell and file server for AI agents to run commands and code.**

Open Terminal is a Python server that exposes a shell, file management, search and code execution over a REST API, with interactive docs at /docs. It runs either in a Docker container (latest, slim, alpine and openshift images) or on bare metal via pip or uvx. It integrates with Open WebUI as a direct or admin-level connection, with a file sidebar.

- **+** Runs via Docker or bare metal with `pip install open-terminal` or `uvx`
- **+** Four image variants, from ~230 MB alpine to ~4 GB full toolkit image
- **+** Configurable by CLI flags, environment variables or TOML config files
- **+** Built-in OpenAPI docs at /docs and file browser endpoints
- **−** Bare metal mode runs commands with your user's permissions, with no sandbox
- **−** Multi-user mode shares one container and is not a security boundary
- **−** Per-user container isolation needs Terminals, which requires an Open WebUI Enterprise License
- **−** Mounting the Docker socket gives effective root on the host

<sub>no GPU · Docker · Needs Docker (optional), Python (bare metal) · port 8000 · [Repo](https://github.com/open-webui/open-terminal) · [📖 Docs ↗](https://docs.openwebui.com/features/open-terminal/terminals/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/open-terminal/)</sub>

<a name="sandstorm"></a>
### #&#8288;20 [sandstorm](https://github.com/deeplethe/sandstorm) <sub>score [65](../README.md#-how-we-rank "Score 65/100. Adoption: popular (53) · Freshness: active (100) · Maintenance: fair (65) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 5.5k · Apache-2.0 · Dec 2026</sub>

**Sandbox host that pauses and snapshots idle gVisor or Firecracker sandboxes.**

Sandstorm is a Rust sandbox manager that runs gVisor containers or Firecracker microVMs, each with its own network namespace. Idle sandboxes move through frozen, snapshot and detached tiers and are woken by a gateway when a request arrives, so one machine can hold more sandboxes than it can run at once. A single binary, sandstormd, acts as master, node and web console, with desired state in SQLite.

- **+** Four-tier lifecycle: frozen wake about 0.1 s, snapshot restore about 0.2 s
- **+** Two backends in one fleet; gVisor needs no KVM
- **+** Single binary serves master, node and web console
- **+** Published benchmark methodology and raw results against CubeSandbox, Kata, Docker
- **−** Wakes that cannot start within 2 s are refused with a 503
- **−** Must be built from source with Rust and Node 22.12+
- **−** Linux with cgroup v2 only; Firecracker needs KVM or PVM
- **−** Master capacity reservation on placement is still unchecked on the roadmap

<sub>no GPU · Docker · Needs runsc (gVisor), Firecracker (optional backend), Linux cgroup v2, Rust, Node 22.12+, SQLite · port 8080 · [Repo](https://github.com/deeplethe/sandstorm) · [📖 Docs ↗](https://github.com/deeplethe/sandstorm/blob/main/docs/API.md) · [🌐 Site ↗](https://deeplethe.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/sandstorm/)</sub>

<a name="celesto"></a>
### #&#8288;21 [celesto](https://github.com/celestoai/celesto) <sub>score [65](../README.md#-how-we-rank "Score 65/100. Adoption: niche (20) · Freshness: active (100) · Maintenance: fair (74) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.1k · Apache-2.0 · Dec 2026</sub>

**Virtual machine sandboxes for coding agents, CI, and reinforcement learning.**

Celesto runs code, Chromium sessions, and desktop apps in isolated virtual machines. Its Python 3.11+ SDK uses the same Computer API for local and Celesto Cloud instances. The README reports startup in about 500 ms and describes how files and state can persist across sessions.

- **+** Chromium sessions expose a CDP endpoint for Playwright and a live viewer in visible mode.
- **+** Linux snapshots preserve memory, disk, and running processes.
- **+** The CLI offers structured JSON output and nonzero exit codes for automation.
- **−** Windows 11 guests need a Linux host with KVM and a baseline image.
- **−** macOS preview needs Apple Silicon, about 50 GB, and 20–40 minutes for initial setup.
- **−** Outbound network restrictions require Firecracker on Linux and preclude shared folders and exposed ports.

<sub>Needs Python 3.11+, Firecracker (Linux benchmark backend), QEMU (local macOS setup), KVM (Windows guests), Celesto Cloud API key (cloud provider) · [Repo](https://github.com/celestoai/celesto) · [📖 Docs ↗](https://docs.celesto.ai) · [🌐 Site ↗](https://celesto.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/celesto/)</sub>

<a name="sandbox-sdk"></a>
### #&#8288;22 [sandbox-sdk](https://github.com/cloudflare/sandbox-sdk) <sub>score [61](../README.md#-how-we-rank "Score 61/100. Adoption: niche (6) · Freshness: active (100) · Maintenance: healthy (96) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.2k · custom license · Nov 2026</sub>

**TypeScript SDK for running untrusted code in per-user Cloudflare Container sandboxes.**

Provides file streaming, S3-compatible bucket mounts and R2 directory backups for sandboxes built as Cloudflare Durable Objects that start a Container. Your Worker decides which user gets which sandbox, which hosts it can reach, and keeps storage credentials outside it by signing requests itself. Version 1.0 dropped the 0.x Sandbox class, so commands now run through the Container API directly.

- **+** S3Mount signs requests in the Worker, so storage credentials never enter the sandbox
- **+** DirectoryBackup saves to R2 and restores into any Container, including newer images
- **+** Per-sandbox control of outbound network access (enableInternet: false in the example)
- **+** Many deployable examples: terminals, previews, coding agents, checkpoints
- **−** Runs only on Cloudflare Workers, Durable Objects and Containers; no self-hosted runtime
- **−** 1.0 is a breaking change from 0.x; the Sandbox class and its command API were removed
- **−** Image must include the sandbox-shim helper, and the Worker needs nodejs_compat
- **−** GitHub reports the license as NOASSERTION although the README states Apache 2.0

<sub>Needs Cloudflare Workers, Cloudflare Durable Objects, Cloudflare Containers, R2 or S3-compatible storage (optional) · [Repo](https://github.com/cloudflare/sandbox-sdk) · [📖 Docs ↗](https://developers.cloudflare.com/sandbox/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/sandbox-sdk/)</sub>

<a name="space"></a>
### #&#8288;23 [space](https://github.com/perplexityai/space) <sub>score [60](../README.md#-how-we-rank "Score 60/100. Adoption: niche (24) · Freshness: active (100) · Maintenance: patchy (48) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.2k · Apache-2.0 · Dec 2026</sub>

**Firecracker microVM sandboxes for agent code, managed over an HTTP API.**

SPACE (Sandboxed Platform for Agentic Code Execution) creates Linux sandboxes in Firecracker microVMs from templates, runs commands in them, and streams output back over server-sent events. Lifecycle changes such as create, pause, suspend and delete are asynchronous operations polled by ID. It is written in Rust, deploys on Kubernetes (local Kind setup documented), and includes an E2B compatibility wrapper.

- **+** Each sandbox gets its own Firecracker microVM and writable filesystem
- **+** Plain HTTP and SSE API; no SDK or Rust embedding required
- **+** Pause and suspend lifecycle, plus warm pools to skip cold boots on Kubernetes
- **+** E2B compatibility wrapper tested with the E2B Python SDK
- **−** Self-hosting needs a Kubernetes cluster; local setup uses Kind and Tilt
- **−** Snapshots, checkpoint and rollback are incubating and hidden unless enabled per organization
- **−** No published release; versioning and upgrade rules live in separate docs
- **−** No Docker or Compose quick start; setup is multi-step

<sub>no GPU · Docker · Needs Kubernetes, Kind, Firecracker, Tilt · [Repo](https://github.com/perplexityai/space) · [📖 Docs ↗](https://space.docs.perplexity.ai/guide/index.html) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/space/)</sub>

<a name="browser-use-web-ui"></a>
### #&#8288;24 [Browser Use Web UI](https://github.com/browser-use/web-ui) <sub>score [54](../README.md#-how-we-rank "Score 54/100. Adoption: widely used (82) · Freshness: recent (75) · Maintenance: weak (23) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 17k · MIT · Nov 2026</sub>

**Gradio UI for running browser-use agents with your own Chrome.**

Gradio front end over the browser-use library that takes a task, drives a Playwright browser with an LLM (Google, OpenAI, Azure OpenAI, Anthropic, DeepSeek or Ollama) and shows the run. Can attach to your own Chrome profile to reuse logins, keep the browser open between tasks and record video. Runs with uv and Python 3.11 on port 7788, or via docker compose with a noVNC viewer on port 6080.

- **+** Own-browser mode reuses existing Chrome logins and cookies
- **+** Docker compose includes noVNC so you can watch the agent at localhost:6080
- **+** Persistent browser sessions keep history visible between tasks
- **+** Supports Ollama and DeepSeek-R1 alongside cloud providers
- **−** Changelog stops in January 2025; last commit May 2026
- **−** Default VNC password is published in the README; change VNC_PASSWORD
- **−** Own-browser mode requires closing all Chrome windows and using another browser for the UI
- **−** Gradio single-user UI; no auth or multi-user features described

<sub>no GPU · Docker + Compose · Needs Playwright browsers, LLM API key or Ollama, Chrome (optional, own-browser mode) · Models: Google, OpenAI, Azure OpenAI, Anthropic, DeepSeek · port 7788 · [Repo](https://github.com/browser-use/web-ui) · [📖 Docs ↗](https://docs.browser-use.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/browser-use-web-ui/)</sub>

<a name="code-interpreter"></a>
### #&#8288;25 [code-interpreter](https://github.com/e2b-dev/code-interpreter) <sub>score [48](../README.md#-how-we-rank "Score 48/100. Adoption: niche (28) · Freshness: active (100) · Maintenance: patchy (30) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.4k · Apache-2.0 · Dec 2026</sub>

**Runs AI-generated code in isolated cloud sandboxes via JS and Python SDKs.**

E2B Code Interpreter lets an app start isolated cloud sandboxes and run AI-generated code in them through JavaScript/TypeScript and Python SDKs. Variables persist across runCode calls within a sandbox. This repository now holds only the sandbox template, including a chart data extractor; the SDK sources moved to the E2B monorepo.

- **+** Variables persist between run_code calls in the same sandbox
- **+** Official SDKs for both JavaScript/TypeScript and Python
- **+** Custom sandbox templates can add packages or a different runtime
- **+** Cookbook with examples for several LLMs and agent frameworks
- **−** Quickstart needs an E2B account and API key; sandboxes run in E2B's cloud
- **−** SDK source and issues live in the E2B monorepo, not this repo
- **−** No Docker or compose setup for self-hosting in this repo
- **−** Sandbox resource limits and pricing are not in the README

<sub>no GPU · Needs E2B account and API key (E2B_API_KEY) · [Repo](https://github.com/e2b-dev/code-interpreter) · [📖 Docs ↗](https://docs.e2b.dev/) · [🌐 Site ↗](https://e2b.dev/) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/code-interpreter/)</sub>

<a name="runtime"></a>
### #&#8288;26 [capsulerun/runtime](https://github.com/capsulerun/runtime) <sub>score [32](../README.md#-how-we-rank "Score 32/100. Adoption: niche (0) · Freshness: active (95) · Maintenance: weak (10) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 306 · Apache-2.0 · Oct 2026</sub>

**WebAssembly sandbox runtime for running untrusted Python and TypeScript tasks.**

Capsule compiles Python or TypeScript/JavaScript functions into WebAssembly modules and runs each decorated task in its own wasmtime sandbox. Per-task limits cover CPU (via Wasm fuel metering), RAM, timeout and retries, plus allowlists for files, hosts and environment variables. It can be driven from the CLI (`capsule run`) or embedded through a `run()` function in the Python and TypeScript SDKs.

- **+** Per-task limits on fuel-metered CPU, RAM, timeout and retries, set in a decorator
- **+** Deny-by-default network, with per-task host allowlist and read-only or read-write folder mounts
- **+** Precompiled .wasm artifacts via `capsule build --export` cut startup to milliseconds
- **+** Each result returns a JSON envelope with duration, fuel used, peak RAM and host requests
- **−** Python C-extension packages such as numpy and pandas fail without a wasm32-wasi wheel
- **−** First run of .py or .ts source takes a few seconds to compile
- **−** Runner functions in TypeScript require the separate @capsule-run/cli package
- **−** Entry point must be a task named "main"; Python only auto-creates one

<sub>no GPU · Needs wasmtime, componentize-py, jco · [Repo](https://github.com/capsulerun/runtime) · [📊 Score breakdown ↗](https://archestack.com/best-of-ai/projects/runtime/)</sub>

<sub>Written from each project README and checked facts; see [how this works](../README.md#-how-this-works). Wrong? [Tell us](https://github.com/archestack/best-of-ai/issues/new/choose).</sub>
