# AI event contract (ai.secrets bridge)

Version 2, 2026-11-28. The source of truth in code is [`ai.secrets/src/core/events.ts`](https://github.com/titan717/ai.secrets/blob/main/src/core/events.ts). The HTTP routes are defined in [`src/core/api.ts`](https://github.com/titan717/ai.secrets/blob/main/src/core/api.ts).

The bridge reads OpenCode's **structured** event stream (`GET /event` on `opencode serve`) and never parses terminal text. Each mapping below was verified against real OpenCode 1.19.6 traces, which are recorded in [`ai.secrets/tests/fixtures/traces`](https://github.com/titan717/ai.secrets/tree/main/tests/fixtures/traces).

## Transport

`POST /v1/sessions/:id/messages` and `GET /v1/sessions/:id/events` respond with `text/event-stream`:

```
id: 42
event: text.delta
data: {"type":"text.delta","sessionId":"ses_…","text":"Hel"}

: ping
```

- `id` increases monotonically per session. To resume after a dropped connection, call `GET /v1/sessions/:id/events` with `Last-Event-ID: 42`; the bridge replays everything after 42 that is still in its buffer.
- The message stream stays open through `permission.request` and `question` events and closes after `session.idle`.
- `: ping` comments are sent every 15 s. Ignore them.

## Core events (every client must handle these)

| type | fields | OpenCode source |
| --- | --- | --- |
| `text.delta` | `sessionId, text, messageId?, partId?` | `message.part.delta` whose `partID` was announced as a `text` part of an **assistant** message. If a provider does not stream, the unstreamed suffix of the final `message.part.updated` is emitted instead. |
| `reasoning.delta` | `sessionId, text, messageId?, partId?` | Same, for `reasoning` parts |
| `tool.start` | `sessionId, callId, name, input` | First `message.part.updated` of a `tool` part with `state.status:"running"` (input filled) |
| `tool.end` | `sessionId, callId, name?, output, error?` | Tool part reaches `completed` (`state.output`) or `error` (`state.error`, e.g. a rejected permission) |
| `permission.request` | `sessionId, permissionId, action, detail:{patterns, metadata, always, callId?}` | `permission.asked`. `action` is OpenCode's permission kind: `bash`, `edit`, `webfetch`, `external_directory`, or an MCP tool such as `github_create_pull_request` |
| `question` | `sessionId, questionId, text, options?, questions?` | `question.asked`. `text`/`options` describe the first question; `questions` holds the full list |
| `session.idle` | `sessionId` | `session.idle` (end of turn, also after errors and aborts) |
| `error` | `sessionId, message, code?, retryable?` | `session.error`. `code` = OpenCode error name (`APIError`, `ProviderAuthError`, `MessageAbortedError`, `ContextOverflowError`, …). Response bodies and headers are never forwarded, and messages are redacted |

## Extension events (optional for clients)

| type | fields | Source |
| --- | --- | --- |
| `usage` | `sessionId, messageId, inputTokens, outputTokens, reasoningTokens, cacheReadTokens, cacheWriteTokens, costUsd` | Completed assistant `message.updated` (once per message/step) |
| `status` | `sessionId, status: busy\|retry\|idle, message?, attempt?, nextAt?` | `session.status` (for example, rate-limit retries) |
| `permission.resolved` | `sessionId, permissionId, reply: once\|always\|reject` | `permission.replied` |
| `step` | `sessionId, step, maxSteps?` | `step-start` parts (agent iteration counter; `maxSteps` from effort) |

## Responding

| Action | Route | Body |
| --- | --- | --- |
| Permission | `POST /v1/permissions/:permissionId/respond` | `{"decision":"allow"\|"deny"\|"allow_session"}` → OpenCode `once` / `reject` / `always` |
| Question | `POST /v1/questions/:questionId/respond` | `{"answers":[["Blue"]]}` or `{"reject":true}` |
| Abort | `POST /v1/sessions/:id/abort` | Produces `error{code:"MessageAbortedError"}` followed by `session.idle` |

## Typical sequences (from the real traces)

- Plain answer: `status(busy)` → `step` → `text.delta`… → `usage` → `status(idle)` → `session.idle`.
- Tool + approval: `reasoning.delta` → `text.delta` → `tool.start(read)` → `tool.end(read)` → `usage` → `step` → `tool.start(bash)` → `permission.request(bash)` → *(client allows)* → `permission.resolved(once)` → `tool.end(bash)` → `usage` → `step` → `text.delta`… → `usage` → `session.idle`.
- Denied: same, but `permission.resolved(reject)` → `tool.end{error:"The user rejected permission…"}`.
- Provider error: `error{code:"APIError", message:"Invalid API key"}` → `session.idle`.

## Legacy frontend compatibility

The current Secrets web client (`secrets/packages/shared/src/ai.ts`) speaks the older `/v1/chat` contract. The bridge keeps it alive by adapting the events above:

| Legacy event | From |
| --- | --- |
| `run {run_id}` (also the `x-run-id` header) | Session created for the chat |
| `text {delta}` / `reasoning {delta}` | `text.delta` / `reasoning.delta` |
| `tool_call {call_id, name, args, writes}` | `tool.start` |
| `confirm_required {call_id, name, args}` | `permission.request` (`call_id` = permissionId) |
| `tool_result {call_id, name, result, denied?}` | `tool.end` |
| `step {step, max_steps}` | `step` |
| `done {reason}` | `session.idle` (`stopped` after an abort) |
| `error {message}` | `error` |

`POST /v1/chat/:runId/confirm {call_id, approve}` maps to a permission response, and `POST /v1/chat/:runId/stop` maps to abort. New clients should use `/v1/sessions`.
