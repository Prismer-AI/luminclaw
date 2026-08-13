# Lumin 单循环 / 双循环架构

> **状态**：TypeScript 双循环已具备任务化执行骨架和基础恢复能力，但仍有协议透传、完整转录和并发隔离缺口。
> **复核日期**：2026-08-14，提交 `9f1bf56`。
> **运行时**：TypeScript 为主实现；Rust 仅部分能力/线格式对齐；Embedded 只提供 TypeScript 单循环。
> **模式**：`LUMIN_LOOP_MODE=single`（默认）或 `dual`。
> **验证**：默认 Vitest 679 passed / 58 skipped；Rust 结果见 [TEST_COVERAGE.md](../operations/TEST_COVERAGE.md)。

## 1. 模式总览

```text
single（默认）

request ──> SingleLoopAgent ──> runAgent / PrismerAgent ──> final result
              调用方等待完整执行


dual（显式启用）

request ──> DualLoopAgent.processMessage
              │
              ├─ session 无 executing/paused 任务：创建 Task，启动后台 inner loop，立即返回 taskId
              │
              └─ session 有 executing/paused 任务：消息进入 task MessageQueue，立即返回 queued=true

background inner loop
  planning LLM ──> PrismerAgent iterations ──> task completed/failed
       │                  │                         │
       ├─ plan            ├─ iteration 边界排空消息 ├─ task store/result checkpoint
       └─ 5s race timeout └─ progress/internal events└─ memory + disk metadata
```

两个模式都实现 `IAgentLoop`。关键差异是 `processMessage()` Promise 的含义：

| 模式 | Promise resolve 表示 | `AgentLoopResult` |
|------|----------------------|-------------------|
| single | agent 已结束 | 完整 text/directives/tools/usage |
| dual | 任务已创建或消息已入队 | `iterations: 0`，含 `taskId`，可能含 `queued: true` |

## 2. TypeScript 组成

### 2.1 公共抽象

`src/loop/types.ts` 定义：

```typescript
interface IAgentLoop {
  readonly mode: 'single' | 'dual';
  processMessage(input: AgentLoopInput, opts?: AgentLoopCallOpts): Promise<AgentLoopResult>;
  addArtifact(artifact: Artifact): void;
  resume(clarification: string): void;
  cancel(taskId?: string, reason?: AbortReasonValue): void;
  getTasks?(): TaskSummary[];
  getTask?(id: string): TaskView | undefined;
  loadPersistedTasks?(): Promise<void>;
  resumeTask?(taskId: string): Promise<{ taskId: string; sessionId: string }>;
  shutdown(): Promise<void>;
}
```

`getTasks`、`getTask`、`loadPersistedTasks` 和 `resumeTask` 是可选接口；single loop 不实现任务恢复。

### 2.2 双循环状态容器

`DualLoopAgent` 当前持有：

| 字段 | 作用域 | 说明 |
|------|--------|------|
| `tasks: InMemoryTaskStore` | agent 实例 | Task CRUD、active lookup、progress、TTL eviction |
| `artifacts: InMemoryArtifactStore` | agent 实例 | artifact 内存记录和 taskId 分配 |
| `messageQueue: MessageQueue` | agent 实例，按 taskId 索引 | 同 session 后续消息的迭代边界投递 |
| `sessions: SessionStore` | agent 实例，按 sessionId 索引 | 对话消息历史 |
| `taskContexts` | **per task** | `{ abortController, bus }`，取消和事件通道隔离 |
| `worldModel` | **共享** | 单个可变实例；并发 task 会覆盖 |
| `directiveRouter` | **共享** | 每次 inner loop 会重新赋值 |
| `viewStack` | **共享** | 多 task UI 状态可能串扰 |
| `memStore` | agent 实例 | FileMemoryBackend 上的跨任务共享记忆 |

AbortController/EventBus 已实现 per-task 隔离，但 WorldModel、DirectiveRouter 和 ViewStack 尚未进入 task context。这是当前并发模型最重要的边界。

