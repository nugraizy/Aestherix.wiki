# Installation

## Prerequisites

- **Node.js** ≥ 18 (20+ recommended)
- **npm** ≥ 9
- **Git**
- **FFmpeg** (for media processing)
- **libwebp** (for sticker conversion)

## Clone & Install

```sh
git clone https://github.com/nugraizy/aestherix.git
cd aestherix
npm install
```

## Platform-Specific Dependencies

### Linux / macOS

```sh
chmod +x ./doc/install/install.sh
./doc/install/install.sh
```

### Windows (as Administrator)

```powershell
.\doc\install\install.ps1
```

This installs build tools, FFmpeg, and libwebp.

## Environment Variables

```sh
cp example.env .env
```

Edit `.env` with your values:

```env
# Database (required)
DATABASE_PROVIDER=postgresql
DATABASE_URL=postgresql://user:pass@host:5432/db

# Dashboard
DASHBOARD_PORT=4000
DASHBOARD_BRIDGE_PORT=4010
DASHBOARD_BRIDGE_TOKEN=your-random-token

# Instagram (optional)
INSTAGRAM_USERNAME=
INSTAGRAM_PASSWORD=
```

## Database Setup

```sh
npm run db:generate
npm run db:push
```

See [[Database]] for provider-specific instructions.

## Build Dashboard Frontend

```sh
npm run dashboard:install
npm run dashboard:build
```

## Verify Installation

```sh
node . test --test
```

If it prints connection info without errors, you're ready to go.

## Next Steps

- [[Configuration]] — customize settings.json and CLI flags
- [[Running the Bot|Running-the-Bot]] — start the bot
