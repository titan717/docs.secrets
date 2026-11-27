# Architecture

```
            ┌──────────────── Browser (apps/web, React + Vite) ────────────────┐
            │  REST /v1 + WebSocket /v1/ws   SSE /v1/chat        LiveKit client │
            └──────┬───────────────────────────────┬───────────────────┬────────┘
                   │                               │                   │
          ┌────────▼────────┐            ┌─────────▼────────┐  ┌───────▼────────┐
          │ apps/api        │◄──tools────┤ ai.secrets       │  │ voice.secretsapi│
          │ Fastify + ws    │  (user JWT)│ Fastify, SSE     │  │ Fastify         │
          │ serves web dist │            │ Gemini/OpenRouter│  │ LiveKit tokens  │
          └──┬─────────┬────┘            │ GitHub REST      │  └───────┬────────┘
             │         │                 └──────────────────┘          │ verifies same JWT
      ┌──────▼──┐  ┌───▼────┐                                   ┌──────▼──────┐
      │Postgres │  │ Redis  │ (optional pub/sub fan-out)        │ LiveKit SFU │
      │or PGlite│  └────────┘                                   └─────────────┘
      └─────────┘
```

## Services
- **apps/api** — Fastify 5, modules `auth, users, conversations, messages, docks, attachments, realtime`. Postgres via `pg`; zero-config fallback to embedded PGlite. Redis pub/sub when `REDIS_URL` set, else in-process bus. JWT HS256 `{ sub, username, did }`. In production serves `apps/web/dist` (single origin, one deploy).
- **apps/web** — React 18, react-router, zustand, lucide icons; UI kit in `src/ui`; WebSocket client with backoff, ping/pong, sync, offline queue.
- **packages/shared** — contracts: `envelope.ts`, `types.ts`, `api.ts` (REST), `ws.ts` (frames), `ai.ts` (SSE), `voice.ts`.
- **ai.secrets** — provider adapters (`ChatProvider.stream`), agent loop with step limit by effort, tool registry with `writes` flag and confirm/resume, BYOK via headers (`x-provider-key`, `x-github-token`, `x-secrets-token`), never logged.
- **voice.secretsapi** — creates rooms `conv_<conversation_id>` and issues LiveKit access tokens for verified Secrets users.

## Data model (apps/api)
`users, sessions(device_id), conversations(kind dm|group|channel, dock_id), conversation_members(role, last_read_message_id), messages(envelope + edited/deleted), reactions, attachments(bytea), docks(handle, visibility, owner), dock_members(role), dock_invites`.

## Realtime delivery
1. Client connects `/v1/ws?token=`; server sends `ready`.
2. Client sends `sync {since}`; server returns `sync.batch` of missed messages.
3. `msg.send` → persist (dedupe on sender+client_msg_id) → `msg.ack` to sender, `msg.new` to members (via bus).
4. Offline: client stores pending sends locally and flushes on reconnect.

## Deploy
| Target | What | How |
| --- | --- | --- |
| Render | api + web (+ Postgres + Redis) | `render.yaml` blueprint button |
| Railway | api + web container | `railway.json` + `Dockerfile` |
| Vercel | web only; ai.secrets and voice.secretsapi as functions | `vercel.json` |

E2EE readiness: swap `sealBody/openBody` for a per-device ratchet; server stores opaque ciphertext already.
