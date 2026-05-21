# Multi-Instance

Aestherix supports running multiple WhatsApp accounts from a single process via the Manager class.

## How It Works

- `Manager` holds all `ClientSocket` instances
- Each instance has its own session, auth, and store
- Sub-bots are persisted in the `BotInstance` database table
- On startup, persisted sub-bots are auto-spawned

## Adding a Sub-Bot

Use the `!addbot` command from the primary bot:

```
!addbot --pair-number 628123456789
```

This creates a new `ClientSocket`, pairs it, and saves it to the `BotInstance` table.

## Managing Sub-Bots

| Command | Description |
|---------|-------------|
| `!addbot` | Add and pair a new sub-bot |
| `!removebot <session>` | Remove a sub-bot |
| `!listbots` | List all active sub-bot instances |

## BotInstance Model

```prisma
model BotInstance {
  id          String   @id @default(cuid())
  sessionName String   @unique
  flags       Json
  role        String   @default("sub")
  pairNumber  String?
  isActive    Boolean  @default(true)
  createdAt   DateTime @default(now())
}
```

## Sub-Bot Blocking

The `Router` class controls which commands sub-bots can execute:
- `router.isBlocked(command)` checks if a command is restricted for sub-bots
- Owner-only and dangerous commands are blocked by default
- Configure via the dashboard or programmatically

## Database Scoping

Models with a `sessionName` field are scoped per-bot:
- `UserLimit` — each bot tracks its own user limits
- `Contact` — each bot has its own contact cache
- `SettingsManager` — group settings are per-bot
- `DashboardKV` — dashboard state is per-bot

Shared models (like `BannedUser`, `CommandUsage`) apply across all instances.

## Auto-Start on Boot

When the primary bot connects, `spawnPersistedSubBots()` queries the `BotInstance` table for all `isActive: true` entries and spawns them automatically.
