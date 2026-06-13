# 设计 4：UI 信息架构与回放交互

## UI 定位

第一版 UI 不做“大盘监控”，只做单次任务复盘。

它要让人快速回答三件事：

1. 这次任务发生了什么？
2. 哪一步触发了哪个 agent/subagent/tool/file/todo？
3. 为什么某一步失败、跑偏或需要权限？

## 页面结构

```text
Runs 列表
  -> Run 详情
       左侧：Session / Agent 树
       中间：双侧事件时间线
            时间线轴居中
            Agent / Subagent 事件在轴左侧
            User 事件在轴右侧
       右侧：事件详情面板
       底部/切换页：Files / Todos / Permissions / Messages
```

## Runs 列表

展示最近任务：

```text
时间 | 项目 | 标题 | 状态 | 耗时 | sessions | tools | files | errors
```

支持基础筛选：

- 项目
- 状态
- 时间
- 关键词

第一版不做复杂搜索，只做 SQLite `like` 和基础 filter。

## Run 详情顶部

顶部显示：

```text
标题 / traceId
项目路径
开始时间 - 结束时间 / 总耗时
状态：running / success / error / cancelled
统计：sessions、tools、files、permissions、todos、errors
```

性能和成本字段先展示为小号 metadata：

- token
- 模型
- duration
- tool latency

如果没有数据，不占主视觉。

## 左侧 Session / Agent 树

树结构来自 `sessions.parent_session_id`：

```text
root session - build agent
  ├─ child session - code-reviewer
  ├─ child session - docs-writer
  └─ child session - test-runner
```

点击 session 会过滤中间时间线。

每个节点展示：

- 状态
- 耗时
- 工具数
- 错误数

subagent session 要明显标出“由哪个 message/tool/task 触发”。如果只是推断，则显示 `inferred` 标记。

## 中间双侧事件时间线

这是第一版核心。按 `timestamp + sequence` 排序，事件分组显示：

```text
Agent / Subagent side                  Timeline axis                  User side
Orchestrator thinking                  12:00:01                       user message
Orchestrator ToolCall: read            12:00:04
Orchestrator permission requested      12:00:07
Orchestrator ToolCall: bash completed  12:00:11
Orchestrator file edited src/foo.ts    12:00:12
Fixer subagent started                 12:00:18
Fixer ToolCall: write                  12:00:22
Reviewer ToolCall: read                12:00:22
Orchestrator final message             12:00:45
```

时间线不是简单列表，而是居中轴布局：

- 中间是一条纵向时间线轴，时间戳锚定在轴上。
- Agent、主 agent 工具调用、subagent、系统执行事件放在时间线左侧。
- 用户消息和用户触发事件放在时间线右侧。
- 点击任意事件卡片后，右侧事件详情面板展示完整上下文。
- 时间线区域本身保持为页面主视觉；右侧详情面板可以固定、抽屉式或可折叠，但不能挤掉时间线的中心地位。

事件类别：

- session：结构事件
- message：对话事件
- tool：执行事件
- permission：等待/决策事件
- file/diff：代码变化
- todo：计划变化
- error：高亮

视觉风格保持克制，重点是可扫描、可过滤、可定位。

## Agent 与 Subagent 事件呈现

Agent 事件标题必须包含具体 agent 名称和动作，而不是笼统显示 `Assistant`。

标题格式建议：

```text
<AgentName> thinking
<AgentName> message
<AgentName> ToolCall: <toolName>
<AgentName> Permission: <decision or waiting>
<AgentName> FileEdit: <path>
<AgentName> Todo: <status>
<AgentName> error
```

示例：

```text
Orchestrator thinking
Orchestrator ToolCall: read
Orchestrator ToolCall: bash
Fixer ToolCall: write
Reviewer ToolCall: read
```

主 agent 和 subagent 必须有不同样式，以便用户一眼区分执行归属：

- 主 agent 事件使用主事件卡样式，例如实线边框、更高视觉权重、agent 名称作为标题前缀。
- subagent 事件使用从属事件卡样式，例如左侧细色条、轻量背景、subagent badge、父 session 提示。
- subagent 事件需要显示所属 child session、agent name、触发来源。如果触发来源是推断关系，则显示 `inferred`。
- 不允许把所有 subagent 活动折叠成一条 “child session started/ended” 摘要；subagent 内部 tool/message/file/todo/error 事件也要出现在时间线中。

