# NDJSON Events

When the parsed `aictrl run --format json` handler starts, the CLI emits newline-delimited JSON (NDJSON) events to stdout. Each line is a self-contained JSON object with the following base shape:

```json
{
  "type": "<event_type>",
  "timestamp": 1741500000000,
  "invocationID": "7d142250-8bdc-43df-99af-efa252db62a7",
  "sessionID": "session_01abc..."
}
```

`invocationID` is present on every event from `run --format json`. `sessionID` is present only after a real session has been created; invocation events never fabricate one.

The schema is versioned via `invocation_start.schemaVersion` and `session_start.schemaVersion`. This document describes **schema version `"1"`**. Consumers should pin to this version and treat unknown fields and event types as forward-compatible additions. The `retry` event is an additive event type, so `SCHEMA_VERSION` remains `"1"`.

The invocation envelope covers accepted `run --format json` executions from the first line of the parsed handler through validation, bootstrap, session creation, and execution. Argument-parser failures, other commands, and process-global uncaught exceptions or unhandled rejections are outside this contract.

## Lifecycle Events

### `invocation_start`

Emitted once, before any selected stdin is read and before run validation or bootstrap begins. Stdin is selected by a standalone `-` message operand (including after `--`), or by no message operands with non-terminal stdin. A supplied ordinary prompt does not read stdin. Repeated markers cause one read and are removed before message and derived-title assembly. An explicitly selected stream still waits for EOF; no stdin deadline is implied by this event.

Missing required option values and unknown options fail in the argument parser, before the handler starts. They exit with a parser error and do not emit invocation events. Failures after the handler starts retain the invocation lifecycle below.

```json
{
  "type": "invocation_start",
  "timestamp": 1741500000000,
  "schemaVersion": "1",
  "invocationID": "7d142250-8bdc-43df-99af-efa252db62a7"
}
```

This event intentionally has no `sessionID`, because a session does not exist yet.

### `invocation_error`

Emitted for a fatal error before session creation, immediately before `invocation_complete`.

```json
{
  "type": "invocation_error",
  "timestamp": 1741500000001,
  "schemaVersion": "1",
  "invocationID": "7d142250-8bdc-43df-99af-efa252db62a7",
  "phase": "validation",
  "code": "INVOCATION_FILE_NOT_FOUND",
  "message": "Invocation failed during validation"
}
```

- `phase` (string, **required**) — one of `validation`, `stdin`, `bootstrap`, or `session`.
- `code` (string, **required**) — stable machine-readable error category. Known failures use
  `INVOCATION_INVALID_DIRECTORY`, `INVOCATION_FILE_NOT_FOUND`, `INVOCATION_EMPTY_INPUT`,
  `INVOCATION_INVALID_ARGUMENTS`, or `INVOCATION_SESSION_CREATE_FAILED`. Unexpected failures use
  `INVOCATION_<PHASE>_FAILED`, where `<PHASE>` is `VALIDATION`, `STDIN`, `BOOTSTRAP`, or `SESSION`.
- `message` (string, **required**) — sanitized human-readable phase summary. Details remain on stderr and in the log.

Errors after a real session has been created use `session_error` instead. They also set
`invocation_complete.status` to `error`, so the invocation result always agrees with the process result.

### `invocation_complete`

Emitted exactly once for every started invocation.

```json
{
  "type": "invocation_complete",
  "timestamp": 1741500000123,
  "schemaVersion": "1",
  "invocationID": "7d142250-8bdc-43df-99af-efa252db62a7",
  "sessionID": "session_01abc...",
  "status": "completed",
  "durationMs": 123
}
```

- `status` (string, **required**) — `completed` or `error`.
- `durationMs` (number, **required**) — elapsed invocation time.
- `sessionID` (string, optional) — included only when a real session was created.

### `session_start`

Emitted once when the session begins.

```json
{
  "type": "session_start",
  "schemaVersion": "1",
  "model": "anthropic/claude-sonnet-4-20250514",
  "agent": "default",
  "permissions": [
    { "permission": "*", "pattern": "*", "action": "allow" },
    { "permission": "edit", "pattern": "*aictrl.json", "action": "ask" },
    { "permission": "bash", "pattern": "rm *", "action": "deny" }
  ]
}
```

- `schemaVersion` (string, **required**) — pinned contract version. Currently `"1"`.
- `permissions` (array, **required**) — the ruleset this session's tool calls are evaluated against, in evaluation order: the agent's built-in defaults, then the config `permission` rules, then the agent's own `agent.<name>.permission` rules (the `--agent` or default agent; with `--command`, the command's `agent` unless the command runs as a subtask), then the session's rules. The **last** rule whose `permission` and `pattern` match a call decides it, so a later rule overrides an earlier one. In headless mode, any call not decided by an `allow` rule is rejected. Empty with `--attach`, where the attached server owns the ruleset, and when the session or the agent the turn runs under cannot be resolved: an unknown default agent, or with `--command`, a command whose `agent` does not resolve (the run then fails with `session_error`).

### `tool_catalog`

