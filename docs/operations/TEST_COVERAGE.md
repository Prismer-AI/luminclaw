# Lumin 测试与验证状态

> **运行日期**：2026-08-14
> **提交**：`9f1bf56`
> **环境**：macOS / Node `>=20` / Vitest `3.2.4` / Cargo workspace
> **说明**：本文记录可复现的运行快照，不用测试数量替代 coverage 百分比。

## 1. 总览

| 验证项 | 发现 | 通过 | 跳过/忽略 | 失败 | 结论 |
|--------|------|------|-----------|------|------|
| TypeScript typecheck | 1 command | 1 | 0 | 0 | 通过 |
| Vitest 默认全仓 | 65 files / 737 tests | 51 files / 679 tests | 14 files / 58 tests | 0 | 默认本地基线通过 |
| Embedded bundle build | 1 | 1 | 0 | 0 | 通过 |
| Rust 默认 workspace | 至少 604 tests 执行到失败点 | 603 | 1 ignored | 1 | 有环境敏感失败 |
| Rust 过滤已知失败后 | 620 discovered | 618 | 1 ignored + 1 filtered | 0 | 其余通过 |
| npm production audit | 1 | 1 | 0 | 0 | 0 vulnerabilities |
| npm full audit | 7 findings | — | — | 7 findings | 开发依赖需升级 |

“默认本地基线通过”不包含 58 个跳过测试，尤其不代表真实 LLM、跨运行时服务或 capability claims 已在本次审计中重新验证。

## 2. TypeScript 验证

### 安装与类型检查

```bash
npm ci
npm run typecheck
```

结果：`tsc --noEmit` 退出码 0。

### 默认 Vitest

```bash
npm test -- --reporter=dot
```

结果：

```text
Test Files  51 passed | 14 skipped (65)
Tests       679 passed | 58 skipped (737)
Duration    10.68s
```

仓库当前有 78 个受版本控制的 `tests/` 文件；其中包括 helper、fixture、JSON、shell 和 standalone benchmark，并非每个文件都是 Vitest suite。因此 Git 文件数量和 Vitest 的 65 个 test files 不应直接比较。

### 主要覆盖面

| 领域 | 代表性测试 |
|------|------------|
| Agent loop / AsyncGenerator / recovery | `agent.test.ts`、`agent-v2.test.ts`、`generator.test.ts` |
| Abort / permission / approval | `abort*.test.ts`、`agent-abort.test.ts`、`permissions.test.ts`、`approval.test.ts` |
| Tool registry / builtins / partition | `tools-*.test.ts`、`builtins.test.ts`、`streaming-executor.test.ts` |
| Provider / SSE streaming | `provider*.test.ts`、`sse.test.ts` |
| Session / IPC / config / prompt | `session.test.ts`、`ipc.test.ts`、`config.test.ts`、`prompt.test.ts` |
| Memory / compaction | `memory.test.ts`、`microcompact.test.ts`、`compaction.test.ts` |
| Dual loop / task / persistence | `dual-loop.test.ts`、`loop/*.test.ts`、`task/*.test.ts` |
| Artifact / WorldModel / directives | `artifacts.test.ts`、`world-model/*.test.ts`、`directive*.test.ts` |
| Embedded | `embedded-bundle-smoke.test.ts`、`embedded-runtime.test.ts` |
| Cross-runtime / capability / real LLM | `sync-parity.test.ts`、`capability/dual-loop-capabilities.test.ts`、`llm-integration.test.ts` |

## 3. 跳过策略

### `describeReal`

`tests/helpers/real-llm.ts` 在以下任一条件满足时启用真实 LLM suite：

- `OPENAI_API_KEY` 非空；
- 仓库根存在 `.env.test`。

否则 `describeReal` 等于 `describe.skip`。dual routing、persistence、cancel、knowledge、multi-task、resume、embedded runtime 等测试使用这一机制。

### Gateway reachability

`llm-integration.test.ts`、`loop-integration.test.ts`、`locomo-benchmark.test.ts` 和 `memory-recall-benchmark.test.ts` 会探测 gateway；不可达时使用 `describe.skipIf`。

部分测试仍带历史默认地址 `http://34.60.178.0:3000/v1`。在没有显式环境变量时依赖该地址既不适合 CI，也可能造成非预期外部网络访问。

### Capability flag

```bash
RUN_CAPABILITY_TESTS=1 \
OPENAI_API_KEY=... \
OPENAI_API_BASE_URL=... \
AGENT_DEFAULT_MODEL=... \
npx vitest run tests/capability/
```

该文件定义 6 个 case：C1、C3、C4、C5、C6、C7；没有 C2 case。历史文档称 “C1–C7” 容易让人误认为有 7 个自动化测试。

### 显式 skip

仓库还包含为历史缺口或被其他 suite 替代而显式跳过的 case，例如：

- `agent.test.ts` 的 `iteration.start`、`thinking.delta`、`tool.progress`、`memory.accessed` 分组；
- `dual-loop.test.ts` 的旧 cancel case；
- `loop/dual-multi-task.test.ts` 的 termination drain case。

这些 skip 应定期清理或链接到唯一替代测试，避免测试总数虚高。

## 4. 真实 LLM 与跨运行时

### 通用真实 LLM

```bash
OPENAI_API_KEY=... \
OPENAI_API_BASE_URL=https://provider.example/v1 \
AGENT_DEFAULT_MODEL=model-id \
npx vitest run tests/llm-integration.test.ts tests/loop-integration.test.ts
```