## 并行 Subagent 布局

同一时间节点可能出现多个 subagent 并行事件。UI 需要按时间行分组，并在同一行的 agent 侧并排放置多列：

```text
Agent / Subagent side                                      Timeline axis       User side
[Fixer ToolCall: write] [Reviewer ToolCall: read]          12:00:22
[Fixer FileEdit: src/a.ts] [Reviewer message]              12:00:27
```

布局规则：

- 同一时间 bucket 内的并行 subagent 事件在同一行展示。
- 每一列代表一个 subagent 或 agent 执行分支。
- 列头或事件 badge 显示 agent name，例如 `Fixer`、`Reviewer`。
- 主 agent 事件和 subagent 事件同一行出现时，主 agent 优先放在靠近时间线轴的位置，subagent 按 session/agent 稳定排序向左展开。
- 并行列过多时允许横向滚动或折叠为 `+N more`，展开后仍保持每列对应一个 subagent 分支。
- 在 Chronological 视图中仍按时间推进；并行只是同一时间行内的布局表达，不改变事件排序。

## 时间线视图模式

### Chronological

双侧时间线，适合复盘“事情按什么顺序发生”。Agent/subagent 在左，用户在右，同一时间点的并行 subagent 以多列呈现。

### By Session

按主 session/subagent 分组，适合理解委派关系和子任务边界。每个 subagent 分支保留自己的列或泳道，并显示触发来源。

### Critical Path

只显示关键事件：

- error
- permission
- tool
- file/diff
- child session

适合调试失败、卡住或跑偏的任务。

## 右侧事件详情面板

点击事件后展示：

```text
事件类型 / 名称 / 状态
时间 / duration / sequence
actor / subject
关联 message / span / session
输入摘要
输出摘要
错误摘要
原始 payload JSON
```

敏感字段默认折叠或遮罩。用户可以配置是否展示 raw payload。

## Files 视图

展示本次 run 改动的文件：

```text
path | action | changed by session/tool | added | removed | first seen | last seen
```

点击文件可看到事件链：

```text
tool edit -> file.edited -> session.diff
```

第一版不必做完整 diff viewer，但要展示 diff summary 和 raw diff 入口。

## Todos 视图

展示 todo 生命周期：

```text
todo | status | priority | first seen | last updated | related session
```

如果能推导状态变化，则展示：

```text
pending -> in_progress -> completed
```

## Permissions 视图

专门回答“哪里被权限卡住”：

```text
time | tool | question | decision | wait duration | related session/message
```

## Messages 视图

展示 user/assistant/agent 消息摘要，不做完整聊天替代品。

点击 message 可以过滤相关：

- tool
- file
- todo
- permission

## 回放体验

第一版可以做一个轻量 replay slider：

- 按事件顺序前进/后退。
- 当前事件在 timeline 高亮。
- 左侧 session 树和底部 files/todos 随着进度更新。
- 支持只回放关键事件。

这会让“实现序列事件流”有直观体验，但不需要复杂动画。

## 空状态与不确定性

UI 必须诚实表达数据质量：

- `raw`：来自 OpenCode hook 的强关联事件。
- `enriched`：通过 server API 补全。
- `inferred`：按时间窗口或启发式推断。

所有 inferred 关系在详情里可见，避免误导调试。

## 第一版验收标准

用户打开一次真实 OpenCode run 后，应能：

- 从列表找到该 run。
- 看到主 session 和 child sessions。
- 在 run-detail 中看到居中时间线轴，Agent/subagent 事件位于轴左侧，用户事件位于轴右侧。
- 按时间顺序浏览 message、tool、permission、file、todo、diff、error。
- 看到 subagent 内部事件，而不是只看到 child session started/ended 摘要。
- 看到同一时间节点的并行 subagent 事件在同一行中并排多列展示。
- 看到 Agent 事件标题注明具体 agent 和动作，例如 `Orchestrator thinking`、`Orchestrator ToolCall: read`、`Fixer ToolCall: write`。
- 能通过样式区分主 agent 事件和 subagent 事件。
- 点击任意事件查看摘要和关联对象。
- 过滤到某个 subagent 的事件。
- 用 Critical Path 快速定位失败、权限等待和文件变更。
- 看出哪些关系是 raw、enriched 或 inferred。
