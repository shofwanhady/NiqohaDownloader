# Third-Party Licenses & Notices

Niqoha Downloader ships as a closed-source freeware application (`LICENSE`), while bundling and invoking the following independent open-source components as separate processes:

## 1. FFmpeg (`ffmpeg.exe`)

- **License:** GNU General Public License v3 (GPLv3) / LGPL (depending on codecs enabled in the upstream Windows build)
- **Integration:** Invoked strictly as a separate standalone CLI executable (`ffmpeg.exe`), not statically linked into Niqoha Downloader's proprietary codebase.
- **Official Source Code & Build Information:**
  - Website: <https://ffmpeg.org/download.html>
  - Git Repository: <https://git.ffmpeg.org/ffmpeg.git>
  - Windows GPLv3 Static Builds (Gyan.dev / BtbN): <https://www.gyan.dev/ffmpeg/builds/> · <https://github.com/BtbN/FFmpeg-Builds>
  - License Text: <https://www.gnu.org/licenses/gpl-3.0.en.html>

## 2. yt-dlp (`yt-dlp.exe`)

- **License:** The Unlicense (Public Domain)
- **Repository:** <https://github.com/yt-dlp/yt-dlp>
- **Updates:** Users can update `yt-dlp.exe` directly inside **Settings** from official GitHub Releases with SHA-256 checksum verification.

## 3. UI & Desktop Runtime Libraries

Niqoha Downloader's interface and desktop host are built using permissive open-source libraries (MIT / Apache-2.0):

- **Tauri v2** (`MIT` / `Apache-2.0`) — <https://tauri.app>
- **React & React DOM** (`MIT`) — <https://react.dev>
- **Tailwind CSS** (`MIT`) — <https://tailwindcss.com>
- **Framer Motion** (`MIT`) — <https://motion.dev>
- **Zustand** (`MIT`) — <https://github.com/pmndrs/zustand>
- **Lucide Icons** (`ISC`) — <https://lucide.dev>
- **Rust Crates** (`tokio`, `reqwest`, `serde`, `flate2`, `regex`, `sha2`, `uuid`, `futures-util`) (`MIT` / `Apache-2.0`)

## Trademark Notice

All product names, logos, and platform marks—including **YouTube**, **TikTok**, **X**, **Instagram**, and **Facebook**—are the property of their respective owners. Platform icons shown in the UI are purely descriptive indicators of supported link formats; Niqoha Downloader is an independent utility and is not affiliated with, endorsed by, or sponsored by any of those platforms.
