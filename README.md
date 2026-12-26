# AllClip

**AllClip** is a lightweight, hardware-accelerated desktop recorder and instant replay overlay for Windows, inspired by NVIDIA ShadowPlay. Built with Python (`PySide6`) and `FFmpeg`.

---

## ✨ Features

* **Hardware-Accelerated Capture**: Low-overhead screen recording using **DXGI Desktop Duplication (`ddagrab`)** and **NVENC** (H.264, HEVC, AV1) with GDI and CPU (`libx264` / `libx265`) fallbacks.
* **Instant Replay Buffer**: Continuously records the last 15 to 300 seconds of gameplay in the background and saves highlights with a single hotkey.
* **Dual-Track Audio Recording**:
  * **System Audio**: Direct **WASAPI loopback** capture without needing Stereo Mix.
  * **Microphone**: Low-latency native audio input with independent volume sliders (up to 300%) and automatic mixing.
* **Built-in Gallery & Video Trimmer**:
  * Browse clips with auto-generated thumbnails.
  * Drag & drop `.mp4` files directly from the gallery into Discord, Telegram, or Windows Explorer.
  * Trim videos right inside the built-in player using a dual-handle range slider and save as a new clip or overwrite the original.
* **Customizable Overlay UI**:
  * Smooth slide-in overlay (`Alt + X`) with customizable accent colors, background themes (including OLED Black), opacity, corner radius, and fonts.
  * Multi-language interface: **English**, **Russian**, and **Chinese (Simplified)**.
* **Built-in Updater**: Check for new GitHub Releases or update directly from a local `.exe` file.

---

## ⌨️ Default Hotkeys

| Action | Shortcut |
| :--- | :--- |
| **Toggle Overlay** | `Alt + X` |
| **Start / Stop Recording** | `Alt + F9` |
| **Toggle Replay Buffer** | `Alt + F8` |
| **Save Instant Replay** | `Alt + F10` |
| **Take Screenshot** | `Alt + F1` |

*(All keybinds can be customized inside the overlay settings).*

---

## 🚀 Installation

### Option 1: Installer / Standalone `.exe` (Recommended)
1. Go to the [Releases](https://github.com/sosoez11/Allclip/releases) page.
2. Download **`AllClip_Setup.exe`** (installer with desktop shortcut & Windows startup options) or portable **`AllClip.exe`** (`FFmpeg` is already bundled inside).
3. Launch the app and press **`Alt + X`** to open the overlay.

### Option 2: Run from Source
1. Make sure **Python 3.10+** and **FFmpeg** are installed (`winget install Gyan.FFmpeg`).
2. Install dependencies:
   ```bash
   pip install PySide6 soundcard numpy
   ```
3. Launch the app:
   ```bash
   pythonw AllClip.pyw
   ```

---

## 📄 License

Distributed under the **MIT License**. See `LICENSE` for more information.
