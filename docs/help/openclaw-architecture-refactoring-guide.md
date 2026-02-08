# OpenClaw 架构精华提炼 — Agent 框架重构指引

> 本文档面向正在维护内部 Agent 框架的开发者（及辅助该框架的 Claude 实例）。
> 目标：从 OpenClaw 的生产级架构中提炼出可直接借鉴的设计模式、核心抽象和实现思路，帮助你对现有框架进行系统性增强。

---

## 目录

1. [项目全局架构概览](#1-项目全局架构概览)
2. [依赖注入与运行时上下文](#2-依赖注入与运行时上下文)
3. [CLI 分层架构与命令注册](#3-cli-分层架构与命令注册)
4. [渠道/Channel 抽象层](#4-渠道channel-抽象层)
5. [插件/扩展系统](#5-插件扩展系统)
6. [消息路由与 Agent 绑定](#6-消息路由与-agent-绑定)
7. [Agent 运行器与沙箱](#7-agent-运行器与沙箱)
8. [Session 管理与持久化](#8-session-管理与持久化)
9. [Gateway 网关协议](#9-gateway-网关协议)
10. [Hook 事件系统](#10-hook-事件系统)
11. [Memory 记忆管理](#11-memory-记忆管理)
12. [Media 媒体管道](#12-media-媒体管道)
13. [自动回复与模板系统](#13-自动回复与模板系统)
14. [基础设施层关键设计](#14-基础设施层关键设计)
15. [重构检查清单](#15-重构检查清单)

---

## 1. 项目全局架构概览

OpenClaw 是一个多渠道 AI Agent 网关，核心设计哲学：**插件优先 + 配置驱动 + 可观测性默认开启**。

### 整体分层

```
┌─────────────────────────────────────────────────────┐
│                    CLI Layer                         │
│  Commander.js 命令注册 / 懒加载 / Pre-action Hooks  │
├─────────────────────────────────────────────────────┤
│              Gateway (WebSocket RPC)                 │
│  设备认证 / 帧协议 / 事件广播 / 方法路由            │
├─────────────────────────────────────────────────────┤
│              Agent Runner Layer                      │
│  沙箱隔离 / 技能快照 / 工具注册 / 模型分发          │
├─────────────────────────────────────────────────────┤
│         Channel Abstraction (Dock + Plugin)          │
│  统一接口 / 消息路由 / Allowlist / 线程管理          │
├─────────────────────────────────────────────────────┤
│            Plugin System (SDK + Registry)            │
│  发现 / 加载(jiti) / 生命周期钩子 / 配置校验        │
├─────────────────────────────────────────────────────┤
│        Infrastructure (Session/Memory/Media)         │
│  文件锁 / 缓存层 / 嵌入向量 / SSRF 防护            │
└─────────────────────────────────────────────────────┘
```

### 关键目录映射

| 目录 | 职责 | 你的框架应关注 |
|------|------|---------------|
| `src/cli/` | CLI 骨架、命令注册、Pre-action | 命令入口设计 |
| `src/commands/` | 具体命令实现 | 命令实现模式 |
| `src/channels/` | 渠道抽象、Dock、Capabilities | 多渠道接入抽象 |
| `src/plugins/` + `src/plugin-sdk/` | 插件系统核心 | 扩展机制 |
| `src/routing/` | Agent 路由绑定 | 消息分发 |
| `src/agents/` | Agent 运行、沙箱、技能 | Agent 执行引擎 |
| `src/config/sessions/` | Session 持久化 | 状态管理 |
| `src/gateway/` | WebSocket 网关 | 远程通信协议 |
| `src/hooks/` | 事件钩子系统 | 生命周期扩展点 |
| `src/memory/` | 记忆检索(FTS+向量) | 上下文记忆 |
| `src/media/` + `src/media-understanding/` | 媒体管道 | 多模态处理 |
| `src/auto-reply/` | 自动回复、模板、命令 | 消息处理管道 |
| `src/infra/` | 基础工具(网络、错误、事件) | 通用基础设施 |
| `extensions/` | 28+ 插件包 | 插件实例参考 |

---

## 2. 依赖注入与运行时上下文

### OpenClaw 做法

OpenClaw 使用**工厂函数**实现轻量 DI，避免引入 IoC 容器：

```typescript
// src/cli/deps.ts
export type CliDeps = {
  sendMessageWhatsApp: typeof sendMessageWhatsApp;
  sendMessageTelegram: typeof sendMessageTelegram;
  sendMessageDiscord: typeof sendMessageDiscord;
  // ... 每个渠道一个发送函数
};

export function createDefaultDeps(): CliDeps {
  return {
    sendMessageWhatsApp,
    sendMessageTelegram,
    sendMessageDiscord,
    // ...
  };
}
```

所有命令通过参数接收 `deps`，测试时可注入 mock：

```typescript
export async function agentCliCommand(
  opts: AgentCommandOptions,
  runtime: RuntimeEnv,    // 运行时环境（log/error/exit）
  deps: CliDeps           // 可替换依赖
): Promise<void> { ... }
```

### 你应借鉴的模式

1. **定义 `Deps` 类型接口** — 列出所有可替换的外部依赖（发送消息、调用模型、读写配置等）
2. **`createDefaultDeps()` 工厂** — 生产环境返回真实实现
3. **`createTestDeps()` 工厂** — 测试环境返回 mock/stub
4. **命令函数签名统一携带 `(opts, runtime, deps)`** — 方便单元测试，无需 monkey-patch
5. **`RuntimeEnv` 抽象** — 封装 `log()`, `error()`, `exit()` 等 IO 操作，测试时可静默

### 实施建议

```typescript
// 在你的框架中创建类似结构
export type AgentDeps = {
  callModel: (prompt: string, opts: ModelOpts) => Promise<ModelResponse>;
  sendMessage: (channel: string, target: string, payload: MessagePayload) => Promise<void>;
  loadConfig: () => Promise<AgentConfig>;
  persistSession: (key: string, data: SessionData) => Promise<void>;
  embedText: (text: string) => Promise<number[]>;
};

export function createDefaultDeps(): AgentDeps {
  return {
    callModel: realModelCall,
    sendMessage: realSendMessage,
    loadConfig: realConfigLoader,
    persistSession: realSessionStore,
    embedText: realEmbedding,
  };
}
```

---

## 3. CLI 分层架构与命令注册

### OpenClaw 做法

三层分离：**Program Builder → Command Registry → Command Implementation**

#### 层 1：Program Builder

```typescript
// src/cli/program/build-program.ts
export function buildProgram() {
  const program = new Command();
  const ctx = createProgramContext();
  configureProgramHelp(program, ctx);
  registerPreActionHooks(program, ctx.programVersion);
  registerProgramCommands(program, ctx, argv);
  return program;
}
```

#### 层 2：命令注册表（集中声明式注册）

```typescript
// src/cli/program/command-registry.ts
export type CommandRegistration = {
  id: string;
  register: (params: CommandRegisterParams) => void;
  routes?: RouteSpec[];  // 快速路径优化
};

export const commandRegistry: CommandRegistration[] = [
  { id: "setup",    register: ({ program }) => registerSetupCommand(program) },
  { id: "agent",    register: ({ program, ctx }) => registerAgentCommands(program, ctx) },
  { id: "subclis",  register: ({ program, argv }) => registerSubCliCommands(program, argv) },
  // ...
];
```

#### 层 3：懒加载优化

```typescript
// 只在命令被调用时才加载对应的 CLI 模块
export function registerSubCliCommands(program: Command, argv: string[]) {
  const primary = getPrimaryCommand(argv);
  if (primary) {
    const entry = entries.find(e => e.name === primary);
    if (entry) registerLazyCommand(program, entry);
    return;
  }
  // 否则注册所有命令的 lazy loader
  for (const entry of entries) registerLazyCommand(program, entry);
}
```

#### Pre-Action Hook（命令执行前统一拦截）

```typescript
program.hook("preAction", async (_thisCommand, actionCommand) => {
  emitCliBanner(programVersion);
  setVerbose(getVerboseFlag(argv));
  await ensureConfigReady({ runtime, commandPath });
  if (PLUGIN_REQUIRED_COMMANDS.has(commandPath[0])) {
    ensurePluginRegistryLoaded();
  }
});
```

### 你应借鉴的模式

1. **集中注册表** — 所有命令在一个数组/映射表中声明，避免散落在各模块
2. **懒加载** — 命令模块按需 `import()`，减少冷启动时间（尤其是插件命令）
3. **Pre-Action Hook** — 配置加载、权限校验、Banner 输出等横切关注点统一处理
4. **命令 ↔ 实现分离** — 注册层只做"接线"，不含业务逻辑；实际逻辑在 `src/commands/` 中

---

## 4. 渠道/Channel 抽象层

这是 OpenClaw 最值得借鉴的模块之一——它将 Telegram、Discord、Slack、Signal 等 10+ 渠道统一到一套接口下。

### 核心接口：ChannelPlugin

```typescript
// src/channels/plugins/types.plugin.ts
export type ChannelPlugin<ResolvedAccount = any> = {
  id: ChannelId;
  meta: ChannelMeta;                    // 显示名、图标、文档链接
  capabilities: ChannelCapabilities;     // 支持的能力声明

  // ---- 可选 Adapter（只实现你需要的） ----
  config:     ChannelConfigAdapter<ResolvedAccount>;   // 账户管理
  security?:  ChannelSecurityAdapter<ResolvedAccount>;  // DM 白名单策略
  outbound?:  ChannelOutboundAdapter;    // 发送消息（文本/媒体/投票）
  groups?:    ChannelGroupAdapter;       // 群聊策略（是否需要@提及）
  threading?: ChannelThreadingAdapter;   // 线程/回复模式
  messaging?: ChannelMessagingAdapter;   // 消息标准化
  directory?: ChannelDirectoryAdapter;   // 联系人/群列表
  commands?:  ChannelCommandAdapter;     // 原生命令（Slash Commands 等）
  streaming?: ChannelStreamingAdapter;   // 流式输出策略
  actions?:   ChannelMessageActionAdapter; // 消息操作（反应/编辑/撤回）
  setup?:     ChannelSetupAdapter;       // 初始配置向导
  pairing?:   ChannelPairingAdapter;     // 设备配对
  onboarding?: ChannelOnboardingAdapter; // 引导流程
  // ...
};
```

### Capabilities 能力声明

```typescript
export type ChannelCapabilities = {
  chatTypes: ("direct" | "group" | "channel" | "thread")[];
  polls?: boolean;
  reactions?: boolean;
  edit?: boolean;
  unsend?: boolean;
  reply?: boolean;
  threads?: boolean;
  media?: boolean;
  nativeCommands?: boolean;
  blockStreaming?: boolean;
};
```

### Dock：轻量级能力元数据

为了避免在共享代码中导入重量级的渠道实现，OpenClaw 设计了 **Dock** 层：

```typescript
// src/channels/dock.ts
export type ChannelDock = {
  id: ChannelId;
  capabilities: ChannelCapabilities;
  outbound?: { textChunkLimit?: number };
  streaming?: { defaultEnabled?: boolean };
  groups?: { resolveRequireMention: (...) => boolean };
  mentions?: { stripPatterns: RegExp[] };
  threading?: { resolveReplyToMode: (...) => "off" | "first" | "all" };
  // ...
};
```

**Dock 和 Plugin 的关系**：Dock 是 Plugin 的"轻量投影"——只包含配置路由、UI 渲染等共享代码需要的能力描述，不含实际的消息发送/接收逻辑。

### 你应借鉴的模式

1. **统一接口 + 可选 Adapter** — 每个渠道只实现需要的适配器，不强制全部实现
2. **能力声明（Capabilities）** — 用布尔标志位声明渠道支持什么功能，让通用代码按能力分支
3. **轻量投影（Dock）** — 共享代码不应 `import` 重型渠道模块；通过 Dock 层解耦
4. **配置驱动的账户管理** — `listAccountIds()`, `resolveAccount()`, `setAccountEnabled()` 统一管理多账户

### 实施建议

```typescript
// 定义你的 Channel 接口
export interface AgentChannel<TAccount = any> {
  id: string;
  meta: { name: string; icon: string };
  capabilities: {
    text: boolean;
    media: boolean;
    streaming: boolean;
    threads: boolean;
  };

  // 必须实现
  config: {
    listAccounts(cfg: Config): string[];
    resolveAccount(cfg: Config, accountId: string): TAccount;
  };

  // 可选
  send?: {
    text(ctx: SendContext, text: string): Promise<DeliveryResult>;
    media?(ctx: SendContext, media: MediaPayload): Promise<DeliveryResult>;
  };

  receive?: {
    subscribe(handler: InboundMessageHandler): Unsubscribe;
  };
}
```

---

## 5. 插件/扩展系统

### OpenClaw 的插件架构

#### 插件生命周期

```
发现(Discovery) → 加载清单(Manifest) → 运行时加载(jiti) → register() → 注册组件 → 就绪
```

#### 插件 API

```typescript
// 每个插件在 register() 中接收此 API
export type OpenClawPluginApi = {
  id: string;
  config: OpenClawConfig;
  pluginConfig?: Record<string, unknown>;
  runtime: PluginRuntime;
  logger: PluginLogger;

  // 注册方法 —— 按类型注册不同组件
  registerChannel(registration: ChannelRegistration): void;
  registerTool(factory: ToolFactory, opts: { names: string[] }): void;
  registerHook(events: string[], handler: HookHandler): void;
  registerHttpRoute(route: { path: string; handler: HttpHandler }): void;
  registerGatewayMethod(method: string, handler: RpcHandler): void;
  registerCli(registrar: CliRegistrar): void;
  registerService(service: ServiceDef): void;
  registerProvider(provider: ProviderDef): void;
  registerCommand(command: CommandDef): void;

  // 生命周期钩子
  on<K extends HookName>(hookName: K, handler: HookHandler<K>): void;
};
```

#### 典型插件结构

```
extensions/telegram/
├── package.json          # peerDeps: openclaw; openclaw.extensions: ["./index.ts"]
├── openclaw.plugin.json  # 清单（id, channels, configSchema）
├── index.ts              # 入口：export default { id, register(api) { ... } }
└── src/
    ├── channel.ts        # ChannelPlugin 实现
    ├── monitor.ts        # 入站消息监听
    ├── outbound.ts       # 出站消息发送
    └── runtime.ts        # 运行时状态
```

#### 插件注册表（Registry）

```typescript
// src/plugins/registry.ts — 所有插件组件的集中存储
export type PluginRegistry = {
  plugins: PluginRecord[];
  tools: PluginToolRegistration[];
  hooks: PluginHookRegistration[];
  channels: PluginChannelRegistration[];
  providers: PluginProviderRegistration[];
  gatewayHandlers: Record<string, GatewayRequestHandler>;
  httpHandlers: PluginHttpRegistration[];
  httpRoutes: PluginHttpRouteRegistration[];
  cliRegistrars: PluginCliRegistration[];
  services: PluginServiceRegistration[];
  commands: PluginCommandRegistration[];
  diagnostics: PluginDiagnostic[];
};
```

#### 内存插槽（Memory Slot）

特殊的插件类别——同一类型只允许一个激活：

```json
{
  "plugins": {
    "slots": {
      "memory": "memory-core"
    }
  }
}
```

### 你应借鉴的模式

1. **统一注册 API** — 插件通过一个 `api` 对象注册所有类型的组件（工具、钩子、HTTP 路由等），而不是多个不同入口
2. **清单文件（Manifest）** — `plugin.json` 声明式描述插件元数据和配置 Schema，支持加载前校验
3. **jiti 动态加载** — 支持 TypeScript 插件直接加载，无需编译步骤
4. **配置 Schema 校验** — 插件配置用 JSON Schema / Zod 校验，加载时验证
5. **插槽（Slot）机制** — 对互斥插件（如不同的 Memory 后端），只激活一个
6. **PluginRuntime** — 插件不直接访问内核 API，通过受限的 Runtime 接口交互

### 实施建议

```typescript
// 定义你的插件 API
export interface AgentPluginApi {
  id: string;
  config: AppConfig;
  logger: Logger;

  registerTool(tool: ToolDefinition): void;
  registerHook(event: string, handler: HookFn): void;
  registerChannel(channel: AgentChannel): void;
  registerProvider(provider: ModelProvider): void;
}

// 插件入口
export interface AgentPlugin {
  id: string;
  name: string;
  version?: string;
  configSchema?: ZodSchema;  // 或 JSON Schema
  register(api: AgentPluginApi): void;
}

// 加载器
export async function loadPlugins(pluginPaths: string[]): Promise<PluginRegistry> {
  const registry = createEmptyRegistry();
  for (const path of pluginPaths) {
    const mod = await import(path);  // 或用 jiti
    const plugin: AgentPlugin = mod.default;
    validateConfig(plugin.configSchema, getPluginConfig(plugin.id));
    const api = createPluginApi(plugin.id, registry);
    plugin.register(api);
  }
  return registry;
}
```

---

## 6. 消息路由与 Agent 绑定

### OpenClaw 做法

#### 路由解析

```typescript
// src/routing/resolve-route.ts
export function resolveAgentRoute(input: {
  cfg: OpenClawConfig;
  channel: string;
  accountId?: string;
  peer?: RoutePeer;       // DM 对象
  parentPeer?: RoutePeer; // 线程父消息（继承绑定）
  guildId?: string;       // Discord 服务器
  teamId?: string;        // Teams 团队
}): ResolvedAgentRoute
```

#### 匹配优先级

```
1. binding.peer       — 精确匹配（特定聊天/群绑定到特定 Agent）
2. binding.parentPeer — 线程父消息继承
3. binding.guild      — Discord 服务器级绑定
4. binding.team       — Teams 团队级绑定
5. binding.account    — 账户级绑定
6. default agent      — 默认 Agent 兜底
```

#### Agent 绑定配置

```typescript
export type AgentBinding = {
  agentId: string;
  match: {
    channel?: string;
    accountId?: string;
    peer?: { kind: "dm" | "group" | "channel"; id: string };
    guildId?: string;
    teamId?: string;
  };
};
```

### 你应借鉴的模式

1. **分级路由** — 从精确匹配到模糊匹配，逐级降级
2. **线程继承** — 子线程自动继承父消息的 Agent 绑定
3. **配置驱动绑定** — 不在代码中硬编码路由，通过配置文件声明式绑定
4. **多维匹配** — 支持 channel + account + peer + guild 组合匹配，覆盖复杂场景

---

## 7. Agent 运行器与沙箱

### OpenClaw 做法

#### 嵌入式运行器

```typescript
// src/agents/pi-embedded-runner/
export type EmbeddedPiRunResult = {
  payloads?: Array<{ text?: string; mediaUrl?: string }>;
  meta: {
    usage: { inputTokens: number; outputTokens: number };
    duration: number;
    stopReason: string;
    pendingToolCalls?: ToolCall[];
  };
  didSendViaMessagingTool?: boolean;
};
```

**执行车道（Lane）模型**：

```
                  ┌─ Lane "main" (串行, maxConcurrent=1)
消息入队 ──────>  ├─ Lane "cron" (并行, maxConcurrent=N)
                  └─ Lane "broadcast" (并行)
```

- 主车道保证同一 Session 的消息串行处理
- Cron 车道允许定时任务并行
- 背压检测（队列等待超过 2s 告警）

#### 沙箱隔离

```typescript
// src/agents/sandbox/
export type SandboxConfig = {
  scope: "per-agent" | "per-session" | "global";
  workspaceAccess: "none" | "read-only" | "read-write";
  browserSupport: boolean;
  toolPolicies: Record<string, "sandbox" | "host">;
};
```

#### 技能系统（Skills）

```markdown
<!-- 每个技能的 SKILL.md 前端样式 -->
---
name: web-search
install:
  brew: ripgrep
  npm: web-search-cli
env:
  - SEARCH_API_KEY
binary: rg
---

# Web Search 技能描述
使用 ripgrep 搜索...
```

技能在运行时组合为 "技能快照"（Skill Snapshot），注入到 Agent 的系统提示中。

### 你应借鉴的模式

1. **运行器接口标准化** — 定义统一的 `RunResult` 类型，包含输出、元数据（Token 用量、耗时、停止原因）
2. **执行车道** — 用命名队列隔离不同类型的任务，避免慢任务阻塞主流程
3. **沙箱策略** — Docker/子进程隔离，按 Agent/Session 粒度配置
4. **声明式技能** — 技能定义为 Markdown + frontmatter，无需编码
5. **技能快照** — 每次 Agent 运行前冻结可用技能集合，确保运行中不变

---

## 8. Session 管理与持久化

### OpenClaw 做法

#### 两级缓存

```
请求 → 内存缓存(TTL=45s) → 文件系统(JSON5) → 文件锁
```

```typescript
// src/config/sessions/store.ts
const SESSION_STORE_CACHE = new Map<string, SessionStoreCacheEntry>();

export async function withSessionStoreLock<T>(
  storePath: string,
  fn: () => Promise<T>
): Promise<T> {
  // .lock 文件 + 30s 过期锁自动清理
  // Unix: 原子写入（temp → rename）
}
```

#### Session 数据模型

```typescript
export type SessionEntry = {
  sessionId: string;
  updatedAt: number;

  // 执行状态
  thinkingLevel?: string;
  modelOverride?: string;
  providerOverride?: string;

  // 路由关联
  channel?: string;
  lastChannel?: string;
  lastTo?: string;

  // 队列行为
  queueMode?: "steer" | "followup" | "collect" | "interrupt";
  queueDebounceMs?: number;

  // Token 计量
  inputTokens?: number;
  outputTokens?: number;
  totalTokens?: number;

  // 快照
  skillsSnapshot?: SessionSkillSnapshot;
};
```

#### 对话历史

完整的对话历史**不存在 Session 中**，而是作为 **JSONL 追加日志** 独立存储：

```
~/.openclaw/agents/<agentId>/sessions/<sessionKey>.jsonl
```

Session 只存"元数据"，JSONL 存"完整对话 transcript"——这是关键设计：

- **Session 读写频繁**，保持小体积
- **Transcript 只追加**，无并发写入冲突
- **压缩/清理**可独立进行

### 你应借鉴的模式

1. **元数据与历史分离** — Session 存配置/状态，Transcript 存完整对话
2. **文件锁保护写入** — 多进程/多 Agent 安全（`.lock` 文件 + 过期清理）
3. **内存缓存 + TTL** — 减少磁盘 IO，mtime 校验保证一致性
4. **原子写入** — `write(tmp) + rename(tmp, target)` 避免半写入
5. **追加式日志** — 对话历史使用 JSONL 追加，永不覆盖

---

## 9. Gateway 网关协议

### OpenClaw 做法

#### WebSocket 握手

```
Client → Gateway:  WebSocket Connect
Gateway → Client:  { type: "event", event: "connect.challenge", nonce: "xxx" }
Client → Gateway:  { type: "request", method: "connect", params: { device, auth, nonce } }
Gateway → Client:  { type: "response", result: { ok: true } }
```

#### 帧格式

```typescript
type GatewayFrame =
  | { type: "request";  id: string; method: string; params?: unknown }
  | { type: "response"; id: string; result?: unknown; error?: GatewayError }
  | { type: "event";    event: string; payload?: unknown };
```

#### 核心方法分类（~80 个 RPC 方法）

| 类别 | 方法示例 | 用途 |
|------|---------|------|
| 配置 | `config.get`, `config.set`, `config.patch` | 远程配置管理 |
| 会话 | `sessions.list`, `sessions.patch`, `sessions.reset` | Session 操作 |
| 聊天 | `chat.send`, `chat.history`, `chat.abort` | 消息收发 |
| Agent | `agent` (run), `agents.list` | Agent 执行管理 |
| 技能 | `skills.status`, `skills.install` | 技能管理 |
| 设备 | `device.register`, `device.verify` | 设备配对认证 |

#### 认证策略

- **Token**: 共享密钥
- **Password**: 密码验证
- **Tailscale**: 受信代理头
- **Device Signature**: 非对称签名证明

### 你应借鉴的模式

1. **帧协议设计** — Request/Response/Event 三类帧，`id` 字段关联请求与响应
2. **方法命名空间** — `category.action` 格式（如 `sessions.list`），清晰且可扩展
3. **Challenge-Response 认证** — 握手阶段用 nonce 防重放
4. **事件广播** — 服务端可主动推送事件（如 Agent 执行进度）到所有客户端
5. **速率限制 + 缓冲区** — 每连接最大缓冲 8MB，防止慢客户端拖垮服务

---

## 10. Hook 事件系统

### OpenClaw 做法

```typescript
// src/hooks/types.ts
export type InternalHookEvent = {
  type: "command" | "session" | "agent" | "gateway";
  action: string;      // "new", "reset", "bootstrap", ...
  sessionKey: string;
  context: Record<string, unknown>;
  timestamp: Date;
  messages: string[];   // Hook 可向用户推送消息
};
```

#### 14 个生命周期钩点

| 钩点 | 触发时机 | 典型用途 |
|------|---------|---------|
| `before_agent_start` | Agent 执行前 | 修改系统提示 |
| `agent_end` | Agent 执行后 | 日志/计费 |
| `message_received` | 收到消息 | 过滤/转换 |
| `message_sending` | 发送前 | 内容审查 |
| `message_sent` | 发送后 | 记录/通知 |
| `before_tool_call` | 工具调用前 | 审批/拦截 |
| `after_tool_call` | 工具调用后 | 结果转换 |
| `session_start` | Session 开始 | 初始化上下文 |
| `session_end` | Session 结束 | 清理资源 |
| `before_compaction` | 上下文压缩前 | 保存关键信息 |
| `after_compaction` | 上下文压缩后 | 验证压缩结果 |
| `gateway_start` | 网关启动 | 初始化服务 |
| `gateway_stop` | 网关停止 | 优雅关闭 |
| `tool_result_persist` | 工具结果持久化前 | 脱敏/过滤 |

#### Hook 发现与加载

```
1. 内置钩子:   src/hooks/bundled/
2. 工作区钩子: ~/.openclaw/hooks/
3. 插件钩子:   extensions/*/（通过 api.registerHook()）
```

### 你应借鉴的模式

1. **丰富的生命周期点** — 在 Agent 执行的每个关键阶段都暴露钩子
2. **Hook 可修改事件** — 不仅是通知，Hook 可以修改 `event.messages` 或 `event.context`
3. **多源发现** — 内置 + 工作区 + 插件三层钩子来源
4. **优先级排序** — Hook 支持 `priority` 控制执行顺序
5. **与 Session 关联** — 每个 Hook 事件都携带 `sessionKey`，便于追踪

---

## 11. Memory 记忆管理

### OpenClaw 做法

#### 混合检索架构

```
查询 → ┬─ 全文检索 (FTS5/SQLite) → 关键词匹配结果
       └─ 向量检索 (sqlite-vec)  → 语义相似结果
              ↓
         BM25 混合排名 → Top-K 结果
```

#### 嵌入提供者（自动降级）

```
用户首选 → OpenAI → Gemini → Voyage → 本地 (node-llama-cpp)
```

如果主提供者失败，自动降级到次选，带指数退避重试。

#### 数据源

```typescript
type MemorySource = "memory" | "sessions";
// "memory": 用户手动维护的 .md 文件
// "sessions": 自动索引的对话 transcript
```

#### 文件监听 + 增量同步

```typescript
async sync(params?: {
  reason?: "session-start" | "search" | "manual";
  force?: boolean;
  progress?: (update: ProgressUpdate) => void;
}): Promise<void>

// 监听文件系统变更 + 5s 防抖
// Session 文件单独监听，增量检测
```

#### 分块策略

- **Markdown 感知** — 按标题拆分，保留结构
- **可配置大小** — chunk size + overlap
- **摘要提取** — 每个 chunk 生成 snippet 用于搜索结果展示

### 你应借鉴的模式

1. **混合检索** — FTS + 向量双路检索，BM25 融合排名
2. **多提供者降级** — 嵌入服务自动 fallback，不依赖单一供应商
3. **增量同步** — 文件系统监听 + 防抖，避免全量重建
4. **Markdown 感知分块** — 按语义边界（标题、段落）而非固定字数拆分
5. **SQLite 一体化** — FTS5 + sqlite-vec 在同一数据库中，简化部署

### 实施建议

```typescript
export interface MemoryManager {
  search(query: string, opts?: { topK?: number }): Promise<MemoryResult[]>;
  sync(opts?: { force?: boolean }): Promise<void>;
  addDocument(path: string, content: string): Promise<void>;
  removeDocument(path: string): Promise<void>;
}

// 建议最小实现
export class HybridMemoryManager implements MemoryManager {
  private fts: SQLiteFTS;     // 全文检索
  private vec: SQLiteVec;     // 向量检索
  private embedder: EmbeddingProvider; // 可替换的嵌入提供者

  async search(query: string, opts?: { topK?: number }) {
    const [ftsResults, vecResults] = await Promise.all([
      this.fts.search(query),
      this.vec.search(await this.embedder.embed(query)),
    ]);
    return mergeWithBM25(ftsResults, vecResults, opts?.topK ?? 10);
  }
}
```

---

## 12. Media 媒体管道

### OpenClaw 做法

#### 三阶段管道

```
入站: 接收 → MIME 检测 → UUID 命名存储 → 路径映射
理解: 能力检测 → 提供者选择 → Fallback 链 → 决策元数据
出站: 分块 → 格式转换 → 渠道适配 → 投递
```

#### Media Understanding 的决策树

```typescript
async function runCapability(capability: "image" | "audio" | "video") {
  // 1. 检查全局是否启用
  if (!isCapabilityEnabled(capability)) return skip("disabled");

  // 2. 检查作用域策略（按渠道/聊天类型）
  const scope = resolveScopeDecision({ channel, chatType });
  if (scope === "deny") return skip("scope-deny");

  // 3. 选择附件
  const attachments = selectAttachments(capability);

  // 4. 自动检测模型（级联选择）
  const model = autoDetectModel(capability);

  // 5. 执行 Fallback 链
  for (const provider of fallbackChain) {
    const result = await provider.process(attachments, model);
    if (result.ok) return result;
    // 记录失败原因，继续下一个
  }

  return fail("all-providers-exhausted");
}
```

#### 决策元数据

每个操作都返回完整的决策链，便于调试：

```typescript
{
  outcome: "success" | "skipped" | "disabled" | "scope-deny",
  attachments: [{
    attachmentIndex: 0,
    attempts: [
      { provider: "openai", model: "gpt-4o", outcome: "timeout" },
      { provider: "gemini", model: "gemini-pro", outcome: "success" }
    ],
    chosen: { provider: "gemini", model: "gemini-pro" }
  }]
}
```

### 你应借鉴的模式

1. **按能力路由** — 不按提供者路由，而是按能力（image/audio/video）路由，让系统自动选择提供者
2. **Fallback 链 + 决策元数据** — 每次尝试都记录原因，方便排查
3. **作用域门控（Scope Gating）** — 每个外部操作都检查策略后再执行
4. **SSRF 防护** — 媒体下载时做域名解析保护，防止内网探测
5. **UUID 命名 + 清理** — 文件名随机化防路径遍历，异步清理临时文件

---

## 13. 自动回复与模板系统

### OpenClaw 做法

#### 消息上下文（MsgContext）

```typescript
export type MsgContext = {
  Body?: string;           // 原始消息
  BodyForAgent?: string;   // 包含历史的完整上下文
  From?: string;           // 发送者
  To?: string;             // 接收者
  SessionKey?: string;     // 会话标识
  Provider?: string;       // 渠道类型

  MediaPath?: string;      // 附件本地路径
  MediaUrl?: string;       // 附件 URL
  MediaType?: string;      // MIME 类型

  GroupSubject?: string;   // 群名
  GroupMembers?: string;   // 群成员列表

  CommandAuthorized?: boolean; // 命令权限
};
```

#### 模板插值

```typescript
export function applyTemplate(str: string, ctx: TemplateContext): string {
  return str.replace(/{{\s*(\w+)\s*}}/g, (_, key) =>
    formatTemplateValue(ctx[key])
  );
}

// 使用示例
"你好 {{From}}，你的消息已收到" → "你好 user123，你的消息已收到"
```

#### 命令系统

```typescript
// 静态命令: /new, /model, /reset, /bash, /tts
export function listChatCommands(): ChatCommandDefinition[]

// 动态技能命令: /skillname → 分发到对应工具
function buildSkillCommandDefinitions(skills): ChatCommandDefinition[]

// 命令权限
export type CommandAuthorization = {
  ownerList: string[];        // 配置的白名单
  senderId?: string;          // 实际发送者
  senderIsOwner: boolean;     // 是否为所有者
  isAuthorizedSender: boolean; // 是否已授权
};
```

### 你应借鉴的模式

1. **丰富的消息上下文** — 把所有元信息（渠道、群组、媒体等）统一打包为 Context
2. **模板系统** — 支持 `{{Placeholder}}` 插值的自动回复模板
3. **静态 + 动态命令** — 内置命令 + 插件/技能注册的动态命令
4. **三级权限** — 白名单 + 渠道管理员 + 上下文推导

---

## 14. 基础设施层关键设计

### Agent 事件流

```typescript
// src/infra/agent-events.ts
export type AgentEventPayload = {
  runId: string;
  seq: number;        // 单调递增序号
  stream: "lifecycle" | "tool" | "assistant" | "error";
  ts: number;
  data: Record<string, unknown>;
  sessionKey?: string;
};
```

所有 Agent 活动发射到事件总线，客户端（UI/日志/监控）按需订阅。

### 出站消息统一分发

```typescript
// src/infra/outbound/deliver.ts
export type OutboundDeliveryResult = {
  channel: string;
  messageId: string;
  chatId?: string;
  meta?: Record<string, unknown>;
};
```

统一的 `sendText()` / `sendMedia()` 接口，按渠道自动分发到对应适配器。

### SSRF 防护

```typescript
// src/infra/net/ssrf.ts
// 下载外部资源前：
// 1. DNS 解析域名
// 2. 检查 IP 是否为内网地址 (10.x, 172.16.x, 192.168.x, 127.x)
// 3. 拒绝内网访问
```

### 原子文件操作

```typescript
// Unix: write(tmpFile) → rename(tmpFile, targetFile) = 原子操作
// Windows: 直接写入（rename 不保证原子性）
```

---

## 15. 重构检查清单

以下是你重构内部 Agent 框架时的优先级检查清单：

### P0: 核心架构

- [ ] **依赖注入** — 实现 `createDefaultDeps()` / `createTestDeps()` 模式
- [ ] **Session 元数据与对话历史分离** — Session 存状态，JSONL 存 transcript
- [ ] **统一消息上下文（MsgContext）** — 所有渠道的入站消息标准化为统一结构
- [ ] **Agent 运行器标准化** — 定义 `AgentRunResult` 类型（输出 + 元数据 + Token 用量）

### P1: 扩展性

- [ ] **Channel 接口 + Capabilities** — 定义统一渠道接口，能力用布尔标志声明
- [ ] **插件系统** — 实现 `register(api)` 模式，支持工具/钩子/渠道/命令注册
- [ ] **Hook 事件系统** — 在 Agent 执行的关键阶段暴露生命周期钩子
- [ ] **消息路由** — 支持多 Agent + 分级路由绑定

### P2: 智能增强

- [ ] **Memory 混合检索** — FTS + 向量检索 + BM25 融合
- [ ] **Media Understanding 管道** — 能力路由 + Fallback 链 + 决策元数据
- [ ] **技能系统** — 声明式 Markdown 技能定义 + 技能快照
- [ ] **自动回复模板** — `{{Placeholder}}` 插值 + 命令检测

### P3: 通信与部署

- [ ] **WebSocket 网关协议** — Request/Response/Event 帧 + Challenge-Response 认证
- [ ] **执行车道** — 命名队列隔离不同类型任务
- [ ] **沙箱隔离** — Docker 容器级别的 Agent 执行隔离

### P4: 可靠性

- [ ] **文件锁 + 原子写入** — Session Store 并发安全
- [ ] **多提供者降级** — 模型调用 / 嵌入服务自动 fallback
- [ ] **SSRF 防护** — 外部资源下载前 IP 校验
- [ ] **事件流可观测性** — 所有 Agent 活动带 runId + seq 序号

---

## 消息处理全链路（End-to-End Flow）

```
1. 用户在 Telegram 发送消息
   ↓
2. Telegram Bot 将消息推送到 Gateway (REST/WebSocket)
   ↓
3. Gateway 路由到消息分发器 (auto-reply/dispatch)
   ↓
4. 构建 MsgContext（入站数据 + Session 元数据）
   ↓
5. 命令检测 (/new, /model, 或普通消息)
   ↓
6. 权限校验（发送者是否在 allowFrom 白名单中？）
   ↓
7. Session 解析（找到对应 Agent 的 Session，或创建新的）
   ↓
8. 执行 before_agent_start 钩子（修改系统提示等）
   ↓
9. Agent Runner 执行:
   - 加载对话历史（JSONL transcript）
   - 注入系统提示（bootstrap + skills + tools）
   - 查询 Memory（如果启用）
   - 配置沙箱（如果需要）
   ↓
10. Agent 运行，发射事件（工具调用、流式文本）
    ↓
11. 执行 agent_end 钩子（日志/计费）
    ↓
12. 回复分发器格式化响应:
    - 按渠道约束分块（字符限制、媒体格式）
    - 选择投递方式（直连/Gateway）
    ↓
13. 投递到渠道（Telegram API / Discord API / ...）
    ↓
14. 执行 message_sent 钩子
    ↓
15. 持久化: Session 元数据更新 + Transcript 追加
```

---

> **给内部 Claude 的提示**：以上每个模块都可以独立借鉴。建议按检查清单的 P0→P4 优先级逐步实施，先搭好核心架构（DI、Session、MsgContext、RunResult），再叠加扩展性（插件、Hook、路由），最后增强智能（Memory、Media）和可靠性（锁、降级、监控）。
>
> 关键原则：**插件优先**（连核心渠道都是插件）、**配置驱动**（路由/权限/策略都通过配置声明）、**可观测性默认开启**（决策元数据、事件流、审计日志）。
