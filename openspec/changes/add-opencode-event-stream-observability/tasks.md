# OpenCode Event Observability TDD Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use `superpowers:subagent-driven-development` (recommended) or `superpowers:executing-plans` to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a local OpenCode observability plugin that captures OpenCode event streams, persists them to JSONL and SQLite, exposes a read-only query API, and renders a prototype-aligned replay UI.

**Architecture:** Implement a TypeScript local package with daemon-shaped boundaries: OpenCode runtime adapter -> collector core -> JSONL raw store -> SQLite projection store -> query API -> web UI. JSONL is the source of truth, SQLite is a replayable projection, and UI/API consume normalized runtime-neutral events.

**Tech Stack:** TypeScript, Node.js, Vitest, Playwright, SQLite, OpenCode plugin API, browser UI based on `prototype/*.html`.

## Reference Index

**Requirements**

- `REQ-CAPTURE`: `openspec/changes/add-opencode-event-stream-observability/specs/opencode-event-observability/spec.md` -> Requirement: Capture OpenCode execution events
- `REQ-NONDISRUPTIVE`: `openspec/changes/add-opencode-event-stream-observability/specs/opencode-event-observability/spec.md` -> Requirement: Avoid disrupting OpenCode execution
- `REQ-NORMALIZE`: `openspec/changes/add-opencode-event-stream-observability/specs/opencode-event-observability/spec.md` -> Requirement: Normalize events into a runtime-neutral model
- `REQ-PERSIST`: `openspec/changes/add-opencode-event-stream-observability/specs/opencode-event-observability/spec.md` -> Requirement: Persist events to JSONL and SQLite
- `REQ-REPLAY`: `openspec/changes/add-opencode-event-stream-observability/specs/opencode-event-observability/spec.md` -> Requirement: Rebuild projections from JSONL
- `REQ-RELATIONSHIPS`: `openspec/changes/add-opencode-event-stream-observability/specs/opencode-event-observability/spec.md` -> Requirement: Model runs, sessions, spans, and relationships
- `REQ-SPANS`: `openspec/changes/add-opencode-event-stream-observability/specs/opencode-event-observability/spec.md` -> Requirement: Resolve paired execution spans
- `REQ-ENRICH`: `openspec/changes/add-opencode-event-stream-observability/specs/opencode-event-observability/spec.md` -> Requirement: Enrich captured data from OpenCode server APIs
- `REQ-API`: `openspec/changes/add-opencode-event-stream-observability/specs/opencode-event-observability/spec.md` -> Requirement: Expose a read-only local query API
- `REQ-UI`: `openspec/changes/add-opencode-event-stream-observability/specs/opencode-event-observability/spec.md` -> Requirement: Provide a local replay UI
- `REQ-REDACT`: `openspec/changes/add-opencode-event-stream-observability/specs/opencode-event-observability/spec.md` -> Requirement: Protect sensitive data by default
- `REQ-METRICS`: `openspec/changes/add-opencode-event-stream-observability/specs/opencode-event-observability/spec.md` -> Requirement: Track performance and cost metadata
- `REQ-EXTENSIONS`: `openspec/changes/add-opencode-event-stream-observability/specs/opencode-event-observability/spec.md` -> Requirement: Provide extension points for future runtimes and exporters

**Design**

- `D-ARCH`: `openspec/changes/add-opencode-event-stream-observability/design.md` -> Decisions: Use a local plugin package with daemon-shaped boundaries
- `D-EVENT`: `docs/opencode-event-observability/02-event-model-and-opencode-mapping.md` -> 统一事件模型; OpenCode hook 映射
- `D-STORAGE`: `docs/opencode-event-observability/03-storage-schema-and-query-design.md` -> 存储策略; SQLite 核心表; 查询 API
- `D-UI`: `docs/opencode-event-observability/04-ui-information-architecture-and-replay.md` -> 页面结构; 中间双侧事件时间线; Agent 与 Subagent 事件呈现; 并行 Subagent 布局
- `D-CAPTURE`: `docs/opencode-event-observability/05-capture-error-handling-redaction-and-extension.md` -> 采集流程; 错误处理; 脱敏策略; 扩展接口
- `D-MILESTONES`: `docs/opencode-event-observability/06-milestones-acceptance-risks-and-sequencing.md` -> M0-M4; 第一版最终验收场景

**Prototype**

- `P-RUNS`: `prototype/runs-list.html` -> filters, sortable runs table, run count, empty state
- `P-DETAIL-LAYOUT`: `prototype/run-detail.html` -> `.content-layout`, `.session-tree-panel`, `.timeline-panel`, `.event-detail-panel`
- `P-DETAIL-TIMELINE`: `prototype/run-detail.html` -> `.timeline-center-line`, `.timeline-row`, `.timeline-agent-side`, `.timeline-user-side`, `.timeline-parallel`, `renderTimeline()`
- `P-DETAIL-SUBAGENT`: `prototype/run-detail.html` -> `.timeline-event.subagent`, `AGENT_NAMES`, `AGENT_TYPES`, parallel subagent events in `EVENTS`
- `P-DETAIL-PANEL`: `prototype/run-detail.html` -> `renderEventDetail()`
- `P-DETAIL-TABS`: `prototype/run-detail.html` -> bottom tabs, `renderFiles()`, `renderTodos()`, `renderPermissions()`, `renderMessages()`
- `P-DETAIL-REPLAY`: `prototype/run-detail.html` -> replay controls, `updateReplayUI()`, `prevEvent()`, `nextEvent()`, `togglePlay()`

## 1. Project Baseline

- [ ] 1.1 RED: create `tests/baseline/project-layout.test.ts` asserting `package.json`, `tsconfig.json`, `src/index.ts`, and `src/plugin/opencode.ts` exist after setup. Run `npm test -- tests/baseline/project-layout.test.ts`; expected failure is missing project files. Refs: `REQ-CAPTURE`, `REQ-EXTENSIONS`; Design: `D-ARCH`, `D-MILESTONES`.
- [ ] 1.2 GREEN: create root `package.json`, `tsconfig.json`, `vitest.config.ts`, `src/index.ts`, `src/plugin/opencode.ts`, `src/core`, `src/schema`, `src/store`, `src/server`, `src/ui`, and `tests` directories. Run `npm test -- tests/baseline/project-layout.test.ts`; expected pass. Refs: `REQ-CAPTURE`, `REQ-EXTENSIONS`; Design: `D-ARCH`, `D-MILESTONES`.
- [ ] 1.3 RED: create `tests/baseline/npm-scripts.test.ts` asserting scripts `test`, `test:watch`, `typecheck`, `build`, and `dev:ui` are present. Run `npm test -- tests/baseline/npm-scripts.test.ts`; expected failure is missing scripts. Refs: `REQ-NONDISRUPTIVE`; Design: `D-ARCH`.
- [ ] 1.4 GREEN: add the scripts and minimal TypeScript/Vitest dependencies in `package.json`. Run `npm test -- tests/baseline/npm-scripts.test.ts` and `npm run typecheck`; expected pass. Refs: `REQ-NONDISRUPTIVE`; Design: `D-ARCH`.

