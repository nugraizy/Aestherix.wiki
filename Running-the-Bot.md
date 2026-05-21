# Running the Bot

## All-in-One

Bot + embedded dashboard in a single process:

```sh
node . <session_name> [--flags]
```

Example:

```sh
node . mybot --watch --pair-mode --cool-down --multi-cmd
```

The dashboard starts automatically on `DASHBOARD_PORT` (default 4000).

## Bot Only

```sh
npm run start:bot
```

Set `DASHBOARD_EMBEDDED=0` in `.env` to disable the embedded dashboard.

## Dashboard Only

```sh
npm run start:dashboard
```

Runs the dashboard server without the bot. Communicates with the bot via the bridge on port 4010.

## PM2 Split Mode

Run bot and dashboard as separate PM2 processes:

```sh
npm run pm2:split
```

This uses `ecosystem.config.cjs`:
- `aestherix-bot` — bot with `DASHBOARD_EMBEDDED=0`
- `aestherix-dashboard` — standalone dashboard connecting to bot via bridge

### PM2 Commands

```sh
npm run pm2:split:logs    # tail logs for both
npm run pm2:split:stop    # stop both
```

## Development Mode

```sh
node . mybot --watch --pair-mode --cool-down
```

The `--watch` flag hot-reloads changed command files without restarting the socket connection.

For dashboard frontend development with HMR:

```sh
npm run dashboard:dev
```

Vite dev server on port 5173, proxies `/api` and `/socket.io` to port 4000.

## Boot Sequence

1. Load env, check internet, print banner
2. Initialize dashboard monitor
3. Resolve session name from CLI or `settings.json`
4. Create Store (Baileys persistent store)
5. `boot()` orchestrates:
   - Auth (Prisma-backed credentials)
   - ClientSocket (connect to WhatsApp)
   - Handle pairing if `--pairMode`
   - Manager registers the instance
   - MqttBridge, WebhookServer
   - CommandLoader + Router
   - EventHandler binds all Baileys events
6. On `connected`:
   - Start embedded dashboard (if enabled)
   - Start profile picture service
   - Start dashboard bridge
   - Load commands, sync prefix

## Recommended Flag Combinations

| Use Case | Flags |
|----------|-------|
| Development | `--watch --pair-mode --cool-down` |
| Production | `--cool-down --limit-reset --multi-cmd --offline` |
| Read-only monitor | `--read-only --auto-read` |
| Self-use only | `--self-mode --no-limit` |
