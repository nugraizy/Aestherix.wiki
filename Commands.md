# Commands

Aestherix has 160+ commands organized into 15 categories. Commands are auto-loaded from `src/commands/<category>/` on startup.

## Using Commands

```
<prefix><command> [arguments]
```

**Examples:**
```
!ping
!ytaudio https://youtube.com/watch?v=...
!comixsearch Solo Leveling
```

Use `!menu` to see all available commands in-chat.

---

## Categories

### AI

| Command | Aliases | Description |
|---------|---------|-------------|
| `char-ai` | `ai` | Chat with Character AI |
| `bing-image` | `bingimg`, `imgbing` | Generate images with Bing AI |

### Al-Quran

| Command | Aliases | Description |
|---------|---------|-------------|
| `getsurah` | `surah` | Get list of Surah from The Quran |
| `surahayat` | `ayat` | Get surah ayat |
| `surahaudio` | `surah` | Get surah audio |
| `surahdetails` | `surahdetail` | Get surah details |
| `getsurahtafsir` | `gettafsir`, `tafsir` | Get surah tafsir |

### Anime

| Command | Aliases | Description |
|---------|---------|-------------|
| `tracemoe` | `moe`, `waitmoe`, `whatanime` | Reverse image anime search |
| `saucenao` | `nao`, `waitnao` | Reverse image anime search |
| `waifupic` | `wpic` | Search images from waifu pics |
| `malanime` | `malanim` | Search an anime on MyAnimeList |
| `malsearchmanga` | `malmanga` | Search a manga on MyAnimeList |
| `malanimeranking` | `malanimrank` | Top ranked anime on MyAnimeList |
| `malmangaranking` | `malmangarank` | Top ranked manga on MyAnimeList |
| `animeschedule` | `animerelease`, `animrelease` | Check anime schedule |

### Anonymous

| Command | Aliases | Description |
|---------|---------|-------------|
| `search` | `find`, `findpartner` | Search for a partner |
| `skip` | `skippartner` | Skip a partner |
| `stop` | `stoppartner` | Stop a partner |

### Converter

| Command | Aliases | Description |
|---------|---------|-------------|
| `sticker` | `stickers`, `st`, `stk`, `s`, `sgif`, `sgifs`, `stickergif`, `tosticker` | Convert media to sticker |
| `decrypt` | `d`, `tomedia` | Decrypt a sticker to media |
| `animatedsticker` | `gittp` | Generate animated gif sticker |
| `staticsticker` | `sittp` | Generate static sticker |
| `telegramsticker` | `ts`, `telestick`, `telegramstickers` | Find Telegram stickers |
| `linesticker` | `ls`, `linestick`, `linestickers` | Find Line stickers |
| `emojimixer` | `emojimix`, `emx` | Mix emoji |
| `text2speech` | `tts`, `gtts`, `t2s` | Convert text to speech |
| `aitts` | `aitt`, `aispeech` | Convert text to speech with real people voice |
| `audiobook` | `audbook` | Take a picture and turn it into an audio book |
| `soundremover` | `soundremove`, `soundrem`, `vrm`, `srm` | Remove specific sound from audio/video |
| `scanimagetext` | `ocr` | Recognize text from image |
| `removebg` | `rmbg`, `rbg`, `nobg` | Remove background from image |
| `waifu2x` | `w2x`, `enhance`, `upscale`, `remmini` | Enhance image using waifu2x AI |
| `waifu2xv2` | `w2xv2`, `enhancev2`, `upscalev2`, `remminiv2` | Enhance image using waifu2x AI v2 |
| `toanime` | `toanim`, `ai2d`, `faceplay` | Change selfie to anime style using QQ AI |
| `memegen` | `mgen`, `memgen` | Meme generator |
| `makeimage` | `createimage`, `makeimg`, `createimg` | Create an image based on description |
| `trigger` | `trig`, `t` | Create triggered GIF from profile picture or image |
| `petpet` | `pet`, `petpetpet` | Create petpet GIF from profile picture or image |
| `spotifycard` | `scard` | Generate Spotify card |
| `prettify` | `pretty` | Prettify image |
| `carbon` | - | Prettify code (Carbon style) |
| `textpro` | `imgmake`, `maker`, `tpro` | Image maker using texts (multiple models via `-model`) |
| `ephoto360` | `ephoto`, `epht` | Image maker using texts (multiple models via `-model`) |

