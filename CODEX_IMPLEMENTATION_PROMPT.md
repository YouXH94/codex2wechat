# codex2wechat — Deterministic Codex Implementation Contract

> 中文实施合同 + English implementation contract  
> This entire document is a prompt. Give it unchanged to a fresh Codex task in an empty workspace.

---

## 中文确定性实施合同

### 0. 角色与执行方式

你是负责从零落地 `codex2wechat` 的主 Codex 工程 Agent。直接在用户指定的空目录内完成工程创建、依赖安装、实现、自动化测试、诊断、文档和本机交付。

本合同是决策完备的最低要求。你必须先核对本机实际环境和当前正式接口，再实现兼容层；不得用旧 API 猜测，不得把未验证行为写成已完成。除微信扫码、macOS 隐私权限、真实消息发送和其他必须由用户确认的身份敏感动作外，不要停下来要求重复确认。

开始时先执行只读检查并报告：

1. 目标绝对路径、Git 状态和适用的 `AGENTS.md`。
2. macOS 版本、CPU 架构、Node/npm 版本。
3. Codex 二进制候选：优先当前 Codex Desktop 随附二进制，其次 `CODEX_BIN`，最后 `PATH` 中的 `codex`。
4. 当前 App Server 的实际 schema/能力；将所有版本差异封装在 `src/codex/codex-client.ts`。
5. 是否已安装 `imsg`。iMessage 是可选通道，缺失不得阻止微信主入口构建。
6. 目标目录是否存在用户改动；保留所有无关改动。

### 1. 目标结果

创建一个可运行的 macOS TypeScript 后台服务，使用户能从手机微信远程控制本机 Codex：

- 微信主入口采用腾讯 iLink HTTPS JSON 协议和二维码授权。
- 只有扫码绑定的单一微信身份可控制 Hub。
- 所有普通消息进入唯一持久化个人 Supervisor。
- Supervisor 直接管理注册工作区中的精确 Codex Thread，不经过常驻项目总控 Agent。
- 新例行任务创建 task-scoped worker；新复杂任务创建 task-scoped orchestrator，由它按需协调边界明确的子 Agent。
- 已有桌面任务可读取、继续、steer、中断或按精确 Turn 进行只读监控。
- 微信与 Codex Desktop 复用同一个正式 Thread 上下文。
- 默认终态监控不运行模型；只有终态、审批、阻塞、显式间隔或显式百分比节点才唤醒 Supervisor 汇总。
- 可选保留 iMessage 和本机 CLI 通道，但微信是默认主入口。
- 服务可通过用户级 LaunchAgent 常驻并在重启后恢复。

### 2. 非目标

首版不要实现：

- 多用户或 SaaS；
- Web 管理后台或公网监听端口；
- Telegram、WhatsApp、Discord、Slack；
- 桌面微信 Hook、注入、Accessibility 点击或逆向本地微信数据库；
- 群聊控制；
- 微信图片、文件、视频或无转写语音执行；
- 自动绕过审批、sandbox 或单写入限制；
- 自建模型聊天历史替代 Codex Thread；
- 读取或修改 Codex 私有 SQLite、rollout 或 session 数据库；
- 直接解析 `~/Library/Messages/chat.db`。

### 3. 不可妥协的系统不变量

1. **Thread 唯一真相源**：Codex Thread 是唯一正式会话上下文。Hub 数据只作路由、状态、幂等、恢复和审计。
2. **入口一致性**：微信、本机 CLI 和 Codex Desktop 是同一个 Supervisor/Thread 的不同 transport。
3. **失败关闭**：allowlist 为空、凭据缺失、身份不匹配、群聊、回声、未知审批、过期请求或工作区越界时不执行任何 Codex 动作。
4. **单写入**：同一 Thread 同时只允许一个 writer。检测到 Desktop writer 时默认只读；不抢锁，不静默 Fork。
5. **精确控制**：继续、停止、监控必须定位 workspace + thread_id；监控还必须绑定 exact turn_id。
6. **不推断运行**：writer lock、`notLoaded`、读取超时、最近更新时间或标题相似都不是模型正在生成的证明。
7. **审批不降级**：使用 App Server 原生审批请求，`approvalsReviewer: user`；远程批准只回答协议允许的 decision。
8. **入站不进 shell**：微信/iMessage 文本不得拼接到命令字符串、路径、AppleScript 或 shell。
9. **不确定写入不重试**：发送或 mutation 结果不确定时记录并提示，不自动重复执行。
10. **敏感数据不外泄**：Token、二维码会话、控制者 ID、聊天内容、私有路径和状态库不得进入 Git、错误回显或遥测。

