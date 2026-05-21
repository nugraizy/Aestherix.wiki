# Database

Aestherix uses **Prisma** ORM with automatic schema selection based on `DATABASE_PROVIDER`.

## Setup

```env
DATABASE_PROVIDER=postgresql
DATABASE_URL=postgresql://user:pass@host:5432/db
```

```sh
npm run db:generate    # generate Prisma client
npm run db:push        # push schema to database
```

## Providers

| Provider | `DATABASE_PROVIDER` | `DATABASE_URL` example |
|----------|---------------------|------------------------|
| PostgreSQL / Supabase / Neon | `postgresql` | `postgresql://user:pass@host:5432/db` |
| MySQL / MariaDB | `mysql` | `mysql://user:pass@host:3306/db` |
| SQLite (local dev) | `sqlite` | `file:./databases/local.db` |
| MongoDB Atlas | `mongodb` | `mongodb+srv://user:pass@cluster.mongodb.net/db` |

## Schema Auto-Selection

`prisma.config.js` reads `DATABASE_PROVIDER` and routes to:
- `prisma/schema.prisma` — for SQL providers
- `prisma/schema.mongodb.prisma` — for MongoDB

No manual schema switching needed.

## Models

| Model | Purpose | Scoped |
|-------|---------|--------|
| `Session` | Baileys signal-key state and credentials | Per-bot (sessionId prefix) |
| `BaileysStore` | Persisted in-memory store snapshot | Per-bot |
| `UserLimit` | Per-user command limit and role (`FREE`, `PREMIUM`, `OWNER`) | Per-bot (`sessionName`) |
| `BannedUser` | Globally banned WhatsApp JIDs | Shared |
| `Contact` | WhatsApp contact name cache | Per-bot (`sessionName`) |
| `SettingsManager` | Per-group settings (welcome, anti-link, etc.) | Per-bot (`sessionName`) |
| `CommandUsage` | Cumulative per-command invocation counter | Shared |
| `BotInstance` | Persisted sub-bot instances | Shared |
| `WerewolfSession` | Persisted werewolf game sessions | Shared |
| `PinterestProfilePicture` | Profile picture history | Shared |
| `DashboardSession` | Dashboard auth sessions | Shared |
| `DashboardAuditLog` | Admin action audit trail | Shared |
| `DashboardBlocklist` | Blocked IPs/values | Shared |
| `DashboardOtp` | One-time passwords for owner login | Shared |
| `DashboardKV` | Key-value store (dashboard state) | Per-bot (`sessionName`) |

## Commands

| Script | Description |
|--------|-------------|
| `npm run db:generate` | Generate Prisma client |
| `npm run db:push` | Push schema (no migration history) |
| `npm run db:migrate` | Create migration (SQL only) |
| `npm run db:migrate:deploy` | Apply pending migrations (production) |
| `npm run db:reset` | Drop and re-create all tables |
| `npm run db:studio` | Open Prisma Studio (visual browser) |

## Notes

- **MongoDB:** `prisma migrate` is not supported. Always use `db push`.
- **MySQL:** The `session` field may exceed `varchar(191)`. ALTER to TEXT if you see truncation errors.
- **SQLite:** Good for local development. File stored at the path in `DATABASE_URL`.
- **Scoped models** use `sessionName` to isolate data between bot instances.
