# RG Creations Dialer & InCallUI

A **native Realme UI / ColorOS Dialer & InCallUI experience** packaged as regular user-space Android apps by **rgcreations** — complete with full calling UI, Live Alert banner, contacts management, and **unrooted two-way `VOICE_CALL` call recording**.

No root, no bootloader unlock, no Magisk/LSPosed modules, and no system partition modifications required.

---

## Why This Feels Truly Native

Unlike generic third-party dialers that try to imitate stock UI, this project ships the authentic dual-app architecture used by Realme UI / ColorOS:

| App | Package Name | Role |
| --- | --- | --- |
| **Dialer** | `com.rgcreations.dialer` | Keypad, call history, contacts, contact editor, search, call settings, and Call Recording setup entry |
| **InCallUI** | `com.rgcreations.incallui` | Default Phone role holder — handles incoming, outgoing, and ongoing call screens, lock-screen UI, Live Alert banner, and the call recording engine |

Both APKs are signed with the same **rgcreations** certificate and communicate privately through a signature-level IPC permission (`com.rgcreations.permission.BIND_CUSTOM_INCALL`). You open **Dialer** just like your stock Phone app; **InCallUI** handles every call seamlessly behind the scenes.

---

## Complete Feature Breakdown

### Phone & Dialer (`com.rgcreations.dialer`)
- **Native Dialpad & Smart Search** — Smooth Realme UI / ColorOS keypad with fast T9/contact lookup and direct call actions.
- **Call History & Details** — Full native call log view with missed-call tracking, per-contact history, and quick redial/message shortcuts.
- **Contacts Management** — Native contacts list, editor, contact photos, Omoji photo toggle, default save account selector, and display filtering (*only show contacts with numbers*).
- **Sorting & Display Options** — Customize name format and sort order, kana sort option, import/export contacts (vCard), SIM contacts management, and duplicate contact merging.
- **Built-In Settings Hub** — Access **Incoming Call Display** (*Live Alert banner* toggle), **System call settings** (SIM, call forwarding, call waiting), and **Call recording** setup directly inside Dialer Settings.
- **Full Light & Dark Mode** — Follows system theme automatically using native COUI design tokens.

### In-Call Experience (`com.rgcreations.incallui`)
- **Authentic Native Call Screens** — Full-screen incoming, outgoing, active, and lock-screen call UI styled natively for Realme UI / ColorOS (including poster/photo call styles and tablet/foldable layouts).
- **Live Alert Banner** — Floating Live Alert / capsule-style call banner when your phone is unlocked, toggleable right from Dialer Settings.
- **Complete Call Controls** — Speaker, mute, hold/resume, Bluetooth audio routing, watch audio switch support, keypad (DTMF), add call, merge/conference, and quick SMS reply.
- **Network & Calling Indicators** — Support for dual-SIM calls, HD / Vo5G status icons, adaptive call volume, and RTT calling.
- **System Call Settings Shortcut** — Jump straight to carrier settings (SIM, call forwarding, call waiting) from within the app.
- **Non-Rooted Coexistence** — Keeps your stock system dialer completely untouched; you can switch back anytime from **Settings → Default apps → Phone app**.

### Two-Way Call Recording (No Root)
ColorOS blocks standard user apps from capturing the remote caller's voice. **RG Creations InCallUI** solves this without root using a self-contained Shizuku (`uid:2000`) capture engine:

