# Design System — "Violet on black"

Reference: `assets/design-mockup.jpg`, logo `assets/logo.jpg`, mascot `assets/mascot.jpg` (purple hooded ghost — empty states, onboarding, AI assistant avatar).

## Principles
Premium, calm, usability first. Patterns adapted from best-in-class messengers (three-panel desktop, settings lists, coach-marks) — never their branding, icons, copy or assets.

## Tokens (CSS variables)
| Token | Dark | Black (OLED) | Light |
| --- | --- | --- | --- |
| `--bg` | `#0b0a10` | `#000000` | `#f7f6fb` |
| `--surface` | `#14121c` | `#0a0a0d` | `#ffffff` |
| `--surface-2` | `#1c1928` | `#141318` | `#f0eef7` |
| `--border` | `#2a2638` | `#1f1d26` | `#e3e0ee` |
| `--text` | `#f4f2fa` | `#f4f2fa` | `#15131c` |
| `--text-dim` | `#a39fb5` | `#9a96ab` | `#5d5970` |
| `--accent` | `#8b5cf6` | `#8b5cf6` | `#7c3aed` |
| `--accent-grad` | `linear-gradient(135deg,#a855f7,#7c3aed)` | same | same |
| `--success` | `#22c55e` | | |
| `--danger` | `#ef4444` | | |

Accent is user-selectable (solids + gradients). Radius: 10 / 14 / 20 / pill. Spacing scale 4px. Font: Inter-like system sans; numerals tabular in lists.

## Layout
- **Desktop ≥1024px**: sidebar (240) · conversation list (340) · chat (fluid) · info panel (320, toggle).
- **Tablet**: sidebar collapses to icons.
- **Mobile <768px**: single column, bottom nav Home · Calls · **+** (violet FAB) · Docks · Profile.

## Components
Button (primary gradient / secondary / ghost / danger), IconButton, Input, Avatar (+presence dot, group stack), Badge, ListItem, Tabs, Toggle, Sheet/Modal, Tooltip/Coach-mark (Got it / Next with step dots), Toast, MessageBubble (own = accent gradient right; others = surface-2 left), ReactionPill, ConfirmCard (AI writes), CallTile.

## Motion
150–250 ms ease-out; list items fade+rise 4px; sheets slide; respects `prefers-reduced-motion`.
