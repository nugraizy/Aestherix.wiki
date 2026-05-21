# Dashboard

Real-time control panel for the bot. Built with Svelte 5 + Vite (frontend) and Express + Socket.IO (backend).

**Live demo:** [aestherix.dev](https://aestherix.dev/)

## Features

- Toggle CLI flags and commands at runtime
- Configure prefix mode with custom characters
- Live status, CPU/memory metrics, log streaming
- Audit trail of all admin actions
- File editor with CodeMirror 6 (syntax highlighting, diff panel, Ctrl+F search)
- Profile picture album with color palette extraction
- Group management (participants, settings)
- Message log viewer
- Broadcast system
- User management (limits, premium, ban, block)

## Authentication

### Owner Login
1. Enter your phone number on the login page
2. A WhatsApp confirmation button is sent to your number
3. Tap "Confirm" on WhatsApp
4. Session cookie is set (persisted in DB)

### Viewer Login
- No phone required — read-only access to status, logs, and albums

### Roles
| Role | Access |
|------|--------|
| `superOwner` | Full access + env, sessions, broadcast, purge |
| `owner` | Full access to commands, flags, users, groups |
| `groupAdmin` | Manage groups they admin |
| `viewer` | Read-only (status, logs, albums) |

## Architecture

```
Browser (Svelte 5)
    ↕ Socket.IO + REST
Dashboard Server (Express, port 4000)
    ↕ HTTP bridge (port 4010)
Bot Process (Baileys + WhatsApp)
```

### Embedded Mode (default)
Bot and dashboard run in the same process. Dashboard starts after WhatsApp connects.

### Split Mode (PM2)
Separate processes. Dashboard communicates with bot via authenticated HTTP bridge on port 4010.

## REST API

All endpoints under `/api/dashboard/`:

| Endpoint | Auth | Description |
|----------|------|-------------|
| `GET /prefix` | Dashboard | Current prefix config |
| `POST /prefix` | Owner | Update prefix |
| `GET /flags` | Dashboard | List boolean flags |
| `POST /flags/:name` | Owner | Toggle a flag |
| `GET /commands` | Dashboard | List commands with usage |
| `POST /commands/:name` | Owner | Enable/disable command |
| `GET /users` | Dashboard | List users |
| `GET /groups` | Dashboard | List groups |
| `GET /groups/:id/info` | Dashboard | Group participants |
| `GET /messages` | Owner | Message logs |
| `GET /audit` | Dashboard | Audit log |
| `POST /bot/restart` | Owner | Restart bot |
| `GET /editor/tree` | Owner | File tree |
| `GET /editor/file` | Owner | Read file |
| `POST /editor/file` | Owner | Save file |
| `POST /editor/format` | Owner | Format with Prettier |

## Socket.IO Events

| Event | Direction | Description |
|-------|-----------|-------------|
| `dashboard:status` | Server → Client | Bot status, metrics (every 1s) |
| `dashboard:logs` | Server → Client | Log entries (every 1.2s) |
| `dashboard:commands` | Server → Client | Command list updates |
| `dashboard:flags` | Server → Client | Flag state updates |
| `dashboard:users` | Server → Client | User list updates |
| `dashboard:audit` | Server → Client | New audit entries |
| `dashboard:profile-pictures` | Server → Client | Latest profile picture |

## Building the Frontend

```sh
npm run dashboard:install   # install client deps (first time)
npm run dashboard:build     # production build → dashboard/client/dist/
npm run dashboard:dev       # Vite dev server with HMR
```

The built `dist/` is served by the Express server at `/dashboard`.
