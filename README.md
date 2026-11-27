# docs.secrets

> **Your world. Your people. Your space.** — Secure. Private. Together.

Product and engineering documentation for **Secrets**.

<p align="center"><img src="assets/logo.jpg" width="120" alt="Secrets logo"> &nbsp; <img src="assets/mascot.jpg" width="120" alt="Secrets mascot, a purple hooded ghost"></p>

| Doc | Purpose |
| --- | --- |
| [PRD.md](PRD.md) | Product requirements and scope |
| [ARCHITECTURE.md](ARCHITECTURE.md) | System design, services, data model, protocols |
| [DESIGN-SYSTEM.md](DESIGN-SYSTEM.md) | Tokens, components, layout, motion |
| [adr/](adr/) | Architecture decision records |
| [AGENT-RUNTIME.md](AGENT-RUNTIME.md) | How the build agents (AMIT + builders) operate on Perplexity Computer |
| [STATE.md](STATE.md) | Done / in progress / next |
| [HANDOFF.md](HANDOFF.md) | Exact remaining work for the next session |
| [CHANGELOG.md](CHANGELOG.md) | Release notes |
| [assets/](assets/) | Logo, mascot, design mockup, blueprint reference screens |

## Repositories

| Repo | Role |
| --- | --- |
| [api.secrets](https://github.com/titan717/api.secrets) | pnpm monorepo: `apps/api` (Fastify), `apps/web` (React + Vite), `packages/shared` |
| [ai.secrets](https://github.com/titan717/ai.secrets) | AI assistant service — BYOK Gemini / OpenRouter, agent loop, GitHub + Secrets tools |
| [voice.secretsapi](https://github.com/titan717/voice.secretsapi) | LiveKit room + token API for voice/video |
