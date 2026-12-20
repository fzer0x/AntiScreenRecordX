# AntiScreenRecordX

> **4-Layer Defense-in-Depth Anti-Screen-Recording, Anti-Screenshot & Anti-Malware Suite for Rooted Android (Android 11–16+ / ARM64)**

AntiScreenRecordX protects sensitive apps (messaging, banking, 2FA, crypto wallets) against screen recording, screenshots, Accessibility trojans, Notification spyware, Clipboard hijackers, ADB/Shell capture tools (`screencap`, `screenrecord`, `scrcpy`, `minicap`), and runtime instrumentation (`ptrace`/Frida) — **without injecting code into target apps** (Zero-Injection).

---

## Architecture (4 Defense Layers)

| Layer | Component | Privilege / Scope | What It Protects Against |
| :--- | :--- | :--- | :--- |
| **Layer 1** | **LSPosed / libxposed API 102** (`SystemServerTouchModule`) | `system_server` (`PRIORITY_HIGHEST`, `PROTECTIVE`) | `WindowState.isSecureLocked()` + `SurfaceControl.Transaction` (`eSecure`, `eSkipScreenshot`), dynamic IME protection, tapjacking/overlay blocking (`PRIVATE_FLAG_HIDE_NON_SYSTEM_OVERLAY_WINDOWS`), Recents snapshot blocking, Accessibility trojans (Push, Pull, A11y screenshot, ATS `dispatchGesture`), NotificationListener snooping, UID-verified Clipboard protection, `MediaProjection` + Android 14–16 `ContentRecordingController`, `VirtualDisplay` flag stripping, Assist/VoiceInteraction/ContentCapture & `CaptureArgs` sanitization. |
| **Layer 2** | **SurfaceFlinger Native GOT/PLT Hook** (`libasrx_sf_hook.so`) | `surfaceflinger` (ARM64 ELF GOT/PLT + `DT_ANDROID_RELA`) | Intercepts `PermissionCache::checkCallingPermission` / `checkPermission` inside SurfaceFlinger to deny `READ_FRAME_BUFFER`, `CAPTURE_VIDEO_OUTPUT`, `CAPTURE_BLACKOUT_CONTENT`, and `CAPTURE_SECURE_VIDEO_OUTPUT` for ADB shell (`uid=2000`), root CLI tools (`uid=0`), and unauthorized apps. Scoped with dedicated SELinux type `asrx_data_file`. |
| **Layer 3** | **Headless Root Watchdog & IPC** (`asrx_overlay_host` / `CaptureGuard`) | Root daemon (`app_process64`) | Linux Netlink Process Connector (`PROC_EVENT_EXEC`/`COMM`) + `/proc` fallback neutralizing `screencap`, `screenrecord`, `scrcpy-server`, `minicap`, and `uiautomator`; `TracerPid` monitoring; automatic SurfaceFlinger re-injection on restart; `SO_PEERCRED`-authenticated abstract Unix socket IPC. |
| **Layer 4** | **KernelPatch Module (Optional)** (`asrx_kpm.kpm`) | Linux Kernel (GKI 5.10–6.6+, AArch64) | Synchronous 0 ms LSM hooks for **APatch / SukiSU-Ultra / KernelSU-Next (KPM)**: `security_ptrace_access_check` (Anti-Ptrace/Frida), `security_task_kill` (full daemon signal protection), `security_file_open` (UID-verified `/dev/dri/card*`, `/dev/graphics/fb*`, `/proc/<daemon>/mem` block), `security_bprm_creds_from_file` (synchronous CLI & ADB `memfd:` exec block). Includes an automatic bootloop circuit-breaker. |

---

## Features

- **Zero-Injection into Target Apps:** All framework hooks live strictly in `system_server` — apps like WhatsApp, banking apps, or Play Integrity checks inside target apps see no injected code.
- **Per-App Protection Modes:**
  - **Secure (Black):** Sets `eSecure` (`0x80`) — content renders black on capture/non-secure displays.
  - **SkipShot (Invisible):** Sets `eSkipScreenshot` (`0x40`) — layer is omitted from screenshots/screen recordings.
  - **Both:** Combines `eSecure` + `eSkipScreenshot` for maximum defense-in-depth.
- **Built-in In-App Magisk/KSU/APatch Module Installer:** Dynamically packages the flashable module ZIP on-device and installs/updates it with live terminal output.
- **Multi-Language UI (19 Languages):** Automatically follows the Android system language with **English** as the default fallback (supports EN, DE, ES, FR, IT, PT, NL, PL, RU, UK, TR, AR, ZH-CN, ZH-TW, JA, KO, HI, ID, VI).

---

## Requirements

- **Architecture:** `arm64-v8a`
- **Android Version:** Android 11 (API 30) or higher (tested up to Android 16 / API 36+)
- **Root:** Magisk, KernelSU / KernelSU-Next, SukiSU-Ultra, or APatch
- **Xposed:** LSPosed (libxposed API 101/102 compatible) with scope enabled for **System Framework (`system`)**
- *(Optional Layer 4 KPM)*: APatch, SukiSU-Ultra, or KernelSU-Next with KPM support

---

## Installation

1. Download the latest signed **AntiScreenRecordX** APK (and optionally the standalone Magisk/KSU/APatch module ZIP) from **GitHub Releases**.
2. Install the **AntiScreenRecordX** APK.
3. Open **LSPosed Manager**, enable **AntiScreenRecordX**, ensure **System Framework (`system`)** is checked, and do **not** select target user apps.
4. Open **AntiScreenRecordX**, grant Root access, and tap **Install Module** inside the **Magisk Module & Terminal** card (or flash `AntiScreenRecordX-magisk-release-<version>.zip` manually in Magisk/KSU/APatch).
5. **Reboot** your device.
6. Select the apps you want to protect and configure the desired Anti-Malware Hardening toggles.

---

## Security & Disclaimer

- Layer 4 (KPM) is **opt-in** and includes an automatic bootloop circuit-breaker (`kpm_boot_guard`), but kernel-level hooks can still cause instability on non-standard/OEM kernels.
- This project is intended for **personal device privacy, defensive security research, and protecting your own sensitive applications**.

---

## License

**Closed Source – All Rights Reserved.**  
Redistribution, decompilation, reverse engineering, or modification without explicit permission from the author is prohibited.