## 3. Task 状态机

TypeScript `TaskStatus`：

```text
pending -> planning -> executing -> completed
   |          |            |  \
   |          |            |   -> paused -> executing
   |          |            |
   +----------+------------+----> failed

restart: pending/planning/executing/paused -> interrupted
resume endpoint: interrupted -> executing
```

要点：

- Planning 已经实现，不再是保留状态。新 task 先调用一个最多等待 5 秒的 planning LLM，再进入 executing。
- `Promise.race` 超时只停止等待，不会 abort 已发出的 planning provider 请求。
- `cancel` 没有独立 `cancelled` TaskStatus；任务转为 `failed`，error 保存结构化 reason 的字符串表达。
- `interrupted` 只在加载磁盘元数据时产生，只有 `/resume` 路径可恢复。
- `paused` 类型和 `resume(clarification)` 方法存在，但运行时没有 clarification gate 自动进入 paused；`resume()` 也只改状态，没有把 clarification 注入 session。

Rust TaskStatus 只有 6 个状态，不包含 `interrupted`，因此没有 TypeScript 的重启恢复状态。

## 4. 新任务执行流

```text
DualLoopAgent.processMessage(input, opts)
  |
  +-- getActiveForSession(sessionId)?
  |     |
  |     +-- yes: enqueue(taskId, content)
  |               publish task.message.enqueued
  |               return { taskId, queued: true, iterations: 0 }
  |
  +-- no:
        create per-task AbortController + remember EventBus
        set Session.permissionContext = { mode: 'auto' }
        create pending Task
        assign every unassigned artifact ID
        schedule initial meta + user turn disk writes
        recall `world-model` memory into new WorldModel
        publish task.created + agent.start
        fire runInnerLoop(...)
        return { taskId, iterations: 0 }

runInnerLoop
  |
  +-- pending -> planning
  |     publish task.planning
  |     planning provider.chat (5s race)
  |     parse 0..5 steps
  |     publish task.planned when non-empty
  |
  +-- planning -> executing
  |     persist status metadata
  |     add first progress checkpoint
  |
  +-- build handoff/system prompt
  +-- build inner ToolRegistry
  +-- create per-run inner EventBus + DirectiveRouter
  +-- PrismerAgent.processMessage AsyncGenerator
  |     onIterationStart:
  |       drain task MessageQueue into Session
  |       update iterations/lastActivity
  |       publish task.progress
  |
  +-- success:
  |     record completion/facts
  |     completed + result checkpoint
  |     persist memory + status
  |     drain orphan messages
  |     publish task.completed, agent.end, internal chat.final
  |
  +-- error/cancel:
        failed + persist reason
        drain orphan messages
        publish error
```

## 5. 工具面和权限

双循环 inner executor 当前注册：

- workspace plugin tools（存在时）；
- `bash`；
- `memory_store` / `memory_recall`；
- `enter_plan_mode` / `exit_plan_mode`。

它没有调用 Node 主入口的完整 `getBuiltinTools()`，因此默认双循环 inner loop 不一定包含 `read_file`、`write_file`、`edit_file`、`list_files`、`grep`、`web_fetch`、`think`；是否存在取决于 plugin。`tests/loop/dual-tool-registry.test.ts` 只验证上述显式集合。

双循环 Session 默认是 `auto` 权限模式：标记 `requiresUserInteraction()` 的工具被拒绝，以免后台执行等待无人响应的审批。Plan mode 同样拒绝这类工具。`checkPermissions()` 返回 `ask` 的 UI 闭环仍未实现，当前会先警告再继续走既有审批逻辑。

## 6. MessageQueue 和进度

### MessageQueue

- 路由键是 taskId，但入口先用 sessionId 查活跃 task。
- `getActiveForSession()` 只匹配 `executing` 和 `paused`，不匹配 `pending` / `planning`；同一 session 在首个任务 planning 阶段再次发消息，可能创建第二个 task。
- 消息在 agent 新 iteration 开始前排空并追加成 user message。
- task 完成/失败时仍在队列中的消息以 `task.message.orphaned` 发布。
- 正在进行的 provider/tool 不被 steering message 抢占。

