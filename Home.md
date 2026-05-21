# Aestherix

Next-generation WhatsApp bot built with [Baileys](https://github.com/whiskeysockets/baileys) & JavaScript.

## Quick Start

```sh
git clone https://github.com/nugraizy/aestherix.git
cd aestherix
npm install
cp example.env .env    # edit with your values
npm run db:generate
npm run db:push
node . mybot --pair-mode --watch
```

## Features

| Feature | Description |
|---------|-------------|
| Multi-instance | Run multiple bots from one process |
| Dashboard | Real-time Svelte 5 control panel |
| File Editor | CodeMirror with diff, syntax highlighting |
| Command Piping | Chain commands with `\|` operator |
| Hot Reload | `--watch` flag reloads commands without restart |
| Database | Prisma with PostgreSQL, MySQL, SQLite, or MongoDB |
| PM2 Split | Run bot and dashboard as separate processes |

## Tech Stack

- **Runtime** — Node.js ≥ 18
- **WhatsApp** — Baileys (WebSocket)
- **Database** — Prisma ORM
- **Dashboard** — Express + Socket.IO + Svelte 5 + Vite
- **Editor** — CodeMirror 6
- **Process** — PM2

## Wiki Pages

- [[Installation]]
- [[Configuration]]
- [[Running the Bot|Running-the-Bot]]
- [[Dashboard]]
- [[Database]]
- [[Commands]]
- [[Multi-Instance]]
- [[Troubleshooting]]
