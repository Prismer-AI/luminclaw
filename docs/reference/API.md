# Lumin API Reference

> **复核日期**：2026-08-14
> **适用提交**：`9f1bf56`
> **协议实现**：`src/server.ts`、`src/sse.ts`、`src/ipc.ts`、`src/index.ts`、`src/embedded.ts`

Lumin 提供 HTTP、WebSocket、stdin/stdout IPC 和 TypeScript 程序化 API。本文区分“网关实际发送的线协议”和“仅在进程内 EventBus 发布的事件”；二者目前并不完全相同。

## 启动与模式

```bash
npm run build
node dist/cli.js serve --port 3001

# 或开发模式
npm run dev -- serve --port 3001
```

默认模式为 `single`。设置 `LUMIN_LOOP_MODE=dual` 后，`processMessage()` 在创建任务后立即返回，最终结果需要从任务查询接口获取；参见[双循环语义](#双循环语义)。

| 模式 | `/v1/chat` 完成时机 | 最终结果 |
|------|---------------------|----------|
| `single` | agent 执行完成后返回 | HTTP/WS 的 `response` / `chat.final` |
| `dual` | 任务创建或消息入队后立即返回 | `GET /v1/tasks/:id` 轮询；内部 EventBus 也会发布完成事件 |

网关当前没有认证中间件，所有 JSON 响应带 `Access-Control-Allow-Origin: *`。部署到非可信网络前必须由上游代理提供鉴权、来源限制和限流。

## HTTP API

### `GET /`、`GET /health`

两个路径行为相同。健康状态同时检查 API key 和 workspace plugin path：

```json
{
  "status": "ok",
  "version": "0.3.1",
  "runtime": "lumin",
  "loopMode": "single",
  "uptime": 123.45
}
```

当 API key 缺失或 plugin path 不存在时返回 HTTP 503：

```json
{
  "status": "degraded",
  "version": "0.3.1",
  "runtime": "lumin",
  "loopMode": "single",
  "uptime": 123.45,
  "checks": {
    "apiKey": "missing",
    "plugin": "not found: "
  }
}
```

`PRISMER_PLUGIN_PATH` 默认是空字符串，因此“不使用插件”的默认安装也会报告 `degraded`。这是当前实现语义，不代表 Node 进程不可用。

### `GET /v1/tools`

返回当前注册且通过 module filter 的 OpenAI function-tool specs：

```json
{
  "tools": [
    {
      "type": "function",
      "function": {
        "name": "read_file",
        "description": "Read a text file...",
        "parameters": { "type": "object", "properties": {} }
      }
    }
  ],
  "count": 13
}
```

具体数量取决于模板、workspace plugin 和 `PRISMER_ENABLED_MODULES`，不要依赖固定值。

### `POST /v1/chat`

请求体：

```json
{
  "content": "List files in the workspace",
  "sessionId": "optional-session-id",
  "config": {
    "model": "gpt-4o",
    "baseUrl": "https://api.openai.com/v1",
    "apiKey": "optional-request-key",
    "agentId": "researcher",
    "workspaceId": "optional-workspace",
    "tools": ["read_file", "list_files"],
    "maxIterations": 20,
    "temperature": 0.2
  }
}
```

`content` 必须是非空 truthy 字符串。HTTP handler 只做 JSON 解析和该字段检查，`config` 随后被类型转换，不经过 `InputMessageSchema` 的完整运行时校验。

单循环成功响应：

```json
{
  "status": "success",
  "response": "...",
  "thinking": "...",
  "directives": [],
  "toolsUsed": ["list_files"],
  "usage": { "promptTokens": 120, "completionTokens": 40 },
  "sessionId": "session-123",
  "iterations": 2,
  "loopMode": "single",
  "events": 8
}
```

`thinking`、`usage`、`taskId` 和 `queued` 可能被 JSON 序列化省略。`events` 是本次 HTTP 调用返回前由临时 EventBus 收集到的事件数量，不是事件内容。

双循环创建任务的响应：

```json
{
  "status": "success",
  "response": "Task 5a... created and executing.",
  "directives": [],
  "toolsUsed": [],
  "sessionId": "session-123",
  "iterations": 0,
  "taskId": "5a...",
  "loopMode": "dual",
  "events": 2
}
```

若同一 `sessionId` 已有 `executing` 或 `paused` 任务，新消息进入该任务的 MessageQueue：

```json
{
  "status": "success",
  "response": "Message queued for task 5a....",
  "directives": [],
  "toolsUsed": [],
  "sessionId": "session-123",
  "iterations": 0,
  "taskId": "5a...",
  "queued": true,
  "loopMode": "dual",
  "events": 1
}
```

消息在下一次 agent iteration 的 `onIterationStart` 边界注入，不会打断正在执行的 LLM/tool 调用。

当前 `getActiveForSession()` 不把 `pending` 或 `planning` 视为活跃状态。因此第一项任务仍在 planning 时，同一 session 的第二条请求可能创建另一个任务，而不是进入 MessageQueue。这是现有竞态边界，不应依赖“每个 session 始终只有一个任务”。

错误行为：

- 请求体读取失败、超过 10 MB 或 JSON/`content` 无效：HTTP 400。
- handler 未捕获异常：HTTP 500，body 为 `{"error":"Internal server error"}`。
- 单循环内部 agent 错误会被 `runAgent()` 转换为空的 `onResult`，当前仍可能表现为 HTTP 200 + 空响应，而不是 5xx。

### `POST /v1/artifacts`

创建一个内存 artifact：

```json
{
  "url": "https://cdn.example.com/chart.png",
  "mimeType": "image/png",
  "type": "image"
}
```

`url` 和 `mimeType` 必填；`type` 可为 `image`、`file`、`url`，省略时按 MIME 推断。

```json
{
  "artifactId": "f3...",
  "type": "image",
  "mimeType": "image/png"
}
```

当前边界：单循环只保存 artifact；双循环会在创建任务时把未分配 artifact 的 ID 绑定到任务，但 inner loop 尚未把 URL/内容注入 prompt 或工具上下文。

### `GET /v1/tasks`

返回 loop 已知的任务列表。单循环没有任务模型，因此返回空数组。

```json
{
  "tasks": [
    {
      "id": "task-id",
      "sessionId": "session-123",
      "instruction": "Write a survey",
      "status": "executing",
      "createdAt": 1786640000000,
      "updatedAt": 1786640001000
    }
  ],
  "count": 1
}
```

列表项只包含摘要字段，不包含 `checkpoints`、`artifactIds`、`plan` 或 `progress`。

### `GET /v1/tasks/:id`

返回完整任务视图：

```json
{
  "id": "task-id",
  "sessionId": "session-123",
  "instruction": "Write a survey",
  "status": "completed",
  "artifactIds": [],
  "checkpoints": [],
  "progress": {
    "iterations": 3,
    "toolsUsed": [],
    "lastActivity": 1786640003000
  },
  "result": "...",
  "createdAt": 1786640000000,
  "updatedAt": 1786640004000
}
```

未知 ID 返回 HTTP 404。当前 `progress.toolsUsed` 生产路径不会随真实工具调用更新，通常仍为空；最终使用过的工具可从 result checkpoint 的 `data.toolsUsed` 读取。

### `POST /v1/tasks/:id/cancel`

取消 `planning`、`executing` 或 `paused` 任务。可选请求体：

```json
{ "reason": "user_explicit_cancel" }
```

合法 reason：

| 值 | 含义 |
|----|------|
| `user_interrupted` | 用户中断连接或交互 |
| `user_explicit_cancel` | 显式取消；省略请求体时的默认值 |
| `timeout` | 超时 |
| `sibling_error` | 关联任务失败 |
| `server_shutdown` | 服务关闭 |

成功响应：

```json
{
  "status": "cancelled",
  "taskId": "task-id",
  "reason": "user_explicit_cancel"
}
```

响应中的 `status: cancelled` 是操作结果；TaskStatus 没有 `cancelled` 枚举，存储中的任务会转为 `failed`，`error` 形如 `cancelled: user_explicit_cancel`。

- reason 无效或 JSON 无效：HTTP 400。
- 任务不存在：HTTP 404。
- 任务已终态或 `interrupted`：HTTP 409。

LLM fetch 和支持 AbortSignal 的异步工具可中止。内置 bash 使用同步 `execFileSync`，执行中不能被 signal 抢占，只能等待命令返回或自身超时。

### `POST /v1/tasks/:id/resume`

仅双循环支持，且任务必须处于 `interrupted`。服务启动时会扫描：

```text
{workspaceDir}/.lumin/sessions/{sessionId}/tasks/
  {taskId}.meta.json
  {taskId}.jsonl
```

成功响应：

```json
{
  "status": "resumed",
  "taskId": "task-id",
  "sessionId": "session-123"
}
```

- 当前模式无 `resumeTask()`：HTTP 405。
- 任务不存在：HTTP 404。
- 状态不是 `interrupted`：HTTP 409。

当前持久化限制：JSONL 只写初始 user turn 和状态变更，没有持续写 assistant/tool 中间轮次。因此 resume 会从现有初始内容重新执行，而不是从最后一个完整 LLM/tool checkpoint 继续。

Meta 同样不保存 `result`、checkpoint、plan 或 artifact 绑定。服务重启后恢复到内存的 completed task 虽保留 `completed` 状态，但 `GET /v1/tasks/:id` 无法返回原最终文本。

### `OPTIONS *`

所有路径接受 CORS preflight，返回 204，允许 `GET, POST, OPTIONS` 和 `Content-Type, Authorization`。

## WebSocket API

连接：

```text
ws://<host>:<port>/v1/stream
```

服务端每 30 秒发送 WebSocket ping frame，连续三次未看到 pong 后断开连接。

### Client → Server

#### `chat.send`

```json
{
  "type": "chat.send",
  "content": "Explain this image",
  "sessionId": "optional-session-id",
  "images": [
    { "url": "https://cdn.example.com/a.png", "mimeType": "image/png" }
  ],
  "config": {
    "model": "gpt-4o",
    "agentId": "researcher"
  }
}
```

`images` 会被 WebSocket handler 接收并传入 loop input，但当前 `runAgent()` 和 dual inner loop 都没有把它转换为 provider `ContentBlock[]`；因此该字段目前不会影响模型输入。

#### `chat.cancel`

```json
{ "type": "chat.cancel" }
```

单循环中会 abort 当前 WebSocket 请求并返回 `chat.cancelled`。双循环的任务使用自己按 taskId 创建的 AbortController，而且 `processMessage()` 会立即返回并清除 WS 侧 controller；要可靠取消双循环任务，应调用 HTTP `POST /v1/tasks/:id/cancel`。

#### `tool.approve`

```json
{
  "type": "tool.approve",
  "toolId": "call-1",
  "approved": true
}
```

网关会查找 `globalThis.__luminApprovalCallback`。当前服务器初始化没有把 active `PrismerAgent.resolveApproval()` 注册到该全局回调，所以默认服务中该消息不会解除 agent 的审批等待；审批最终按 `APPROVAL_TIMEOUT_MS` 超时拒绝。

#### `ping`

```json
{ "type": "ping" }
```

服务端回复带时间戳的 `pong`。

### Server → Client：实际线协议

| 类型 | 关键字段 | 说明 |
|------|----------|------|
| `connected` | `sessionId`, `version`, `runtime` | upgrade 成功后立即发送 |
| `lifecycle.start` | `sessionId` | 内部 `agent.start` 的网关映射 |
| `text.delta` | `delta` | 文本流片段 |
| `tool.start` | `tool`, `toolId?`, `args?` | 工具开始 |
| `tool.end` | `tool`, `toolId?`, `result` | 工具结束；result 已截断 |
| `directive` | `directive` | UI directive |
| `tool.approval_required` | `tool`, `toolId`, `args`, `reason` | 请求批准 |
| `tool.approval_response` | `toolId`, `approved`, `reason?` | 审批结果/超时 |
| `error` | `message` | JSON、请求或 agent 错误 |
| `chat.cancelled` | `sessionId` | WS controller 已触发 abort |
| `chat.final` | `content`, `thinking?`, `directives`, `toolsUsed`, `usage?`, `sessionId`, `iterations` | `processMessage()` Promise 返回后发送 |
| `pong` | `timestamp` | 应用层 ping 响应 |

示例：

```json
{
  "type": "tool.start",
  "tool": "read_file",
  "toolId": "call-1",
  "args": { "path": "README.md" }
}
```

```json
{
  "type": "chat.final",
  "content": "Done",
  "directives": [],
  "toolsUsed": ["read_file"],
  "sessionId": "ws-a1b2",
  "iterations": 2
}
```

### 进程内事件与网关缺口

`AgentEventSchema` 还定义并由运行时发布以下事件，但 `handleWebSocket()` 当前没有 case 转发它们：

- `thinking.delta`
- `iteration.start`
- `tool.progress`
- `task.created`
- `task.message.enqueued`
- `task.message.orphaned`
- `task.progress`
- `task.planning`
- `task.planned`
- `task.completed`
- `memory.accessed`
- `subagent.start` / `subagent.end`
- `compaction`
- `heartbeat`
- 内部 EventBus 的 `chat.final`

这意味着双循环 WebSocket 的当前实际顺序是：

```text
client chat.send
server lifecycle.start
server chat.final  # 内容是“Task <id> created and executing.”
...后台可能继续发送 text/tool/directive...
...不会通过 WS 发送 task.completed 或后台最终 chat.final...
```

客户端应从创建响应的任务 ID（HTTP 更直接）开始轮询 `GET /v1/tasks/:id`。在网关补齐事件透传前，不要依赖文档归档中曾描述的 `task.*` WebSocket 流。

## IPC Protocol

无 CLI 子命令时，`lumin` 从 stdin 读取单个 JSON 对象。输入由 Zod 校验：

```json
{
  "type": "message",
  "content": "hello",
  "sessionId": "sess-1",
  "config": {
    "model": "gpt-4o",
    "maxIterations": 20
  }
}
```

`type` 可为 `message`、`health`、`shutdown`。Schema 也接受 `images`，但如上所述，当前 agent 构造未消费该字段。

输出由 marker 包裹：

```text
---LUMIN_OUTPUT_START---
{"status":"success","response":"Hello","sessionId":"sess-1","iterations":1}
---LUMIN_OUTPUT_END---
```

`OutputMessage` 字段：

| 字段 | 类型 | 说明 |
|------|------|------|
| `status` | `success \| error \| health_ok` | 状态 |
| `response` | `string?` | 最终文本 |
| `thinking` | `string?` | reasoning 文本 |
| `directives` | `Directive[]?` | 指令 |
| `toolsUsed` | `string[]?` | 工具名称 |
| `usage` | `{promptTokens, completionTokens}?` | token 用量；没有 `totalTokens` 字段 |
| `sessionId` | `string?` | session |
| `iterations` | `number?` | loop 次数 |
| `error` | `string?` | 错误 |

`--stream` 会额外通过 stdout 输出 SSE 格式的内部 EventBus 事件；最终 marker 输出仍存在。

## Programmatic API

### `runAgent()`

`runAgent()` 的返回类型是 `Promise<void>`。CLI 模式写 IPC 输出；库调用若要取得结果，应提供 `onResult`：

```typescript
import { EventBus, runAgent } from '@prismer/agent-core';

const bus = new EventBus();
const unsubscribe = bus.subscribe((event) => {
  console.log(event.type, event.data);
});

await runAgent(
  {
    type: 'message',
    content: 'List the workspace files',
    sessionId: 'example-session',
  },
  {
    bus,
    onResult(result, sessionId) {
      console.log(sessionId, result.text, result.toolsUsed);
    },
  },
);

unsubscribe();
```

`EventBus.subscribe()` 只接收一个 handler；不存在 `subscribe('*', handler)` 重载。

### Loop factory

```typescript
import { createAgentLoop } from '@prismer/agent-core';

const loop = createAgentLoop('single');
const result = await loop.processMessage({ content: 'Hello' });
console.log(result.text);
await loop.shutdown();
```

双循环时返回的 `result.taskId` 用于调用 `loop.getTask?.(id)` 或服务端任务查询接口。

### Memory

Node 文件后端需要显式构造：

```typescript
import { FileMemoryBackend, MemoryStore } from '@prismer/agent-core';

const memory = new MemoryStore(new FileMemoryBackend('./workspace'));
await memory.store('project-language: TypeScript', ['project']);
console.log(await memory.recall('project-language'));
```

不要把路径字符串直接传给 `MemoryStore`。`FileMemoryBackend` 当前从包根导出，不从 `@prismer/agent-core/memory` 子路径导出。

### Embedded runtime

```typescript
import {
  OpenAICompatibleProvider,
  createAgentRuntime,
} from '@prismer/agent-core/embedded';

const provider = new OpenAICompatibleProvider({
  baseUrl: 'https://api.example.com/v1',
  apiKey: 'key',
  defaultModel: 'model-id',
});

const runtime = createAgentRuntime({
  provider,
  systemPrompt: 'You are a helpful assistant.',
  tools: [],
});

const events = runtime.processMessage('Hello', 'embed-session');
let next = await events.next();
while (!next.done) {
  console.log(next.value.type);
  next = await events.next();
}
console.log(next.value.text);

await runtime.shutdown();
```

Embedded runtime 不读取 `process.env`、workspace 文档或插件，不注册 bash；它始终注册 `enter_plan_mode` / `exit_plan_mode`，只有注入 MemoryBackend 时才注册 memory tools。

## Package subpath exports

`package.json` 当前声明：

| 子路径 | 主要用途 |
|--------|----------|
| `@prismer/agent-core` | 汇总公共 API |
| `/agent` | `PrismerAgent` |
| `/provider` | provider 类型与实现 |
| `/tools` | ToolRegistry / Tool 接口 |
| `/tools/builtins` | Node 内置工具 |
| `/session` | session |
| `/memory` | MemoryStore 和 backend 接口，不含 FileMemoryBackend |
| `/hooks`、`/compaction`、`/schemas`、`/sse`、`/directives` | 对应模块 |
| `/server`、`/log`、`/config` | Node 服务、日志、配置 |
| `/embedded` | 无 Node 依赖的嵌入式 ESM 入口 |

IIFE bundle `dist/luminclaw-core.js` 不是一个单独 npm subpath；它由 `npm run build:embedded` 生成并通过全局 `LuminClaw` 使用。
