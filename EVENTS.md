# Normalized AI Event Contract (`EVENTS.md`)

`ai.secrets` normalizes OpenCode CLI (`opencode serve`) events into a stable, provider-agnostic SSE event stream (`AiEvent`) for both the Secrets web frontend (`titan717/secrets`) and the `secrets-ai` terminal CLI.

---

## Transport

- Endpoint: `POST /v1/sessions/:id/messages`
- Response: `200 OK`, `Content-Type: text/event-stream; charset=utf-8`
- Frame format: `data: <JSON>\n\n`
- Heartbeat: `: ping\n\n` every 15s

---

## `AiEvent` Union Type

```ts
export type AiEvent =
  | { type: "text.delta"; sessionId: string; text: string }
  | { type: "reasoning.delta"; sessionId: string; text: string }
  | { type: "tool.start"; sessionId: string; callId: string; name: string; input: unknown }
  | { type: "tool.end"; sessionId: string; callId: string; output: unknown; error?: string }
  | { type: "permission.request"; sessionId: string; permissionId: string; action: string; detail: unknown }
  | { type: "question"; sessionId: string; questionId: string; text: string; options?: string[] }
  | { type: "session.idle"; sessionId: string }
  | { type: "error"; sessionId: string; message: string };
```

---

## Event Mapping (OpenCode → `AiEvent`)

| OpenCode Event | Condition / Source | Normalized `AiEvent` |
|---|---|---|
| `message.part.delta` | `part.type === "text"` | `{ type: "text.delta", sessionId, text }` |
| `message.part.delta` | `part.type === "reasoning"` | `{ type: "reasoning.delta", sessionId, text }` |
| `part.updated` | `part.type === "tool"` & `status === "running"` | `{ type: "tool.start", sessionId, callId, name, input }` |
| `part.updated` | `part.type === "tool"` & `status === "completed" \| "error"` | `{ type: "tool.end", sessionId, callId, output, error? }` |
| `permission.asked` / `permission.updated` | tool/edit/bash/github write needs approval | `{ type: "permission.request", sessionId, permissionId, action, detail }` |
| `question.asked` | agent asks user a question | `{ type: "question", sessionId, questionId, text, options? }` |
| `session.idle` / `session.updated` (`status: "idle"`) | turn completed | `{ type: "session.idle", sessionId }` |
| `session.error` / stream failure | error occurred | `{ type: "error", sessionId, message }` |

---

## Permission Flow

1. Bridge emits `permission.request` (`permissionId`, `action`, `detail`).
2. Client responds via `POST /v1/permissions/:id/respond`:
   ```json
   { "decision": "allow" }
   ```
   Valid decisions: `"allow"`, `"deny"`, `"allow_session"`.
3. Bridge forwards the decision to OpenCode (`once` / `reject` / `always`) and resumes streaming.

---

## Legacy Compatibility (`/v1/chat`)

`ai.secrets` also preserves the V1 `/v1/chat`, `/v1/chat/:runId/confirm`, and `/v1/chat/:runId/stop` endpoints for backward compatibility with `titan717/secrets` (`AiStreamEvent`: `run`, `text`, `reasoning`, `tool_call`, `confirm_required`, `tool_result`, `step`, `done`, `error`).
