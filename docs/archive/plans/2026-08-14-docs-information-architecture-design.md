# Lumin 文档信息架构重整设计

> **设计日期**：2026-08-14
> **适用基线**：`9f1bf56`
> **状态**：已实施

## 1. 目标

将 `docs/` 重整为清晰的当前文档入口，同时确保所有历史分析、完成计划、阶段测量和旧素材统一位于 `docs/archive/`。同步更新 `CLAUDE.md`，新增仓库级 `AGENTS.md`，并刷新运行时模板 `templates/base/AGENTS.md`。重整后，人类开发者和编码代理都应从一致入口快速区分外部接口、内部架构、工程运维状态和历史记录。

## 2. 设计原则

1. `docs/` 顶层只保留 `README.md`，作为唯一导航和文档生命周期规则入口。
2. 当前文档按职责组织，不按语言或运行时拆分，避免 TS/Rust/Embedded 交叉内容重复。
3. 所有不再承担当前规范作用的文档和素材均位于 `docs/archive/`。
4. 文件移动使用 Git rename，保留历史；不因归档而改写旧结论、旧命令和测量环境。
5. 当前导航和真实 Markdown 链接必须有效；归档正文中的历史字面路径可以保留。
6. 根目录或源码中的当前引用若因迁移失效，允许做最小路径修复，不改变运行时行为。
7. 仓库级代理说明与运行时工作区模板职责分离，不能把开发流程规则注入最终用户的 agent prompt。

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

## 6. 开发者与代理入口

### `CLAUDE.md`

`CLAUDE.md` 作为开发者快速入口进行结构化重写：

- 删除约 4,900 行 TypeScript 等失效静态描述，改为链接 `docs/operations/PROJECT_STATUS.md` 的日期化审计数据；
- 补充 `src/loop/`、`src/task/`、`src/memory-file-backend.ts`、`src/embedded.ts` 和 Rust workspace；
- 区分 single、dual 和 embedded 的执行边界；
- 使用当前可复现的安装、类型检查、测试和构建命令；
- 不再把尚未配置 provider 的 coverage 命令写成默认可用能力；
- 链接 `docs/README.md`，避免复制 API、风险和测试数字的完整正文。

### 根 `AGENTS.md`

新增根 `AGENTS.md`，作为仓库级编码代理协作指南。内容包括：

- 工程交付面和权威文档入口；
- 当前目录职责及 single/dual/embedded 重要边界；
- 保留用户改动、避免编辑生成目录、使用 `rg` 和按比例验证等工作规则；
- 文档生命周期和归档约定；
- 常用验证命令及真实 LLM/capability 测试的显式前置条件。

它不复制个人工具说明，也不覆盖宿主平台的更高优先级规则。

### `templates/base/AGENTS.md`

现有模板继续作为生成到用户 workspace 的运行时 agent prompt，不承担仓库开发指南职责。只更新与当前运行时行为相关的默认说明：工具结果确认、来源引用、破坏性操作确认、模糊需求处理和能力边界；不加入 Git、测试、归档等仓库维护规则。

## 7. 内容边界

本次改变文档组织、导航和三份协作入口：

- 不修改 TypeScript/Rust 运行时行为；
- 不重新定义 API、架构结论或测试数字；
- 不重命名现有参考文档文件名，只改变目录；
- 不删除历史文件或素材；
- 不引入文档站点生成器、侧边栏框架或额外依赖。
- 除 `CLAUDE.md`、根 `AGENTS.md`、`templates/base/AGENTS.md` 以及根 README 中已确认失效的 API/Memory 示例外，不扩展根目录文档改写范围。

## 8. 验证标准

完成迁移后必须满足：

1. `docs/` 顶层只有 `README.md` 和职责目录。
2. 所有历史文档和素材均位于 `docs/archive/`。
3. `archive/analysis`、`archive/plans`、`archive/assets` 的文件数量与迁移前后清单一致。
4. 根 README、CLAUDE、AGENTS、ROADMAP 和全部 Markdown 文档不存在缺失的相对链接目标。
5. 当前源码/测试注释不再引用已移除的 `docs/superpowers/` 路径。
6. `git diff --check` 通过，Git 对历史文件识别为 rename。
7. `npm run typecheck` 通过，确认最小注释路径调整没有影响 TypeScript。
8. `CLAUDE.md` 和根 `AGENTS.md` 不复制易漂移的完整测试数量或 API wire schema；模板 `AGENTS.md` 不包含仓库开发指令。

## 9. 失败处理

- 若文件名冲突，停止迁移并保留两个来源，不覆盖历史文件。
- 若相对链接检查失败，按引用方所在目录重新计算路径后再验证。
- 若 Git 未识别为 rename，核对源文件与目标文件内容，避免无意改写归档正文。
- 若发现未分类文档，先根据“当前契约”或“历史记录”确定生命周期，再放入对应职责目录；不留在顶层临时堆放。