## 2. Event Schema and Extension Contracts

- [ ] 2.1 RED: create `tests/schema/observation-event.test.ts` asserting a valid event requires `schemaVersion`, `eventId`, `runtime`, `kind`, `phase`, `name`, `timestamp`, `sequence`, `traceId`, and `sessionId`. Run `npm test -- tests/schema/observation-event.test.ts`; expected failure is missing schema. Refs: `REQ-NORMALIZE`; Design: `D-EVENT`.
- [ ] 2.2 GREEN: create `src/schema/observation-event.ts` with `ObservationEventKind`, `ObservationPhase`, `ObservationEvent`, `ObservationEnvelope`, `SourceQuality`, and `validateObservationEvent()`. Run `npm test -- tests/schema/observation-event.test.ts`; expected pass. Refs: `REQ-NORMALIZE`; Design: `D-EVENT`.
- [ ] 2.3 RED: create `tests/core/contracts.test.ts` asserting `RuntimeAdapter`, `StorageDriver`, `RelationResolver`, `Exporter`, and `QueryPort` interfaces compile with fake implementations. Run `npm test -- tests/core/contracts.test.ts`; expected failure is missing contracts. Refs: `REQ-EXTENSIONS`; Design: `D-CAPTURE` -> 扩展接口.
- [ ] 2.4 GREEN: create `src/core/contracts.ts` with the extension interfaces and shared context types. Run `npm test -- tests/core/contracts.test.ts`; expected pass. Refs: `REQ-EXTENSIONS`; Design: `D-CAPTURE` -> RuntimeAdapter, StorageDriver, Exporter, RelationResolver.
- [ ] 2.5 RED: create `tests/schema/id-sequence.test.ts` asserting deterministic sequence increment and stable checksum generation for envelopes. Run `npm test -- tests/schema/id-sequence.test.ts`; expected failure is missing utilities. Refs: `REQ-NORMALIZE`, `REQ-PERSIST`; Design: `D-STORAGE` -> JSONL 结构.
- [ ] 2.6 GREEN: create `src/schema/ids.ts` with `createEventId()`, `createSpanId()`, `nextSequence()`, and `checksumEnvelope()`. Run `npm test -- tests/schema/id-sequence.test.ts`; expected pass. Refs: `REQ-NORMALIZE`, `REQ-PERSIST`; Design: `D-STORAGE` -> JSONL 结构.

## 3. Configuration

- [ ] 3.1 RED: create `tests/config/default-config.test.ts` asserting default config has `enabled=true`, `captureLevel='summary'`, `redact=true`, `jsonl=true`, `sqlite=true`, `enrichment=true`, `serverUrl='http://localhost:4096'`, and `ui.port=43111`. Run `npm test -- tests/config/default-config.test.ts`; expected failure is missing config. Refs: `REQ-CAPTURE`, `REQ-ENRICH`; Design: `D-CAPTURE` -> 配置.
- [ ] 3.2 GREEN: create `src/config/config.ts` with `defaultConfig()` and `loadConfig(overrides)`. Run `npm test -- tests/config/default-config.test.ts`; expected pass. Refs: `REQ-CAPTURE`, `REQ-ENRICH`; Design: `D-CAPTURE` -> 配置.
- [ ] 3.3 RED: create `tests/config/storage-dir.test.ts` asserting project `storageDir` overrides platform default and Windows `%LOCALAPPDATA%` fallback is supported. Run `npm test -- tests/config/storage-dir.test.ts`; expected failure. Refs: `REQ-PERSIST`; Design: `D-STORAGE` -> 文件布局.
- [ ] 3.4 GREEN: implement `resolveStorageDir()` in `src/config/paths.ts`. Run `npm test -- tests/config/storage-dir.test.ts`; expected pass. Refs: `REQ-PERSIST`; Design: `D-STORAGE` -> 文件布局.

## 4. Redaction and Summaries

- [ ] 4.1 RED: create `tests/redaction/secret-fields.test.ts` asserting keys `api_key`, `token`, `authorization`, `cookie`, `password`, `secret`, and private key text are redacted. Run `npm test -- tests/redaction/secret-fields.test.ts`; expected failure. Refs: `REQ-REDACT`; Design: `D-CAPTURE` -> 脱敏策略.
- [ ] 4.2 GREEN: create `src/redaction/redact.ts` with recursive redaction and private key pattern redaction. Run `npm test -- tests/redaction/secret-fields.test.ts`; expected pass. Refs: `REQ-REDACT`; Design: `D-CAPTURE` -> 脱敏策略.
- [ ] 4.3 RED: create `tests/redaction/capture-level.test.ts` asserting `metadata`, `summary`, and `raw` produce distinct payload detail levels for tool args, tool output, messages, and diffs. Run `npm test -- tests/redaction/capture-level.test.ts`; expected failure. Refs: `REQ-REDACT`; Design: `D-CAPTURE` -> captureLevel.
- [ ] 4.4 GREEN: create `src/redaction/summarize.ts` with `summarizePayload(payload, captureLevel)`. Run `npm test -- tests/redaction/capture-level.test.ts`; expected pass. Refs: `REQ-REDACT`; Design: `D-CAPTURE` -> 脱敏策略.
- [ ] 4.5 RED: create `tests/redaction/sqlite-display-safety.test.ts` asserting display summaries do not contain raw secret values. Run `npm test -- tests/redaction/sqlite-display-safety.test.ts`; expected failure. Refs: `REQ-REDACT`; Design: `D-CAPTURE` -> 可测试性.
- [ ] 4.6 GREEN: route all display summaries through redaction in `src/redaction/display.ts`. Run `npm test -- tests/redaction/sqlite-display-safety.test.ts`; expected pass. Refs: `REQ-REDACT`; Design: `D-CAPTURE` -> 可测试性.

## 5. OpenCode Adapter Fixtures and Normalization

