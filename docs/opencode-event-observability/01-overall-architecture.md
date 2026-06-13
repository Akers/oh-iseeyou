# 设计 1：总体架构

## 目标

第一版做成一个 OpenCode 本地观测插件包，但内部边界按“未来可拆成独立 collector daemon”的方式设计。

核心目标是让一次 OpenCode 任务可以被复盘为清晰的事件流：

```text
用户请求
-> 主 session 创建
-> assistant/message 更新
-> todo 变化
-> tool 调用开始/结束
-> permission asked/replied
-> file edited / session diff
-> subagent child session 创建与结束
-> 最终 assistant 回复
```

## 架构图

```text
OpenCode Plugin Hooks
  -> OpenCodeRuntimeAdapter
  -> CollectorCore
  -> RawEventStore(JSONL)
  -> ProjectionStore(SQLite)
  -> Local Query API
  -> Timeline Replay UI
```

## 模块边界

### OpenCode Plugin Adapter

负责接 OpenCode plugin hooks，例如：

- `session.created`
- `session.status`
- `session.idle`
- `session.error`
- `message.updated`
- `message.part.updated`
- `message.part.removed`
- `permission.asked`
- `permission.replied`
- `todo.updated`
- `file.edited`
- `tool.execute.before`
- `tool.execute.after`

它只知道 OpenCode 的事件结构，不直接关心 UI 或数据库 schema。

### Runtime Adapter 抽象层

定义统一接口，隔离不同 agent runtime 的原始事件形态：

```ts
interface RuntimeAdapter {
  runtime: "opencode" | string
  normalize(raw: RuntimeEvent): ObservationEvent[]
  enrich?(event: ObservationEvent): Promise<ObservationEvent>
}
```

以后扩展 Codex、Claude Code、LangGraph、MCP executor 时，只新增 adapter，不改 collector 和 UI 主体。

### Collector Core

Collector Core 负责：

- 分配 `eventId`、`traceId`、`spanId`、`sequence`。
- 补齐 `sessionId`、`parentSessionId`、`messageId`、`partId`。
- 关联 before/after 事件。
- 识别 tool span、permission span、session span。
- 维护 parent-child session 关系。
- 执行脱敏、摘要生成和采样策略。

### 双写存储

JSONL 是原始事件审计日志，逐行追加，不因 schema 变化丢信息。

SQLite 是投影索引，用于 UI 查询：

- timeline
- session tree
- tool calls
- messages
- files
- diffs
- permissions
- todos

### Local Query API + UI

第一版提供本地只读 API 和 Web UI。UI 重点不是监控大盘，而是复盘某次任务如何发生：

- 时间线
- agent/subagent 树
- 工具调用详情
- 权限决策
- todo 变化
- 文件改动
- 消息上下文

### Exporter 预留

第一版只定义接口，不默认打开：

```ts
interface EventExporter {
  name: string
  export(events: ObservationEvent[]): Promise<void>
}
```

未来可接：

- OpenTelemetry
- Langfuse
- Sentry
- Phoenix
- JSON
- Markdown
- Mermaid

## 第一版形态

第一版是单包本地 MVP：

```text
OpenCode Plugin Adapter
  -> Event Normalizer
  -> Event Bus
  -> JSONL Raw Store
  -> SQLite Projection Store
  -> Query API / Static UI
  -> Exporters: OTel / Langfuse / Sentry / JSON
```

未来如果要变成独立 daemon，可以把 `Event Bus + Stores + Query API` 挪出去，OpenCode plugin 退化为薄采集 adapter。

## 设计结论

采用“插件内采集 + 本地 collector 库 + 内置 UI”，同时保持 daemon-shaped 边界。这条路线能最快落地，又不会把未来多 runtime 观测、外部 exporter、远端存储的扩展路径锁死。
