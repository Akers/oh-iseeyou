## ADDED Requirements

### Requirement: Capture OpenCode execution events
The system SHALL capture OpenCode session, message, tool, permission, todo, file, diff, and error activity through an OpenCode plugin.

#### Scenario: Session activity is captured
- **WHEN** OpenCode creates, updates, idles, or errors a session
- **THEN** the system records corresponding observation events with the OpenCode runtime, session identifier, timestamp, status, and raw source event name

#### Scenario: Tool activity is captured
- **WHEN** OpenCode emits tool execution before and after events
- **THEN** the system records tool start and end observation events with the tool name, associated session, timing data, input summary, output summary, and error summary when present

#### Scenario: Review activity is captured
- **WHEN** OpenCode emits permission, todo, file, message, or diff events
- **THEN** the system records observation events that can be shown in a run replay timeline

### Requirement: Avoid disrupting OpenCode execution
The system MUST NOT break or block normal OpenCode behavior when observation capture, normalization, storage, or enrichment fails.

#### Scenario: Storage write fails
- **WHEN** the SQLite projection write fails after an event is captured
- **THEN** the plugin continues processing future OpenCode events and preserves the event in JSONL when possible

#### Scenario: Normalization fails
- **WHEN** a raw OpenCode event cannot be normalized
- **THEN** the plugin records a system failure event or local diagnostic entry and does not throw the error back into OpenCode

### Requirement: Normalize events into a runtime-neutral model
The system SHALL convert raw OpenCode events into `ObservationEvent` records that are independent of OpenCode-specific payload shapes.

#### Scenario: Normalized event has required identifiers
- **WHEN** an OpenCode event is captured
- **THEN** the normalized event includes `schemaVersion`, `eventId`, `runtime`, `kind`, `phase`, `timestamp`, `sequence`, `traceId`, and `sessionId`

#### Scenario: Normalized event preserves runtime details
- **WHEN** an OpenCode event contains runtime-specific payload data
- **THEN** the normalized event preserves source details under raw payload fields subject to configured redaction

### Requirement: Persist events to JSONL and SQLite
The system SHALL use append-only JSONL as the raw event source of truth and SQLite as a query projection.

#### Scenario: Event is captured successfully
- **WHEN** a normalized observation event is accepted by the collector
- **THEN** the system appends an envelope to JSONL and projects the event into SQLite

#### Scenario: SQLite is unavailable
- **WHEN** SQLite projection is unavailable but JSONL is writable
- **THEN** the system still appends the event to JSONL and marks the projection as needing replay

### Requirement: Rebuild projections from JSONL
The system SHALL provide replay tooling that can rebuild the SQLite projection from JSONL event logs.

#### Scenario: SQLite database is deleted
- **WHEN** a user runs the replay command against existing JSONL files
- **THEN** the system recreates SQLite tables and projections for runs, sessions, events, spans, messages, tools, files, todos, and permissions

#### Scenario: Schema changes
- **WHEN** SQLite schema changes between versions
- **THEN** the system can rebuild the projection from JSONL without requiring raw event recapture

### Requirement: Model runs, sessions, spans, and relationships
The system SHALL organize captured events into replayable runs with session trees, spans, and related artifacts.

#### Scenario: Root session creates a run
- **WHEN** a root OpenCode session is captured
- **THEN** the system creates or updates a run identified by a trace identifier and linked to the root session

#### Scenario: Child sessions are linked
- **WHEN** child session information is available from raw events or enrichment
- **THEN** the system links child sessions to their parent session in the same run

#### Scenario: Inferred relationships are visible
- **WHEN** the system infers a relationship using time-window or heuristic matching
- **THEN** the relationship is marked as inferred in query results and UI details

### Requirement: Resolve paired execution spans
The system SHALL pair start and end events for tools, permissions, sessions, and other span-like work units when enough evidence is available.

#### Scenario: Tool span is completed
- **WHEN** a tool start event and matching tool end event are captured
- **THEN** the system records a completed tool span with duration, status, input summary, output summary, and error summary when present

#### Scenario: Permission wait is completed
- **WHEN** a permission asked event and matching permission replied event are captured
- **THEN** the system records permission decision and wait duration linked to the related session and tool when available