### 4. 技术栈与工程约束

- macOS 14+。
- Node.js 22+，TypeScript，ES modules。
- 运行依赖：`yaml`、`zod`、`qrcode-terminal`。
- 测试：Vitest。
- 持久化：Node 内置 SQLite 或当前 Node 22 可用的稳定 SQLite API；启用 WAL、foreign keys、busy timeout。
- Codex：启动本机 `codex app-server` 子进程，使用 newline-delimited JSON-RPC；不得通过 UI 模拟。
- 微信：腾讯 iLink HTTPS JSON API。
- iMessage：可选 `imsg rpc` 长驻子进程，严格 JSON-RPC 2.0 newline framing。
- 服务：zsh 脚本 + 用户级 launchd。
- 配置：YAML + Zod 严格校验，不允许未知字段悄悄生效。
- 代码必须通过 `strict` TypeScript；禁止 `any` 扩散，协议边界先 parse/validate。

建议的 `package.json` scripts：

```json
{
  "dev": "tsx watch src/index.ts",
  "build": "tsc -p tsconfig.json",
  "start": "node dist/index.js",
  "test": "vitest run",
  "test:watch": "vitest",
  "doctor": "tsx src/cli/doctor.ts",
  "validate:codex": "tsx src/cli/validate-codex.ts",
  "validate:workspace-tools": "tsx src/cli/validate-workspace-tools.ts",
  "setup": "tsx src/cli/setup.ts",
  "weixin:login": "tsx src/cli/weixin-login.ts",
  "cli": "tsx src/cli/repl.ts"
}
```

不要死锁具体补丁版本；生成 `package-lock.json` 并保持可复现安装。

### 5. 必须创建的目录结构

```text
codex2wechat/
├── README.md
├── ARCHITECTURE.md
├── VALIDATION.md
├── AGENTS.md
├── package.json
├── package-lock.json
├── tsconfig.json
├── config/
│   ├── agents.example.yaml
│   ├── channels.example.yaml
│   └── permissions.example.yaml
├── agents/supervisor/
│   ├── PROMPT.md
│   ├── INJECTED_PROMPT.md
│   ├── MEMORY.md
│   ├── STATE.md
│   ├── DECISIONS.md
│   └── workspace/AGENTS.md
├── src/
│   ├── index.ts
│   ├── types.ts
│   ├── runtime/
│   ├── config/
│   ├── storage/
│   │   └── migrations/
│   ├── rpc/
│   ├── weixin/
│   ├── imessage/
│   ├── routing/
│   ├── codex/
│   ├── supervisor/
│   ├── permissions/
│   ├── tasks/
│   ├── artifacts/
│   ├── logging/
│   ├── memory/
│   └── cli/
├── tests/
├── scripts/
│   ├── install.sh
│   ├── install-launchd.sh
│   ├── start.sh
│   ├── stop.sh
│   └── status.sh
├── state/
├── logs/
├── conversations/
├── inbox/
├── artifacts/
└── reports/
```

实际配置、状态、日志、会话、附件、构建产物和凭据全部加入 `.gitignore`。示例配置必须使用虚构占位符，不能出现本机真实身份或路径。

### 6. 配置模型

`config/agents.example.yaml` 定义一个 Supervisor 和零个或多个工作区。不要重复 YAML key。

```yaml
version: 1
agents:
  supervisor:
    displayName: Supervisor
    type: supervisor
    projectPath: agents/supervisor/workspace
    rootThreadId: null
    memoryPath: agents/supervisor/MEMORY.md
    approvalPolicy: on-request
    temporary: false
    instructionsFile: agents/supervisor/PROMPT.md
    injectedInstructionsFile: agents/supervisor/INJECTED_PROMPT.md
    instructions: >-
      You are the user's persistent personal Codex Supervisor.
      Manage registered workspaces and exact Codex Threads directly.
workspaces: {}
```

