# Secrets — Product Requirements (Prototype Foundation)

Vision: **"Your world. Your people. Your space."** A private, premium messenger where friends, groups and communities (Docks) live together, with a built-in AI assistant and calls.

Source of truth: the blueprint (`assets/blueprint/blueprint-for-secrets.pdf`) — 66 reference screens plus the Secrets mockup, logo and mascot.

## Personas
- **Friends & family** — 1:1 and group chats, photos, reactions, calls.
- **Community builders** — Docks with channels, roles and public handles.
- **Builders/power users** — AI assistant with their own key and GitHub tools.

## Prototype scope (build now)
1. **Auth & profiles** — username + password signup/login. Onboarding: pick a username (live availability + suggestions) → your name → password → create account. Profile: avatar, display name, about (≤160, with suggestion chips), accent colour, banner. Share-profile card with QR and colour choice.
2. **Messaging** — realtime 1:1 and group chat over WebSockets; offline queue and delivery (sync on reconnect, idempotent `client_msg_id`); replies; reactions; image attachments; typing; read state; unread badges; date separators; chat wallpaper.
3. **Docks** — public/private, unique handle, channels, membership, roles (owner/admin/member), invite codes, discovery.
4. **AI assistant** — BYOK Gemini or OpenRouter, model picker, effort Low/Medium/High/Custom (reasoning settings + max tool steps 3/8/20/custom), streaming with stop, per-chat system prompt, settings, agent mode with GitHub tools (list_repos, read_file, search_code, create_branch, commit_file, list_issues, open_issue, open_pr) and Secrets tools (read_conversation, summarize_dock_channel, draft_message). Every write shows a confirm card; optional auto-approve per session. Keys stay on the device.
5. **Voice/video** — room creation, LiveKit token, call UI (tiles, mute, camera, screen share, leave), Calls tab.
6. **Settings** — Account, Appearance (System/Light/Dark/Black OLED, accent solids + gradients, wallpaper, font), Notifications, Privacy, Help, Log out. First-run coach-marks.

## Later (architecture ready, not built)
Security hardening, rate limiting, **E2EE** (envelope already isolates `ciphertext`/`nonce`), passkeys, moderation, then **Moments → Notes → Tasks → Vault** (in that order), stories, Drive.

## Message envelope
```json
{ "id", "conversation_id", "sender_id", "device_id", "ciphertext", "nonce", "created_at", "client_msg_id" }
```
Prototype: `ciphertext` = plaintext JSON body, `nonce` = null. Only `packages/shared/src/envelope.ts` (`sealBody`/`openBody`) touches it.

## Platforms
Desktop web: three-panel (sidebar · conversation list · chat · optional info panel). Mobile web: bottom nav **Home, Calls, +, Docks, Profile**.

## Definition of done
Builds, runs end to end in the app, verified before being claimed. (Automated tests deferred during the first prototype push at the owner's request.)
