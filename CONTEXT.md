# FreelanceManager — Contesto Progetto per Claude Code

> Questo file serve a fornire contesto completo a Claude Code senza dover riscrivere tutto da zero.
> Leggilo all'inizio di ogni sessione con: "Leggi il CONTEXT.md e dimmi cosa dobbiamo fare"

---

## Chi sono

Sviluppatore che conosce già Next.js, Prisma e PostgreSQL. Vuole imparare NestJS costruendo un progetto reale. Claude Code deve comportarsi da **insegnante attivo**: spiegare ogni scelta, ogni concetto NestJS che viene introdotto, e guidare passo dopo passo senza bruciare le tappe.

---

## Cos'è FreelanceManager

Una piattaforma SaaS multi-tenant per freelancer con queste funzionalità:

- Gestione clienti (anagrafica completa)
- Generazione contratti in PDF
- Fatturazione con PDF, invio email, reminder scadenze
- Portale cliente accessibile via **magic link** (no password)
- Upload/download documenti (freelancer ↔ cliente)
- Time tracking per progetto
- Gestione progetti con task e milestone

---

## Stack Deciso

| Layer | Tecnologia |
|---|---|
| Backend API | **NestJS + Node.js + TypeScript** |
| Frontend Admin | Next.js 14 (da fare dopo il backend) |
| Frontend Portale Cliente | Next.js 14 separato (da fare dopo) |
| Database | PostgreSQL + Prisma ORM |
| File Storage | MinIO (S3-compatible, self-hosted) |
| PDF | @react-pdf/renderer / Puppeteer |
| Email | Resend |
| Auth | JWT (access + refresh token) + Magic Link |
| Cache / Queue | Redis + BullMQ |
| Hosting | Hetzner VPS + Coolify |
| Monorepo | pnpm workspaces |

---

## Architettura

Monorepo con tre app separate:

```
freelancemanager/
├── apps/
│   ├── api/          ← NestJS (questo è il focus attuale)
│   ├── dashboard/    ← Next.js admin (dopo)
│   └── portal/       ← Next.js portale cliente (dopo)
├── packages/
│   ├── types/        ← Tipi TypeScript condivisi
│   ├── ui/           ← Componenti condivisi (dopo)
│   └── utils/        ← Utility condivise
├── docker-compose.yml
├── CONTEXT.md        ← questo file
└── pnpm-workspace.yaml
```

---

## Schema Database (Prisma) — Modelli Core

```prisma
model Tenant {
  id           String    @id @default(cuid())
  name         String
  slug         String    @unique
  plan         Plan      @default(FREE)
  logoUrl      String?
  primaryColor String    @default('#6366F1')
  users        User[]
  clients      Client[]
  projects     Project[]
  createdAt    DateTime  @default(now())
}

model User {
  id           String   @id @default(cuid())
  tenantId     String
  tenant       Tenant   @relation(fields: [tenantId], references: [id])
  email        String   @unique
  name         String
  role         Role     @default(OWNER)
  passwordHash String?
  createdAt    DateTime @default(now())
}

model Client {
  id             String                @id @default(cuid())
  tenantId       String
  name           String
  email          String
  company        String?
  vatNumber      String?
  address        String?
  phone          String?
  projects       Project[]
  invoices       Invoice[]
  contracts      Contract[]
  documents      Document[]
  portalSessions ClientPortalSession[]
}

model Project {
  id          String        @id @default(cuid())
  tenantId    String
  clientId    String
  name        String
  status      ProjectStatus @default(ACTIVE)
  hourlyRate  Decimal?
  budget      Decimal?
  startDate   DateTime?
  endDate     DateTime?
  timeEntries TimeEntry[]
  tasks       Task[]
}

model Invoice {
  id        String        @id @default(cuid())
  tenantId  String
  clientId  String
  number    String        @unique
  status    InvoiceStatus @default(DRAFT)
  issueDate DateTime
  dueDate   DateTime
  subtotal  Decimal
  taxRate   Decimal       @default(0)
  taxAmount Decimal
  total     Decimal
  currency  String        @default('CHF')
  notes     String?
  pdfUrl    String?
  items     InvoiceItem[]
}

model Contract {
  id        String         @id @default(cuid())
  tenantId  String
  clientId  String
  projectId String?
  title     String
  status    ContractStatus @default(DRAFT)
  pdfUrl    String?
  signedAt  DateTime?
  content   Json
}

model TimeEntry {
  id          String   @id @default(cuid())
  tenantId    String
  projectId   String
  userId      String
  description String?
  date        DateTime
  hours       Decimal
  billable    Boolean  @default(true)
}

model MagicLinkToken {
  id        String    @id @default(cuid())
  clientId  String
  tenantId  String
  token     String    @unique
  expiresAt DateTime
  usedAt    DateTime?
  createdAt DateTime  @default(now())
}

enum Plan          { FREE PRO AGENCY }
enum Role          { OWNER MEMBER }
enum ProjectStatus { ACTIVE PAUSED COMPLETED ARCHIVED }
enum InvoiceStatus { DRAFT SENT PARTIALLY_PAID PAID OVERDUE CANCELLED }
enum ContractStatus { DRAFT SENT SIGNED EXPIRED }
```

---

## Multi-Tenancy

- Ogni freelancer è un **Tenant** con il suo workspace isolato
- Ogni entità ha un campo `tenantId` per isolare i dati
- Il `TenantGuard` in NestJS filtra automaticamente tutte le query per tenant
- JWT payload include: `sub` (userId), `tenantId`, `email`, `role`

---

## Obiettivo Attuale — Solo Backend

Per ora il focus è **esclusivamente sul backend NestJS**. Il frontend verrà dopo.

### Ordine di costruzione consigliato (da seguire in sequenza):

1. **Setup monorepo** — pnpm workspaces, struttura cartelle, configurazione base
2. **NestJS base** — `apps/api` con modulo App, configurazione, Prisma module
3. **Auth module** — registrazione, login, JWT access + refresh token
4. **Tenant module** — creazione workspace, impostazioni
5. **Clients module** — CRUD completo con guard multi-tenant
6. **Projects module** — CRUD + relazione con client
7. **Time entries module** — log ore, calcoli, report
8. **Invoices module** — CRUD + generazione PDF + invio email
9. **Contracts module** — CRUD + generazione PDF
10. **Documents module** — upload MinIO, visibilità, download URL firmato
11. **Portal module** — magic link, endpoint pubblici per clienti

---

## Modalità Insegnante

Claude deve seguire questo approccio durante lo sviluppo:

- **Spiegare PRIMA di scrivere** — prima il concetto NestJS, poi il codice
- **Fare domande** se qualcosa non è chiaro prima di procedere
- **Un passo alla volta** — non saltare fasi, non anticipare moduli non ancora necessari
- **Confrontare con Next.js** — quando utile, spiegare come lo stesso concetto funziona diversamente in NestJS vs Next.js (framework che già conosco)
- **Spiegare il perché** di ogni scelta architetturale, non solo il come

---

## Come Iniziare una Nuova Sessione

Incolla questo prompt all'inizio di ogni sessione Claude Code:

```
Leggi il file CONTEXT.md nella root del progetto.
Siamo al punto [X della roadmap / descrivi dove siamo].
Comportati da insegnante: spiega prima i concetti, poi scriviamo il codice insieme.
```

---

*Ultimo aggiornamento: Febbraio 2025*