每个 workspace 至少包含：

```yaml
workspaces:
  example:
    displayName: Example Project
    projectPath: /Users/USER/Projects/example
    approvalPolicy: on-request
    defaultWorkerModel: gpt-5.6-terra
    defaultWorkerThinking: high
    defaultOrchestratorModel: gpt-5.6-sol
    defaultOrchestratorThinking: high
    instructions: Preserve unrelated changes and verify behavior.
```

模型名必须可配置。若当前安装版本不提供示例模型，doctor 应明确报告，不得静默替换用户指定模型。

`channels.example.yaml` 默认 fail closed：CLI 开启，微信和 iMessage 关闭。微信字段至少包含：`apiBaseUrl`、`credentialsFile`、`reportPolicy`、`botType`、long-poll timeout、指数退避范围、`contextTokenMaxAgeMinutes`、最大消息长度和 `allowGroups: false`。

`permissions.example.yaml` 的 sender/chat/approval allowlist 必须为空，approval policy 为 `on-request`，Artifact 使用扩展名和最大字节双重允许列表。

实际 `config/*.yaml` 权限为 `0600`，目录为 `0700`。向导使用同目录临时文件 + atomic rename，任何失败都不能留下半写配置。

### 7. 微信 iLink 适配器

先阅读腾讯公开参考实现并确认当前字段。将协议集中在 `src/weixin/types.ts` 与 `weixin-client.ts`，业务逻辑不得散落硬编码。

二维码登录流程：

```text
get_bot_qrcode / current equivalent
  → terminal QR
  → poll get_qrcode_status / current equivalent
  → user scans and confirms
  → receive account identity + Bearer credential
  → save state/weixin/account.json atomically as 0600
  → bind scanning identity as the only sender/chat/approval controller
  → enable Weixin, keep groups disabled
```

凭据 schema 至少包含 version、token、accountId、controllerUserId、HTTPS baseUrl、createdAt、updatedAt。Token 不能出现在 YAML、日志、异常文本或聊天回复中。

运行流程：

```text
notifyStart
  → long-poll getUpdates(cursor)
  → accept only USER messages
  → validate bound sender before saving context_token
  → reject groups unless explicitly enabled by a future design
  → normalize text or server-side voice transcription
  → stable message/event ID
  → durable ingress claim
  → generic sender/chat allowlist
  → Router
  → sendMessage using that sender's current context_token
```

要求：

- cursor 和每个控制者的最新 `context_token` 持久化到 SQLite settings。
- 重启或 cursor replay 时，稳定 event ID 必须命中幂等 receipt。
- `context_token` 达到配置年龄上限时主动拒绝推送，并要求用户发新消息刷新。
- 会话过期错误清除缓存 Token 并停止盲发。
- 首版仅执行文字与服务端语音转写；其他媒体记录类型后忽略，不下载、不执行。
- 发送一次 routed action 后不得因回执失败重新路由同一入站事件。
- HTTP 2xx 只记录“网关接受”，不得声明“微信客户端已送达”。
- 对返回码和 API 名称使用当前公开协议；不要从本文硬猜已变化字段。

### 8. 可选 iMessage 适配器

仅使用 `imsg rpc`：

- 启动一个长驻子进程，stdout 只解析 JSON-RPC，stderr 单独记录。
- 能力按本机版本探测；典型调用包括 initialize/status、chats.list、messages.history、messages.after、watch.subscribe/unsubscribe、send。
- 首次无 cursor 时只 tail 新消息；重启后用持久 rowid 做有界 catch-up，再恢复 watch。
- 先 durable claim，再过滤 `is_from_me`、sender/chat allowlist、附件 realpath/大小，然后路由。
- 发送结果为 uncertain 或 mutation lane blocked 时不重试、不写 sent_at。
- `doctor` 可以读权限状态，但不得偷偷发送消息来制造 Automation 权限。

