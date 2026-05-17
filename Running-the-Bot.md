# Running the Bot

## Basic Usage

```sh
node . <session_name> [--flags]
```

The session name identifies your WhatsApp connection. It's used as the database key for credentials, store, and settings. If omitted, it defaults to `main_session` from `settings.json`.

### First run (pairing)

```sh
node . mybot --pair-mode
```

The bot will display a pairing code in the terminal. Open WhatsApp > Linked Devices > Link a Device and enter the code.

To skip the interactive prompt and pair a specific number:

```sh
node . mybot --pair-mode --pair-number 628123456789
```

---

## Run Modes

### All-in-one (bot + embedded dashboard)

```sh
node . mybot --watch --cool-down
```

### Bot only (no dashboard)

```sh
npm run start:bot
```

### Dashboard only (no bot)

```sh
npm run start:dashboard
```

### PM2 split (recommended for production)

```sh
# Start both as separate PM2 processes
npm run pm2:split

# View logs
npm run pm2:split:logs

# Stop both
npm run pm2:split:stop
```

The PM2 config is in `ecosystem.config.cjs`.

---

## CLI Flags

Flags are kebab-case on the CLI. All are optional.

### Prefix & Mode

| Flag | Short | Description |
|------|-------|-------------|
| `--prefix <chars>` | `-p` | Custom prefix(es). Comma-separated enables multi mode |
| `--self-mode` | `-s` | Only owner and bot can use commands |
| `--read-only` | `-y` | Read chat only, ignore all commands |
| `--multi-cmd` | `-m` | Allow multiple commands per message with `&&` separator |

### Features

| Flag | Short | Description |
|------|-------|-------------|
| `--watch` | `-w` | Hot-reload command files on change |
| `--cool-down` | `-c` | Enforce command cooldowns |
| `--limit-reset` | `-l` | Auto-reset user limits at configured time |
| `--no-limit` | `-u` | Disable command limits globally |
| `--ai` | `-i` | Handle messages with AI |
| `--auto-read` | `-r` | Auto-read every incoming message |
| `--auto-correct` | | Auto-correct mistyped command names |
| `--pipe` | | Enable command piping with `\|` operator |
| `--story` | `-q` | Auto-download contact stories |
| `--offline` | `-f` | Set presence to offline |
| `--no-call` | `-d` | Reject incoming calls |

### Logging

| Flag | Short | Description |
|------|-------|-------------|
| `--debug-mode` | `-g` | Log full message metadata |
| `--trace` | `-t` | Show error stack traces |
| `--rainbow` | `-b` | Rainbow-colored logs |
| `--only-logs` | `-o` | Print logs only, don't respond |
| `--no-logs` | `-n` | Suppress logs, still respond |
| `--print-self` | `-v` | Print host's own messages |
| `--spin` | | Enable loading spinners |

### Connection

| Flag | Short | Description |
|------|-------|-------------|
| `--pair-mode` | `-z` | Pair via code instead of QR |
| `--pair-number <num>` | `-j` | Specific number for pairing |
| `--reset-on-start` | `-x` | Reset DB connections on startup |
| `--restrict` | `-e` | Ignore moderator commands |
| `--test` | | Test connection and exit |
| `--help` | `-h` | Show help and exit |

---

## Common Flag Combinations

### Development

```sh
node . dev --watch --cool-down --debug-mode --trace
```

### Production

```sh
node . production --cool-down --limit-reset --no-logs --offline --no-call
```

### Minimal (testing)

```sh
node . test --pair-mode --self-mode
```

### Multi-prefix with AI

```sh
node . mybot --prefix "!,.,#" --ai --cool-down --watch
```

---

## Session Names

- Session names are alphanumeric (avoid special characters)
- Each session gets its own auth credentials in the database
- The default session name comes from `settings.json` → `main_session`
- Multiple sessions can run simultaneously (see [[Multi-Instance]])

---

## Stopping the Bot

- **Terminal:** `Ctrl+C`
- **PM2:** `npm run pm2:split:stop` or `pm2 stop all`
- **Dashboard:** Use the restart button (owner auth required)

The bot handles graceful shutdown — it closes Socket.IO connections and HTTP servers before exiting.
