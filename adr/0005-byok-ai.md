# ADR 0005 — Bring-your-own-key AI

Status: accepted · 2026-11-27

**Decision**: provider keys (Gemini/OpenRouter) and the GitHub fine-grained token live in browser storage only and are sent per request as headers. ai.secrets is stateless apart from in-memory paused runs awaiting confirmation; logger redacts key headers.

**Effort mapping**: Low/Medium/High → max tool steps 3/8/20 and provider reasoning settings (OpenRouter `reasoning.effort`, Gemini `thinkingConfig`); Custom = user-defined steps + thinking budget. Exact parameter names verified in `ai.secrets/docs/PROVIDERS.md`.
