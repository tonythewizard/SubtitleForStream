<p align="center">
  <img src="assets/SubtitleForStream-Mark.svg" alt="SubtitleForStream logo" width="116" />
</p>

<h1 align="center">SubtitleForStream — v0.1.1</h1>

<p align="center">
  <strong>Live OBS Captions from Microphones &amp; Windows Apps — Local Whisper Transcription on Windows 11 x64.</strong>
</p>

<p align="center">
  <a href="https://github.com/tonythewizard/SubtitleForStream/releases/latest"><img src="https://img.shields.io/github/v/release/tonythewizard/SubtitleForStream?color=orange" alt="Latest Release" /></a>
  <a href="https://github.com/tonythewizard/SubtitleForStream/actions/workflows/windows-installer.yml"><img src="https://github.com/tonythewizard/SubtitleForStream/actions/workflows/windows-installer.yml/badge.svg" alt="Windows Installer CI" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-GPL--3.0--only-blue.svg" alt="GPL-3.0-only License" /></a>
  <img src="https://img.shields.io/badge/Python%203.12-PySide6-00599C.svg" alt="Python 3.12 and PySide6" />
  <img src="https://img.shields.io/badge/platform-Windows%2011%20x64-2ea44f.svg" alt="Windows 11 x64" />
  <img src="https://img.shields.io/badge/ASR-Local%20Whisper-informational.svg" alt="Local Whisper Transcription" />
  <img src="https://img.shields.io/badge/OBS-Browser%20Source-6441a5.svg" alt="OBS Browser Source" />
</p>

<p align="center">
  <img src="docs/screenshots/sources.png" alt="SubtitleForStream caption monitor with two microphone sources and Discord" width="920" />
</p>

---

### Why SubtitleForStream?

**SubtitleForStream** turns selected Windows audio sources into independently labeled captions for an OBS scene. A **Python / PySide6** desktop app manages capture and inference, and a **loopback HTTP server** delivers caption state and styling to the OBS Browser Source. Once the selected model is available locally, transcription can run offline.

#### 1. Per-Source Capture & Live Scheduling

- **Microphones and Windows process audio.** Add microphones through `sounddevice` or select application audio through `proc-tap`. Each source has its own enable switch, name, and color. A Discord process source represents the call's mixed audio.
- **Streaming resampling.** Capture is normalized to 16 kHz for Whisper. The resampler preserves filter continuity across capture blocks.
- **Provisional and final captions.** Live mode can queue provisional updates at roughly 500 ms intervals when enough speech is available, then finalize after a pause. The bounded queue prioritizes finals and rotates among sources. Stale clips are dropped, and the session controller rejects late captions and revisions after stop.

#### 2. Local Whisper Backends & SmartText

- **CPU INT8 by default.** **Automatic** uses faster-whisper on CPU. Compatible NVIDIA systems can select CUDA, and a separately prepared whisper.cpp runtime provides Vulkan inference. **Transcription → Active backend** shows the device and model actually in use, including CPU fallback. See the [compatibility matrix](COMPATIBILITY.md).
- **Model and language controls.** Choose `tiny`, `base`, `small`, or `medium` and use automatic detection in the original spoken language or select Italian, English, Spanish, French, or German. The activation threshold and unwanted subtitle-credit filter are configurable. The faster-whisper VAD setting applies to the CPU and CUDA paths.
- **Caption filters and optional proofreading.** SmartText handles punctuation, capitalization, text effects, and dictionary-based censorship with custom entries and preset exceptions. Optional Qwen3-0.6B proofreading can revise a visible final caption and yields between tokens when Whisper needs the decoder. Invalid revisions leave the Whisper caption visible.

#### 3. OBS Overlay & Desktop Operation

- **Local Browser Source.** The overlay serves versioned caption snapshots and waits for changes between updates. Choose **Gaming**, **Classic**, **Neon**, or **Minimal**, then adjust typography, outline, background transparency, caption duration, and positioning.
- **Tray controls and diagnostics.** Start or stop transcription, copy the overlay URL, clear captions, or open diagnostics from the notification area. The interface follows the system language by default and supports English, Italian, Spanish, French, and German.
- **Local processing and verified updates.** The app keeps caption history in the session and stores preferences and model files under local app data. Model downloads and update checks use the network. The updater checks stable GitHub Releases and verifies the installer against GitHub's SHA-256 asset digest before opening it with user approval.

