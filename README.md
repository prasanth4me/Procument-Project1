# ProcureLink ERP

Enterprise material and purchase request management for a multi-company holding organization with RBAC, configurable workflows, Oracle ERP integration, upload center, audit logging and analytics.

## Stack

- Frontend: Next.js 15, TypeScript, TailwindCSS, ShadCN-style components, TanStack Query, Zustand, React Hook Form, Zod, Framer Motion, Recharts
- Backend: NestJS, REST, JWT auth, RBAC guards, Swagger
- Database: PostgreSQL with Prisma ORM
- Deployment: Docker Compose

## Structure

```text
apps/
  api/        NestJS API modules
  web/        Next.js App Router frontend
packages/
  shared/     shared roles, permissions and contracts
prisma/
  schema.prisma
  seed.ts
docs/
  api-examples.http
  architecture.md
docker/
  api.Dockerfile
  web.Dockerfile
```

## Setup

1. Copy `.env.example` to `.env` and update secrets.
2. Install dependencies:

```bash
npm install
```

3. Start PostgreSQL:

```bash
docker compose up postgres
```

4. Apply Prisma schema and seed demo data:

```bash
npm run prisma:migrate
npm run prisma:seed
```

5. Run both apps:

```bash
npm run dev
```

Frontend: `http://localhost:3000`

API: `http://localhost:4000/api`

Swagger: `http://localhost:4000/api/docs`

Demo login:

```text
admin@alhattab.example
ProcureLink@2026
```

## Docker

```bash
cp .env.example .env
docker compose up --build
```

## Implementation Notes

- Workflows are stored in PostgreSQL and matched dynamically by request context.
- RBAC uses roles, permissions and company scope.
- Audit logs are append-only application events.
- File uploads are stored behind a local abstraction ready for S3 replacement.
- Oracle integration is queue/log based, with retry metadata and local approval fallback for non-integrated companies.

