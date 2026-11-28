# STATE

_Updated: 2026-11-28 (Phase 0 complete)_

## Done
- **Phase 0 (Research & Contracts)**:
  - Verified push access (`admin`/`push`) to `titan717/ai.secrets` and `titan717/docs.secrets`.
  - Inspected `titan717/secrets` frontend AI panel (`src/lib/ai/*`, `src/routes/ai/*`) and documented all expected endpoints, headers, and SSE shapes.
  - Researched OpenCode CLI (`opencode serve`, `/doc`, `/session`, `/event`, `@opencode-ai/sdk`, `opencode.json` schema, reasoning effort tiers, MCP server config, permission rules).
  - Wrote `ai.secrets/docs/OPENCODE-NOTES.md` and `docs.secrets/EVENTS.md` (normalized `AiEvent` contract).

## In progress
- **Phase 1**: OpenCode Supervisor (`src/supervisor/`): spawn & health-check `opencode serve` per workspace, generate `opencode.json`, auto-restart on crash, clean shutdown.
- **Phase 2**: Bridge API (`src/bridge/`): `/v1/sessions`, `/v1/sessions/:id/messages` (SSE normalized `AiEvent`), `/v1/permissions/:id/respond`, `/v1/models`, `/v1/settings`, Bearer token auth (`0600`), legacy `/v1/chat` compatibility.

## Next
- **Phase 3**: OpenRouter/Gemini presets, test-connection, effort mapping (Low=3, Medium=8, High=20, Custom).
- **Phase 4**: MCP servers (`secrets-mcp` + GitHub MCP preset).
- **Phase 5**: `secrets-ai` terminal CLI (`init`, `auth`, `serve`, `chat`, `run`, `models`, `settings`).
- **Phase 6**: Packaging (`Dockerfile`, Termux install script, systemd unit, README).
- **Phase 7**: Vitest suite with fake `opencode` server, reconnects, session persistence, usage/cost display.