- [ ] 5.1 RED: create `tests/fixtures/opencode/session-events.json` and `tests/adapter/session-normalization.test.ts` asserting `session.created`, `session.status`, `session.idle`, and `session.error` normalize to session/error events. Run `npm test -- tests/adapter/session-normalization.test.ts`; expected failure. Refs: `REQ-CAPTURE`, `REQ-NORMALIZE`; Design: `D-EVENT` -> session.created/status/idle/error.
- [ ] 5.2 GREEN: create `src/adapter/opencode/normalize-session.ts` and route it from `src/adapter/opencode/index.ts`. Run `npm test -- tests/adapter/session-normalization.test.ts`; expected pass. Refs: `REQ-CAPTURE`, `REQ-NORMALIZE`; Design: `D-EVENT` -> OpenCode hook 映射.
- [ ] 5.3 RED: create `tests/fixtures/opencode/message-events.json` and `tests/adapter/message-normalization.test.ts` asserting `message.updated`, `message.part.updated`, and `message.part.removed` produce message events with `messageId`, `partId`, role, agent, and model summaries. Run `npm test -- tests/adapter/message-normalization.test.ts`; expected failure. Refs: `REQ-CAPTURE`, `REQ-NORMALIZE`; Design: `D-EVENT` -> message.updated.
- [ ] 5.4 GREEN: create `src/adapter/opencode/normalize-message.ts`. Run `npm test -- tests/adapter/message-normalization.test.ts`; expected pass. Refs: `REQ-CAPTURE`, `REQ-NORMALIZE`; Design: `D-EVENT` -> message part events.
- [ ] 5.5 RED: create `tests/fixtures/opencode/tool-events.json` and `tests/adapter/tool-normalization.test.ts` asserting `tool.execute.before` creates `kind='tool', phase='start'` and `tool.execute.after` creates `kind='tool', phase='end'`. Run `npm test -- tests/adapter/tool-normalization.test.ts`; expected failure. Refs: `REQ-CAPTURE`, `REQ-SPANS`; Design: `D-EVENT` -> tool.execute.before/after.
- [ ] 5.6 GREEN: create `src/adapter/opencode/normalize-tool.ts` with input/output/error summaries. Run `npm test -- tests/adapter/tool-normalization.test.ts`; expected pass. Refs: `REQ-CAPTURE`, `REQ-SPANS`; Design: `D-EVENT` -> tool.execute.before/after.
- [ ] 5.7 RED: create `tests/fixtures/opencode/review-events.json` and `tests/adapter/review-normalization.test.ts` asserting permission, todo, file, diff, and error events normalize with expected kind/phase/status. Run `npm test -- tests/adapter/review-normalization.test.ts`; expected failure. Refs: `REQ-CAPTURE`; Design: `D-EVENT` -> permission/todo/file/diff mappings.
- [ ] 5.8 GREEN: create `src/adapter/opencode/normalize-review.ts`. Run `npm test -- tests/adapter/review-normalization.test.ts`; expected pass. Refs: `REQ-CAPTURE`; Design: `D-EVENT` -> permission/todo/file/diff mappings.
- [ ] 5.9 RED: create `tests/adapter/metrics-preservation.test.ts` asserting model, input tokens, output tokens, cost, and latency fields survive normalization when present. Run `npm test -- tests/adapter/metrics-preservation.test.ts`; expected failure. Refs: `REQ-METRICS`; Design: `D-EVENT` -> metrics.
- [ ] 5.10 GREEN: add metrics extraction to OpenCode normalizers. Run `npm test -- tests/adapter/metrics-preservation.test.ts`; expected pass. Refs: `REQ-METRICS`; Design: `D-EVENT` -> metrics.

## 6. Collector Core and Plugin Safety

- [ ] 6.1 RED: create `tests/core/collector-pipeline.test.ts` asserting collector calls adapter, redacts payload, assigns sequence, writes raw store first, then projection store. Run `npm test -- tests/core/collector-pipeline.test.ts`; expected failure. Refs: `REQ-CAPTURE`, `REQ-PERSIST`; Design: `D-CAPTURE` -> 采集流程.
- [ ] 6.2 GREEN: create `src/core/collector.ts` with `capture(rawEvent)` pipeline. Run `npm test -- tests/core/collector-pipeline.test.ts`; expected pass. Refs: `REQ-CAPTURE`, `REQ-PERSIST`; Design: `D-CAPTURE` -> 采集流程.
- [ ] 6.3 RED: create `tests/core/fail-open.test.ts` asserting adapter, normalizer, JSONL, SQLite, and enrichment errors are swallowed and recorded as diagnostics. Run `npm test -- tests/core/fail-open.test.ts`; expected failure. Refs: `REQ-NONDISRUPTIVE`; Design: `D-CAPTURE` -> 错误处理.
- [ ] 6.4 GREEN: implement fail-open diagnostics in `src/core/diagnostics.ts` and collector error boundaries. Run `npm test -- tests/core/fail-open.test.ts`; expected pass. Refs: `REQ-NONDISRUPTIVE`; Design: `D-CAPTURE` -> 错误处理.
- [ ] 6.5 RED: create `tests/plugin/opencode-plugin-entrypoint.test.ts` asserting the plugin entrypoint registers handlers for session, message, tool, permission, todo, file, diff, and error activity. Run `npm test -- tests/plugin/opencode-plugin-entrypoint.test.ts`; expected failure. Refs: `REQ-CAPTURE`, `REQ-NONDISRUPTIVE`; Design: `D-ARCH`, `D-CAPTURE`.
- [ ] 6.6 GREEN: implement `src/plugin/opencode.ts` with handler registration and `try/catch` around each hook. Run `npm test -- tests/plugin/opencode-plugin-entrypoint.test.ts`; expected pass. Refs: `REQ-CAPTURE`, `REQ-NONDISRUPTIVE`; Design: `D-ARCH`, `D-CAPTURE`.

## 7. JSONL Raw Store

- [ ] 7.1 RED: create `tests/store/jsonl/envelope-write.test.ts` asserting each accepted event writes one parseable JSONL envelope with `writtenAt`, `schemaVersion`, `event`, and `checksum`. Run `npm test -- tests/store/jsonl/envelope-write.test.ts`; expected failure. Refs: `REQ-PERSIST`; Design: `D-STORAGE` -> JSONL 结构.
- [ ] 7.2 GREEN: create `src/store/jsonl/jsonl-store.ts` with append-only writing. Run `npm test -- tests/store/jsonl/envelope-write.test.ts`; expected pass. Refs: `REQ-PERSIST`; Design: `D-STORAGE` -> JSONL 结构.
- [ ] 7.3 RED: create `tests/store/jsonl/date-rotation.test.ts` asserting events on different dates write to different `YYYY-MM-DD.jsonl` files. Run `npm test -- tests/store/jsonl/date-rotation.test.ts`; expected failure. Refs: `REQ-PERSIST`; Design: `D-STORAGE` -> 文件布局.
- [ ] 7.4 GREEN: add date-based file rotation to `JsonlStore`. Run `npm test -- tests/store/jsonl/date-rotation.test.ts`; expected pass. Refs: `REQ-PERSIST`; Design: `D-STORAGE` -> 文件布局.
- [ ] 7.5 RED: create `tests/store/jsonl/write-failure.test.ts` asserting write failures enter degraded mode and do not throw. Run `npm test -- tests/store/jsonl/write-failure.test.ts`; expected failure. Refs: `REQ-NONDISRUPTIVE`; Design: `D-CAPTURE` -> JSONL 写失败.
- [ ] 7.6 GREEN: implement degraded-mode write failure handling in `JsonlStore`. Run `npm test -- tests/store/jsonl/write-failure.test.ts`; expected pass. Refs: `REQ-NONDISRUPTIVE`; Design: `D-CAPTURE` -> JSONL 写失败.

