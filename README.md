<div align="center">

<a href="https://bosagent.ai/">
  <img src="docs/assets/logo.png" alt="BosAgent Logo" width="84" height="84" />
</a>

# BosAgent

**Open-source local AI agent & desktop workspace for coding and everyday workflows.**

*Run autonomous agents directly in your local project folders with your own models (Claude, GPT, Gemini, DeepSeek, Qwen, or Ollama) — with explicit approvals, inline diffs, MCP, Skills, and browser/desktop control.*

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![GitHub Stars](https://img.shields.io/github/stars/varium-ai/bos-agent-ai?style=flat&color=fe5e00)](https://github.com/varium-ai/bos-agent-ai)
[![Platforms](https://img.shields.io/badge/Platforms-macOS%20%7C%20Windows%20%7C%20Linux-222222.svg)](#quick-start)
[![LINUX DO](https://img.shields.io/badge/Community-LINUX%20DO-1a1a1a.svg)](https://linux.do/)

**English** · [简体中文](README.zh-CN.md) · [Website](https://bosagent.ai/) · [Download](https://bosagent.ai/download) · [Docs](https://bosagent.ai/docs) · [Security](https://bosagent.ai/security) · [Open Source vs. Full](https://bosagent.ai/open-source)

<br />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/workspace-dark.webp" />
  <source media="(prefers-color-scheme: light)" srcset="docs/assets/workspace-light.webp" />
  <img src="docs/assets/workspace-dark.webp" alt="BosAgent desktop workspace in dark and light mode" width="100%" />
</picture>

<sub><em>BosAgent desktop workspace UI (automatically adapts to your GitHub light/dark theme). Signed installers and E2EE mobile pairing are available in the <a href="https://bosagent.ai/download">official BosAgent release</a>.</em></sub>

</div>

---

> [!TIP]
> **Looking for pre-built signed installers or E2EE mobile remote control?**
> **BosAgent Local** is the MIT-licensed local desktop core you can audit and build from source. If you want notarized macOS & Windows installers, end-to-end encrypted (E2EE) iOS & Android remote approvals, and automatic updates, get the free official release at **[bosagent.ai/download](https://bosagent.ai/download)** ([中文官网](https://bosagent.cn/download)).

## Why BosAgent Local?

Most AI coding tools force an awkward trade-off: terminal agents leave you blind to diffs and documents, IDE extensions lock you into a single editor, and hosted cloud agents push your source code and secrets off your machine. **BosAgent Local** is built as a standalone, auditable desktop workspace that keeps execution strictly local:

- **Local-First & Credential-Safe**: Code, sessions, scoped memories, and API keys stay in the app's local data directory. Upstream implicit `.env` auto-discovery is intentionally disabled so credentials and runtime paths flow only through explicit Electron Main process boundaries.
- **Approval-First Execution (Including Subagents)**: Dangerous tool invocations require explicit confirmation (`always-ask`) rather than silent auto-approval — and delegated subagents inherit the same approval gate.
- **Beyond Chat & CLI**: Switch between **Work** (repo-aware execution) and **Chat** modes while reviewing code diffs, Markdown, PDFs, Office files (Word, Excel, PowerPoint), HTML, and live managed browser views side by side.
- **Zero-Markup BYOK & Offline Ollama**: Built-in presets for 17+ official providers, aggregators (OpenRouter, SiliconFlow), local Ollama, and any custom OpenAI-compatible endpoint — no platform token markup.
- **Reproducible Pinned Runtime**: Bundles SHA-256 verified adaptations over pinned **Bun `1.4.4`** and **Oh My Pi `19.3.0`** ([`runtime/omp/manifest.json`](runtime/omp/manifest.json)) with offline diagnostics via Doctor.

## Core Capabilities

<div align="center">
  <img src="docs/assets/review-en.webp" alt="BosAgent inline diff review and approval workflow" width="100%" />
  <sub><em>Work mode with structured file-change summaries, inline diff inspection, and explicit approval controls.</em></sub>
</div>

<br />

| Area | What's Built In |
| --- | --- |
| **Dual-Mode Local Workspace** | Run **Work** sessions against local project directories and **Chat** sessions for quick Q&A; navigate conversation trees, fork from any message, or relocate a session's working folder. |
| **Inline Code & Office Review** | Inspect side-by-side file changes and workspace files with CodeMirror 6, Tiptap 3, PDF.js, and native Word (`.docx`), Excel (`.xlsx`), and PowerPoint (`.pptx`) previews. |
| **Multi-Role Subagents** | Structured worker roles (`explorer`, `reviewer`, `tester`, `fixer`) with bounded concurrency and a file mutation lock to prevent conflicting writes. |
| **Extensible Toolkit** | Native support for **MCP servers** (with literal header/env protection), **Skills** (import/manage/bridge), **Experts**, **Figma integration**, and **Scheduled Tasks** (with keep-awake support). |
| **Managed Browser & Computer Use** | Authenticated local browser relay with live tab previews, screenshot capture, and guarded desktop automation with explicit OS permission prompts. |
| **Local Scoped Memory** | Separate **project** and **global** memories backed by local on-device embeddings (`fastembed` + `onnxruntime-node`) — no external vector DB required. |
| **Diagnostics & Transparency** | Built-in **Doctor** exports local diagnostic archives (ZIP) for troubleshooting without uploading private logs automatically. |

## BosAgent Local (MIT) vs. Official BosAgent

Both editions run your code and store your API keys **strictly on your local computer**. See the full breakdown at [bosagent.ai/open-source](https://bosagent.ai/open-source).

| Capability | BosAgent Local (This Repo) | Official BosAgent ([Download](https://bosagent.ai/download)) |
| --- | --- | --- |
| **License & Source** | **MIT open source** on GitHub | Official full-stack distribution built on the same local core |
| **Local Workspace, Diffs, MCP, Skills & Ollama** | Included | Included |
| **Explicit Approval Gate** | Local desktop confirmation | Desktop + synced cross-device verbatim approval cards |
| **E2EE Mobile Remote Control (iOS / Android)** | Not included (desktop only) | Included (QR pairing, voice/text prompts, ciphertext-only relay) |
| **Distribution & Updates** | Build from source (`yarn pack:local`) | Signed macOS, Windows, iOS & Android installers with auto-updates |

## Supported Models & Providers

BosAgent Local supports **4 native wire protocols** (`anthropic-messages`, `openai-responses`, `openai-completions`, and `google-generative-ai`) with one-click presets configured in [`src/shared/provider-presets.ts`](src/shared/provider-presets.ts):

| Category | Built-In Presets | Default Endpoint / Notes |
| --- | --- | --- |
| **Global Official APIs** | Anthropic (Claude), OpenAI (GPT), Google (Gemini), xAI (Grok), Mistral AI, Perplexity, Together AI | Direct official endpoints — your API key goes straight to the provider |
| **China & Open-Weight APIs** | DeepSeek, Zhipu AI (GLM), Moonshot AI (Kimi), Alibaba Cloud (Qwen), MiniMax, Xiaomi (MiMo), StepFun, Baidu Qianfan, ByteDance Doubao | Official OpenAI-compatible endpoints pre-filled |
| **Local / LAN Models** | **Ollama** | `http://127.0.0.1:11434/v1` — zero-cost offline execution |
| **Routers & Custom Endpoints** | **OpenRouter**, **SiliconFlow**, **Custom Relay** | Route any OpenAI-compatible, Responses API, or Anthropic-compatible gateway |

<details>
<summary><strong>First-time model setup (30 seconds)</strong></summary>

1. Launch **BosAgent Local** and choose a provider during onboarding — or skip onboarding and open **Settings → Models** later.
2. Select a preset (e.g., Anthropic, OpenAI, DeepSeek, OpenRouter, or **Ollama**) and enter your API key (optional for local Ollama) and model ID.
3. Sessions and connection settings are persisted locally in the application's data directory. Only the model provider you select receives your request payloads.

</details>

## Architecture

BosAgent Local isolates UI rendering, host-level security controls, and the agent execution runtime across three explicit layers:

```mermaid
flowchart LR
  UI["Renderer (React 19 · CodeMirror 6 · Tiptap · PDF/Office Viewers)"]
  Bridge["Preload IPC Bridge"]
  Main["Electron Main Process (Approvals · Credentials · MCP/Skills · Scheduler · Browser/CUA · ONNX Memory)"]
  Runtime["Pinned Runtime (Bun 1.4.4 + Oh My Pi 19.3.0 · SHA-256 Verified)"]
  Workspace["Local Project Folders & Toolchains"]
  Models["BYO Model Providers (Cloud APIs / OpenRouter / Local Ollama)"]

  UI <--> Bridge
  Bridge <--> Main
  Main <--> Runtime
  Runtime <--> Workspace
  Runtime <--> Models
```

<details>
<summary><strong>Repository layout</strong></summary>

| Path | Description |
| --- | --- |
| `src/main/` | Electron main process: agent orchestration (`bos-sdk`, `omp`), MCP/Skills/Experts, `computer-use`, `scheduled-task-service`, `doctor`, `desktop-evidence`, local secret store |
| `src/preload/` | Hardened contextBridge preload entry points (`index.ts`, `agent-command.ts`, `html-preview.ts`, `application-diagnostics.ts`) |
| `src/renderer/` | React 19 + Tailwind CSS 4 desktop workspace UI: `chat`, `review`, `tree`, `files`, `settings`, `onboarding`, `scheduled`, `computer-use`, `doctor` |
| `src/shared/` | Shared schemas, provider presets (`provider-presets.ts`), protocol definitions, and `en-US` / `zh-CN` i18n catalogs |
| `runtime/omp/` | Pinned runtime manifest (`manifest.json`) declaring Bun/OMP versions, platform checksums, and verified runtime adaptations |
| `scripts/` | Runtime bootstrap (`ensure-omp-runtime.mjs`), worker & browser transport policies, and offline diagnostics CLI |
| `tests/` | Unit & regression tests for session indexing, model config sync, credential store, and work reply handoff |
| `docs/specs/` | Engineering specs such as the [Diagnostics SOP](docs/specs/diagnostics-sop.md) |

</details>

## Quick Start

### Prerequisites

- **Node.js**: `22.x` (`22.19.0` or newer)
- **Yarn Classic**: `1.22.22` (`corepack enable` supported)
- **Supported targets**: macOS (`arm64` / `x64`), Windows (`x64`), Linux (`x64`, glibc)

> [!NOTE]
> The runtime manifest defines pinned targets for macOS arm64/x64, Windows x64, and Linux x64 (glibc). Full local packaging, launch, and end-to-end conversation against a local test model endpoint have been verified on **macOS arm64**.

### Build & Run Locally

Run the following commands from the repository root on the target machine. The first build downloads npm packages, Electron, the pinned Bun binary, and packaging dependencies:

```sh
git clone https://github.com/varium-ai/bos-agent-ai.git
cd bos-agent-ai
yarn install --frozen-lockfile
yarn pack:local
```

Open the generated bundle under `release/`:

- **macOS**: Launch `release/mac-arm64/BosAgent Local.app` (or `release/mac/BosAgent Local.app` on Intel). Builds use an ad-hoc signature (`identity: "-"`) and require no Apple Developer account.
- **Windows / Linux**: Launch the unpacked executable inside `release/`. Keep the entire unpacked application folder intact when moving it.

To upgrade later, pull the latest commits and re-run `yarn install --frozen-lockfile && yarn pack:local`.

## Development & Scripts

| Command | Purpose |
| --- | --- |
| `yarn dev` | Prepare the pinned OMP runtime and launch Electron + Vite in hot-reload dev mode |
| `yarn test` | Run local session index, model config sync, credential store, and handoff tests |
| `yarn typecheck` | Run strict TypeScript type-checking (`tsc --noEmit`) |
| `yarn build` | Type-check and compile `main`, `preload`, and `renderer` bundles |
| `yarn pack:local` | Prepare runtime, build, and package an unpacked desktop app into `release/` |
| `yarn diagnostics` | Run offline diagnostics against a local evidence/Doctor bundle ([SOP](docs/specs/diagnostics-sop.md)) |

## Architecture & Setup Guides

- **[Open-Source Core vs. Full Workspace](https://bosagent.ai/open-source)** — Detailed comparison between MIT-licensed `BosAgent Local` and the signed desktop + E2EE mobile companion release.
- **[E2EE & Open-Source Local AI Agent Deep Dive](https://bosagent.ai/blog/e2ee-open-source-local-ai-agent)** — How the open-source local harness separates local execution from ciphertext-only mobile relay.
- **[Local Ollama Desktop Agent Guide](https://bosagent.ai/ollama)** — Hardware memory sizing (8 GB–64 GB+ unified memory / VRAM) and zero-cost offline coding setup against `127.0.0.1:11434`.
- **[E2EE Mobile Remote Control & Approval Cards](https://bosagent.ai/claude-code-remote)** — Replacing fragile `tmux` and SSH loops with encrypted QR pairing and verbatim one-time command approvals.
- **[Local AI Coding Agent Comparison](https://bosagent.ai/local-ai-coding-agent)** — Architectural trade-offs across BosAgent, Cline, OpenCode, Aider, and Goose ([detailed blog breakdown](https://bosagent.ai/blog/bosagent-vs-cline-aider-opencode)).

## Contributing, Security & License

- **Community**: Supported and discussed on [LINUX DO](https://linux.do/) — we recognize and appreciate the LINUX DO community.
- **Contributing**: Pull requests and bug reports are welcome! Read [CONTRIBUTING.md](CONTRIBUTING.md) or open an issue on [GitHub Issues](https://github.com/varium-ai/bos-agent-ai/issues). If you modify `yarn.lock`, remember to update `omp.lockfileSha256` in [`runtime/omp/manifest.json`](runtime/omp/manifest.json).
- **Security**: Please report vulnerabilities privately rather than in public issues. See [SECURITY.md](SECURITY.md) or use [GitHub Security Advisories](https://github.com/varium-ai/bos-agent-ai/security/advisories/new).
- **License**: BosAgent Local's own code is licensed under the **[MIT License](LICENSE)**. Retain copyright and license notices when redistributing. Bundled and third-party components (including Oh My Pi, Bun, React Bits, GSAP, and fonts) remain under their respective licenses — see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

---

<div align="center">
  If <strong>BosAgent Local</strong> helps your local AI engineering workflow, consider giving this repository a ⭐!
</div>