### TS / Rust sync parity

```bash
npm run build
cargo build --workspace --manifest-path rust/Cargo.toml

OPENAI_API_KEY=... \
OPENAI_API_BASE_URL=... \
AGENT_DEFAULT_MODEL=... \
npx vitest run tests/sync-parity.test.ts
```

该 suite 会启动两个服务，验证 HTTP、tool、session、memory、dual quick-return、WS 和并发的结构行为。它不能证明两侧高级安全/恢复语义等价；能力差异见 [DUAL_LOOP_ARCHITECTURE.md](../architecture/DUAL_LOOP_ARCHITECTURE.md)。

### Standalone stress / benchmark

这些脚本不属于默认 Vitest 737 tests：

```bash
node tests/benchmark/dual-loop-stress.mjs
node tests/benchmark/runtime-compare.mjs
node tests/benchmark/e2e-benchmark.mjs
node tests/benchmark/three-way-compare.mjs
```

它们依赖可用 LLM gateway 和已构建服务。本次审计未运行。

## 5. Embedded 验证

```bash
npm run build:embedded
```

结果：

```text
dist/luminclaw-core.js      105955 bytes
gzip                        29241 bytes
sha256                      bb6721c8c9528c2f5d1b9fef7f8ce75b9583e5ec5cc57ba8e48e19ff89dd541a
```

默认 Vitest 中的 bundle smoke 检查 bundle/global/Node import/size；`embedded-runtime.test.ts` 的 3 个真实 LLM case 在无凭据时跳过。

构建脚本通过 `npx esbuild` 工作，但 esbuild 目前不是直接 devDependency，而是 Vitest/Vite 的传递依赖。这会降低构建的依赖稳定性。

## 6. Rust 验证

### 默认命令

```bash
cd rust
cargo test --workspace
```

运行过程：

1. `lumin_core` library：582 passed。
2. `tests/abort.rs`：2 passed。
3. `tests/builtins_integration.rs`：19 passed、1 ignored、1 failed。
4. Cargo 在失败后停止，未继续运行后续 integration/tool-registration binaries。

失败 case：

```text
web_fetch_returns_error_for_unreachable_url
assertion failed: result.starts_with("Error:")
```

测试请求 `http://127.0.0.1:1/unreachable` 并假定 reqwest 一定返回连接错误。在本机网络栈/代理行为下返回值不满足该前缀，因此这是环境敏感断言；并非 core 582 个单元测试回归。

### 过滤已知断言

```bash
cargo test --workspace -- --skip web_fetch_returns_error_for_unreachable_url
```

结果：

```text
582  lumin_core library passed
2    abort integration passed
19   builtins integration passed
8    integration passed
7    tool registration passed
1    external httpbin case ignored
1    unreachable-url case filtered
618  total passed, 0 failed
```

建议把不可达测试改为受控本地 TCP server，或断言“不返回成功业务 body”而不是绑定 reqwest 的具体字符串。

## 7. 安全审计快照

```bash
npm audit --omit=dev
```

结果：0 vulnerabilities。

```bash
npm audit
```

结果：7 个开发依赖告警（1 low、5 high、1 critical），涉及：

- esbuild `0.27.3`；
- nanoid；
- picomatch；
- postcss；
- vite `7.3.1`；
- vitest `3.2.4`；
- ws `8.20.0`。

这些告警主要影响开发 server/UI/构建工具，不在 `npm audit --omit=dev` 的生产依赖面，但应在后续依赖升级中处理。审计结果具有时间性，应以重新运行命令为准。

## 8. Coverage 的含义和缺口

当前仓库没有生成 statements/branches/functions/lines 百分比的 coverage 报告，也没有直接声明 Vitest coverage provider。`npx vitest --coverage` 可能要求额外安装 provider，不能在文档中假设可用。

已知测试盲区与“测试通过”并存：

- WebSocket gateway 不透传 dual `task.*` 和后台最终 `chat.final`；schema/store 测试没有捕获完整线协议缺口。
- `tool.approve` 消息格式有测试，但 active agent callback 没有接线。
- `images` schema 有测试，但入口没有把图片转换为 provider ContentBlock。
- C6 只验证 task/session ID 绑定，没有验证共享 WorldModel/DirectiveRouter/ViewStack 隔离。
- Disk tests 验证 TurnEntry 读写，未证明生产 agent 会持续 append assistant/tool turns。
- Artifact tests 验证 store/assignment，未验证 inner loop 消费 artifact。
- `task.progress.toolsUsed` 的 store merge 有测试，但生产执行路径没有写入实际工具。

因此测试文档只陈述“哪些 case 通过”，不把它扩展成“所有已声明能力已端到端验证”。

## 9. 推荐 CI 分层

### 每次提交

```bash
npm ci
npm run typecheck
npm test -- --reporter=dot
npm run build:embedded
cargo test --workspace -- --skip web_fetch_returns_error_for_unreachable_url
```

### 受控集成环境

- 用本地 mock HTTP/TCP server 替代公网 httpbin 和不可达地址假设。
- 启动 TS/Rust 服务跑 sync parity。
- 加入 HTTP + raw WebSocket dual end-to-end case。

### Nightly / 手动

- 真实 LLM integration；
- `RUN_CAPABILITY_TESTS=1`；
- LoCoMo 和 memory benchmark；
- 双运行时 stress scripts；
- npm/cargo security audit。
