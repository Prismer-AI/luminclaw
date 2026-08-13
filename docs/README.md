# Lumin 文档中心

> **工程事实基线**：2026-08-14，源码提交 `9f1bf56`，包版本 `0.3.1`。

`docs/README.md` 是当前文档的唯一入口。参考文档按职责维护；历史分析、已完成计划、阶段测量和旧素材统一位于 [`archive/`](./archive/README.md)。当文档与实现冲突时，以源码、类型定义和可执行测试为准。

## 当前工程状态

- [工程状态审计](./operations/PROJECT_STATUS.md)：版本、交付面、验证快照、风险和建议。
- [测试与验证状态](./operations/TEST_COVERAGE.md)：可复现命令、跳过策略、Rust 和安全审计结果。

## API 参考

- [API Reference](./reference/API.md)：HTTP、WebSocket、IPC、程序化 API 和嵌入式入口。

## 架构与约束

- [单循环 / 双循环架构](./architecture/DUAL_LOOP_ARCHITECTURE.md)：任务状态、持久化、取消和跨运行时边界。
- [Memory System](./architecture/MEMORY.md)：后端接口、压缩集成、TS/Rust 差异和历史评测。
- [工具完成与事件顺序不变量](./architecture/TOOL_COMPLETION_INVARIANTS.md)：工具调度、事件因果关系和终止条件。

## 开发者与代理入口

- [`../CLAUDE.md`](../CLAUDE.md)：开发者快速开始和工程概览。
- [`../AGENTS.md`](../AGENTS.md)：仓库级编码代理协作规则。
- [`../templates/base/AGENTS.md`](../templates/base/AGENTS.md)：生成到用户 workspace 的运行时 agent 模板，不是仓库开发指南。

## 历史归档

- [归档索引](./archive/README.md)
- [历史分析](./archive/analysis/)
- [设计、实施计划与阶段测量](./archive/plans/)
- [旧素材](./archive/assets/)

归档内容只代表原记录时点，不作为当前 API 或能力承诺。

## 事实优先级

1. 源码、类型定义和运行时 schema。
2. 在当前提交上可复现的测试、构建和审计输出。
3. 本目录中的当前参考文档。
4. `archive/` 中的历史材料。

## 维护约定

- 当前文档应写明复核日期或适用提交。
- API 只记录网关实际透传的协议；内部 EventBus 事件单独标注。
- 测试结果区分发现、通过、跳过和失败，不用测试数量代替 coverage。
- TS/Rust 对齐按能力逐项记录，不使用“完全一致”概括存在差异的实现。
- 完成、被替代或超过一个发布周期未维护的设计与计划移入 `archive/plans/`，不留在当前目录。
