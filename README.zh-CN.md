<div align="center">

<a href="https://bosagent.cn/">
  <img src="docs/assets/logo.png" alt="BosAgent Logo" width="84" height="84" />
</a>

# BosAgent

**开源本地 AI 智能体桌面工作区 —— 面向编程与日常工作流的本机执行工作台。**

*直接在本机项目目录中运行 AI 智能体，自由接入自有模型与密钥（Claude、GPT、Gemini、DeepSeek、通义千问 Qwen、Kimi 或本地离线 Ollama）—— 内置显式工具审批、原地代码与文档审阅、MCP、Skills 及浏览器/桌面操控。*

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![GitHub Stars](https://img.shields.io/github/stars/varium-ai/bos-agent-ai?style=flat&color=fe5e00)](https://github.com/varium-ai/bos-agent-ai)
[![Platforms](https://img.shields.io/badge/Platforms-macOS%20%7C%20Windows%20%7C%20Linux-222222.svg)](#快速开始)
[![LINUX DO](https://img.shields.io/badge/社区认可-LINUX%20DO-1a1a1a.svg)](https://linux.do/)

[English](README.md) · **简体中文** · [中文官网](https://bosagent.cn/) · [Global](https://bosagent.ai/) · [下载正式版](https://bosagent.cn/download) · [使用文档](https://bosagent.cn/docs) · [安全机制](https://bosagent.cn/security) · [版本对比](https://bosagent.cn/open-source)

<br />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/workspace-dark.webp" />
  <source media="(prefers-color-scheme: light)" srcset="docs/assets/workspace-light.webp" />
  <img src="docs/assets/workspace-dark.webp" alt="BosAgent 桌面工作区深色与浅色模式界面" width="100%" />
</picture>

<sub><em>BosAgent 桌面工作台界面（自动跟随你的 GitHub 深/浅色主题切换）。官方签名安装包与 E2EE 手机远程配对见 <a href="https://bosagent.cn/download">BosAgent - AI 智能助手正式版</a>。</em></sub>

</div>

---

> [!TIP]
> **需要免编译官方安装包，或离开工位后用手机远程派活与安全审批？**
> **BosAgent Local** 是可自由审计源码、自行编译的 MIT 开源本地桌面核心。如果你希望直接安装经过苹果/微软签名的 macOS / Windows 客户端，体验端到端加密（E2EE）iOS / Android 手机远程审批与自动更新，请前往 **[bosagent.cn/download](https://bosagent.cn/download)** 免费下载官方版（[海外官网](https://bosagent.ai/download)）。

## 为什么选择 BosAgent Local？

现有的 AI 编程工具往往让你在体验与安全之间二选一：纯命令行智能体看不清文件改动和文档交付，IDE 插件把你锁在单一编辑器里，云端沙箱又需要把源码与密钥上传到远程服务器。**BosAgent Local** 定位为独立、透明、可审计的本机桌面工作区：

- **本地优先、凭据安全隔离**：代码、会话记录、分层记忆与 API 密钥全部留在本机应用数据目录；刻意禁用了上游运行时的隐式 `.env` 自动探测，确保敏感凭据与路径仅由 Electron 主进程显式管控。
- **高危动作先问再动（覆盖 Subagent）**：工具调用默认启用显式审批（`always-ask`），拒绝静默盲跑；即便是委派出去的子智能体（Subagents），也会穿透回传审批请求由你拍板。
- **超越纯聊天与终端的一体化工作台**：内置 **工作（Work）** 与 **聊天（Chat）** 双模式，左侧按项目管理任务，右侧原地审阅代码 Diff、Markdown、PDF、Word / Excel / PPT 以及受管浏览器实时页面。
- **零加价 BYOK + 本地 Ollama 离线跑**：开箱内置 17+ 国内外主流模型直连、聚合路由（OpenRouter / 硅基流动）、本地 Ollama 以及任意 OpenAI 兼容端点，无平台 Token 抽成。
- **版本锁定的可复现运行时**：通过 SHA-256 哈希严格锁定 **Bun `1.4.4`** 与 **Oh My Pi `19.3.0`** 及所有适配补丁（[`runtime/omp/manifest.json`](runtime/omp/manifest.json)），内置 Doctor 本地离线诊断包。

## 核心能力

<div align="center">
  <img src="docs/assets/review-zh.webp" alt="BosAgent 中文工作台原地代码差异审阅与确认界面" width="100%" />
  <sub><em>工作模式下的文件变更汇总、右侧原地 Diff 审阅面板与显式请求审批控制。</em></sub>
</div>

<br />

| 能力模块 | 内置特性 |
| --- | --- |
| **双模式本机工作区** | 在本地目录直接开展 **Work** 项目执行与 **Chat** 轻量对话；支持对话树历史跳转、从任意消息节点 Fork 分叉会话以及安全迁移会话工作目录。 |
| **原地代码与办公文档审阅** | 集成 CodeMirror 6、Tiptap 3、PDF.js 及原生 Word（`.docx`）、Excel（`.xlsx`）、PowerPoint（`.pptx`）渲染器，边跑任务边核验交付物。 |
| **多角色 Subagent 协作** | 内置 `explorer`、`reviewer`、`tester`、`fixer` 四类结构化工作角色，带并发上限控制与文件写锁（Mutation Lock），避免并发改写冲突。 |
| **可扩展智能体工具链** | 原生支持 **MCP 服务器**（带 Header/Env 字面量隔离保护）、**Skills** 技能管理与导入、**Experts**、**Figma 集成** 以及 **定时自动化任务**（含防休眠保活）。 |
| **受管浏览器与桌面操控** | 带独立 Token 鉴权与 Origin 校验的本机浏览器中继（支持实时页签预览与截图回传），以及带系统权限引导的 Computer Use 桌面操控。 |
| **本机语义记忆与作用域隔离** | **项目记忆**与**全局记忆**分层隔离，基于本机端侧向量模型（`fastembed` + `onnxruntime-node`）检索，无需外部向量数据库。 |
| **可审计本地诊断（Doctor）** | 一键导出本地离线诊断 ZIP 包用于排障，不自动上传私有日志与项目代码。 |

## 开源本地核心 vs. 官方完整版

无论使用开源核心还是官方完整版，**代码执行与 API 密钥均 100% 留在本机**。完整边界说明见 [bosagent.cn/open-source](https://bosagent.cn/open-source)。

| 能力项 | BosAgent Local（本仓库） | BosAgent - AI 智能助手（[官方下载](https://bosagent.cn/download)） |
| --- | --- | --- |
| **开源协议与源码** | GitHub **MIT 开源** | 基于同一套可审计本地核心构建的官方全端发行版 |
| **本机工作区、Diff 审阅、MCP、Skills 与 Ollama** | 包含 | 包含 |
| **显式审批安全门控** | 本机桌面端确认 | 桌面端 + 跨设备同步逐字单次安全授权卡 |
| **E2EE 手机远程控制（iOS / Android）** | 不包含（仅本机桌面端） | 完整支持（扫码加密配对、语音/文字派活、中继仅转密文） |
| **分发方式与升级** | 开发者从源码自行打包（`yarn pack:local`） | macOS / Windows / iOS / Android 官方签名安装包与自动更新 |

## 支持的模型与接入协议

BosAgent Local 原生支持 **4 种模型通信协议**（`anthropic-messages`、`openai-responses`、`openai-completions`、`google-generative-ai`），全部内置预设定义在 [`src/shared/provider-presets.ts`](src/shared/provider-presets.ts)：

| 分类 | 内置一键预设 | 默认端点与说明 |
| --- | --- | --- |
| **海外官方直连** | Anthropic (Claude)、OpenAI (GPT)、Google (Gemini)、xAI (Grok)、Mistral AI、Perplexity、Together AI | 直连各家官方接口，密钥不经过第三方中转 |
| **国内与开源权重直连** | DeepSeek、智谱 AI (GLM)、Moonshot (Kimi)、阿里云百炼 (通义千问 Qwen)、MiniMax、小米 (MiMo)、阶跃星辰 (StepFun)、百度千帆、字节豆包 (火山引擎) | 预置各厂商官方兼容 Base URL，填入 API Key 即可开跑 |
| **本地 / 局域网模型** | **Ollama** | `http://127.0.0.1:11434/v1` —— 零 API 费用离线运行 |
| **聚合路由与自定义端点** | **OpenRouter**、**硅基流动 (SiliconFlow)**、**自定义中转 (Custom Relay)** | 自由对接任意 OpenAI 兼容、Responses API 或 Anthropic 兼容网关 |

<details>
<summary><strong>首次模型配置步骤（30 秒上手）</strong></summary>

1. 启动 **BosAgent Local** 后，在欢迎引导页直接选择模型服务商；也可跳过引导，稍后在 **设置 → 模型** 中添加连接。
2. 选中对应预设（如 DeepSeek、Claude、硅基流动、OpenRouter 或 **Ollama**），填入 API Key（本地 Ollama 可选）与模型 ID。
3. 会话记录与模型配置均保存在应用专用的本地数据目录中；发送消息时，只有你选定的模型服务会收到请求内容。

</details>

## 架构概览

BosAgent Local 将界面渲染、宿主机安全边界与智能体执行运行时清晰隔离为三层：

```mermaid
flowchart LR
  UI["渲染层 (React 19 · CodeMirror 6 · Tiptap · PDF/Office 预览)"]
  Bridge["Preload IPC 隔离桥"]
  Main["Electron 主进程 (显式审批 · 凭据存储 · MCP/Skills · 定时任务 · 浏览器/CUA · 本地 ONNX 记忆)"]
  Runtime["锁定运行时 (Bun 1.4.4 + Oh My Pi 19.3.0 · SHA-256 校验)"]
  Workspace["本机项目目录与工具链"]
  Models["自有模型服务 (云端 API / 聚合中转 / 本地 Ollama)"]

  UI <--> Bridge
  Bridge <--> Main
  Main <--> Runtime
  Runtime <--> Workspace
  Runtime <--> Models
```

<details>
<summary><strong>仓库目录导览</strong></summary>

| 路径 | 职责说明 |
| --- | --- |
| `src/main/` | Electron 主进程：智能体编排（`bos-sdk`、`omp`）、MCP/Skills/Experts、`computer-use`、定时任务服务、`doctor`、诊断取证与本地密钥存储 |
| `src/preload/` | 加固的 `contextBridge` 预加载桥接层（`index.ts`、`agent-command.ts`、`html-preview.ts`、`application-diagnostics.ts`） |
| `src/renderer/` | React 19 + Tailwind CSS 4 桌面工作区界面：`chat`、`review`、`tree`、`files`、`settings`、`onboarding`、`scheduled`、`computer-use`、`doctor` |
| `src/shared/` | 共享 Schema、模型预设目录（`provider-presets.ts`）、通信协议定义以及 `zh-CN` / `en-US` 双语文案 |
| `runtime/omp/` | 锁定运行时清单（`manifest.json`），记录 Bun/OMP 版本、各平台二进制 SHA-256 与源码适配补丁 |
| `scripts/` | 运行时自动准备脚本（`ensure-omp-runtime.mjs`）、Worker 与浏览器传输策略、离线诊断脚本 |
| `tests/` | 会话索引、模型配置同步、凭据存储与任务交接单元测试与回归测试 |
| `docs/specs/` | 工程规范文档，例如 [诊断排障 SOP](docs/specs/diagnostics-sop.md) |

</details>

## 快速开始

### 环境要求

- **Node.js**：`22.x`（`22.19.0` 及以上）
- **Yarn Classic**：`1.22.22`（支持通过 `corepack enable` 启用）
- **目标平台**：macOS（`arm64` / `x64`）、Windows（`x64`）、Linux（`x64`，glibc）

> [!NOTE]
> 运行时清单覆盖 macOS arm64/x64、Windows x64 与 Linux x64（glibc）四个目标平台。完整本地打包、启动及接入本地测试模型完成端到端对话目前已在 **macOS arm64** 上实测验证。

### 从源码打包本地应用

在计划运行应用的电脑上执行以下命令。首次构建需联网下载 npm 依赖、Electron、锁定版本的 Bun 及打包工具：

```sh
git clone https://github.com/varium-ai/bos-agent-ai.git
cd bos-agent-ai
yarn install --frozen-lockfile
yarn pack:local
```

构建完成后，在 `release/` 目录下启动对应平台产物：

- **macOS**：打开 `release/mac-arm64/BosAgent Local.app`（Intel 芯片为 `release/mac/BosAgent Local.app`）。采用本机临时签名（`identity: "-"`），无需 Apple 开发者账号。
- **Windows / Linux**：在 `release/` 展开目录中直接启动可执行文件。移动应用时请保持整个目录完整。

后续需要升级时，拉取最新源码重新执行 `yarn install --frozen-lockfile && yarn pack:local` 即可。

## 开发、测试与诊断命令

| 命令 | 说明 |
| --- | --- |
| `yarn dev` | 自动校验并准备 OMP 运行时，启动 Electron + Vite 热重载开发模式 |
| `yarn test` | 运行本地会话索引、模型配置同步、凭据存储与工作交接回归测试 |
| `yarn typecheck` | 执行严格的 TypeScript 类型检查（`tsc --noEmit`） |
| `yarn build` | 执行类型检查并编译 `main`、`preload` 与 `renderer` 产物 |
| `yarn pack:local` | 准备运行时、编译并打包本地可运行桌面应用至 `release/` |
| `yarn diagnostics` | 对本地导出的诊断取证包执行离线分析（参见 [诊断 SOP](docs/specs/diagnostics-sop.md)） |

## 架构与专题指南

- **[开源本地核心 vs. 官方完整版功能对比](https://bosagent.cn/open-source)** — 清晰对照 MIT 开源桌面核心与官方签名客户端 + 手机端加密协同的能力边界。
- **[E2EE 端到端加密与开源本地智能体架构解析](https://bosagent.cn/blog/e2ee-open-source-local-ai-agent)** — 深入拆解本机 Harness 执行隔离与手机端密文中继原理。
- **[本地 Ollama 桌面编程智能体指南](https://bosagent.cn/ollama)** — Mac 统一内存 / Windows 显存模型选型与 `127.0.0.1:11434` 零成本离线接入指南。
- **[DeepSeek 本地编程智能体指南](https://bosagent.cn/deepseek)** — 零加价接入 DeepSeek 官方 API、硅基流动或本地离线 Ollama DeepSeek-R1 在真实代码库干活。
- **[OpenRouter 零加价编程工作台](https://bosagent.cn/openrouter)** — 一把本机 OpenRouter Key 零平台抽成调度 Claude、DeepSeek、Qwen 与 `:free` 端点。
- **[免 tmux 手机端到端加密远程审批方案](https://bosagent.cn/claude-code-remote)** — 离开工位后通过配对手机逐字审批越界终端命令并核验 50 轮 Diff 回执。
- **[主流本地 AI 编程智能体选型对比](https://bosagent.cn/local-ai-coding-agent)** — BosAgent 与 Cline、OpenCode、Aider、Goose 的运行形态与安全沙箱对比。

## 贡献、安全与开源许可

- **社区友链**：感谢并认可 [LINUX DO](https://linux.do/) 社区，欢迎佬友一起交流反馈。
- **参与贡献**：欢迎提交 Pull Request、缺陷报告与功能建议！请先阅读 [CONTRIBUTING.md](CONTRIBUTING.md) 或前往 [GitHub Issues](https://github.com/varium-ai/bos-agent-ai/issues) 反馈。若改动了 `yarn.lock`，请同步更新 [`runtime/omp/manifest.json`](runtime/omp/manifest.json) 中的 `omp.lockfileSha256`。
- **安全问题报告**：如发现安全漏洞，请勿在公开 Issue 中披露，请通过 [GitHub Security Advisories](https://github.com/varium-ai/bos-agent-ai/security/advisories/new) 私密上报，详见 [SECURITY.md](SECURITY.md)。
- **开源许可**：项目自有代码采用 **[MIT 许可协议](LICENSE)**，再分发时请保留版权和许可声明。随包依赖与第三方组件（包括 Oh My Pi、Bun、React Bits、GSAP 及字体）继续适用其各自条款，详见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。

---

<div align="center">
  如果 <strong>BosAgent Local</strong> 提升了你的本地 AI 研发效率，欢迎为本仓库点一颗 ⭐！
</div>
