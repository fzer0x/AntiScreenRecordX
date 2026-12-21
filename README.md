# AntiScreenRecordX

> **4-Layer Defense-in-Depth Anti-Screen-Recording, Anti-Screenshot & Anti-Malware Suite for Rooted Android (Android 11–16+ / ARM64)**

AntiScreenRecordX protects sensitive apps (messaging, banking, 2FA, crypto wallets) against screen recording, screenshots, Accessibility trojans, Notification spyware, Clipboard hijackers, ADB/Shell capture tools (`screencap`, `screenrecord`, `scrcpy`, `minicap`), and runtime instrumentation (`ptrace`/Frida) — **without injecting code into target apps** (Zero-Injection).

---

## Architecture (4 Defense Layers)

| Layer | Component | Scope | Focus |
| :--- | :--- | :--- | :--- |
| **Layer 1** | **LSPosed / libxposed API 102** | `system_server` | Window flags, Anti-Malware, MediaProjection & Assist |
| **Layer 2** | **SurfaceFlinger Native Hook** | `surfaceflinger` | Compositor-level framebuffer & secure-layer permission denial |
| **Layer 3** | **Headless Root Watchdog** | Root daemon | Real-time CLI capture neutralization & ptrace monitoring |
| **Layer 4** | **KernelPatch Module (Opt-in)** | Linux Kernel (GKI) | Synchronous 0 ms LSM hooks (APatch / KSU-Next / SukiSU) |

### Layer 1 — Framework (`system_server`, `PRIORITY_HIGHEST` / `PROTECTIVE`)
- **Surface Protection:** Enforces `WindowState.isSecureLocked()` and `SurfaceControl.Transaction` flags (`eSecure`, `eSkipScreenshot`), dynamic keyboard (IME) protection, and tapjacking/overlay blocking (`PRIVATE_FLAG_HIDE_NON_SYSTEM_OVERLAY_WINDOWS`).
- **Anti-Spyware & Anti-Trojan:** Blocks Recents snapshots, Accessibility trojans (Push, Pull, A11y screenshots, ATS `dispatchGesture`), NotificationListener snooping, and UID-verified cross-app Clipboard leaks.
- **Screen Capture & AI Blocking:** Hardens `MediaProjection`, Android 14–16 `ContentRecordingController`, `VirtualDisplay` flags, Assist/VoiceInteraction/ContentCapture, and `CaptureArgs` sanitization.

### Layer 2 — SurfaceFlinger Native GOT/PLT Hook (`libasrx_sf_hook.so`)
- ARM64 ELF GOT/PLT & `DT_ANDROID_RELA` hook running directly inside `surfaceflinger`.
- Intercepts `PermissionCache::checkCallingPermission` and `checkPermission` to deny `READ_FRAME_BUFFER`, `CAPTURE_VIDEO_OUTPUT`, `CAPTURE_BLACKOUT_CONTENT`, and `CAPTURE_SECURE_VIDEO_OUTPUT` for ADB shell (`uid=2000`), root CLI tools (`uid=0`), and unauthorized apps.
- Isolated via a dedicated SELinux file type (`asrx_data_file`).

### Layer 3 — Headless Root Watchdog & IPC (`asrx_overlay_host` / `CaptureGuard`)
- Monitors process launches via Linux Netlink Process Connector (`PROC_EVENT_EXEC` / `PROC_EVENT_COMM`) with `/proc` fallback to neutralize `screencap`, `screenrecord`, `scrcpy-server`, `minicap`, and `uiautomator`.
- Monitors `TracerPid` on protected apps, automatically re-injects SurfaceFlinger hooks after restarts, and authenticates IPC via `SO_PEERCRED`.

### Layer 4 — KernelPatch Module (`asrx_kpm.kpm`, Optional)
- Synchronous 0 ms kernel LSM hooks for **APatch**, **SukiSU-Ultra**, and **KernelSU-Next (KPM)** on Android GKI 5.10–6.6+ (AArch64):
  - `security_ptrace_access_check`: Blocks ptrace/Frida attach to protected app UIDs and the daemon.
  - `security_task_kill`: Full external fatal/stop signal protection for `asrx_overlay_host`.
  - `security_file_open`: Strictly UID-verified block on `/dev/dri/card*`, `/dev/graphics/fb*`, and `/proc/<daemon>/mem`.
  - `security_bprm_creds_from_file`: Synchronous exec block for CLI capture tools and ADB shell `memfd:` execution.
- Includes an automatic bootloop circuit-breaker (`kpm_boot_guard`).

---

## Role of the Magisk / KernelSU / APatch Module

While **LSPosed** provides **Layer 1** (`system_server` hooks), the root module (`magisk/`) provides the boot-time and system infrastructure required to run **Layers 2, 3, and 4**:

- **Systemless `surfaceflinger` Hook Mount:** Packages `libasrx_sf_hook.so` into `/system/lib64/libasrx_sf_hook.so` so `surfaceflinger`'s Bionic linker namespace allows `dlopen()` on Android 12–16 while keeping the app itself an ordinary uninstallable user app.
- **Minimal SELinux Policy (`sepolicy.rule`):** Creates a dedicated `asrx_data_file` type for `/data/system/antiscreenrecordx/` (so `surfaceflinger` never receives write access to global `/data/system/*`), allows `system_server` to connect to the root daemon IPC socket, and permits `surfaceflinger` to map/execute `libasrx_sf_hook.so`.
- **Boot Service & Watchdog Lifecycle (`service.sh`):** Waits for `sys.boot_completed=1`, extracts native binaries (`libantiscreenrecordx.so`, `libasrx_sf_inject.so`) from the installed APK, applies ownership/SELinux labels and `chattr +i` protection to `rules.conf`, writes `systemui_uid.conf`, and supervises `OverlayHostMain` (`asrx_overlay_host`) via `app_process64` with exponential backoff and log rotation.
- **SurfaceFlinger Hook Injection:** Runs `libasrx_sf_inject.so` on startup to inject `libasrx_sf_hook.so` into the running `surfaceflinger` process.
- **Opt-In Layer 4 KPM Loader:** Loads `asrx_kpm.kpm` via `ksud`, `apd`, or `kpatch` when `/data/adb/antiscreenrecordx/enable_kpm` is present, guarded by the `kpm_boot_guard` bootloop circuit-breaker (auto-disables KPM on the next boot if a kernel panic occurs before the 15 s stability check completes).
- **Safe Install & Clean Uninstall (`customize.sh`, `uninstall.sh`):** Enforces `arm64` + Android 11+ (API 30+) during installation; on uninstall, releases KPM kill-protection, unloads `asrx_kpm`, stops `asrx_overlay_host`, removes `chattr +i`, and cleans up `/data/adb/antiscreenrecordx` and `/data/system/antiscreenrecordx`.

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

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for the full release history and security fixes.

---

## Security & Disclaimer

- Layer 4 (KPM) is **opt-in** and includes an automatic bootloop circuit-breaker (`kpm_boot_guard`), but kernel-level hooks can still cause instability on non-standard/OEM kernels.
- This project is intended for **personal device privacy, defensive security research, and protecting your own sensitive applications**.

---

## License

**Closed Source – All Rights Reserved.**  
Redistribution, decompilation, reverse engineering, or modification without explicit permission from the author is prohibited.
