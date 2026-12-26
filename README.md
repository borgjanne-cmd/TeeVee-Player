<div align="center">

<img src="docs/screenshots/icon.png" width="96" height="96" alt="TeeVee Player Logo" />

# TeeVee Player

### The fast, sleek, native IPTV player for Windows 10 & 11

[![Microsoft Store](https://img.shields.io/badge/Microsoft%20Store-Get%20App-0284c7?style=for-the-badge&logo=microsoft)](https://apps.microsoft.com/detail/9P408HBRG545)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011%20(64--bit)-0ea5e9?style=for-the-badge&logo=windows)](https://apps.microsoft.com/detail/9P408HBRG545)
[![Model](https://img.shields.io/badge/Free%20%2B%20Pro-One--Time%20Upgrade-10b981?style=for-the-badge)](https://apps.microsoft.com/detail/9P408HBRG545)
[![Privacy](https://img.shields.io/badge/Ads%20%26%20Tracking-None-6366f1?style=for-the-badge)](https://apps.microsoft.com/detail/9P408HBRG545)

<br/>

[📥 **Get it from Microsoft Store**](https://apps.microsoft.com/detail/9P408HBRG545) &nbsp;&bull;&nbsp;
[🌐 **Official Website**](https://teevee-player.netlify.app) &nbsp;&bull;&nbsp;
[📝 **Changelog**](CHANGELOG.md) &nbsp;&bull;&nbsp;
[🇫🇮 **Suomeksi**](KAYTTOOHJE.md)

</div>

---

## 📸 Screenshots

### 📺 Live TV, Movies & Playback View
Clean dark interface with instant channel surfing, hardware-accelerated playback, and intuitive bottom controls:

![TeeVee Player Playback View](docs/screenshots/player_image1.png)

<br/>

### 📅 Multi-Channel EPG `[PRO]`, Customization `[PRO]` & Live DVR `[PRO]`
Explore 7-day group schedules side-by-side, reorder and PIN-lock your channels, or inspect EPG details and record live streams directly to disk:

| 📅 Multi-Channel TV Guide (EPG) `[PRO]` | 🔒 Channel Customization & PIN `[PRO]` | ⏺️ Live TV Info & DVR Recording `[PRO]` |
|:---:|:---:|:---:|
| <img src="docs/screenshots/epg_image2.png" width="300" alt="Multi-Channel TV Guide EPG Timeline" /> | <img src="docs/screenshots/settings_image4.png" width="300" alt="Channel and Group Customization & Parental Lock" /> | <img src="docs/screenshots/info_image3.png" width="300" alt="Live TV Channel Details and DVR Recording" /> |

---

## 💎 Free vs. Pro

Start using TeeVee Player completely **free** with **no ads, no tracking, and no time limits**. Unlock power-user tools anytime with a **single one-time Pro purchase** inside the app via Microsoft Store—no subscriptions, and your license is tied to your Microsoft account across all your Windows PCs.

| Feature | TeeVee Player Free | TeeVee Player Pro (One-Time Purchase) |
| :--- | :---: | :---: |
| **Playlists (M3U / M3U8 URL, Local File, Xtream Codes)** | 1 custom playlist (+ replace demo) | **Unlimited playlists** |
| **XMLTV Program Guide (EPG)** | 1 source (Now / Next + background refresh) | **Unlimited sources + Multi-Channel 7-Day Timeline** |
| **Live TV, Movies, Series & 7-Day Catchup** | ✅ Included | ✅ Included |
| **Instant Search, Favorites, Watch History & Resume** | ✅ Included | ✅ Included |
| **Direct3D11 4K GPU Acceleration, F11 Fullscreen & F10 Mini** | ✅ Included | ✅ Included |
| **Built-in Subtitles (`DVB`, `Teletext`, `SRT`, `WebVTT`) & Trailers** | ✅ Included | ✅ Included |
| **Backup & Restore Settings/Playlists/Ordering (`.json`)** | ✅ Included | ✅ Included |
| **Multi-Channel EPG Timeline Grid + Posters & Synopses** | — | ✅ **PRO** |
| **Channel & Group Customization (Reorder, Rename, Hide) & PIN Lock** | — | ✅ **PRO** |
| **Local Live TV DVR Recording & Scheduling (`.ts`)** | — | ✅ **PRO** |
| **Picture-in-Picture (PiP) Dual-Stream Floating Window** | — | ✅ **PRO** |
| **Chromecast / Google Cast Wireless Streaming with Subtitles** | — | ✅ **PRO** |
| **OpenSubtitles On-the-Fly Search & Download** | — | ✅ **PRO** |
| **All Future Pro Updates Included (No Subscriptions)** | — | ✅ **Included** |

> 💡 **Note:** In-app Microsoft Store Pro purchases are available only in the **Microsoft Store installation**.

---

## ✨ Key Features

- **⚡ Native Desktop Performance & Instant Startup:**
  - Built with **Kotlin + JetBrains Compose Multiplatform Desktop**—no sluggish browser/Electron wrapper.
  - Powered by **LibVLC 3.0.24** with native **Direct3D11 GPU hardware acceleration** for smooth 4K playback and minimal CPU load.
  - **Fast startup & memory:** Parallelized background initialization (`Dispatchers.IO`) and local SQLite indexing filter 50,000+ items effortlessly. Remembers your preferred window size and position automatically between sessions.

- **📺 Complete IPTV & Media Protocol Support:**
  - Seamlessly streams **HLS (`.m3u8`), MPEG-TS, RTMP, RTSP**, and direct video files (`MP4`, `MKV`, `AVI`) via **M3U URLs, local files, or Xtream Codes API**.
  - Dedicated **channel zapping buttons (`|◄` / `►|`)** for instant live channel hopping.
  - Background playlist and EPG synchronization plus `.json` backup export/import preserving custom channel ordering.

- **📅 Electronic Program Guide (EPG) & Multi-Channel Timeline `[PRO]`:**
  - Free includes 1 XMLTV source showing Now/Next progress bars directly in the channel list.
  - **`[PRO]` Multi-Channel Timeline Guide:** Dedicated desktop window for any Live TV group with side-by-side channel columns, 7-day schedule browser, automatic program artwork (Wikipedia, TVMaze, Cinemeta), synopses, catchup playback, and a one-click **"Now"** button.

- **⏺️ Local Live TV DVR Recording & Scheduling (`.ts`) `[PRO]`:**
  - Record live broadcasts instantly from the player bar, channel info dialog, or EPG guide directly to local `.ts` files.
  - Schedule upcoming broadcasts straight from the Multi-Channel TV Guide (`REC`).
  - Integrated stream relay lets you watch and record the same channel simultaneously without interruptions, even on single-connection IPTV accounts, while preventing Windows sleep during active recordings.

- **🔒 Channel & Group Customization & Parental Control `[PRO]`:**
  - Full drag-and-drop reordering with smooth list auto-scrolling and quick position buttons.
  - Fast batch management with Shift-multiselect to hide, move, or reset multiple items at once.
  - Rename channels and groups, or lock sensitive categories with a 4-digit **Parental PIN**.

- **🍿 Movies, Series, Trailers & Subtitles:**
  - Rich VOD details dialog with synopsis, cover artwork, one-click official trailers in your browser, and exact-second playback resume.
  - **Built-in Subtitles (Free):** Full support for embedded **DVB, Teletext, SRT, and WebVTT** tracks with quick timing sync controls.
  - **`[PRO]` OpenSubtitles Search:** Search and download external subtitles on the fly for movies, series, and Chromecast playback.

- **⏪ 7-Day Catchup TV (Archive / Timeshift):**
  - Watch previously aired programs on supported channels with full seek controls (Xtream Codes & Flussonic).

- **🖼️ Picture-in-Picture (PiP) & Dual-Stream Playback `[PRO]`:**
  - Watch two channels simultaneously in an independent, always-on-top floating PiP window.
  - Freely resizable by dragging the corner handle (`///`) or toggling compact (`480×330`) and large (`720×480`) presets.
  - Dedicated independent volume/mute controls and one-click channel swap (`⇄` or `S` when the PiP window is focused).

- **📡 Google Cast & Chromecast Support `[PRO]`:**
  - Cast live TV channels, movies, or series directly to **Chromecast, Android TV, Google TV, and Nest Hub**.
  - On-demand local mDNS discovery and built-in WebVTT media server for synchronized subtitles on TV.

- **🖥️ Desktop Polish & Privacy:**
  - One-click Fullscreen (`F11` / `F`), Compact Mini-Player (`F10`), automatic cursor auto-hide over video, aspect ratio cycling (`16:9`, `4:3`, `16:10`, `21:9`, `Fill`, `Default`), and Windows sleep prevention during playback.
  - **Private & Ad-Free:** No ads, no tracking SDKs, no telemetry, and no cloud accounts. All playlists and credentials stay strictly local in `%LOCALAPPDATA%\TeeVeePlayer`.

---

## 🛡️ Security & Microsoft Store Distribution

TeeVee Player is an **independent Windows desktop project** distributed directly through the official **Microsoft Store**:
- **Signed by Microsoft:** Every package is verified and signed by Microsoft (`MSIX`)—no Windows SmartScreen warnings.
- **Clean Install & Uninstall:** Installs cleanly in one click with bundled LibVLC and runtime dependencies, and removes cleanly without leaving system clutter.
- **Seamless Updates:** Microsoft Store delivers updates safely in the background, and TeeVee Player's built-in update indicator notifies you right in the top bar whenever a new version is ready.

---

## ⌨️ Keyboard Shortcuts

| Shortcut | Action |
|:---:|---|
| <kbd>Space</kbd> / <kbd>K</kbd> | Play / Pause |
| <kbd>Left</kbd> / <kbd>J</kbd> | Seek backward 10 seconds |
| <kbd>Right</kbd> / <kbd>L</kbd> | Seek forward 10 seconds |
| <kbd>Up</kbd> | Increase volume (+5%) |
| <kbd>Down</kbd> | Decrease volume (-5%) |
| <kbd>M</kbd> | Toggle Mute |
| <kbd>A</kbd> | Cycle audio tracks |
| <kbd>S</kbd> | Cycle subtitle tracks *(in main window)* / Swap main & PiP channels *(when PiP window is active)* |
| <kbd>C</kbd> | Cycle aspect ratio (Default, 16:9, 4:3, 16:10, 21:9, Fill) |
| <kbd>F11</kbd> / <kbd>F</kbd> | Toggle Fullscreen |
| <kbd>F10</kbd> | Toggle Compact Mini-Player |
| <kbd>Esc</kbd> | Exit fullscreen, compact mode, close dialogs, or close PiP window |

---

## 🚀 Getting Started

### 1. Install in One Click from Microsoft Store
1. Open [**TeeVee Player on Microsoft Store**](https://apps.microsoft.com/detail/9P408HBRG545).
2. Click **Get** / **Install**. The signed MSIX package includes everything needed (no external Java or VLC setup required).
3. Launch **TeeVee Player** from your Start menu.

### 2. Connect Your Playlist
1. Click **+ Add Playlist** (or try the built-in Demo TV channels first).
2. Choose your source:
   - **M3U / M3U8 URL:** Paste your IPTV provider's playlist URL.
   - **Local File:** Select a `.m3u` or `.m3u8` file from your PC.
   - **Xtream Codes:** Enter Server URL, Username, and Password for Live TV, Movies, Series, and Catchup.
3. Enjoy smooth playback—and optionally unlock Pro tools anytime from inside the app via Microsoft Store.

---

## 🌐 Supported Languages

TeeVee Player detects your Windows language automatically and lets you switch anytime in Settings:
- 🇬🇧 **English**
- 🇫🇮 **Suomi**
- 🇸🇪 **Svenska**

---

## 💻 System Requirements

- **Operating System:** Windows 10 (64-bit) or Windows 11 (64-bit)
- **Processor:** Modern dual-core x64 CPU (Intel / AMD)
- **Memory:** 4 GB RAM (8 GB recommended for 4K streams)
- **Storage:** ~300 MB free disk space (additional space required if using local DVR recording)
- **Display:** 1280×720 minimum resolution (Full HD or 4K recommended)
- **Network:** Broadband Internet connection for live and VOD streaming

---

## 💬 Contact, Privacy & Support

Have questions, feedback, or feature suggestions?
- 🛒 **Microsoft Store:** [TeeVee Player Store Page](https://apps.microsoft.com/detail/9P408HBRG545)
- 🌐 **Official Website:** [teevee-player.netlify.app](https://teevee-player.netlify.app)
- 🔒 **Privacy Policy:** [teevee-player.netlify.app/privacy.html](https://teevee-player.netlify.app/privacy.html#en)
- ✉️ **Email Support:** [teevee.jannejb@gmail.com](mailto:teevee.jannejb@gmail.com)

<br/>

<div align="center">

*Built with [JetBrains Compose Multiplatform](https://www.jetbrains.com/lp/compose-multiplatform/) & [LibVLC / VideoLAN](https://www.videolan.org/).*

</div>

<!-- latest-release: v.2.0.5.0 -->
