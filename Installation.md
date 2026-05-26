# Installation

## Prerequisites

- **Node.js** ≥ 18 (20+ recommended)
- **npm** ≥ 9
- **Git**
- **FFmpeg** (for media processing)
- **libwebp** (for sticker conversion)
- **OpenGL dev libraries** (for mesh gradient rendering)
- **C++ build tools** (for native addons)

## Clone & Install

```sh
git clone https://github.com/nugraizy/aestherix.git
cd aestherix
npm install
```

## Platform-Specific Dependencies

### Linux (Ubuntu / Debian)

```sh
chmod +x ./doc/install/install.sh
./doc/install/install.sh
```

Or manually:
```sh
sudo apt install gcc g++ make python3 ffmpeg libgl1-mesa-dev libxi-dev libxext-dev \
  libjpeg-dev libpng-dev libtiff-dev libgif-dev librsvg2-dev pkg-config \
  build-essential libcairo2-dev libpixman-1-dev libpango1.0-dev
```

### Linux (Arch)

```sh
sudo pacman -S --needed base-devel ffmpeg mesa libxi libxext libjpeg libpng \
  libtiff giflib librsvg pkgconf cairo pixman pango libheif libde265 imagemagick libwebp
```

### Windows (as Administrator)

```powershell
.\doc\install\install.ps1
```

Requires [Visual Studio Build Tools](https://aka.ms/vs/17/release/vs_buildtools.exe) with **"Desktop development with C++"** workload.

### macOS

```sh
xcode-select --install
brew install ffmpeg webp
```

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
