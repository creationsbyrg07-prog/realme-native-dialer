# RG Creations Dialer & InCallUI v1.5 — Complete Setup Guide

This guide walks through a clean installation, permissions, and one-time setup for **unrooted two-way `VOICE_CALL` call recording** on **Android 17 / Realme UI / ColorOS 17**.

---

## Files & Verification

| File | Package | Size | SHA-256 |
| --- | --- | --- | --- |
| `dialer.apk` | `com.rgcreations.dialer` | 81,323,229 bytes | `6A06247A544EABF3C85D95134A95140ACD8FAF36326FB7122F029EF0BB374792` |
| `incallui.apk` | `com.rgcreations.incallui` | 23,634,709 bytes | `FED611082666899D1B11920DB1BAD474C9E06516965DD4C46F17BA5540986C31` |

- **Signer:** `CN=rgcreations, OU=rgcreations, O=rgcreations`
- **Cert SHA-256:** `4370610527c500bd2113c53d75bad8cee00d7764807d1b19b484e574db7b6702`

---

## Step 1: Remove Older Builds *(Recommended for Clean Install)*

If you previously installed an older build or test version:

```bash
adb shell telecom set-default-dialer default
adb uninstall com.rgcreations.dialer
adb uninstall com.rgcreations.incallui
```

---

## Step 2: Install Both APKs

Enable **Developer options → USB debugging** (or **Wireless debugging**), connect your phone to your PC, and confirm it appears:

```bash
adb devices
```

> If more than one device is listed, add `-s <DEVICE_SERIAL>` right after `adb` in every command below.

Install both APKs (using `--no-incremental -g` avoids Realme UI user-0 issues and auto-grants runtime permissions):

```bash
adb install --no-incremental -r -g incallui.apk
adb install --no-incremental -r -g dialer.apk
```

---

## Step 3: Set InCallUI as Default Phone App *(Required)*

```bash
adb shell cmd role add-role-holder --user 0 android.app.role.DIALER com.rgcreations.incallui
```

> **Important:** Use `cmd role add-role-holder` above — do **not** run `telecom set-default-dialer com.rgcreations.incallui`, which locks an override above **Settings → Default apps**.
>
> If an override was ever set earlier, clear it with:
> ```bash
> adb shell telecom set-default-dialer default
> ```

Always open **Dialer** (`com.rgcreations.dialer`) for contacts, call logs, and keypad. **InCallUI** (`com.rgcreations.incallui`) automatically launches for active call screens.

---

## Step 4: Grant Permissions & Battery Whitelist

```bash
# Required for automatic Developer Options / USB Debugging toggle on calls
adb shell pm grant com.rgcreations.incallui android.permission.WRITE_SECURE_SETTINGS

# Keep incoming/outgoing call screens and recorder alive in background
adb shell cmd deviceidle whitelist +com.rgcreations.incallui
adb shell cmd deviceidle whitelist +com.rgcreations.dialer
```

If Realme UI shows a `SecurityException` on `pm grant`, temporarily toggle **Developer options → Disable permission monitoring** ON, run the command again, and turn it back OFF afterwards.

Optional overlay / full-screen permissions (if needed on your ROM):

```bash
adb shell cmd appops set com.rgcreations.incallui SYSTEM_ALERT_WINDOW allow
adb shell cmd appops set com.rgcreations.incallui USE_FULL_SCREEN_INTENT allow
```

### Manual Permission Check (if installed via File Manager)

1. **Settings → Apps → App management** → search **InCallUI** (or **⋮ → Show system**).
2. Tap **⋮ → Allow restricted settings**.
3. **Permissions** → Allow **Phone**, **Call logs**, **Contacts**, **SMS**, **Microphone**, **Notifications**, **Nearby devices**, **Camera**, and **Music and audio / Files**.
4. **Notifications** → Enable **Full-screen / Lock screen / Banner**.
5. **Display over other apps** → Enable for **InCallUI**.
6. Repeat **Allow restricted settings** and **Permissions** for **Dialer** (`com.rgcreations.dialer`).