Emitted once per session, immediately after `session_start` and before the first model turn (present even for zero-turn or immediately-failing runs). Reports builtin registry and resolved MCP tool inventory, plus in-scope skills. This session-level snapshot supports inventory diagnostics; it is not the effective tool list for each model request.

```json
{
  "type": "tool_catalog",
  "sessionID": "ses_…",
  "timestamp": 1741500000000,
  "tools": [
    { "name": "aictrl_record_finding", "source": "mcp", "server": "aictrl" },
    { "name": "aictrl_record_review_completed", "source": "mcp", "server": "aictrl" },
    { "name": "bash", "source": "builtin" },
    { "name": "read", "source": "builtin" }
  ],
  "skills": [
    { "name": "code-review", "version": "1.4.0" },
    { "name": "fullstack-code-review", "version": null }
  ]
}
```

#### `tools[]` — builtin registry and resolved MCP inventory for this session

- **`name`** (string, **required**) — the tool/function identifier used when a tool is dispatched. Mirrors upstream `ToolListItem.id`. For MCP tools this is `{serverName}_{toolName}` (both sanitised to `[a-zA-Z0-9_-]`). The identifier does not guarantee inclusion in a model request.
- **`source`** (string, **required**) — `"builtin"` for tools built into the CLI; `"mcp"` for tools provided by a connected MCP server.
- **`server`** (string, optional) — the MCP server (client name from config) that provides this tool. Present only when `source` is `"mcp"`.

`description` and `parameters` are intentionally omitted to keep the event lean. `name` + `source` identify inventory entries and their provenance; they do not prove dispatch exposure.

#### `skills[]` — skill packs resolved for this session (separate from `tools[]`)

