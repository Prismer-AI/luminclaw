# Lumin 工具完成与事件顺序不变量

> **复核日期**：2026-08-14
> **适用提交**：`9f1bf56`
> **事实来源**：`src/agent.ts`、`src/tools.ts`、`src/sse.ts` 及本文列出的测试。

本文定义当前 agent loop 必须保持的工具执行、会话历史和结束事件约束，也区分“现有保证”和“尚未保证”的行为。它不是对所有事件实时性的承诺。

## 1. 当前调度模型

LLM 返回多个 tool call 后，`partitionToolCalls()` 按原顺序切成若干批次：

- 只有工具显式以 `isConcurrencySafe(args) === true` 声明安全时，连续的安全调用才进入同一个并发批次；
- 未实现 `isConcurrencySafe`、返回 `false` 或找不到定义的工具默认串行；
- 各批次始终串行推进，并发批次内部使用 `Promise.all()`；
- 所有批次完成后，loop 才发布/产出收集到的工具事件、扫描 directive 文件、写入 tool result message，并进入下一次 LLM iteration。

```text
LLM tool calls
  -> partition into ordered safe/unsafe batches
  -> await every batch and every tool
  -> publish/yield collected tool events
  -> scan directive files
  -> append one tool message per call
  -> next LLM iteration or termination
```

这与“所有工具一律并行”不同。写工具和未知工具采取保守串行策略。

## 2. 必须保持的不变量

### INV-1：已实际启动的工具必须先结束，agent 才能正常结束

对走到 `tool.start` 的调用，`executeToolCall()` 会等待 `ToolRegistry.execute()` 返回，再生成 `tool.end`。`ToolRegistry.execute()` 会把工具抛出的异常转换为错误结果，因此正常执行路径不会因为工具 throw 而跳过结束处理。

`agent.end` 位于主循环退出和 `runAgentEnd` hook 完成之后。正常完成、最大迭代、重复调用熔断和可处理的工具错误路径，都必须先等待当前工具批次完成。

注意边界：权限直接拒绝会产生 `tool.end` 但没有 `tool.start`；hook 拦截、执行前 abort 或审批拒绝不会产生 start/end 对。因此配对约束只适用于“已经发布 `tool.start`”的调用，不能用全部 tool call 数机械比较。

### INV-2：不得脱离控制流执行工具

工具调用必须被当前 iteration `await`。不能用未被等待的 `.then()`、孤立 Promise 或 fire-and-forget handler 执行实际工具，否则 tool result、directive scan、下一轮 LLM 和最终事件之间失去因果关系。

子 agent 委托同样必须等待其 AsyncGenerator 完整返回；若未来迁移到其他进程，需要在协议层重新建立这一等待关系。

### INV-3：并发必须显式选择，副作用调用默认串行

仅 `isConcurrencySafe(args)` 返回 `true` 的相邻调用可以并发。默认值必须继续是 `false`，不同批次不得交叠。该约束保护写文件、shell 和其他有顺序依赖的副作用操作。

### INV-4：每个 LLM tool call 都必须得到历史中的 tool result

一次 tool batch 返回后，主循环为每个结果向 `state.messages` 和 `Session` 写入带相同 `toolCallId` 的 tool message。若在下一 iteration 边界发现 abort，`synthesizeAbortedToolResults()` 会为最近 assistant message 中尚未满足的 tool calls 补写 `[Aborted: <reason>]`，避免向后续 provider 提交孤立 tool call。

当前中途取消还会把由 abort 导致的工具错误改写为结构化 `[Aborted: ...]` 结果。同步 `execFileSync` bash 仍不能在运行中响应 AbortSignal，这是取消时效限制，不应通过提前发送结束事件规避。

### INV-5：EventBus 的单次 publish 保持同步调用顺序

`EventBus.publish()` 先写有界 buffer，再按订阅集合顺序同步调用 handler。对同一调用栈中依次发布的事件，订阅者会按发布顺序观察；handler 异常被隔离，不会中断其他订阅者。

若以后把 EventBus 改成异步批处理或网络 transport，必须增加 sequence/task 标识与显式有序交付，不能继续依赖 JavaScript 同步调用顺序。

### INV-6：directive 文件扫描必须发生在完整工具批次之后

工具可能在执行期间写 directive 文件。`snapshotDirectiveFiles()` 在执行前取快照，`scanDirectiveFiles()` 在所有分区批次完成并发布工具事件后执行。扫描提前或与工具并行会漏掉较慢调用产生的文件。

### INV-7：最终文本交付必须先于成功结束信号

