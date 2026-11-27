# ADR 0002 — Postgres with embedded PGlite fallback

Status: accepted · 2026-11-27

**Decision**: production uses PostgreSQL (`DATABASE_URL`). When unset, the API boots embedded Postgres (PGlite, WASM) persisted to `./data`. Same SQL, idempotent migrations at boot. Redis is optional (pub/sub fan-out); without it events stay in-process.

**Why**: the prototype must run and deploy in one click without provisioning; Render's blueprint still provisions real Postgres + Redis.

**Trade-off**: PGlite is single-process; on ephemeral disks data resets on redeploy. Use real Postgres for anything persistent.
