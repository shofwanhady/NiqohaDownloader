<p align="center">
  <img src="assets/logo-nqh.png" alt="Niqoha Downloader Logo" width="84" />
</p>

<h1 align="center">Niqoha Downloader</h1>

<p align="center">
  A lightweight, fast desktop video and audio downloader for Windows.<br />
  Clean dark interface, interactive timeline trimming, auto-synced subtitles, and zero installation required.
</p>

<p align="center">
  <a href="https://github.com/shofwanhady/NiqohaDownloader/releases/latest">
    <img src="https://img.shields.io/github/v/release/shofwanhady/NiqohaDownloader?style=flat-square&color=E5A038&label=Download" alt="Latest Release" />
  </a>
  <img src="https://img.shields.io/badge/Platform-Windows%2010%2F11%20x64-202023?style=flat-square&logo=windows" alt="Windows 10/11 x64" />
  <img src="https://img.shields.io/badge/Package-Portable%20Single%20EXE-202023?style=flat-square" alt="Portable Single EXE" />
</p>

<p align="center">
  <a href="#download--quick-start">Download</a> •
  <a href="#screenshots">Screenshots</a> •
  <a href="#features">Features</a> •
  <a href="#system-requirements">System Requirements</a>
</p>

<br />

<p align="center">
  <img src="assets/screenshots/trim-heatmap.png" alt="Niqoha Downloader Interactive Trim & Heatmap Preview" width="820" />
</p>

---

## Screenshots

<table>
  <tr>
    <td width="50%" align="center">
      <strong>Clean Home &amp; History</strong><br />
      <sub>Minimal paste bar and recent downloads without visual clutter</sub><br /><br />
      <img src="assets/screenshots/home-idle.png" alt="Clean Home and Download History" />
    </td>
    <td width="50%" align="center">
      <strong>Platform-Aware Connecting Flow</strong><br />
      <sub>Highlights only the detected source platform before fetching</sub><br /><br />
      <img src="assets/screenshots/connecting-flow.png" alt="Platform-Aware Connecting Flow" />
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <strong>Live Media Analysis</strong><br />
      <sub>Inspects video, audio, subtitle tracks, and heatmap availability</sub><br /><br />
      <img src="assets/screenshots/gathering-info.png" alt="Live Media Info Gathering" />
    </td>
    <td width="50%" align="center">
      <strong>Active Queue &amp; Pipeline Progress</strong><br />
      <sub>Real-time progress metrics and live processing flow</sub><br /><br />
      <img src="assets/screenshots/active-queue.png" alt="Active Queue and Download History" />
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <strong>Interactive Trim &amp; Heatmap</strong><br />
      <sub>Multi-clip selection with Most Replayed peaks, chapters, and transcript search</sub><br /><br />
      <img src="assets/screenshots/trim-heatmap.png" alt="Interactive Trim and Most Replayed Heatmap" />
    </td>
    <td width="50%" align="center">
      <strong>Settings &amp; Engine Updater</strong><br />
      <sub>One-click downloader engine updates, GPU acceleration, and queue limits</sub><br /><br />
      <img src="assets/screenshots/settings-modal.png" alt="Settings and Engine Updater Modal" />
    </td>
  </tr>
</table>

---

## Features

- **Multi-platform support:** Paste links from **YouTube**, **TikTok**, **X**, **Instagram**, **Facebook**, and other supported sites.
- **Video & audio downloads:** Save video (`Best`, `2160p`, `1080p`, `720p`, `480p`) in `MP4`, `MKV`, or `WebM`, or extract audio in `MP3`, `WAV`, `M4A`, or `FLAC`.
- **Interactive trim timeline:** Clip exact `Start` / `End` ranges with multi-clip downloads, **Most replayed** heatmaps, **Chapters**, and spoken **Search words** transcript jumping.
- **Auto-synced `.srt` subtitles:** Download subtitles that automatically align with your trimmed start/end timestamps.
- **Hardware-accelerated processing:** Uses NVIDIA NVENC, Intel Quick Sync, or AMD AMF when available with automatic CPU fallback.
- **Built-in engine updater:** Keep the underlying download engine up to date directly from **Settings** with SHA-256 verification.
- **True single-file portable app:** No installation wizard or extra folders required—just one standalone `.exe`.

---

## Download & Quick Start

1. Download **`Niqoha.Downloader.exe`** from the [**Latest GitHub Release**](https://github.com/shofwanhady/NiqohaDownloader/releases/latest).
2. Double-click the `.exe` to launch immediately (no setup needed).
   - *If Windows SmartScreen shows a prompt for an unsigned portable binary, click **More info** → **Run anyway**.*
3. On first launch, built-in media tools unpack automatically to `%LOCALAPPDATA%\com.niqoha.downloader\bin\`.
4. Choose your download folder in the top bar, paste a link, and click **Load**.
5. *(Optional)* Verify file integrity against the `SHA256SUMS.txt` file attached to the release.

---

## System Requirements

- **OS:** Windows 10 (1809+) or Windows 11 (64-bit)
- **Runtime:** Microsoft Edge WebView2 Runtime (built into Windows 10/11)
- **Disk Space:** ~250 MB free space for temporary media processing and unpacked components

---

## Disclaimer & Licenses

- **Freeware License:** Niqoha Downloader is distributed free for personal use under a proprietary freeware license ([`LICENSE`](LICENSE)), provided *"AS IS"* without warranty or liability.
- **User Responsibility:** This tool is a general-purpose desktop utility. Users are solely responsible for ensuring any downloaded media respects copyright laws and the Terms of Service of the source platform.
- **Open-Source Engines & Trademarks:** Bundled external tools (`FFmpeg` under **GPLv3**, `yt-dlp` under **The Unlicense**) and permissive UI dependencies are credited with source links in [`THIRD_PARTY_LICENSES.md`](THIRD_PARTY_LICENSES.md). All platform names and outline icons belong to their respective owners and imply no affiliation or endorsement.

