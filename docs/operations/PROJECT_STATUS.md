# Lumin 工程状态审计

> **审计日期**：2026-08-14
> **审计提交**：`9f1bf56be0d29322191867a2b8f7bdc6c361e166`
> **工作分支**：`OOXXXXOO/lumin`（独立 worktree）
> **包标识**：`@prismer/agent-core@0.3.1`

## 结论摘要

工程已经形成三个可运行交付面：Node/TypeScript 主运行时、部分能力对齐的 Rust 运行时，以及面向 JavaScriptCore/Hermes/Electron 的单文件嵌入式运行时。TypeScript 类型检查、默认 Vitest 套件和嵌入式构建均可通过；Rust 核心测试稳定，但默认全量命令包含一个环境敏感的网络错误断言。

当前最主要的问题不是“功能完全缺失”，而是若干对外声明超过了实现边界：双循环的后台任务事件没有从 WebSocket 网关透传；磁盘“转录”没有持久化中间 assistant/tool 轮次；并发任务仍共享 WorldModel 和指令路由状态；记忆模块的 TS/Rust tag filtering 不一致。旧文档此前把这些能力描述成完整实现，本次已按源码收紧表述。

## 工程基线

| 项目 | 当前状态 | 依据 |
|------|----------|------|
| 版本 | `0.3.1` | `package.json`、`src/version.ts` |
| Node 要求 | `>=20` | `package.json#engines` |
| 生产依赖 | 仅直接依赖 `zod`；锁定版本为 `3.25.76` | `package.json`、`package-lock.json` |
| 默认执行模式 | `single`；`LUMIN_LOOP_MODE=dual` 显式启用双循环 | `src/config.ts`、`src/loop/factory.ts` |
| TypeScript 源码 | 54 个受版本控制文件，约 9,840 行 | `git ls-files src`、`wc -l` |
| Rust 源码 | `lumin-core` + `lumin-server`，约 14,213 行 Rust | `rust/Cargo.toml`、`wc -l` |
| 测试代码 | 78 个受版本控制文件，约 14,120 行 TS/MJS | `git ls-files tests`、`wc -l` |
| CI / 变更日志 | 仓库内未发现 `.github/workflows/` 或 `CHANGELOG.md` | 文件盘点 |

根目录 `ROADMAP.md` 已将一组能力标为 `v0.4.0 DONE`，但包版本和运行时版本仍为 `0.3.1`。因此当前应把“源码能力”和“已发布版本”视为两个概念；发布前需要统一版本、变更日志和打包说明。

## 当前架构

### TypeScript 主运行时

- `src/agent.ts`：AsyncGenerator 形式的核心 agent loop、工具分区执行、hook、权限、审批、压缩、取消和子 agent 委托。
- `src/loop/single.ts`：同步请求/响应适配器，默认模式。
- `src/loop/dual.ts`：任务化后台执行、消息队列、状态机、轮询、取消、重启后注册和恢复。
- `src/server.ts`：无第三方服务器框架的 HTTP/WebSocket 网关。
- `src/index.ts`：Node 运行时初始化、内置/插件工具、动态 prompt、`runAgent()` 和公共导出。

### Rust 运行时

`rust/crates/lumin-core` 覆盖 provider、agent、工具、session、memory、task 和 loop 基础抽象，`lumin-server` 提供服务端。Rust 并不是 TypeScript 的完整镜像：磁盘任务恢复、消息队列、TS 级中途取消、PermissionMode、指令路由和平台 channel 均未完整对齐。详见 [DUAL_LOOP_ARCHITECTURE.md](../architecture/DUAL_LOOP_ARCHITECTURE.md)。

### 嵌入式运行时

`src/embedded.ts` 暴露 `createAgentRuntime()`，仅支持单循环，通过依赖注入接收 Provider、Tool 和可选 MemoryBackend，不加载文件系统模板、插件或 bash。`npm run build:embedded` 生成全局名为 `LuminClaw` 的 IIFE bundle。