---

### Screenshots

| Transcription | SmartText |
| :---: | :---: |
| <img src="docs/screenshots/transcription.png" alt="Whisper model, live mode, and backend settings" width="460" /> | <img src="docs/screenshots/smarttext.png" alt="SmartText censorship presets, custom words, and exceptions" width="460" /> |
| *Select the model and language, then check the active backend.* | *Preview censorship modes, custom words, and preset exceptions.* |
| **Overlay Styles** | **OBS &amp; Logs** |
| <img src="docs/screenshots/styles.png" alt="Overlay style controls with a live caption preview" width="460" /> | <img src="docs/screenshots/obs.png" alt="OBS Browser Source URL, WebSocket controls, and diagnostics" width="460" /> |
| *Tune caption appearance and positioning in the preview.* | *Copy the overlay URL or add it to the active scene via WebSocket.* |
| **Settings** | **System Tray** |
| <img src="docs/screenshots/settings.png" alt="Interface language, auto-start, and update settings" width="460" /> | <img src="docs/screenshots/tray.png" alt="Windows notification-area menu with capture and overlay controls" width="226" /> |
| *Set the interface language, auto-start behavior, and update checks.* | *Control transcription and access the overlay from the notification area.* |

---

### Architecture & Core Components

```text
[Microphones / Windows app processes]
                  |
                  v
[Capture threads + streaming resampler]
                  |
                  v
[Bounded per-source clip scheduling]
                  |
                  v
[Whisper ASR: faster-whisper / whisper.cpp Vulkan]
                  |
                  v
[SmartText filters] ---> [Session caption state] ---> [Desktop caption monitor]
         |                         ^    |
         +-> [Optional Qwen] ------+    +-> [Loopback HTTP] --> [OBS Browser Source]
                  revision
```

| Component | Path | Purpose |
| :--- | :--- | :--- |
| **Desktop App** | [`launch.py`](launch.py), [`app/main.py`](app/main.py) | PySide6 entry point, source and style editors, tray controls, diagnostics, and OBS WebSocket integration. |
| **Audio Capture & Scheduling** | [`app/audio.py`](app/audio.py), [`app/resampler.py`](app/resampler.py) | Microphone and process capture, streaming resampling, speech windows, and final-first clip scheduling. |
| **Inference** | [`app/engine.py`](app/engine.py), [`app/vulkan.py`](app/vulkan.py) | Whisper model loading, CPU and CUDA decoding, local whisper.cpp server integration, and optional Qwen revisions. |
| **Session Lifecycle & State** | [`app/controller.py`](app/controller.py), [`app/state.py`](app/state.py) | Coordinates worker shutdown and restart, guards writes by session, and maintains live caption state. |
| **Text Processing** | [`app/hallucinations.py`](app/hallucinations.py), [`app/smarttext.py`](app/smarttext.py), [`app/censor_presets/`](app/censor_presets/) | ASR cleanup, punctuation and capitalization, and multilingual censorship dictionaries. |
| **Browser Overlay** | [`app/overlay.py`](app/overlay.py), [`app/overlay.html`](app/overlay.html) | Loopback HTTP server, change-aware caption snapshots, and browser rendering. |
| **Preferences & Updates** | [`app/settings.py`](app/settings.py), [`app/updates.py`](app/updates.py), [`UPDATE_REPOSITORY`](UPDATE_REPOSITORY) | JSON preferences, model paths, release discovery, and installer digest verification. |
| **Windows Packaging** | [`build_windows.ps1`](build_windows.ps1), [`SubtitleForStream.iss`](SubtitleForStream.iss), [`windows-installer.yml`](.github/workflows/windows-installer.yml) | PyInstaller app bundle, Inno Setup installer, and CI tests, installer smoke test, and release publishing. |

---

### Quick Start & Installation

