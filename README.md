# DroidDeck TB710FU

Custom ARM64 overlay build (fork) based on [Droid-Deck/DroidDeck](https://github.com/Droid-Deck/DroidDeck) (v0.8.0) for full Linux Desktop Mode and development workflows.  
This project was built and adapted entirely with AI assistance.

## Test Hardware
- **Tablet:** Lenovo Xiaoxin Pad Pro GT (`TB710FU`)
- **SoC / GPU:** Snapdragon 8 Gen 3 / Adreno 750
- **RAM / Display:** 8 GB RAM, 11.1" 3200×2000 (144 Hz)
- **OS:** Android 16 (ZUI)
- **Peripherals:** Magnetic Pogo-Pin keyboard with touchpad (`KB710U`)

## Added Features & Fixes
1. **Full TB710FU Touchpad & Keyboard Support:**
   - Touchpad handling ported from `termux/termux-x11` (`SOURCE_MOUSE` + `TOOL_TYPE_FINGER` detection, disables forced `PointerCapture`).
   - Smooth cursor movement, 1-finger tap (LMB), 2-finger tap (RMB), drag, 2D two-finger scrolling, and pinch zoom (`Ctrl + Wheel`).
   - Physical keyboard is no longer misdetected as a gamepad; `Esc`/`Back` and clipboard (`Ctrl+V`) pass straight to Linux, while the **System keys** companion captures `Win` and `Alt+Tab` via Accessibility.
2. **`posix_spawn` Fix for Google Antigravity IDE:**
   - Patched directly inside native `libddnatv-hook.so` (`posix_spawn_file_actions_addopen` and `posix_spawn_file_actions_addchdir_np` via `rewrite_path`).
3. **Auto-Updates Freeze Toggle:**
   - Available in **Settings → Launcher** and **Updates**.
   - Enabled by default for initial Linux runtime, Desktop Mode, and driver downloads; once turned OFF, blocks all auto-updates and prevents overwriting runtime files.

## Build & License
- Built automatically via GitHub Actions (`.github/workflows/build.yml`) using v2/v3 APK signing for Android 16 and supports side-by-side installation with upstream DroidDeck.
- License: **GPL-3.0** (upstream attributions to `Droid-Deck/DroidDeck` and `termux/termux-x11` preserved).
