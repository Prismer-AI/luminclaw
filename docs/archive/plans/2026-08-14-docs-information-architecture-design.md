# Lumin 文档信息架构重整设计

> **设计日期**：2026-08-14
> **适用基线**：`9f1bf56`
> **状态**：已确认，待实施

## 1. 目标

将 `docs/` 重整为清晰的当前文档入口，同时确保所有历史分析、完成计划、阶段测量和旧素材统一位于 `docs/archive/`。重整后，读者应能从唯一入口快速区分外部接口、内部架构、工程运维状态和历史记录。

## 2. 设计原则

1. `docs/` 顶层只保留 `README.md`，作为唯一导航和文档生命周期规则入口。
2. 当前文档按职责组织，不按语言或运行时拆分，避免 TS/Rust/Embedded 交叉内容重复。
3. 所有不再承担当前规范作用的文档和素材均位于 `docs/archive/`。
4. 文件移动使用 Git rename，保留历史；不因归档而改写旧结论、旧命令和测量环境。
5. 当前导航和真实 Markdown 链接必须有效；归档正文中的历史字面路径可以保留。
6. 根目录或源码中的当前引用若因迁移失效，允许做最小路径修复，不改变运行时行为。

## 3. 目标目录

```text
docs/
├── README.md
├── reference/
│   └── API.md
├── architecture/
│   ├── DUAL_LOOP_ARCHITECTURE.md
│   ├── MEMORY.md
│   └── TOOL_COMPLETION_INVARIANTS.md
├── operations/
│   ├── PROJECT_STATUS.md
│   └── TEST_COVERAGE.md
└── archive/
    ├── README.md
    ├── analysis/
    ├── plans/
    └── assets/
```

目录职责：

| 目录 | 内容 | 生命周期 |
|------|------|----------|
| `reference/` | 对外协议、调用方式和公共 API | 接口变化时同步更新 |
| `architecture/` | 运行时结构、关键机制和必须维持的不变量 | 实现边界变化时同步更新 |
| `operations/` | 工程状态、测试矩阵、安全与发布准备信息 | 每次审计、发布或验证结果变化时更新 |
| `archive/analysis/` | 已被实现或后续设计取代的分析 | 只读历史 |
| `archive/plans/` | 已完成设计、实施计划、阶段测量和审计记录 | 只读历史 |
| `archive/assets/` | 当前文档不再引用的旧素材 | 只读历史 |

## 4. 文件映射

| 当前路径 | 目标路径 |
|----------|----------|
| `docs/API.md` | `docs/reference/API.md` |
| `docs/DUAL_LOOP_ARCHITECTURE.md` | `docs/architecture/DUAL_LOOP_ARCHITECTURE.md` |
| `docs/MEMORY.md` | `docs/architecture/MEMORY.md` |
| `docs/TOOL_COMPLETION_INVARIANTS.md` | `docs/architecture/TOOL_COMPLETION_INVARIANTS.md` |
| `docs/PROJECT_STATUS.md` | `docs/operations/PROJECT_STATUS.md` |
| `docs/TEST_COVERAGE.md` | `docs/operations/TEST_COVERAGE.md` |
| `docs/archive/superpowers/plans/*` | `docs/archive/plans/*` |
| `docs/superpowers/plans/2026-08-14-docs-refresh-and-archive.md` | `docs/archive/plans/2026-08-14-docs-refresh-and-archive.md` |

本设计与随后生成的实施计划在工作完成后同样保留于 `docs/archive/plans/`。迁移完成后不保留空的 `docs/superpowers/` 或 `docs/archive/superpowers/` 层级。

## 5. 导航与引用更新

`docs/README.md` 按以下顺序导航：

1. 当前工程状态；
2. API 参考；
3. 架构与关键不变量；
4. 测试与验证；
5. 历史归档。

链接更新范围：

- 六份当前文档之间的相对链接；
- `docs/README.md` 和 `docs/archive/README.md`；
- 根 `README.md` 中指向 API 文档的链接；
- `src/task/message-queue.ts` 和 capability test 注释中指向历史设计/审计的路径；
- 本次设计和实施计划中的最终路径。

不批量改写归档正文中的旧路径。它们描述的是原执行环境，除非某个路径是当前导航所依赖的 Markdown 链接。

## 6. 内容边界

本次只改变文档组织和链接：

- 不修改 TypeScript/Rust 运行时行为；
- 不重新定义 API、架构结论或测试数字；
- 不重命名现有参考文档文件名，只改变目录；
- 不删除历史文件或素材；
- 不引入文档站点生成器、侧边栏框架或额外依赖。

## 7. 验证标准

完成迁移后必须满足：

1. `docs/` 顶层只有 `README.md` 和职责目录。
2. 所有历史文档和素材均位于 `docs/archive/`。
3. `archive/analysis`、`archive/plans`、`archive/assets` 的文件数量与迁移前后清单一致。
4. 根 README、ROADMAP 和全部 Markdown 文档不存在缺失的相对链接目标。
5. 当前源码/测试注释不再引用已移除的 `docs/superpowers/` 路径。
6. `git diff --check` 通过，Git 对历史文件识别为 rename。
7. `npm run typecheck` 通过，确认最小注释路径调整没有影响 TypeScript。

## 8. 失败处理

- 若文件名冲突，停止迁移并保留两个来源，不覆盖历史文件。
- 若相对链接检查失败，按引用方所在目录重新计算路径后再验证。
- 若 Git 未识别为 rename，核对源文件与目标文件内容，避免无意改写归档正文。
- 若发现未分类文档，先根据“当前契约”或“历史记录”确定生命周期，再放入对应职责目录；不留在顶层临时堆放。