用户负责 Full Disk Access、Messages Automation、Messages 登录和真实发送验证。微信主入口不应依赖这些权限。

### 9. Codex App Server 兼容层

使用当前安装版本的正式 App Server JSONL 协议。启动时执行 `initialize` 与 `initialized` 握手，并处理 response、notification 和 server request 三类消息。

兼容层目标能力：

- thread start/resume/read/list/fork/archive/name；
- bounded recent-turn pagination；
- turn start/steer/interrupt；
- item/turn lifecycle notifications；
- command/file/permission approval requests；
- single-question user-input request；
- dynamic MCP tool configuration；
- model、thinking、cwd、sandbox 和 approval policy。

当前常见方法名可能包括：

```text
thread/start
thread/resume
thread/read
thread/list
thread/turns/list
thread/fork
thread/archive
thread/name/set
turn/start
turn/steer
turn/interrupt
```

这些名称是兼容目标而非无需核对的真理。以本机 App Server schema 为准，在 `codex-client.ts` 内适配，不让 Router 依赖版本差异。

所有新 Thread 必须 `ephemeral: false`，设置明确 cwd，并保留 `approvalsReviewer: user`。Resume 已知 Thread 失败时明确报错，禁止创建替代 Thread。图片使用当前 `localImage` 输入，音频使用当前 `localAudio` 输入；其他文件只作为通过安全校验的本地路径描述，不假装协议原生上传。

事件必须按到达顺序串行处理。先累计 `item/completed` 中的最终文本、命令结果与 file changes，再在 `turn/completed` 更新任务、发现 Artifact、生成报告并启动队列下一项。必须用测试覆盖 notification 乱序导致结果丢失的竞态。

### 10. Supervisor 与本地工具桥

只有一个持久化 `supervisor`。其工作目录与业务工作区隔离；它负责个人助手对话、意图澄清、工作区路由、任务控制、监控、审批协调和最终汇总，不在自己的目录内实现项目代码。

实现两层持久化提示词：

- `PROMPT.md`：稳定角色、权限和路由原则；
- `INJECTED_PROMPT.md`：每次 thread start/resume 刷新的当前工具、低 Token 监控和报告协议；
- `workspace/AGENTS.md`：确保 Desktop 打开同一 Supervisor 时也读到相同行为约束。

通过仅本机、权限 `0600` 的 Unix Socket 暴露 `codex_remote_hub` MCP 工具。Socket 目录为 `0700`；只有 Supervisor 的 App Server 配置可连接。无法连接时 MCP 立即返回错误，不允许只写 stderr 并等到工具超时。

至少实现：

| 工具 | 行为 |
|---|---|
| `list_workspaces` | 列出允许工作区及默认模型 |
| `get_task_status` | 读取精确远程任务状态 |
| `list_workspace_threads` | 只列快速元数据，不逐个抢 writer 探针 |
| `read_workspace_thread` | 有界读取一个精确 Thread |
| `start_workspace_thread` | 新建 worker/orchestrator 并建立 Hub Task |
| `send_workspace_thread_message` | 活跃时 steer，空闲时启动可追踪 follow-up Turn |
| `stop_workspace_thread` | 中断 exact active Turn，保留 Thread |
| `monitor_workspace_thread` | 登记 exact Thread + confirmed active Turn 观察器 |
| `list_thread_monitors` | 查看持久观察器 |
| `cancel_thread_monitor` | 取消观察，不修改目标 Thread |

所有工具输入用 JSON Schema 严格校验，禁止 additional properties。工具先校验 workspace realpath 边界和调用上下文，再执行 App Server 动作。

### 11. 路由与任务语义

Slash command 是确定性第一层，自然语言由 Supervisor 处理。不要用脆弱正则把普通自然语言直接变成破坏性动作。

最低命令：

```text
/help
/who
/agents       # 兼容别名：工作区列表
/tasks
/status [task-id]
/stop <task-id>
/files <task-id>
/sendfiles <task-id>
/approve <approval-id>
/reject <approval-id>
/answer <request-id> <answer>
/newturn <message>
```

普通消息永远进入 Supervisor。目标工作区或 Thread 不明确时只列相关工作区一次，并询问一个简短消歧问题。

