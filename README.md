<div align="center">

<a href="README.md"><img src="https://img.shields.io/badge/Language-English-8B5CF6?style=flat-square" alt="English" /></a>
<a href="README.ru.md"><img src="https://img.shields.io/badge/Язык-Русский-334155?style=flat-square" alt="Русский" /></a>

<h1>OmnifyPlus</h1>

<p><strong>All-in-one multi-cloud file manager, media downloader, torrent client &amp; preview hub for Windows</strong></p>

<img width="1920" height="540" alt="OmnifyPlus GitHub Banner" src="https://github.com/user-attachments/assets/c45d3ac5-7b93-4456-8349-2fb15abd9a86" />

<br />

<p>
  <strong>Omnify+</strong> is a desktop media suite, download manager, built-in torrent client, and multi-cloud explorer for Windows built with Python (PyQt6). Manage five cloud storages with multiple accounts, transfer files between clouds, download videos and photos from six platforms, preview media and documents inside the app, and monitor downloads remotely via Telegram.
</p>

<p>
  <a href="https://github.com/kan1vets/OmnifyPlus/releases/latest"><img src="https://img.shields.io/badge/⬇_DOWNLOAD_OMNIFY+-Latest_Release-8B5CF6?style=for-the-badge&logo=windows&logoColor=white" alt="Download Omnify+" /></a>
  <a href="https://t.me/OmnifyPlus"><img src="https://img.shields.io/badge/Telegram-Channel-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram Channel" /></a>
  <a href="https://t.me/OmnifyPlusBot"><img src="https://img.shields.io/badge/Telegram_Bot-@OmnifyPlusBot-0EA5E9?style=for-the-badge&logo=telegram&logoColor=white" alt="Omnify+ Assistant Bot" /></a>
</p>

<p>
  <img src="https://img.shields.io/badge/Version-v3.0.0-6366F1?style=flat-square" alt="Version v3.0.0" />
  <img src="https://img.shields.io/badge/Platform-Windows_x64-0078D6?style=flat-square&logo=windows&logoColor=white" alt="Windows x64" />
  <img src="https://img.shields.io/badge/UI-English_%7C_Русский-10B981?style=flat-square" alt="Bilingual UI" />
</p>

</div>

---