### Requirement: Enrich captured data from OpenCode server APIs
The system SHALL support asynchronous enrichment from OpenCode server APIs when a server URL is configured and reachable.

#### Scenario: Session becomes idle
- **WHEN** a session idle event is captured and enrichment is enabled
- **THEN** the system attempts to fetch children, messages, diffs, and todo context for that session

#### Scenario: Enrichment fails
- **WHEN** the configured OpenCode server is unavailable or returns an error
- **THEN** the system keeps the captured events, records enrichment failure diagnostics, and continues without blocking replay

### Requirement: Expose a read-only local query API
The system SHALL provide a read-only local API for querying runs, timelines, sessions, spans, messages, tools, files, todos, permissions, and individual events.

#### Scenario: List runs
- **WHEN** the UI requests the runs list
- **THEN** the API returns recent runs with title, project, status, timing, session count, tool count, file count, permission count, and error count when available

#### Scenario: Load run timeline
- **WHEN** the UI requests a run timeline
- **THEN** the API returns events ordered by timestamp and sequence with source quality metadata such as raw, enriched, or inferred

### Requirement: Provide a local replay UI
The system SHALL provide a local browser UI focused on single-run execution replay and debugging.

#### Scenario: Open run details
- **WHEN** a user opens a run
- **THEN** the UI shows a session tree, unified timeline, event detail panel, and tabs for files, todos, permissions, and messages

#### Scenario: Timeline uses bilateral event lanes
- **WHEN** a user opens a run detail timeline
- **THEN** the timeline axis is centered with agent and subagent events on the left side and user events on the right side

#### Scenario: Subagent events are visible
- **WHEN** a run contains child session or subagent activity
- **THEN** the UI shows the subagent's internal message, tool, permission, file, todo, diff, and error events instead of only showing child session start and end summaries

#### Scenario: Parallel subagent events share a timeline row
- **WHEN** multiple subagent events occur at the same timeline node or time bucket
- **THEN** the UI displays those events in the same row as side-by-side columns, with each column representing a subagent execution branch

#### Scenario: Agent event labels identify the agent and action
- **WHEN** the UI renders an agent or subagent event
- **THEN** the event title includes the specific agent name and action, such as `Orchestrator thinking`, `Orchestrator ToolCall: read`, or `Fixer ToolCall: write`

#### Scenario: Main agent and subagent styles differ
- **WHEN** the UI renders both main agent and subagent events
- **THEN** the visual treatment distinguishes main agent events from subagent events while preserving timeline readability

#### Scenario: Filter by session
- **WHEN** a user selects a session or child session
- **THEN** the UI filters the timeline and related artifacts to that session while preserving run context

#### Scenario: Inspect an event
- **WHEN** a user selects a timeline event
- **THEN** the UI shows event identifiers, actor, subject, status, timing, related session/message/span links, summaries, and redacted raw payload details when available

### Requirement: Protect sensitive data by default
The system MUST redact sensitive data by default and require explicit configuration for raw payload capture.

#### Scenario: Secret-like field is captured
- **WHEN** an event payload contains fields such as token, authorization, cookie, password, secret, or private key material
- **THEN** the system redacts those values before storing displayable summaries or redacted raw payloads

#### Scenario: Raw capture is disabled
- **WHEN** capture level is metadata or summary
- **THEN** the system stores summaries and metadata without storing full raw tool arguments, command output, message content, or diffs in SQLite display fields

### Requirement: Track performance and cost metadata
The system SHALL preserve performance and cost-related metadata when it is present in captured or enriched events.

#### Scenario: Token metrics are available
- **WHEN** an event or message includes model, token, latency, or cost information
- **THEN** the system stores the values as metadata for later analysis without requiring first-release dashboard views

### Requirement: Provide extension points for future runtimes and exporters
The system SHALL define interfaces for runtime adapters, storage drivers, relation resolvers, and exporters.

#### Scenario: Add a future runtime
- **WHEN** a new runtime adapter is added
- **THEN** the collector and UI can consume its normalized observation events without depending on that runtime's raw event shape

#### Scenario: Add an exporter
- **WHEN** an exporter implementation is enabled
- **THEN** the exporter receives observation events through the exporter interface without changing the capture and storage pipeline
