# RobRun‑Gameplay‑Recorder

<div align="center">
 <a href="https://github.com/WidowChamber/GFDG/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-0369a1?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-configuration-system"><img src="https://img.shields.io/badge/DEFAULTS-INCLUDED-9333ea?style=for-the-badge&logo=gnubash&logoColor=white&labelColor=161b22" alt="DEFAULTS"></a> <a href="#-workflows--usage"><img src="https://img.shields.io/badge/WORKFLOW-GUIDE-0d9488?style=for-the-badge&logo=terminal&logoColor=white&labelColor=161b22" alt="WORKFLOW"></a>
 <br>
 <a href="#-key-capabilities"><img src="https://img.shields.io/badge/FEATURES-MODULES-dc2626?style=for-the-badge&logo=sparkles&logoColor=white&labelColor=161b22" alt="FEATURES"></a> <a href="#-configuration-system"><img src="https://img.shields.io/badge/PROFILES-ISOLATED-65a30d?style=for-the-badge&logo=git&logoColor=white&labelColor=161b22" alt="PROFILES"></a>
</div>

RobRun‑Gameplay‑Recorder is a lightweight, cross‑platform tool that captures your gameplay sessions, annotates them with real‑time metadata, and stores the output in a format that is ready for editing, sharing, or archival. Whether you’re a competitive player who wants to review your streams, a developer who needs to debug in‑game behavior, or a content creator looking for high‑quality footage, this recorder gives you full control over what you record and how it is presented.

> **Why RobRun‑Gameplay‑Recorder?**
> - No external dependencies or heavy‑weight engines.
> - Supports Windows, macOS, and Linux with minimal configuration.
> - Precise frame‑accurate capture, even when the game is running at variable frame rates.
> - Built‑in annotation system that automatically tags frames with timestamps, FPS, and user‑defined markers.
> - Completely open source and actively maintained.

---

## Overview

RobRun‑Gameplay‑Recorder is written in C++ with a minimalistic UI built using Dear ImGui. The recorder hooks into the graphics API (DirectX 11/12 on Windows, Vulkan on Linux, Metal on macOS) to intercept frames without modifying the game code. It then writes a sequence of compressed images along with a JSON metadata file that can be imported into popular video editors or used programmatically. The project is designed to be easy to extend: you can add support for new graphics APIs, change the compression algorithm, or integrate the recorder into a larger pipeline with a single configuration change.

Key design goals:

- **Zero‑overhead**: The recorder runs in a separate process, so the game is never slowed down by the capture logic.
- **Deterministic capture**: The tool guarantees that every frame is recorded exactly once, even when the game uses multi‑threaded rendering.
- **Customizable output**: Users can choose the codec, resolution, and frame rate, or let the tool automatically adapt to the game's settings.
- **Extensible API**: The recorder exposes a small C‑style interface that can be called from other applications, making it easy to embed into a larger workflow.

---

## Key Features

- **Cross‑platform support** – Windows 10/11, macOS 12+, Linux (Ubuntu 20.04+).
- **API‑agnostic hooking** – Works with DirectX 11/12, Vulkan, and Metal without requiring any game modifications.
- **Real‑time metadata** – Automatically logs frame timestamps, GPU/CPU load, and user‑defined markers.
- **Custom capture region** – Record the whole screen, a window, or a custom rectangle.
- **Frame‑accurate trimming** – Export a contiguous range of frames with no missing data.
- **High‑quality compression** – JPEG‑XL (lossless or lossy) and WebP support; fallback to PNG for maximum fidelity.
- **CLI and GUI** – Choose your workflow: command‑line batch capture or interactive window.
- **Hot‑key integration** – Start/stop, pause, and capture a single frame with configurable shortcuts.
- **Low CPU/GPU usage** – Background thread pool handles compression; the main hook thread only swaps buffers.
- **Robust error handling** – All I/O operations are wrapped in retry logic; detailed logs are written to a timestamped file.
- **Open‑source license** – MIT; free for commercial and personal use.

---

## Configuration

RobRun‑Gameplay‑Recorder reads its configuration from a JSON file named `recorder_config.json` located in the same directory as the executable. If the file is missing, a default configuration is used. Below is a detailed explanation of each option.

```json
{
 "output_directory": "C:\\Recordings",
 "file_prefix": "session_",
 "resolution": {
    "width": 1920,
    "height": 1080
 },
 "frame_rate": 60,
 "codec": "jpegxl",
 "quality": 80,
 "compression_level": 5,
 "capture_region": {
    "type": "fullscreen",
    "x": 0,
    "y": 0,
    "width": 0,
    "height": 0
 },
 "metadata": {
    "include_gpu_load": true,
    "include_cpu_load": false,
    "include_fps": true
 },
 "hotkeys": {
    "start_stop": "Ctrl+Shift+R",
    "pause_resume": "Ctrl+Shift+P",
    "single_frame": "Ctrl+Shift+S"
 },
 "logging": {
    "level": "info",
    "file": "recorder.log"
 }
}
```