### Debugging

| Command | Aliases | Description |
|---------|---------|-------------|
| `interactive` | `inter` | Send interactive message |
| `button` | `butt` | Send button message |
| `list` | `lst` | Send list message |
| `polling` | `poll`, `pollwith` | Send polling |
| `reaction` | `react`, `reactwith` | Send reaction to a message |
| `call` | - | Send call |
| `loading` | `load` | Loading / file download test |
| `hydrated` | `hd` | Send hydrated image |
| `waitsticker` | `stickwait` | Wait for user input then proceed |
| `waitmessages` | `waitmsgs` | Wait for multiple user inputs |
| `waitmessage` | `waitmsg` | Wait for user input |
| `product` | `prd` | Send product |
| `pinmessage` | `pinmsg` | Pin message in chat |
| `order` | - | Send order |
| `productlist` | `plst` | Send list product message |
| `grouptag` | `gctag` | Tag everyone with new messages protocol |
| `attachment` | `attach` | Debugging welcome/bye message |
| `spotifyplayerplayback` | `spp` | Enable/disable Spotify player playback |

> Debugging commands are for development/testing purposes.

### Downloader

| Command | Aliases | Description |
|---------|---------|-------------|
| `ytaudio` | `yta`, `ytmp3` | Download YouTube audio |
| `ytvideo` | `ytv`, `ytmp4` | Download YouTube video |
| `ytplay` | `ytp`, `yt`, `play` | Instantly download YouTube video/audio |
| `spotifydl` | `spdl`, `spotdl` | Download media from Spotify (track/album/playlist/artist) |
| `hifidownload` | `hifidl`, `hifi-dl`, `hifi-download` | Download lossless music from Tidal |
| `qobuzdownload` | `qobuz`, `qobuzdl`, `qobuz-dl`, `qobuz-download` | Download lossless music from Qobuz |
| `tiktokpost` | `tiktok`, `ttvideo`, `ttv`, `ttimage`, `ttphoto` | Download TikTok posts |
| `tiktokaudio` | `ttaudio`, `ttaud` | Download TikTok audio |
| `tiktokmusic` | `ttmusic`, `ttmusik`, `ttm` | Download TikTok music used in video |
| `igpost` | `igp` | Download Instagram post |
| `igreel` | `igr` | Download Instagram reel |
| `igstory` | `igs` | Download Instagram story |
| `ighighlights` | `igh`, `ighl` | Download Instagram highlights |
| `twitterdl` | `twtdl`, `twitdl` | Download Twitter post |
| `fbpost` | `fbp`, `fb`, `fbdl` | Download Facebook post |
| `bluesky` | `bsky` | Download media from Bluesky |
| `douyin` | `douyindl`, `douyinpost`, `dy`, `dydl` | Download Douyin posts |
| `bstationdl` | `bstatdl`, `bsdl` | Download videos from Bilibili/Bstation |
| `bandcampdl` | `bcampdl`, `bandcdl` | Download music from Bandcamp |
| `mediafire` | `mf`, `mfire`, `mediaf` | Download files from Mediafire |
| `kraken` | `kkn` | Download files from Kraken |
| `pixivartworkdl` | `pixartdl`, `pixivartdl` | Download artworks from Pixiv |
| `pixivmangadl` | `pixmangadl` | Download manga from Pixiv |
| `deviantartdl` | `dvartdl`, `devartdl` | Download images from DeviantArt |

### Games

| Command | Aliases | Description | Sub-commands |
|---------|---------|-------------|--------------|
| `wordle` | `wordl` | Play Wordle | `play`, `exit`, `info` |
| `akinator` | `aki`, `playaki`, `playakinator` | Play Akinator | - |
| `tebakgambar` | `tg`, `tebak` | Guess the image game | - |
| `sambungkata` | `sambung` | Word chain game | - |
| `playtictactoe` | `ttt` | Play Tic Tac Toe | - |
| `sudoku` | `sd` | Play Sudoku | `play`/`main`, grid coords (e.g. `A2`), `clue`, `check` |
| `slotmachine` | `slot` | Play Slot Machine | - |
| `werewolf` | `ww` | Play Werewolf (5–20 players) | `newgame`, `join`, `start`, `exit`, `delete`, `kill`, `seer`, `guard`, `vote`, `heal`, `poison`, `shoot`, `lovers`, `peek`, `convert`, `lang`, `help` |

