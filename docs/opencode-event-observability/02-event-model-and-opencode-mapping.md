# 设计 2：事件模型与 OpenCode 映射

## 统一事件模型

统一事件模型建议命名为 `ObservationEvent`。它既能表达点事件，也能表达 span 生命周期。

```ts
type ObservationEventKind =
  | "session"
  | "message"
  | "agent"
  | "tool"
  | "permission"
  | "todo"
  | "file"
  | "diff"
  | "error"
  | "system"

type ObservationPhase =
  | "instant"
  | "start"
  | "update"
  | "end"
  | "error"

interface ObservationEvent {
  schemaVersion: 1
  eventId: string
  runtime: "opencode"
  kind: ObservationEventKind
  phase: ObservationPhase
  name: string
  timestamp: string
  sequence: number

  traceId: string
  sessionId: string
  parentSessionId?: string
  messageId?: string
  partId?: string

  spanId?: string
  parentSpanId?: string

  actor?: {
    type: "user" | "assistant" | "agent" | "subagent" | "tool" | "system"
    id?: string
    name?: string
    model?: string
  }

  subject?: {
    type: string
    id?: string
    name?: string
  }

  status?: "running" | "success" | "error" | "cancelled" | "waiting"

  timing?: {
    startedAt?: string
    endedAt?: string
    durationMs?: number
  }

  metrics?: {
    inputTokens?: number
    outputTokens?: number
    costUsd?: number
    latencyMs?: number
  }

  links?: {
    relatedEventIds?: string[]
    childSessionIds?: string[]
    filePaths?: string[]
  }

  payload: unknown
  raw: {
    sourceEvent: string
    input?: unknown
    output?: unknown
  }
}
```

## OpenCode hook 映射

### session.created

映射为：

```text
kind=session
phase=start
```

行为：

- 创建或确认 `traceId`。
- 如果能从 session 或补全 API 得到 parent，则写入 `parentSessionId`。
- 主 session 是 root trace。
- child session 归入同一 trace。

### session.status / session.updated

映射为：

```text
kind=session
phase=update
```

用于更新状态、标题、当前 agent、模型等可变字段。

### session.idle

映射为：

```text
kind=session
phase=end
```

用于结束一次 session span，计算 duration。

### session.error

映射为：

```text
kind=error
phase=error
```

同时更新 session 状态。

### message.updated

映射为：

```text
kind=message
phase=update
```

保存：

- message metadata
- role
- agent/model
- part 摘要

完整 message 可在必要时通过 server API 补全，避免 hook 阻塞。

### message.part.updated / message.part.removed

映射为更细的 message part 事件，用于复盘：

- 工具调用片段
- 文本流式更新
- 推理片段
- 结果片段

### tool.execute.before

映射为：

```text
kind=tool
phase=start
```

行为：

- 生成或推导 `spanId`。
- 记录 tool name。
- 记录 args 摘要。
- 关联 message/session。
- 敏感字段脱敏后进入 SQLite。
- 原始 payload 可按配置写 JSONL。

### tool.execute.after

映射为：

```text
kind=tool
phase=end
```

与 before 配对，记录：

- result/error
- duration
- 文件路径影响
- 退出状态

### permission.asked

映射为：

```text
kind=permission
phase=start
status=waiting
```

用于显示“卡在哪里、为什么要权限”。

### permission.replied

映射为：

```text
kind=permission
phase=end
```

记录 allow/deny，以及对应 tool span 或 session。

### todo.updated

映射为：

```text
kind=todo
phase=update
```

保存 todo snapshot，同时派生 todo item 的 created/started/completed 状态变化，用于 UI 时间线。

### file.edited

映射为：

```text
kind=file
phase=instant
```

记录：

- 文件路径
- 操作类型
- 关联 tool/message/session

diff 详情可以通过 `session.diff` 或 server API 补全。

### session.diff

映射为：

```text
kind=diff
phase=update
```

作为会话级文件改动快照，用于展示“这一步导致了哪些代码变化”。

## 关联策略

第一版不强行完美还原所有因果链，而是用三层关联。

### 强关联

优先使用 hook payload 中已有字段：

- `sessionId`
- `messageId`
- `toolCallId`
- `partId`

### 时间窗口关联

在同一 session 中按 id 优先、时间邻近兜底：

- `tool.before -> tool.after`
- `permission.ask -> permission.reply`

### 补全关联

定时或 session idle 时调用 OpenCode server API 拉取：

- children
- messages
- diff
- todo

用于修正 parent-child、message-tool、file-diff 关系。

## 数据质量标记

UI 和 API 必须诚实标记关系来源：

- `raw`：来自 OpenCode hook 的强关联事件。
- `enriched`：通过 server API 补全。
- `inferred`：按时间窗口或启发式推断。

## 第一版成功标准

打开一个 session 后，可以看清：

```text
用户请求
-> 主 agent 思考/消息
-> subagent child session
-> tool 调用
-> 权限请求与响应
-> 文件改动/todo
-> 最终回复
```

即使个别边是推断出来的，也必须在 UI 标注为 `inferred`。
