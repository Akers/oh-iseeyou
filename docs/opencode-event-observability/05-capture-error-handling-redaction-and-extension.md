# 设计 5：采集流程、错误处理、安全脱敏和扩展接口

## 采集流程

第一版运行时流程：

```text
OpenCode hook fires
  -> adapter.capture(raw event)
  -> normalize to ObservationEvent[]
  -> redact payload
  -> assign sequence / ids / trace relation
  -> write JSONL
  -> project to SQLite
  -> schedule enrichment if needed
```

## 成对事件处理

对 `tool.execute.before/after`、`permission.asked/replied` 这类成对事件，Collector 维护本地 in-memory pending map：

```ts
pendingToolSpans: Map<string, SpanDraft>
pendingPermissionSpans: Map<string, SpanDraft>
```

key 优先用 OpenCode payload 里的稳定 id。没有 id 时使用：

```text
sessionId + messageId + toolName + normalizedArgsHash + nearestTimestamp
```

这样第一版能跑起来，同时把不确定关系标为 `inferred=true`。

## 补全流程

有些信息 hook 当下拿不到或不完整，使用异步 enrichment：

```text
session.created/status/message.updated/tool.after/session.idle
  -> enqueue enrichment job
  -> call OpenCode client/server API
  -> update sessions/messages/diff/children projection
```

补全优先级：

1. `session.idle` 后补全 children、messages、diff、todos。
2. `session.error` 后补全 error context。
3. `message.updated` 节流补全 message parts。
4. UI 打开 run 时可触发一次 lazy refresh。

补全失败不影响主采集，只记录：

```text
kind=system
name=enrichment.failed
```

或写入 collector diagnostics。

## 错误处理

采集插件不能影响 OpenCode 正常工作，这是硬约束。

### JSONL 写失败

记录到 OpenCode structured log，禁用当前文件写入一小段时间，避免每个事件都报错。

### SQLite 写失败

不阻塞 hook。保留 JSONL，标记需要 replay。

### normalize 失败

写一条 `system.normalize.failed` 到 fallback JSONL，带错误摘要和 raw event type。

### disk full

进入 degraded mode，只保留内存最近 N 条并提示。

### schema migration 失败

不自动破坏旧库。创建 `.failed-migration` 标记，让用户 replay 到新库。

### plugin 自身异常

所有 hook 外层 `try/catch`。绝不把异常抛回 OpenCode，除非用户显式开启 `failOpen=false` 的开发模式。

## 脱敏策略

默认启用 conservative redaction。SQLite 只放可展示摘要，JSONL 原始 payload 也会按配置脱敏。

默认脱敏字段：

```text
api_key, token, authorization, cookie, password, secret,
PRIVATE KEY, .env 内容, bearer token,
路径中的用户主目录可选替换为 ~
```

工具参数与输出分三层：

```ts
captureLevel: "metadata" | "summary" | "raw"
```

第一版默认：

- tool args：summary
- tool result：summary
- messages：preview
- diffs：summary + 文件路径
- raw JSONL：redacted raw

用户可以在项目配置中提高采集级别，但 UI 要明显标出 raw payload 风险。

## 扩展接口

未来扩展重点放在四个接口。

### RuntimeAdapter

接不同 agent runtime：

```ts
interface RuntimeAdapter {
  runtime: string
  normalize(raw: RuntimeEvent): ObservationEvent[]
  enrich?(ctx: EnrichmentContext): Promise<ObservationPatch[]>
}
```

### StorageDriver

允许以后把 SQLite 换成 Postgres 或远端服务：

```ts
interface StorageDriver {
  appendRaw(event: ObservationEnvelope): Promise<void>
  project(events: ObservationEvent[]): Promise<void>
  query: QueryPort
}
```

### Exporter

对接外部观测平台：

```ts
interface Exporter {
  name: string
  enabled: boolean
  exportBatch(events: ObservationEvent[]): Promise<void>
}
```

预留实现：

```text
otel-exporter
langfuse-exporter
sentry-exporter
phoenix-exporter
json-exporter
markdown-exporter
mermaid-exporter
```

### RelationResolver

集中处理因果关系推断：

```ts
interface RelationResolver {
  resolve(event: ObservationEvent, state: RelationState): RelationPatch[]
}
```

这样后续如果 OpenCode payload 变丰富，或者接入其他 runtime，只改 resolver/adapter，不动 UI。

## 配置

建议第一版配置：

```json
{
  "ohISeeYou": {
    "enabled": true,
    "storageDir": ".opencode/oh-iseeyou",
    "captureLevel": "summary",
    "redact": true,
    "sqlite": true,
    "jsonl": true,
    "enrichment": true,
    "serverUrl": "http://localhost:4096",
    "ui": {
      "enabled": true,
      "port": 43111
    },
    "exporters": []
  }
}
```

## 可测试性

每一层都可单独测：

- adapter fixture：OpenCode raw event -> ObservationEvent
- relation resolver：before/after、parent/child、permission/tool 关联
- storage replay：JSONL -> SQLite projection
- UI query：trace timeline 排序、session tree、critical path filter
- redaction：敏感字段不会进入 SQLite 展示字段
