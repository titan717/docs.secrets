# ADR 0004 — Message envelope isolation for future E2EE

Status: accepted · 2026-11-27

**Decision**: all messages use `{ id, conversation_id, sender_id, device_id, ciphertext, nonce, created_at, client_msg_id }`. Only `packages/shared/src/envelope.ts` reads/writes `ciphertext` (`sealBody`/`openBody`). Prototype stores plaintext JSON, `nonce = null`.

**Consequence**: server-side previews and AI `read_conversation` currently read plaintext; with E2EE these move client-side.
