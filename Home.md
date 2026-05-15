<h2 align="center">
  <img src="https://raw.githubusercontent.com/nugraizy/aestherix/main/src/media/logo.png" width="150" alt="Aestherix logo"/><br/>
  Aestherix
</h2>

<p align="center">
  Next-generation WhatsApp bot built with <a href="https://github.com/whiskeysockets/baileys">Baileys</a> & JavaScript
</p>

---

## What is Aestherix?

Aestherix is a feature-rich, self-hosted WhatsApp bot with 200+ commands spanning media downloading, AI, games, search, moderation, and more. It includes a real-time web dashboard, multi-instance support, and a plugin-style command system.

## Quick Start

```sh
git clone https://github.com/nugraizy/aestherix.git
cd aestherix
npm install
cp example.env .env        # edit with your database URL
npm run db:generate
npm run db:push
node . mybot --pair-mode
```

Scan the pairing code with WhatsApp, and you're live.

## Key Features

- **200+ commands** across 16 categories (AI, Downloader, Games, Search, Moderation, etc.)
- **Real-time dashboard** with live logs, flag toggles, command management, and prefix configuration
- **Multi-instance** — run multiple bot sessions from one process
- **Hot-reload** — edit commands without restarting the connection (`--watch`)
- **Flexible prefix** — single, multi, or no-prefix mode
- **Database-backed** — PostgreSQL, MySQL, SQLite, or MongoDB via Prisma
- **PM2 ready** — split bot and dashboard into separate processes

## Wiki Pages

| Page | Description |
|------|-------------|
| [[Installation]] | Platform-specific setup (Linux, Arch, Windows) |
| [[Configuration]] | Environment variables and settings.json |
| [[Running the Bot]] | CLI flags, session names, PM2 |
| [[Commands]] | Full command reference by category |
| [[Dashboard]] | Web dashboard setup and usage |
| [[Database]] | Provider setup, migrations, schema |
| [[Multi-Instance]] | Sub-bots and multi-session management |
| [[Troubleshooting]] | Common errors and fixes |

## Requirements

- Node.js ≥ 18
- FFmpeg
- libwebp
- One of: PostgreSQL, MySQL, SQLite, or MongoDB

## Links

- [Repository](https://github.com/nugraizy/aestherix)
- [Changelog](https://github.com/nugraizy/aestherix/blob/main/CHANGELOG.md)
- [Issues](https://github.com/nugraizy/aestherix/issues)
- [Live Dashboard Demo](https://aestherix.dev/)