Only skills in scope for the run are listed; see [Skill Events](#skill-events).

- **`name`** (string, **required**) — skill name from `SKILL.md` frontmatter.
- **`version`** (string or null, **required**) — version string from the `version` field in `SKILL.md` frontmatter. `null` when no version is declared.

> **Use case:** A server-side completion gate (aictrl-dev/aictrl #3216) can use `tools[]` to detect missing expected inventory and `skills[]` to record resolved skill versions. To verify that `aictrl_record_finding` and `aictrl_record_review_completed` were offered on a particular turn, it must inspect that actual model request's dispatched function list after filtering. Inventory presence alone proves neither dispatch nor a successful review-tool call.
>
> **Inventory versus dispatch:** Builtin entries reflect the _instance-level superset_ registered in `ToolRegistry`; model-specific builtin filters are applied when resolving each request. MCP entries come from connected servers' resolved tool catalogs. Both sources can be excluded by effective work-tool selection, permissions or request-specific disabling. The shared MCP naming helper guarantees identifier consistency, not inclusion in the dispatched function list.

### `session_complete`

Emitted once when the session ends (success or failure).

```json
{
  "type": "session_complete",
  "durationMs": 12345,
  "error": null
}
```

`error` is `null` on success, or a string describing the failure.

> **Deprecated in v1.** Prefer the structured `session_error` event for new consumers. `session_complete.error` remains populated for back-compat and will be removed in a future schema version.
>
> Note: `session_error` is only emitted when the session terminates abnormally (provider/auth/rate-limit/timeout/OOM/interruption/termination). Non-fatal errors that accumulate during an otherwise-successful run surface as individual `error` events and may also appear concatenated in `session_complete.error` without a preceding `session_error`. Alerting logic should key on `session_error`, not on `session_complete.error`.

### `session_error`

Emitted immediately before `session_complete` when the session terminates abnormally.

```json
{
  "type": "session_error",
  "reason": "rate_limit",
  "code": "429",
  "message": "Rate limit exceeded"
}
```

- `reason` (string, **required**) — one of `rate_limit`, `usage_limit`, `auth`, `timeout`, `oom`, `provider`, `interrupted`, `terminated`, `unknown`. A model stream idle timeout produces `timeout`; `SIGINT` produces `interrupted`; `SIGTERM` produces `terminated`. Signals are not inferred to be timeouts. The set is open: consumers should treat an unrecognised reason like `unknown`.
- `code` (string, optional) — provider HTTP status code, error code, or conventional signal-derived exit code (`130` for `SIGINT`, `143` for `SIGTERM`) when available. A model stream idle timeout emits `MODEL_STREAM_IDLE_TIMEOUT` and persists a `StreamIdleTimeoutError` on the assistant message. A provider usage limit emits `PROVIDER_USAGE_LIMIT`.
- `message` (string, **required**) — human-readable error message.
- `resetAt` (number, optional) — for `usage_limit`, when the provider said the limit resets, in Unix milliseconds. It comes from `Retry-After` / `retry-after-ms`, or from the reset time in a Z.ai quota message. Omitted when the provider gave no reset time the CLI can read, or one too far away to be a valid date.

**Provider usage limits.** A provider usage or quota limit that will not reset soon fails the run immediately instead of retrying. The bound is 5 minutes: `MAX_RETRY_ATTEMPTS` (10) times the 30-second backoff cap. A limit is recognised when:

- an HTTP 429 response has a `Retry-After` or `retry-after-ms` header asking for a single wait longer than 5 minutes, or
- an HTTP 429 response has a known quota-exhausted shape. Currently this is the Z.ai GLM Coding Plan rolling five-hour (`1308`) and weekly or monthly (`1310`) quota codes, or a `Usage limit reached for <n> hour` message. Z.ai gives the reset only in the message, as `reset at YYYY-MM-DD HH:MM:SS` with no time zone. The CLI reads it as UTC+8 (a fixed `+08:00` offset). A quota whose reset is 5 minutes away or less still retries. A quota whose reset is missing or cannot be read fails fast without `resetAt`.

The run emits no `retry` event. The failed turn ends with an `error` status, `session_error` has `reason: "usage_limit"` and `code: "PROVIDER_USAGE_LIMIT"`, and `invocation_complete.status` is `error`. Headless execution exits 1. The message starts with `Provider usage limit reached` and keeps the provider's text, which can name its own reset time. Any other 429 still retries as `rate_limited`: one that asks for a wait of 5 minutes or less, a known quota that resets within 5 minutes, or one with no reset hint and no known quota shape. Those retries follow the bounded delays described under [`retry`](#retry).

```json
{
  "type": "session_error",
  "reason": "usage_limit",
  "code": "PROVIDER_USAGE_LIMIT",
  "message": "Provider usage limit reached, resets at 2026-10-17T18:00:00.000Z: Too Many Requests",
  "resetAt": 1792260000000
}
```

## Message Events

### `retry`

Emitted when a primary-session model attempt fails with a retryable error and the CLI schedules another attempt. This includes a thought-only `unknown` finish with no tool call or non-empty text. It is not emitted after retries are exhausted, for a provider usage limit (see `session_error`), for a provider-requested wait over 5 minutes (see Retry delays below), or for an `unknown` finish that includes text or a tool call.

```json
{
  "type": "retry",
  "timestamp": 1741500000000,
  "schemaVersion": "1",
  "invocationID": "7d142250-8bdc-43df-99af-efa252db62a7",
  "sessionID": "session_01abc...",
  "attempt": 1,
  "code": "no_finish_reason",
  "next": 1741500001000
}
```

- `attempt` (number, **required**) — retry number, starting at 1.
- `code` (string, **required**) — safe retry reason: `no_finish_reason`, `rate_limited`, `overloaded`, `server_error`, `network`, or `unknown`. Provider error text is omitted from this event.
- `retry.code` `rate_limited` maps to `session_error.reason` `rate_limit`; `no_finish_reason`, `overloaded`, `server_error`, and `network` are retry-only codes.
- `next` (number, **required**) — scheduled next-attempt time in Unix milliseconds.

**Retry delays.** No single wait between attempts exceeds 5 minutes, whatever the status code or headers. Each retry waits for the provider's `Retry-After` / `retry-after-ms` when it asks for a positive wait, or else for exponential backoff of 2 s, 4 s, 8 s and 16 s, then 30 s for each later attempt. A retryable error whose provider asks for a wait longer than 5 minutes is not retried: a 429 fails as a provider usage limit (see `session_error`), and any other status (for example a 503 or 529 "overloaded" with `retry-after: 18000`) fails with that provider error, so `session_error.reason` is classified from its status as usual (`provider` for a 5xx). Neither emits a `retry` event. With at most 10 retries, the waits total at most 50 minutes when every response asks for 5 minutes, and 3.5 minutes (210 s) when no response gives a retry hint.

### `user_message`

Emitted once for each primary-session user message, after all of its parts are stored. This covers the prompt (with its `-f` file parts and any agent or subtask parts), the `--command` expansion, and the user messages the session loop creates itself: the compaction request, the compaction "continue" message and the message that asks the model to summarize a subtask's output.

```json
{
  "type": "user_message",
  "messageID": "msg_01abc...",
  "agent": "build",
  "model": { "providerID": "anthropic", "modelID": "claude-sonnet-4-20250514" },
  "parts": [
    {
      "id": "prt_01abc...",
      "messageID": "msg_01abc...",
      "sessionID": "session_01abc...",
      "type": "text",
      "text": "Fix the failing test"
    }
  ],
  "sequenceNum": 1
}
```

- `messageID` (string, **required**) — stable user-message identity. Assistant messages it triggers carry it as their `parentID`.
- `agent` (string, **required**) — the agent the message was sent to.
- `model` (object, **required**) — `{ providerID, modelID }` the message was sent with.
- `parts` (array, **required**) — the message's parts exactly as stored, in the order they were written. Parts the CLI derived from the input have `synthetic: true`; for example, the text a `-f` file or MCP resource expands to, or the compaction "continue" text. A compaction request has a single `compaction` part. Parts are not truncated: a `file` part can carry a `data:` URL, so consumers must accept arbitrarily large lines, as for `reasoning`.
- `sequenceNum` (number, **required**) — the same per-session counter as `text`, `reasoning` and `tool_use`. A `user_message` is emitted before any event of the assistant turn it triggers, so its `sequenceNum` is lower than theirs.

Ordinary prompt text joins normalized message operands with spaces without adding quote or backslash encoding; selected stdin is appended after one actual newline. Command templates receive exact structured operands and the selected stream as one final positional data operand. The highest numbered placeholder joins its remaining operands with spaces. Raw `$ARGUMENTS`, plugin arguments and command-executed arguments use the textual projection `argv.join(" ")` plus a newline and exact selected stdin. Existing string SDK inputs retain their legacy lexer. Literal dollar replacement tokens are not interpreted as JavaScript replacement instructions. These data-fidelity rules do not establish attached receiver support.

Only shell spans present in the original resolved command template execute. Argument values, selected stdin, fallback text and captured shell output are never rescanned for placeholders or shell spans. In original shell spans, numbered placeholders bind scalar data using the original template's global highest-position suffix rule, while `$ARGUMENTS` binds the decoded operand vector. Bun supplies unquoted vector elements as separate arguments and quoted vectors as one space-joined scalar; missing numbered values bind empty scalars. This intentionally replaces raw shell-source interpolation while keeping the existing template-source authority, trusted operators and explicit interpreters. It is independent of model tool permissions and is not a sandbox. The expanded template keeps its outer whitespace trim before user-message parts are resolved.

The StructuredOutput corrective reminder is not a stored user message. It is added to the next model request only, so it emits no `user_message`; `structured_output_rejected` reports each corrective turn instead. Child-session (subagent) user messages are not emitted, matching `text`.

### `message_complete`

Emitted when a primary-session assistant message finishes (one per LLM turn). Child-session assistant messages are
excluded; they are reported as [`subagent_message_complete`](#subagent_message_complete). To total a run, see
[Totalling a run](#totalling-a-run).

```json
{
  "type": "message_complete",
  "messageID": "msg_01abc...",
  "modelID": "claude-sonnet-4-20250514",
  "providerID": "anthropic",
  "agent": "default",
  "status": "completed",
  "usageStatus": "reported",
  "cost": { "input": 0.003, "output": 0.012, "cache": { "read": 0, "write": 0 } },
  "tokens": {
    "total": 11360,
    "input": 1024,
    "output": 512,
    "reasoning": 0,
    "cache": { "read": 8800, "write": 1024 }
  },
  "context": { "used": 10848, "limit": 200000, "ratio": 0.05424 },
  "finish": "tool-calls"
}
```

- `messageID` (string, **required**) — stable assistant-message identity. A message produces at most one `message_complete`; consumers should use this field rather than timestamps for identity.
- `status` (string, **required**) — `"completed"`, `"error"`, or `"aborted"`.
- `usageStatus` (string, **required**) — `"reported"` when the provider supplied usage, `"missing"` when it did not, or `"estimated"` for an explicitly estimated future source. The CLI does not currently estimate usage.
- `finish` (string, optional) — provider finish reason, such as `"tool-calls"`, `"end_turn"`, or `"max_tokens"`. It can be absent on failed or aborted turns.

**`tokens`** (5-way breakdown, mirrors upstream `LLM.Usage`):

- `total` (number) — provider-reported total, or a finite total computed from sufficient reported components.
- `input` (number) — raw input tokens billed at the standard input rate.
- `output` (number) — output (completion) tokens.
- `reasoning` (number) — extended-thinking / reasoning tokens (0 when thinking is off).
- `cache.read` (number) — tokens served from the prompt cache (billed at cache-read rate). Distinguishes cache hits from fresh input.
- `cache.write` (number) — tokens written to the prompt cache (billed at cache-write rate).

These fields are non-overlapping: a token is counted in exactly one bucket.

`tokens` is `null` when `usageStatus` is `"missing"`. This distinguishes unavailable usage from a provider-reported zero, which has `usageStatus: "reported"` and numeric zero fields. The additional identity, status, and provenance fields are additive to schema v1; successful events retain the existing `modelID`, `providerID`, `agent`, `cost`, `tokens`, `context`, and `finish` fields.

For compatibility with sessions written before usage provenance was persisted, a legacy terminal message with a finish reason is treated as `"reported"`; one without a finish reason is treated as `"missing"`.

**`context`** (context-window utilization):

- `used` (number) — tokens occupying the model's context window this turn: `input + cache.read + cache.write`.
- `limit` (number) — the model's total context-window size in tokens, sourced from the provider registry: the built-in model catalog plus `provider` config (`model.limit.context`). With `aictrl run --attach`, the attached server's provider registry is used instead.
- `ratio` (number) — `used / limit` (≥0; may exceed 1 if usage exceeds the model's registered limit). A value approaching or exceeding 1 signals context-exhaustion risk.
- `null` — emitted when the model's context limit is not known (e.g. unregistered custom endpoint), or usage is missing.

**Terminal reason semantics (schema v1)**

A provider can finish an HTTP stream normally while reporting a failed model turn. `error` and `content-filter` finishes persist a nonretryable `APIError` with `data.metadata.finishReason`; they emit `message_complete.status: "error"`, `session_error.reason: "provider"`, a populated `session_complete.error`, and `invocation_complete.status: "error"`. Headless execution exits 1 after flushing output. Partial text, completed tools, and reported usage remain available. No automatic recovery is attempted.

An `unknown` finish is triaged by delivered output. Nonempty text becomes `stop`; a delivered tool call continues the loop. With neither, the attempt is retried, its output parts and usage are rolled back, and a `retry` event is emitted for each scheduled retry. Exhaustion produces a terminal error with `data.metadata.finishReason: "unknown"`. A pending tool input alone does not count as a delivered call. The agent step cap emits a terminal error; when it applies to an unfinished model turn, the provider's finish reason is preserved rather than rewritten as `stop`.

| Finish or termination         | Behavior                                                                                                                           |
| ----------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| `error`                       | Failed model turn; session/invocation failure and exit 1.                                                                          |
| `content-filter`              | Failed model turn with a visible content-filter message; exit 1.                                                                   |
| `stop`                        | Completed turn, including empty output.                                                                                            |
| `tool-calls`                  | Completed model turn; run tools and continue the session loop.                                                                     |
| `length`                      | Existing behavior: completed turn; preserve the reason so consumers can identify truncation.                                       |
| `unknown`                     | Text becomes `stop`; a delivered tool call continues; no visible output retries, then fails on exhaustion.                         |
| Agent step cap                | Terminal error; preserve the unfinished model turn's provider finish, or emit a session-level error after a subtask or compaction. |
| Other nonempty finish         | Existing behavior: end the loop without inferring failure from an unfamiliar reason.                                               |
| Thrown provider error         | Existing retry/error handling; unrecoverable failures emit the failure lifecycle.                                                  |
| Provider usage limit          | Not retried for a 429 that waits over 5 minutes or is a known quota without a sooner reset; `usage_limit` and exit 1.              |
| Long provider-requested wait  | Not retried for any other status that waits over 5 minutes; the provider error fails the run and exits 1.                          |
| Cancellation / stream timeout | Existing cancellation and timeout lifecycle; not reclassified as a provider finish error.                                          |

With pinned Google SDK 2.0.54, `IMAGE_SAFETY`, `RECITATION`, `SAFETY`, `BLOCKLIST`, `PROHIBITED_CONTENT`, and `SPII` map to `content-filter`; `MALFORMED_FUNCTION_CALL` maps to `error`. `OTHER` and `FINISH_REASON_UNSPECIFIED` map to `other`, while `LANGUAGE` maps to `unknown`. These last mappings retain the behavior above; they do not prove successful task completion. Consumers can distinguish `other` from `stop` using `message_complete.finish`.

Errors are attributed to the originating session. A child error alone does not change the primary session's exit status if the primary agent handles it successfully.

### `text`

Emitted when a text block from the assistant is complete.

```json
{
  "type": "text",
  "part": {
    "type": "text",
    "text": "Here is the result...",
    "time": { "start": 1741500000, "end": 1741500001 }
  }
}
```

- `sequenceNum` (number, **required**) — monotonic per-session counter shared across `user_message`, `text`, `reasoning`, and `tool_use` events. Use it to render a correctly-ordered trace without relying on timestamp ties. Subagent sessions have their own independent counters keyed on `part.sessionID`. Note: in JSON mode only `tool_use` events are emitted for subagent sessions, so subagent counters increment only on tool_use.

### `reasoning`

Emitted when extended thinking content is complete (requires `--thinking` flag).

```json
{
  "type": "reasoning",
  "part": {
    "type": "reasoning",
    "text": "Let me think about this...",
    "time": { "start": 1741500000, "end": 1741500001 }
  }
}
```

- `sequenceNum` (number, **required**) — monotonic per-session counter shared across `user_message`, `text`, `reasoning`, and `tool_use` events. Use it to render a correctly-ordered trace without relying on timestamp ties. Subagent sessions have their own independent counters keyed on `part.sessionID`. Note: in JSON mode only `tool_use` events are emitted for subagent sessions, so subagent counters increment only on tool_use.
- One event is emitted per complete reasoning block. `part.text` has no size cap; consumers must accept arbitrarily large strings.

## Tool Events

### `tool_use`

Emitted when a tool call completes (success or error). This includes tools executed within subagent sessions.

```json
{
  "type": "tool_use",
  "part": {
    "type": "tool",
    "tool": "bash",
    "sessionID": "session_01abc...",
    "state": {
      "status": "completed",
      "input": { "command": "ls" },
      "metadata": { "exit": 0, "output": "..." }
    }
  }
}
```

- `sequenceNum` (number, **required**) — monotonic per-session counter shared across `user_message`, `text`, `reasoning`, and `tool_use` events. Use it to render a correctly-ordered trace without relying on timestamp ties. Subagent sessions have their own independent counters keyed on `part.sessionID`. Note: in JSON mode only `tool_use` events are emitted for subagent sessions, so subagent counters increment only on tool_use.

`state.status` is `"completed"` or `"error"`. On error, `state.error` contains the error message.

For tools executed inside a subagent, `part.sessionID` will differ from the top-level `sessionID` — compare the two to identify subagent tool calls.

### `step_start` / `step_finish`

Emitted at step boundaries during multi-step tool use.

```json
{ "type": "step_start", "part": { "type": "step-start" } }
{ "type": "step_finish", "part": { "type": "step-finish" } }
```

#### Provider termination details

`step_finish.part.termination` is an optional additive diagnostic object. Its
`normalizedReason` mirrors `part.reason`; `providerID` and `modelID` identify the
configured provider/model. Correlate it with the enclosing `invocationID` and
`sessionID`, and `part.messageID`. Older stored parts may omit `termination`.
This diagnostic does not decide whether an invocation succeeded (see #108).

```json
{
  "type": "step_finish",
  "invocationID": "inv_fixture",
  "sessionID": "ses_fixture",
  "part": {
    "type": "step-finish",
    "messageID": "msg_fixture",
    "reason": "error",
    "termination": {
      "providerID": "google-vertex",
      "modelID": "gemini-2.5-flash",
      "normalizedReason": "error",
      "rawReason": { "status": "available", "value": "MALFORMED_FUNCTION_CALL", "truncated": false },
      "requestID": { "status": "unavailable", "truncated": false },
      "diagnostic": { "status": "redacted", "truncated": false }
    }
  }
}
```

The example omits unrelated step fields. Each diagnostic field reports
`available` (a permitted observed value), `unavailable` (missing or unsupported),
or `redacted` (present but suppressed). Values are absent when unavailable or
redacted. `truncated: true` means an oversized value was entirely suppressed;
no prefix is retained. Raw reasons and request IDs are limited to 128 characters.
Free-form provider diagnostics are always suppressed, with a 2,048-character
threshold for the oversize flag: they can contain credentials, prompt text, or
tool arguments that pattern-based redaction cannot reliably remove.

Raw reasons are currently captured only for native `@ai-sdk/google` and
`@ai-sdk/google-vertex` streams. Their pinned adapters support internal raw
chunks; middleware selects the first candidate's allowlisted `finishReason`,
records `finishMessage` presence/size, and drops every raw chunk before it reaches
AI SDK stream consumers. Unknown raw reason strings are redacted. Other adapters
still provide their normalized reason and explicitly report raw details as
unavailable. No raw reason is inferred from the normalized reason.

Request-ID availability uses only `x-request-id` or `x-goog-request-id` response
headers. All nonempty values are reported as `redacted` without retaining the
value, including ordinary IDs: arbitrary IDs cannot be reliably distinguished
from credential material by format. Values over 128 characters also set
`truncated: true`. The SDK's generated response ID is never presented as a
provider request ID. No new prompts,
reasoning, tool arguments, full responses, or response-header maps are collected
by this diagnostic path. Terminal API errors follow the separate sanitised
error path.

For #109, this delivers observed raw finish reasons and privacy-preserving
diagnostic availability. Richer diagnostic text remains a separate policy and
adapter-coverage decision; a redacted diagnostic cannot identify the exact
offending tool call. Deliver after #108 so a provider error reason is paired
with truthful process/session failure status.

## Skill Events

Skills are loaded progressively. The model first sees skill names and descriptions in the tool schema. Full skill content only enters context when the model explicitly invokes the skill tool.

Skill events, and `tool_catalog.skills[]`, cover only the skills in scope for the run. Without `--attach`, `aictrl run` skips `~/.claude/skills`, `~/.agents/skills` and `~/.opencode/skills` (config `skills.paths` can list home skills explicitly), and `--skill <name>` (repeatable) or config `skills.allow` limits the set further (see [Skill Scope](packages/cli/README.md#skill-scope)). A skill outside the allowlist is neither discovered nor loadable: the skill tool rejects it with `Skill "<name>" is not in the skill allowlist for this run`, and no `skill_loaded` event is emitted. With `--attach`, the attached server's own skill discovery applies.

### `skill_discovered`

Emitted per skill when the skill tool is initialized and skill descriptions are registered in the tool schema. This happens at the start of each LLM turn.

```json
{
  "type": "skill_discovered",
  "name": "commit",
  "description": "Create well-structured git commits",
  "location": "/work/repo/.claude/skills/commit/SKILL.md"
}
```

### `skill_loaded`

Emitted when the model invokes the skill tool and the full SKILL.md content enters context.

```json
{
  "type": "skill_loaded",
  "name": "commit",
  "location": "/work/repo/.claude/skills/commit/SKILL.md"
}
```

### `skill_resource_loaded`

Emitted when the model reads a file that belongs to a skill directory (e.g., a script, template, or reference file bundled with the skill).

```json
{
  "type": "skill_resource_loaded",
  "skillName": "commit",
  "filePath": "/work/repo/.claude/skills/commit/templates/conventional.md"
}
```

## Subagent Events

### `subagent_start`

Emitted when a child session (subagent) is spawned.

```json
{
  "type": "subagent_start",
  "subagentSessionID": "session_01xyz...",
  "parentSessionID": "session_01abc...",
  "title": "Research codebase"
}
```

### `subagent_complete`

Emitted when a child session completes.

```json
{
  "type": "subagent_complete",
  "subagentSessionID": "session_01xyz...",
  "parentSessionID": "session_01abc..."
}
```

### `subagent_message_complete`

Emitted when an assistant message of a child session (a `task` subagent announced by `subagent_start`) finishes, one per child LLM turn. It carries the same fields as `message_complete` (`messageID`, `modelID`, `providerID`, `agent`, `status`, `usageStatus`, `cost`, `tokens`, `context`, `finish`) plus `subagentSessionID` and `parentSessionID`, like the other subagent events. `sessionID` is the primary session, as on every event. A child may use a different model from the parent, so price each event by its own `providerID`/`modelID`.

```json
{
  "type": "subagent_message_complete",
  "sessionID": "session_01abc...",
  "subagentSessionID": "session_01xyz...",
  "parentSessionID": "session_01abc...",
  "messageID": "msg_01def...",
  "modelID": "claude-sonnet-4-20250514",
  "providerID": "anthropic",
  "agent": "general",
  "status": "completed",
  "usageStatus": "reported",
  "cost": 0.004,
  "tokens": { "total": 2055, "input": 2000, "output": 55, "reasoning": 0, "cache": { "read": 0, "write": 0 } },
  "context": { "used": 2000, "limit": 200000, "ratio": 0.01 },
  "finish": "stop"
}
```

#### Totalling a run

For a run whose subagents do not delegate further, its model usage is the sum of `tokens` (and `cost`) over every `message_complete` (the primary session's turns) and every `subagent_message_complete` (its subagents' turns). Each message appears in exactly one of the two events, at most once, so nothing is double-counted. An event with `usageStatus: "missing"` has `tokens: null`; when any event in the run has it, the sum is a lower bound. Subagents are the primary session's direct children (those announced by `subagent_start`); turns of a subagent's own nested `task` calls (possible only when config grants `task` to subagents) are not reported, so under nested delegation the sum is also a lower bound.

## Error Events

### `error`

Emitted when a session error occurs.

```json
{
  "type": "error",
  "error": {
    "name": "Unknown",
    "data": { "message": "Something went wrong" }
  },
  "sourceSessionID": "session_01abc..."
}
```

### `permission_rejected`

Emitted when a permission request is auto-rejected (headless mode has no user to approve).

```json
{
  "type": "permission_rejected",
  "callID": "call_01xyz...",
  "tool": "bash",
  "permission": "bash",
  "patterns": ["rm -rf /"],
  "input": { "command": "rm -rf /" }
}
```

- `tool` (string, **required**) — the tool that requested the permission. Falls back to the `permission` string when the request did not originate from a tool execution.
- `permission` (string, **required**) — permission category (e.g. `bash`, `write`).
- `patterns` (string[], **required**) — matched patterns.
- `input` (any, **required**) — the arguments the tool tried to invoke. `null` when unavailable (e.g. subagent task permission checks).
- `callID` (string, optional) — tool call id; present when the permission originated from a tool execute closure.
- `sessionID` — present on the base envelope; identifies the session that made the request (may be a subagent's session id).

### `permission_granted`

Emitted when a permission request resolves to `allow` (either by matching an `allow` rule or a cached `always` approval). Same shape as `permission_rejected`.

```json
{
  "type": "permission_granted",
  "callID": "call_01xyz...",
  "tool": "bash",
  "permission": "bash",
  "patterns": ["ls"],
  "input": { "command": "ls" }
}
```

## Structured final results

These events are additive in schema version `"1"` and emitted only when
`--output-schema <file>` is supplied. Other runs retain their event types and order.
The schema is validated before any model request, with Ajv defaults and
`allErrors: true` (draft-07, or Ajv2020 for a declared draft 2020-12). Validation
does not coerce types, insert defaults or remove extra properties.
Serialized schemas are limited to 64 KiB, depth 64 and 10,000 nested objects.
The schema file is trusted instruction input: annotations (`description`, `title`,
`examples`) are shown to the model in the StructuredOutput tool description.
StructuredOutput takes only `{ "path": "<file>" }`: the model writes the result as
JSON to a file inside the working directory and passes its path. The CLI publishes
the parsed file contents (#140).

`--output-schema-retries <n>` permits N additional corrective turns (0–10, default 2).
Zero permits only the initial turn; N permits the initial turn and at most N
corrective turns. A step can contain multiple StructuredOutput
calls; every rejected call is reported and counted even after the budget is spent.
`--output-result <file>` writes only accepted JSON using two-space indentation and
a trailing newline, with a temporary file in the destination directory followed
by an atomic rename. Failures preserve the file. Both flags require
`--output-schema`; the destination directory must exist and be writable at
configuration time. Relative paths resolve against `--dir` when it is given, and
configuration errors name the resolved path after the reason.
Without `--output-result`, formatted mode prints final JSON; NDJSON includes the
value in the terminal event below.

### `structured_output_rejected`

Emitted once per rejected attempt against the corrective budget: a rejected
StructuredOutput call (including an unusable result file), a model turn that
finishes in prose without a final tool call, or a step stopped by a rejected
tool call (such as a headless permission rejection):

```json
{
  "type": "structured_output_rejected",
  "attempt": 1,
  "maxAttempts": 3,
  "errors": [{ "path": "/count", "keyword": "type", "message": "must be integer" }]
}
```

The usual event envelope fields also apply. `attempt` is one-based;
`maxAttempts` equals `retryCount + 1`, the corrective turn budget; `attempt` can
exceed it when a step contains multiple calls. Diagnostics include at most ten errors,
with bounded JSON-pointer paths, keywords and messages. Their encoded payload
is under 2 KB and never includes submitted values or raw JSON arguments. A `path`
can contain property names submitted by the model (for example, in map or
`patternProperties` schemas), never their values. Each path segment is clipped
to 64 characters; paths also have an overall length bound.
A result file that cannot be used emits one fixed diagnostic with `path: ""`:

| `keyword` | `message`                                     |
| --------- | --------------------------------------------- |
| `file`    | `working directory unavailable`               |
| `file`    | `file not found`                              |
| `file`    | `path must stay inside the working directory` |
| `file`    | `file not readable`                           |
| `file`    | `path must be a regular file`                 |
| `file`    | `file must not exceed 2097152 bytes`          |
| `parse`   | `file must contain complete, valid JSON`      |

A file that parses but fails the schema emits Ajv diagnostics as above.
Feedback for a rejected file goes to the model as the StructuredOutput tool error and
asks it to fix the file at the JSON-encoded path. Malformed tool arguments (not a
`{ path }` object) go to the model through the `invalid` tool.
A prose-only finish emits the fixed diagnostic
`{ "path": "", "keyword": "missing", "message": "write the final result as JSON to a file in the working directory, then call StructuredOutput with its path" }`
and receives an ephemeral reminder before the next turn while budget remains.
A step that stops on a rejected tool call is handled the same way. In headless
mode this is a permission auto-rejected because there is no user to approve it
(see `permission_rejected`). It emits the fixed diagnostic
`{ "path": "", "keyword": "rejected", "message": "a tool call was rejected; write the final result as JSON to a file in the working directory, then call StructuredOutput with its path" }`.
The reminder names the rejected tools, not their arguments, and asks the model to
finish with what it already has. If the same step contains a rejected
StructuredOutput call, that call is the step's attempt: no `rejected` diagnostic
is added, but the corrective reminder still follows. Both corrective turns force
the StructuredOutput tool choice. Without `--output-schema`, a rejected tool
call still ends the run.
Other tools remain usable until a valid final result; their outputs are not final
results. Only the `{ path }` tool schema is sent to the provider; local validation
of the file always uses the canonical schema.

### `structured_output`

Exactly one terminal event per schema-enabled prompt run, before `session_complete`.
A headless `aictrl run` has one prompt run:

```json
{ "type": "structured_output", "status": "accepted", "attempts": 2, "value": { "result": "ok" } }
```

or:

```json
{ "type": "structured_output", "status": "failed", "reason": "exhausted", "attempts": 3 }
```

`attempts` counts StructuredOutput calls, including rejected/unparseable ones,
prose-only finishes without a final call, and steps stopped by a rejected tool
call without a StructuredOutput call. Other tool calls do not count.
Compaction turns do not consume a missing-result attempt. Discarded provider
streams restore the budget and captured result; their rejection events remain
as telemetry. A valid call in a parallel step wins regardless of call order if
that step started with budget remaining. The attempt count includes every call
in that step and can exceed `maxAttempts`; the N+1 bound applies to corrective
turns.
When the budget is spent, the last rejection determines the reason: `missing`
for a prose-only finish or a rejected tool call, otherwise `exhausted`.
Failure reasons are:

- `exhausted`: invalid or unparseable calls spent the corrective budget.
- `missing`: prose finishes or rejected tool calls spent the budget, or the
  session ended normally without an accepted result.
- `step_limit`: the agent reached its configured step cap without a result.
  The last step before the cap asks only for `StructuredOutput`, with tool
  choice forced to it where the model accepts forced tool choice, so a result
  file already written can still be returned.
- `aborted`: the invocation was cancelled, including SIGINT/SIGTERM.
- `error`: a provider or session error, including stream idle timeout or an
  invalid accepted result received from a remote session.

Failed events have no `value`. No prose fallback is accepted.
Configuration failures happen before a session starts and use the existing
`invocation_error`/`invocation_complete` envelope, with code `OUTPUT_SCHEMA_CONFIG` and the specific cause clipped to 300 characters.

Exit codes are **0** on accepted results, **2** for schema configuration errors,
**3** for exhausted attempts, missing output and step limits. Provider errors and
timeouts keep **1**; SIGINT and SIGTERM keep **130** and **143**.
`StructuredOutputError.data.retries` records the number of corrective
attempts used (initial attempt excluded), including corrective turns after a
prose-only finish or a rejected tool call.