本次实测产物：

| 指标 | 结果 |
|------|------|
| Bundle | `dist/luminclaw-core.js` |
| 原始大小 | 105,955 bytes |
| gzip 大小 | 29,241 bytes |
| SHA-256 | `bb6721c8c9528c2f5d1b9fef7f8ce75b9583e5ec5cc57ba8e48e19ff89dd541a` |

## 验证快照

以下结果均在本审计提交上通过 `npm ci` 后获得：

| 命令 | 结果 |
|------|------|
| `npm run typecheck` | 通过，0 个 TypeScript 错误 |
| `npm test -- --reporter=dot` | 65 个文件：51 通过、14 跳过；737 个测试：679 通过、58 跳过 |
| `npm run build:embedded` | 通过；产物大小见上表 |
| `cargo test --workspace` | 582 个 core 单测先通过；随后 `web_fetch_returns_error_for_unreachable_url` 失败，原因是当前网络栈对 `127.0.0.1:1` 的返回未以测试预期的 `Error:` 开头 |
| `cargo test --workspace -- --skip web_fetch_returns_error_for_unreachable_url` | 618 通过、1 ignored、1 filtered，0 失败 |
| `npm audit --omit=dev` | 0 个生产依赖漏洞 |
| `npm audit` | 7 个开发依赖告警：1 low、5 high、1 critical；涉及 esbuild、nanoid、picomatch、postcss、vite、vitest、ws |

58 个 Vitest 跳过项主要来自真实 LLM、能力测试开关和平台条件。没有设置 LLM 凭据时，`describeReal` 自动跳过；能力套件还需要 `RUN_CAPABILITY_TESTS=1`。因此“679 通过”是默认离线/本地基线，不等价于重新验证历史的真实 LLM 能力结论。详见 [TEST_COVERAGE.md](./TEST_COVERAGE.md)。

## 已确认能力

- 单循环：OpenAI-compatible provider、流式 token、工具调用、工具安全分区、session、hook、memory、compaction、技能加载和子 agent 委托。
- 双循环：同 session 活跃任务路由、迭代边界消息注入、任务查询、结构化取消、结果轮询、终态淘汰和基础磁盘元数据。
- 网关：HTTP chat/tools/artifacts/tasks，WebSocket chat/approval/cancel，stdin/stdout IPC。
- 可嵌入：无 `node:*` 依赖的 IIFE，注入 Provider/Tool/MemoryBackend，自动注册 plan-mode 工具。
- Rust：核心 loop/provider/tools/memory/task 结构和部分 HTTP/WS schema 对齐。

## 风险与缺口

### 高优先级

1. **双循环 WebSocket 结果链不完整。** `DualLoopAgent` 会在 EventBus 发布 `task.created`、`task.progress`、`task.completed` 和后台 `chat.final`，但 `src/server.ts` 的 WebSocket switch 没有转发这些事件。WebSocket 调用在任务创建后先收到一条“任务已创建”的 `chat.final`，后台最终结果需要改用 `GET /v1/tasks/:id` 轮询。现行线协议以 [API.md](../reference/API.md) 为准。

2. **磁盘恢复不是完整 checkpoint/resume。** `src/loop/dual.ts` 只把初始 user turn 和 status turn 传给 `appendTurn()`；assistant/tool 中间轮次只进入内存 Session，没有写入 JSONL。`resumeTask()` 因而不能从“最后持久化轮次”续跑，而是以可用的初始内容重新执行原任务。Meta 也不保存 result/checkpoint/plan/artifactIds，重启后恢复的 completed task 没有原最终文本。

3. **并发任务共享部分可变状态。** AbortController 和 EventBus 已按 `taskId` 存在 `taskContexts` 中，但 `worldModel`、`directiveRouter` 和 `viewStack` 仍是 `DualLoopAgent` 实例字段。三个并发任务测试 C6 只验证 task/session 绑定，不验证知识、指令或 UI 状态隔离。

