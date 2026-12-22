# Project: nextjs-dashboard

## Tech Stack

| Category   | Technology                             |
| ---------- | -------------------------------------- |
| Framework  | Next.js 16.1.4 (App Router, Turbopack) |
| UI         | React 19.2.3                           |
| Language   | TypeScript 5.9.3                       |
| Styling    | Tailwind CSS 4.1.18                    |
| Database   | PostgreSQL + Drizzle ORM               |
| Auth       | NextAuth 5.0.0-beta.30                 |
| Validation | Zod 4.3.5                              |

## Project Structure

```
app/
├── dashboard/           # Dashboard routes (protected)
│   ├── (overview)/      # Dashboard home with route group
│   ├── customers/       # Customer management
│   └── invoices/        # Invoice CRUD
├── lib/
│   ├── actions.ts       # Server Actions (Drizzle mutations)
│   └── data.ts          # Data fetching (Drizzle queries)
├── ui/                  # UI components
└── layout.tsx           # Root layout

db/
├── index.ts             # Drizzle client export
├── schema.ts            # Table definitions
└── seed.ts              # Seed script

```

## Local Development

```bash
# Start PostgreSQL
docker compose up -d

# Seed database
pnpm db:seed

# Start dev server
pnpm dev
```

**Database:** `postgres://dashboard:dashboard123@localhost:54320/dashboard`

## Commands

| Command          | Description            |
| ---------------- | ---------------------- |
| `pnpm dev`       | Dev server (Turbopack) |
| `pnpm build`     | Production build       |
| `pnpm typecheck` | TypeScript check       |
| `pnpm lint`      | ESLint                 |
| `pnpm db:seed`   | Seed database          |
| `pnpm db:push`   | Push schema to DB      |
| `pnpm db:studio` | Drizzle Studio         |

## Test Account

- Email: `user@nextmail.com`
- Password: `123456`

## Database Schema

```typescript
// db/schema.ts
users     { id, name, email, password }
customers { id, name, email, imageUrl }
invoices  { id, customerId, amount, status, date }
revenue   { month, revenue }
```

## Key Patterns

- **Server Actions**: `app/lib/actions.ts` - Form mutations with Zod validation
- **Data Layer**: `app/lib/data.ts` - All DB queries via Drizzle
- **Auth**: `auth.ts` + `proxy.ts` - NextAuth with credentials provider