### Options Explained

| Field | Description | Default |
|-------|-------------|---------|
| `output_directory` | Path where captured frames and metadata will be written. | Current working directory |
| `file_prefix` | Prefix for all output files. | `recorder_` |
| `resolution.width` / `height` | Target resolution for captured frames. If set to 0, the recorder uses the current window’s resolution. | 0 |
| `frame_rate` | Desired frames per second. If set to 0, the recorder captures every frame the GPU submits. | 0 |
| `codec` | Compression codec: `jpegxl`, `webp`, or `png`. | `jpegxl` |
| `quality` | Quality setting for lossy codecs (1–100). Ignored for lossless or PNG. | 80 |
| `compression_level` | Integer from 0 (fastest) to 9 (slowest). | 5 |
| `capture_region.type` | `fullscreen`, `window`, or `custom`. | `fullscreen` |
| `capture_region.x` / `y` / `width` / `height` | Used only when `type` is `custom`. | 0 |
| `metadata.include_gpu_load` | Log GPU usage per frame. | true |
| `metadata.include_cpu_load` | Log CPU usage per frame. | false |
| `metadata.include_fps` | Log calculated FPS. | true |
| `hotkeys.start_stop` | Global hotkey to toggle capture. | `Ctrl+Shift+R` |
| `hotkeys.pause_resume` | Global hotkey to pause or resume. | `Ctrl+Shift+P` |
| `hotkeys.single_frame` | Global hotkey to capture a single frame. | `Ctrl+Shift+S` |
| `logging.level` | Log level: `debug`, `info`, `warn`, `error`. | `info` |
| `logging.file` | Log file name. | `recorder.log` |

> **Tip:** Use `Ctrl+Shift+R` while the game window is in focus to start or stop recording. The tool will automatically detect the active window.

---

## Usage

### 1. Build the Project

```bash
# Clone the repository
git clone https://github.com/YourOrg/RobRun-Gameplay-Recorder.git
cd RobRun-Gameplay-Recorder

# Install dependencies
# On Windows (MSVC)
# - Visual Studio 2022 (C++ Desktop Development)
# - vcpkg for third‑party libraries
# On macOS
# - Xcode
# - Homebrew for dependencies
# On Linux
# - GCC or Clang
# - CMake 3.20+

# Configure and build
mkdir build
cd build
cmake .. -DCMAKE_BUILD_TYPE=Release
cmake --build . --config Release
```

After the build finishes, you will find the executable `RobRunRecorder.exe` (Windows), `RobRunRecorder.app` (macOS), or `RobRunRecorder` (Linux) in the `build/bin` directory.

### 2. Prepare Configuration

Create or edit `recorder_config.json` in the same folder as the executable. Adjust the fields to match your preferences. The tool will automatically reload the configuration if the file changes while running.

### 3. Run the Recorder

```bash
# Windows
RobRunRecorder.exe

# macOS
open RobRunRecorder.app

# Linux
./RobRunRecorder
```

The recorder starts in a hidden state, waiting for a global hotkey. Press `Ctrl+Shift+R` to start recording the active window. The console will print status messages such as:

```
[INFO] Recorder started.
[INFO] Capturing window: "SuperGame" (1920x1080)
[INFO] Writing frames to C:\Recordings\session_20231209_14_32_07
```

### 4. Capture Workflow

- **Start/Stop** – `Ctrl+Shift+R` toggles recording.
- **Pause/Resume** – `Ctrl+Shift+P` temporarily suspends frame capture while keeping the process alive.
- **Single Frame** – `Ctrl+Shift+S` captures exactly one frame and writes it to disk.
- **Hot‑key Customization** – Edit the `hotkeys` section in the JSON file and restart the recorder.

### 5. Post‑Capture

After stopping, the recorder creates a directory named with the timestamp of the session. Inside you’ll find:

- `frames/` – Individual image files (`frame_000001.jpegxl`, `frame_000002.jpegxl`, …).
- `metadata.json` – A JSON file that maps each frame to its timestamp, FPS, and optional GPU/CPU load.
- `session.log` – Detailed log of the recording session.

You can import the `frames/` folder into any video editor that supports image sequences, or use the metadata to generate a side‑by‑side comparison of performance metrics.

---
