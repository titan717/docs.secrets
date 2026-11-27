# Agent runtime — how Secrets is built on Perplexity Computer

Findings from current Perplexity documentation (read 2026-11-27).

## What the runtime is
- Perplexity Computer is an orchestrator that breaks an outcome into tasks and creates sub-agents for execution; coordination is automatic and asynchronous ([Introducing Perplexity Computer](https://www.perplexity.ai/hub/blog/introducing-perplexity-computer)).
- It routes parts of a task across 20+ models ([What is Perplexity Computer?](https://www.perplexity.ai/hub/academy/what-is-perplexity-computer)); on free turns it cannot run multiple agents in parallel ([What is Computer?](https://www.perplexity.ai/help-center/en/articles/13837784-what-is-computer)).
- Credits are consumed only by Computer tasks, and each task shows its own credit total in its Usage menu ([How credits work](https://www.perplexity.ai/help-center/en/articles/13838041-how-credits-work-on-perplexity), [Token spend](https://www.perplexity.ai/hub/blog/token-spend)). When credits run out, active work pauses with progress saved ([Managing Computer Credits](https://www.perplexity.ai/hub/academy/managing-computer-credits)).
- Orchestration guidance: cap concurrency, track budgets across sub-agents, respect dependencies ([AI Agent Orchestration](https://www.perplexity.ai/hub/blog/ai-agent-orchestration)).

## How AMIT applies it
| Agent | Owns | Repo / paths |
| --- | --- | --- |
| AMIT (root) | architecture, contracts, integration, docs.secrets, deploy configs | all |
| BUILDER-1 | backend | `api.secrets/apps/api/**` |
| BUILDER-2 | web client + UI kit | `api.secrets/apps/web/**` |
| BUILDER-3 | AI + voice (also acts as RESEARCHER for provider/LiveKit docs) | `ai.secrets/**`, `voice.secretsapi/**` |

Rules: each agent has its own clone and file ownership (no two agents edit the same files); `git pull --rebase` before every push; commit straight to `main`; contracts change only through AMIT (`packages/shared`).

## Credit tracking
Agents cannot read the credit balance programmatically from inside the sandbox. AMIT checkpoints after every milestone (commit + STATE.md), so a pause at any point loses no work. The owner can see usage in the task's Usage menu.
