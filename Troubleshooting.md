# Troubleshooting

## Installation Issues

### `node-gyp` build errors
Install build tools:
- **Windows:** `npm install -g windows-build-tools` or run `install.ps1`
- **Linux:** `sudo apt install build-essential python3`

### FFmpeg not found
- **Windows:** Install via `choco install ffmpeg` or `winget install ffmpeg`
- **Linux:** `sudo apt install ffmpeg`
- **macOS:** `brew install ffmpeg`

### libwebp errors
- **Windows:** Included in `install.ps1`
- **Linux:** `sudo apt install webp`

### `gl` (headless-gl) build errors
The `gl` package provides WebGL for mesh gradient rendering.
- **Linux:** `sudo apt install libgl1-mesa-dev libxi-dev libxext-dev`
- **Windows:** Ensure Visual Studio Build Tools with C++ workload is installed
- **macOS:** `xcode-select --install`
- If prebuilt binaries fail: `npm install --build-from-source gl`

## Connection Issues

### "Connection closed" on startup
- Check internet connectivity
- Try `--resetOnStart` flag to clear stale sessions
- Delete the session folder and re-pair

### Pairing code not working
- Ensure the phone number is in E.164 format (e.g., `628123456789`)
- Use `--pairMode --pairNumber 628123456789`
- Wait 60 seconds between pairing attempts

### "Max retry attempts reached"
- WhatsApp may have rate-limited the connection
- Wait 5-10 minutes before retrying
- Check if the number is banned on WhatsApp

### Bot disconnects frequently
- Ensure stable internet
- Use `--offline` flag to reduce presence updates
- Check if another device is using the same session

## Database Issues

### "Can't reach database server"
- Verify `DATABASE_URL` in `.env`
- Check if the database server is running
- For SQLite: ensure the directory exists

### "prisma migrate" fails on MongoDB
- MongoDB doesn't support migrations. Use `npm run db:push` instead

### MySQL truncation errors
- The `session` field may exceed `varchar(191)`
- Run: `ALTER TABLE Session MODIFY session TEXT;`

### "Table does not exist"
```sh
npm run db:push    # creates tables without migration history
# or
npm run db:migrate # creates proper migration
```

## Command Issues

### Command not loading
- Check file is in `src/commands/<category>/`
- Ensure it has a default export with `name`, `category`, `run`
- Check terminal for validation errors on startup
- File names containing `template` or `d.ts` are excluded

### Command not responding
- Check if `--readOnly` or `--selfMode` is enabled
- Check if the command is disabled via dashboard
- Check if user hit their limit (`--noLimit` to disable)
- Check cooldown (`--coolDown` flag)

### Hot-reload not working
- Ensure `--watch` flag is set
- Only command files are watched, not core files
- Check terminal for reload confirmation messages

## Dashboard Issues

### Dashboard shows "Store not available" (503)
- In PM2 split mode, ensure the bot is running and bridge is configured
- Check `DASHBOARD_BRIDGE_TOKEN` matches in both processes
- Check `DASHBOARD_BOT_BRIDGE_URL` points to the bot's bridge port

### Logs panel empty
- Ensure you're logged in as `owner` or `superOwner`
- In split mode, the bot must be running for logs to stream
- Check browser console for Socket.IO connection errors

### Login cooldown
- Wait 60 seconds between login attempts
- The timer shows remaining seconds

### Can't connect to dashboard
- Check `DASHBOARD_PORT` (default 4000)
- Ensure firewall allows the port
- For remote access, bind to `0.0.0.0` not `127.0.0.1`

## Performance Issues

### High CPU usage
- Reduce connected dashboard clients
- Disable `--debugMode` in production
- Check for large group metadata caches

### High memory usage
- The Baileys store grows with message history
- Restart periodically or use PM2 with `max_memory_restart`
- Reduce `MAX_LOGS` buffer size in monitor.js

### Slow startup
- Large databases slow down initial hydration
- Use `--resetOnStart` to clear stale data
- Consider pruning old sessions from the database
