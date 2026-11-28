# Changelog

## 0.4.0 — 2026-11-28 (ai.secrets rebuild)
- Audit: the previous bridge targeted non-existent OpenCode routes and events. It is being rebuilt against OpenCode 1.19.6 as verified by running the real binary.
- `EVENTS.md` v2: mapping from real OpenCode events, the extension events (`usage`, `status`, `permission.resolved`, `step`), SSE resume via `Last-Event-ID`, and a legacy `/v1/chat` adapter table.
- `AGENT-RUNTIME.md`: sandbox facts and file ownership for the AMIT team.


## 0.3.0 — 2026-11-28 (ai.secrets OpenCode Bridge Complete)
- Phases 1–7: Implemented `OpenCodeSupervisor`, normalized `AiEvent` bridge API (`/v1/sessions`, `/v1/permissions/:id/respond`, `/v1/models`, `/v1/settings`, `/v1/settings/test-connection`), `0600` Bearer auth, OpenRouter/Gemini presets & effort mapping, `secrets-mcp` & `github-mcp` stdio servers, `secrets-ai` CLI, Termux/systemd/Docker packaging, and Vitest suite against `fake-opencode.mjs`.

## 0.2.0 — 2026-11-28 (ai.secrets OpenCode Bridge)
- Phase 0: Added `ai.secrets/docs/OPENCODE-NOTES.md` and `docs.secrets/EVENTS.md` defining the normalized `AiEvent` contract and OpenCode CLI integration notes.

## 0.1.0 — 2026-11-27
- Project docs, ADRs, design system and assets.
- Monorepo scaffold and shared contracts.
