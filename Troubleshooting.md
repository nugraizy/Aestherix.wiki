# Troubleshooting

Common issues and their solutions.

---

## Installation Issues

### `npm install` fails with native module errors

**Symptoms:** Errors mentioning `canvas`, `sharp`, `node-gyp`, or compilation failures.

**Fix:**
- Ensure you have build tools installed (see [[Installation]])
- On Windows: install Visual Studio Build Tools with C++ workload
- On Linux: `sudo apt install gcc g++ make python3 build-essential`
- Run `npm install` — peer dependency conflicts have been resolved

### `canvas` module fails to build

**Fix:** Install the required system libraries:

```sh
# Ubuntu/Debian
sudo apt install libcairo2-dev libpixman-1-dev libpango1.0-dev libjpeg-dev libgif-dev librsvg2-dev

# Arch
sudo pacman -S cairo pixman pango libjpeg giflib librsvg
```

### FFmpeg not found

**Symptoms:** Audio/video commands fail with "ffmpeg not found" errors.

**Fix:**
- Linux: `sudo apt install ffmpeg`
- Windows: Download from [BtbN/FFmpeg-Builds](https://github.com/BtbN/FFmpeg-Builds/releases) and add `bin/` to PATH
- Verify: `ffmpeg -version`

### libwebp not found

**Symptoms:** Sticker commands fail.

**Fix:** See [[Installation]] for platform-specific libwebp setup. Verify with `cwebp -version`.

---

## Connection Issues

### "Bad session" / "Please delete your previous session"

**Cause:** Corrupted session credentials in the database.

**Fix:**
```sh
# The bot auto-resets on this error, but if it persists:
npm run db:studio
# Delete entries in the Session table for your session name
```

### Bot keeps reconnecting in a loop

**Cause:** Network instability or WhatsApp rate limiting.

**Fix:**
- Check your internet connection
- The bot retries up to 5 times with 5-second intervals
- If max retries are reached, it shuts down gracefully
- Wait a few minutes and restart

### "Timed out waiting for token" (Comix/scraper commands)

**Cause:** Puppeteer can't load the page or the site changed its token mechanism.

**Fix:**
- Ensure Puppeteer dependencies are installed (see [[Installation]] — headless browser section)
- Check if the target site is accessible from your server
- The token is cached for 5 minutes — transient failures may self-resolve

### Pairing code not appearing

**Fix:**
- Ensure you're using `--pair-mode` flag
- If using `--pair-number`, verify the number format (country code + number, no `+` or spaces)
- Check that the number isn't already linked to another session

---

## Database Issues

### "Can't reach database server"

**Fix:**
- Verify `DATABASE_URL` in `.env` is correct
- Check that the database server is running and accessible
- For remote databases, check firewall rules

### MySQL: "Data too long for column 'session'"

**Cause:** The `session` field exceeds MySQL's default `varchar(191)` limit.

**Fix:**
```sql
ALTER TABLE Session MODIFY COLUMN session TEXT;
```

### MongoDB: "prisma migrate is not supported"

**Cause:** MongoDB doesn't support Prisma migrations.

**Fix:** Always use `db push` for MongoDB:
```sh
npm run db:generate:mongo
npm run db:push:mongo
```

### "Schema drift detected"

**Cause:** Database schema doesn't match the Prisma schema file.

**Fix:**
```sh
# Development (destructive):
npm run db:reset

# Production (non-destructive):
npm run db:push
```

---

## Command Issues

### Commands not responding

**Checklist:**
1. Is the bot connected? Check terminal for "Socket connected Successfully."
2. Is the prefix correct? Use the configured prefix (default `.`)
3. Is `--read-only` or `--self-mode` enabled?
4. Is the command disabled via dashboard?
5. Has the user hit their limit? Check with `.limit`
6. Is `maintenance` set to `true` in settings.json?

### "Outdated chapter URL" (Comix)

**Cause:** Chapter URLs from an older version are no longer valid.

**Fix:** Search the manga again to get fresh chapter links:
```
.cxch <manga-id>
```

### Commands not loading / "validation error"

**Cause:** A command file has invalid structure (missing `name`, `category`, or `run`).

**Fix:**
- Check terminal logs for which file failed validation
- Ensure the command exports a default object with at minimum: `name`, `category`, `usage`, `run`

### Hot-reload not working

**Fix:**
- Ensure you're running with `--watch` flag
- Only command files in `src/commands/` are watched
- Core files require a full restart

---

## Dashboard Issues

### Dashboard not accessible

**Checklist:**
1. Is `DASHBOARD_EMBEDDED` set to `1` (or unset)?
2. Is the port available? Default is `4000`
3. Check firewall rules if accessing remotely
4. Try `http://localhost:4000` locally first

### OTP not arriving

**Cause:** The bot can't send messages to the owner number.

**Fix:**
- Verify `owner_number` in settings.json is correct (full JID format: `628xxx@s.whatsapp.net`)
- Ensure the bot is connected and can send messages
- Check that the owner number hasn't blocked the bot

### Dashboard shows stale data

**Fix:**
- Check Socket.IO connection (browser console)
- Hard refresh the page (`Ctrl+Shift+R`)
- Restart the dashboard process

---

## Performance Issues

### High memory usage

**Possible causes:**
- Large Baileys store (many contacts/messages cached)
- Many sub-bot instances running
- Log buffer accumulation

**Fix:**
- Use `--no-logs` to reduce memory from log buffering
- Limit sub-bot count
- Restart periodically via PM2 (it handles auto-restart)

### Slow startup

**Possible causes:**
- Large database with many sessions
- Network latency to database
- Many commands to load

**Fix:**
- Use `--reset-on-start` to clean stale connections
- Use a local or nearby database
- The bot logs connection time — check if it's a network or DB issue

---

## Getting Help

1. Check the terminal output — most errors are logged with context
2. Use `--trace` flag to see full stack traces
3. Use `--debug-mode` for verbose message metadata
4. Open an [issue](https://github.com/nugraizy/aestherix/issues) with:
   - Error message / stack trace
   - Node.js version (`node --version`)
   - OS and platform
   - Steps to reproduce