## 8. SQLite Migrations and Projection

- [ ] 8.1 RED: create `tests/store/sqlite/migrations.test.ts` asserting migrations create `runs`, `sessions`, `events`, `spans`, `messages`, `tools`, `files`, `todos`, `permissions`, and `diagnostics`. Run `npm test -- tests/store/sqlite/migrations.test.ts`; expected failure. Refs: `REQ-PERSIST`; Design: `D-STORAGE` -> SQLite 核心表.
- [ ] 8.2 GREEN: create `src/store/sqlite/migrations.ts` and migration runner. Run `npm test -- tests/store/sqlite/migrations.test.ts`; expected pass. Refs: `REQ-PERSIST`; Design: `D-STORAGE` -> SQLite 核心表.
- [ ] 8.3 RED: create `tests/store/sqlite/indexes.test.ts` asserting required indexes exist for trace/time, session/time, session parent, spans, tools, and file paths. Run `npm test -- tests/store/sqlite/indexes.test.ts`; expected failure. Refs: `REQ-PERSIST`; Design: `D-STORAGE` -> 索引.
- [ ] 8.4 GREEN: add indexes to migrations. Run `npm test -- tests/store/sqlite/indexes.test.ts`; expected pass. Refs: `REQ-PERSIST`; Design: `D-STORAGE` -> 索引.
- [ ] 8.5 RED: create `tests/store/sqlite/project-runs-sessions-events.test.ts` asserting root session creates a run, child session links to parent, and events sort by timestamp plus sequence. Run `npm test -- tests/store/sqlite/project-runs-sessions-events.test.ts`; expected failure. Refs: `REQ-PERSIST`, `REQ-RELATIONSHIPS`; Design: `D-STORAGE` -> runs/sessions/events.
- [ ] 8.6 GREEN: create `src/store/sqlite/sqlite-store.ts` with upserts for `runs`, `sessions`, and `events`. Run `npm test -- tests/store/sqlite/project-runs-sessions-events.test.ts`; expected pass. Refs: `REQ-PERSIST`, `REQ-RELATIONSHIPS`; Design: `D-STORAGE` -> 投影策略.
- [ ] 8.7 RED: create `tests/store/sqlite/project-artifacts.test.ts` asserting projections for spans, messages, tools, files, todos, and permissions. Run `npm test -- tests/store/sqlite/project-artifacts.test.ts`; expected failure. Refs: `REQ-PERSIST`, `REQ-SPANS`; Design: `D-STORAGE` -> spans/messages/tools/files/todos/permissions.
- [ ] 8.8 GREEN: implement artifact projection upserts in `sqlite-store.ts`. Run `npm test -- tests/store/sqlite/project-artifacts.test.ts`; expected pass. Refs: `REQ-PERSIST`, `REQ-SPANS`; Design: `D-STORAGE` -> 投影策略.
- [ ] 8.9 RED: create `tests/store/sqlite/projection-failure.test.ts` asserting SQLite projection failure keeps JSONL event and records `needsReplay`. Run `npm test -- tests/store/sqlite/projection-failure.test.ts`; expected failure. Refs: `REQ-PERSIST`, `REQ-NONDISRUPTIVE`; Design: `D-CAPTURE` -> SQLite 写失败.
- [ ] 8.10 GREEN: implement projection failure recovery marker and diagnostic write. Run `npm test -- tests/store/sqlite/projection-failure.test.ts`; expected pass. Refs: `REQ-PERSIST`, `REQ-NONDISRUPTIVE`; Design: `D-CAPTURE` -> SQLite 写失败.

## 9. Replay and CLI

- [ ] 9.1 RED: create `tests/replay/rebuild-sqlite.test.ts` asserting replay from JSONL recreates all projection tables after database deletion. Run `npm test -- tests/replay/rebuild-sqlite.test.ts`; expected failure. Refs: `REQ-REPLAY`; Design: `D-STORAGE` -> CLI; `D-MILESTONES` -> M1.
- [ ] 9.2 GREEN: create `src/replay/replay.ts` with JSONL reader and projection rebuild. Run `npm test -- tests/replay/rebuild-sqlite.test.ts`; expected pass. Refs: `REQ-REPLAY`; Design: `D-STORAGE` -> CLI.
- [ ] 9.3 RED: create `tests/replay/replay-ordering.test.ts` asserting replay sorts by `timestamp` and `sequence` regardless of file order. Run `npm test -- tests/replay/replay-ordering.test.ts`; expected failure. Refs: `REQ-REPLAY`; Design: `D-STORAGE` -> JSONL 写入策略.
- [ ] 9.4 GREEN: implement replay ordering. Run `npm test -- tests/replay/replay-ordering.test.ts`; expected pass. Refs: `REQ-REPLAY`; Design: `D-STORAGE` -> JSONL 写入策略.
- [ ] 9.5 RED: create `tests/cli/replay-command.test.ts` asserting `oh-iseeyou replay --from <dir> --db <db>` invokes replay and returns nonzero on invalid input. Run `npm test -- tests/cli/replay-command.test.ts`; expected failure. Refs: `REQ-REPLAY`; Design: `D-STORAGE` -> CLI.
- [ ] 9.6 GREEN: create `src/cli.ts` with `replay`, `vacuum`, and `export` command routing. Run `npm test -- tests/cli/replay-command.test.ts`; expected pass. Refs: `REQ-REPLAY`; Design: `D-STORAGE` -> CLI.

## 10. Relationship Resolver

