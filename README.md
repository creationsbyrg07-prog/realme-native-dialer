# RG Creations Dialer & InCallUI (Android 17)

**Owner / Publisher:** `rgcreations`

User-space Realme UI / ColorOS Dialer and InCallUI apps packaged and signed by **rgcreations** — no root, bootloader unlock, or system partition modifications required.

## Release Files

| File | Package Name | Size | SHA-256 |
| --- | --- | --- | --- |
| `dialer.apk` | `com.rgcreations.dialer` | 81,323,229 bytes | `7316D4546A5245BEFDC137655C600C0FC200930BD96610C428EF38C026925BED` |
| `incallui.apk` | `com.rgcreations.incallui` | 23,487,105 bytes | `A2AD95FB9A168670959AF4A39EF25DB74F3CB45C04ED1998DC83A9253D0E19BE` |

### Signature Verification
- **Owner / Issuer:** `CN=rgcreations, OU=rgcreations, O=rgcreations`
- **Certificate SHA-256:** `4370610527c500bd2113c53d75bad8cee00d7764807d1b19b484e574db7b6702`
- **Scheme:** APK Signature Scheme v3

Both APKs are signed with the same `rgcreations` certificate so their signature-level IPC permission (`com.rgcreations.permission.BIND_CUSTOM_INCALL`) is automatically granted.

## Requirements & Notes
- **Android version:** Android 17 / Realme UI 17 (`minSdkVersion 37` for `incallui.apk`).
- **Default Phone app:** Must be set to `com.rgcreations.incallui` (not `com.rgcreations.dialer`). Always open **Dialer** to place calls and view contacts; **InCallUI** automatically opens for outgoing and incoming call screens.
- **Call recording:** Disabled / hidden because Android 17 blocks two-way `VOICE_CALL` audio capture for unprivileged user apps.

---

## Step 1: Download & Install Both APKs

Download **`dialer.apk`** and **`incallui.apk`** from the latest GitHub Release, then install them using either option:

### Option A — Directly on your phone
1. Open your File Manager and install **`incallui.apk`**.
2. Install **`dialer.apk`**.
3. Continue to **Step 2** below to finish setup via ADB.

### Option B — Via ADB (recommended, auto-grants runtime permissions)
Connect your phone with USB Debugging or Wireless Debugging enabled, then run:

```bash
adb devices
adb install --no-incremental -r -g incallui.apk
adb install --no-incremental -r -g dialer.apk
```

> If more than one device appears in `adb devices`, add `-s <DEVICE_SERIAL>` right after `adb` in every command.

---

## Step 2: Connect ADB *(skip if you used Option B)*

Enable **Developer options → USB debugging** (or **Wireless debugging**), connect your phone to your PC, and verify:

```bash
adb devices
```

---

## Step 3: Set InCallUI as Default Phone App *(Required)*

```bash
adb shell cmd role add-role-holder --user 0 android.app.role.DIALER com.rgcreations.incallui
```

> **Important:** Do **not** run `telecom set-default-dialer com.rgcreations.incallui` for normal setup. That command sets a hidden ADB **override** that takes higher priority than **Settings → Default apps → Phone app**, which causes calls to stay routed to InCallUI even after you switch dialers in Settings.
>
> Using `cmd role add-role-holder` above lets you freely switch back to any other phone app in Settings anytime. If an override was ever set previously, clear it with:
> ```bash
> adb shell telecom set-default-dialer default
> ```

---

## Step 4: Disable Battery Optimization *(Recommended)*

Keeps Realme UI from killing incoming/outgoing call screens in the background:

```bash
adb shell cmd deviceidle whitelist +com.rgcreations.incallui
adb shell cmd deviceidle whitelist +com.rgcreations.dialer
```

---

## Step 5: Permissions on Realme UI

If you installed via **Option A** (File Manager), grant permissions manually on your phone:
1. **Settings → Apps → App management** *(tap ⋮ → Show system, or search "InCall" / "Call UI")*.
2. Open **InCallUI** → **⋮ → Allow restricted settings**.
3. **Permissions** → Allow **Phone**, **Call logs**, **Contacts**, **SMS**, **Notifications**, **Nearby devices**, **Camera**, and **Files/Storage**.
4. **Notifications** → Enable **Full-screen / Lock screen / Banner**.
5. **Settings → Apps → Special app access → Display over other apps** → Enable for **InCallUI**.
6. Repeat **Allow restricted settings** and **Permissions** for **Dialer** (`com.rgcreations.dialer`).

Optional ADB overlay / full-screen commands *(enable **Developer options → Disable permission monitoring** on Realme UI first)*:

```bash
adb shell cmd appops set com.rgcreations.incallui SYSTEM_ALERT_WINDOW allow
adb shell cmd appops set com.rgcreations.incallui USE_FULL_SCREEN_INTENT allow
```

---

## Step 6: Verify Setup

```bash
adb shell pm list packages com.rgcreations
adb shell cmd role get-role-holders android.app.role.DIALER
adb shell telecom get-default-dialer
```

Expected output:
```text
package:com.rgcreations.dialer
package:com.rgcreations.incallui
com.rgcreations.incallui
com.rgcreations.incallui
```

---

## Restore Stock Dialer *(Optional)*

```bash
adb shell telecom set-default-dialer default
adb shell cmd role add-role-holder --user 0 android.app.role.DIALER com.oplus.dialer
adb uninstall com.rgcreations.dialer
adb uninstall com.rgcreations.incallui
```

---

*Published by **rgcreations**.*
