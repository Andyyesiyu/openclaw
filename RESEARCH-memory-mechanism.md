# OpenClaw 记忆机制深度调研报告

## 目录

1. [整体架构概览](#1-整体架构概览)
2. [记忆存储层](#2-记忆存储层)
3. [冷启动机制](#3-冷启动机制)
4. [会话管理与生命周期](#4-会话管理与生命周期)
5. [记忆索引与检索](#5-记忆索引与检索)
6. [上下文窗口管理与压缩](#6-上下文窗口管理与压缩)
7. [记忆刷写 (Memory Flush)](#7-记忆刷写-memory-flush)
8. [长程任务支持](#8-长程任务支持)
9. [QMD 备选后端](#9-qmd-备选后端)
10. [关键代码路径索引](#10-关键代码路径索引)
11. [数据流图](#11-数据流图)
12. [配置速查](#12-配置速查)

---

## 1. 整体架构概览

OpenClaw 的记忆机制采用 **文件优先 (file-first)** 的设计理念，所有持久化记忆都以 **Markdown 文件** 形式存储在代理工作区中。系统通过语义搜索（embedding + BM25 混合检索）实现记忆召回，并在上下文窗口接近上限时自动触发 "记忆刷写" 来保存关键信息。

**核心组件**：

```
┌─────────────────────────────────────────────────────────┐
│                    Agent Runtime                         │
│                                                         │
│  ┌──────────┐  ┌──────────────┐  ┌──────────────────┐  │
│  │ memory/  │  │ Session JSONL│  │ sessions.json    │  │
│  │ *.md     │  │  transcripts │  │  (metadata store)│  │
│  └────┬─────┘  └──────┬───────┘  └────────┬─────────┘  │
│       │               │                    │            │
│  ┌────▼───────────────▼────┐    ┌──────────▼─────────┐  │
│  │  MemoryIndexManager     │    │ SessionEntry       │  │
│  │  (SQLite + Embeddings)  │    │ (tokens, compaction│  │
│  │  - chunks table         │    │  flush state, etc.)│  │
│  │  - FTS5 full-text       │    └────────────────────┘  │
│  │  - sqlite-vec vectors   │                            │
│  └────────┬────────────────┘                            │
│           │                                             │
│  ┌────────▼────────────────┐                            │
│  │  memory_search tool     │                            │
│  │  memory_get tool        │                            │
│  └─────────────────────────┘                            │
└─────────────────────────────────────────────────────────┘
```

---

## 2. 记忆存储层

### 2.1 工作区记忆文件

**位置**：`~/.openclaw/workspace/`（默认）

| 文件/目录 | 用途 | 索引方式 |
|-----------|------|---------|
| `MEMORY.md` | 长期精选记忆 | 分块 + embedding |
| `memory.md` | 替代命名 | 同上 |
| `memory/*.md` | 按日期/分类的记忆文件 | 同上 |
| 额外路径 (`extraPaths`) | 用户自定义的额外记忆目录 | 同上 |

**来源代码**：`src/memory/internal.ts` (`listMemoryFiles()`)

- 递归扫描 `memory/` 目录下所有 `.md` 文件
- 跳过符号链接
- 通过 `realpath` 去重
- 支持绝对路径和工作区相对路径的额外路径

### 2.2 会话转录文件

**位置**：`~/.openclaw/agents/<agentId>/sessions/*.jsonl`

每个 JSONL 文件是一个完整的会话转录，每行一个 JSON 对象：

```jsonl
{"type":"session","version":2,"id":"uuid","timestamp":"...","cwd":"..."}
{"type":"message","message":{"role":"user","content":"Hello","timestamp":1709040600000}}
{"type":"message","message":{"role":"assistant","content":[{"type":"text","text":"Hi!"}],"usage":{"input":150,"output":25}}}
```

**来源代码**：`src/memory/session-files.ts`

- `buildSessionEntry()` 解析 JSONL，提取 user/assistant 消息文本
- 通过 `redactSensitiveText()` 脱敏后建立索引
- 实验性功能：可通过 `experimental.sessionMemory: true` 将会话纳入记忆搜索

### 2.3 会话元数据存储

**位置**：`sessions.json`（工作区内）

```typescript
// src/config/sessions/types.ts
type SessionEntry = {
  sessionId: string;
  updatedAt: number;
  totalTokens?: number;         // 当前上下文 token 数
  compactionCount?: number;     // 已执行的压缩次数
  memoryFlushAt?: number;       // 上次记忆刷写时间戳
  memoryFlushCompactionCount?: number;  // 刷写时的压缩计数
  model?: string;
  modelProvider?: string;
  contextTokens?: number;       // 模型上下文窗口大小
  abortedLastRun?: boolean;     // 上次运行是否异常中断
  systemSent?: boolean;         // 系统提示是否已发送
  // ... 更多字段
};
```

**并发安全**：
- 写锁文件 `sessions.json.lock`
- 原子写入（Unix: temp + rename; Windows: 直接写入）
- 缓存 TTL 45 秒（可通过 `OPENCLAW_SESSION_CACHE_TTL_MS` 配置）

### 2.4 索引数据库

**位置**：`~/.openclaw/memory/<agentId>.sqlite`

**Schema** (`src/memory/memory-schema.ts`)：

| 表名 | 用途 |
|------|------|
| `meta` | 索引元数据（model, provider, chunking 参数） |
| `files` | 文件元数据（path, hash, mtime, size, source） |
| `chunks` | 文本块 + embedding（id, path, start_line, end_line, text, embedding, hash） |
| `embedding_cache` | 嵌入向量缓存（provider, model, hash → embedding） |
| `chunks_vec` | sqlite-vec 虚拟表（向量相似度搜索） |
| `chunks_fts` | FTS5 虚拟表（全文关键词搜索） |

---

## 3. 冷启动机制

### 3.1 工作区引导 (Bootstrap)

**首次运行时**，系统通过 `ensureAgentWorkspace()` 创建引导文件：

| 文件 | 用途 | 生命周期 |
|------|------|---------|
| `BOOTSTRAP.md` | 引导问答仪式 | 完成后删除 |
| `IDENTITY.md` | 代理系统身份 | 永久 |
| `USER.md` | 用户/所有者身份 | 永久 |
| `SOUL.md` | 代理个性 | 可选，引导时创建 |
| `AGENTS.md` | 多代理配置 | 永久 |
| `TOOLS.md` | 自定义工具定义 | 永久 |
| `HEARTBEAT.md` | 心跳状态提示 | 永久 |
| `MEMORY.md` | 持久笔记 | 可选 |

**关键代码**：
- `src/agents/bootstrap-files.ts` — 解析引导文件列表
- `src/agents/bootstrap-hooks.ts` — 允许 hooks 覆盖引导文件
- `src/agents/pi-embedded-helpers/bootstrap.ts` — 引导上下文注入

### 3.2 会话初始化流程

**入口**：`initSessionState()`（`src/auto-reply/reply/session.ts`）

```
initSessionState()
  ├── loadSessionStore()                  # 加载 sessions.json
  ├── resolveSessionKey()                 # 根据消息上下文确定会话键
  ├── evaluateSessionFreshness()          # 评估会话新鲜度
  │     ├── 每日重置：默认凌晨 4:00
  │     ├── 空闲超时：可配置（默认 60 分钟）
  │     └── 手动触发：/new, /reset
  ├── [新会话] crypto.randomUUID()        # 生成新会话 ID
  ├── [父会话] forkSessionFromParent()    # 子代理分叉
  ├── resolveSessionTranscriptPath()      # 确定转录文件路径
  └── updateSessionStore()                # 持久化会话元数据
```

### 3.3 会话重置策略

**来源**：`src/config/sessions/reset.ts`

```typescript
type SessionResetPolicy = {
  mode: "daily" | "idle";
  atHour: number;           // 每日重置时间（小时，默认 4）
  idleMinutes?: number;     // 空闲超时（默认 60 分钟）
};
```

**重置类型**（可按类型独立配置）：
- `dm` — 直接消息
- `group` — 群组
- `thread` — 线程

**新鲜度评估**：
```typescript
function evaluateSessionFreshness(params) {
  const staleDaily = dailyResetAt != null && params.updatedAt < dailyResetAt;
  const staleIdle = idleExpiresAt != null && params.now > idleExpiresAt;
  return { fresh: !(staleDaily || staleIdle) };
}
```

### 3.4 SessionManager 初始化修复

**来源**：`src/agents/pi-embedded-runner/session-manager-init.ts`

Pi 的 `SessionManager` 有一个已知怪癖：如果转录文件存在但没有 assistant 消息，`SessionManager` 会标记 `flushed=true`，导致首个 user 消息不被持久化。

**修复逻辑**：
```typescript
// 如果文件已存在但没有 assistant 消息，重置文件状态
if (hadSessionFile && header && !hasAssistant) {
  await fs.writeFile(sessionFile, "", "utf-8");
  sm.fileEntries = [header];
  sm.flushed = false;
}
```

---

## 4. 会话管理与生命周期

### 4.1 会话写锁

**来源**：`src/agents/session-write-lock.ts`

- **排他锁**：基于 `.lock` 文件的进程级锁
- **超时**：默认 10 秒
- **陈旧锁清理**：默认 30 分钟后强制清除
- **进程存活检查**：通过 `process.kill(pid, 0)` 检测锁持有者是否存活
- **信号处理**：SIGINT/SIGTERM/SIGQUIT/SIGABRT 时自动释放锁
- **引用计数**：同进程可重入，通过计数器管理

### 4.2 会话转录修复

**来源**：`src/agents/session-file-repair.ts`

在每次运行前检查和修复损坏的转录文件：
- 逐行解析 JSONL
- 丢弃无法解析的行
- 验证会话头（`type: "session"`）
- 创建 `.bak` 备份后写入修复后的文件

### 4.3 会话元数据更新

**来源**：`src/commands/agent/session-store.ts`

每次代理运行后更新 `sessions.json`：
```typescript
{
  sessionId,
  updatedAt: Date.now(),
  modelProvider: providerUsed,
  model: modelUsed,
  contextTokens,
  abortedLastRun: result.meta.aborted,
  inputTokens, outputTokens, totalTokens,  // 来自 usage
}
```

---

## 5. 记忆索引与检索

### 5.1 Embedding 提供者

| 提供者 | 默认模型 | 选择条件 |
|--------|----------|---------|
| OpenAI | `text-embedding-3-small` | `OPENAI_API_KEY` 可用 |
| Gemini | `gemini-embedding-001` | `GEMINI_API_KEY` 可用 |
| Voyage | `voyage-4-large` | `VOYAGE_API_KEY` 可用 |
| Local | auto-download GGUF 模型 | 无 API key 时的本地回退 |

**自动选择逻辑**（`provider: "auto"`）：
1. 本地模型路径存在 → Local
2. OpenAI key 可用 → OpenAI
3. Gemini key 可用 → Gemini
4. Voyage key 可用 → Voyage
5. 均不可用 → 禁用记忆搜索

### 5.2 文件分块

**来源**：`src/memory/internal.ts` (`chunkMarkdown()`)

- **默认块大小**：400 tokens（约 1600 字符）
- **重叠**：80 tokens（约 320 字符）
- 基于行的分块，保持 Markdown 结构完整性
- 超长行会被拆分
- 每个块计算 SHA-256 哈希，用于去重

### 5.3 同步触发机制

**来源**：`src/memory/sync-memory-files.ts`

| 触发器 | 配置键 | 默认值 |
|--------|--------|--------|
| 会话开始 | `sync.onSessionStart` | `true` |
| 搜索前 | `sync.onSearch` | `true` |
| 文件监视器 | `sync.watch` | `true`（去抖 1.5s） |
| 定时间隔 | `sync.intervalMinutes` | `0`（禁用） |

**增量索引**：
- 比对文件 hash，仅重新索引变更文件
- 清理已删除文件的陈旧索引条目
- 通过 chokidar 监视文件变更

### 5.4 混合检索 (Hybrid Search)

**来源**：`src/memory/hybrid.ts`

当 `query.hybrid.enabled = true`（默认）时：

1. **向量搜索**：取 top `maxResults × candidateMultiplier` 结果（余弦相似度）
2. **BM25 搜索**：取 top `maxResults × candidateMultiplier` 结果（FTS5 关键词排名）
3. **融合排序**：
   ```
   finalScore = vectorWeight × vectorScore + textWeight × textScore
   ```
   - 默认权重：70% 向量 + 30% 关键词
   - `candidateMultiplier` 默认 4

### 5.5 Agent 工具接口

**来源**：`src/agents/tools/memory-tool.ts`

**`memory_search` 工具**：
- 语义搜索 `MEMORY.md` + `memory/*.md`（+ 可选的会话转录）
- 描述为 "Mandatory recall step"——代理被引导在回答关于历史信息时必须使用
- 返回 top N 片段（默认 6 个），含路径 + 行号范围 + 分数
- 支持自动引用模式（`memory.citations`）

**`memory_get` 工具**：
- 精确读取特定记忆文件的指定行范围
- 在 `memory_search` 后使用，拉取完整上下文
- 限制在 `MEMORY.md` / `memory/` 路径范围内

---

## 6. 上下文窗口管理与压缩

### 6.1 上下文窗口守卫

**来源**：`src/agents/context-window-guard.ts`

```typescript
const CONTEXT_WINDOW_HARD_MIN_TOKENS = 16_000;
const CONTEXT_WINDOW_WARN_BELOW_TOKENS = 32_000;
```

**解析优先级**：
1. `models.providers.<provider>.models[].contextWindow`（配置覆盖）
2. 模型自报的 `contextWindow`
3. `agents.defaults.contextTokens`（全局上限）
4. 默认值

### 6.2 压缩 (Compaction)

**来源**：`src/agents/compaction.ts`

当上下文接近窗口上限时，系统自动执行**摘要压缩**：

**核心参数**：
- `BASE_CHUNK_RATIO = 0.4`（基础压缩比例）
- `MIN_CHUNK_RATIO = 0.15`（最小压缩比例）
- `SAFETY_MARGIN = 1.2`（20% 安全缓冲）

**压缩流程**：
1. 将历史消息按 token 占比分割为多个块
2. 对早期块生成摘要（通过 `generateSummary()`）
3. 多块摘要合并为一个统一摘要
4. 用摘要替换被压缩的原始消息

**自适应分块**：
```typescript
function computeAdaptiveChunkRatio(messages, contextWindow) {
  const avgRatio = (avgTokens * SAFETY_MARGIN) / contextWindow;
  if (avgRatio > 0.1) {
    const reduction = Math.min(avgRatio * 2, BASE_CHUNK_RATIO - MIN_CHUNK_RATIO);
    return Math.max(MIN_CHUNK_RATIO, BASE_CHUNK_RATIO - reduction);
  }
  return BASE_CHUNK_RATIO;
}
```

**超大消息回退**：
- 单条消息 > 50% 上下文窗口 → 标记为 "oversized"
- 先尝试完整摘要 → 失败则排除超大消息单独摘要 → 最终回退为简短描述

### 6.3 上下文剪枝 (Context Pruning)

**来源**：`src/agents/pi-extensions/context-pruning/`

**模式**：`cache-ttl`（基于工具结果的 TTL 过期）

**两级剪枝**：

1. **软裁剪 (Soft Trim)**：
   - 触发比例：`softTrimRatio = 0.3`（上下文使用 30%）
   - 策略：保留工具结果的头部和尾部字符
   - 默认：保留前 1500 字符 + 后 1500 字符，中间截断
   - 仅针对 `minPrunableToolChars > 50,000` 的工具结果

2. **硬清除 (Hard Clear)**：
   - 触发比例：`hardClearRatio = 0.5`（上下文使用 50%）
   - 策略：用 `"[Old tool result content cleared]"` 替换整个工具结果
   - 从最早的可剪枝工具结果开始清除

**保护规则**：
- 最近 3 个 assistant 消息（`keepLastAssistants`）的工具结果不被剪枝
- 第一条 user 消息之前的内容（身份读取）不被剪枝
- 包含图片的工具结果跳过

### 6.4 历史上下文共享裁剪

**来源**：`src/agents/compaction.ts` (`pruneHistoryForContextShare()`)

- 限制历史消息在上下文中占用不超过 50%
- 从最早的消息块开始丢弃
- 丢弃后修复 tool_use/tool_result 配对（移除孤立的 tool_result）

---

## 7. 记忆刷写 (Memory Flush)

### 7.1 设计目的

在会话接近上下文压缩阈值时，自动触发一个**静默代理轮次**，提醒模型将重要信息写入持久记忆文件（`memory/YYYY-MM-DD.md`），防止压缩过程中丢失关键上下文。

### 7.2 触发条件

**来源**：`src/auto-reply/reply/memory-flush.ts`

```typescript
function shouldRunMemoryFlush(params) {
  const threshold = contextWindow - reserveTokensFloor - softThresholdTokens;
  if (totalTokens < threshold) return false;       // 未达阈值
  if (lastFlushAt === compactionCount) return false; // 本轮已刷写
  return true;
}
```

**具体条件**（全部满足才触发）：
1. `totalTokens >= contextWindow - reserveTokensFloor - softThresholdTokens`
2. 不是心跳消息
3. 不是 CLI 提供者
4. 工作区可写（非只读沙箱）
5. 本压缩周期内未执行过刷写

### 7.3 默认提示词

```typescript
const DEFAULT_MEMORY_FLUSH_PROMPT =
  "Pre-compaction memory flush. " +
  "Store durable memories now (use memory/YYYY-MM-DD.md; create memory/ if needed). " +
  "If nothing to store, reply with <silent>.";

const DEFAULT_MEMORY_FLUSH_SYSTEM_PROMPT =
  "Pre-compaction memory flush turn. " +
  "The session is near auto-compaction; capture durable memories to disk. " +
  "You may reply, but usually <silent> is correct.";
```

### 7.4 执行流程

**来源**：`src/auto-reply/reply/agent-runner-memory.ts`

```
runMemoryFlushIfNeeded()
  ├── resolveMemoryFlushSettings()       # 读取配置
  ├── shouldRunMemoryFlush()             # 检查是否应触发
  ├── runWithModelFallback()             # 使用模型回退策略
  │     └── runEmbeddedPiAgent()         # 执行完整代理轮次
  │           ├── prompt: "Store durable memories..."
  │           └── systemPrompt: "Pre-compaction flush turn..."
  ├── incrementCompactionCount()         # 如果压缩完成，增加计数
  └── updateSessionStoreEntry()          # 更新 memoryFlushAt + memoryFlushCompactionCount
```

### 7.5 配置

```json5
{
  agents: {
    defaults: {
      compaction: {
        reserveTokensFloor: 20000,
        memoryFlush: {
          enabled: true,                     // 默认开启
          softThresholdTokens: 4000,         // 提前 4000 tokens 触发
          prompt: "...",                      // 自定义刷写提示
          systemPrompt: "..."                // 自定义系统提示
        }
      }
    }
  }
}
```

---

## 8. 长程任务支持

### 8.1 多层记忆保障

长程任务通过以下机制保持上下文连续性：

1. **持久记忆文件** — `MEMORY.md` + `memory/*.md` 跨会话持久存在
2. **自动记忆刷写** — 压缩前自动提醒代理保存关键信息
3. **会话转录** — JSONL 完整记录每轮对话
4. **语义搜索** — 代理可通过 `memory_search` 主动回忆过去的决策、偏好、TODO
5. **增量索引** — 新写入的记忆文件自动索引，下次搜索即可召回
6. **文件监视** — chokidar 实时监视 memory/ 目录变更

### 8.2 压缩 + 刷写的协作

```
[正常运行] → totalTokens 逐渐增长
    ↓
[达到刷写阈值] → 触发 Memory Flush 轮次
    ↓ 代理将关键信息写入 memory/YYYY-MM-DD.md
    ↓
[继续运行] → 可能触发上下文压缩
    ↓ 历史消息被摘要替换
    ↓
[代理需要历史信息] → 调用 memory_search 检索
    ↓ 从刚写入的记忆文件中找回
    ↓
[继续任务]
```

### 8.3 会话分支 (Forking)

子代理可以从父会话分叉：
- `forkSessionFromParent()` 创建分支会话文件
- 分支继承父会话的上下文
- 分支有独立的转录文件和会话 ID

### 8.4 子代理会话管理

**来源**：`src/agents/tools/sessions-spawn-tool.ts`

- 子代理获得独立的会话键（`subagent:<parentKey>:<childId>`）
- 可配置跨代理生成（`sessions.spawn.allowCrossAgent`）
- 子代理完成后，结果传回父会话

### 8.5 会话索引与跨会话搜索

**实验性功能**（`experimental.sessionMemory: true`）：

- 会话 JSONL 文件被转换为纯文本（User/Assistant 轮次）
- 分块后生成 embedding
- 与记忆文件统一索引
- **增量同步阈值**：
  - `deltaBytes: 100,000`（约 100 KB 变更才重新索引）
  - `deltaMessages: 50`（约 50 条新消息才重新索引）

---

## 9. QMD 备选后端

### 9.1 概述

QMD 是一个外部搜索伴侣（sidecar），结合 BM25 关键词搜索、向量相似度和重排序。

**来源**：`src/memory/qmd-manager.ts`

### 9.2 架构

```
OpenClaw ─── spawn("qmd", args) ──→ QMD 子进程
             ↑                       ↓
             └──── stdout (JSON) ────┘

QMD 内部:
  - XDG_CONFIG_HOME = ~/.openclaw/agents/<id>/qmd/xdg-config
  - XDG_CACHE_HOME  = ~/.openclaw/agents/<id>/qmd/xdg-cache
  - Index SQLite    = xdg-cache/qmd/index.sqlite
```

### 9.3 集合管理

- 默认集合：`memory-root`、`memory-alt`、`memory-dir`
- 自定义集合：通过 `memory.qmd.paths` 配置
- 会话集合：可选导出会话为 Markdown 并索引

### 9.4 更新策略

| 配置 | 默认值 | 说明 |
|------|--------|------|
| `update.onBoot` | `true` | 启动时更新索引 |
| `update.interval` | `5m` | 定期更新间隔 |
| `update.debounceMs` | `15000` | 去抖时间 |
| `update.embedInterval` | `60m` | 向量嵌入间隔 |

### 9.5 回退机制

**来源**：`src/memory/search-manager.ts` (`FallbackMemoryManager`)

如果 QMD 子进程失败：
1. 标记 `primaryFailed = true`
2. 自动回退到内置 SQLite `MemoryIndexManager`
3. 后续搜索全部走回退路径
4. 状态中记录 fallback 原因

---

## 10. 关键代码路径索引

### 记忆核心

| 文件 | 职责 |
|------|------|
| `src/memory/index.ts` | 导出入口 |
| `src/memory/manager.ts` | `MemoryIndexManager` 主类（~770 行） |
| `src/memory/search-manager.ts` | Manager 工厂 + QMD 回退包装 |
| `src/memory/types.ts` | `MemorySearchManager` 接口定义 |
| `src/memory/memory-schema.ts` | SQLite 表结构 |
| `src/memory/internal.ts` | 文件发现、分块、余弦相似度 |
| `src/memory/hybrid.ts` | BM25 + 向量混合排序 |
| `src/memory/sync-memory-files.ts` | 记忆文件同步 |
| `src/memory/sync-session-files.ts` | 会话文件同步 |
| `src/memory/session-files.ts` | JSONL 解析 |

### Embedding 提供者

| 文件 | 职责 |
|------|------|
| `src/memory/embeddings.ts` | 提供者工厂 |
| `src/memory/embeddings-openai.ts` | OpenAI embedding |
| `src/memory/embeddings-gemini.ts` | Gemini embedding |
| `src/memory/embeddings-voyage.ts` | Voyage embedding |
| `src/memory/batch-openai.ts` | OpenAI 批量 API |
| `src/memory/batch-gemini.ts` | Gemini 批量 API |
| `src/memory/batch-voyage.ts` | Voyage 批量 API |

### Agent 工具

| 文件 | 职责 |
|------|------|
| `src/agents/tools/memory-tool.ts` | `memory_search` + `memory_get` 工具 |
| `src/agents/memory-search.ts` | 记忆搜索配置解析 |

### 压缩与刷写

| 文件 | 职责 |
|------|------|
| `src/agents/compaction.ts` | 摘要压缩逻辑 |
| `src/agents/context-window-guard.ts` | 上下文窗口守卫 |
| `src/agents/pi-extensions/context-pruning/` | 上下文剪枝扩展 |
| `src/auto-reply/reply/memory-flush.ts` | 刷写设置 + 触发逻辑 |
| `src/auto-reply/reply/agent-runner-memory.ts` | 刷写执行 |

### 会话管理

| 文件 | 职责 |
|------|------|
| `src/auto-reply/reply/session.ts` | 会话初始化 |
| `src/config/sessions/types.ts` | `SessionEntry` 类型 |
| `src/config/sessions/reset.ts` | 重置策略 |
| `src/agents/session-write-lock.ts` | 会话写锁 |
| `src/agents/session-file-repair.ts` | 转录文件修复 |
| `src/agents/pi-embedded-runner/session-manager-init.ts` | SessionManager 初始化修复 |
| `src/commands/agent/session-store.ts` | 运行后元数据更新 |

### CLI

| 文件 | 职责 |
|------|------|
| `src/cli/memory-cli.ts` | `openclaw memory` 命令 |

### 配置

| 文件 | 职责 |
|------|------|
| `src/config/types.memory.ts` | `MemoryConfig` 类型 |
| `src/memory/backend-config.ts` | 后端配置解析 |

---

## 11. 数据流图

```
用户/代理写入记忆文件 (MEMORY.md, memory/*.md)
         ↓
chokidar 文件监视器（去抖 1.5s）
         ↓
MemoryIndexManager 标记 "dirty"
         ↓
[同步触发：会话开始 / 搜索前 / 定时 / CLI 手动]
         ↓
列出文件 → 计算哈希 → 与数据库比对
         ↓
未变更文件：跳过
变更文件：分块 → 生成 embedding
         ↓
Embedding 提供者（OpenAI / Gemini / Voyage / Local）
         ↓
缓存 embedding 到 SQLite embedding_cache
         ↓
存储 chunks + embedding 到数据库
构建 FTS5 和 sqlite-vec 索引
         ↓
[会话接近压缩阈值]
  → runMemoryFlushIfNeeded() 触发静默代理轮次
  → 代理写入 memory/YYYY-MM-DD.md
  → 更新 sessions.json 中的 memoryFlushAt
         ↓
[上下文压缩]
  → 历史消息被摘要替换
  → compactionCount 递增
         ↓
代理调用 memory_search(query)
  → [向量搜索] + [BM25 搜索] → 按分数融合
  → 返回 top N 片段（路径 + 行范围）
         ↓
代理调用 memory_get(path, from, lines)
  → 读取完整上下文
```

---

## 12. 配置速查

### 12.1 启用/禁用

```json5
{
  agents: {
    defaults: {
      memorySearch: {
        enabled: true,                    // 默认 true
        provider: "auto",                 // auto|openai|gemini|voyage|local
        sources: ["memory"],              // ["memory"] 或 ["memory", "sessions"]
        experimental: {
          sessionMemory: false            // 启用会话记忆搜索
        }
      }
    }
  }
}
```

### 12.2 索引参数

```json5
{
  agents: {
    defaults: {
      memorySearch: {
        chunking: {
          tokens: 400,                    // 块大小
          overlap: 80                     // 块重叠
        },
        sync: {
          onSessionStart: true,
          onSearch: true,
          watch: true,
          watchDebounceMs: 1500,
          intervalMinutes: 0,             // 0 = 禁用定时
          sessions: {
            deltaBytes: 100000,
            deltaMessages: 50
          }
        }
      }
    }
  }
}
```

### 12.3 搜索参数

```json5
{
  agents: {
    defaults: {
      memorySearch: {
        query: {
          maxResults: 6,
          minScore: 0.35,
          hybrid: {
            enabled: true,
            vectorWeight: 0.7,
            textWeight: 0.3,
            candidateMultiplier: 4
          }
        },
        cache: {
          enabled: true,
          maxEntries: undefined            // 无上限
        }
      }
    }
  }
}
```

### 12.4 记忆刷写

```json5
{
  agents: {
    defaults: {
      compaction: {
        reserveTokensFloor: 20000,
        memoryFlush: {
          enabled: true,
          softThresholdTokens: 4000
        }
      }
    }
  }
}
```

### 12.5 引用模式

```json5
{
  memory: {
    citations: "auto"   // "auto" | "on" | "off"
    // auto: DM 显示引用，群组/频道不显示
  }
}
```

### 12.6 会话重置

```json5
{
  session: {
    reset: {
      mode: "daily",       // "daily" | "idle"
      atHour: 4,           // 每日重置时间（0-23）
      idleMinutes: 60      // 空闲超时分钟数
    },
    resetTriggers: ["/new", "/reset"]
  }
}
```

---

## 总结

OpenClaw 的记忆机制是一个**多层、渐进式**的系统：

1. **即时层**：上下文窗口内的对话历史（受 token 限制）
2. **剪枝层**：上下文剪枝自动缩减旧工具结果（软裁剪 → 硬清除）
3. **压缩层**：上下文压缩将历史摘要化（保留最近消息，摘要早期消息）
4. **刷写层**：压缩前自动触发记忆保存轮次
5. **持久层**：Markdown 文件中的长期记忆（人类可读、Git 友好）
6. **检索层**：混合语义搜索（向量 + BM25）实现跨会话记忆召回
7. **会话层**：JSONL 转录文件的完整记录（可选索引）

这套设计确保了即使在极长的任务中，关键决策、偏好和上下文信息都不会因为上下文窗口限制而丢失。
