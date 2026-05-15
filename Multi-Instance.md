# Multi-Instance

Aestherix supports running multiple WhatsApp bot sessions from a single process. The primary bot can spawn sub-bots, each with their own session, prefix, and flags.

---

## How It Works

The `Manager` class (`src/core/manager.js`) holds all `ClientSocket` instances. Each sub-bot:

- Has its own WhatsApp session (separate credentials)
- Can have different prefix and flags
- Shares the same database (scoped by `sessionName`)
- Is managed by the primary bot's owner

Sub-bots are persisted in the `BotInstance` database table and auto-start on boot.

---

## Commands

### Add a Sub-Bot

```
!addbot <session_name> [--pair-number 628xxx] [--prefix !] [--flags]
```

**Examples:**

```
!addbot shop-bot --pair-number 628123456789 --prefix #
!addbot helper --pair-number 628987654321 --cool-down --self-mode
!addbot secondary --pair-number 628111222333 --prefix "!,." --watch
```

The sub-bot will pair using the provided number and connect with the specified flags.

### Remove a Sub-Bot

```
!removebot <session_name> [--purge]
```

- Without `--purge`: disconnects the bot but keeps credentials in the database
- With `--purge`: disconnects AND deletes all session data from the database

### List Active Bots

```
!listbots
```

Shows all running bot instances with their connection status.

---

## Sub-Bot Flags

Sub-bots accept the same flags as the primary bot:

```
!addbot mybot2 --pair-number 628xxx --cool-down --limit-reset --no-logs --prefix "!"
```

See [[Running the Bot]] for the full flag reference.

---

## Auto-Start on Boot

When the primary bot starts, it reads the `BotInstance` table and automatically spawns all sub-bots that have `isActive: true`. This means:

1. You add a bot with `!addbot`
2. It's saved to the database
3. Next time the primary bot restarts, the sub-bot auto-connects

---

## Sub-Bot Blocking

The `Router` class handles sub-bot command permissions:

- Sub-bots can be blocked from certain commands
- The primary bot's owner controls which commands sub-bots can access
- `router.isBlocked(command)` checks permissions before execution

---

## Architecture

```
Primary Bot (node . main-session)
├── Manager
│   ├── main-session (ClientSocket) — primary
│   ├── shop-bot (ClientSocket) — sub-bot
│   └── helper (ClientSocket) — sub-bot
└── Shared Resources
    ├── Database (Prisma)
    ├── Dashboard
    └── Command Registry
```

Each sub-bot has:
- Its own `ClientSocket` (WebSocket connection to WhatsApp)
- Its own `Auth` instance (credentials scoped by session name)
- Its own `EventHandler` and `Router`
- Access to the shared command registry

---

## Database Scoping

Multi-instance data isolation:

| Data | Scoping |
|------|---------|
| Session credentials | Per-bot (`sessionId` prefix) |
| User limits | Per-bot (`sessionName` field) |
| Contacts | Per-bot (`sessionName` field) |
| Group settings | Per-bot (`sessionName` field) |
| Dashboard KV | Per-bot (`sessionName` field) |
| Banned users | Shared (global bans) |
| Command usage | Shared |
| Bot instances | Shared |

---

## Limits

- There's no hard limit on sub-bot count, but each consumes a WebSocket connection and memory
- Each sub-bot needs its own WhatsApp number
- All sub-bots share the same Node.js process (single event loop)
- For heavy workloads, consider running separate processes with PM2 instead
