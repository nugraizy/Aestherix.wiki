# Database

Aestherix uses [Prisma](https://www.prisma.io/) as its ORM with support for four database providers.

---

## Setup

### 1. Set environment variables

In your `.env` file:

```sh
DATABASE_PROVIDER="postgresql"
DATABASE_URL="postgresql://user:password@host:5432/dbname"
```

### 2. Generate Prisma client & push schema

**SQL providers (PostgreSQL, MySQL, SQLite):**

```sh
npm run db:generate
npm run db:push
```

**MongoDB:**

```sh
npm run db:generate:mongo
npm run db:push:mongo
```

---

## Supported Providers

| Provider | `DATABASE_PROVIDER` | `DATABASE_URL` example |
|----------|---------------------|------------------------|
| PostgreSQL / Supabase / Neon | `postgresql` | `postgresql://user:pass@host:5432/db` |
| MySQL / MariaDB | `mysql` | `mysql://user:pass@host:3306/db` |
| SQLite (local dev) | `sqlite` | `file:./databases/local.db` |
| MongoDB Atlas | `mongodb` | `mongodb+srv://user:pass@cluster.mongodb.net/db` |

### Provider Notes

- **SQLite** — Best for local development. No server needed, stores in a file.
- **PostgreSQL** — Recommended for production. Works with Supabase, Neon, Railway, etc.
- **MySQL** — The `session` field on the Session model can exceed `varchar(191)`. If you see truncation errors, `ALTER TABLE` the column to `TEXT` after running migrations.
- **MongoDB** — `prisma migrate` is NOT supported. Always use `prisma db push` instead.

---

## Schemas

Aestherix maintains two separate Prisma schemas:

| File | Provider |
|------|----------|
| `prisma/schema.prisma` | SQL (PostgreSQL, MySQL, SQLite) |
| `prisma/schema.mongodb.prisma` | MongoDB |

---

## Database Models

| Model | Purpose | Scope |
|-------|---------|-------|
| `Session` | Baileys signal-key state and credentials | Per-bot (by sessionId prefix) |
| `BaileysStore` | Persisted in-memory store snapshot | Per-bot |
| `UserLimit` | Per-user command limit and role (`FREE`, `PREMIUM`, `OWNER`) | Per-bot (`sessionName`) |
| `BannedUser` | Globally banned WhatsApp JIDs | Shared |
| `Contact` | WhatsApp contact name cache | Per-bot (`sessionName`) |
| `SettingsManager` | Per-group settings (welcome, anti-link, etc.) | Per-bot (`sessionName`) |
| `CommandUsage` | Cumulative per-command invocation counter | Shared |
| `BotInstance` | Persisted sub-bot instances | Shared |
| `WerewolfSession` | Persisted werewolf game sessions | Shared (keyed by group) |
| `PinterestProfilePicture` | Profile picture history | Shared |

### Dashboard Models

| Model | Purpose |
|-------|---------|
| `DashboardSession` | Auth sessions (token/role/phone/expiry) |
| `DashboardAuditLog` | Admin action log |
| `DashboardBlocklist` | Blocked IPs/values |
| `DashboardOtp` | One-time passwords for owner login |
| `DashboardKV` | Key-value store (command states, flag states) |

---

## Database Commands

| Script | Description |
|--------|-------------|
| `npm run db:generate` | Generate Prisma client (SQL) |
| `npm run db:push` | Push schema to database (SQL) |
| `npm run db:migrate` | Create migration (SQL, dev) |
| `npm run db:migrate:deploy` | Apply pending migrations (production) |
| `npm run db:reset` | Drop and re-create all tables |
| `npm run db:studio` | Open Prisma Studio (visual browser) |
| `npm run db:generate:mongo` | Generate Prisma client (MongoDB) |
| `npm run db:push:mongo` | Push schema (MongoDB) |

---

## User Roles

The `UserLimit` model tracks per-user roles:

| Role | Description |
|------|-------------|
| `FREE` | Default role, subject to command limits |
| `PREMIUM` | Bypasses limit restrictions, access to premium commands |
| `OWNER` | Full access, set via `owner_number` / `team_number` |

Roles are managed via the `!premium` owner command or the dashboard.

---

## Scoping

Models are scoped to prevent data collision in multi-instance setups:

- **Per-bot** models include a `sessionName` field — each bot instance only sees its own data
- **Shared** models are accessible across all instances (bans, command usage, bot instances)

---

## Backup & Migration

### Development workflow

```sh
# Make schema changes in prisma/schema.prisma
# Then create a migration:
npm run db:migrate

# This creates a migration file in prisma/migrations/
```

### Production deployment

```sh
# Apply pending migrations without prompts:
npm run db:migrate:deploy
```

### Reset (destructive)

```sh
# Drops all tables and re-creates from schema:
npm run db:reset
```

> ⚠️ `db:reset` destroys all data. Use only in development.

---

## Prisma Studio

Visual database browser — useful for inspecting data without SQL:

```sh
npm run db:studio
```

Opens at `http://localhost:5555` by default.
