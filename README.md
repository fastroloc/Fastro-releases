# Fastro

Fastro is an on-demand delivery platform connecting customers with local vendors across food, beverages, pharmacy, and groceries in Nigeria. A single mobile app serves all three participant roles — Customer, Vendor, and Rider — switchable from the Account sidebar. Operators manage the platform through a web admin console.

---

## Table of contents

1. [Architecture overview](#architecture-overview)
2. [Monorepo layout](#monorepo-layout)
3. [Getting started](#getting-started)
4. [Environment variables](#environment-variables)
5. [Runtime configuration (Options)](#runtime-configuration-options)
6. [Development commands](#development-commands)
7. [Product capabilities](#product-capabilities)
8. [User roles & order lifecycle](#user-roles--order-lifecycle)
9. [Key business rules](#key-business-rules)
10. [Project docs](#project-docs)

---

## Architecture overview

```
┌─────────────────────────────────────────────────────────────────┐
│  apps/mobile  (Expo SDK 56, React Native)                       │
│  Customer · Vendor · Rider — one binary, role switched in-app   │
└────────────────────────┬────────────────────────────────────────┘
                         │ tRPC v11 over HTTP (superjson)
┌────────────────────────▼────────────────────────────────────────┐
│  apps/web  (Next.js 16, App Router, standalone output)          │
│  ┌─────────────────┐  ┌───────────────┐  ┌──────────────────┐  │
│  │  /api/trpc      │  │  /api/auth    │  │  /api/webhooks   │  │
│  │  (all clients)  │  │  Better Auth  │  │  Paystack        │  │
│  └─────────────────┘  └───────────────┘  │  Cloudinary      │  │
│  ┌─────────────────┐                     │  Smile ID/Didit  │  │
│  │  /api/metrics   │                     │  Mailgun (×2)    │  │
│  │  (Prometheus)   │                     │  Resend bounce   │  │
│  └─────────────────┘                     └──────────────────┘  │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │  (admin)  — Next.js route group, session-gated           │   │
│  │  /settings  (super_admin)  /options  (super_admin only)  │   │
│  └──────────────────────────────────────────────────────────┘   │
└────────────────────────┬────────────────────────────────────────┘
                         │
┌────────────────────────▼────────────────────────────────────────┐
│  packages/api  —  tRPC routers (thin) + all business logic      │
│  packages/db   —  Drizzle ORM schema, migrations, client        │
└────────────────────────┬────────────────────────────────────────┘
                         │
┌────────────────────────▼────────────────────────────────────────┐
│  apps/worker  (Node.js, tsx)                                    │
│  node-cron schedules + SKIP LOCKED job queue (polls every 5 s)  │
└─────────────────────────────────────────────────────────────────┘

Infrastructure
  PostgreSQL 17  ·  Redis 7 (Upstash-compatible REST proxy)
  Cloudinary  ·  Paystack  ·  Termii (SMS)  ·  FCM (push)
  Smile ID / Didit (KYC)  ·  Resend + Mailgun + Mailu (email)
  Google Maps  ·  Supabase Realtime
```

**Business logic lives in `packages/api/src/lib/*-flows.ts`** — pure functions that accept a typed `deps` object. tRPC routers and the worker are thin wiring layers; they never re-implement logic. Tests instantiate fake adapters and call flows directly (no real DB or network).

**Runtime credentials** for all infra adapters (Firebase, Paystack, Google Maps, Termii, Cloudinary, Smile ID, Resend, Mailgun, Mailu) are stored in the `app_options` DB table and loaded into an in-memory cache at startup. Values set in the admin Options page override `process.env` without a redeploy.

---

## Monorepo layout

```
fastro/
├── apps/
│   ├── web/          Next.js 16 admin console + tRPC/auth/webhook server
│   ├── mobile/       Expo SDK 56 — Customer, Vendor, Rider in one app
│   └── worker/       Background cron jobs + async job queue processor
├── packages/
│   ├── api/          tRPC routers + all business-logic flows + test suite
│   ├── db/           Drizzle schema, drizzle.config.ts, DB client
│   ├── auth/         Better Auth wiring, TOTP/recovery helpers
│   ├── validators/   Zod schemas — the only source of tRPC input shapes
│   ├── storage/      Cloudinary adapter + in-memory stub
│   ├── sms/          Termii/Twilio adapter + in-memory stub
│   ├── email/        Resend + Mailgun + Mailu adapters + in-memory stub
│   ├── payments/     Paystack fee calculator (has its own Vitest suite)
│   ├── push/         FCM push adapter (named app, runtime credential rotation)
│   ├── maps/         Google Maps adapter (routing, geocoding, ETA)
│   ├── kyc/          Smile ID + Didit KYC adapters + in-memory stub
│   ├── notifications/ OTP email sender + typed notification contracts
│   ├── realtime/     Realtime event adapter (Supabase Realtime at MVP)
│   ├── logging/      PII classification, field redaction, structured logs, Sentry hooks
│   ├── secrets/      Secret access helpers
│   ├── ui/           shadcn-style component library (web only)
│   └── ngrok/        ngrok tunnel wrapper for local webhook development
├── tooling/
│   ├── eslint/       Shared ESLint config
│   ├── prettier/     Shared Prettier config
│   ├── tailwind/     Shared Tailwind config
│   └── typescript/   Shared tsconfig bases
├── specs/            17 capability specs (acceptance bar for all features)
├── flows/            End-to-end user flows (markdown + Mermaid)
├── docker/
│   └── mailu/        Self-hosted Mailu mail server (Postfix + Dovecot + rspamd)
├── docker-compose.dev.yml   Local Postgres 17 + Redis 7
└── docker-compose.prod.yml  Production self-hosted Redis stack
```

---

## Getting started

### Prerequisites

- Node.js ≥ 22.21.0
- pnpm ≥ 10.19.0
- Docker (for local Postgres and Redis)

### 1 — Start local infrastructure

```bash
docker compose -f docker-compose.dev.yml up -d
```

This starts:
- **PostgreSQL 17** on port `5514` — `postgresql://postgres:postgres@localhost:5514/fastro`
- **Redis 7** (internal, no host port)
- **Upstash-compatible Redis REST proxy** on port `8079` — `http://localhost:8079`

### 2 — Install dependencies

```bash
pnpm install
```

### 3 — Configure environment

Copy or create a `.env` file at the repo root. Minimum for local development:

```bash
# Database
POSTGRES_URL=postgresql://postgres:postgres@localhost:5514/fastro

# Auth (Better Auth)
AUTH_SECRET=any-random-32-char-string

# Redis (Upstash-compatible)
UPSTASH_REDIS_REST_URL=http://localhost:8079
UPSTASH_REDIS_REST_TOKEN=localdevtoken

# App URL
APP_URL=http://localhost:3000

# Options encryption key — required in production to encrypt secrets at rest
# Generate with: openssl rand -hex 32
FASTRO_OPTIONS_ENCRYPTION_KEY=
```

See [Environment variables](#environment-variables) for the full list.

### 4 — Push the database schema

```bash
pnpm db:push
```

### 5 — Start development servers

```bash
pnpm dev          # all apps (web + mobile + worker) via Turbo
pnpm dev:next     # Next.js web + worker only (fastest for backend work)
pnpm dev:mobile   # Expo only
pnpm dev:tunnel   # Next.js + ngrok tunnel (required for local webhook testing)
```

---

## Environment variables

All vars live in `.env` at the repo root. Apps read them via the `pnpm with-env` alias (`dotenv -e ../../.env --`).

### Bootstrap — required at process start

These vars are read before the DB is available and **cannot** be set through the admin Options page.

| Variable | Description |
|---|---|
| `POSTGRES_URL` | PostgreSQL connection string |
| `AUTH_SECRET` | Better Auth signing secret (32+ chars) |
| `UPSTASH_REDIS_REST_URL` | Upstash Redis REST URL (or local proxy) |
| `UPSTASH_REDIS_REST_TOKEN` | Upstash Redis REST token |
| `FASTRO_OPTIONS_ENCRYPTION_KEY` | 64-char hex key (32 bytes) for AES-256-GCM encryption of `secret`-type options. Generate with `openssl rand -hex 32`. If absent, secrets are stored as plaintext (dev only). |

### Auth & OAuth

| Variable | Description |
|---|---|
| `AUTH_GOOGLE_ID` | Google OAuth client ID |
| `AUTH_GOOGLE_SECRET` | Google OAuth client secret |
| `AUTH_APPLE_ID` | Apple OAuth client ID |
| `AUTH_APPLE_SECRET` | Apple OAuth client secret |
| `AUTH_REDIRECT_PROXY_URL` | OAuth redirect proxy URL (if needed) |
| `APP_URL` | Canonical public URL of the web app |

> **Note:** Service credentials below are cold-start defaults. Once the app runs for the first time they are seeded into `app_options` and can be updated from the admin Options page without a redeploy. The DB value always takes precedence over `process.env`.

### Payments

| Variable | Description |
|---|---|
| `PAYSTACK_PUBLIC_KEY` | Paystack public key (`pk_live_*` or `pk_test_*`). Sent to the mobile client for checkout. |
| `PAYSTACK_SECRET_KEY` | Paystack secret key (`sk_live_*` or `sk_test_*`). Used for charge, refund, and payout APIs. |

### SMS

| Variable | Description |
|---|---|
| `SMS_PROVIDER` | `termii` (default) or `memory` (tests/dev) |
| `TERMII_API_KEY` | Required when `SMS_PROVIDER=termii` |
| `TERMII_SENDER_ID` | Termii sender ID (defaults to `Fastro`) |

### Email

| Variable | Description |
|---|---|
| `EMAIL_PROVIDER` | `resend` (default), `mailgun`, `mailu`, or `memory`. Overridden at runtime by the admin Settings page (stored in `platform_settings`). |
| `RESEND_API_KEY` | Required when `EMAIL_PROVIDER=resend` |
| `MAILGUN_API_KEY` | Required when `EMAIL_PROVIDER=mailgun` |
| `MAILGUN_DOMAIN` | Mailgun sending domain. Required when `EMAIL_PROVIDER=mailgun` |
| `MAILU_SMTP_HOST` | Mailu SMTP hostname. Required when `EMAIL_PROVIDER=mailu` |
| `MAILU_SMTP_PORT` | Mailu SMTP port (default `587`). Required when `EMAIL_PROVIDER=mailu` |
| `MAILU_SMTP_USER` | Mailu SMTP username. Required when `EMAIL_PROVIDER=mailu` |
| `MAILU_SMTP_PASS` | Mailu SMTP password. Required when `EMAIL_PROVIDER=mailu` |

To self-host email with Mailu, see `docker/mailu/`. Configure DNS (MX, PTR, SPF, DKIM, DMARC) then switch the email provider toggle in Admin → Settings.

### Push notifications

| Variable | Description |
|---|---|
| `PUSH_PROVIDER` | `fcm` (default) or `memory` |
| `FIREBASE_PROJECT_ID` | Firebase project ID |
| `FIREBASE_SERVICE_ACCOUNT_JSON` | FCM service account JSON (stringified). Used for FCM HTTP v1 API. |

### Storage

| Variable | Description |
|---|---|
| `STORAGE_PROVIDER` | `cloudinary` (default) or `memory` (tests) |
| `CLOUDINARY_CLOUD_NAME` | Cloudinary cloud name |
| `CLOUDINARY_API_KEY` | Cloudinary API key |
| `CLOUDINARY_API_SECRET` | Cloudinary API secret |

### Maps

| Variable | Description |
|---|---|
| `MAPS_PROVIDER` | `google` (default) |
| `GOOGLE_MAPS_API_KEY` | Server-side Maps API key (routing, geocoding, ETA) |
| `NEXT_PUBLIC_GOOGLE_MAPS_API_KEY` | Client-side Maps API key (admin fleet map). Restrict to the admin console origin in Google Cloud Console. |
| `NEXT_PUBLIC_GOOGLE_MAPS_MAP_ID` | Google Maps Map ID for the admin fleet map. Required for coloured rider dots (AdvancedMarker). Create one in Google Cloud Console → Maps → Map management. |

### KYC

| Variable | Description |
|---|---|
| `KYC_PROVIDER` | `smileid` (default) or `didit` |
| `SMILE_ID_PARTNER_ID` | Smile ID partner ID. Required when `KYC_PROVIDER=smileid` |
| `SMILE_ID_API_KEY` | Smile ID API key. Required when `KYC_PROVIDER=smileid` |
| `SMILE_ID_BASE_URL` | Smile ID base URL. Defaults to test API; set to `https://api.smileidentity.com` for production. |
| `DIDIT_API_KEY` | Didit API key. Required when `KYC_PROVIDER=didit` |
| `DIDIT_WORKFLOW_ID` | Didit workflow/template ID. Required when `KYC_PROVIDER=didit` |

### Webhooks (optional in dev — HMAC verification skipped if absent)

| Variable | Description |
|---|---|
| `DIDIT_WEBHOOK_SECRET` | Didit HMAC-SHA-256 webhook signing secret |
| `RESEND_WEBHOOK_SECRET` | Resend bounce webhook signing secret |
| `MAILGUN_WEBHOOK_SIGNING_KEY` | Mailgun bounce webhook signing key |
| `MAILGUN_INBOUND_SIGNING_KEY` | Mailgun inbound email signing key |

### Observability

| Variable | Description |
|---|---|
| `METRICS_TOKEN` | Bearer token for `/api/metrics` (Prometheus scrape endpoint) |
| `OPS_ESCALATION_EMAIL` | Email address for system-generated ops alerts |

### Worker overrides (all optional — defaults shown in parentheses)

All worker crons can be overridden with a 5-field cron string. Notable defaults:

| Variable | Default | Description |
|---|---|---|
| `VENDOR_PAYOUT_CRON` | `0 2 * * 1` (Mon 02:00 WAT) | Vendor weekly payout batch |
| `RIDER_PAYOUT_CRON` | `0 3 * * 1` (Mon 03:00 WAT) | Rider weekly payout batch |
| `PAYMENT_TIMEOUT_CRON` | Every minute | Cancel unpaid orders past timeout |
| `SLA_TIMEOUT_CRON` | Every minute | Auto-cancel orders past vendor acceptance SLA |
| `DISPATCH_FAILURE_CRON` | Every 30 s | Escalate dispatch failures |
| `RIDER_STALL_MONITOR_CRON` | Every 30 s | Detect stalled deliveries |
| `DELETION_SWEEP_CRON` | `30 2 * * *` (daily 02:30 WAT) | Account deletion sweep |

---

## Runtime configuration (Options)

Service credentials and feature flags can be changed from **Admin → Options** (`/options`) without redeploying. This page is restricted to `super_admin` accounts only.

### How it works

1. On first startup, `initOptions()` seeds the `app_options` table from `process.env` (idempotent — existing rows are never overwritten).
2. All values are loaded into an in-memory cache. Lookup order: **cache → `process.env`**.
3. Each infra adapter is re-initialised from the cache immediately after. No restart required for the web process.
4. `secret`-type values are AES-256-GCM encrypted at rest using `FASTRO_OPTIONS_ENCRYPTION_KEY`.

### What can be changed from the Options page

| Group | Keys |
|---|---|
| **push** | `PUSH_PROVIDER`, `FIREBASE_PROJECT_ID`, `FIREBASE_SERVICE_ACCOUNT_JSON` |
| **email** | `EMAIL_PROVIDER`, `EMAIL_FROM_ADDRESS`, `RESEND_API_KEY`, `MAILGUN_API_KEY`, `MAILGUN_DOMAIN`, `MAILU_SMTP_*` |
| **sms** | `SMS_PROVIDER`, `TERMII_API_KEY`, `TERMII_SENDER_ID`, `TWILIO_*` |
| **payments** | `PAYSTACK_SECRET_KEY`, `PAYSTACK_PUBLIC_KEY` |
| **storage** | `STORAGE_PROVIDER`, `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET` |
| **maps** | `MAPS_PROVIDER`, `GOOGLE_MAPS_API_KEY` |
| **kyc** | `KYC_PROVIDER`, `SMILE_ID_*`, `DIDIT_*` |
| **realtime** | `REALTIME_PROVIDER`, `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY` |
| **ai** | `GOOGLE_GENERATIVE_AI_API_KEY`, `CEREBRAS_API_KEY` |
| **platform** | `APP_URL`, `EXPO_PUBLIC_API_URL`, `ADMINS`, `ADMIN_ON_CALL_PHONE`, `SCRAPER_URL` |

### Bootstrap blocklist

These keys **cannot** be stored in `app_options` — the process can't start without them, so reading them from the DB would create a circular dependency:

`POSTGRES_URL`, `AUTH_SECRET`, `UPSTASH_REDIS_REST_URL`, `UPSTASH_REDIS_REST_TOKEN`, `AUTH_GOOGLE_ID`, `AUTH_GOOGLE_SECRET`, `FASTRO_OPTIONS_ENCRYPTION_KEY`

### Cross-process limitation

Changing an option via the web process updates only the web process's in-memory cache. The **worker must be restarted** to pick up the change. This is the same limitation as the email provider toggle in Settings.

### Admin settings vs Admin options

| Page | Path | Purpose |
|---|---|---|
| **Settings** | `/settings` | Operational toggles — commission rate, email provider switch, app version gates, payout schedule, cooldown windows |
| **Options** | `/options` | External service credentials and feature flags — Firebase, Paystack, Termii, Cloudinary, Google Maps, Smile ID, AI, realtime |

---

## Development commands

```bash
# Infrastructure
docker compose -f docker-compose.dev.yml up -d

# Dev servers
pnpm dev              # all apps
pnpm dev:app          # mobile + web + ngrok (no worker)
pnpm dev:next         # Next.js + worker only
pnpm dev:tunnel       # Next.js + ngrok (for local webhook testing)
pnpm dev:mobile       # Expo only

# Mobile builds
pnpm android          # expo run:android (debug)
pnpm ios              # expo run:ios (debug)

# Database
pnpm db:push          # push schema (drizzle-kit push)
pnpm db:studio        # Drizzle Studio UI

# Tests
pnpm --filter @fastro/api test                                         # all api tests
pnpm --filter @fastro/api test -- packages/api/test/order.test.ts     # single test file
pnpm --filter @fastro/api test:watch                                   # watch mode
pnpm --filter @fastro/payments test                                    # payments tests

# Code quality
pnpm typecheck        # tsc --noEmit across all packages
pnpm lint             # ESLint
pnpm lint:fix         # ESLint --fix
pnpm lint:ws          # sherif (cross-package dep consistency)
pnpm format           # Prettier check
pnpm format:fix       # Prettier write
```

### Commit format

All commits are validated by commitlint. Every message must follow Conventional Commits **and** end with a ticket number in parentheses:

```
feat: add vendor payout flow (FAS-42)
fix(worker): retry dispatch on db timeout (FAS-99)
```

Commits missing the `(TICKET-N)` suffix will be rejected by the pre-commit hook.

---

## Product capabilities

Fastro is built around 17 capability domains, each with a spec in `specs/`:

| # | Domain | What it covers |
|---|---|---|
| 01 | Identity & Access | Phone OTP, password, Google/Apple OAuth, multi-role accounts, sessions |
| 02 | Profiles & Addresses | Customer profile, saved delivery addresses |
| 03 | Discovery & Catalog | Vendor search, category browse, menu item listing |
| 04 | Cart & Checkout | Cart management, coupon codes, vendor minimum order, pre-order scheduling |
| 05 | Payments | Paystack charge initiation, webhook ingest, 3-way split (vendor / rider / platform), refunds |
| 06 | Orders | Order lifecycle, customer cancellation, vendor accept/reject, order history |
| 07 | Dispatch & Assignment | Rider offer cascade (up to 4 riders × 30 s each), escalation to admin |
| 08 | Realtime Tracking | Live rider location, ETA to vendor and customer, admin fleet map |
| 09 | Vendor Operations | Store profile, menu management, opening hours, analytics, bank account |
| 10 | Rider Operations | Application & onboarding, online/offline toggle, preferred zones, earnings |
| 11 | Payouts | Weekly batched payouts (vendor Mon 02:00, rider Mon 03:00 WAT), finance_admin approval gate |
| 12 | KYC & Verification | Smile ID / Didit for riders and vendors, document expiry, admin review queue |
| 13 | Notifications | Push (FCM), SMS (Termii), email (Resend/Mailgun/Mailu), in-app notification center |
| 14 | Media & Document Storage | Cloudinary upload, AI moderation, document management for KYC |
| 15 | Admin Console | Dashboard, orders, fleet, vendors, riders, KYC review, payouts, feature flags, options |
| 16 | Safety & Support | SOS from rider, support tickets, trip messages, safety incident reporting |
| 17 | Compliance & Platform Health | NDPR data rights, audit logging, SLO monitoring, backup verification, GDPR-style deletion |

---

## User roles & order lifecycle

### Roles

A single user account can hold multiple roles. The mobile app exposes one active role at a time, switched via the Account sidebar.

| Role | How it is granted | Primary flows |
|---|---|---|
| **Customer** | Default on sign-up | Browse, cart, checkout, track, rate |
| **Vendor** | Granted on application approval | Accept orders, manage menu, view analytics |
| **Rider** | Granted on KYC approval | Accept dispatch offers, pick up, deliver |
| **Admin** | Granted by another admin (phone + email + TOTP required) | Moderate all of the above |

Admin accounts have four scope levels: `support_admin`, `finance_admin`, `auditor`, `ops_admin`, and `super_admin`. The Options page is accessible only to `super_admin`.

### Order state machine

```
pending_payment
      │ charge.success webhook
      ▼
   placed  ──────────────────────── cancelled_by_user
      │ vendor accepts              │ (free while placed)
      │ (SLA: 5 min)                │
      ▼                             │
vendor_confirmed                    │
      │                             │
      ▼
   preparing
      │ vendor marks ready
      ▼
ready_for_pickup ─── [offer cascade: up to 4 riders × 30s] ─── escalation to admin
      │ rider accepts
      ▼
rider_assigned
      │ rider collects
      ▼
  picked_up
      │ rider confirms delivery
      ▼
  delivered  ◀── Terminal
      │
      │ (any cancellation can lead to)
      ▼
  refunded   ◀── Terminal
```

Terminal states: `delivered`, `refunded`. Every transition has a dedicated timestamp column (`confirmedAt`, `readyAt`, `pickedUpAt`, `deliveredAt`, `cancelledAt`).

---

## Key business rules

These rules are binding across all code and specs. Any implementation that contradicts them is wrong.

| Rule | Detail |
|---|---|
| **Single vendor per order** | No mixed-vendor carts at MVP |
| **Distance-based delivery fee** | Platform-controlled tiers (km range → price); road distance via Google Maps. No vendor-set delivery fee. Orders exceeding the max-tier km are rejected. |
| **Vendor acceptance SLA** | 5 minutes after `charge.success`; timeout → auto-cancel + auto-refund |
| **Customer cancellation** | Free while `placed`; after `vendor_confirmed` is support-only |
| **Rider dispatch** | Up to 4 nearest online riders × 30 s each (2 min total); then admin escalation |
| **Platform commission** | **12%** markup on product prices (`commissionBps = 1200`, admin-configurable). Applied as a price markup — customers see and pay the inflated price; vendors receive their original price; platform keeps the difference. No per-vendor overrides. |
| **Payout schedule** | Weekly batch only — vendors Mon 02:00 WAT, riders Mon 03:00 WAT |
| **No tips** | Checkout has no tip field at MVP |
| **Currency** | All amounts stored as integer kobo (₦ × 100). Never floats. |
| **Geographic scope** | Nigeria-wide; eligibility = vendor radius ∩ online rider reach |
| **Rate limits** | OTP request 3/10 min/phone · OTP verify 10/10 min/phone · `location.ping` 1/3 s/rider · `order.create` 10/1 min · `payment.initiate` 5/1 min |

---

## Project docs

| Document | Purpose |
|---|---|
| `specs/` | 17 capability specs — the acceptance bar for every feature |
| `specs/00-glossary.md` | Shared terms, order states, money conventions, identifiers |
| `flows/` | End-to-end user flows (markdown + Mermaid) |
| `Fastro Technical Blueprint.md` | Binding stack decisions, Drizzle schema, deploy guide |
| `Fastro Design System & UX Spec.md` | Design tokens, components, screen inventory, flows |
| `CLAUDE.md` | Claude Code guidance — architecture rules, plumbing constraints, working style |