- [ ] 10.1 RED: create `tests/relation/root-child-session.test.ts` asserting root session creates trace and child session links under same trace using raw parent id. Run `npm test -- tests/relation/root-child-session.test.ts`; expected failure. Refs: `REQ-RELATIONSHIPS`; Design: `D-EVENT` -> 关联策略.
- [ ] 10.2 GREEN: create `src/relation/relation-resolver.ts` with root/child session resolution. Run `npm test -- tests/relation/root-child-session.test.ts`; expected pass. Refs: `REQ-RELATIONSHIPS`; Design: `D-EVENT` -> 强关联.
- [ ] 10.3 RED: create `tests/relation/tool-span-pairing.test.ts` asserting tool before/after pair by stable id first and by time-window fallback second. Run `npm test -- tests/relation/tool-span-pairing.test.ts`; expected failure. Refs: `REQ-SPANS`; Design: `D-CAPTURE` -> 成对事件处理.
- [ ] 10.4 GREEN: implement pending tool span map and inferred flag fallback. Run `npm test -- tests/relation/tool-span-pairing.test.ts`; expected pass. Refs: `REQ-SPANS`; Design: `D-CAPTURE` -> 成对事件处理.
- [ ] 10.5 RED: create `tests/relation/permission-span-pairing.test.ts` asserting permission asked/replied creates wait span and decision. Run `npm test -- tests/relation/permission-span-pairing.test.ts`; expected failure. Refs: `REQ-SPANS`; Design: `D-CAPTURE` -> 成对事件处理.
- [ ] 10.6 GREEN: implement pending permission span map and decision patch. Run `npm test -- tests/relation/permission-span-pairing.test.ts`; expected pass. Refs: `REQ-SPANS`; Design: `D-CAPTURE` -> 成对事件处理.
- [ ] 10.7 RED: create `tests/relation/source-quality.test.ts` asserting raw, enriched, and inferred relationships are preserved in projection patches. Run `npm test -- tests/relation/source-quality.test.ts`; expected failure. Refs: `REQ-RELATIONSHIPS`; Design: `D-EVENT` -> 数据质量标记.
- [ ] 10.8 GREEN: add source quality propagation to relation patches. Run `npm test -- tests/relation/source-quality.test.ts`; expected pass. Refs: `REQ-RELATIONSHIPS`; Design: `D-EVENT` -> 数据质量标记.

## 11. OpenCode Server Enrichment

- [ ] 11.1 RED: create `tests/enrichment/opencode-client.test.ts` asserting the client requests children, messages, diffs, and todo context from configured `serverUrl`. Run `npm test -- tests/enrichment/opencode-client.test.ts`; expected failure. Refs: `REQ-ENRICH`; Design: `D-CAPTURE` -> 补全流程.
- [ ] 11.2 GREEN: create `src/enrichment/opencode-client.ts` with typed fetch methods. Run `npm test -- tests/enrichment/opencode-client.test.ts`; expected pass. Refs: `REQ-ENRICH`; Design: `D-CAPTURE` -> 补全流程.
- [ ] 11.3 RED: create `tests/enrichment/session-idle-enrichment.test.ts` asserting session idle schedules children/messages/diff/todo enrichment and writes projection patches. Run `npm test -- tests/enrichment/session-idle-enrichment.test.ts`; expected failure. Refs: `REQ-ENRICH`; Design: `D-CAPTURE` -> 补全优先级.
- [ ] 11.4 GREEN: create `src/enrichment/enrichment-queue.ts` and integrate with collector. Run `npm test -- tests/enrichment/session-idle-enrichment.test.ts`; expected pass. Refs: `REQ-ENRICH`; Design: `D-CAPTURE` -> 补全优先级.
- [ ] 11.5 RED: create `tests/enrichment/failure-diagnostics.test.ts` asserting unreachable OpenCode server records `enrichment.failed` and does not block replay. Run `npm test -- tests/enrichment/failure-diagnostics.test.ts`; expected failure. Refs: `REQ-ENRICH`, `REQ-NONDISRUPTIVE`; Design: `D-CAPTURE` -> 补全失败.
- [ ] 11.6 GREEN: implement enrichment failure diagnostics. Run `npm test -- tests/enrichment/failure-diagnostics.test.ts`; expected pass. Refs: `REQ-ENRICH`, `REQ-NONDISRUPTIVE`; Design: `D-CAPTURE` -> 补全失败.

## 12. Query API

- [ ] 12.1 RED: create `tests/server/runs-api.test.ts` asserting `GET /runs` returns recent runs with title, project, status, timing, session count, tool count, file count, permission count, and error count. Run `npm test -- tests/server/runs-api.test.ts`; expected failure. Refs: `REQ-API`; Design: `D-STORAGE` -> 查询 API.
- [ ] 12.2 GREEN: create `src/server/app.ts` and `src/server/routes/runs.ts`. Run `npm test -- tests/server/runs-api.test.ts`; expected pass. Refs: `REQ-API`; Design: `D-STORAGE` -> 查询 API.
- [ ] 12.3 RED: create `tests/server/timeline-api.test.ts` asserting `GET /runs/:traceId/timeline` returns events ordered by timestamp/sequence with `sourceQuality`. Run `npm test -- tests/server/timeline-api.test.ts`; expected failure. Refs: `REQ-API`, `REQ-RELATIONSHIPS`; Design: `D-STORAGE` -> 查询 API.
- [ ] 12.4 GREEN: implement timeline route and query port method. Run `npm test -- tests/server/timeline-api.test.ts`; expected pass. Refs: `REQ-API`, `REQ-RELATIONSHIPS`; Design: `D-STORAGE` -> 查询 API.
- [ ] 12.5 RED: create `tests/server/run-artifacts-api.test.ts` asserting routes for sessions, spans, messages, files, todos, permissions, events, and tools. Run `npm test -- tests/server/run-artifacts-api.test.ts`; expected failure. Refs: `REQ-API`; Design: `D-STORAGE` -> 查询 API.
- [ ] 12.6 GREEN: implement artifact routes and query methods. Run `npm test -- tests/server/run-artifacts-api.test.ts`; expected pass. Refs: `REQ-API`; Design: `D-STORAGE` -> 查询 API.
- [ ] 12.7 RED: create `tests/server/filters-api.test.ts` asserting project, status, time, kind, session, and keyword filters. Run `npm test -- tests/server/filters-api.test.ts`; expected failure. Refs: `REQ-API`; Design: `D-MILESTONES` -> M2.
- [ ] 12.8 GREEN: implement supported filters in query port. Run `npm test -- tests/server/filters-api.test.ts`; expected pass. Refs: `REQ-API`; Design: `D-MILESTONES` -> M2.

## 13. UI Data Mapping

