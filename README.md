# ChronosCut — Video Timestamp Trimmer & Silent Queue

**ChronosCut** is a fast Chrome Extension (Manifest V3) paired with a silent local Python queue server and web dashboard for trimming exact timestamp sections or downloading full videos using `yt-dlp` and `FFmpeg`.

## Features

- **Instant Extension Popup:** Parallel initialization with automatic form persistence across sessions.
- **Full Duration Detection:** Automatically reads the active video's total duration and provides one-click **Full Video** and **End** snap buttons.
- **Media Format & Live Stream Scanner:** Defaults to **Best MP4 (H.264 + AAC)**, includes 1080p/720p/480p/MP3/M4A presets, and features a **Scan** button to list every available stream resolution, codec, and bitrate on the current video.
- **Hidden Background Queue Server:** Runs `yt-dlp` silently (`CREATE_NO_WINDOW`) with zero popup terminals.
- **Multi-Instance Web Dashboard (`http://127.0.0.1:8765`):** Paste one or multiple commands/URLs, run 1-4 concurrent jobs, and monitor live thumbnails, speed, ETA, and calculated FFmpeg trim progress bars.
- **Hardware GPU Encoding Support:** Optional `h264_nvenc`, `h264_amf`, or `h264_qsv` acceleration when exact keyframe cuts are enabled.

---

## Prerequisites

Make sure the following tools are installed and available in your system `PATH`:

1. **Python 3.8+** (`python` or `py` on Windows; `python3` on macOS/Linux)
2. **[yt-dlp](https://github.com/yt-dlp/yt-dlp)**
3. **[FFmpeg](https://ffmpeg.org/)**

---

## Installation

### 1. Download ChronosCut
Download the latest release ZIP from the **[Releases](../../releases)** page and extract it to a permanent folder on your computer.

### 2. Load the Chrome Extension
1. Open Chrome and navigate to `chrome://extensions/`.
2. Enable **Developer mode** (toggle in the top-right corner).
3. Click **Load unpacked** and select the extracted **`extension`** folder.
4. Copy the **32-character Extension ID** displayed on the ChronosCut card.

### 3. Connect the One-Click Auto-Start Bridge
- **Windows:** Double-click **`queue-server/setup_bridge_windows.bat`**, paste your 32-character Extension ID when prompted, and press Enter.
- **macOS / Linux:** Open a terminal in the repository root and run:
  ```bash
  chmod +x queue-server/setup_bridge_mac_linux.sh && ./queue-server/setup_bridge_mac_linux.sh
  ```
  Paste your Extension ID when prompted and press Enter.

---

## Usage

1. Open any supported video page (such as a Twitch VOD, clip, or web video).
2. Click the **ChronosCut** icon in Chrome's toolbar.
3. Click **Now** to capture Start/End timestamps (or click **Full Video**), select your desired format, and click **Add to Queue**.
4. ChronosCut automatically starts the hidden background server (if offline) and opens or focuses the **Queue UI** tab (`http://127.0.0.1:8765`).

---

## Project Structure

```text
ChronosCut/
├── extension/              # Manifest V3 Chrome Extension
│   ├── manifest.json
│   ├── popup.html
│   ├── popup.css
│   ├── popup.js
│   ├── icon16.png
│   ├── icon48.png
│   └── icon128.png
├── queue-server/           # Silent Python Queue Backend & Web UI
│   ├── server.py
│   ├── dashboard.html
│   ├── start_hidden.vbs
│   ├── native_launcher.py
│   ├── native_launcher.bat
│   ├── setup_bridge_windows.bat
│   └── setup_bridge_mac_linux.sh
├── .gitignore
├── LICENSE
└── README.md
```

## License

Licensed under the [MIT License](LICENSE).
