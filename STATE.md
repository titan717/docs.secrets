# STATE

_Updated: 2026-11-28 (Phases 0–7 complete)_

## Done
- **Phase 0 (Research & Contracts)**:
  - Verified push access (`admin`/`push`) to `titan717/ai.secrets` and `titan717/docs.secrets`.
  - Documented OpenCode CLI (`opencode serve`, `/doc`, `/session`, `/event`, `opencode.json`, reasoning effort tiers, MCP servers, permissions) in `ai.secrets/docs/OPENCODE-NOTES.md`.
  - Documented normalized `AiEvent` contract in `docs.secrets/EVENTS.md`.
- **Phase 1 (Supervisor)**:
  - `src/supervisor/config.ts` (`generateOpenCodeConfig`, `writeOpenCodeConfig` — never writes raw keys).
  - `src/supervisor/opencode.ts` (`OpenCodeSupervisor` — free localhost port, `/doc` health check, crash auto-restart, clean shutdown).
- **Phase 2 (Bridge API & Security)**:
  - `src/security/auth.ts` (`0600` Bearer token in `~/.config/secrets-ai/config.json`, `verifyBearerToken`, `redactSecrets`).
  - `src/bridge/normalize.ts` (`normalizeOpenCodeEvent` → `AiEvent`).
  - `src/bridge/opencode-client.ts` (`OpenCodeClient` HTTP + SSE client).
  - `src/bridge/routes.ts` & `src/app.ts` (`/v1/sessions`, `/v1/sessions/:id/messages`, `/v1/sessions/:id/abort`, `/v1/permissions/:id/respond`, `/v1/models`, `/v1/settings`, `/v1/settings/test-connection`, plus legacy `/v1/chat` compatibility).
  - Default bind `127.0.0.1:8790` with `Authorization: Bearer <token>` on `/v1/*`.
- **Phase 3 (Presets & Effort)**:
  - `src/presets/effort.ts` (`mapEffort`: Low=3, Medium=8, High=20, Custom=user-defined + reasoning effort mapping).
  - `src/presets/models.ts` (OpenRouter + Gemini model fetch, `?free_tools=1` filter, `testProviderConnection`).
- **Phase 4 (MCP Servers)**:
  - `src/mcp/secrets-mcp.ts` (`read_conversation`, `summarize_dock_channel`, `draft_message`).
  - `src/mcp/github-mcp.ts` (`list_repos`, `read_file`, `search_code`, `list_issues`, `create_branch`, `commit_file`, `open_issue`, `open_pr`).
- **Phase 5 (`secrets-ai` CLI)**:
  - `src/cli/index.ts` (`init`, `auth`, `serve`, `chat`, `run`, `models`, `settings`).
- **Phase 6 (Packaging)**:
  - `Dockerfile`, `scripts/install-termux.sh`, `deploy/secrets-ai.service`, `.env.example`, `README.md`.
- **Phase 7 (Tests)**:
  - `tests/fake-opencode.mjs` + Vitest suite (`normalize.test.ts`, `supervisor.test.ts`, `bridge-e2e.test.ts`, `presets-mcp.test.ts`): 4 test files, 12/12 passing; `tsc --noEmit` & `tsup` build passing.

## In progress
- None (all planned phases 0–7 implemented and verified against `fake-opencode.mjs`).

## Next
- Run the **Needs Real Key** verification checklist in `docs.secrets/HANDOFF.md` with a live OpenRouter/Gemini API key and `opencode` binary installed.
