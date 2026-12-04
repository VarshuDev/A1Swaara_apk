# 🎵 A1 Swaara — Official Android APK Distribution

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Android-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Android" />
  <img src="https://img.shields.io/badge/Latest_Release-v1.0.7-FF2DAA?style=for-the-badge" alt="v1.0.7" />
  <img src="https://img.shields.io/badge/Audio-320_kbps_Lossless-20CFFF?style=for-the-badge" alt="Audio" />
  <img src="https://img.shields.io/badge/Author-VarshuDev-7F52FF?style=for-the-badge&logo=github&logoColor=white" alt="Author" />
</p>

<p align="center">

[![Domain by devs.li](https://devs.li/badge.svg)](https://swaara.devs.li)

</p>

- **Official Website**: [https://swaara.devs.li](https://swaara.devs.li)

Official standalone distribution repository for **A1 Swaara** Android APK packages & Delta OTA patches.

---

## 📦 Direct APK Downloads

| Release | Version Code | Package Size | Status | Direct Download | SHA256 Checksum |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **v1.0.7** | `8` | **12.97 MB** | 🟢 **Latest** | [Download APK](A1_Swaara_v1.0.7.apk) | `4cf48af5212fbdcb07f638635a423695af927322b21cb8d40bbd574e54f4d3c5` |
| **v1.0.6** | `7` | 12.94 MB | ⚪ Archived | [Download APK](A1_Swaara_v1.0.6.apk) | `c9d708a3d7f46cc5d773d257eca27266fc8d3eba72f25cf04e82facb7001a617` |
| **v1.0.5** | `6` | 12.94 MB | ⚪ Archived | [Download APK](A1_Swaara_v1.0.5.apk) | `86e5c2fac2b7e32f46b981837a5bf53692a06afb83e5c79ecc714bfa6b31a0ba` |
| **v1.0.4** | `5` | 12.84 MB | ⚪ Archived | [Download APK](A1_Swaara_v1.0.4.apk) | `2ab0e8c35630271d801d730b75b578bc141f4073e6ef2839537abc40d950abd5` |
| **v1.0.3** | `4` | 12.81 MB | ⚪ Archived | [Download APK](A1_Swaara_v1.0.3.apk) | `d2c382f6e9cbe878bdf1b3ea5fbdfcbb662bfa67eeecbfa0f64c679a7812ecf6` |
| **v1.0.2** | `3` | 12.81 MB | ⚪ Archived | [Download APK](A1_Swaara_v1.0.2.apk) | `401aadb43632fd63fabda698831becd5aca3df57575fc3f1d3d85a21f6701a8d` |

- **OTA Configuration Manifest**: [`version.json`](version.json)
- **Delta Patches Directory**: [`patches/`](patches/)
- **Official GitHub Releases**: [Releases Page](https://github.com/VarshuDev/A1Swaara_apk/releases)
- **Source Code Repository**: [VarshuDev/A1Swaara](https://github.com/VarshuDev/A1Swaara)

---

## ⚡ What's New in v1.0.7

- **Dual-Track Sovereign OTA System**: Supports both Play Store-style background auto-updates and classic direct GitHub full APK downloads.
- **Binary Delta Patching (`SWAARADIFF1`)**: Downloads compact binary diff patches instead of the full APK for future updates, reconstructing bit-exact packages on device with SHA-256 verification.
- **Android 12+ Silent Self-Updates**: Uses native `PackageInstaller` sessions (`USER_ACTION_NOT_REQUIRED`) to apply background updates without intrusive popups.
- **Autonomous Background Worker**: Periodic WorkManager checks constrained to unmetered Wi-Fi & healthy battery.
- **OTA Settings Controls**: Configure Background Auto-Updates, Wi-Fi Only mode, and Silent Install permission directly in **Settings → About**.

---

## 📲 Installation Guide

1. Download [`A1_Swaara_v1.0.7.apk`](A1_Swaara_v1.0.7.apk) to your Android device (required once to enable background delta updates for `v1.0.8+`).
2. Tap the downloaded file to install.
3. In **A1 Swaara → Settings → About → Background Auto-Update (OTA)**, tap **Silent Install Permission** once to enable hands-free background updates on Android 12+.
4. Enjoy automatic delta updates on all future releases!

---

## 🛠️ Verification

You can verify package integrity via PowerShell or terminal:

```bash
sha256sum A1_Swaara_v1.0.7.apk
# Expected: 4cf48af5212fbdcb07f638635a423695af927322b21cb8d40bbd574e54f4d3c5
```

---

## 👨‍💻 Author & Repository

- **Author**: [VarshuDev](https://github.com/VarshuDev)
- **Source Code**: [A1Swaara on GitHub](https://github.com/VarshuDev/A1Swaara)