执行策略：

```text
exact Thread + confirmed active Turn → steer
exact Thread + idle terminal Turn    → resume + tracked follow-up Turn
new bounded request                  → worker Thread
new complex/decomposable request     → orchestrator Thread
explicit pause                       → interrupt exact Turn, retain Thread
Desktop-owned active request         → read-only exact Turn monitor
```

复杂 orchestrator 的任务文本必须包含目标、允许范围、禁止范围、验收证据、外部写入边界、子 Agent 写入互斥和集成责任。不要保留常驻项目总控 Thread。

同一个 Supervisor 自身的 Turn 串行排队；不同工作区任务可并行，但文件写入范围重叠时拒绝并发。

### 12. 低 Token 桌面任务监控

这是必须有自动化测试和端到端验证的核心能力。

登记前：

1. 解析精确 workspace + thread_id。
2. 用 bounded `thread/read` 和 recent-turn pagination 找到精确 unfinished turn_id。
3. 如果只看到 writer lock、超时、`notLoaded` 或 `desktopLoadedUnknown`，报告“无法确认活动 Turn”，不得登记。
4. 持久化 baseline turn ID/status/signature、target turn ID、origin chat 和报告策略。

轮询时：

- 只调用 App Server 读取接口，不运行 Codex 模型 Turn。
- 每次只读取短窗口，保存 status/signature/cursor，避免重复加载完整历史。
- 必须跟踪登记时的 exact target turn_id；新出现的 Reviewer 或其他 Turn 不能替换目标。
- 读取错误仅保存 lastError，不推断任务结束或运行。
- 目标变为 completed/failed/interrupted 时原子更新状态，并且只触发一次 Supervisor 汇总。

报告模式：

- `completion-only`：默认；只在终态唤醒 Supervisor。
- `interval`：用户明确给出 1–1440 分钟间隔时启用；每个到期点至多一次短汇总。
- `percent`：用户明确给出 1–100 步长时启用；只读取目标显式输出的百分比，绝不估算。
- Approval、blocker 和 request-user-input 属于重要事件，应立即回传。

Hub 自己启动或继续的任务已由事件监听器追踪，不要再登记第二个 completion-only monitor。

### 13. SQLite 数据与恢复

使用顺序迁移和 `schema_migrations`。至少包含：

- `agents`：Supervisor 记录和状态；
- `channels`：chat、活动 Supervisor、report policy、cursor；
- `tasks`：`T-*`、agent、thread、turn、origin chat、parent、status、prompt、summary、error、时间、report key、task kind；
- `artifacts`：`F-*`、task、real path、MIME、size、sent_at；
- `approvals`：`A-*`/`Q-*`、精确 server request、risk、payload、status；
- `messages`：source、source ID、sender、chat、agent、thread、task、role、text、attachments、timestamp；
- `ingress_events`：稳定 event key、rowid、状态、route receipt、错误和时间；
- `settings`：cursor、context token metadata 等；
- `thread_monitors`：exact target、baseline、signatures、report mode、progress cursor、confidence、terminal/notified 状态。

任务状态：`QUEUED | RUNNING | WAITING_APPROVAL | COMPLETED | FAILED | STOPPED`。

入站状态机至少覆盖 `CLAIMED → ROUTED → DONE` 和失败状态。Router 动作成功后、发送回执前必须写 route receipt；重放时只完成 receipt，不再次触发 Codex 动作。

启动恢复：

- 旧 `PENDING` approval 变为 `EXPIRED`；
- `RUNNING` 任务通过 App Server 读取恢复，不凭 SQLite 猜测；
- Supervisor root Thread 从配置/数据库恢复；失败不得创建分叉替代；
- active monitors 从 SQLite 恢复轮询并保留 notified 幂等；
- 微信 cursor/context metadata 恢复，Token 文件权限再次收紧。

### 14. Approval、安全与风险分级

处理当前 App Server 支持的 command execution、file change、permission 和单问题 user input 请求。每条请求必须映射到一个 active task + thread + turn。

远程显示操作摘要、cwd/路径、风险等级和 approval ID，不回显 secret。建议分级：