4. **任务路由存在 planning 窗口竞态。** `InMemoryTaskStore.getActiveForSession()` 只匹配 `executing` / `paused`，不匹配 `pending` / `planning`。第一项任务还在 planning 时，同 session 的第二条消息可能创建另一个任务，而不是入队。

5. **审批/权限的交互链尚未闭环。** `Tool.checkPermissions()` 返回 `ask` 时，`src/agent.ts` 当前记录警告后继续执行；只有另外命中 `needsApproval()` 的敏感工具才会等待审批。与此同时，`src/server.ts` 接收 WebSocket `tool.approve` 时查找一个未被当前 agent 注册的全局 callback，默认网关无法把响应送到 `resolveApproval()`，最终会超时拒绝。

6. **Rust 不适合不可信工具执行。** Rust 尚无 TypeScript 的 PermissionMode/审批门控；其取消也只能在迭代边界生效。双循环 Rust 服务不应直接执行不可信命令。

### 中优先级

7. **Artifact 目前只完成存储和任务绑定。** `/v1/artifacts` 创建记录，双循环创建任务时分配 `artifactIds`，但 inner-loop prompt 和工具上下文没有读取这些 artifact 内容。

8. **入口接受 images 但 agent 未消费。** WebSocket/IPC schema 会接收并传递 `images`，但 `runAgent()` 和双循环 inner loop 没有把它们放进 provider messages；当前多模态字段对执行结果无效。

9. **任务进度的 `toolsUsed` 不会随实际工具执行更新。** `onIterationStart` 只把上一份 `progress.toolsUsed` 原样写回；当前生产路径没有在工具完成后更新此字段。

10. **同步 bash 无法中途取消。** TypeScript 内置 bash 使用 `execFileSync`；AbortSignal 只能在调用前后检查，命令运行中依赖超时结束。

11. **Memory tag 能力不对齐。** TypeScript FileMemoryBackend 保存 tag 但忽略 `search(..., {tags})`；Rust 实现 tag 过滤，却仍在 `capabilities()` 返回 `tag_filtering: false`。

12. **默认健康检查会把可选项当成降级。** 没有 API key 或 plugin path 不存在时 `/health` 返回 503；默认 plugin path 为空，因此未配置插件的独立安装会显示 `degraded`。

13. **构建脚本依赖未直接声明的 esbuild。** `scripts/build-embedded.sh` 调用 `npx esbuild`，但 `package.json` 没有直接列出 esbuild；当前依赖树仅因 Vitest/Vite 间接安装它。

### 文档和发布一致性

- 未建立 CI，真实 LLM 和 capability 测试没有持续运行证据。
- 未生成覆盖率百分比，不能从测试数量推导语句/分支覆盖率。

本次文档重整已同步修正根 README 的 Memory 示例，重写 `CLAUDE.md`，并新增仓库级 `AGENTS.md`；这些入口统一指向 [文档中心](../README.md)，不再复制易漂移的完整协议与测试数字。

## 建议顺序

1. 修复 WebSocket 对双循环 `task.*` 和最终结果的透传，并增加端到端网关测试。
2. 将 WorldModel、DirectiveRouter、ViewStack 改为 per-task context，并扩展 C6 验证真实隔离。
3. 在 agent/session 变化时追加完整 assistant/tool transcript，定义“继续执行”而非“重新执行”的恢复语义。
4. 闭环 `ask` 权限分支，并把 Rust 审批门控列为对外启用双循环前置条件。
5. 补齐 artifact 注入和 progress.toolsUsed 更新。
6. 统一版本/ROADMAP/CHANGELOG，直接声明 esbuild，并升级存在审计告警的开发依赖。
7. 建立最小 CI：typecheck、默认 Vitest、Rust 无网络测试、嵌入式 smoke；真实 LLM/capability 作为受控 nightly job。