> 💡 **Quick Start:** Click **Download Omnify+** above and run the installer (`OmnifyPlus_Setup`) or standalone executable from the latest release. The installer can optionally register Omnify+ as your default handler for `.torrent` files and `magnet:` links. Built-in OTA updates automatically notify you when a new version is released.
>
> 📢 **Stay Updated:** Join our **[Telegram channel @OmnifyPlus](https://t.me/OmnifyPlus)** for release announcements, changelogs, and feature requests.

---

## 🌐 Supported Services

| Category | Supported Platforms | Highlights |
| :--- | :--- | :--- |
| **Cloud Storages** | **Google Drive**, **Yandex Disk**, **Mail.ru Cloud**, **Mega.nz**, **Dropbox** | Multi-account support, isolated browser profiles, Cloud-to-Cloud transfers, unified Trash |
| **Video & Social Media** | **YouTube**, **Rutube**, **VK Video & Clips**, **Instagram**, **TikTok**, **X (Twitter)** | Up to 4K 2160p on YouTube, quality picker, photos/GIFs/Reels, optional sign-in for private & 18+ content |
| **Torrents** | **`.torrent` files** & **`magnet:` links** | Built-in `aria2c` engine, selective file download, seeding control, speed limits |

---

## ✨ Key Features

### ☁️ Multi-Cloud File Manager & Cloud-to-Cloud
* **Five clouds in one window:** Full browsing and file management for **Google Drive**, **Yandex Disk**, **Mail.ru Cloud**, **Mega.nz**, and **Dropbox** with color-coded accents and storage quota tracking.
* **Multiple accounts per cloud:** Add and switch between multiple accounts for every supported service, each backed by its own isolated embedded Chromium profile.
* **Flexible auth & fallbacks:** Google OAuth2, Yandex Disk REST API (plus web-session fallback if a subscription expires and external API is disabled), Mail.ru Cloud API/WebDAV & browser session, pure-Python **Mega.nz** client with AES/RSA E2E encryption & 2FA, and **Dropbox** OAuth2 API v2 / browser session.
* **Cloud-to-Cloud transfers:** Copy files and folders across all five clouds (including same-cloud copies) with progress tracking in the queue — server-side/streaming for Google Drive, Yandex Disk, and Mail.ru Cloud, plus full transfer support for Mega and Dropbox.
* **Recursive folder downloads (no forced ZIP):** Download nested folder trees directly from public links or your connected drives without zipping them first.
* **Smart Google Docs export:** Automatically exports Google Docs, Sheets, and Slides to `.docx`, `.xlsx`, and `.pptx` when downloading or transferring.
* **Drag & Drop + Explorer tools:** Drag files and folders from Windows Explorer into any cloud, move items between folders inside clouds, browse and restore from per-cloud Trash (with async empty), calculate recursive folder sizes with caching, and copy public share links in one click.

### 🎬 Media & Social Downloader
* **6 supported platforms:** Download from **YouTube**, **Rutube** (including shorts and private links), **VK Video & Clips** (including videos from private messages via in-app browser sign-in), **Instagram** (videos, photos, Reels, plus credential/2FA/1-click browser sign-in for private & 18+ posts), **TikTok** (videos & photos), and **X / Twitter** (videos, GIFs & photos).
* **Up to 4K & automatic tool setup:** Interactive format/quality selector (`4K 2160p`, `1080p`, `720p`, `480p`, etc.) with automatic runtime download and management of `yt-dlp`, `FFmpeg`/`ffprobe`, `Deno JS Runtime`, and `bgutil-pot`.

### 🧲 Built-in Torrent Client
* **Powered by `aria2c` (JSON-RPC):** Automatically fetches and manages `aria2c` at runtime — no extra setup needed.
* **Full download control:** Supports `.torrent` files and `magnet:` links, metadata preview with selective file download, pause/resume, stop/resume seeding, live seeds/peers/upload stats, custom default torrent folder, and optional Windows default app association.

### 🎧 In-App Media Preview & Document Viewer
* **Built-in photo, video & audio player:** Streaming buffer proxy with automatic cleanup, automatic `FFmpeg` remuxing for containers like `.mkv`, `.avi`, `.wmv`, `.flv`, and `.ts`, playback speed control, fullscreen mode, separate default audio/video volume, and **audio output device selection**.
* **Embedded Chromium document viewer:** Open Google Docs, Sheets, Slides, Drawings, Forms, and cloud web previews directly inside Omnify+ using your isolated per-account browser profile.

### 🤖 Remote Control via Telegram Bot
* **Omnify+ Assistant (`@OmnifyPlusBot`):** Link your PC to receive real-time download progress, completion/error notifications, remotely add or remove download tasks, and interact with connected clouds through the Telegram Mini App.

### ⚡ Download Management, UI & Updates
* **Pause, resume & persistent queue:** Safely pause and resume tasks across app restarts with detailed task popups.
* **Granular bandwidth throttling:** Set independent speed limits (in **Mbps**) for downloads, uploads, Cloud-to-Cloud transfers, torrent downloads, and torrent seeding.
* **Auto-shutdown PC:** Automatically shut down your computer once active downloads finish (with a cancellable countdown dialog).
* **Bilingual live UI (EN / RU):** Instant switching between **English** and **Русский** without restarting the application.
* **Dark & Light themes:** Customizable color theme, configurable start page, optional launch with Windows (minimized to system tray), single-instance protection, and startup Quick Settings featuring the animated **Omni** mascot.
* **Built-in OTA auto-update:** Checks GitHub releases automatically, displays the changelog in-app, supports resumable update downloads, and restarts seamlessly (including admin elevation for `Program Files`).

---

## 🛠 Tech Stack

* **GUI & Media:** `PyQt6`, `PyQt6-WebEngine` (Chromium), `QtMultimedia`, `QtSvg` (Dark & Light themes, frameless dialogs, drag & drop, animated SVG mascot)
* **Cloud Integrations:** Google Drive API v3 (`google-api-python-client`, `google-auth-oauthlib`, `google-auth-httplib2`), Yandex Disk REST API v1 + Web Session, Mail.ru Cloud API & WebDAV, pure-Python Mega.nz E2E client (`cryptography`), Dropbox API v2 / OAuth2 & Web Session
* **Media & Torrent Engines:** `yt-dlp`, `FFmpeg` / `ffprobe`, `Deno JS Runtime`, `bgutil-pot`, `aria2c` (JSON-RPC) — downloaded automatically to `%APPDATA%\OmnifyPlus` at runtime
* **Networking & Packaging:** `requests`, `urllib3`, `Pillow`, `NumPy`, `certifi`, `PyInstaller`, `Inno Setup`

---

## 🔨 Building from Source

1. Make sure **Python** is installed and available in `PATH` on Windows.
2. Run [`build_exe.bat`](build_exe.bat) — it checks required files, installs any missing Python dependencies, and builds `dist\OmnifyPlus.exe` via `OmnifyPlus.spec`.
3. *(Optional)* Compile [`installer.iss`](installer.iss) with **Inno Setup** to create `OmnifyPlus_Setup.exe` with desktop shortcut and `.torrent` / `magnet:` association options.

---

## 💬 Community & Feedback

Want early release announcements, feature polls, or a place to report bugs?

<p>
  <a href="https://t.me/OmnifyPlus"><img src="https://img.shields.io/badge/Telegram_Channel-@OmnifyPlus-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram Channel" /></a>
  <a href="https://t.me/OmnifyPlusBot"><img src="https://img.shields.io/badge/Omnify+_Assistant-@OmnifyPlusBot-0EA5E9?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram Bot" /></a>
</p>

## 🚀 Author

Developed by **Konstantin Kanivets** ([@kan1vets](https://github.com/kan1vets)).
