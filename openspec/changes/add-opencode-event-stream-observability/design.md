## Context

OpenCode can produce rich agent execution activity across primary sessions, child sessions, messages, tool calls, permissions, todo updates, file edits, and diffs. The project needs a local-first way to capture those events and replay them as an implementation sequence for debugging and review.

This change starts with OpenCode only, but the collector boundaries are shaped so the same event model can later support other agent runtimes. The first release prioritizes execution replay and debugging. Performance and cost data are captured as metadata but are not first-class dashboard features yet.

## Goals / Non-Goals

**Goals:**

- Capture OpenCode session activity through a plugin without disrupting normal OpenCode execution.
- Normalize raw OpenCode events into a runtime-neutral observation model.
- Preserve raw-but-redacted events in append-only JSONL and project them into SQLite for UI queries.
- Provide a local read-only query API and UI for run replay, session/subagent trees, timelines, event details, files, todos, permissions, and messages.
- Mark inferred relationships explicitly so users can distinguish raw, enriched, and inferred evidence.
- Provide extension interfaces for future runtime adapters, storage drivers, relation resolvers, and exporters.

**Non-Goals:**

- Hosted observability, multi-user collaboration, authentication, or cloud synchronization.
- Full APM dashboards, alerting, long-term metrics aggregation, or cost analytics in the first release.
- Guaranteed perfect causality for every raw event when OpenCode does not expose stable relationship IDs.
- Implementing OpenTelemetry, Langfuse, Sentry, or Phoenix exporters in the first release.
- Modifying OpenCode core behavior.

## Decisions

### Use a local plugin package with daemon-shaped boundaries

The first implementation will run as an OpenCode plugin and include the collector, local storage, query API, and UI in one local package. Internally, the package will keep clear boundaries between adapter, collector core, stores, query API, and UI.

Alternatives considered:

- A standalone daemon from day one would be cleaner for multi-runtime support, but it adds process management, port management, and retry complexity before the value is proven.
- A JSONL-only plugin would be fastest, but it would make timeline queries, filtering, and replay UI performance weaker.

Rationale: a local package provides the shortest working path while preserving a later extraction path for a daemon.

### Normalize through `ObservationEvent`

The OpenCode adapter will convert raw hook payloads into `ObservationEvent` records with stable fields such as `eventId`, `runtime`, `kind`, `phase`, `traceId`, `sessionId`, `parentSessionId`, `messageId`, `spanId`, `parentSpanId`, `actor`, `subject`, `status`, `timing`, `metrics`, `links`, `payload`, and `raw`.

Rationale: the UI, storage, relation resolver, and exporters must not depend directly on OpenCode-specific payload shapes.

### Use JSONL as the source of truth and SQLite as projection

Every normalized event is first written to append-only JSONL. SQLite is then updated as a query projection for runs, sessions, events, spans, messages, tools, files, todos, and permissions.

Rationale: JSONL makes ingestion durable and replayable. SQLite makes the UI fast enough for local filtering, grouping, and details. If SQLite schema changes or projection fails, the index can be rebuilt from JSONL.

### Resolve relationships in layers

The relation resolver will use three layers:

- Strong IDs from raw events when available.
- Time-window matching for paired events such as tool before/after and permission asked/replied.
- Enrichment from OpenCode server APIs during session idle, session error, message update, and UI lazy refresh.

Any relationship that is not directly present in raw data will be marked as inferred.

### Enrich asynchronously

Hooks should enqueue work quickly and avoid blocking OpenCode. The collector may later call OpenCode server endpoints to fill in children, messages, diffs, todos, and error context.

Rationale: enrichment improves replay quality, but capture safety is more important than perfect immediate completeness.

### Serve UI through a read-only local API

The browser UI will read from a local query API rather than directly opening SQLite. Initial API routes include runs, run details, timeline, sessions, spans, messages, files, todos, permissions, events, and tool details.

Rationale: a query API keeps UI code independent from database internals and makes a future daemon extraction straightforward.

### Use a centered bilateral timeline for run detail

The run detail timeline will use a centered vertical axis. Agent and subagent events render on the left side of the axis, while user events render on the right side. Agent event titles must include the specific agent name and action instead of a generic assistant label.

Subagent events are first-class timeline events. The UI must show their internal message, tool, permission, file, todo, diff, and error activity. When multiple subagent events share a timeline node or time bucket, they render in the same row as side-by-side columns, with each column representing a subagent execution branch. Main agent and subagent events use distinct visual styles.

Rationale: this layout makes user input, orchestration work, and parallel subagent execution visually separable without losing chronological flow.

### Default to conservative redaction

The first release will default to summary capture and redacted raw payloads. Capture levels are `metadata`, `summary`, and `raw`. Raw mode must be explicit.

Rationale: tool arguments, command output, message content, environment snippets, and file diffs can contain secrets.

### Reserve exporter interfaces but keep exporters out of MVP scope

The system will define exporter interfaces and optional configuration, but the first release will only provide local JSON, Markdown, and Mermaid export if implemented after the core replay path is complete.

Rationale: external exporters are useful, but the local replay loop is the core value.

## Risks / Trade-offs

- OpenCode payloads may not expose stable relationship IDs for every event -> use layered resolution and mark inferred links explicitly.
- Plugin I/O may slow down OpenCode -> keep hook handlers short, enqueue work, batch writes, and fail open on errors.
- Raw event payloads may include secrets -> default to redaction and summary capture, and require explicit raw capture configuration.
- SQLite schema may evolve during early development -> treat JSONL as source of truth and provide replay/rebuild tooling.
- The UI can expand into a general monitoring dashboard too early -> scope the first UI to single-run replay and debugging.
- OpenCode server may not be running or reachable for enrichment -> capture must still work from plugin events alone and show missing enrichment state.

## Migration Plan

1. Add the OpenCode plugin, event schema, redaction, and JSONL store.
2. Add SQLite migrations, projections, and replay tooling.
3. Add relation resolution for sessions, tools, permissions, messages, files, and todos.
4. Add read-only local query API.
5. Add run list and run detail replay UI.
6. Add asynchronous enrichment from OpenCode server APIs.
7. Add export commands after the core replay path is stable.

Rollback is local-first: disable the plugin or set `enabled=false`. Existing JSONL and SQLite files can remain on disk and do not affect OpenCode execution.

## Open Questions

- Confirm the exact raw payload fields exposed by the installed OpenCode version for each hook type before locking adapter fixtures.
- Decide the default data directory per platform during implementation.
- Decide whether the UI server is started automatically by the plugin or launched by a separate CLI command.
- Decide whether Markdown and Mermaid export are part of the first release or the first follow-up.
