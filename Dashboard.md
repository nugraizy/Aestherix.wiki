# Dashboard

Aestherix includes a real-time web dashboard for monitoring and controlling the bot without touching the terminal.

**Live demo:** [aestherix.dev](https://aestherix.dev/)

---

## Setup

The dashboard runs on `DASHBOARD_PORT` (default `4000`). No extra setup needed — it's embedded in the bot process by default.

### Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `DASHBOARD_PORT` | `4000` | Dashboard HTTP port |
| `DASHBOARD_EMBEDDED` | `1` | `0` to disable embedded mode |
| `DASHBOARD_BRIDGE_PORT` | `4010` | Bridge port for standalone mode |

### Running

| Mode | Command | Description |
|------|---------|-------------|
| Embedded | `node . mybot` | Dashboard runs inside the bot process |
| Standalone | `npm run start:dashboard` | Dashboard only, connects to bot via bridge |
| PM2 Split | `npm run pm2:split` | Both as separate PM2 processes |

When running embedded, the bot exposes an internal bridge on port `4010` so a standalone dashboard process can communicate with the live bot.

---

## Panels

### Controls

- Toggle boolean CLI flags at runtime (e.g. `--cool-down`, `--self-mode`, `--ai`)
- Enable/disable individual commands without restarting
- Changes persist to the database via `DashboardKV`

### Status

- Connection state (connected, connecting, disconnected)
- Memory and CPU usage
- Uptime and message rate
- Real-time charts via Socket.IO

### Audit

- Log of all admin actions performed via the dashboard
- Who did what, when
- Stored in `DashboardAuditLog` table

### Logs

- Live stream of bot logs
- Filterable by level
- Up to 500 entries in memory buffer

### Settings

- **Prefix configuration** — switch between single, multi, or no-prefix mode
- Custom prefix characters
- Polling intervals and chart history
- Changes persist to `settings.json`

---

## Authentication

### Owner Login

1. Click "Login" on the dashboard
2. An OTP is sent to the owner's WhatsApp number
3. Enter the OTP to authenticate
4. Session cookie is issued for subsequent requests

### Admin Sessions

- After owner login, a `DashboardSession` record is created
- Session cookies gate admin-level endpoints
- Sessions have configurable expiry

### Security

- OTPs are stored in `DashboardOtp` table with expiry
- Failed attempts are tracked in `DashboardBlocklist`
- All actions are logged in the audit trail

---

## REST API

All endpoints are under `/api/dashboard/`.

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| `GET` | `/prefix` | Dashboard | Get current prefix config |
| `POST` | `/prefix` | Owner | Update prefix (persists to settings.json) |
| `GET` | `/flags` | Dashboard | List all boolean flags and states |
| `POST` | `/flags/:name` | Owner | Toggle a boolean flag |
| `GET` | `/commands` | Dashboard | List all commands with usage counts |
| `POST` | `/commands/:name` | Owner | Enable/disable a command |
| `GET` | `/users` | Dashboard | List users with limits and roles |
| `POST` | `/users/:jid/limit` | Owner | Set user command limit |
| `POST` | `/bot/restart` | Owner | Restart the bot |
| `GET` | `/audit` | Dashboard | Audit log entries |

---

## Socket.IO Rooms

Real-time updates are delivered via Socket.IO rooms:

| Room | Data |
|------|------|
| `dashboard:status` | Connection state, uptime, memory, CPU |
| `dashboard:commands` | Command list with enable/disable state |
| `dashboard:users` | User list with limits and roles |
| `dashboard:logs` | Live log stream |
| `dashboard:confirmation:*` | Confirmation bridge for owner actions |

---

## Dashboard Monitor

The dashboard monitor (`src/core/dashboard/monitor.js`) handles state persistence:

- **`applyPersistedFlags()`** — On startup, loads saved flag states from DB. CLI flags take priority; DB values fill in the rest.
- **`setDashboardCommandState()`** — Enable/disable commands, persisted to `DashboardKV`.
- **`setDashboardFlagState()`** — Toggle flags, persisted to `DashboardKV`.
- **`pushDashboardLog()`** — Adds entries to the in-memory log buffer (max 500).

---

## Frontend

The dashboard frontend lives in `public/dashboard/` and is served statically:

| File | Purpose |
|------|---------|
| `index.html` | Main UI |
| `app.js` | Frontend logic (polling, Socket.IO, rendering) |
| `styles.css` | All styling |
| `app/state.js` | Reactive state management |
| `app/dom.js` | Cached DOM references |
| `app/constants.js` | Storage keys, routes |
| `app/formatters.js` | Text rendering utilities |