#### 1. Prebuilt Windows Installer

1. Download `SubtitleForStream-Setup-0.1.1-x64.exe` from the [latest GitHub Release](https://github.com/tonythewizard/SubtitleForStream/releases/latest). The release includes a SHA-256 checksum for the unsigned installer.
2. Run the installer and open **SubtitleForStream** from the Start menu. It installs for the current Windows user. The standard build downloads missing models on first use.
3. In **Sources**, enable your microphone or add a Windows app. Speak and check the caption monitor. Transcription starts automatically by default once the model is ready.

The installer targets **Windows 11 x64**. Start with **Automatic** and `tiny` for CPU inference. CUDA requires compatible CUDA/cuDNN runtime files. Vulkan requires a whisper.cpp server and GGML model. See the [v0.1.1 release notes](docs/releases/v0.1.1.md).

#### 2. Add the OBS Browser Source

1. In SubtitleForStream, open **OBS and logs** and copy the overlay URL. The default is `http://127.0.0.1:8765/overlay`.
2. In OBS Studio, add a **Browser** source, paste the URL, and set its dimensions to **1920 × 1080**.
3. Keep SubtitleForStream running while the scene is active. Use **Open overlay in browser** to preview captions or **Clear overlay** to remove captions currently displayed.

For automatic scene setup, enable the OBS WebSocket server under **Tools → WebSocket Server Settings**, then enter the password in **OBS and logs** if required. Select **Add overlay to the active OBS scene**. The app keeps the password in memory.

#### 3. Run & Build from Source

Install **Python 3.12 x64** with the Windows Python Launcher (`py`). From the repository root, run the [setup script](setup_windows.ps1) and launch the app.

```powershell
powershell -ExecutionPolicy Bypass -File .\setup_windows.ps1
.\run_windows.bat
```

For an installer build, install **Inno Setup 6**, then run:

```powershell
powershell -ExecutionPolicy Bypass -File .\build_windows.ps1
powershell -ExecutionPolicy Bypass -File .\build_installer.ps1
```

PyInstaller writes the app to `dist\SubtitleForStream\` and Inno Setup writes the installer to `installer\`. The [model-bundling build](build_windows_full.ps1) preloads Whisper `tiny` and `base` and the Qwen model. Qwen inference also requires the optional `llama-cpp-python` runtime.

#### 4. Configuration & Developer Tools

| Setting or Tool | Usage |
| :--- | :--- |
| **Preferences** | The app saves source, model, language, overlay, and update preferences in `%LOCALAPPDATA%\SubtitleForStream\config.json`. If the current data directory is absent, it reuses an existing `StreamCaptionsAI` directory. |
| **Local ports** | `obs_port` defaults to `8765` for the overlay. `obs_ws_port` defaults to `4455` for the OBS WebSocket connection. |
| **Vulkan setup** | With Visual Studio 2022 C++ tools and the Vulkan SDK installed, run `powershell -ExecutionPolicy Bypass -File .\setup_vulkan.ps1 -Model medium`. The [script](setup_vulkan.ps1) supports `-Check` and `-GpuIndex <index>`. Set `SUBTITLEFORSTREAM_VULKAN_DIR` to use an existing server and model directory. |
| **Live Whisper launch** | Run `.\.venv\Scripts\python.exe launch.py --whisper-live` to start with Whisper `medium`, Whisper-only processing, and live mode enabled. |
| **Two-source replay** | Run `.\.venv\Scripts\python.exe -m tools.replay --help` for the [developer replay tool](tools/replay.py), which accepts two WAV inputs and `--model` and `--device` options. |
| **Tests** | Install pytest with `.\.venv\Scripts\python.exe -m pip install pytest`, then run `.\.venv\Scripts\python.exe -m pytest -q`. See [`tests/`](tests/) for coverage of scheduling, filtering, resampling, overlay state, and update verification. |

---

### License

**SubtitleForStream** is licensed under the **GNU General Public License, Version 3 (GPL-3.0-only)**. See [`LICENSE`](LICENSE) for the full terms. Third-party packages, runtimes, and models retain their respective licenses.
