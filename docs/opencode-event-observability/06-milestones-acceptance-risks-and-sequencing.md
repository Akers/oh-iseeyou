# 设计 6：里程碑、验收标准、风险和实施顺序

## 总目标

第一版目标是可真实观察 OpenCode 会话，并能复盘 agent/subagent/tool/file/todo/permission 的执行序列。

不追求完整 APM，也不先做成本大盘。

## M0：插件采集骨架

交付：

```text
.opencode/plugins/oh-iseeyou.ts
collector-core/
event-schema/
redaction/
jsonl-store/
```

能力：

- OpenCode plugin 能加载。
- 能捕获 `event` 总线事件和关键 hook。
- 能把 raw OpenCode event 标准化成 `ObservationEvent`。
- 能写入 JSONL。
- 插件异常不影响 OpenCode 正常使用。

验收：

- 启动 OpenCode 后产生 session，JSONL 中能看到 session、message、tool、permission、todo、file 等事件。
- JSONL 每行可独立解析。
- 敏感字段默认被遮罩。

## M1：SQLite 投影与 replay

交付：

```text
sqlite-store/
migrations/
replay-cli/
query-port/
```

能力：

- JSONL + SQLite 双写。
- 建立 `runs/sessions/events/spans/messages/tools/files/todos/permissions`。
- 支持从 JSONL replay 重建 SQLite。
- 支持基础查询 API 所需的数据结构。

验收：

- 删除 SQLite 后能从 JSONL 重建。
- 同一 trace 的 timeline 按 `timestamp + sequence` 稳定排序。
- tool before/after、permission asked/replied 能合并成 span。
- child session 能挂到 parent session 下，无法强关联时标为 `inferred`。

## M2：本地查询 API

交付：

```text
local-server/
GET /runs
GET /runs/:traceId/timeline
GET /runs/:traceId/sessions
GET /runs/:traceId/files
GET /runs/:traceId/todos
GET /runs/:traceId/permissions
GET /events/:eventId
```

能力：

- UI 不直接读 SQLite。
- API 只读。
- 支持 project/status/time/kind/session 基础过滤。
- 支持打开 run 时 lazy enrichment。

验收：

- 有多个 OpenCode 会话时，`/runs` 能稳定列出。
- 单个 run 能返回完整 session tree 和 timeline。
- API 返回中明确区分 `raw/enriched/inferred` 数据来源。

## M3：复盘 UI

交付：

```text
web-ui/
Runs list
Run detail
Timeline
Session tree
Event detail drawer
Files/Todos/Permissions/Messages tabs
Replay slider
```

能力：

- 默认进入最近 runs 列表。
- 点击 run 后展示左树、中时间线、右详情。
- 支持 Chronological / By Session / Critical Path 三种视图。
- 点击 message/tool/file/todo 能过滤相关事件。
- replay slider 可以按事件推进。

验收：

- 能肉眼复盘一次完整任务。
- 能看出 subagent 何时创建、运行了哪些 tool、改了哪些文件。
- 错误、权限等待、文件修改能一眼定位。
- inferred 关系在 UI 中明确标记。

## M4：扩展接口与导出

交付：

```text
RuntimeAdapter interface
StorageDriver interface
Exporter interface
RelationResolver interface
export json/md/mermaid
```

能力：

- OpenCode adapter 是第一个实现。
- Collector Core 不依赖 OpenCode 类型。
- 能导出一次 run 的 Markdown 复盘和 Mermaid 时序图。
- OTel/Langfuse/Sentry 只预留接口和配置，不在第一版强做。

验收：

- 新增 runtime adapter 不需要改 SQLite schema 主体。
- 一次 run 可导出可读复盘文档。
- exporter 关闭时不影响采集路径。

## 主要风险

### OpenCode hook payload 关联字段不够稳定

应对：

- 强关联优先。
- 时间窗口兜底。
- 所有推断关系标记 `inferred`。
- session idle 后用 server API 补全。

### 插件 IO 阻塞 OpenCode

应对：

- hook 内快速 enqueue。
- 批量写入。
- 失败进入 degraded mode。
- 所有错误吞掉并写 structured log。

### raw payload 泄露敏感信息

应对：

- 默认 summary/redacted。
- SQLite 不存 raw secret。
- raw JSONL 也默认脱敏。
- 高风险 raw 模式需要显式开启。

### SQLite schema 早期变化频繁

应对：

- JSONL 为真源。
- SQLite 是投影。
- 提供 replay。
- migration 失败不破坏旧库。

### UI 过早做成监控平台

应对：

- 第一版只服务单次任务复盘。
- 列表和过滤够用即可。

## 实施顺序

1. 定义 `ObservationEvent` schema、redaction、id/sequence 规则。
2. 实现 OpenCode plugin adapter，先捕获并写 JSONL。
3. 实现 SQLite migration、projection、replay。
4. 实现 relation resolver，合并 tool/permission/session spans。
5. 实现本地 query API。
6. 实现 Run 列表和 Run 详情核心 UI。
7. 加 enrichment：children/messages/diff/todo 补全。
8. 加导出：JSON、Markdown、Mermaid。
9. 用真实 OpenCode 会话跑端到端验收。
10. 再考虑 OTel/Langfuse/Sentry exporter。

## 第一版最终验收场景

用 OpenCode 执行一个包含 subagent、tool、todo、file edit、permission 的真实任务。完成后打开 oh-iseeyou UI，应能看到：

```text
用户请求
-> 主 session 创建
-> assistant/message 更新
-> todo 变化
-> tool 调用开始/结束
-> permission asked/replied
-> file edited/session diff
-> subagent child session 创建与结束
-> 最终 assistant 回复
```

并且可以从 JSONL replay 重建 SQLite 和 UI 数据。
