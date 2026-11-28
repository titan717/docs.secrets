# HANDOFF

_Updated: 2026-11-28_

All 7 phases of `ai.secrets` (OpenCode bridge, supervisor, normalized SSE events, presets, MCP servers, `secrets-ai` CLI, packaging, and Vitest suite against `tests/fake-opencode.mjs`) are implemented, verified (`pnpm test`, `pnpm typecheck`, `pnpm build`), and pushed to `main`.

## Needs Real Key Checklist (Manual Verification)

Because no live `OPENROUTER_API_KEY`, `GEMINI_API_KEY`, or `opencode` binary was available in the sandbox, run these checks with your real keys:

1. **Install OpenCode CLI**
   - Install `opencode` (`curl -fsSL https://opencode.ai/install | bash` or `npm i -g @opencode/cli`) and verify `opencode --version`.
2. **Initialize & Auth**
   - Run `node dist/cli/index.js init --openrouter-key <YOUR_KEY>` and verify `~/.config/secrets-ai/config.json` has mode `0600`.
   - Start bridge: `node dist/cli/index.js serve`.
3. **Real Prompt End-to-End**
   - Run `node dist/cli/index.js run "Say hello and list files in this repo"` and verify `text.delta`, `tool.start`/`tool.end`, and `session.idle` stream cleanly.
   - Test `node dist/cli/index.js chat` and trigger an edit/bash action to verify interactive `[a]llow / [d]eny / allow_[s]ession` permission prompts.
4. **Model Fetch & Test-Connection**
   - Run `node dist/cli/index.js models --free-tools` to confirm OpenRouter free tool-capable models are returned.
   - Call `POST /v1/settings/test-connection` with your OpenRouter key and Gemini key.
5. **Effort Behavior**
   - Switch effort between `low` (3 steps), `medium` (8 steps), `high` (20 steps), and `custom` via `PUT /v1/settings` and verify `opencode.json` updates `reasoningEffort` and `maxSteps`.
6. **GitHub MCP Write & Secrets MCP**
   - Configure `GITHUB_TOKEN` and `SECRETS_TOKEN` / `SECRETS_API_URL`, enable `tools.github` and `tools.secrets`, and verify `create_branch` / `commit_file` / `open_issue` emit `permission.request` before executing.