---

## Step 5: Set Up Offline Call Recording (Shizuku — thedjchi Fork)

1. Install the **thedjchi Shizuku fork** (`moe.shizuku.privileged.api`) on your phone: https://github.com/thedjchi/Shizuku/releases
2. Open **Shizuku** and enable **TCP Mode** (this allows Shizuku to wake via local loopback `127.0.0.1:5555` on mobile data or offline — no Wi-Fi required after initial pairing).
3. Start Shizuku once via Wireless Debugging (or `adb shell ...`).
4. Inside **Shizuku**, tap **View intents** and copy your **Auth Key**.
5. Open **Dialer → Settings → Call recording**:
   - Tap **Shizuku authorization** and approve the prompt once.
   - Verify **Auto-toggle permission** shows **Granted** (green).
   - Paste your key into **Intent auth key** and tap **Save**.
   - Keep **Gain boost** at **`1.0x`** for natural `VOICE_CALL` volume (increase only if a call sounds quiet).
   - Confirm the top card reads **Ready to record calls**.

> **Note:** On each call, pressing **Record** automatically enables Developer Options + USB Debugging, wakes Shizuku over `127.0.0.1:5555`, captures two-way `VOICE_CALL` audio via `RgDaemonRecorder`, exports the `.wav` file, and then shuts down Shizuku, USB Debugging, and Developer Options so banking/UPI apps remain unblocked.

---

## Step 6: Verify Installation

```bash
adb shell pm list packages com.rgcreations
adb shell cmd role get-role-holders android.app.role.DIALER
adb shell dumpsys package com.rgcreations.incallui | grep -E "versionName|WRITE_SECURE_SETTINGS: granted|API_V23: granted|RECORD_AUDIO: granted"
```

Expected output:

```text
package:com.rgcreations.dialer
package:com.rgcreations.incallui
com.rgcreations.incallui
    versionName=1.5
      android.permission.WRITE_SECURE_SETTINGS: granted=true
        moe.shizuku.manager.permission.API_V23: granted=true
        android.permission.RECORD_AUDIO: granted=true
```

On Windows CMD/PowerShell, replace `grep -E` with `findstr /R`.

---

## Where Recordings & Logs Are Saved

- **Call recordings:** `Internal storage / Recordings / Call Recordings /` (16 kHz mono 16-bit `.wav`)
- **Debug logs:** `Dialer → Settings → Call recording → Diagnostic logs → View`
  - Also stored at `/sdcard/Android/data/com.rgcreations.incallui/files/Recordings/logs.txt`

---

## Troubleshooting

| Symptom | Fix |
| --- | --- |
| "Could not wake Shizuku" | Confirm the **thedjchi** Shizuku fork is installed (not official Rikka Shizuku), **TCP Mode** is enabled, **Auth Key** is saved, and `WRITE_SECURE_SETTINGS` shows **Granted**. |
| "Authorize Call Recording in Shizuku settings" | Start Shizuku once, open **Dialer → Settings → Call recording**, and tap **Shizuku authorization**. |
| Banking/UPI app warns about Developer Options | Wait ~5 seconds after ending the call — InCallUI automatically turns off ADB and Developer Options after exporting the recording. |
| Call recording fails on a specific call | Open **Dialer → Settings → Call recording → Diagnostic logs → View → Copy** and inspect `logs.txt`. |
| Calls still open stock dialer | Re-run Step 3 and verify `cmd role get-role-holders android.app.role.DIALER` prints `com.rgcreations.incallui`. |

---

## Uninstall & Restore Stock Dialer

```bash
adb shell telecom set-default-dialer default
adb shell cmd role add-role-holder --user 0 android.app.role.DIALER com.oplus.dialer
adb uninstall com.rgcreations.dialer
adb uninstall com.rgcreations.incallui
```

---

*Published by **rgcreations**.*
