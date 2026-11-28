<p align="center">
  <img src="screenshots/logo.png" alt="ZephPull Logo" width="96" />
</p>

<h1 align="center">ZephPull</h1>
<p align="center">
  <strong>Lightweight, ultra-fast native Windows media downloader powered by Rust, yt-dlp, gallery-dl, and FFmpeg.</strong>
</p>

---

## Screenshots

| Home View | History View |
| :---: | :---: |
| ![ZephPull Home](screenshots/home_ui.jpg) | ![ZephPull History](screenshots/history_ui.jpg) |

---

## Download & Run

1. Download **`ZephPull.exe`** directly from this repository.
2. Double-click **`ZephPull.exe`** — no installer required.
3. If `yt-dlp.exe` is not already on your system `PATH`, click **`Install yt-dlp`** in the top bar for one-click setup.
4. *(Optional)* Install **FFmpeg** (`winget install Gyan.FFmpeg`) for 1080p/4K/8K stream merging, MP3/FLAC conversion, and in-app audio playback.

---

## Key Features
- **Instant Preview & Quality Selection**: Paste any link to preview its thumbnail, title, duration, and every available resolution (`144p` up to `4K/8K 60fps`), plus `MP4`, `MKV`, `WEBM`, `MP3`, `M4A`, `OPUS`, `WAV`, `FLAC`.
- **In-App Image Viewer & Audio Player**: View images/thumbnails and listen to audio directly inside ZephPull without opening external apps; launch **VLC**, **MPV**, or any custom `.exe` player for large videos (with automatic audio+video stream sync).
- **Fast Multi-Fragment Downloads**: Parallel fragment downloading (`--concurrent-fragments 8`) with real-time progress, speed, and ETA.
- **Smart Platform Fallbacks**:
  - **YouTube, Instagram, Facebook, X/Twitter, Reddit, Vimeo, Snapchat, Twitch, Dailymotion, SoundCloud, LinkedIn** (+ 1,750+ `yt-dlp` & `gallery-dl` sites)
  - **TeraBox / 1024terabox**: Public share-link resolver
  - **Pinterest**: Video pins + full-resolution image pins
  - **Spotify**: Extracts track metadata → matches & downloads from YouTube Music
  - **Netflix**: Searches Internet Archive (`archive.org`) for legal open-source matches + optional official YouTube trailer
  - **TikTok (India / Geo-Blocked)**: Built-in Proxy & Browser Cookies support in Settings
- **Save Anywhere & Local History**: Pick your output folder right on the Home screen and browse/re-pull past downloads from the History tab.
