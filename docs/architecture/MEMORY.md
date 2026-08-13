# Lumin Memory System

> **复核日期**：2026-08-14，提交 `9f1bf56`。
> **当前默认**：Node/TypeScript 使用 FileMemoryBackend；Embedded 必须注入 MemoryBackend；Rust 有独立文件实现。
> **重要边界**：TS/Rust 的基础格式和关键词评分接近，但 tag filtering 等细节并非完全对齐。

## 1. 结构

```text
MemoryStore（跨平台 facade，src/memory.ts）
  |
  +-- store(content, tags?)
  +-- recall(query, maxChars?) -> string
  +-- search(query, options?) -> MemorySearchResult[]
  +-- loadRecentContext(maxChars?) -> string
  +-- capabilities() / close()
  |
  +-- MemoryBackend interface
        |
        +-- FileMemoryBackend（Node-only，src/memory-file-backend.ts）
        +-- 宿主注入 backend（Embedded）
        +-- cloud/vector：只有 config 枚举，没有仓库内实现
```

`MemoryStore` 不再接收路径字符串。Node 代码必须显式传 backend：

```typescript
import { FileMemoryBackend, MemoryStore } from '@prismer/agent-core';

const memory = new MemoryStore(new FileMemoryBackend('./workspace'));
await memory.store('project-language: TypeScript', ['project']);

const text = await memory.recall('project-language');
const rows = await memory.search('project-language', {
  maxResults: 5,
  maxChars: 4000,
});
```

`@prismer/agent-core/memory` 子路径只指向 `dist/memory.js`，不导出 Node-only FileMemoryBackend；当前应从包根导入它。

## 2. MemoryBackend contract

```typescript
interface MemoryBackend {
  readonly name: string;
  store(content: string, tags?: string[]): Promise<void>;
  search(query: string, options?: MemorySearchOptions): Promise<MemorySearchResult[]>;
  recent(maxChars?: number): Promise<MemorySearchResult[]>;
  capabilities(): MemoryCapabilities;
  close(): Promise<void>;
}
```

搜索结果：

```typescript
interface MemorySearchResult {
  text: string;
  date: string;       // YYYY-MM-DD
  score: number;      // 0..1
  tags?: string[];
  source?: string;
}
```

`recall()` 只是 `search()` 的字符串适配器，输出为：

```text
[2026-08-14] matched memory content
```

## 3. TypeScript FileMemoryBackend

### 存储

目录：

```text
{workspaceDir}/.prismer/memory/YYYY-MM-DD.md
```

记录格式：

```markdown
## 14:30 — [project, decision]
project-language: TypeScript

---
```

写入使用同步 Node fs 操作，按天 append。File backend 没有连接资源，`close()` 是 no-op。

### 搜索

1. 读取全部 `.md` 文件，新日期优先。
2. query 以空白分词，忽略长度小于 3 的词。
3. 大于 500 字符的 entry 通过 `splitIntoChunks()` 切分；对话采用 3-turn window / 1-turn overlap，普通文本采用 paragraph window。
4. query 有至少 5 个关键词时，增加 3-keyword overlapping 子查询。
5. 每个 chunk 取最佳 `hits / keywordCount` 分数。
6. 按分数降序，再应用 `maxResults` 和 `maxChars`。

注意：

- 匹配是 `lower.includes(keyword)`，不是 token/语义搜索。
- 去重键只使用 chunk 前 100 个字符。
- tags 会写入 heading，但 TS search 不解析 tag，也不使用 `options.tags`。
- `capabilities()` 正确返回 `{ semanticSearch: false, tagFiltering: false }`。
- `recent()` 只读取今天和昨天，并受字符预算限制。

## 4. 配置的实际效果

`src/config.ts` 定义：

| 配置 | 默认值 | 当前消费情况 |
|------|--------|--------------|
| `MEMORY_BACKEND` / `memory.backend` | `file` | Schema 接受 `file/cloud/vector`，但 Node 初始化无条件构造 FileMemoryBackend |
| `memory.recentContextMaxChars` | `3000` | Schema 存在；`src/index.ts` 当前直接使用常量 `3000`，未读取该字段 |

因此把 `MEMORY_BACKEND=cloud` 或 `vector` 并不会自动加载相应实现。要使用自定义 backend，需要通过 Embedded 的 `memoryBackend` 或在 Node 初始化层新增注入点。

## 5. Prompt 和 compaction 集成

### 最近记忆注入

Node `buildSystemPrompt()` 在共享 memory 可用时调用：

```text
loadRecentContext(3000)
  -> PromptBuilder section: "## Recent Memory"
```

这是 today/yesterday 的最近内容，不是针对本轮 query 的相关性检索。Agent 若需要按主题查询，应显式调用 `memory_recall`。

### 三层上下文处理

每个 agent iteration：

```text
1. microcompact(messages, 5)
   清除较旧 tool result 内容，保留最近 5 个

2. truncateOldestTurns(messages, MAX_CONTEXT_CHARS)
   保留 system + 最近消息；修复 orphan tool results

3. 对 dropped messages：
   memoryFlushBeforeCompaction() -> LLM 提取长期事实 -> memory.store
   compactConversation()         -> 结构化摘要 -> session.compactionSummary
```

