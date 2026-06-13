# 设计 3：存储 Schema 与查询设计

## 存储策略

第一版采用 JSONL 原始日志 + SQLite 投影库。

原则：

- JSONL 永远保真。
- SQLite 为 UI 服务。
- 任何 SQLite schema 改动都可以从 JSONL replay 重建。

## 文件布局

Linux/macOS 默认布局：

```text
~/.local/share/oh-iseeyou/
  opencode/
    events/
      2026-06-12.jsonl
    db/
      observe.sqlite
    exports/
    logs/
```

Windows 默认布局：

```text
%LOCALAPPDATA%\oh-iseeyou\opencode\
```

项目级配置可以覆盖存储目录：

```json
{
  "ohISeeYou": {
    "storageDir": ".opencode/oh-iseeyou",
    "captureRawPayload": true,
    "redact": true
  }
}
```

## JSONL 结构

每行是一个 envelope，保留 normalized event 和原始 OpenCode payload：

```json
{
  "writtenAt": "2026-06-12T12:00:00.000Z",
  "schemaVersion": 1,
  "event": { "...": "ObservationEvent" },
  "checksum": "sha256..."
}
```

写入策略：

- append-only。
- 单行失败不影响下一行。
- 每次写入后可配置 flush。
- 文件按日期滚动。
- 后续 replay 时按 `timestamp + sequence` 排序。

## SQLite 核心表

### runs

用于表示一次 root trace，也就是一次主 session 的完整任务复盘。

```sql
runs(
  trace_id text primary key,
  runtime text not null,
  root_session_id text not null,
  project_root text,
  title text,
  status text,
  started_at text,
  ended_at text,
  duration_ms integer,
  created_at text not null,
  updated_at text not null
)
```

### sessions

表示主 session 和 subagent child sessions。

```sql
sessions(
  session_id text primary key,
  trace_id text not null,
  parent_session_id text,
  runtime text not null,
  agent_name text,
  agent_mode text,
  model text,
  title text,
  status text,
  started_at text,
  ended_at text,
  duration_ms integer,
  raw_json text
)
```

### events

统一时间线表，UI 的主查询入口。

```sql
events(
  event_id text primary key,
  trace_id text not null,
  session_id text not null,
  parent_session_id text,
  sequence integer not null,
  timestamp text not null,
  kind text not null,
  phase text not null,
  name text not null,
  actor_type text,
  actor_name text,
  subject_type text,
  subject_name text,
  status text,
  message_id text,
  part_id text,
  span_id text,
  parent_span_id text,
  inferred integer default 0,
  summary text,
  payload_json text,
  raw_ref text
)
```

### spans

表示有开始和结束的执行单元：session、tool、permission 等。

```sql
spans(
  span_id text primary key,
  trace_id text not null,
  session_id text not null,
  parent_span_id text,
  kind text not null,
  name text not null,
  status text,
  started_at text,
  ended_at text,
  duration_ms integer,
  start_event_id text,
  end_event_id text,
  input_summary text,
  output_summary text,
  error_summary text,
  metrics_json text
)
```

### messages

用于复盘对话上下文。

```sql
messages(
  message_id text primary key,
  trace_id text not null,
  session_id text not null,
  role text,
  agent_name text,
  model text,
  created_at text,
  updated_at text,
  summary text,
  content_preview text,
  raw_json text
)
```

### tools

```sql
tools(
  tool_call_id text primary key,
  trace_id text not null,
  session_id text not null,
  message_id text,
  span_id text,
  tool_name text not null,
  status text,
  started_at text,
  ended_at text,
  duration_ms integer,
  args_preview text,
  result_preview text,
  error_preview text,
  affected_files_json text,
  raw_json text
)
```

### files

```sql
files(
  id integer primary key autoincrement,
  trace_id text not null,
  session_id text not null,
  event_id text,
  path text not null,
  action text,
  diff_summary text,
  added_lines integer,
  removed_lines integer,
  raw_json text
)
```

### todos

```sql
todos(
  id integer primary key autoincrement,
  trace_id text not null,
  session_id text not null,
  todo_id text,
  content text,
  status text,
  priority text,
  updated_at text,
  source_event_id text
)
```

### permissions

```sql
permissions(
  permission_id text primary key,
  trace_id text not null,
  session_id text not null,
  span_id text,
  tool_name text,
  question text,
  decision text,
  status text,
  asked_at text,
  replied_at text,
  duration_ms integer,
  raw_json text
)
```

## 索引

第一版至少建立：

```sql
create index idx_events_trace_time on events(trace_id, timestamp, sequence);
create index idx_events_session_time on events(session_id, timestamp, sequence);
create index idx_sessions_trace_parent on sessions(trace_id, parent_session_id);
create index idx_spans_trace_time on spans(trace_id, started_at);
create index idx_tools_trace_time on tools(trace_id, started_at);
create index idx_files_trace_path on files(trace_id, path);
```

## 查询 API

UI 只需要少量高价值接口：

```text
GET /runs
GET /runs/:traceId
GET /runs/:traceId/timeline
GET /runs/:traceId/sessions
GET /runs/:traceId/spans
GET /runs/:traceId/messages
GET /runs/:traceId/files
GET /runs/:traceId/todos
GET /runs/:traceId/permissions
GET /events/:eventId
GET /tools/:toolCallId
```

## 投影策略

Collector 收到事件后：

1. 先写 JSONL。
2. 再进入 SQLite transaction。
3. upsert `runs/sessions/events`。
4. 按 kind 投影到 `spans/messages/tools/files/todos/permissions`。
5. 如果 SQLite 写失败，JSONL 已经保留，后台 replay job 可以修复索引。

## CLI

第一版提供：

```text
oh-iseeyou replay --from ~/.local/share/oh-iseeyou/opencode/events --db observe.sqlite
oh-iseeyou vacuum
oh-iseeyou export --trace <id> --format json|md|mermaid
```

这样 schema 迭代不会被锁死，出了问题也能重建。