### Progress

`task.progress` 数据：

```typescript
{
  taskId: string;
  iteration: number;
  toolsUsed: string[];
  lastActivity: number;
}
```

当前 `toolsUsed` 只复用上一份 progress，生产代码没有在工具完成时写回实际名称，因此通常为空。最终工具列表存在 result checkpoint 的 `data.toolsUsed` 和内部完成事件中。

## 7. 磁盘持久化与恢复

TypeScript 路径：

```text
{workspaceDir}/.lumin/sessions/{sessionId}/tasks/
  {taskId}.meta.json
  {taskId}.jsonl
```

Meta 保存 id/session/instruction/status/timestamps/progress/error 等，但不保存 result、checkpoint、plan 或 artifactIds。服务启动前调用 `loadPersistedTasks()`：

- 非终态 meta 注册为 `interrupted`；
- terminal meta 保留原状态并可查询，但已完成任务的最终 `result` 不会恢复；
- 内存 task store 仍由 1 小时 TTL sweep 清理终态任务。

当前 JSONL 并不是完整 transcript。`appendTurn()` 的生产调用只有：

1. task 创建时的初始 user turn；
2. `persistState()` 写入的 status turn。

assistant/tool 消息保存在 Session 内存，但没有追加到 task JSONL。因此 `resumeTask()` 虽然具有 replay 代码，实际可 replay 的通常只有原始指令；恢复语义接近“重新执行原任务”，不是从最后成功工具结果继续。

Rust 没有这套磁盘 task 持久化和 resume endpoint。

## 8. Artifact 模型

Artifact 结构包含 `id`、`url`、`mimeType`、`type`、`addedBy`、`taskId`、`addedAt` 和可选 metadata。

已实现：

- `/v1/artifacts` 创建内存记录；
- 新 task 自动领取所有未分配 artifact ID；
- `GET /v1/tasks/:id` 返回 `artifactIds`。

未实现：

- 将 artifact URL/内容加入 inner-loop prompt；
- 为 inner tools 提供 artifact lookup；
- task 运行中动态注入新 artifact；
- artifact 磁盘持久化。

## 9. 取消语义

TypeScript per-task 取消链：

```text
POST /v1/tasks/:id/cancel
  -> validate task + AbortReason
  -> DualLoopAgent.cancel(taskId, reason)
  -> taskContexts[taskId].abortController.abort(createAbortError(reason))
  -> task status failed
  -> provider fetch observes signal
  -> async tool may observe ToolContext.abortSignal
  -> unresolved tool calls receive synthetic [Aborted: <reason>] result
  -> queued messages become task.message.orphaned
```

限制：

- 同步 `execFileSync` bash 运行中无法响应 signal。
- `cancel()` 不带 taskId 且存在多个 context 时会取消全部任务。
- WebSocket `chat.cancel` 管理的是 WS handler 的 controller；DualLoopAgent 会创建自己的 controller，故双循环应使用 HTTP task cancel。

Rust 只有一个 agent 级 `cancelled: Mutex<Option<AbortReason>>`，不是 per task，并主要在 iteration 边界检查；并发任务和中途 fetch/tool abort 语义均弱于 TS。

## 10. 事件与结果交付

| 通道 | single | dual |
|------|--------|------|
| HTTP `/v1/chat` | 返回最终结果 | 返回 taskId / queued |
| HTTP task polling | 空 task list | 返回 task/result/checkpoints |
| 进程内 EventBus | 完整 agent 事件 | 完整 agent + task 事件 |
| WebSocket 网关 | text/tool/directive + 最终结果 | 先返回“task created”的 `chat.final`；`task.*` 和后台最终 `chat.final` **未透传** |
| stdout `--stream` | 输出内部事件 SSE | 取决于调用入口持有的 bus |