- [ ] 13.1 RED: create `tests/ui/mappers/run-list-model.test.ts` asserting API run rows map to the columns shown in `prototype/runs-list.html`: time, project, title, status, duration, sessions, tools, files, errors. Run `npm test -- tests/ui/mappers/run-list-model.test.ts`; expected failure. Refs: `REQ-UI`, `REQ-API`; Design: `D-UI` -> Runs 列表; Prototype: `P-RUNS`.
- [ ] 13.2 GREEN: create `src/ui/mappers/run-list.ts`. Run `npm test -- tests/ui/mappers/run-list-model.test.ts`; expected pass. Refs: `REQ-UI`, `REQ-API`; Design: `D-UI` -> Runs 列表; Prototype: `P-RUNS`.
- [ ] 13.3 RED: create `tests/ui/mappers/timeline-model.test.ts` asserting events map to bilateral lanes: user actor -> right lane, agent/subagent/system -> left lane. Run `npm test -- tests/ui/mappers/timeline-model.test.ts`; expected failure. Refs: `REQ-UI`; Design: `D-UI` -> 中间双侧事件时间线; Prototype: `P-DETAIL-TIMELINE`.
- [ ] 13.4 GREEN: create `src/ui/mappers/timeline.ts` with lane assignment and display title mapping. Run `npm test -- tests/ui/mappers/timeline-model.test.ts`; expected pass. Refs: `REQ-UI`; Design: `D-UI` -> 中间双侧事件时间线; Prototype: `P-DETAIL-TIMELINE`.
- [ ] 13.5 RED: create `tests/ui/mappers/agent-title-model.test.ts` asserting titles include agent and action such as `Orchestrator thinking`, `Orchestrator ToolCall: read`, and `Fixer ToolCall: write`. Run `npm test -- tests/ui/mappers/agent-title-model.test.ts`; expected failure. Refs: `REQ-UI`; Design: `D-UI` -> Agent 与 Subagent 事件呈现; Prototype: `P-DETAIL-SUBAGENT`.
- [ ] 13.6 GREEN: implement `formatAgentEventTitle()` in `src/ui/mappers/timeline.ts`. Run `npm test -- tests/ui/mappers/agent-title-model.test.ts`; expected pass. Refs: `REQ-UI`; Design: `D-UI` -> Agent 与 Subagent 事件呈现; Prototype: `P-DETAIL-SUBAGENT`.
- [ ] 13.7 RED: create `tests/ui/mappers/parallel-subagent-model.test.ts` asserting same time bucket groups subagent branches into side-by-side columns with stable agent/session ordering. Run `npm test -- tests/ui/mappers/parallel-subagent-model.test.ts`; expected failure. Refs: `REQ-UI`; Design: `D-UI` -> 并行 Subagent 布局; Prototype: `P-DETAIL-TIMELINE`, `P-DETAIL-SUBAGENT`.
- [ ] 13.8 GREEN: implement `groupTimelineRows()` with parallel subagent columns. Run `npm test -- tests/ui/mappers/parallel-subagent-model.test.ts`; expected pass. Refs: `REQ-UI`; Design: `D-UI` -> 并行 Subagent 布局; Prototype: `P-DETAIL-TIMELINE`, `P-DETAIL-SUBAGENT`.

## 14. Runs List UI

- [ ] 14.1 RED: create `tests/ui/runs-list.spec.ts` asserting the Runs page renders filters, run count, sortable table headers, and empty state matching `prototype/runs-list.html`. Run `npm test -- tests/ui/runs-list.spec.ts`; expected failure. Refs: `REQ-UI`; Design: `D-UI` -> Runs 列表; Prototype: `P-RUNS`.
- [ ] 14.2 GREEN: create `src/ui/pages/RunsList.tsx` and route `/runs`. Run `npm test -- tests/ui/runs-list.spec.ts`; expected pass. Refs: `REQ-UI`; Design: `D-UI` -> Runs 列表; Prototype: `P-RUNS`.
- [ ] 14.3 RED: create `tests/ui/runs-list-filter-sort.spec.ts` asserting project/status/time/search filters and sortable time/project/title/status/duration headers. Run `npm test -- tests/ui/runs-list-filter-sort.spec.ts`; expected failure. Refs: `REQ-UI`, `REQ-API`; Design: `D-UI` -> Runs 列表; Prototype: `P-RUNS`.
- [ ] 14.4 GREEN: implement filter/sort state in `RunsList.tsx`. Run `npm test -- tests/ui/runs-list-filter-sort.spec.ts`; expected pass. Refs: `REQ-UI`, `REQ-API`; Design: `D-UI` -> Runs 列表; Prototype: `P-RUNS`.

## 15. Run Detail UI Shell

- [ ] 15.1 RED: create `tests/ui/run-detail-layout.spec.ts` asserting run detail has session tree panel, centered timeline panel, event detail panel, and bottom tabs. Run `npm test -- tests/ui/run-detail-layout.spec.ts`; expected failure. Refs: `REQ-UI`; Design: `D-UI` -> 页面结构; Prototype: `P-DETAIL-LAYOUT`, `P-DETAIL-TABS`.
- [ ] 15.2 GREEN: create `src/ui/pages/RunDetail.tsx` with layout regions and route `/runs/:traceId`. Run `npm test -- tests/ui/run-detail-layout.spec.ts`; expected pass. Refs: `REQ-UI`; Design: `D-UI` -> 页面结构; Prototype: `P-DETAIL-LAYOUT`, `P-DETAIL-TABS`.
- [ ] 15.3 RED: create `tests/ui/session-tree.spec.ts` asserting tree shows root session, child sessions, status, duration, tools, errors, and inferred/raw badges. Run `npm test -- tests/ui/session-tree.spec.ts`; expected failure. Refs: `REQ-UI`, `REQ-RELATIONSHIPS`; Design: `D-UI` -> 左侧 Session / Agent 树; Prototype: `P-DETAIL-LAYOUT`, `P-DETAIL-SUBAGENT`.
- [ ] 15.4 GREEN: create `src/ui/components/SessionTree.tsx`. Run `npm test -- tests/ui/session-tree.spec.ts`; expected pass. Refs: `REQ-UI`, `REQ-RELATIONSHIPS`; Design: `D-UI` -> 左侧 Session / Agent 树; Prototype: `P-DETAIL-LAYOUT`, `P-DETAIL-SUBAGENT`.

## 16. Bilateral Timeline UI