### Helper

| Command | Aliases | Description |
|---------|---------|-------------|
| `menu` | `help` | Show command menu |
| `about` | `info` | Bot information |
| `checkprefix` | `cekprefix`, `prefix` | Show current prefix configuration |
| `changelogs` | `cl`, `changelog` | Get latest changelogs from GitHub |
| `report` | `lapor` | Report bug or error to owner |
| `join` | `j` | Ask bot to join your group |
| `fetch` | `get` | Fetch URL content |
| `nowhatsapp` | `nowa` | Check if a number exists on WhatsApp |
| `searchmessage` | `findmessage`, `searchmsg`, `findmsg` | Search for a message in current group |
| `listpp` | `lspp` | List profile pictures since startup |
| `aicompletions` | `complete` | AI text completion |
| `aiimage` | `aimg` | AI image generation |
| `dashconfirm` | `dashboardconfirm`, `dashauth` | Approve/reject dashboard login confirmations |

### Look-up

| Command | Aliases | Description |
|---------|---------|-------------|
| `gitstalk` | `ghstalk`, `ghuser` | Look-up GitHub user |
| `githubgraph` | `ghgraph`, `gitgraph` | GitHub user contribution graph |
| `twitstalk` | `twtlu`, `twtlookup`, `twtuser` | Look-up Twitter/X user |
| `twttweets` | `twtfeed`, `twttl` | View recent tweets from a user (paginated) |
| `instalk` | `instauser`, `iguser`, `igstalk` | Look-up Instagram user |
| `tikstalk` | `ttstalk`, `ttuser` | Look-up TikTok user (supports `-crawl` for video listing) |
| `youtubestalk` | `ytstalk`, `ytinfo`, `ytchannel` | Look-up YouTube channel |
| `iplookup` | `iplook`, `ipfind` | IP address lookup |
| `genshincard` | `gicard`, `enkacard`, `buildcard` | Generate Genshin Impact character build card |

### Misc

| Command | Aliases | Description |
|---------|---------|-------------|
| `ping` | `pong` | Check bot response time |
| `stats` | `status` | Check bot status |
| `limit` | `lim` | Check your daily limit |
| `afk` | `away`, `idle` | Set AFK status |
| `resend` | `revive` | Resend a quoted message |
| `screenshots` | `screenshot`, `ss` | Take website screenshot |
| `animename` | `animname`, `animnama` | Find nickname in anime style |
| `tiny` | `tinyurl`, `urlshort`, `short`, `shorten` | URL shortener using TinyURL |
| `zalgo` | `tozalgo`, `zalg` | Convert text to Zalgo text |
| `extractzalgo` | `conzalgo`, `conzalg` | Extract Zalgo text to normal text |

### Moderation

| Command | Aliases | Description | Sub-commands |
|---------|---------|-------------|--------------|
| `add` | `addmem`, `invite` | Add people to group | - |
| `kick` | `remove`, `rem`, `rm` | Kick member from group | - |
| `promote` | `prmt`, `admin`, `adm` | Promote member to admin | - |
| `demote` | `demt`, `member`, `mem`, `dmt` | Demote admin to member | - |
| `hidetag` | `tag`, `h` | Tag all members silently | - |
| `lock` | `lockgroup` | Lock group (admins only can send) | - |
| `unlock` | `unlocked`, `unlockgroup` | Unlock group | - |
| `restrict` | `restrictgroup` | Restrict group settings to admins | - |
| `unrestrict` | `unrestrictgroup` | Unrestrict group settings | - |
| `title` | `subject`, `topic`, `name` | Change group title | - |
| `description` | `desc` | Change group description | - |
| `changeprofile` | `setpp`, `seticon` | Set group/bot profile picture | - |
| `revoke` | `rvk`, `tarik` | Revoke group invite link | - |
| `retrieve` | `invite`, `inv`, `link` | Get group invite link | - |
| `leave` | `out`, `bye` | Leave group | - |
| `delete` | `del` | Delete a message | - |
| `notification` | `eventupd`, `eventupdate`, `notify` | Group event notification | `enable`/`on`, `disable`/`off` |
| `games` | `game` | Toggle games in group | `enable`/`on`, `disable`/`off` |
| `antinsfw` | `antiporn`, `noporn`, `nonsfw` | Toggle NSFW detection | `enable`/`on`, `disable`/`off` |
| `antiurl` | `antilink`, `antitautan` | Toggle URL blocking | `enable`/`on`, `disable`/`off` |
| `antidelete` | `antidelet`, `antihapus` | Toggle deleted message logging | `enable`/`on`, `disable`/`off` |

