# HANDOFF

_Updated: 2026-11-28_

ai.secrets has been rebuilt as an OpenCode bridge, and Phases 0–7 are implemented. Everything is verified against **real OpenCode 1.19.6** driven by a scripted local LLM, plus a fake OpenCode that replays recorded traces. What has **not** been verified is any real model provider, because no keys were available. See [STATE.md](STATE.md) for module status.

## Run it
```sh
git clone https://github.com/titan717/ai.secrets && cd ai.secrets
pnpm install && pnpm build
npm i -g opencode-ai@1.19.6
node dist/cli/index.js init            # creates ~/.config/secrets-ai/auth.json (0600), asks for the OpenRouter key (hidden)
node dist/cli/index.js serve           # 127.0.0.1:8790
node dist/cli/index.js chat            # in another terminal
```

## Needs real key checklist (owner)
Tick each one. If something fails, capture `SECRETS_AI_LOG=debug` output (it is redacted) and the event NDJSON from `run --json`.

1. **Real prompt end to end (OpenRouter)**: `secrets-ai auth set openrouter`, then `secrets-ai run "Say hi and list the files here"`. Expect streamed text, `list`/`glob` tool lines, a usage line with a non-zero cost for a paid model, and exit 0.
2. **Permissions with a real model**: `secrets-ai chat`, then ask "create hello.txt containing hi". Expect an `edit` permission prompt. Check that `d` denies it (no file is created), `a` allows it once, and `s` stops further prompts in that session only, while a `/new` session asks again.
3. **Model fetch**: `secrets-ai models --free-tools` lists free tool-capable OpenRouter models. `secrets-ai models --provider google` works with a Gemini key.
4. **Test connection**: `POST /v1/settings/test-connection` returns ok for a good key and "Invalid API key" for a bad one (both OpenRouter and Gemini).
5. **Effort behaviour**: `secrets-ai settings set effort=low` with a reasoning model (e.g. `model=openai/gpt-5-mini`). Check that steps stop at 3 (`[step n/3]`) and that reasoning is lighter than with `effort=high` (20 steps). Also try `effort=custom:5:minimal`.
6. **Gemini preset**: `settings set provider=google model=gemini-2.5-flash` with `GEMINI_API_KEY`. Run a prompt with a tool call.
7. **GitHub MCP write**: `auth set github` (a fine-grained PAT on a scratch repo) and `settings set tools.github=true`. Ask the agent to "create a branch test-mcp and open an issue". Expect permission prompts for `github_create_branch` / `github_create_issue` and confirm that the writes happened only after approval. Reads (list repos, read a file, search code) should not prompt.
8. **secrets-mcp**: with api.secrets running, `auth set secrets` (fresh session token) and `settings set tools.secrets=true secretsApiUrl=http://...`. Ask the agent to "summarize dock channel <id>". Expect a tool call to `secrets_summarize_dock_channel` and a summary, and `draft_message` must prompt for permission.
9. **Frontend**: run the bridge with `SECRETS_AI_CORS_ORIGINS=http://localhost:5173` and the Secrets web app with `VITE_AI_URL=http://127.0.0.1:8790`. Send a chat in the AI panel and approve a tool call.
10. **Docker**: `docker compose -f deploy/docker-compose.yml up --build`, then `curl 127.0.0.1:8790/health` (the image has never been built, since there is no Docker in the sandbox).
11. **Termux**: run `scripts/install-termux.sh` on a device. opencode-ai ships no Android build; the script tries glibc-runner and otherwise falls back to proot-distro or client-only mode.

## Known limitations
- OpenCode has no Android binary (see 11).
- Secrets API service tokens expire after 600 s. The bridge restarts the workspace's OpenCode when a new `x-secrets-token` arrives; the API has no drafts endpoint, so `draft_message` returns a draft without sending it.
- The legacy `/v1/chat` path ignores `tools_enabled` (tools come from settings).
