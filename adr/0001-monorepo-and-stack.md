# ADR 0001 — Monorepo and stack

Status: accepted · 2026-11-27

**Decision**: pnpm monorepo in `api.secrets` holding `apps/api`, `apps/web`, `packages/shared`. TypeScript everywhere. Fastify 5 (lighter than NestJS, first-class WebSocket plugin, fast cold start on free tiers). React 18 + Vite, zustand, react-router. AI and voice are separate small Fastify services in their own repos.

**Why**: one PR-free main branch per repo, shared types imported as source by both apps (no publish step), small services deploy independently.
