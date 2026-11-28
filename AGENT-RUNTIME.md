# Agent runtime: how Secrets is built on Perplexity Computer

Findings from current Perplexity documentation, plus how the AMIT team runs on it for the ai.secrets bridge (updated 2026-11-28).

## What the runtime is
- Perplexity Computer is an orchestrator that breaks an outcome into tasks and creates sub-agents to execute them. Coordination is automatic and asynchronous ([Introducing Perplexity Computer](https://www.perplexity.ai/hub/blog/introducing-perplexity-computer)).
- It routes parts of a task across many models ([What is Perplexity Computer?](https://www.perplexity.ai/hub/academy/what-is-perplexity-computer)).
- Credits are consumed by Computer tasks, and each task shows its credit total in its Usage menu ([How credits work](https://www.perplexity.ai/help-center/en/articles/13838041-how-credits-work-on-perplexity)). When credits run out, active work pauses with progress saved ([Managing Computer Credits](https://www.perplexity.ai/hub/academy/managing-computer-credits)).
- Orchestration guidance: cap concurrency, track budgets across sub-agents, and respect dependencies ([AI Agent Orchestration](https://www.perplexity.ai/hub/blog/ai-agent-orchestration)).

## Sandbox facts observed (2026-11-28)
- Node 20.20, npm 10.8. pnpm is not preinstalled; it is installed per user with `npm i -g pnpm@9.15.9 --prefix ~/.local`.
- `opencode-ai` 1.19.6 installs and runs headless in the sandbox. OpenCode's own free models are rate-limited from the sandbox IP ("Free usage exceeded"), so tests drive real OpenCode with a scripted local LLM instead.
- `gh`/`git` are authenticated with ADMIN on `titan717/ai.secrets`, `titan717/docs.secrets` and `titan717/secrets`, and pushing directly to `main` works.
- Agents cannot read the credit balance programmatically. AMIT checkpoints (commit + STATE.md) after every milestone, so a pause loses no work.

## Team for ai.secrets (bridge build)
| Agent | Owns | Paths in ai.secrets |
| --- | --- | --- |
| AMIT (root) | contracts, research, integration, QA, docs, README, CHANGELOG | `src/core/**`, `package.json`, `docs/OPENCODE-NOTES.md`, `tests/fixtures/{traces,mock-llm.mjs}`, `scripts/record-traces.mjs`, docs.secrets |
| BUILDER-1 | supervisor + bridge API (Phases 1–2) | `src/opencode/**`, `src/supervisor/**`, `src/bridge/**`, `src/index.ts`, `tests/fixtures/fake-opencode.mjs`, `tests/e2e/**` |
| BUILDER-2 | presets, effort, models, MCP (Phases 3–4) | `src/presets/**`, `src/mcp/**`, `docs/PRESETS.md`, `docs/MCP.md` |
| BUILDER-3 | `secrets-ai` CLI + packaging (Phases 5–6) | `src/cli/**`, `Dockerfile`, `deploy/**`, `scripts/install*.sh`, `docs/RUN-MODES.md` |

Rules: each agent works in its own clone with disjoint files, runs `git pull --rebase` before every push, and commits straight to `main` only after `typecheck + test + build` pass. Shared contracts (`src/core/**`) change only through AMIT.
