<div align="center">

# ▶ YT Converter

**Download YouTube videos and music in one click — no Python, no setup, nothing to install.**

[![Windows](https://img.shields.io/badge/Windows-10%2F11-blue?logo=windows&logoColor=white)](https://github.com)
[![Free](https://img.shields.io/badge/Free-100%25-22C55E?logoColor=white)](https://github.com)
[![No install](https://img.shields.io/badge/No%20install-just%20run-3B82F6)](https://github.com)

*Made by **Mohamed Taieb** · [mohamed.taieb.gl@gmail.com](mailto:mohamed.taieb.gl@gmail.com)*

</div>

---

## ⬇️ Download

Go to the [**Releases**](../../releases/latest) tab → download **`YT-Converter.exe`**

> No Python. No pip. No dependencies. Just the `.exe`.

---

## 🚀 First Launch

1. **Double-click** `YT-Converter.exe`
2. On the very first download, the app will automatically download **FFmpeg** (~85 MB) — this happens only once and takes about 30–60 seconds depending on your connection
3. FFmpeg is saved to `%APPDATA%\YTConverter\ffmpeg\` and reused forever — you'll never wait for it again
4. That's it — the app is ready

> ⚠️ **Windows Defender / SmartScreen** may show a warning the first time you run the `.exe`.
> Click **"More info"** → **"Run anyway"**. This is a false positive common with PyInstaller apps.

---

## 🎯 How to Use

| Step | What to do |
|------|-----------|
| **1** | Copy a YouTube video URL |
| **2** | Paste it in the URL box (or click **Paste**) |
| **3** | Choose your **Format** (MP4 / MP3 / WEBM / M4A) |
| **4** | Choose your **Quality** (Best / 1080p / 720p / 480p / 360p) |
| **5** | Choose your **Output Folder** (default: Downloads) |
| **6** | Click **⬇ Download** |

---

## ✨ Features

- **MP4** — Video with sound (best for watching)
- **MP3** — Audio only, 192kbps (best for music)
- **WEBM** — Web-optimized video
- **M4A** — High-quality audio (Apple compatible)
- **Live progress bar** — real-time percentage, speed, and ETA
- **Stop button** — cancel any download mid-way
- **Activity log** — timestamped history of every download with file name and save location
- **Light / Dark theme** — toggle with one click 🌞🌙
- **Single video only** — playlist links are handled safely (only downloads the one video you linked, never the whole playlist)
- **Self-contained** — everything installs itself automatically on first run

---

## 📋 Requirements

| | |
|---|---|
| **OS** | Windows 10 or 11 (64-bit) |
| **Internet** | Required for downloading videos and for the one-time FFmpeg setup |
| **Storage** | ~90 MB free for FFmpeg (downloaded once, stored in AppData) |
| **Admin rights** | ❌ Not needed |

---

## ❓ FAQ

**The download bar stays at 0% / doesn't move**
→ This is normal for the very first seconds while yt-dlp fetches video info. It will start moving shortly.

**I get an error about ffprobe / ffmpeg**
→ Delete the folder `%APPDATA%\YTConverter\` and relaunch the app — it will re-download FFmpeg automatically.

**Windows says the file is dangerous**
→ Click "More info" → "Run anyway". The app is open source and safe. PyInstaller-built `.exe` files often trigger this warning because they bundle a Python interpreter.

**Can I download a playlist?**
→ The app intentionally downloads only the single video from the URL you paste, even if that video is part of a playlist. This is by design to avoid accidental bulk downloads.

**Where are my downloaded files?**
→ In the folder shown in the "Output Folder" field. Default is your `Downloads` folder.

**MP3 / M4A conversion is slow**
→ Audio conversion runs through FFmpeg after the download — this is normal. The progress bar will show "Post-processing…" during this step.

---

## 🛡️ Privacy

- The app makes no network requests except to YouTube (via yt-dlp) and to GitHub (to download FFmpeg on first run)
- No data is collected, no accounts required, no telemetry

---

## 📬 Contact

Made with ❤️ by **Mohamed Taieb**
📧 [mohamed.taieb.gl@gmail.com](mailto:mohamed.taieb.gl@gmail.com)

---

<div align="center">
<sub>Powered by <a href="https://github.com/yt-dlp/yt-dlp">yt-dlp</a> and <a href="https://ffmpeg.org">FFmpeg</a></sub>
</div>
