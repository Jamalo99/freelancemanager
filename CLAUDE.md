# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

FreelanceManager is a multi-tenant SaaS platform for freelancers. This is a **pnpm monorepo** with the current focus exclusively on the NestJS backend (`apps/api`). The frontend apps (`apps/dashboard`, `apps/portal`) are not yet started.

Full project context, architecture decisions, database schema, and roadmap are documented in [CONTEXT.md](CONTEXT.md) — read it at the start of every session.

## Monorepo Structure

```
apps/api/        ← NestJS backend (active development)
apps/dashboard/  ← Next.js admin panel (future)
apps/portal/     ← Next.js client portal (future)
packages/types/  ← Shared TypeScript types (@freelancemanager/types)
packages/utils/  ← Shared utilities (@freelancemanager/utils)
```

Workspace packages are referenced with `"workspace:*"` in `package.json` dependencies.

## Commands

All commands run from the repo root unless noted.

```bash
# Start all apps in parallel
pnpm dev

# Build all apps
pnpm build

# Work inside apps/api only
cd apps/api
pnpm start:dev        # watch mode (hot reload)
pnpm start:debug      # debug mode with watch
pnpm build            # compile to dist/
pnpm test             # run unit tests (Jest)
pnpm test:watch       # watch mode
pnpm test:cov         # coverage
pnpm test:e2e         # e2e tests
pnpm lint             # ESLint with auto-fix
pnpm format           # Prettier

# NestJS CLI (run from apps/api)
npx nest generate module <name>
npx nest generate service <name>
npx nest generate controller <name>
npx nest generate resource <name>   # full CRUD scaffold

# Prisma (run from apps/api, once configured)
npx prisma migrate dev --name <migration-name>
npx prisma generate
npx prisma studio
```

## NestJS Architecture

The API follows the standard NestJS module pattern. Each domain feature is a self-contained module:

```
src/
├── main.ts              ← bootstrap, port from process.env.PORT (default 3000)
├── app.module.ts        ← root module, imports all feature modules
└── <feature>/
    ├── <feature>.module.ts
    ├── <feature>.controller.ts   ← HTTP routes, DTOs validation
    ├── <feature>.service.ts      ← business logic, Prisma queries
    └── dto/
        ├── create-<feature>.dto.ts
        └── update-<feature>.dto.ts
```

**Planned modules** (in build order per roadmap): `prisma`, `auth`, `tenant`, `clients`, `projects`, `time-entries`, `invoices`, `contracts`, `documents`, `portal`.

## Multi-Tenancy Pattern

Every database entity has a `tenantId` field. A `TenantGuard` will automatically scope all queries to the current tenant. The JWT payload carries `{ sub, tenantId, email, role }`. Never query the DB without scoping by `tenantId`.

## Key Technical Decisions

- **Auth**: JWT access + refresh tokens for freelancers; Magic Link (no password) for clients accessing the portal
- **Database**: PostgreSQL via Prisma ORM — schema lives in `apps/api/prisma/schema.prisma`
- **File storage**: MinIO (S3-compatible)
- **Email**: Resend
- **Queue/Cache**: Redis + BullMQ
- **TypeScript**: `emitDecoratorMetadata` and `experimentalDecorators` are enabled (required for NestJS DI)

## Teaching Mode

This project is a learning exercise. When making changes:
- Explain NestJS concepts before writing code
- Compare with Next.js equivalents where helpful
- One step at a time — don't scaffold future modules preemptively
- Explain architectural choices, not just implementation
