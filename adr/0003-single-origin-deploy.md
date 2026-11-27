# ADR 0003 — API serves the web build

Status: accepted · 2026-11-27

**Decision**: in production `apps/api` serves `apps/web/dist` with SPA fallback. Vercel can still host the web client alone (`VITE_API_URL` → API host).

**Why**: Vercel functions can't hold WebSockets; one Render/Railway service avoids CORS and cookie issues and is a single click.
