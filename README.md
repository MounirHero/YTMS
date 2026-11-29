# YTMS

YouTube and YouTube Music on the PS5, in one app.

This started as the YouTube tile inside PS Play, but it got big enough that I pulled it out and rewrote it as its own
app. Nothing is shared with PS Play anymore: own executable, own helper, own data folder. If you used the old PYMS
build, this is the same idea, just a lot more finished.

![YTMS search](screenshots/04-search.png)

| | |
|---|---|
| Title ID | `YTMS00000` |
| Version | 1.08, first stable release |
| Tested on | PS5 fat (launch model), firmware 4.00, ShadowMountPlus |
| Settings and log | `/data/ytms` (log: `/data/ytms/log/app.log`) |
| Licence | GPL-3.0-or-later |

This is the first stable release, I use it every day on my console and YouTube and YouTube Music both work well.
If something still breaks please open an issue and attach `app.log` (the previous launch is kept as
`app.prev.log`), it makes things much easier to track down. YouTube also changes stuff on their side now and then,
so if a page suddenly stops loading thats probably why, just report it.

YTMS is an unofficial client, not affiliated with Google or YouTube in any way. YouTube and YouTube Music are
trademarks of Google LLC.

## What you get

When the app opens you pick YouTube or YouTube Music. You can jump between the two at any time with OPTIONS, and
whatever is playing just keeps playing. You only sign in once for both.

**YouTube**
- Layout close to the real thing: top bar, guide on the left, chips, a 4 column grid and shelves.
- Home, Subscriptions, Trending, and the topic pages (Music, Gaming, News, Sports, Live, Learning, Fashion & Beauty,
  Podcasts).
- Search with suggestions and filters, channels with all there tabs, playlists, Shorts.
- Your stuff: your channel, history, playlists, Watch later, liked videos, and uploading your own videos.

**Player**
- 144p up to 2160p, you can change quality while the video plays. 60 fps versions show up as their own
  entries (1080p60, 720p60...), so you can pick 60 or 30 when a video has both.
- Captions, including the automatic ones and auto-translate.
- Speed from 0.5x to 2x (the pitch stays normal), dubbed audio tracks, chapters, live streams.
- Description, comments, up next and autoplay. Circle cancels the "up next" countdown.
- Circle while watching puts the video in a small window so you can keep browsing.
- Volume button in the player, or just push the right stick up/down anywhere while something is playing.

**No ads.** The app simply never asks YouTube for them. SponsorBlock is built in too and skips sponsor segments
inside videos, you choose which categories in Settings (or turn it off).

**YouTube Music**
- Home with moods, Explore, Library, search, albums, artists, playlists, radios.
- Your liked songs and playlists from your account.
- Full player with queue, lyrics, shuffle, repeat and volume, plus a small player bar at the bottom while you
  browse.

**Account**
- Sign in with Google's "enter this code on another device" page. Open google.com/device on your phone (or scan the
  QR code on the TV) and type the code. Your password is never typed on the console.
- What you watch goes into your real YouTube history, so recomendations follow you. You can turn this off.
- Upload videos from a USB drive or from your PS5 captures, with title, description and visibility.

**Languages**
- Interface in 14 languages: Italian, Spanish, French, German, Portuguese, Russian, Ukrainian, Polish, Dutch,
  Turkish, Japanese, Korean, Simplified and Traditional Chinese, and English. YouTube content in 34.
- Titles and comments show properly in Latin, Greek, Cyrillic, Japanese, Chinese and Korean, emoji included.
- The on-screen keyboard handles accents, Cyrillic, Greek, Korean, and Japanese typed in romaji. If you prefer the
  PS5's own keyboard, press the touchpad in any text field.

## Screenshots

| | |
|---|---|
| ![Start](screenshots/01-start.png) | ![Home](screenshots/02-home.png) |
| Pick the service at start | YouTube, a topic page |
| ![Guide](screenshots/03-guide.png) | ![Search](screenshots/04-search.png) |
| The guide | Search with filters |
| ![Channel](screenshots/05-channel.png) | ![Player](screenshots/06-player.png) |
| A channel | Player, with the volume slider open |
| ![Player options](screenshots/07-player-options.png) | ![Description and comments](screenshots/08-description-and-comments.png) |
| Quality, captions, speed | Description and comments |
| ![Small player](screenshots/09-small-player.png) | ![YouTube Music](screenshots/10-music-home.png) |
| Small player while browsing | YouTube Music home |
| ![Music search](screenshots/11-music-search.png) | ![Music player](screenshots/12-music-player.png) |
| Music search | Music player and queue |
| ![Sign-in](screenshots/13-sign-in.png) | ![Settings](screenshots/14-settings.png) |
| Sign in with a code or QR | Settings |
| ![Search and keyboard](screenshots/15-search-and-keyboard.png) | ![Japanese](screenshots/16-japanese.png) |
| Keyboard and suggestions | Japanese interface |

![Languages](screenshots/17-languages.png)

## Install

You need a jailbroken PS5 and something that mounts `.ffpkg` images. I use **ShadowMountPlus**, which picks them up
from `/data/homebrew` and from USB drives (`/mnt/usb0` to `/mnt/usb3`).

1. Grab `YTMS00000.ffpkg` from the [Releases](../../releases) page.
2. Copy it to `/data/homebrew/` (or the root of a USB drive) over FTP.
3. ShadowMountPlus adds YTMS to the Home screen. Done.

To update, close YTMS and replace the `.ffpkg` with the new one. Your settings and sign-in stay where they are.

The release also has `YTMS00000.zip`, which is the same app as a plain folder if you'd rather install it that way.
The [`YTMS00000`](YTMS00000) folder in this repo is that app too, minus `sce_module/libc.prx`. That one is Sony's
library so I don't keep it in the repo, its only inside the downloads.

## First start

1. Pick YouTube or YouTube Music, then **Sign in** top right (or Settings > Sign in).
2. On your phone or PC open **google.com/device**, or just scan the QR code, and type the code from the TV.
3. Confirm with your Google account. YTMS notices by itself and signs you in for both services.

You can also skip sign-in completly, browsing and watching work fine without an account.

## The helper

The app folder has a small payload, `helper/ytms-helper.elf`. Its only job is reading USB drives and your captures
for the Upload page, because the app's sandbox can't see them. It's read-only, and YTMS only sends it to the ELF
loader (port 9021) when you press △ on the Upload page. If you never upload anything you never need it.

## Thanks

- **BlackBearReloaded** for ps5-homebrew-ui and the native app boilerplate. The whole UI and the console runtime
  sit on top of that.
- **FFmpeg**, **libcurl** and **OpenSSL**, through the PacBrew packages, for playback and network.
- **Inter**, **Noto Sans CJK** and **Noto Emoji** fonts (SIL Open Font License).
- **SponsorBlock** and its community for the sponsor segment data.
- **SvenGDK** for UFS2Tool, which builds the `.ffpkg` image.
- Project Nayuki for the QR code generator, and Dave Gamble for cJSON.

Made by **InsideMatrixDEV** ([@InsideMatrixDEV](https://x.com/InsideMatrixDEV)).
