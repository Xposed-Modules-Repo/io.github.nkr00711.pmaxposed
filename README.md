<div align="center">

<p><strong>English</strong> | <a href="README_zh.md">简体中文</a></p>

<img src="design/pma-privacy-logo.png" width="220" height="220" alt="ProtectMyAndroid Logo" />

# ProtectMyAndroid (PMA)

[![Latest release](https://img.shields.io/github/v/release/Xposed-Modules-Repo/io.github.nkr00711.pmaxposed?color=0EA5E9&label=Release&style=for-the-badge)](https://github.com/Xposed-Modules-Repo/io.github.nkr00711.pmaxposed/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/Xposed-Modules-Repo/io.github.nkr00711.pmaxposed/total?color=3DDC84&logo=android&logoColor=fff&style=for-the-badge)](https://github.com/Xposed-Modules-Repo/io.github.nkr00711.pmaxposed/releases)
[![Download](https://img.shields.io/badge/Download-Latest%20APK-3DDC84?logo=github&logoColor=fff&style=for-the-badge)](https://github.com/Xposed-Modules-Repo/io.github.nkr00711.pmaxposed/releases/latest)

[![Android 8.0+](https://img.shields.io/badge/Android-8.0%2B-3DDC84?logo=android&logoColor=fff&style=for-the-badge)](#how-to-use)
[![Framework required: Vector, LSPosed or LSPatch](https://img.shields.io/badge/Required-Vector%20%7C%20LSPosed%20%7C%20LSPatch-0EA5E9?style=for-the-badge)](#how-to-use)
[![Xposed API 102](https://img.shields.io/badge/Xposed%20API-102-1D4ED8?style=for-the-badge)](#requirements)

[![GitHub stars](https://img.shields.io/github/stars/NKR00711/ProtectMyAndroid?label=GitHub%20stars&color=0EA5E9&style=for-the-badge)](https://github.com/NKR00711/ProtectMyAndroid)
[![Xposed Repo stars](https://img.shields.io/github/stars/Xposed-Modules-Repo/io.github.nkr00711.pmaxposed?label=Xposed%20Repo%20stars&color=0EA5E9&style=for-the-badge)](https://github.com/Xposed-Modules-Repo/io.github.nkr00711.pmaxposed)
[![Telegram](https://img.shields.io/badge/Telegram-PMAXposed-229ED9?logo=telegram&logoColor=fff&style=for-the-badge)](https://t.me/PMAXposed)
[![Patreon](https://img.shields.io/badge/Patreon-Join%20Now-FF424D?logo=patreon&logoColor=fff&style=for-the-badge)](https://www.patreon.com/c/devemperor)
[![License](https://img.shields.io/badge/Privacy-Per--App%20Spoofing-0284C7?style=for-the-badge)](#features)

🛡️ **Per-app Android privacy spoofing & anti-fingerprinting Xposed module (API 102)** 🛡️

Create virtual device profiles, override 58 privacy signals independently per app, import/export profiles via JSON or URLs, and restore configurations automatically even if app data is cleared.

</div>

---

## ✨ Highlights

- **Zero System Framework Hook Needed**: Hooks run cleanly inside user target apps (`API 102` remote preferences), without modifying `System Framework` or system UID processes.
- **Unique Per-Install Default Profile**: On first launch, PMA automatically generates a fresh device profile with randomized realistic identifiers (including **App Set ID**, **Android ID**, **Advertising ID**, **IMEI**, **MAC**, **GSF ID**, **MediaDrm ID**, and regional carrier/network details).
- **Per-App Profiles & Overrides**: Assign a reusable profile to any app, or customize individual fields on top of a profile.
- **58 Privacy Hooks Across 7 Categories**: Spoof values, randomize per app, keep system default, or hide sensitive signals completely.
- **Automatic Persistent Backup**: Backs up profiles, app rules, and generated random values to Xposed remote storage (`pma_backup`) and `Documents/ProtectMyAndroid/pma_backup.json` (Android 10+), restoring them automatically after clearing app data.
- **Modern Material / Glass UI**: Searchable app list, interactive world-map coordinate picker, profile JSON import/export, and customizable glass/floating navigation styling.

---

<a id="requirements"></a>

## 📋 Requirements

| Component | Requirement |
| --- | --- |
| **Android Version** | Android **8.0+** (API 26+, tested through Android 14 / 15) |
| **Rooted Xposed** | Any **Xposed API 102** manager (**LSPosed** / **Vector** / JingMatrix LSPosed) |
| **Non-Root** | **LSPatch** with Xposed API 102 runtime support |

---

<a id="how-to-use"></a>

## 🚀 Usage Guide

### 1. Install & Activate the Module
1. Download the latest APK from [**Releases**](https://github.com/NKR00711/ProtectMyAndroid/releases/latest) and install **ProtectMyAndroid (`PMA`)**.
2. Open your Xposed manager (**LSPosed** or **Vector**) → **Modules** → enable **ProtectMyAndroid**.
3. Select the **target apps** you want to protect in the module scope.
   > **Note**: Do **not** hook `System Framework` or system UID apps — PMA intentionally applies hooks only inside non-system target applications. You can also request scope approval for an app directly from inside PMA's **App Editor**.
4. Force-stop or restart the target app after enabling scope or updating rules.

### 2. Quick Start with the Default Profile
1. Open **PMA**.
2. On first launch, PMA checks remote/external backups and otherwise creates a unique **Default Profile** pre-populated with all spoofed identifiers, carrier data, build metadata, and hide protections.
3. Go to **Apps**, pick an app, select the default profile (or any profile you created), and save.
4. Make sure the **Xposed Scope** chip/toggle is approved for that app, then **Force Stop** and relaunch the target app to apply all rules.

### 3. Understanding Rule Modes
Every option inside a profile or app override can be set to one of these modes (depending on the field):

| Mode | Behavior |
| --- | --- |
| **System default** | Passes through the real device value untouched. |
| **Hide** | Suppresses or returns empty/neutralized data (e.g., hides Wi-Fi scans, app visibility, mock location flags, HTTP proxy, developer/USB debug state, WebView/Canvas/WebGL/Audio/WebRTC fingerprinting, paired Bluetooth list, cell info, or SIM subscriptions). |
| **Random value** | Automatically generates a persistent per-app random value synced cleanly to the target app. |
| **Custom value** | Sets an exact validated value (with a quick one-tap generator button inside the value editor popup). |

### 4. Managing Profiles, JSON Import/Export & Deep Links
1. Open the **Profiles** tab:
   - Tap **New profile** to create a device persona from scratch.
   - Tap any existing profile to edit its 7 rule categories or **Export / Share** it as JSON.
2. **Import Profiles**:
   - Tap **Import profile** in the **Profiles** tab (or Quick Actions on **Home**).
   - Choose either a **JSON URL** (`http://` / `https://`) or pick a local **`.json` file** from storage.
   - Both single-profile objects and multi-profile arrays (`{ "profiles": [...] }`) are supported.

<details>
<summary>Example Profile JSON Template</summary>

```json
{
  "name": "Pixel 9 Pro (US / T-Mobile)",
  "rules": {
    "Android ID": "8f3c1b29a4d7e605",
    "Advertising ID": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
    "App Set ID": "3f4a19b2-6d1e-4b82-9a14-7c8d2e5f0139",
    "Carrier name": "T-Mobile",
    "Carrier code": "310260",
    "SIM country": "us",
    "Last known location": "40.71280,-74.00600",
    "Time zone": "America/New_York",
    "Brand": "google",
    "Model": "Pixel 9 Pro",
    "Android version": "15",
    "SDK version": "35",
    "Wi-Fi scans": "HIDE",
    "App visibility": "HIDE",
    "Developer & USB debug state": "HIDE",
    "WebView & GPU fingerprint": "HIDE"
  }
}
```

</details>
3. **Deep Link Support**:
   - PMA handles `pma://profile` and `pma://import` deep links with `url`, `json`, `data`, or base64 `b64` query parameters (e.g. `pma://profile?url=https://.../profile.json`).

### 5. Persistent Backup & Clear-Data Recovery
- Whenever you save profiles or assign apps, PMA automatically backs up your complete state (profiles, per-app rules, and generated per-app random values) to:
  - Xposed framework remote preferences & remote file (`pma_backup` / `pma_backup.json`)
  - Shared external storage via `MediaStore` (`Documents/ProtectMyAndroid/pma_backup.json` on Android 10+)
- You can also manually export or restore a full JSON config backup (all profiles, app rules, and generated IDs) at any time from **Settings → Backup & restore**, or view live repository stats and support links in **Settings → About ProtectMyAndroid**.
- If you clear PMA app data in Android Settings and reopen the app, PMA automatically restores your backed-up configuration as soon as it starts or rebinds to the Xposed service.

### 6. Customizing Appearance (Settings Tab)
- Toggle **Glassmorphism** effects for headers and bars.
- Switch between a **Floating bar** and standard bottom navigation bar.
- Adjust accent colors and **Reduce motion**.
- *(Debug builds only)* Enable **Debug hook traces** in Settings to inspect hook activity via `logcat` (`PMA`).

---

<a id="features"></a>

## 🧩 Supported Privacy Hooks (58 Rules)

<details>
<summary><strong>Device Identifiers (10)</strong></summary>

- **Android ID (SSAID)** — Spoof or randomize per app
- **Advertising ID (AAID)** — Spoof or randomize Google Advertising ID
- **App Set ID** — Spoof or randomize Google Play App Set ID
- **OEM Advertising ID (OAID)** — Spoof or randomize vendor OAID
- **Device Serial** — Spoof or randomize hardware serial number
- **IMEI & IMEI (Slot 2)** — Spoof or randomize per SIM slot
- **MEID** — Spoof or randomize CDMA hardware ID
- **MediaDrm Device ID** — Spoof or randomize Widevine / DRM device ID
- **Google Services Framework ID (GSF ID)** — Spoof or randomize GSF device ID

</details>

<details>
<summary><strong>SIM & Carrier (11)</strong></summary>

- **SIM Serial (ICCID)** & **Subscriber ID (IMSI)** — Spoof or randomize SIM card identifiers
- **Phone Number**, **Voicemail Number**, & **Voicemail Label** — Spoof or randomize telephony numbers
- **SIM Group ID** — Spoof or randomize SIM group identifier
- **Carrier Name**, **Carrier Code (MCC+MNC)**, & **SIM Country ISO** — Spoof carrier identity
- **Active SIM Subscriptions** — Hide or spoof active subscription records (`Carrier/MCCMNC/ISO`)
- **Cell Information** — Hide or spoof cell tower & location info (`MCC/MNC/LAC/CID`)

</details>

<details>
<summary><strong>Wi-Fi, Bluetooth & Network (10)</strong></summary>

- **Wi-Fi MAC**, **SSID**, **BSSID**, & **Wi-Fi Scans** — Spoof Wi-Fi info or hide nearby scan results
- **Bluetooth Address**, **Bluetooth Name**, & **Paired Bluetooth Devices** — Spoof adapter info or hide/spoof paired devices
- **LAN Discovery** — Hide or spoof local network IPv4 & discovery responses
- **Network Transport** — Spoof active transport (`cellular`, `wifi`, `ethernet`, `vpn`) or hide transport details
- **HTTP Proxy** — Spoof proxy (`host:port` / `user:pass@host:port`) or hide system proxy state

</details>

<details>
<summary><strong>Location, Region & Accounts (6)</strong></summary>

- **Last Known Location** — Interactive map coordinate picker & location spoofing
- **Mock Location** — Hide mock-location detection flags
- **Region** & **Time Zone** — Spoof country code & IANA time zone
- **Accounts** — Hide or spoof system / email account lists
- **App Visibility** — Hide non-system installed apps from app queries

</details>

<details>
<summary><strong>Device Hardware, Build & WebView (21)</strong></summary>

- **Device & Build Fields**: Device name, Brand, Manufacturer, Model, Build product, Build device code, Build ID, Build fingerprint, **Android version**, **SDK version**, Incremental version, Security patch, Bootloader, Build host, Build user
- **Developer & USB Debug State** — Hide developer options & USB debugging flags
- **Sensors** — Hide sensor lists or add synthetic jitter (`1–25%`)
- **Battery Information** — Spoof battery capacity (`1000–10000` mAh)
- **Display Metrics** — Spoof resolution & DPI (`WxH@DPI`)
- **Default WebView User-Agent** — Spoof WebView user-agent string
- **WebView & GPU Fingerprint** — Hide or neutralize Canvas, WebGL, Audio, and WebRTC fingerprinting

</details>

---

## ☕ Support / Buy Me a Coffee

Maintaining and updating the module takes time and effort. If ProtectMyAndroid helps protect your privacy, consider supporting development:

- [![Support on Patreon](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-Patreon%20-FF424D?logo=patreon&logoColor=fff&style=for-the-badge)](https://www.patreon.com/c/devemperor)

---

## ⚠️ Disclaimer

- This project is intended strictly for privacy research, security testing, and educational use.
- You are solely responsible for how you configure and use this module on your device.
- Please comply with applicable laws and the terms of service of any applications you test.

---

## ⭐ Star History

[![Star History Chart](https://api.star-history.com/chart?repos=NKR00711/ProtectMyAndroid%2CXposed-Modules-Repo/io.github.nkr00711.pmaxposed&type=date&legend=top-left)](https://www.star-history.com/?repos=NKR00711%2FProtectMyAndroid%2CXposed-Modules-Repo%2Fio.github.nkr00711.pmaxposed&type=date&legend=top-left)
