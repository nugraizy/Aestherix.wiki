# Configuration

## settings.json

Located at `src/helper/config/settings.json`. Core bot configuration:

| Field | Type | Description |
|-------|------|-------------|
| `owner_number` | string | Primary owner phone number (E.164 without +) |
| `team_number` | string[] | Additional owner numbers |
| `main_session` | string | Default session name when none provided via CLI |
| `maintenance` | boolean | Maintenance mode toggle |
| `max_group` | number | Maximum groups the bot can join |
| `min_members` | number | Minimum group members to stay |
| `limit` | number | Default command limit per user |
| `packname` | string | Sticker pack name |
| `author` | string | Sticker author name |
| `logger_theme` | string | Terminal color theme (`dracula`, `catppuccin`, `cyberpunk`, `synthwave`) |
| `prefix.pref` | string | Default prefix character |
| `prefix.multi` | boolean | Enable multi-character prefix |
| `prefix.nopref` | boolean | No-prefix mode (all text triggers commands) |

## Environment Variables

| Variable | Required | Description |
|----------|----------|-------------|
| `DATABASE_PROVIDER` | ✓ | `postgresql`, `mysql`, `sqlite`, or `mongodb` |
| `DATABASE_URL` | ✓ | Connection string for your database |
| `DASHBOARD_PORT` | | Dashboard server port (default: 4000) |
| `DASHBOARD_BRIDGE_PORT` | | Bot-dashboard bridge port (default: 4010) |
| `DASHBOARD_BRIDGE_TOKEN` | ✓ | Shared secret between bot and dashboard |
| `DASHBOARD_EMBEDDED` | | `1` = embedded (default), `0` = standalone |
| `INSTAGRAM_USERNAME` | | Instagram session username |
| `INSTAGRAM_PASSWORD` | | Instagram session password |
| `PAIR_NUMBER` | | Phone number for pairing mode |
| `GITHUB_AUTH_TOKEN` | | GitHub token for changelog/contributors |

## CLI Flags

| Flag | Short | Description |
|------|-------|-------------|
| `--prefix` | `-p` | Custom prefix(es), comma-separated |
| `--readOnly` | `-y` | Ignore all commands, read chat only |
| `--autoRead` | `-r` | Auto-read every incoming message |
| `--restrict` | `-e` | Ignore moderator commands |
| `--selfMode` | `-s` | Only owner and bot can use commands |
| `--debugMode` | `-g` | Show full message metadata in logs |
| `--multiCmd` | `-m` | Enable multi-cmd with `&&` separator |
| `--watch` | `-w` | Watch files and hot-reload on change |
| `--coolDown` | `-c` | Enable command cooldowns |
| `--ai` | `-i` | Handle messages with AI |
| `--limitReset` | `-l` | Auto-reset user limits |
| `--resetOnStart` | `-x` | Reset DB connections on start |
| `--noLimit` | `-u` | Disable command limits |
| `--pairMode` | `-z` | Pair number with code |
| `--pairNumber` | `-j` | Use specific number for pairing |
| `--story` | `-q` | Auto-download stories |
| `--offline` | `-f` | Set presence to offline |
| `--noCall` | `-d` | Reject incoming calls |
| `--printSelf` | `-v` | Print host's own messages |
| `--pipe` | | Enable command piping with `\|` |
| `--spin` | | Enable loading spinners |
| `--rainbow` | `-b` | Rainbow-colored logs |
| `--trace` | `-t` | Show errors |
| `--onlyLogs` | `-o` | Show logs only, ignore messages |
| `--noLogs` | `-n` | Suppress logs, still respond |

## Prefix Resolution Order

1. `--prefix` flag + `settings.prefix.multi: true` → combined
2. `--prefix` flag + `settings.prefix.multi: false` → CLI only
3. No flag + `settings.prefix.multi: true` → multi-char set
4. No flag + `settings.prefix.nopref: true` → no prefix
5. No flag + both false → uses `settings.prefix.pref` (default `.`)