- [ ] 16.1 RED: create `tests/ui/timeline-bilateral.spec.ts` asserting timeline axis is centered, agent/subagent cards render left, and user cards render right. Run `npm test -- tests/ui/timeline-bilateral.spec.ts`; expected failure. Refs: `REQ-UI`; Design: `D-UI` -> 中间双侧事件时间线; Prototype: `P-DETAIL-TIMELINE`.
- [ ] 16.2 GREEN: create `src/ui/components/Timeline.tsx` and CSS for `.timeline-center-line`, `.timeline-row`, `.timeline-agent-side`, and `.timeline-user-side`. Run `npm test -- tests/ui/timeline-bilateral.spec.ts`; expected pass. Refs: `REQ-UI`; Design: `D-UI` -> 中间双侧事件时间线; Prototype: `P-DETAIL-TIMELINE`.
- [ ] 16.3 RED: create `tests/ui/timeline-subagent-events.spec.ts` asserting subagent message/tool/permission/file/todo/diff/error events render, not only child session start/end. Run `npm test -- tests/ui/timeline-subagent-events.spec.ts`; expected failure. Refs: `REQ-UI`; Design: `D-UI` -> Agent 与 Subagent 事件呈现; Prototype: `P-DETAIL-SUBAGENT`.
- [ ] 16.4 GREEN: update `Timeline.tsx` to render all child session events returned by timeline API. Run `npm test -- tests/ui/timeline-subagent-events.spec.ts`; expected pass. Refs: `REQ-UI`; Design: `D-UI` -> Agent 与 Subagent 事件呈现; Prototype: `P-DETAIL-SUBAGENT`.
- [ ] 16.5 RED: create `tests/ui/timeline-parallel-subagents.spec.ts` asserting events in the same time bucket render in one row as side-by-side subagent columns. Run `npm test -- tests/ui/timeline-parallel-subagents.spec.ts`; expected failure. Refs: `REQ-UI`; Design: `D-UI` -> 并行 Subagent 布局; Prototype: `P-DETAIL-TIMELINE`, `P-DETAIL-SUBAGENT`.
- [ ] 16.6 GREEN: add `.timeline-parallel`, `cols-2`, `cols-3`, and overflow behavior to timeline rendering. Run `npm test -- tests/ui/timeline-parallel-subagents.spec.ts`; expected pass. Refs: `REQ-UI`; Design: `D-UI` -> 并行 Subagent 布局; Prototype: `P-DETAIL-TIMELINE`, `P-DETAIL-SUBAGENT`.
- [ ] 16.7 RED: create `tests/ui/timeline-agent-style.spec.ts` asserting main agent and subagent cards have distinct classes and visual markers. Run `npm test -- tests/ui/timeline-agent-style.spec.ts`; expected failure. Refs: `REQ-UI`; Design: `D-UI` -> Agent 与 Subagent 事件呈现; Prototype: `P-DETAIL-SUBAGENT`.
- [ ] 16.8 GREEN: implement main/subagent card classes and badges. Run `npm test -- tests/ui/timeline-agent-style.spec.ts`; expected pass. Refs: `REQ-UI`; Design: `D-UI` -> Agent 与 Subagent 事件呈现; Prototype: `P-DETAIL-SUBAGENT`.
- [ ] 16.9 RED: create `tests/ui/timeline-view-modes.spec.ts` asserting Chronological, By Session, and Critical Path buttons filter/group rows. Run `npm test -- tests/ui/timeline-view-modes.spec.ts`; expected failure. Refs: `REQ-UI`; Design: `D-UI` -> 时间线视图模式; Prototype: `P-DETAIL-TIMELINE`.
- [ ] 16.10 GREEN: implement view mode state and filtering. Run `npm test -- tests/ui/timeline-view-modes.spec.ts`; expected pass. Refs: `REQ-UI`; Design: `D-UI` -> 时间线视图模式; Prototype: `P-DETAIL-TIMELINE`.

## 17. Event Detail and Artifact Tabs

- [ ] 17.1 RED: create `tests/ui/event-detail.spec.ts` asserting selecting a timeline event shows type, name, status, time, duration, sequence, source quality, agent, subject, session, and redacted payload. Run `npm test -- tests/ui/event-detail.spec.ts`; expected failure. Refs: `REQ-UI`, `REQ-REDACT`; Design: `D-UI` -> 右侧事件详情面板; Prototype: `P-DETAIL-PANEL`.
- [ ] 17.2 GREEN: create `src/ui/components/EventDetailPanel.tsx`. Run `npm test -- tests/ui/event-detail.spec.ts`; expected pass. Refs: `REQ-UI`, `REQ-REDACT`; Design: `D-UI` -> 右侧事件详情面板; Prototype: `P-DETAIL-PANEL`.
- [ ] 17.3 RED: create `tests/ui/artifact-tabs.spec.ts` asserting Files, Todos, Permissions, and Messages tabs render counts and list items. Run `npm test -- tests/ui/artifact-tabs.spec.ts`; expected failure. Refs: `REQ-UI`; Design: `D-UI` -> Files/Todos/Permissions/Messages 视图; Prototype: `P-DETAIL-TABS`.
- [ ] 17.4 GREEN: create `src/ui/components/ArtifactTabs.tsx` and tab-specific list components. Run `npm test -- tests/ui/artifact-tabs.spec.ts`; expected pass. Refs: `REQ-UI`; Design: `D-UI` -> Files/Todos/Permissions/Messages 视图; Prototype: `P-DETAIL-TABS`.
- [ ] 17.5 RED: create `tests/ui/source-quality-labels.spec.ts` asserting raw, enriched, and inferred labels appear in timeline, session tree, and detail panel. Run `npm test -- tests/ui/source-quality-labels.spec.ts`; expected failure. Refs: `REQ-UI`, `REQ-RELATIONSHIPS`; Design: `D-UI` -> 空状态与不确定性; Prototype: `P-DETAIL-SUBAGENT`, `P-DETAIL-PANEL`.
- [ ] 17.6 GREEN: implement source quality badges across UI components. Run `npm test -- tests/ui/source-quality-labels.spec.ts`; expected pass. Refs: `REQ-UI`, `REQ-RELATIONSHIPS`; Design: `D-UI` -> 空状态与不确定性; Prototype: `P-DETAIL-SUBAGENT`, `P-DETAIL-PANEL`.

## 18. Replay Controls

