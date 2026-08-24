# ATON ERP — Construction Management System

> **Русская версия: [README.ru.md](README.ru.md)**

![Next.js](https://img.shields.io/badge/Next.js_15-000000?logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React_19-087EA4?logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL_16-4169E1?logo=postgresql&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?logo=prisma&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind_4-06B6D4?logo=tailwindcss&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)

A **production ERP system** for a real construction company that builds private houses: 27 active
construction sites, a 46-stage work schedule per site, photo reports from the field, and live
integration with Telegram AI agents. Running in production, used daily by the owner, accountant,
and site managers.

This is a showcase repository: the source code belongs to the client and stays private.
Everything below is what the system does and what I built in it.

---

## Screenshots

**Site registry** — every construction site on one screen: a 46-notch progress ruler,
current vs planned stage, drift, and status. The collapsed "Fresh updates" bar on top expands
into a live feed.

![Registry](assets/registry.png)

**Fresh updates feed** — stage completions and field photos, with author and time.
Marks made by the AI agent from the work chat appear here instantly.

![Updates feed](assets/updates-feed.png)

**Site card** — readiness, current stage, plan drift, and the signature stage ruler
with hover tooltips.

![Site card](assets/object-card-header.png)

**46-stage schedule** — every stage with planned weeks and one-click status marking.

![Stages](assets/stages-list.png)

**Field photos** — photos arrive automatically from the work chat via the AI agent,
grouped by construction stage. Manual upload with per-batch stage assignment.

![Photos](assets/photos.png)

**Mobile** — a separate layout with a bottom tab bar, built for a site manager holding
a phone in one hand.

<img src="assets/mobile.png" width="375" alt="Mobile">

---

## What the system does

- **Site registry and cards** — 27 sites, each with a 46-stage standardized work schedule,
  readiness computed from closed stages, "warm loop" milestone (foundation, walls, roof, windows)
- **Weekly schedule (Gantt)** — planned weeks vs actual completion, drift calculation,
  overdue detection derived (never stored)
- **Live status pipeline** — the crew reports in a Telegram chat → an AI agent (OpenClaw)
  parses the message → writes to Google Sheets **and mirrors to the ERP database instantly**;
  a bridge re-syncs both environments from the sheet every 5 minutes as a safety net
- **Field photos** — the agent detects the site and stage from chat messages, downloads photos,
  deduplicates them by content hash, and serves them only to authenticated users
- **Documents per site** — upload, list, download, with server-side type validation
- **Role-based access** — owner / accountant / technical office / site director; permissions are
  enforced server-side per request: data a role must not see never leaves the server
- **Auth** — email + argon2id passwords, optional TOTP 2FA with encrypted secrets,
  session revocation, brute-force lockout, full audit log
- **Fresh updates feed** — a collapsible one-line bar over the registry showing the latest
  stage marks and photo batches with authors

## My role

I built the **"Sites" domain end to end** and the agent integration path:

- Site registry, site card, 46-stage schedule UI on the live database
- Photo pipeline: chat → agent transcript parsing → import with dedup → stage grouping → secure serving
- Documents module (upload / list / download, migrations included)
- **Agent door API**: scoped API keys per section (status / stage / photo), idempotent stage marking
  with read-back confirmation, undo, strict site-name resolution (four "Zlatoust" sites exist —
  ambiguity is refused, not guessed)
- **Sheet-to-DB bridge**: reads 27 sheet tabs, generates idempotent SQL, applies only real changes;
  runs every 5 minutes for both production and staging
- **Instant mirror**: the agent's confirmed marks land in the production DB in the same second
- Fresh updates feed, pixel-level design-system compliance pass, UX fixes (long-list dropdown,
  localized file picker, paused-site visibility)

## Engineering culture

- **366 unit/integration tests**, type-checked, built before every deploy
- **Two environments** on one server: production + staging with anonymized data refresh
- **Branch → PR to staging → verify on staging URL → PR to main** — nothing lands in production unseen
- **Design system as law**: design tokens are the single source of truth, a live component
  showcase page (`/ui`) exists on staging only, every new element must appear there in the same PR
- **Money rules** (upcoming finance module): single calculation function, `numeric(14,2)` only,
  cancellation instead of deletion, three dates per money record
- Independent security audit: 28 findings triaged and fixed with reproduction-based verification

## Architecture

```
Telegram work chat ──► OpenClaw AI agent ──► Google Sheets (source of truth, transition period)
                            │                        │
                            │ instant mirror         │ bridge, every 5 min
                            ▼                        ▼
                       ┌─────────────────────────────────┐
                       │  ERP  ·  Next.js 15 + PostgreSQL │
                       │  Docker · Cloudflare Tunnel      │
                       └─────────────────────────────────┘
                            ▲
                  owner · accountant · site managers
```

## Stack

Next.js 15 (App Router, Server Actions) · React 19 · TypeScript · PostgreSQL 16 · Prisma ·
Tailwind 4 · Docker Compose · Caddy · Cloudflare Tunnel · systemd timers · Vitest ·
sharp (image processing) · Python (bridge & import scripts)

---

*Built in 2026. Source code is private (client property). Contact me for a walkthrough.*
