## Why

OpenCode sessions can involve primary agents, subagents, tool calls, permissions, todo updates, and file edits, but today those events are not organized into a replayable execution stream. A local observability plugin will make agent runs easier to debug, review, and explain without requiring a hosted monitoring platform.

## What Changes

- Add a local OpenCode observability plugin that captures session, message, tool, permission, todo, file, diff, and error events.
- Normalize OpenCode hook events into a runtime-neutral observation event model that can later support additional agent runtimes.
- Persist captured data using dual local storage: append-only JSONL for raw audit/replay and SQLite projections for UI queries.
- Provide a local read-only query API and replay UI focused on execution-sequence review and debugging.
- Track performance and cost fields as event metadata for later UI expansion, without making performance dashboards part of the first release.
- Reserve extension points for runtime adapters, storage drivers, relation resolvers, and exporters such as OpenTelemetry, Langfuse, Sentry, Phoenix, JSON, Markdown, and Mermaid.

## Capabilities

### New Capabilities

- `opencode-event-observability`: Capture, normalize, store, query, and replay OpenCode session event streams for local debugging and review.

### Modified Capabilities

- None.

## Impact

- Adds a new OpenCode plugin and local collector pipeline.
- Adds local JSONL and SQLite storage under a configurable data directory.
- Adds SQLite migrations, replay/rebuild tooling, a read-only local query API, and a browser-based replay UI.
- Adds a runtime-neutral event schema and extension interfaces for future non-OpenCode runtimes and external exporters.
- Introduces local data-safety requirements for redaction, raw payload handling, and failure isolation so observation never blocks normal OpenCode usage.