- [ ] 18.1 RED: create `tests/ui/replay-controls.spec.ts` asserting previous, next, play/pause, speed, progress fill, and thumb state update with selected event index. Run `npm test -- tests/ui/replay-controls.spec.ts`; expected failure. Refs: `REQ-UI`; Design: `D-UI` -> 回放体验; Prototype: `P-DETAIL-REPLAY`.
- [ ] 18.2 GREEN: create `src/ui/components/ReplayControls.tsx`. Run `npm test -- tests/ui/replay-controls.spec.ts`; expected pass. Refs: `REQ-UI`; Design: `D-UI` -> 回放体验; Prototype: `P-DETAIL-REPLAY`.
- [ ] 18.3 RED: create `tests/ui/replay-keyboard.spec.ts` asserting ArrowLeft, ArrowRight, Space, and speed shortcut update replay state without focusing inputs. Run `npm test -- tests/ui/replay-keyboard.spec.ts`; expected failure. Refs: `REQ-UI`; Design: `D-UI` -> 回放体验; Prototype: `P-DETAIL-REPLAY`.
- [ ] 18.4 GREEN: implement keyboard bindings and current row scroll. Run `npm test -- tests/ui/replay-keyboard.spec.ts`; expected pass. Refs: `REQ-UI`; Design: `D-UI` -> 回放体验; Prototype: `P-DETAIL-REPLAY`.

## 19. Exports

- [ ] 19.1 RED: create `tests/export/json-export.test.ts` asserting run JSON export includes run, sessions, timeline, artifacts, and source quality. Run `npm test -- tests/export/json-export.test.ts`; expected failure. Refs: `REQ-EXTENSIONS`; Design: `D-CAPTURE` -> Exporter; `D-MILESTONES` -> M4.
- [ ] 19.2 GREEN: create `src/export/json-exporter.ts`. Run `npm test -- tests/export/json-export.test.ts`; expected pass. Refs: `REQ-EXTENSIONS`; Design: `D-CAPTURE` -> Exporter.
- [ ] 19.3 RED: create `tests/export/markdown-mermaid-export.test.ts` asserting Markdown replay and Mermaid sequence output include user, orchestrator, subagents, tool calls, permissions, files, and final message. Run `npm test -- tests/export/markdown-mermaid-export.test.ts`; expected failure. Refs: `REQ-EXTENSIONS`; Design: `D-MILESTONES` -> M4.
- [ ] 19.4 GREEN: create `src/export/markdown-exporter.ts` and `src/export/mermaid-exporter.ts`. Run `npm test -- tests/export/markdown-mermaid-export.test.ts`; expected pass. Refs: `REQ-EXTENSIONS`; Design: `D-MILESTONES` -> M4.
- [ ] 19.5 RED: create `tests/export/disabled-external-exporters.test.ts` asserting disabled OpenTelemetry, Langfuse, Sentry, and Phoenix exporters do not affect capture, storage, API, or UI. Run `npm test -- tests/export/disabled-external-exporters.test.ts`; expected failure. Refs: `REQ-EXTENSIONS`; Design: `D-CAPTURE` -> Exporter.
- [ ] 19.6 GREEN: add disabled-by-default exporter registry entries for OpenTelemetry, Langfuse, Sentry, and Phoenix with no network side effects while disabled. Run `npm test -- tests/export/disabled-external-exporters.test.ts`; expected pass. Refs: `REQ-EXTENSIONS`; Design: `D-CAPTURE` -> Exporter.

## 20. End-to-End Seeded Validation

- [ ] 20.1 RED: create `tests/e2e/seeded-run-fixture.test.ts` asserting a fixture run includes root session, child sessions, parallel subagent tool calls, permission, todo, file edit, diff, and final message. Run `npm test -- tests/e2e/seeded-run-fixture.test.ts`; expected failure. Refs: `REQ-CAPTURE`, `REQ-UI`; Design: `D-MILESTONES` -> 第一版最终验收场景; Prototype: `P-DETAIL-SUBAGENT`.
- [ ] 20.2 GREEN: create `tests/fixtures/runs/full-opencode-run.jsonl` with the required seeded run. Run `npm test -- tests/e2e/seeded-run-fixture.test.ts`; expected pass. Refs: `REQ-CAPTURE`, `REQ-UI`; Design: `D-MILESTONES` -> 第一版最终验收场景; Prototype: `P-DETAIL-SUBAGENT`.
- [ ] 20.3 RED: create `tests/e2e/jsonl-to-api.test.ts` asserting seeded JSONL replays to SQLite and API returns the same timeline, session tree, files, todos, permissions, and messages. Run `npm test -- tests/e2e/jsonl-to-api.test.ts`; expected failure. Refs: `REQ-REPLAY`, `REQ-API`; Design: `D-MILESTONES` -> 第一版最终验收场景.
- [ ] 20.4 GREEN: wire replay, SQLite projection, and API query path for seeded fixture. Run `npm test -- tests/e2e/jsonl-to-api.test.ts`; expected pass. Refs: `REQ-REPLAY`, `REQ-API`; Design: `D-MILESTONES` -> 第一版最终验收场景.
- [ ] 20.5 RED: create `tests/e2e/run-detail-ui.spec.ts` asserting browser UI shows centered timeline axis, agent/subagent left lane, user right lane, parallel subagent columns, agent/action titles, distinguishable subagent style, event detail, artifact tabs, and replay controls. Run `npm test -- tests/e2e/run-detail-ui.spec.ts`; expected failure. Refs: `REQ-UI`; Design: `D-UI` -> 第一版验收标准; Prototype: `P-DETAIL-LAYOUT`, `P-DETAIL-TIMELINE`, `P-DETAIL-SUBAGENT`, `P-DETAIL-PANEL`, `P-DETAIL-TABS`, `P-DETAIL-REPLAY`.
- [ ] 20.6 GREEN: complete UI integration against seeded API data. Run `npm test -- tests/e2e/run-detail-ui.spec.ts`; expected pass. Refs: `REQ-UI`; Design: `D-UI` -> 第一版验收标准; Prototype: `P-DETAIL-LAYOUT`, `P-DETAIL-TIMELINE`, `P-DETAIL-SUBAGENT`, `P-DETAIL-PANEL`, `P-DETAIL-TABS`, `P-DETAIL-REPLAY`.
- [ ] 20.7 RED: create `tests/e2e/non-disruptive-failures.test.ts` asserting forced adapter, JSONL, SQLite, enrichment, and exporter failures never reject the plugin hook call. Run `npm test -- tests/e2e/non-disruptive-failures.test.ts`; expected failure. Refs: `REQ-NONDISRUPTIVE`; Design: `D-CAPTURE` -> 错误处理.
- [ ] 20.8 GREEN: close any remaining fail-open integration gaps. Run `npm test -- tests/e2e/non-disruptive-failures.test.ts`; expected pass. Refs: `REQ-NONDISRUPTIVE`; Design: `D-CAPTURE` -> 错误处理.
- [ ] 20.9 VERIFY: run `npm test`, `npm run typecheck`, `npm run build`, and `openspec validate add-opencode-event-stream-observability`; expected all pass. Refs: all requirements; Design: `D-MILESTONES` -> 第一版最终验收场景.
