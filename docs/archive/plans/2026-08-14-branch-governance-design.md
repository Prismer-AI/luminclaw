# Lumin 分支治理设计

> **设计日期**：2026-08-14
> **适用仓库**：`Prismer-AI/luminclaw`
> **状态**：已实施（2026-08-14）

## 1. 目标

建立 `feature/* → develop → main` 的分阶段开发流程：feature 分支承担开发和快速反馈，develop 承担跨运行时集成验证，main 只接收经过验证的发布候选。通过 GitHub Actions 和分支保护把约定变成可执行规则，而不是只写在文档中。

## 2. 分支职责

```text
feature/* ── pull request ──> develop ── release pull request ──> main
  开发、小规模测试              全量集成测试                       发布、Tag
```

| 分支 | 来源 | 合并目标 | 用途 | 生命周期 |
|------|------|----------|------|----------|
| `feature/<topic>` | 最新 `develop` | `develop` | 单一功能、修复或文档工作；本地和 Feature CI | PR 合并后删除 |
| `develop` | 初始从 `main` 创建 | `main` | 集成多个 feature，运行 TypeScript、Embedded、打包和 Rust 验证 | 长期存在 |
| `main` | 只接收 `develop` 的发布 PR | — | 可发布状态、版本提交和 release tag | 长期存在、默认分支 |

本次不增加 `release/*` 或 `hotfix/*`。需要紧急修复时，仍从 `develop` 创建 `feature/hotfix-<topic>`；若未来发布频率和并行维护版本增加，再单独设计 release/hotfix 流程。

## 3. 当前提交迁移

当前分支 `OOXXXXOO/lumin` 比 `main` 多 3 个已验证文档提交。实施时：

1. 将当前分支重命名为 `feature/docs-reorganization`；
2. 从当前 `main` 提交 `9f1bf56` 创建并推送 `develop`；
3. 在 feature 分支加入 CI 和分支规范文档；
4. 推送 feature，创建 `feature/docs-reorganization → develop` PR；
5. Feature CI 全部通过后 squash merge；
6. 删除远端 feature，更新本地 `develop`，清理已合并的本地 feature。

`main` 不接收本次文档提交；它继续指向当前发布基线，直到以后创建 `develop → main` 的发布 PR。

## 4. Feature CI

文件：`.github/workflows/feature-ci.yml`。

触发条件：

- push 到 `feature/**`；
- pull request 的 base 为 `develop`。

检查：

1. `feature-source-policy`：PR head 必须匹配 `feature/**`；
2. `feature-typescript`：Node 20、`npm ci`、`npm run typecheck`、`npm test -- --reporter=dot`。

Feature CI 不运行 Rust、Embedded bundle 和 npm pack，用于快速反馈。真实 LLM/capability suite 仍是显式凭据环境中的人工或受控任务。

## 5. Integration CI

文件：`.github/workflows/integration-ci.yml`。

触发条件：

- push 到 `develop`；
- pull request 的 base 为 `main`。

检查：

1. `integration-source-policy`：指向 main 的 PR head 必须严格等于 `develop`；
2. `integration-typescript`：Node 20、`npm ci`、typecheck、默认 Vitest、Embedded build 和 `npm pack --dry-run`；
3. `integration-rust`：稳定 Rust 工具链，运行 `cargo test --workspace -- --skip web_fetch_returns_error_for_unreachable_url`。

过滤项是当前已记录的环境敏感网络断言；修复为受控本地测试后应移除过滤。

## 6. GitHub 分支保护

两个长期分支都禁止 force-push 和删除，要求线性历史与已解决对话，并对管理员生效。仓库启用合并后自动删除 head branch。

### `develop`

- 必须通过 pull request 合并；
- 不强制人工 approval，避免单维护者无法批准自己的 PR；
- 必须通过 `feature-source-policy`；
- 必须通过 `feature-typescript`；
- status checks 使用 strict 模式，要求基于最新 develop；
- 禁止直接 push、force-push 和删除。

### `main`

- 必须通过 pull request 合并；
- 不强制人工 approval；
- 必须通过 `integration-source-policy`，保证来源为 develop；
- 必须通过 `integration-typescript`；
- 必须通过 `integration-rust`；
- status checks 使用 strict 模式；
- 禁止直接 push、force-push 和删除。

GitHub classic branch protection 本身不能限定 PR 来源分支，因此由 required `source-policy` job 实现 `feature/* → develop` 和 `develop → main` 的来源约束。

## 7. 发布流程

1. develop 完成规模化验证；
2. 创建 `develop → main` PR；
3. Integration CI 通过并解决所有 review conversation；
4. squash merge 到 main；
5. 在 main 更新版本、生成 release tag/说明并执行发布流程。

本次不配置 npm 自动发布或 secrets，不自动创建 release tag。main 表示“具备发布资格”，实际发布仍是显式操作。

## 8. 文档同步

根 `CLAUDE.md` 增加 Branch Workflow，说明人类开发者的分支、测试和发布步骤。根 `AGENTS.md` 增加相同约束，要求编码代理从 develop 创建 feature、禁止直接改长期分支，并按层级运行测试。

`templates/base/AGENTS.md` 是用户 workspace 的运行时 prompt，不加入 Git 分支规则。

## 9. 验证与失败处理

实施完成必须验证：

- 远端存在 `main`、`develop`，默认分支仍为 main；
- 当前文档 PR 已合并到 develop，main 未包含该变更；
- 两个 workflow 能被 GitHub 解析并产生预期 check names；
- develop/main protection 的 required checks、PR、force-push/delete 和 admin enforcement 与本设计一致；
- feature PR 的实际 checks 全部成功，未使用 admin bypass 跳过失败；
- `CLAUDE.md` 和 `AGENTS.md` 与 GitHub 实际规则一致；
- 本地工作树干净，停留在最新 develop。

若 CI 失败，停止合并并修复 feature；若保护 API 拒绝配置，保留已推送分支并报告具体规则，不用管理员权限绕过失败检查。任何远端分支删除只针对已合并的 `feature/docs-reorganization`。

## 10. 实施记录

- PR #1 已按 `feature/docs-reorganization → develop` 路径通过 Feature CI 并 squash merge；
- develop 合并提交 `cc110b7` 的 Integration CI 已通过 TypeScript、Embedded、npm pack 和 Rust 检查；
- main 保持在发布基线 `9f1bf56`，未接收本次文档与治理变更；
- develop 和 main 的 required checks、PR、strict、线性历史、对话解决、管理员约束及禁止 force-push/delete 均已通过 GitHub API 核验；
- 仓库默认分支仍为 main，且已启用 PR 合并后自动删除 head branch。
