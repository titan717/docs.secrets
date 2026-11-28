# STATE

_Updated: 2026-11-28 (cycle 1, rebuild in progress)_

## Audit of the previous attempt
The earlier "Phases 0–7 complete" build of ai.secrets did **not** work against real OpenCode. It posted to `/session/:id/prompt` (that route does not exist), listened for `part.updated` (the real event is `message.part.updated`), and expected typed deltas (real `message.part.delta` events carry no part type, so every text delta was dropped). Its 13 tests passed only because its fake server mirrored those assumptions. The bridge is being rebuilt from scratch against the verified contract.

## Done
- **Phase 0**: push access confirmed on `ai.secrets` and `docs.secrets`. The real `opencode-ai` 1.19.6 was run in the sandbox, with its OpenAPI spec and event stream verified, and the findings written to `ai.secrets/docs/OPENCODE-NOTES.md`. Six real event traces were recorded with a scripted local LLM (`tests/fixtures/traces`). `EVENTS.md` v2 and `AGENT-RUNTIME.md` are updated here.
- **Core contracts** (`ai.secrets/src/core`): AiEvent, Settings/Secrets types, HTTP API contract, presets module contract, 0600 auth file + bearer token, redaction, logger, settings validation. 11 unit tests passing.

## In progress
- BUILDER-1: OpenCode client, stateful normalizer, supervisor, bridge API, legacy `/v1/chat` adapter, fake-opencode replay server, e2e tests (fake + real OpenCode).
- BUILDER-2: OpenRouter/Gemini presets, opencode.json generation, effort → steps + nearest model variant, model listing, test-connection, secrets-mcp (stdio), GitHub MCP preset.
- BUILDER-3: `secrets-ai` CLI (init/auth/serve/chat/run/models/settings/doctor), Dockerfile, compose, systemd, Termux/Linux installers, RUN-MODES.

## Next
- AMIT integration pass: wire all modules, run the e2e suites against both fake and real OpenCode, then write the README and HANDOFF.