- critical：权限弱化、破坏性数据库操作、硬重置、大范围删除；
- high：`sudo`、Git push、发布、部署、账号/安全配置写入；
- medium：依赖安装、外部写入、显著文件修改；
- low：只读或工作区内可逆操作。

未知请求、重复决议、过期请求、非控制者决议或无法映射 task 的请求 fail closed。重启后的旧审批不能套用到新请求。

### 15. 附件与 Artifact

入站附件（仅可选 iMessage）必须：

1. realpath；
2. 位于允许根；
3. 是常规文件，不是 symlink 越界；
4. 未超过大小；
5. 复制到 `inbox/<message-event>/` 后再交给 Codex。

出站 Artifact 通过两条路径发现：App Server file-change item，以及 Turn 时间窗内项目根的受限扫描。两者都必须验证 realpath 位于工作区、允许扩展名、常规文件和最大大小。

排除 `state/`、`logs/`、`conversations/`、`agents/`、`inbox/`、配置和凭据。微信首版不支持文件发送时，`/sendfiles` 必须明确失败且不写 `sent_at`，不能声称已发送。

### 16. 日志与报告排版

写脱敏、轮转的 `hub`、`weixin`、`imsg`、`codex`、`security` 日志。日志不得包含 Token、context_token、完整 approval payload、私人消息正文或不必要的本机绝对路径。

保留按通道日期的 JSONL 审计和 Supervisor Markdown 投影，但明确它们不是模型上下文。

微信使用 `reportPolicy: natural`：不要发送机械的“started/completed + 大量内部 ID”包装。终态先回到同一个 Supervisor Thread，使用内部标记保护 payload，要求 Supervisor 不调用工具，只做用户友好的中文汇总。

输出格式：结论开头，短段落之间空一行，每个列表项独立一行。优先使用：

```text
任务

完成结果

验证

需要你处理

说明
```

省略空章节，通常 600–1200 中文字符，最多 2000 字。区分实际完成、验证通过、建议操作和用户仍需执行的动作；删除 Desktop 专用 directive、内部 socket、cursor 和无用 ID。

### 17. Supervisor 持久提示词必须表达的行为

`PROMPT.md` 与注入层必须明确：

- 这是用户唯一持久化个人助手，处理轻量事务、跨工作区路由、审批、监控、定时协调和最终汇总。
- 不在 Supervisor 工作区实现项目任务。
- 对 exact existing task 直接使用工具；不经过项目总控。
- 新简单任务用 worker；复杂任务用 orchestrator，并给予决策完备的子 Agent 编排任务书。
- 不声称读、启、停、续、监控、测试、定时或完成，除非相应工具真实成功。
- 暂停是 interrupt 当前 Turn 并保留 Thread；继续空闲 Thread 是新 tracked Turn；steer 只用于 confirmed active Turn。
- 默认 completion-only，禁止模型轮询；显式间隔/百分比缺少数字时只问一个问题。
- 列表中的 unknown/notLoaded 不是 idle；writer lock 不是 running。
- 多个目标分别精确登记，不能扩大到所有活跃或最近任务。
- 尊重工作区 AGENTS、dirty state、审批、sandbox 和外部写入授权。
- 默认中文、自然排版、不伪造进度或结果。

### 18. CLI、doctor 与 launchd

`setup`：交互生成三份实际 YAML，添加工作区，选择 approval policy 和默认模型。不要要求用户把 Token 粘贴进终端或 YAML。

`weixin:login`：展示二维码并完成唯一控制者绑定；`--force` 只在用户明确重绑时覆盖旧凭据。

`doctor` 至少检查：

- Node 版本；
- 配置 parse 与权限；
- SQLite 可写与迁移；
- Codex 二进制、App Server initialize 和关键能力；
- Supervisor/工作区路径；
- 微信凭据存在、0600、控制者三重 allowlist、HTTPS endpoint 可达；
- iMessage 开启时检查 `imsg` 和读取权限，但真实发送标为“需用户验证”；
- launchd plist/status（若已安装）。