主动截断路径用 `!session.compactionSummary` 防止同一 Session 重复生成摘要。若 provider 仍返回 prompt-too-long，reactive path 会对历史前半部分再执行一次压缩，并只重试一次。

### 双循环知识连续性

双循环完成任务后从最终文本用正则提取 path/measurement facts，写入带 `world-model` tag 的 memory；创建下一任务时以 query `world-model` 召回。

当前风险：`DualLoopAgent.worldModel` 是单个共享字段，不是 per-task map；并发任务可能覆盖模型并导致某个 task 的知识持久化被 guard 跳过。参见 [DUAL_LOOP_ARCHITECTURE.md](./DUAL_LOOP_ARCHITECTURE.md)。

## 6. Embedded memory

`createAgentRuntime()` 不包含 Node 文件 backend。宿主传入 `memoryBackend` 时才自动注册 `memory_store` 和 `memory_recall`：

```typescript
const runtime = createAgentRuntime({
  provider,
  systemPrompt: '...',
  memoryBackend: nativeBackend,
});
```

这允许 Swift/Kotlin/Electron 宿主提供自己的存储，但 backend 必须完整实现 `recent()`、`capabilities()` 和 `close()`，不只是 store/search。

## 7. TypeScript / Rust 差异

| 能力 | TypeScript | Rust | 状态 |
|------|:----------:|:----:|------|
| 按天 Markdown 文件 | ✓ | ✓ | 格式基本对齐 |
| `store` / `recall` / structured `search` | ✓ | ✓ | 基础 API 对齐 |
| score 归一化 | ✓ | ✓ | hits/query-keywords |
| 大 entry chunking | ✓ | ✓ | 算法目标相同 |
| 5+ keyword multi-query | ✓ | ✓ | 算法目标相同 |
| 保存 tags | ✓ | ✓ | heading 中保留 |
| `search(..., tags)` 过滤 | **未实现** | **已实现** | 功能不对齐 |
| result 返回解析后的 tags | 未实现 | 已实现 | 功能不对齐 |
| capabilities 声明 tag filtering | false | **false** | Rust 声明与其实现矛盾 |
| facade/backend 分文件 + DI | ✓ | — | Rust 使用自己的 MemoryStore 类型 |

旧文档中的“TS + Rust 完全对齐”已不再成立。即便相同 query 的常见结果接近，也不能据此推导 options/capability contract 等价。

## 8. 测试

### 默认本地测试

```bash
npx vitest run tests/memory.test.ts tests/compaction.test.ts tests/microcompact.test.ts
cargo test -p lumin-core memory::tests
```

当前源码中 `tests/memory.test.ts` 有 32 个 case，Rust memory module 有 49 个 `#[test]`。全仓验证结果和跳过策略见 [TEST_COVERAGE.md](../operations/TEST_COVERAGE.md)。

### 真实 LLM / benchmark

```bash
OPENAI_API_KEY=... \
OPENAI_API_BASE_URL=... \
AGENT_DEFAULT_MODEL=... \
npx vitest run tests/memory-recall-benchmark.test.ts

npx vitest run tests/locomo-benchmark.test.ts
```

这两组测试会在 gateway/API 不可用时跳过，不属于默认 679 passed 的验证范围。

## 9. 历史评测结果

以下结果来自 2026-03 的历史运行，本次 2026-08 审计没有 LLM 凭据，**未重新运行**。它们适合用于回归比较，不应作为当前版本或全量 LoCoMo 的发布承诺。

### 自定义事实召回

- 4 轮 compaction，12 条事实。
- Memory store keyword recall：12/12。
- 最终 LLM recall：11/12（92%）。
- 当时模型：`us-kimi-k2.5`；记录耗时约 334 秒。

### LoCoMo conv-30 子样本

方法：19 个会话、369 轮、约 43K 字符、56 个 QA；这不是 LoCoMo 全部 10 samples。

| 模型 | 运行时 | Overall | Non-adversarial | 备注 |
|------|--------|--------:|----------------:|------|
| Claude Opus 4.6 | TS | 86% | 95% | 56 QA 单样本历史结果 |
| Claude Opus 4.6 | Rust | 84% | 100% | 同上 |
| Kimi K2.5 | TS | 63% | 56% | 同上 |
| GLM-4.6 | TS | 约 48% | 约 35% | 50/56 后超时，部分结果 |
| Letta/MemGPT | 外部 baseline | 约 74% | — | 比较口径来自当时记录 |

历史报告还记录了一次 P0/P1 chunking + multi-query 实验在 Kimi 上从 63% 降至 46%。当前 FileMemoryBackend 仍启用了这两项算法，因此 86% 等旧结果不能自动代表当前 commit；需要在固定 dataset/model/prompt/seed 条件下重新测量。

## 10. 当前改进优先级

1. 修复 TS tag filtering 或从公共 options 中移除未支持语义，并修正 Rust capability 声明。
2. 让 `memory.backend` 和 `recentContextMaxChars` 真正进入运行时初始化。
3. 建立固定版本、全 10 samples、多次采样的 benchmark 记录，分开报告 retrieval recall 和 answer/judge accuracy。
4. 将双循环 WorldModel 改为 per-task，避免并发知识覆盖。
5. 对高频文件量、超大 Markdown 和不可信 memory 内容增加容量、解析与 prompt-injection 防护。