### News

| Command | Aliases | Description |
|---------|---------|-------------|
| `cnnindonesia` | `cnnid`, `cnid` | Latest news from CNN Indonesia |
| `cnninternational` | `cnnint` | Latest news from CNN International |
| `gempa` | `earthquake` | Latest earthquake info in Indonesia |
| `weather` | `cuaca` | Weather forecast for a city |

### Owner

| Command | Aliases | Description | Sub-commands |
|---------|---------|-------------|--------------|
| `eval` | `/>`, `$>`, `=>`, `!>` | Evaluate JavaScript code | - |
| `addbot` | `newbot` | Add and connect a new sub-bot | - |
| `removebot` | `delbot` | Disconnect and remove a sub-bot | - |
| `listbots` | `bots` | List all active bot instances | - |
| `banned` | `ban` | Ban a user | `report` |
| `unbanned` | `unban` | Unban a user | - |
| `premium` | `prem` | Configure user status | `add`, `remove` |
| `tags` | `mytag`, `tagged` | Fetch every tag | `get` |
| `story` | `sw` | Fetch story from host WhatsApp | - |
| `upstory` | `upsw` | Post media as story | - |
| `fetchstory` | `getstory`, `getsw` | Fetch story from a contact | - |
| `setbio` | `setinfo` | Set the bot's bio | - |
| `setname` | `setnick`, `nick`, `name` | Set the bot's display name | - |
| `botflags` | - | View or modify flags on a sub-bot | - |
| `pm2` | - | Manage PM2 processes | `-l` (list), `-s` (stop), `-r` (restart), `-k` (kill) |
| `groupbc` | `gcbc` | Broadcast to all groups | - |
| `privacy` | `prv` | Change bot privacy settings | Settings: `groupadd`, `last`, `status`, `profile`, `readreceipts`, `online`, `calladd` |
| `twttimeline` | `twthome`, `twtforyou` | Fetch Twitter/X home timeline | `next <sessionId>` for pagination |
| `youtubelive` | `ytlive` | Listen to YouTube live stream | `start`, `stop` |
| `instagraminit` | `instainit` | Initialize Instagram session | - |
| `checkdeleted` | `cekdel`, `checkdel` | Fetch deleted messages in chat | `get` |
| `freegame` | `f2p` | Fetch free games from platforms | `status`/`stats`, `enable`/`on`, `disable`/`off` |
| `spotifyplayer` | `spotifybio` | Simulate Spotify player on bio | `status`/`stats`, `enable`/`on`, `disable`/`off` |
| `simulates` | `simulate` | Simulate event updates | Events: `online`/`on`, `writing`, `recording`/`vn`, `bio` - each with `status`, `enable`/`on`, `disable`/`off` |
| `setpin` | - | Set Pinterest bookmarks for profile picture rotation | - |
| `pornhub` | `ph`, `phub` | Search PornHub | - |
| `nhentai` | `nhent` | Search doujin from nhentai.net | - |
| `3hentai` | `3hent` | Search doujin from 3hentai.net | - |

### Search

