# Configuration

Aestherix is configured through two files: `.env` for secrets/infrastructure and `settings.json` for bot behavior.

---

## Environment Variables (`.env`)

Copy `example.env` to `.env` and fill in what you need. Only the database variables are strictly required.

### Database (required)

| Variable | Description |
|----------|-------------|
| `DATABASE_PROVIDER` | `postgresql` \| `mysql` \| `sqlite` \| `mongodb` |
| `DATABASE_URL` | Connection string for your chosen provider |

### Dashboard

| Variable | Default | Description |
|----------|---------|-------------|
| `DASHBOARD_PORT` | `4000` | HTTP port for the web dashboard |
| `DASHBOARD_EMBEDDED` | `1` | Set `0` to disable embedded dashboard (PM2 split mode) |
| `DASHBOARD_BRIDGE_PORT` | `4010` | Internal bridge port between bot and standalone dashboard |

### GitHub (webhook & auth)

| Variable | Description |
|----------|-------------|
| `GITHUB_CLIENT_ID` | OAuth app client ID |
| `GITHUB_SECRET` | OAuth app secret |
| `GITHUB_ACCESS` | Personal access token |
| `GITHUB_AUTH_TOKEN` | Auth token for API calls |
| `GITHUB_SECRET_WEBHOOK` | Webhook signature secret |

### Social Media & Messaging

| Variable | Description |
|----------|-------------|
| `TWITTER_COOKIE` | Twitter session cookie for downloads/lookups |
| `TWITTER_API_KEY` | Twitter API key |
| `TWITTER_API_KEY_SECRET` | Twitter API secret |
| `TWITTER_ACCESS_TOKEN` | Twitter access token |
| `TWITTER_GUEST_ACCESS_TOKEN` | Twitter guest token |
| `INSTAGRAM_SESI` | Instagram session ID |
| `INSTAGRAM_USERNAME` | Instagram username |
| `INSTAGRAM_PASSWORD` | Instagram password |
| `TELEGRAM_TOKEN` | Telegram bot token |
| `SPOTIFY_CLIENT_ID` | Spotify app client ID |
| `SPOTIFY_CLIENT_SECRET` | Spotify app secret |
| `SPOTIFY_REFRESH_TOKEN` | Spotify refresh token |
| `SPOTIFY_ACCESS_TOKEN` | Spotify access token |
| `SPOTIFY_DEVICE_ID` | Spotify device ID for playback |
| `PINTEREST_COOKIE` | Pinterest session cookie |
| `YOUTUBE_AUTH` | YouTube auth cookie |
| `MAL_ID` | MyAnimeList client ID |
| `MAL_SECRET` | MyAnimeList client secret |
| `MAL_REFRESH` | MyAnimeList refresh token |
| `MAL_ACCESS` | MyAnimeList access token |

### APIs & Services

| Variable | Description |
|----------|-------------|
| `OPENAI_KEY` | OpenAI API key (AI commands) |
| `WEATHER_KEY` | Weather API key |
| `ARQ_KEY` | ARQ API key |
| `RAPID_TOKEN` | RapidAPI token |
| `PEXEL_TOKEN` | Pexels API key |
| `FLICKR_KEY` | Flickr API key |
| `FLICKR_SECRET` | Flickr API secret |
| `REMOVEBG_KEY` | Remove.bg API key |
| `WEB_SCREENSHOT_KEY` | Web screenshot service key |
| `DEEP_KEY` | DeepL translation key |
| `UBERDUCK_BASIC` | Uberduck TTS auth |
| `ACR_HOST` | ACRCloud host (song identification) |

### Cookies & Sessions

| Variable | Description |
|----------|-------------|
| `BING_COOKIE` | Bing session cookie |
| `COOKIE_BRAINANS_COM` | Brainans session cookie |
| `COOKIE_TIKTOK_COM` | TikTok session cookie |

### Messaging Infrastructure

| Variable | Description |
|----------|-------------|
| `MQTT_URL` | MQTT broker URL |
| `MQTT_SPOTIFY_BIO` | MQTT topic for Spotify bio updates |
| `MQTT_SPOTIFY_PLAYBACK` | MQTT topic for Spotify playback |
| `MQTT_FREEGAME` | MQTT topic for free game notifications |

> **Tip:** The bot boots fine with most variables empty. Features that need a missing credential will simply fail gracefully when invoked.

---

## Bot Settings (`src/helper/config/settings.json`)

This file controls runtime behavior. It can be edited manually or via the [[Dashboard]].

### Full Reference

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `main_host_number` | string | — | Primary host WhatsApp number (digits only) |
| `backups_host_numbers` | string[] | `[]` | Secondary numbers allowed to pair |
| `owner_number` | string | — | Owner JID (e.g. `628xxx@s.whatsapp.net`) |
| `team_number` | string[] | `[]` | Extra JIDs treated as owners |
| `state` | string | `"public"` | `"public"` or `"private"` (blocks non-owner usage) |
| `maintenance` | boolean | `false` | Reply with maintenance notice instead of running commands |
| `main_session` | string | `"Session-debug"` | Default session name when none passed on CLI |
| `max_group` | number | `20` | Max groups the bot will join |
| `min_members` | number | `20` | Minimum group members for moderation features |
| `limit` | number | `30` | Default per-user command limit per reset window |
| `reset_time.minute` | string | `"6"` | Minute when daily limits reset |
| `reset_time.hour` | string | `"00"` | Hour (24h) when daily limits reset |
| `tebak_gambar.expired_time` | number | `20` | Seconds before a Tebak Gambar round expires |
| `prefix.multi` | boolean | `true` | Enable multi-prefix matching |
| `prefix.nopref` | boolean | `false` | Treat every message as a command |
| `prefix.pref` | string | `"."` | Base prefix character |
| `prefix.customPrefixes` | string[] | `[]` | Extra prefix characters for multi mode |
| `debugger` | boolean | `false` | Verbose internal logs |
| `logger_theme` | string | `"catppuccin"` | Log theme: `dracula`, `synthwave`, `cyberpunk2077`, `catppuccin` |
| `delay` | number | `2` | Seconds between outgoing messages |
| `best_time` | number | `1.638` | Best connection time (auto-updated) |

### Example

```json
{
  "main_host_number": "628123456789",
  "owner_number": "628123456789@s.whatsapp.net",
  "team_number": [],
  "state": "public",
  "main_session": "mybot",
  "limit": 50,
  "prefix": {
    "multi": true,
    "nopref": false,
    "pref": "!",
    "customPrefixes": [".", "#"]
  },
  "logger_theme": "dracula"
}
```

---

## Prefix Modes

| Mode | Triggers on | Example |
|------|-------------|---------|
| **Single** | Message starts with `prefix.pref` | `.ping` |
| **Multi** | Starts with `pref` or any `customPrefixes` char | `!ping`, `.ping`, `#ping` |
| **No prefix** | Every message is evaluated | `ping` |

### Priority order

1. `--prefix` CLI flag overrides everything (comma-separated = multi mode)
2. `prefix.multi: true` → multi mode
3. `prefix.nopref: true` → no-prefix mode
4. Neither → single mode using `prefix.pref`

> If both `multi` and `nopref` are `true`, the bot logs a warning and falls back to multi.

The prefix can also be changed live from the [[Dashboard]] under Settings > Prefix.
