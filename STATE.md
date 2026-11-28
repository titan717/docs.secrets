# STATE

_Updated: 2026-11-28 (cycle 2: Phases 0–6 done and verified; Phase 7 hardening in progress)_

## Audit of the previous attempt
The earlier "Phases 0–7 complete" build of ai.secrets did **not** work against real OpenCode. It posted to a non-existent `/session/:id/prompt` route, listened for `part.updated`, and dropped every text delta. Its tests passed only against a fake that mirrored those assumptions. It was removed and rebuilt against the verified OpenCode 1.19.6 contract.

## Done (verified: CI green on ubuntu/macos/windows plus a real-OpenCode job; 257/257 tests on a clean checkout with `OPENCODE_REAL=1`)
- **Phase 0, research**: ran the real `opencode-ai` 1.19.6 and verified its OpenAPI routes, event lifecycle, opencode.json, key injection and per-model reasoning variants (`ai.secrets/docs/OPENCODE-NOTES.md`). Recorded 6 real traces with a scripted local LLM. Push access to both repos confirmed.
- **Phase 1, supervisor** (`src/supervisor`): one `opencode serve --port 0` per workspace on 127.0.0.1, with a random `OPENCODE_SERVER_PASSWORD` (Basic auth), isolated XDG dirs, and a generated opencode.json kept outside the repo. It parses the port from stdout, health-checks `/global/health`, restarts on crash with backoff and a give-up window, restarts on settings, secret or token changes, and shuts down cleanly (SIGTERM, then SIGKILL).
- **Phase 2, bridge API** (`src/bridge`, `src/opencode`): every route in `src/core/api.ts`. A stateful normalizer maps OpenCode events to the 8 core event types plus usage/status/permission.resolved/step. SSE uses ids, pings and `Last-Event-ID` replay. Bearer auth, a persisted session index with usage totals, per-request key headers, and the legacy `/v1/chat` adapter for the current frontend (Origin allowlist via `SECRETS_AI_CORS_ORIGINS`).
- **Phase 3, presets** (`src/presets`): OpenRouter and Gemini (`google`). Effort maps Low/Medium/High/Custom to agent steps 3/8/20/N plus the nearest model variant. OpenRouter/Gemini model listing with a free + tool-capable filter, test-connection, and a sanitizer for OpenCode's key-leaking `/config` and `/config/providers` payloads.
- **Phase 4, tools** (`src/mcp`): a dependency-free stdio `secrets-mcp` (read_conversation, summarize_dock_channel, draft_message → api.secrets). GitHub MCP preset: remote `api.githubcopilot.com/mcp/` with toolsets repos/issues/pull_requests/context; reads are allowed and writes ask. Tokens only reach MCP children through private env names (`SECRETS_AI_GITHUB_TOKEN`), and `github-copilot` is disabled.
- **Phase 5, CLI** (`src/cli`): `secrets-ai init | auth | serve | chat | run | models | settings | doctor`. Streaming output, approval prompts, `--json` NDJSON, deny-by-default when non-interactive, exit codes. Verified by hand against real OpenCode.
- **Phase 6, packaging**: Dockerfile (non-root, healthcheck), docker-compose (127.0.0.1-only port), systemd system and user units, `install.sh`, `install-termux.sh`, `docs/RUN-MODES.md`.
- **Phase 7, tests**: fake OpenCode replaying real traces, a real-OpenCode e2e suite, and CI.

## In progress (cycle 2)
- BUILDER-1: true per-session `allow_session` (OpenCode's `always` applies to all sessions), safe concurrent per-request keys, legacy effort/questions, crash-mid-turn handling, normalizer pruning.
- BUILDER-2: full security review → `ai.secrets/docs/SECURITY-REVIEW.md` + failing tests for open issues.
- BUILDER-3: README rewrite, interactive `chat` verified in a real pty, bridge auto-spawn from `chat`/`run`.

## Next
- Fix the security review findings, then run the HANDOFF "needs real key" checklist (owner).
