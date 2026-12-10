<div align="center">

# 🌌 Astral Hub Core

**A crimson liquid-glass WebUI module for performance tuning and per-game profiles on Android.**

by **Curtyyy Official On TikTok**

![version](https://img.shields.io/badge/version-v5.2-ff1744)
![root](https://img.shields.io/badge/root-KernelSU%20%7C%20SukiSU%20%7C%20KSU%20Next%20%7C%20APatch%20%7C%20Magisk-informational)
![nonroot](https://img.shields.io/badge/non--root-AxManager%20%2B%20ShizukuNext-success)

📥 [Download](HERE) · 💬 [Channel Updates](HERE) · 💬 [Channel Discussion](HERE)

</div>

---

## ✨ Overview

Astral Hub Core gives you one WebUI to control background apps, performance tweaks, per-game profiles, device information and device spoofing. **Everything is OFF after install.** Nothing changes until you turn it on in the WebUI and tap **Apply**.

The module adapts to how it was installed:

| Installed in | Mode | What the Performance tab shows |
|---|---|---|
| AxManager + ShizukuNext | **Non-root** | Only the tweaks that work without root |
| KernelSU, SukiSU, KernelSU Next, APatch, Magisk | **Root** | Root tweaks, device spoofing **and** all non-root tweaks |

---

## 📱 Tabs

| Tab | What it does |
|---|---|
| **Background Apps** | Scan your apps and restrict background activity for the ones you choose |
| **Performance** | Display, network, memory and kernel tweaks, with a compatibility check |
| **Game Profiles** | Per-app profiles: refresh rate, resolution downscaling, DND, preload, priority and more |
| **Device Info** | Live device details, battery, thermals and usage graphs |
| **Tools** | Banners, themes, language, visual effects, presets, backup/restore, activity log, safe mode |

---

## 🚀 Features

### 🎮 Game Profiles
- Per-game refresh rate, limited to what your screen really supports (60 / 90 / 120 / 144 / 165 Hz)
- **Resolution downscaling**, with three methods:
  - **Game only**: lowers only the game's resolution; your screen size stays normal (Android 13+, game must be recognised by Android)
  - **Screen resize**: lowers the whole screen while the game is open and restores it when you leave (works on every Android version)
  - **Auto** (default): tries Game only first, then falls back to Screen resize
- Do Not Disturb, bypass charging, asset preload, process priority
- Auto profiles by battery level or charging state
- **Notification Meter (beta)**: live FPS, battery and CPU temperature, and ping while the game is open. FPS shows `N/A` on devices that don't expose frame timing

### ⚙️ Performance
- **Network & Display** *(root and non-root)*: Private DNS (Off / Automatic / Cloudflare / Google / AdGuard), Data Saver, Screen Timeout
- **Memory & Storage** *(root)*: zRAM size and algorithm, swappiness, VFS cache pressure, storage read-ahead, TCP congestion control
- **Compatibility Check**: shows what your device supports and locks the tweaks it can't run
- Every kernel value is saved first and restored by **Reset**

### 🎭 Device Spoofing *(root)*
Powered by the Astral Hub Spoof Engine, with built-in device profiles and a custom device form.
- Safe by default: only the normal device name, brand and manufacturer are changed
- Optional **Deep Spoof** (vendor / odm / system_ext) for games that still detect your real device. This is the most likely thing to cause a bootloop, so leave it off unless you need it
- Optional refresh-rate matching, capped to what your panel supports

### 🎨 WebUI
- Crimson liquid-glass design with selectable banners and colour themes
- **Visual Effects**: Full / Smooth / Lite, for the best balance between looks and speed
- Bottom-sheet dropdowns, segmented choosers and a premium resolution slider
- English and Filipino labels
- Backup and restore of all settings, plus a guided tour

---

## 📥 Installation

### Root (KernelSU / SukiSU / KernelSU Next / APatch / Magisk)
1. Download `V<version>_Astral_Hub_Core_CurtyyyOfficialOnTikTok.zip`
2. Flash it in your root manager's module page
3. Reboot
4. Open the module's WebUI

### Non-root (AxManager + ShizukuNext)
1. Make sure ShizukuNext is running and AxManager has permission
2. Install the zip in AxManager's plugin page
3. Open the WebUI

> **Tip:** Scan, toggle what you want, then tap **Apply**. Tap **Reset** to restore everything to Android's defaults.

---

## 🔍 Conflict Detection

When flashing on a root manager, the installer scans your modules.

- **Major conflict → the install stops** and shows the exact module name, its id and the reason. This covers older Astral/Curtyyy loaders, other spoofing modules (including the standalone Spoof Engine, which is built in now), performance tuners (Encore, AZenith, KTweak, LSpeed, Uperf, Legendary), refresh-rate modules and zRAM/swappiness modules.
- **Minor conflict → a note only**, and the install continues. This covers game texture modules, thermal, charging/bypass and DNS modules.
- Detection matches module names, so an unusual name can slip through. For a false alarm, create the empty file `/data/adb/astral_ignore_conflicts` and flash again.

---

## 🛡 Bootloop Protection

- **Stage 1** (early boot): if a boot with spoofing or a render-engine override never finishes, those settings are switched off on the next boot.
- **Stage 2** (after boot): if the phone keeps restarting shortly after boot, risky tweaks, spoofing, refresh forcing and kernel settings are switched off, and a notice appears in the Performance tab. Quick tweaks are saved in `roottweaks.txt.bak`.
- Every flash clears a leftover Render Engine override.
- A downscaled screen is always restored on boot.

---

## ❓ FAQ

**Nothing changed after install.**
That's expected. Everything starts disabled. Turn things on and tap Apply.

**"Module scripts were not found" or the Performance tab shows an error.**
Open the WebUI once more. The module re-installs its own scripts. If it persists, send the activity log in the discussion channel.

**Why do I only see some tweaks?**
In non-root mode, root-only tweaks are hidden. Flash in a root manager to see all of them.

**My screen resized when I opened a game.**
The Screen resize method was used. Set the game's Downscale Method to **Game only** (Android 13+). Check the Activity Log to see which method ran and why.

**Soft reboot does a full reboot.**
That is done by your root manager or ROM (the boot reason shows `reboot,shell`), not by this module. The module contains no reboot command.

**I still get a bootloop.**
Send `/data/adb/curtyyy_tweaks/curtyyy.log` and the output of `getprop sys.boot.reason` in the discussion channel.

---

## 📂 Files

| Path | Purpose |
|---|---|
| `/data/adb/curtyyy_tweaks/` | Settings and logs (root). Non-root uses `/data/local/tmp/curtyyy_tweaks/` |
| `settings.conf` | Saved tweak values |
| `appprofiles.conf` | Per-game profiles |
| `curtyyy.log` | Activity log |

---

## 📝 Changelog

- **v5.2**: Game-only resolution downscaling, better Game Mode detection, clearer logs
- **v5.1**: Render Engine safety, bootloop guard counters reset on flash
- **v5.0**: Smoother WebUI, new controls, Private DNS / Data Saver / Screen Timeout, zRAM and kernel tweaks, Compatibility Check, Conflict Detection, Notification Meter (beta), safer spoofing
- **v4.0**: Tools tab, themes and banners, presets, backup/restore, Spoof Engine integration
- **v3.0**: Device Info tab, new liquid-glass design

---

## ⚠️ Disclaimer

Kernel and system tweaks can behave differently on different devices and ROMs. Use at your own risk. Back up your data, and keep a way to disable modules (for example your manager's safe mode) in case something goes wrong. This module does not modify games, and it is not affiliated with any game publisher.

---

## 💖 Credits

- **Curtyyy Official On TikTok**: author
- **Astral Hub Spoof Engine**: the device spoofing engine built into this module

<div align="center">

🤖 [GitHub](https://github.com/OfficialCurtyyy/Astral-Hub-Core/releases/tag/v5.2) · 📥 [Download](https://github.com/OfficialCurtyyy/Astral-Hub-Core/releases/download/v5.2/V5.2_Astral_Hub_Core_CurtyyyOfficialOnTikTok.zip) · 💬 [Channel Updates](https://t.me/curtyyytweaks) · 💬 [Channel Discussion](https://t.me/+afRrNrNNfjU0NTU1)

</div>