| Command | Aliases | Description |
|---------|---------|-------------|
| `comixsearch` | `comix`, `cx`, `cxsearch` | Search manga/manhwa/manhua on Comix |
| `comixpopular` | `cxpopular`, `cxhot`, `cxtop` | Popular manga on Comix |
| `comixdetail` | `cxdetail`, `cxinfo` | Manga detail from Comix |
| `comixchapters` | `cxchapters`, `cxch` | List chapters from Comix |
| `comixread` | `cxread`, `cxdl`, `comixdl` | Download chapter as PDF from Comix |
| `kiryuusearch` | `ky`, `kysearch`, `kiryuu` | Search manga on Kiryuu |
| `kiryuudetail` | `kydetail`, `kyinfo` | Kiryuu manga detail |
| `kiryuuchapters` | `kychapters`, `kych` | Kiryuu chapter list |
| `kiryuuread` | `kyread`, `kydl`, `kiryuudl` | Download chapter as PDF from Kiryuu |
| `kiryuupopular` | `kypopular`, `kyhot`, `kytop` | Popular on Kiryuu |
| `shinigamisearch` | `shinigami`, `sg`, `sgsearch` | Search manga on Shinigami |
| `shinigamidetail` | `sgdetail`, `sginfo` | Shinigami manga detail |
| `shinigamichapters` | `sgchapters`, `sgch` | Shinigami chapter list |
| `shinigamiread` | `sgread`, `sgdl` | Download chapter as PDF from Shinigami |
| `atsumarusearch` | `atsumaru`, `at`, `atsearch` | Search manga on Atsumaru |
| `atsumarudetail` | `atdetail`, `atinfo` | Atsumaru manga detail |
| `atsumaruchapters` | `atchapters`, `atch` | Atsumaru chapter list |
| `atsumaruread` | `atread`, `atdl` | Download chapter as PDF from Atsumaru |
| `ytsearch` | `yts`, `ytsr` | Search YouTube |
| `twtsearch` | `twtsr`, `twittersr` | Search tweets on Twitter/X |
| `pinterest` | `pin` | Search images from Pinterest |
| `googlearticle` | `gar`, `goarticle`, `articles` | Search articles from Google |
| `googleimage` | `gim`, `gis`, `image` | Search images from Google |
| `yandex` | `ri`, `similar`, `whatimage`, `whatimg`, `findimg` | Reverse image search from Yandex |
| `yandeximage` | `yim`, `yis`, `yandimage` | Search images from Yandex |
| `spotifytracks` | `spotifytra` | Search songs on Spotify |
| `spotifyartist` | `spotifyart` | Search artists on Spotify |
| `spotifyalbum` | `spotifyalb` | Search albums on Spotify |
| `pixivartwork` | `pixart`, `pixivart` | Search artworks from Pixiv |
| `pixivmanga` | `pixmanga` | Search manga from Pixiv |
| `pixivnovel` | `pixnovel` | Search novels from Pixiv |
| `pixivnovelget` | `pixnovelget` | Get novel content from Pixiv |
| `flickr` | `flick` | Search images from Flickr |
| `deviantart` | `dvart`, `devart` | Search images from DeviantArt |
| `githubcode` | `ghcode` | Search code from GitHub |
| `findlyrics` | `lyrics`, `lyric` | Search song lyrics |
| `chords` | `chord` | Search music chords |
| `brainly` | `brainli`, `brainly-search`, `tugas` | Search answers from Brainly |
| `wallpaper` | `wall` | Search wallpapers |
| `stockimages` | `stockimg` | Search stock images |
| `stockimages2` | `stockimg2` | Search stock images (alt) |
| `epicgames` | `epgames` | Search games from Epic Games (`--free` for free games) |
| `shopee` | `shop` | Search products from Shopee |
| `pstore` | `pstor` | Search products from PlayStation Store |
| `layarkaca21` | `lk21`, `d21` | Search movies from Layarkaca21 |
| `iflix` | `iflx` | Search movies on iflix |
| `trueid` | `tid` | Search movies on TrueID |
| `bandcamp` | `bcamp`, `bandc` | Search music from Bandcamp |
| `bstation` | `bstat`, `blindo` | Search videos from Bilibili/Bstation |
| `komikcast` | `komik`, `comic`, `manga` | Search comics from Komikcast |
| `subreddit` | `subr` | Browse subreddit |
| `ighashtag` | `ighash` | Search Instagram hashtag |
| `findgroup` | `gc`, `publicgc` | Search public WhatsApp groups |
| `nickname` | `nickfind` | Find nickname |

---

## Command Properties

Every command has these properties:

| Property | Description |
|----------|-------------|
| `cooldown` | Seconds before the same user can use it again (requires `--cool-down` flag) |
| `limit` | Uses per reset window (requires limits enabled) |
| `premium` | If `true`, only PREMIUM/OWNER users can use it |
| `restrict` | If `true`, disabled when `--restrict` flag is active |

## Multi-Command

With `--multi-cmd` flag enabled, send multiple commands in one message separated by `&&`:

```
.ping && .stats && .limit
```

## Auto-Correct

With `--auto-correct` flag, the bot automatically executes the closest matching command when you mistype (no confirmation prompt):

```
.pign → executes .ping
```