非流式响应在无 tool call 时先发布/产出 `text.delta`，然后退出 loop 并发布 `agent.end`。流式 provider 的 callback 会实时发布 `text.delta` 到 EventBus，`chatStream()` 完成后 AsyncGenerator 才集中 yield 已收集的 delta；因此 EventBus 订阅和 generator 消费的实时性不同，但成功路径上两者都应在 `agent.end` 前收到全部已收集文本。

若以后增加 delta throttle，结束前必须显式 flush。

## 3. 当前非保证与缺口

### 工具事件不是实时发布

`executeToolCall()` 把 `tool.start`、directive 和 `tool.end` 放进本地数组；`executeToolsPartitioned()` 等全部批次完成后，主循环才逐个 `publish()` 和 `yield`。因此：

- 因果顺序可保证；
- 客户端不会在工具真正开始时立即看到 `tool.start`；
- 长工具运行期间可能没有进度事件；
- 并发批次最终按输入/Promise 结果顺序发布，不能据此还原真实开始、完成时间。

若要提供实时工具进度，应在执行现场发布，同时保持每个 `toolId` 的 start/end 状态机和最终 barrier。

### Provider 错误路径没有 `agent.end`

provider 调用在 reactive compaction 后仍失败时，当前实现发布 `error` 并直接返回 `AgentResult`，不会经过函数末尾的 `agent.end`。所以“每个 `agent.start` 都有 `agent.end`”目前不是全路径保证。消费者必须把 `error` 视为可能的终止信号；更理想的修复是在统一的 finally/finalization 路径结束生命周期。

### 审批和权限事件不构成完整 start/end 对

审批发生在 `tool.start` 前。拒绝或 30 秒超时只产生 approval response 和合成 tool result；权限拒绝则只产生 `tool.end`。WebSocket 网关虽能转发 approval 事件，但没有把客户端 `tool.approve` 接到本次 agent 的 `resolveApproval()`，详见 [API.md](../reference/API.md)。

### EventBus buffer 会丢弃旧事件

超过默认 1,000 条时，EventBus 会移除最旧事件并增加 `droppedCount`。在线订阅者仍同步收到新事件，但晚加入或依赖 replay 的消费者不能假设 buffer 保存完整历史。

### 双循环的内部完成事件不等于网关交付

inner agent 完成后，`DualLoopAgent` 在进程内依次发布 `task.completed`、`agent.end` 和后台 `chat.final`。当前 WebSocket switch 不转发 `task.*` 或该后台最终结果，因此内部顺序正确并不代表 WS 客户端已得到最终答案；双循环客户端需要轮询任务接口。

## 4. 变更检查清单

修改 `src/agent.ts`、工具并发策略、EventBus、取消或 WebSocket 转发时，至少验证：

- [ ] 一个响应含两个显式并发安全工具：两者实际并发，且每个已启动调用在 `agent.end` 前有 `tool.end`。
- [ ] 两个写工具以及未声明并发能力的工具：严格按原调用顺序串行。
- [ ] 一个慢工具和一个抛错工具：当前 iteration 等待两者归一化完成，不出现提前结束。
- [ ] 工具执行中 abort：Session 中每个未满足的 `toolCallId` 都有结构化 abort result。
- [ ] directive 文件由最慢工具写入：批次结束后的扫描可以发现。
- [ ] 流式与非流式文本：最后一个 delta 在成功 `agent.end` 前可见。
- [ ] provider 报错、审批拒绝和权限拒绝：消费者不会永久等待不存在的事件。
- [ ] 双循环：分别验证内部 EventBus 顺序和 HTTP/WS 对外交付，不以其中一层替代另一层。

## 5. 现有测试证据

| 行为 | 代表性测试 | 当前覆盖边界 |
|------|------------|--------------|
| start/tool/text/end 基本顺序 | `tests/generator.test.ts` | 单工具、成功路径 |
| 安全工具并发、写工具串行、未知默认串行 | `tests/agent-v2.test.ts` | 验证实际执行顺序 |
| ToolContext 携带 AbortSignal | `tests/tools-abort.test.ts` | 只验证 signal 传递 |
| 中途 abort 的合成 tool result | `tests/agent-abort.test.ts` | 真实 LLM suite；无凭据时跳过 |
| 审批 resolver、超时和事件 schema | `tests/approval.test.ts` | 未覆盖 WS 到 resolver 的端到端连接 |
| AgentEvent schema | `tests/sse.test.ts` | 结构校验，不证明实时性 |

当前没有自动化测试证明“多工具长耗时下实时收到 `tool.start`”，因为实现本身会缓冲这些事件；也没有覆盖 provider 错误后统一 `agent.end`。这两项应在改变完成语义前先补测试。