WebSocket 的实际线协议和内部事件清单见 [API.md](../reference/API.md)。

## 11. WorldModel 和跨任务知识

WorldModel 记录 goal、completedWork、knowledgeBase、workspace/UI 状态与 handoff notes。成功后，结构化 fact 写入 FileMemoryBackend；新 task 以 query `world-model` 召回最多 4,000 字符。

当前 `worldModel` 是 `DualLoopAgent` 上的单字段，不是 `Map<taskId, WorldModel>`。并发 task 会相互覆盖“当前”模型，`persistKnowledgeBase(taskId)` 的 taskId guard 会避免写错 task，但也可能直接跳过被覆盖 task 的知识。C6 能力测试验证三个 task/session ID 独立完成，没有覆盖此共享状态问题。

## 12. TypeScript / Rust 对齐

| 能力 | TypeScript | Rust | 备注 |
|------|:----------:|:----:|------|
| SingleLoop / DualLoop 抽象 | ✓ | ✓ | 基本结构对齐 |
| Background task | ✓ | ✓ | Rust `tokio::spawn` |
| Planning LLM | ✓ | — | Rust pending 直接 executing |
| Task `interrupted` + disk resume | ✓ | — | TS 也仅保存部分 transcript |
| MessageQueue steering | ✓ | — | TS iteration 边界 |
| Per-task cancel context | ✓ | — | Rust 是 agent 级 cancelled flag |
| Fetch/tool 中途 abort | ✓ | — | 同步 bash 除外 |
| PermissionMode / approval | ✓ | — | Rust 不应执行不可信工具 |
| DirectiveRouter / ViewStack | ✓ | — | TS 当前为共享实例字段 |
| Artifact store/assignment | ✓ | ✓ | 两侧都未完成内容注入 |
| WorldModel | ✓ | ✓ | 两侧 agent 内均为单个共享模型 |
| Memory keyword search | ✓ | ✓ | tag filter 细节不一致 |
| Multimodal provider type | 类型存在，未接入入口 | — | WS/IPC images 当前无效 |
| Telegram / Cloud IM | ✓ | stub | TS only |

所谓“parity”应理解为核心抽象和部分 wire shape 对齐，不是功能/安全语义完全等价。

## 13. Embedded 边界

`src/embedded.ts` 不使用 `IAgentLoop` 的 dual 模式，而是构造单循环 `PrismerAgent`：

- 无 Node 文件系统、workspace plugin、bash 和 FsDirectiveScanner；
- Provider、Tool、MemoryBackend 由宿主注入；
- 自动提供 plan-mode 工具；
- 每次 `processMessage()` 返回 AsyncGenerator 事件和最终 AgentResult；
- `shutdown()` 当前是 no-op。

构建命令和体积见 [PROJECT_STATUS.md](../operations/PROJECT_STATUS.md)。

## 14. 已验证范围

真实 LLM capability suite 定义了 C1、C3、C4、C5、C6、C7；没有 C2 case。它默认跳过，只有设置 `RUN_CAPABILITY_TESTS=1` 才运行。本次审计没有 LLM 凭据，因此没有重新验证 2026-04 的历史 6/6 结果。

默认本地套件覆盖 task/store/message queue/disk/cancel/resume 等结构性行为。完整命令、跳过解释和 Rust 结果见 [TEST_COVERAGE.md](../operations/TEST_COVERAGE.md)。历史设计和阶段测量位于 [`archive/plans/`](../archive/plans/)。

## 15. 后续优先级

1. WebSocket 透传 `task.*` 与后台最终结果，统一 HTTP/WS dual contract。
2. 把 WorldModel、DirectiveRouter、ViewStack 移入 per-task context。
3. 持续写入 assistant/tool transcript，并定义真正 checkpoint resume。
4. 闭环 `ask` 审批、双循环 WS cancel 和 Rust 安全门控。
5. 将 artifact 内容注入 task，并修复 progress.toolsUsed。
6. 增加上述缺口的端到端测试，而不仅是 store/schema 测试。
