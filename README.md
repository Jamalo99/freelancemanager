# FreelanceManager

A multi-tenant SaaS platform for freelancers — manage clients, projects, time tracking, invoices, contracts, and documents from a single workspace.

## Overview

FreelanceManager gives each freelancer an isolated workspace (tenant) to run their business. Clients access a dedicated portal via **magic link** (no password required), where they can review and sign contracts, download documents, and track invoice status.

### Features

- **Client management** — full contact registry with company info and VAT
- **Project management** — budgets, hourly rates, tasks, and status tracking
- **Time tracking** — billable hours per project with reporting
- **Invoicing** — PDF generation, email delivery, and payment reminders
- **Contracts** — PDF generation and digital signature workflow
- **Document exchange** — secure upload/download between freelancer and client
- **Client portal** — passwordless access via magic link

## Tech Stack

| Layer | Technology |
|---|---|
| Backend API | NestJS · Node.js · TypeScript |
| Admin dashboard | Next.js 14 *(planned)* |
| Client portal | Next.js 14 *(planned)* |
| Database | PostgreSQL · Prisma ORM |
| Cache / Queue | Valkey (Redis-compatible) · BullMQ |
| File storage | MinIO (S3-compatible) |
| PDF generation | @react-pdf/renderer · Puppeteer |
| Email | Resend |
| Auth | JWT (access + refresh) · Magic Link |
| Hosting | Hetzner VPS · Coolify |
| Monorepo | pnpm workspaces |

## Monorepo Structure

```
freelancemanager/
├── apps/
│   ├── api/          ← NestJS backend (active development)
│   ├── dashboard/    ← Next.js admin panel (planned)
│   └── portal/       ← Next.js client portal (planned)
├── packages/
│   ├── types/        ← Shared TypeScript types
│   └── utils/        ← Shared utilities
├── docker-compose.yml
└── pnpm-workspace.yaml
```

## Prerequisites

- Node.js >= 20
- pnpm >= 10
- Docker (for local services)

## Getting Started

**1. Install dependencies**

```bash
pnpm install
```

**2. Start infrastructure services**

```bash
docker compose up -d
```

This starts:
- PostgreSQL on port `5432`
- Valkey (Redis-compatible) on port `6379`

**3. Configure environment**

```bash
cp apps/api/.env.example apps/api/.env
# Edit .env with your local values
```

**4. Run database migrations**

```bash
cd apps/api
npx prisma migrate dev
```

**5. Start the API in watch mode**

```bash
cd apps/api
pnpm start:dev
```

The API will be available at `http://localhost:3000`.

## Commands

All commands run from the repo root unless noted.

```bash
# Start all apps in parallel
pnpm dev

# Build all apps
pnpm build
```

From `apps/api`:

```bash
pnpm start:dev       # Watch mode with hot reload
pnpm start:debug     # Debug mode with watch
pnpm build           # Compile to dist/
pnpm test            # Unit tests (Jest)
pnpm test:watch      # Watch mode
pnpm test:cov        # Coverage report
pnpm test:e2e        # End-to-end tests
pnpm lint            # ESLint with auto-fix
pnpm format          # Prettier
```

Prisma commands (from `apps/api`):

```bash
npx prisma migrate dev --name <migration-name>
npx prisma generate
npx prisma studio
```

## Architecture

### Multi-Tenancy

Every entity in the database carries a `tenantId` field. A `TenantGuard` in NestJS automatically scopes all queries to the authenticated tenant. The JWT payload contains `{ sub, tenantId, email, role }` — no query ever runs without tenant isolation.

### Authentication

- **Freelancers** authenticate with email + password, receiving a short-lived JWT access token and a rotating refresh token.
- **Clients** authenticate passwordlessly via a time-limited magic link sent to their email, which creates a scoped portal session.

### API Modules (build order)

| # | Module | Status |
|---|---|---|
| 1 | Prisma | Done |
| 2 | Auth | Planned |
| 3 | Tenant | Planned |
| 4 | Clients | Planned |
| 5 | Projects | Planned |
| 6 | Time Entries | Planned |
| 7 | Invoices | Planned |
| 8 | Contracts | Planned |
| 9 | Documents | Planned |
| 10 | Portal | Planned |

### Database Schema

Core models: `Tenant`, `User`, `Client`, `Project`, `Invoice`, `Contract`, `TimeEntry`, `MagicLinkToken`.

Plans: `FREE` · `PRO` · `AGENCY`
Roles: `OWNER` · `MEMBER`

## License

This project is released for **personal and private use only**.

You are free to use, study, and modify this code for private, non-commercial purposes.

You are **not** allowed to:
- Sell this software or any derivative work
- Redistribute it as your own product or project
- Claim authorship of the original codebase

All rights reserved.
