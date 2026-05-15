# Installation

## Prerequisites

All platforms need:
- **Node.js** ≥ 18 ([download](https://nodejs.org/))
- **Git** ([download](https://git-scm.com/))
- **FFmpeg** (for audio/video processing)
- **libwebp** (for sticker conversion)

## Clone & Install

```sh
git clone https://github.com/nugraizy/aestherix.git
cd aestherix
npm install
```

> The `-f` flag is needed because some native dependencies (canvas, sharp) may have peer conflicts.

---

## Linux (Ubuntu / Debian)

### Build tools

```sh
sudo apt install gcc g++ make python3
```

### Media & graphics libraries

```sh
sudo apt install ffmpeg libjpeg-dev libpng-dev libtiff-dev libgif-dev librsvg2-dev \
  pkg-config build-essential libcairo2-dev libpixman-1-dev libpango1.0-dev \
  libheif1 libheif-dev libde265-0 libde265-dev imagemagick heif-gdk-pixbuf -y
```

### Headless browser dependencies (for Puppeteer)

```sh
sudo apt install libasound2 libatk1.0-0 libc6 libcairo2 libcups2 libdbus-1-3 \
  libexpat1 libfontconfig1 libgcc1 libgdk-pixbuf2.0-0 libglib2.0-0 libgtk-3-0 \
  libnspr4 libpango-1.0-0 libpangocairo-1.0-0 libstdc++6 libx11-6 libx11-xcb1 \
  libxcb1 libxcomposite1 libxcursor1 libxdamage1 libxext6 libxfixes3 libxi6 \
  libxrandr2 libxrender1 libxss1 libxtst6 ca-certificates fonts-liberation \
  libnss3 lsb-release xdg-utils wget libgbm-dev libnss3-dev
```

### libwebp

```sh
wget "https://storage.googleapis.com/downloads.webmproject.org/releases/webp/libwebp-1.6.0.tar.gz"
tar xvzf libwebp-1.6.0.tar.gz
cd libwebp-1.6.0
./configure
make
sudo make install
cd ..
```

### One-liner alternative

```sh
chmod +x ./doc/install/install.sh
./doc/install/install.sh
npm i -f
```

---

## Arch Linux

```sh
sudo pacman -S --needed base-devel ffmpeg libjpeg libpng libtiff giflib librsvg \
  pkgconf cairo pixman pango libheif libde265 imagemagick gdk-pixbuf2 libwebp
```

---

## Windows

### Build tools

Install [Visual Studio Community](https://c2rsetup.officeapps.live.com/c2r/downloadVS.aspx?sku=community&channel=Release&version=VS2022&source=VSLandingPage&cid=2030) with the **"Desktop development with C++"** workload selected.

Or install the build tools standalone:

**Command Prompt:**
```cmd
curl -Lo vs_buildtools.exe https://aka.ms/vs/17/release/vs_buildtools.exe
vs_buildtools.exe
```

**PowerShell:**
```powershell
Invoke-WebRequest -Uri "https://aka.ms/vs/17/release/vs_buildtools.exe" -OutFile "vs_buildtools.exe"
.\vs_buildtools.exe
```

### FFmpeg

1. Download from [BtbN/FFmpeg-Builds](https://github.com/BtbN/FFmpeg-Builds/releases/download/latest/ffmpeg-master-latest-win64-gpl.zip)
2. Extract the archive
3. Add the `bin/` folder to your system PATH

### libwebp

1. Download from [libwebp releases](https://storage.googleapis.com/downloads.webmproject.org/releases/webp/libwebp-1.6.0-windows-x64.zip)
2. Extract the archive
3. Add the `bin/` folder to your system PATH

### One-liner alternative (PowerShell as Administrator)

```powershell
.\doc\install\install.ps1
npm i -f
```

---

## Post-Install

After installing platform dependencies:

```sh
# Copy environment file
cp example.env .env

# Edit .env with your database URL (see Database page)
# Then generate Prisma client and push schema
npm run db:generate
npm run db:push
```

You're ready to [[run the bot|Running-the-Bot]].

---

## Verifying Installation

```sh
# Check Node version
node --version   # should be ≥ 18

# Check FFmpeg
ffmpeg -version

# Check libwebp
cwebp -version

# Test bot connection
node . test-session --test
```