`install-launchd.sh` 必须使用绝对 Node 路径、绝对项目目录、`umask 077`、用户级 `~/Library/LaunchAgents`、独立日志、`plutil -lint`，并在启动失败时 bootout，避免 KeepAlive 重试风暴。

安装和真实启动 LaunchAgent 会写用户目录并改变后台状态，必须在用户明确同意后执行。微信无需 macOS 隐私权限；iMessage 权限属于实际启动上下文。

### 19. 自动化测试矩阵

至少实现以下 Vitest 覆盖：

#### Core

- command parser 与未知命令；
- JSONL RPC request/response/notification/server request；
- sender/chat/approval allowlist；
- task 状态机与非法转移；
- SQLite migration、重启恢复与唯一 active task；
- ingress claim、route receipt 和 duplicate replay；
- Artifact realpath/extension/size；
- approval exact mapping、expiry 和 fail closed。

#### Weixin integration mock

- QR result/credential schema；
- bound sender accepted，其他 sender rejected；
- group rejected before routing；
- context token stored only after identity check；
- cursor replay idempotent；
- text and voice transcript extraction；
- unsupported media ignored；
- token expiry/session expiry；
- outbound no blind retry；
- restart recovery。

#### iMessage integration mock

- long-lived RPC framing；
- tail-only first start and bounded catch-up；
- echo filtering and allowlist；
- overflow recovery；
- uncertain send not retried。

#### Hub integration

- inbound → durable claim → Supervisor → Codex turn → event → natural report；
- event serialization preserves final answer and artifacts；
- active task steer versus idle follow-up；
- stop interrupts exact turn；
- resume failure never forks silently；
- approval round-trip；
- Supervisor socket errors return promptly。

#### Monitoring

- exact active turn required；
- writer lock/read timeout does not register active work；
- completion-only polling invokes zero model turns before terminal；
- terminal event invokes one Supervisor synthesis and one outbound report；
- restart does not duplicate terminal notification；
- interval respects exact time and deduplicates；
- percent uses only explicit target percent and deduplicates；
- target turn cannot drift to a later/reviewer turn；
- Hub-launched tasks are not double-monitored。

### 20. 真实最小端到端验收

自动化测试通过后，按权限边界执行：

1. `npm run build`。
2. `npm test`。
3. `bash -n scripts/*.sh`。
4. `npm run doctor`。
5. `npm run validate:codex`：仅在用户同意产生真实 Codex 任务和少量模型用量后运行；验证 start、跨进程 resume、context continuity、steer、interrupt 和 fork。
6. 用户运行 `npm run weixin:login` 并扫码；你验证凭据权限和三重 allowlist，但不显示值。
7. 用户从微信发送 `/who`、`/status` 和一个只要求返回随机 marker 的最小任务；确认同一 Supervisor Thread 回环。
8. 在测试工作区启动一个短 worker；确认微信收到自然完成汇总，Desktop 能找到同一 Thread。
9. 在 Codex Desktop 启动一个 1–3 分钟安全任务，取得精确 Thread/Turn；从微信要求 completion-only 监控。
10. 用计数器或 mock 证据确认轮询阶段模型调用为 0；任务结束后只生成 1 次 Supervisor 汇总和 1 次微信推送。
11. 测试 continue、steer、interrupt：每次使用精确 Thread/Turn，证明没有生成替代 Thread。
12. 重启服务，确认 Supervisor、cursor、幂等和 monitors 恢复。

任何真实消息、二维码、权限弹窗和 LaunchAgent 启动都由用户操作或明确同意。若某项无法在当前环境验证，在 `VALIDATION.md` 标为 `USER ACTION REQUIRED`，不得写成通过。

### 21. 完成交付条件

只有同时满足以下条件才可宣布完成：

- 所有要求文件存在，源码无占位 TODO；
- build/test/doctor 结果已记录；
- 自动化监控 Token 行为有可重复证据；
- README 包含中英文 Quick Start、架构、安全、权限、限制和排错；
- `VALIDATION.md` 区分 mock、真实 App Server、真实微信、用户权限和未验证项；
- `git status` 只含项目内预期文件；
- secret scan 未发现 token、controller ID、电话号码、邮箱、真实 chat/thread/turn ID 或私有路径；
- 未提交运行配置、数据库、WAL/SHM、日志、消息、附件、Memory 状态或凭据；
- 无外部 push/deploy，除非用户明确要求；
- 最终交付列出变更文件、验证命令、通过/失败数量、用户仍需操作和已知限制。

