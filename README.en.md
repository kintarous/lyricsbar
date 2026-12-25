<div align="center">

<img src="docs/icon.png" width="128" alt="Lyricsbar icon">

# Lyricsbar

**Lyrics for the song you're playing, in sync on your Touch Bar or menu bar.**
<br>
For Spotify, Apple Music, and YouTube Music, on Macs with or without a Touch Bar.

[![Latest release](https://img.shields.io/github/v/release/kintarous/lyricsbar?style=flat-square&label=release&color=2ecc71)](https://github.com/kintarous/lyricsbar/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/kintarous/lyricsbar/total?style=flat-square&label=downloads&color=2ecc71)](https://github.com/kintarous/lyricsbar/releases)
[![MIT License](https://img.shields.io/github/license/kintarous/lyricsbar?style=flat-square&label=license)](LICENSE)
<br>
[![macOS 13+](https://img.shields.io/badge/macOS-13%2B-000000?style=flat-square&logo=apple&logoColor=white)](#requirements)
[![Universal](https://img.shields.io/badge/Intel%20%2B%20Apple%20Silicon-universal-555555?style=flat-square)](#requirements)
[![Touch Bar](https://img.shields.io/badge/Touch%20Bar-optional-555555?style=flat-square)](#requirements)
[![Swift](https://img.shields.io/badge/Swift-5-F05138?style=flat-square&logo=swift&logoColor=white)](Sources/main.swift)
<br>
[![Spotify](https://img.shields.io/badge/Spotify-supported-1DB954?style=flat-square&logo=spotify&logoColor=white)](#features)
[![Apple Music](https://img.shields.io/badge/Apple%20Music-supported-FA243C?style=flat-square&logo=applemusic&logoColor=white)](#features)
[![YouTube Music](https://img.shields.io/badge/YouTube%20Music-supported-FF0000?style=flat-square&logo=youtubemusic&logoColor=white)](#other-players-youtube-music-and-more)

<br>

<a href="https://github.com/kintarous/lyricsbar/releases/latest">
  <img src="https://img.shields.io/badge/⬇%20Download%20Lyricsbar-.dmg-2ecc71?style=for-the-badge" alt="Download Lyricsbar">
</a>

<br><br>

<img src="docs/preview-lyrics.png" alt="Lyricsbar preview: lyrics on the Touch Bar with control buttons" width="100%">

<sub><i>Illustration. The lyrics shown are only an example.</i></sub>

<br><br>

🇬🇧 English · [🇮🇩 Bahasa Indonesia](README.md)

</div>

<br>

## Features

|  |  |
|---|---|
| 🎤 **Synced lyrics** | Lines change right on time, with a Spotify-style slide-up animation, a fade, or no animation |
| 🎙️ **Karaoke** | Words light up one by one like Apple Music, with three "breathing" dots during instrumental breaks. Lyrics are searched in 7 sources at once, and word-timed ones win |
| 🎛️ **Mini Control Strip** | Brightness, volume, mute, ⏮ ⏯ ⏭, right on the Touch Bar |
| 🫧 **Liquid Glass sliders** | A glass capsule knob that grows, turns clear like a lens, and stretches as you drag. Its color follows your system accent color |
| 😀 **Emoji** | One tap brings up the built-in macOS emoji picker and word suggestions |
| ↔️ **Alignment** | Left, center, or right, set separately for the Touch Bar and the menu bar |
| ⏱️ **Per-song offset** | Lyrics too early or too late? Shift them by ±0.5 s, saved per song |
| 🎧 **Spotify, Apple Music, YouTube Music** | Whichever player is playing is used automatically. YouTube Music works through [Meiro](https://github.com/elianiva/meiro), Pear Desktop, or a browser, as do other players that show up in macOS Now Playing |
| 🐠 **Idle wallpaper** | When nothing is playing and the Mac has been idle for a while, the Touch Bar shows an animation: fish, a train, rain, a city at night, aurora, a cat, a dog playing ball, a dino, and more (17 themes), including your own text (a name or initials) in black-and-white dot-matrix letters, and today's weather where you are, in black and white and playable: slide a finger to open an umbrella in the rain, push clouds, wipe away fog, or move the sun. Tap to get the standard buttons back |
| 🌐 **English & Indonesian** | Indonesian when your macOS language or region is Indonesia, English otherwise. You can also pick one in the ♪ menu |
| 🖥️ **Works without a Touch Bar too** | On a Mac without a Touch Bar, Lyricsbar shows the lyrics in the menu bar automatically and hides the Touch Bar-only features |
| 💤 **Stays out of the way** | Returns to the standard Touch Bar when music is paused. When Spotify and Music are closed, the ♪ icon dims but stays put, so the settings are always reachable |
| 🔒 **Private** | No account, no API key, no analytics |

<div align="center">
<img src="docs/preview-slider.png" alt="Liquid Glass brightness slider preview" width="100%">
<br>
<sub><i>Tap ☀︎ or 🔊: a full-width Liquid Glass slider that goes back to the lyrics on its own after 4 seconds.</i></sub>
</div>

## Idle wallpaper

When nothing is playing and your Mac has been idle for a while, the Touch Bar shows the animation you picked. It stays up while you type or click; **tap** the Touch Bar to get the standard buttons back (or choose ♪ › Settings › Close when › *Touched, typing, or clicking*). Choose a theme in ♪ › **Idle wallpaper**; picking a theme shows it on the Touch Bar right away. How long to wait, when it closes, and calm mode live in ♪ › **Settings**.

**Safe for the Touch Bar's OLED screen:** the whole picture shifts by a few pixels from time to time, peak brightness is capped, elements that stay put (temperature, sun, moon, ground line) are dimmed and drift slowly, and after a long time on screen without a touch (1 hour by default; 15 minutes to 4 hours, or never), the animation dims and slows down until you touch it again.

<div align="center">

<img src="docs/wallpapers/text.gif" alt="Your own text wallpaper: black-and-white dot-matrix letters" width="100%">
<sub><i>Your own text: your name or initials in black-and-white dot-matrix letters</i></sub>

<img src="docs/wallpapers/weather-en.gif" alt="Weather wallpaper: rain with an umbrella that follows your finger" width="100%">
<sub><i>Today's weather where you are, over a landscape of volcanoes, rice terraces, and palm trees. The sun follows the real sunrise and sunset times, and the moon shows its real phase. Slide a finger: an umbrella in the rain, clouds you can push, fog you can wipe away, a sun you can nudge</i></sub>

<img src="docs/wallpapers/dino.gif" alt="Dino runner wallpaper" width="100%">
<sub><i>Dino runner: runs into the middle of the bar, then jumps small and large cacti. From a score of 450, birds show up: jump the low ones, duck under the middle ones, let the high ones fly by</i></sub>

<img src="docs/wallpapers/cat.gif" alt="Wandering cat wallpaper" width="100%">
<sub><i>Wandering cat: walks around, chases a butterfly, sits, or naps</i></sub>

<img src="docs/wallpapers/fish.gif" alt="Swimming fish wallpaper" width="100%">
<sub><i>Swimming fish</i></sub>

</div>

<details>
<summary><b>See all 17 themes</b></summary>
<br>

**Your own text**<br>
<img src="docs/wallpapers/text.png" alt="Your own text" width="100%">

**Today's weather**<br>
<img src="docs/wallpapers/weather-en.png" alt="Today's weather" width="100%">

**Swimming fish**<br>
<img src="docs/wallpapers/fish.png" alt="Swimming fish" width="100%">

**Passing train**<br>
<img src="docs/wallpapers/train.png" alt="Passing train" width="100%">

**Rain and lightning**<br>
<img src="docs/wallpapers/rain.png" alt="Rain and lightning" width="100%">

**Clouds and birds**<br>
<img src="docs/wallpapers/sky.png" alt="Clouds and birds" width="100%">

**City at night**<br>
<img src="docs/wallpapers/city.png" alt="City at night" width="100%">

**Flowing particles**<br>
<img src="docs/wallpapers/flow.png" alt="Flowing particles" width="100%">

**Aurora**<br>
<img src="docs/wallpapers/aurora.png" alt="Aurora" width="100%">

**Fireflies**<br>
<img src="docs/wallpapers/fireflies.png" alt="Fireflies" width="100%">

**Matrix rain**<br>
<img src="docs/wallpapers/matrix.png" alt="Matrix rain" width="100%">

**Game of Life**<br>
<img src="docs/wallpapers/life.png" alt="Game of Life" width="100%">

**Wandering cat**<br>
<img src="docs/wallpapers/cat.png" alt="Wandering cat" width="100%">

**Dog playing ball**<br>
<img src="docs/wallpapers/dog.png" alt="Dog playing ball" width="100%">

**Marching ants**<br>
<img src="docs/wallpapers/ants.png" alt="Marching ants" width="100%">

**Snake (autoplay)**<br>
<img src="docs/wallpapers/snake.png" alt="Snake (autoplay)" width="100%">

**Dino runner (autoplay)**<br>
<img src="docs/wallpapers/dino.png" alt="Dino runner (autoplay)" width="100%">

</details>

<sub><i>Rendered straight from the app with <code>--render-wallpaper</code>. The weather data is an example.</i></sub>

## Requirements

- 💻 Any Mac, Intel or Apple Silicon
  - **With a Touch Bar** (MacBook Pro 2016–2022): lyrics, controls, and wallpapers on the Touch Bar
  - **Without a Touch Bar**: lyrics in the menu bar
- 🍎 **macOS 13 Ventura** or later
- 🎵 The **Spotify** or **Music** (Apple Music) desktop app, or another player that shows up in macOS Now Playing, such as [Meiro](https://github.com/elianiva/meiro) for YouTube Music

## Installation

1. **Download** `Lyricsbar-<version>.dmg` from the [Releases](https://github.com/kintarous/lyricsbar/releases/latest) page.
2. **Open** the DMG, then **drag Lyricsbar** onto the **Applications** icon.
3. **Launch** Lyricsbar, allow access to Spotify/Music, and play a song. 🎶

> [!IMPORTANT]
> **The first time you open it, macOS will block Lyricsbar** ("Apple could not verify…"). This is normal for a free app that isn't signed with an Apple Developer certificate. To open it:
>
> 1. Open Lyricsbar once, then close the warning.
> 2. Go to **System Settings › Privacy & Security** and scroll to **Security**.
> 3. Click **Open Anyway** next to the message about Lyricsbar, enter your Mac password, then click **Open Anyway** again.
>
> You only need to do this once. After that, Lyricsbar opens like any other app.

<details>
<summary>Alternative: using Terminal</summary>

```bash
xattr -dr com.apple.quarantine /Applications/Lyricsbar.app
```
</details>

### Updating to a new version

1. Quit Lyricsbar from the **♪ › Quit** menu.
2. Download the latest DMG, drag Lyricsbar to **Applications**, and choose **Replace**.
3. Open Lyricsbar again. macOS may ask for **Open Anyway** and Spotify/Music access once more for the new version.

Your settings, per-song offsets, and saved lyrics are kept.

## How to use

Every setting lives in the **♪** icon in the menu bar. Can't see the icon? Open Lyricsbar again from Applications or Spotlight: the icon appears and its menu opens right away.

<details>
<summary><b>The ♪ menu</b></summary>

| Menu | What it does |
|---|---|
| Show lyrics in menu bar | Only on Macs without a Touch Bar: turns the menu bar lyrics on or off (on by default) |
| Offset −0.5 / +0.5 / Reset | Shifts the lyrics timing for this song. **+** = earlier, **−** = later |
| View lyrics and submitter… | Unison lyrics only: opens the song's page and who submitted the lyrics |
| Search lyrics again | Looks up the lyrics for this song again |
| Open your lyrics folder… | Where you put your own `.lrc` files |
| Lyrics animation | Slide up, fade, no animation, or Karaoke (songs without word timing still slide up) |
| Lyrics alignment | Left, center, or right, separately for the Touch Bar and the menu bar |
| Idle wallpaper | Pick a theme (it previews right away), your own text, and the weather location |
| Language | Same as system, Bahasa Indonesia, or English |
| Settings | **Wallpaper:** show after the Mac is idle (30 seconds–5 minutes), close when (touch only, or also typing/clicking), calm mode (15 minutes–4 hours, or never). **Lyrics:** also show lyrics in the menu bar, lyrics width in the menu bar (narrow, medium, wide). **Menu bar icon:** hide when Spotify & Music are closed. The Wallpaper section (including *keep showing when Spotify & Music are closed*) only appears on Macs with a Touch Bar |
| Open at login | Starts Lyricsbar automatically when you log in |
</details>

<details>
<summary><b>Touch Bar buttons</b></summary>

| Button | What it does |
|---|---|
| Player logo | Opens the player app in use |
| 😀 | Shows the Touch Bar of the app you're using (emoji picker and word suggestions). The lyrics come back on their own after 8 seconds without typing |
| ☀︎ / 🔊 | Brightness / volume slider. Goes back to the lyrics after 4 seconds, or tap **Done** |
| 🔇 | Mute |
| ⏮ ⏯ ⏭ | Previous track, play/pause, next track |
</details>

## Other players (YouTube Music and more)

Besides Spotify and Music, Lyricsbar reads macOS **Now Playing**, the song info also shown in Control Center. So lyrics also show up for other players, such as:

- [**Meiro**](https://github.com/elianiva/meiro) and **Pear Desktop** for YouTube Music,
- **YouTube Music in a browser** (Chrome, Safari, Arc, Edge, Brave, Firefox, and others).

No setup or extra permissions needed. The play/pause, previous, and next buttons on the Touch Bar control that player too.

- From a browser, only tracks with album info count as songs. YouTube Music fills in the album and regular YouTube videos don't, so watching a video doesn't bring up lyrics.
- YouTube-style titles are tidied up before the lyrics search: "Artist - Song (Official Video)" becomes "Song", and "ArtistVEVO" or "Artist - Topic" becomes "Artist".
- Since macOS 15.4, Apple only gives Now Playing data to its own programs. So Lyricsbar reads it through a small program running inside macOS's built-in `/usr/bin/perl` (shown as a `perl` process in Activity Monitor, about 12 MB of RAM). If Apple closes this route, other players stop being read, but Spotify and Music keep working as usual.

## Where do the lyrics come from?

Local files always come first: `~/Music/Lyricsbar/` (and `~/Music/LyricsX/` if you used LyricsX before), named `Title - Artist.lrc`.

Otherwise all online sources are searched **at the same time**, and Lyricsbar picks the best result: lyrics with word-level timing (for the Karaoke animation) first, then line-synced lyrics. Between two of the same kind, the order below decides:

1. 🎤 [**lrc.red**](https://lrc.red): lyrics with word-level timing
2. 🍎 [**BetterLyrics**](https://github.com/better-lyrics/better-lyrics): word-timed lyrics from the Better Lyrics server
3. ➕ **LyricsPlus**: word-timed lyrics from Apple Music, QQ Music, or Deezer through the LyricsPlus server
4. 🤝 [**Unison**](https://unison.betterlyrics.org): community lyrics from Better Lyrics, often with word-level timing. The submitter's name shows in the ♪ menu, and **View lyrics and submitter…** opens the song's page
5. 🌐 [**LRCLIB**](https://lrclib.net): a free, open lyrics database
6. 🎵 **KuGou**: a Chinese music service with many Asian songs
7. 🌏 **NetEase Cloud Music**: a fallback with many Asian songs

> [!NOTE]
> BetterLyrics and LyricsPlus are unofficial third-party servers that can stop working at any time. If one is down, the other sources are still used.

> [!TIP]
> Can't find your song? Make your own `.lrc` file (for example with [LRCGET](https://github.com/tranxuanthang/lrcget)), save it via ♪ › **Open your lyrics folder…**, then click **Search lyrics again**. Even better, upload it to LRCLIB so it helps others too.

## Privacy

- No servers, analytics, or data collection.
- To find lyrics, the song's **title, artist, album, and duration** are sent to all the online sources above. Lyrics that are found are saved in `~/Library/Caches/local.touchbarlyrics/`.
- If you use the **Today's weather** wallpaper, your MacBook's location (rounded to about 1 km) is sent to [Open-Meteo](https://open-meteo.com) to get the weather, and the city name is looked up through Apple. You can also set a city yourself in the ♪ menu without granting Location access.
- The permission Lyricsbar asks for is **Automation**, to read the song and playback position from Spotify/Music. Brightness and volume work without extra permissions. **Location** is only requested when you choose the weather wallpaper with automatic location.
- Other players are read from macOS Now Playing without extra permissions, and that data goes nowhere except the lyrics search above.

## Limitations

- The Touch Bar display uses private Apple APIs (like LyricsX, Pock, and MTMR do). A future macOS update could break it.
- Other players (YouTube Music and more) are read through a workaround that Apple could close in a future macOS update. See [Other players](#other-players-youtube-music-and-more).
- While lyrics are shown, the standard Control Strip is hidden and replaced by Lyricsbar's mini version.
- On notched MacBooks with many menu bar icons, macOS may hide the menu bar lyrics when there isn't enough room. Choose ♪ › Settings › Lyrics width in menu bar › *Narrow*.
- When a song is paused or stopped for more than 5 seconds, the menu bar lyrics are hidden on purpose, leaving just the ♪ icon. They come back as soon as the song plays.
- Volume can't be changed when sound goes out over HDMI. This is a macOS limitation; the button is shown grayed out.
- Lyrics accuracy depends on the source. Use the offset to fine-tune.

## Building from source

Requires the Xcode Command Line Tools (`xcode-select --install`).

```bash
git clone https://github.com/kintarous/lyricsbar.git
cd lyricsbar
./build.sh install
```

<details>
<summary>Other commands</summary>

| Command | Result |
|---|---|
| `./build.sh` | `build/Lyricsbar.app` (universal) |
| `./build.sh install` | Builds and installs to `/Applications` |
| `./build.sh release` | `dist/Lyricsbar-<version>.dmg` and `.zip` for GitHub Releases |

The version comes from `CFBundleShortVersionString` in `Info.plist`.

To test the lyrics lookup without playing a song:

```bash
build/Lyricsbar.app/Contents/MacOS/Lyricsbar --lookup "Title" "Artist" 240
```

To render a wallpaper to a PNG without the Touch Bar (start second, frame count, seconds between frames):

```bash
build/Lyricsbar.app/Contents/MacOS/Lyricsbar --render-wallpaper dino 4 10 0.06 dino.png
```
</details>

## Version history

| Version | Changes |
|---|---|
| [**2.2**](https://github.com/kintarous/lyricsbar/releases/tag/v2.2) | Ignore Now Playing events from voice notes (Voice Memos, WhatsApp, and other messaging/call apps) so lyrics don't appear when playing voice messages. Fixed **Search from another source** (formerly *Search lyrics again*) to skip previously used sources like LyricsX files and cycle through alternative sources |
| [**2.1**](https://github.com/kintarous/lyricsbar/releases/tag/v2.1) | Redesigned weather wallpaper: a Jogja city silhouette (Tugu, mosque, hotels, houses, palm trees) on the left and Merapi–Merbabu on the right, with volcano smoke, city lights and cars at night, and a sun and moon that move with the clock. Darker and crisper, without the haze and specks that looked like a dirty screen, so it saves battery |
| **2.0** (released with 2.1) | **In-app Automatic Updates**: automatic background update checks and seamless 1-click in-place app updates without manual uninstall/reinstall. New **Clear all lyrics cache…** menu under Settings › Storage. Lyrics accuracy improvements: download Apple Music TTML (`.ttml`) files from lrc.red and enforce strict artist & title matching in LRCLIB to prevent wrong song matches |
| [**1.9**](https://github.com/kintarous/lyricsbar/releases/tag/v1.9) | New lyrics animation: Apple Music-style Karaoke. Words light up one by one, lines switch instantly, and three "breathing" dots show during instrumental breaks. Lyrics are now searched in 7 sources at once (lrc.red, BetterLyrics, LyricsPlus, Unison, LRCLIB, KuGou, NetEase), and the best is picked automatically: word-timed first, then line-synced |
| [**1.8**](https://github.com/kintarous/lyricsbar/releases/tag/v1.8) | Lyrics for other players through macOS Now Playing: YouTube Music in Meiro, Pear Desktop, or a browser, and more. The Touch Bar play/pause and track buttons work with them too, and YouTube-style titles are tidied up so the lyrics are found |
| [**1.7.2**](https://github.com/kintarous/lyricsbar/releases/tag/v1.7.2) | The ♪ icon in the menu bar moved to the right of the lyrics, so it stays put when the lyrics appear or hide. Lyrics alignment is now set separately for the Touch Bar and the menu bar, in one ♪ › Lyrics alignment menu |
| [**1.7.1**](https://github.com/kintarous/lyricsbar/releases/tag/v1.7.1) | The menu bar lyrics hide when a song is paused or stopped for more than 5 seconds, leaving just the ♪ icon, so they don't take up room and push other icons aside. The lyrics come back as soon as the song plays |
| [**1.7**](https://github.com/kintarous/lyricsbar/releases/tag/v1.7) | Weather wallpaper with a landscape of volcanoes, rice terraces, and palm trees. The sun follows the real sunrise and sunset times, the moon shows its real phase, and the sky changes from dawn to night. All wallpapers are lighter since they no longer convert colors every frame |
| [**1.6**](https://github.com/kintarous/lyricsbar/releases/tag/v1.6) | New wallpaper: a dog playing ball. It chases, grabs, and carries the ball, does a play bow, then nudges the ball again, even jumping to catch it when tossed straight up. 17 themes now |
| [**1.5.1**](https://github.com/kintarous/lyricsbar/releases/tag/v1.5.1) | The ♪ icon no longer disappears when Spotify and Music are closed: it dims but stays put, and opening Lyricsbar again from Applications opens its menu right away. A hidden icon now comes back after the app is reopened. New options: hide the icon, and keep the wallpaper when the players are closed |
| [**1.5**](https://github.com/kintarous/lyricsbar/releases/tag/v1.5) | Much easier on the battery: the menu bar lyrics no longer keep the CPU busy (about 55% down to about 1% while paused), the player is checked less often when nothing is playing, and the wallpapers are up to 2–3 times lighter with the same look |
| [**1.4**](https://github.com/kintarous/lyricsbar/releases/tag/v1.4) | Works on Macs without a Touch Bar: the lyrics show up in the menu bar automatically, the toggle sits in the main menu, and Touch Bar-only features are hidden. A lyrics width option for the menu bar (narrow, medium, wide) for notched MacBooks |
| [**1.3**](https://github.com/kintarous/lyricsbar/releases/tag/v1.3) | The wallpaper stays up while you type and only closes when you touch the Touch Bar (configurable). OLED protection: pixel shift, capped brightness, dimmed static elements, and a calm mode with a choice of timings. Chrome-style dino runner: runs into the middle, jumps small and large cacti, and dodges birds at three heights. New Settings menu |
| [**1.2**](https://github.com/kintarous/lyricsbar/releases/tag/v1.2) | Idle Touch Bar wallpaper with 16 themes, including your own text in black-and-white dot-matrix letters and today's weather that you can play with using your finger. English language (follows your macOS language or region, or pick it in the ♪ menu) and an English README |
| [**1.1**](https://github.com/kintarous/lyricsbar/releases/tag/v1.1) | Liquid Glass brightness and volume sliders (glass capsule knob, thin track in the system accent color), with touch animations: springy growth, lens-like clarity, and stretching on fast drags |
| [**1.0**](https://github.com/kintarous/lyricsbar/releases/tag/v1.0) | First release: synced lyrics for Spotify and Apple Music, mini Control Strip, emoji button, lyrics animation and alignment, per-song offset, sleep mode |

## Credits

- Lyrics: [lrc.red](https://lrc.red), BetterLyrics, LyricsPlus, [Unison](https://unison.betterlyrics.org) and its submitters, [LRCLIB](https://lrclib.net), KuGou, and NetEase Cloud Music
- Weather: [Open-Meteo](https://open-meteo.com)
- App icon: <a href="https://www.flaticon.com/free-icon/music-book_4675527" title="music book icons">Music book icons created by Magnific - Flaticon</a> (Flaticon License, free with attribution)

Lyricsbar isn't affiliated with Spotify, Apple, or Google. Spotify, Apple Music, YouTube Music, and Touch Bar are trademarks of their respective owners.

## License

[MIT](LICENSE) © 2026 kintarous

The MIT License covers the Lyricsbar code. The app icon has its own license from its creator (see [Credits](#credits)).

<div align="center">
<br>
<sub>Made with ♪ for the Touch Bar that too often gets ignored.</sub>
</div>
