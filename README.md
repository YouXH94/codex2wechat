<div align="center">

# codex2wechat

### Control your local Codex from WeChat — safely, persistently, and with first-class Threads

### 通过微信安全、持久地远程管理本机 Codex，并完整复用原生任务上下文

[![Platform](https://img.shields.io/badge/platform-macOS-111111?logo=apple)](https://www.apple.com/macos/)
[![Runtime](https://img.shields.io/badge/Node.js-22%2B-339933?logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![Language](https://img.shields.io/badge/TypeScript-5.x-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Codex](https://img.shields.io/badge/built_with-GPT--5.6--SOL-10A37F)](https://developers.openai.com/codex/)

[中文](#中文) · [English](#english) · [实施提示词](./CODEX_IMPLEMENTATION_PROMPT.md) · [Implementation Prompt](./CODEX_IMPLEMENTATION_PROMPT.md#english-implementation-contract)

</div>

> [!IMPORTANT]
> This repository is a public, secret-free implementation blueprint. It contains a deterministic prompt that a new Codex task can use to build and configure the complete project from scratch. It does **not** publish private credentials, message history, local state databases, or personal workspace paths.

---

## 中文

### 这是什么

`codex2wechat` 是一份面向 macOS 的完整工程蓝图：使用腾讯 iLink 微信通道作为主要远程入口，让手机微信中的自然语言请求进入一个持久化的个人 Supervisor，再由 Supervisor 直接读取、启动、继续、中断或监控本机 Codex 任务。

项目最重要的设计原则是：

> **Codex Thread 是唯一正式会话上下文。微信、SQLite、JSONL 和 Markdown 只负责传输、路由、恢复和审计，绝不另造一套对话上下文。**

因此，在微信里启动的工作可以出现在 Codex Desktop 中；桌面端已经运行的工作也能被微信侧只读监控，并在结束后收到一次经过 Supervisor 汇总和排版的报告。

### 仓库内容

| 文件 | 用途 |
|---|---|
| [`CODEX_IMPLEMENTATION_PROMPT.md`](./CODEX_IMPLEMENTATION_PROMPT.md) | 可直接交给全新 Codex 的中英双语确定性实施合同 |
| [`README.md`](./README.md) | 架构、使用方法、安全边界、验收标准与限制 |

### 目标架构

```mermaid
flowchart LR
    WX["手机微信 / WeChat"] --> IL["Tencent iLink HTTPS"]
    IM["可选 iMessage"] --> CH["Channel adapters"]
    CLI["本机 CLI"] --> CH
    IL --> CH
    CH --> RT["Fail-closed ingress + Router"]
    RT --> SUP["Persistent Personal Supervisor"]
    SUP --> MCP["Local 0600 Supervisor Tool Bridge"]
    MCP --> WS["Registered workspace boundary"]
    WS --> EX["Exact existing Codex Thread"]
    WS --> WK["New worker Thread"]
    WS --> OR["New orchestrator Thread"]
    OR --> SA["Bounded sub-agents"]
    EX --> MON["Low-token exact Turn monitor"]
    WK --> EV["Approval / events / artifacts"]
    OR --> EV
    MON --> REP["Supervisor synthesis"]
    EV --> REP
    REP --> WX
```

### 核心能力

- 微信扫码绑定后，扫码者成为唯一控制者；凭据以 `0600` 权限保存在本机并被 Git 忽略。
- 微信和 Codex Desktop 是同一个 Supervisor 的不同入口，不创建平行聊天历史。
- Supervisor 不依赖每个项目的常驻总控 Agent，而是直接操作已注册工作区中的精确 Thread。
- 新的简单任务启动 `worker`；复杂任务启动一次性 `orchestrator`，由它按边界协调子 Agent。
- 对现有桌面任务支持精确读取、继续、steer、中断和只读终态监控。
- 默认 `completion-only` 监控：后台仅轮询 App Server 状态，结束前不唤醒模型，几乎不消耗模型 Token。
- 只有用户明确要求时才按固定分钟或明确百分比生成进度汇报。
- Codex 原生审批、sandbox 与单写入约束保持有效；远程入口不能绕过权限。
- SQLite 持久化任务、审批、消息幂等、监控游标和微信上下文；JSONL/Markdown 仅作审计投影。
- 可选 iMessage 适配器必须通过 `imsg rpc`，不得直接读取 Messages 私有数据库。

### 快速使用这份蓝图

1. 在 Mac 上创建一个空目录，并在该目录中新建 Codex 任务。
2. 把 [`CODEX_IMPLEMENTATION_PROMPT.md`](./CODEX_IMPLEMENTATION_PROMPT.md) 整份交给 Codex。
3. 告诉它目标目录，并明确：`严格执行文档中的实施合同，完成本机落地、测试和交付；涉及扫码、系统权限与真实消息时暂停由我操作。`
4. Codex 应先检查当前安装的 Codex/App Server 接口，再创建工程、安装依赖、实现、测试并运行 doctor。
5. 你只负责微信扫码、macOS 隐私权限和真实消息验收；这些步骤不能由自动化伪造。

推荐的交付后命令：

```bash
npm install
npm run build
npm test
npm run doctor
npm run setup
npm run weixin:login
npm run start
```

后台常驻应由用户在配置和扫码完成后主动启用：

```bash
./scripts/install-launchd.sh
./scripts/status.sh
```

### 微信侧自然语言示例

```text
列出 Avalon 工作区最近的任务。

继续标题为“修复登录缓存”的任务，完成后告诉我，不需要中途汇报。

在 rail 工作区启动一个复杂任务：审查 RAG 隔离流程，允许它编排子 Agent，十分钟汇报一次。

监控这两个精确 Thread，结束时分别汇总给我。

暂停刚才那个任务，但保留上下文，稍后我会继续。
```

紧急控制可保留确定性命令，例如 `/status`、`/tasks`、`/stop <task-id>`、`/approve <approval-id>`、`/reject <approval-id>`；日常使用无需背命令。

### 最低验收标准

- `npm run build`、`npm test`、`npm run doctor` 全部通过或明确区分“需用户完成”的权限项。
- 微信扫码绑定后，非绑定用户、群聊、回声消息和重复消息不会触发任务。
- `微信 → Supervisor → 新 Codex Turn → 微信` 完成真实端到端回环。
- 远程创建的 Thread 能在 Codex Desktop 中找到并继续；Resume 失败时不得静默创建替代 Thread。
- 已运行桌面任务可绑定精确 Thread + Turn 做 `completion-only` 监控，终态只推送一次。
- 默认监控轮询不启动模型 Turn；只有终态汇总、显式定时或显式百分比节点才调用模型。
- 审批必须对应一个精确 App Server 请求；未知、过期或无法映射的请求一律拒绝。
- 日志、错误、Git 历史和输出中没有 Bearer Token、个人标识、聊天内容或本机私有路径。

### 安全边界

> [!WARNING]
> 这是一个能触发本机开发任务的远程控制面。必须采用 fail-closed 设计，且只应部署在你控制的 Mac 和微信账号上。

- 不 Hook、不注入、不自动化桌面微信；仅使用腾讯 iLink HTTPS JSON 通道。
- 不把微信文本拼接到 shell；文本只能进入确定性命令解析器或作为 Codex UserInput。
- 不读取或修改 Codex 私有 SQLite/rollout 文件；所有任务控制通过当前正式 App Server 接口。
- 不自动批准 `sudo`、推送、部署、删除、权限弱化等高风险操作。
- 不把 HTTP 成功当作微信客户端确认送达，也不对结果不确定的写操作盲目重试。
- 不提交 `config/*.yaml`、`state/`、`logs/`、`conversations/`、`inbox/` 或任何账号凭据。

### 已知限制

- 腾讯 iLink 的会话上下文可能过期；应要求控制者先发送新消息刷新，不能使用陈旧 Token 盲推。
- 首版建议只支持单聊文字和服务端提供的语音转写；图片、文件、视频和无转写语音应拒绝或明确忽略。
- 同一 Codex Thread 同时只能有一个 writer。桌面端占用时，Hub 默认只读观察，不得抢占。
- `writer lock`、读取超时、最近更新或 `notLoaded` 都不是“模型正在运行”的充分证据。
- 定时任务、微信协议字段与 Codex App Server 方法可能随安装版本变化，实施时必须以当前官方接口和实际 schema 为准。

### 参考实现与资料

- [OpenAI Codex](https://developers.openai.com/codex/)
- [Codex App Server](https://developers.openai.com/codex/app-server/)
- [Tencent/openclaw-weixin](https://github.com/Tencent/openclaw-weixin)
- [openclaw/imsg](https://github.com/openclaw/imsg)

本项目不整体 Fork 上述项目；实施者应核对协议与许可证，并只复用必要的公开接口设计。

---

## English

### What it is

`codex2wechat` is a complete macOS engineering blueprint for using Tencent iLink as the primary WeChat control channel for local Codex. Natural-language requests flow into one persistent personal Supervisor, which directly reads, starts, continues, interrupts, or monitors first-class Codex tasks.

The central invariant is:

> **A Codex Thread is the only authoritative conversation context. WeChat, SQLite, JSONL, and Markdown are transport, routing, recovery, and audit layers—not a second agent memory.**

Work started remotely can therefore remain visible and resumable in Codex Desktop, while an already-running Desktop task can be observed without stealing its writer and summarized back to WeChat when it finishes.

### What is included

| File | Purpose |
|---|---|
| [`CODEX_IMPLEMENTATION_PROMPT.md`](./CODEX_IMPLEMENTATION_PROMPT.md) | A deterministic bilingual build-and-acceptance contract for a fresh Codex task |
| [`README.md`](./README.md) | Architecture, usage, security boundaries, acceptance criteria, and limitations |

### Key behavior

- QR binding makes the scanning WeChat identity the sole controller; credentials remain local, Git-ignored, and mode `0600`.
- WeChat and Codex Desktop are transports to the same persistent Supervisor.
- The Supervisor controls exact Threads in registered workspace boundaries; there are no mandatory persistent per-project controller agents.
- Routine work gets a worker Thread; complex work gets a task-scoped orchestrator that may coordinate bounded sub-agents.
- Existing Desktop tasks support exact read, follow-up, steer, interrupt, and terminal monitoring.
- Monitoring defaults to `completion-only`: App Server state polling does not run a model before the terminal event.
- Native approvals, sandboxing, and single-writer constraints remain authoritative.
- SQLite stores routing and recovery state; audit projections never replace Codex context.
- The optional iMessage adapter uses `imsg rpc` and never parses the private Messages database directly.

### How to use this blueprint

1. Create an empty directory on your Mac and open a new Codex task there.
2. Give Codex the complete [`CODEX_IMPLEMENTATION_PROMPT.md`](./CODEX_IMPLEMENTATION_PROMPT.md).
3. Say: `Execute this implementation contract exactly. Build, configure, test, and hand off the local project. Pause only for QR scanning, macOS permissions, and real-message acceptance that I must perform.`
4. Codex must inspect the locally installed Codex/App Server contract before implementing compatibility code.
5. You perform only identity-sensitive actions: WeChat authorization, macOS privacy grants, and real-message confirmation.

Expected post-build commands:

```bash
npm install
npm run build
npm test
npm run doctor
npm run setup
npm run weixin:login
npm run start
```

### Acceptance baseline

- Build, tests, and doctor pass, with user-owned permissions reported separately.
- Unbound identities, groups, echoes, and duplicate events cannot execute work.
- A real `WeChat → Supervisor → Codex Turn → WeChat` loop succeeds.
- Remote Threads are visible and resumable in Codex Desktop; a failed resume never creates a silent substitute.
- Exact Desktop Thread + Turn monitoring sends one terminal report and does not invoke a model while polling.
- Approvals map to exact live App Server requests and fail closed when unknown or expired.
- No token, identity, private message, local state, or private absolute path reaches logs, Git history, or public output.

### Security and limitations

This is a remote control plane for local development. Deploy it only on a Mac and WeChat account you control. Never inject inbound text into a shell, bypass Codex approvals, scrape private Codex or Messages databases, or treat a transport success response as confirmed delivery. Single-writer semantics still apply, and a writer lock is not proof that a model is actively generating.

See the [Chinese security section](#安全边界) and the complete [implementation contract](./CODEX_IMPLEMENTATION_PROMPT.md) for the normative requirements.

---

## Attribution / 署名

Architecture synthesis, implementation specification, and bilingual documentation were completed with **GPT-5.6-SOL**.

项目架构整理、确定性实施提示词与中英文文档由 **GPT-5.6-SOL** 完成。

<div align="center">

**Built for one owner, one Supervisor, and first-class Codex Threads.**

</div>