- **True Two-Way `VOICE_CALL` Audio** — Records both sides clearly at **16 kHz, mono, 16-bit PCM WAV** directly from `AudioSource.VOICE_CALL` (`src=4`) using proper `com.android.shell` attribution.
- **Works on Wi-Fi, Mobile Data, or Offline** — Integrates with the [thedjchi Shizuku fork](https://github.com/thedjchi/Shizuku) in local **TCP loopback mode (`127.0.0.1:5555`)**. Once paired once, call recording no longer needs Wi-Fi or an active PC connection.
- **Automatic Developer Options & USB Debugging Toggle** — Using `WRITE_SECURE_SETTINGS`, pressing **Record** automatically enables Developer Options + USB Debugging, wakes Shizuku over local TCP, and **shuts both back off automatically after the call ends** so banking and UPI apps stay unblocked.
- **Detached Background Capture Daemon** — Runs audio capture in a standalone detached `uid:2000` daemon (`RgDaemonRecorder`) completely isolated from Shizuku's 5-second `UserService` watchdog, `shizuku_server` restarts, and mid-call network switches (Wi-Fi ↔ mobile data).
- **Automatic MediaStore Export** — Every completed call recording is finalized cleanly and exported straight to **Internal storage → Recordings → Call Recordings** so it shows up immediately in your Files and Music/Recorder apps.
- **Audio Tuning & Soft Limiter** — Adjust software **Gain boost** (`1.0x–6.0x`) and toggle the **Soft limiter** to prevent clipping on loud peaks while boosting quiet voices.
- **Native COUI Call Recording Setup Screen** — Accessible from **Dialer → Settings → Call recording**, styled to match the app's native Light/Dark Settings UI:
  - Live readiness status summary (*Ready to record calls* / *Setup needed*)
  - One-tap **Shizuku authorization** status & prompt
  - Live **Auto-toggle permission** (`WRITE_SECURE_SETTINGS`) status with copyable ADB grant command
  - Inline **Intent auth key** input & **Save** button for the thedjchi Shizuku fork
  - **Microphone**, **Notifications**, and **App info** shortcuts
  - **Gain boost** slider and **Soft limiter** switch
  - Built-in **Diagnostic logs** (`logs.txt`) viewer with **Copy** and **Clear** controls

---

## How Call Recording Works Under the Hood

```text
Tap Record during a call
        │
        ▼
Enable Dev Options + USB Debugging (adb_wifi_enabled=0)
        │
        ▼
Wait for TCP 127.0.0.1:5555 → Wake thedjchi Shizuku (Auth Key)
        │
        ▼
Spawn detached uid:2000 daemon (RgDaemonRecorder) via setsid app_process
        │
        ▼
Capture AudioSource.VOICE_CALL (src=4) with com.android.shell attribution
        │
        ▼
Stop / hang up → Finalize WAV header → Export to Recordings/Call Recordings
        │
        ▼
Stop Shizuku + Turn OFF USB Debugging & Developer Options (always, in finally)
```

---

## Requirements

- **Device / OS:** Realme UI / ColorOS device running **Android 17** (see individual release notes for exact SDK compatibility).
- **PC with ADB (one-time setup):** Needed once to assign the Default Phone role (`com.rgcreations.incallui`), whitelist battery optimization, and optionally grant `WRITE_SECURE_SETTINGS`.
- **Call Recording (optional):** Requires the [thedjchi Shizuku fork](https://github.com/thedjchi/Shizuku) (`moe.shizuku.privileged.api`) with **TCP Mode** enabled and your Auth Key saved in **Dialer → Settings → Call recording**.

---

## Security & Trust Model

- **Zero Root / Zero System Edits** — Installs as standard user apps; stock dialer and system partitions remain unmodified.
- **Same-Signature Private IPC** — `dialer.apk` and `incallui.apk` share the exact `rgcreations` signing key (`CN=rgcreations, OU=rgcreations, O=rgcreations`), preventing unauthorized apps from invoking InCallUI's private components.
- **Safe for Banking & UPI Apps** — Developer Options and USB Debugging are turned on only for the duration of a recorded call and automatically switched off as soon as recording stops.
- **Local-Only Audio** — Recordings and diagnostic logs stay strictly on your device. No cloud upload, telemetry, or external recording servers.

---

## Quick Install

Download **`dialer.apk`** and **`incallui.apk`** from the **Releases** page, connect your device via ADB, and run:

```bash
adb install --no-incremental -r -g incallui.apk
adb install --no-incremental -r -g dialer.apk
adb shell cmd role add-role-holder --user 0 android.app.role.DIALER com.rgcreations.incallui
adb shell pm grant com.rgcreations.incallui android.permission.WRITE_SECURE_SETTINGS
adb shell cmd deviceidle whitelist +com.rgcreations.incallui
adb shell cmd deviceidle whitelist +com.rgcreations.dialer
```

For full step-by-step instructions, Realme UI restricted settings, Shizuku TCP mode setup, troubleshooting, and restoring the stock dialer, read **[SETUP.md](SETUP.md)**.
For version-by-version release notes and SHA-256 checksums, read **[CHANGELOG.md](CHANGELOG.md)**.

---

## Notes & Disclaimer

- Always open **Dialer** (`com.rgcreations.dialer`) for contacts, call history, and keypad. **InCallUI** (`com.rgcreations.incallui`) must hold the Default Phone role so active calls display properly.
- Call recording laws differ by country and state. Ensure you comply with local laws and obtain consent where required before recording calls.

*Published by **rgcreations**.*