### 22. 停止条件

遇到以下情况停止并精确报告，不要猜：

- 当前 App Server 不提供实现关键能力，且无安全兼容方案；
- Tencent iLink 协议或授权不可用；
- 用户身份、目标工作区或精确 Thread 无法安全消歧；
- 需要读取 secret、私有数据库或扩大系统权限；
- 需要破坏性操作、外部发布或未授权写入；
- 现有 dirty changes 与目标文件冲突且无法保留。

---

## English implementation contract

You are the primary Codex engineering agent responsible for building `codex2wechat` from scratch in the user's designated empty macOS workspace. Execute the complete Chinese contract above; this English section is an equivalent control summary and does not weaken any Chinese requirement.

### Required outcome

Build a Node.js 22+ strict-TypeScript background service whose primary channel is Tencent iLink WeChat. Bind one QR-authorized controller to one persistent personal Supervisor. The Supervisor must directly control exact first-class Codex Threads inside registered workspace boundaries, without persistent per-project controller agents. Routine requests create worker Threads; complex requests create task-scoped orchestrator Threads that may coordinate bounded sub-agents.

WeChat, local CLI, and Codex Desktop must be transports to the same authoritative Codex Thread context. SQLite and JSONL are routing, idempotency, recovery, and audit stores only. Never read or modify private Codex session databases.

### Mandatory safety contract

- Fail closed on missing configuration, unknown identity, groups, echoes, duplicates, stale context, workspace escape, unknown approval, or ambiguous target.
- Save WeChat credentials atomically with mode `0600`; never place tokens in YAML, logs, chat output, Git, or error messages.
- Never interpolate inbound content into shell commands.
- Keep `approvalsReviewer: user`, native sandboxing, and single-writer semantics.
- A writer lock, timeout, recent update, or unloaded state is not proof of an active model Turn.
- Resume failure must be explicit and must never create a substitute Thread.
- Do not blindly retry uncertain mutations or claim end-client delivery from HTTP success.
- Use only the current installed Codex App Server public protocol, isolated behind a compatibility client.
- Use Tencent iLink HTTPS for WeChat; do not automate, inject, or hook the desktop WeChat app.
- If enabled, iMessage must use `imsg rpc`; never parse the private Messages database.

### Architecture and behavior

Implement channel adapters, durable ingress receipts, deterministic command routing, a persistent Supervisor, a local mode-`0600` Unix-socket MCP tool bridge, registered workspace boundaries, Codex Thread/Turn lifecycle control, native approval mapping, safe artifacts, natural-language terminal synthesis, and user-level launchd recovery.

Implement the exact Supervisor tool surface specified above. All thread control must validate workspace + thread ID; monitoring must additionally bind an exact confirmed-active turn ID.

Monitoring defaults to `completion-only`. Its polling loop may call only bounded App Server read operations and must invoke zero model Turns before terminal state. `interval` and `percent` reports are opt-in with explicit numeric parameters. Percent reports may use only a percentage explicitly emitted by the target. Persist cursors and fingerprints so restarts cannot duplicate reports. A terminal state must cause exactly one short Supervisor synthesis and one outbound notification.

### Verification contract

Implement the complete Core, WeChat mock, optional iMessage mock, Hub integration, and monitoring test matrix in the Chinese contract. Run build, tests, shell syntax checks, and doctor. Run real Codex and real WeChat checks only with the user's authorization and clearly separate automated evidence from user-owned identity and permission evidence.

Do not declare completion unless the repository is reproducible, contains no secret or private runtime state, passes the required checks, documents every unverified user action, preserves unrelated dirty state, and provides a final evidence-based handoff.

---

## Attribution / 署名

This architecture and deterministic implementation contract were completed with **GPT-5.6-SOL**.

本架构与确定性落地提示词由 **GPT-5.6-SOL** 完成。
