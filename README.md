<div align="center">

# 🌌 Astral Hub Core

**A crimson liquid-glass WebUI module for performance tuning and per-game profiles on Android.**

by **Curtyyy Official On TikTok**

![version](https://img.shields.io/badge/version-v7.0-ff1744)
![root](https://img.shields.io/badge/root-KernelSU%20%7C%20SukiSU%20%7C%20KSU%20Next%20%7C%20APatch%20%7C%20Magisk-informational)
![nonroot](https://img.shields.io/badge/non--root-AxManager%20%2B%20ShizukuNext-success)

📥 [Download](https://github.com/OfficialCurtyyy/Astral-Hub-Core/tree/main) · 💬 [Channel Updates](https://t.me/curtyyytweaks) · 💬 [Channel Discussion](https://t.me/+afRrNrNNfjU0NTU1)

</div>

---

## ✨ Overview

Astral Hub Core gives you one WebUI to control background apps, performance tweaks, per-game profiles, device information and device spoofing. **Everything is OFF after install.** Nothing changes until you turn it on in the WebUI and tap **Apply**.

**Root flash (KernelSU, SukiSU, KernelSU Next, APatch, Magisk):** Astral Hub Core is a key gate. Flash it, enter **FREE** or your premium key, and it installs/opens the **Astral Hub app** automatically — no internet needed, the app is bundled inside the zip. The app shows every root tweak: FREE unlocks them with premium tweaks locked, a premium key unlocks everything.

**Non-root flash (AxManager + ShizukuNext):** use the separate **Astral Hub Core (Non-Root)** build instead — same WebUI and tweak engine, opens straight into its own tabs (no app, no redirect), with root-only tweaks locked.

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

### 🎮 Game Control Panel *(v7.0)*
Games tab → tap a game → **Open Control Panel**. Pages: Game Mode (Eco / Balance / Rise), Charging, GPU, Display, Root Tools, Network and Restore defaults. Premium unlocks Thermal, Tune and Functions.
Games tab → **Global Gaming Settings**: Network settings, Screen Settings (FPS reader mode), Anti disturbance.
Nothing applies until you save, and every change is restored when the game closes.

### 🔀 Root / Non-Root tabs
The Performance page is split in two: **Non-Root Tweaks** (works everywhere) and **Root Tweaks** (root managers only, includes Device Spoofing). Non-root users only see the first tab.

### 💎 Premium *(passkey in the WebUI)*
**Protected:** every key works on one phone only and is checked by the Astral server. The premium code is encrypted and only unlocks for a valid key on that phone. The first activation needs internet, then it works offline for up to 7 days between checks.
Enter `FREE` for all free features (Premium is hidden completely), or a device-bound premium key: 1 day, 3 days, 5 days, 1 week, 15 days, 20 days, 25 days, 1 month, lifetime or custom. Keys expire to the exact minute and the WebUI logs out by itself.
- **Automation Rules**: switch profile, Do Not Disturb or Private DNS by time, charging, battery level or Wi-Fi
- **Smart Auto-Tuner**: per-game, cools the phone in steps before it throttles and learns how fast each game heats up
- **Cloud Sync**: back up and restore everything through your own private GitHub Gist
- Floating overlay app, premium themes and accent color, premium game presets
- Control Panel: custom CPU/GPU numbers, Thermal Advance, Tune, Experimental renderer, Enhanced color, recording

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
2. Flash it in your root manager's module page, then reboot
3. Open the module's WebUI, enter **FREE** or your premium key
4. It installs the Astral Hub app by itself (bundled in the zip — no internet needed) and opens it automatically

### Non-root (AxManager + ShizukuNext)
1. Download `V<version>_Astral_Hub_Core_NonRoot_CurtyyyOfficialOnTikTok.zip` instead
2. Make sure ShizukuNext is running and AxManager has permission
3. Install the zip in AxManager's plugin page
4. Open the WebUI — your tweaks are right there, no key gate, no separate app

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

**I flashed the module and it only shows a key screen — where are my tweaks?**
That's expected on the root build: Astral Hub Core is now a key gate. Enter FREE or your key and it installs/opens the Astral Hub app, where the tweaks live. If you want the tweaks directly in the module's own WebUI with no app at all, flash the separate Non-Root build instead.

**The app says "Module required" and won't unlock.**
The app only works once its module is flashed (root or the Non-Root build) — it checks for this on purpose and won't function without it, even with root or Shizuku granted.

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

## 📱 Astral Hub app

Where your root tweaks actually run now: the same crimson WebUI, theme and fonts, plus the live FPS overlay in one app.

- **Requires the module to be flashed first.** The app checks for it and won't unlock without it — it isn't a standalone install anymore.
- Flash the root module and enter your key there: the app installs and opens by itself, no internet needed.
- Already have the app some other way? Open it, grant Root or Shizuku in the Setup screen — it'll still ask you to flash the module before it unlocks.
- Free and Premium keys work exactly as in the module. With Shizuku, start Shizuku first after every reboot, then open Astral Hub.

## 💎 PRICING

| Plan | Price |
|---|---|
| ♾️ LIFETIME | ₱100 |
| 30 DAYS | ₱70 |
| 25 DAYS | ₱60 |
| 20 DAYS | ₱50 |
| 15 DAYS | ₱40 |
| 7 DAYS | ₱30 |
| 5 DAYS | ₱20 |
| 3 DAYS | ₱15 |
| 1 DAY | ₱10 |

Keys are tied to one device. The free version keeps all v5.2 features. Message me on the channel to buy a key.

## 💖 SUPPORT ME

If Astral Hub Core helps your phone, follow and share it. It keeps the updates coming.

- 🤖 GitHub: https://github.com/OfficialCurtyyy/Astral-Hub-Core
- 🔗 Linktree: https://linktr.ee/CurtyyyOfficial
- 💬 Channel Updates: https://t.me/curtyyytweaks
- 💬 Channel Discussion: https://t.me/+afRrNrNNfjU0NTU1

The same links are inside the WebUI (Performance, Device Info and Tools tabs → SUPPORT ME).

## 📝 Changelog

- **v7.0 (this release)**: the module is now a key gate for the **Astral Hub app** — enter FREE or your key and it installs itself (bundled in the zip, no internet needed) and opens straight into it; new Gyro / Sensor Priority Boost per-game tweak; fixed a resolution-downscale slider position that silently did nothing; fixed root detection getting stuck on the manager you first flashed with instead of your current access; new separate **Astral Hub Core (Non-Root)** build (v1.0) for AxManager + ShizukuNext, same WebUI and tweaks, no app, no key gate
- **v7.0 (patch)**: one-key-one-device online activation, encrypted premium code, key blocking, real-time FPS meter fix with auto start/stop, new Astral look and fonts, SUPPORT ME links
- **v7.0**: Game Control Panel, Global Gaming Settings, free / premium split, exact-minute keys with auto-logout, 1 / 3 / 5 day and custom keys

- **v6.0**: Premium access gate, Automation Rules, Smart Auto-Tuner, Cloud Sync, floating overlay app, separate Root / Non-Root tabs, premium themes and presets
- **v5.2**: Game-only resolution downscaling, better Game Mode detection, clearer logs
- **v5.1**: Render Engine safety, bootloop guard counters reset on flash
- **v5.0**: Smoother WebUI, new controls, Private DNS / Data Saver / Screen Timeout, zRAM and kernel tweaks, Compatibility Check, Conflict Detection, Notification Meter (beta), safer spoofing
- **v4.0**: Tools tab, themes and banners, presets, backup/restore, Spoof Engine integration
- **v3.0**: Device Info tab, new liquid-glass design

---

## 📦 GitHub Releases

Copy the text of the version you are publishing.

<details><summary><b>v7.0</b>: Key Gate → Astral Hub App</summary>

```
## 🌌 Astral Hub Core v7.0: Key Gate → Astral Hub App

### 🔑 New: the module is now a key gate
• Flash the module, enter FREE or your premium key, and it opens straight into the Astral Hub app
• The app is bundled inside the module zip itself — it installs/updates automatically the moment you flash, no internet connection needed
• FREE unlocks every root tweak with premium tweaks locked; a premium key unlocks everything
• Prefer the tweaks in the module's own WebUI, no app at all? Flash the separate Astral Hub Core (Non-Root) build instead (AxManager + ShizukuNext, v1.0)

### 🧭 New: Gyro / Sensor Priority Boost
• Per-game toggle (Game Profiles → Root Tools) that raises the sensor service's scheduling priority while that game is open, cutting software-side delay for gyro and accelerometer input
• Restores automatically the moment the game closes
• Read-only "Check gyro / sensor info" button to see what your phone's sensors currently report

### 🩹 Fixed
• Resolution downscaling: one slider position used to silently do nothing — every step now snaps correctly
• Root detection: the app/WebUI could get stuck showing the manager you first flashed with (e.g. AxManager) even after granting real root (e.g. via KernelSU). It now reflects your current, live root access instead

### 🎮 Carried over: Game Control Panel
Games → tap a game → Open Control Panel.
• Game Mode: Eco / Balance / Rise with live CPU and GPU gauges
• Charging: battery status, charger bypass, release at a chosen battery %
• GPU: presets, resolution scale, FPS target, GPU frequency floor
• Display: refresh rate, renderer, Preload and AOT compile, Restart game
• Root Tools: clean memory, game priority, storage read-ahead, lower swap pressure
• Network: keep mobile data ready, Wi-Fi low-latency lock
• Restore defaults on every page, plus a one-tap recommended values button

### 🌐 New: Global Gaming Settings
• Network settings, Lock brightness, Screen energy saving (60 Hz for Auto)
• FPS reader mode: Android / GPU / Universal Beta / Auto - Recommended
• Anti disturbance: Do not disturb, block heads-up, notification and overlay access, three-finger gesture

### 🔐 Security update
• Every premium key now works on one phone only (device-bound, checked by the Astral server)
• Premium code is encrypted inside the module and only unlocks for a valid key on that phone
• First activation needs internet; after that it works offline for up to 7 days between checks
• Blocked keys lock themselves and lose their premium files
• Older premium users: go online once after updating to re-activate

### 📊 Live FPS meter (improved)
- Real-time FPS now reads the game's own frame timing, with automatic fallbacks, so it no longer sticks on N/A on most phones.
- Starts by itself when a game opens and stops when it closes. Per game: Auto / Always on / Off. Global switch to turn the automatic meter off.

### 🎨 Astral look
- New embedded fonts, starfield background and glow accents. Works offline.

### 💎 Premium
• Custom CPU and GPU numbers, Thermal Advance, Tune, Experimental renderer, Enhanced color, recording
• Automation Rules, Smart Auto-Tuner, Cloud Sync, overlay app, premium themes
• Keys: 1 / 3 / 5 days, 1 week, 15 / 20 / 25 days, 1 month, lifetime or custom to the minute
• Premium is hidden completely for FREE users; keys expire to the exact minute with a live countdown

### 📌 Notes
• This build (key gate + Astral Hub app) is for KernelSU, SukiSU, KernelSU Next, APatch and Magisk. On AxManager + ShizukuNext (non-root), flash the separate Astral Hub Core (Non-Root) build instead
• Root-only items are marked and show "Not supported on this device" when a node is missing
• Audio profiles need the phone's own audio-effect libraries and are not available

🤖 GitHub : https://github.com/OfficialCurtyyy/Astral-Hub-Core
📥 Download : https://github.com/OfficialCurtyyy/Astral-Hub-Core/tree/main
💬 Channel Updates : https://t.me/curtyyytweaks
💬 Channel Discussion : https://t.me/+afRrNrNNfjU0NTU1
```
</details>

<details><summary><b>v6.0</b>: Premium Edition</summary>

```
## 🌌 Astral Hub Core v6.0: Premium Edition

### 💎 New: Premium (passkey in the WebUI)
Enter FREE for all free features, or a device-bound premium key.
• ⏱ Automation Rules • 🧠 Smart Auto-Tuner • ☁️ Cloud Sync (your own private Gist)
• 📊 Floating overlay app • 🎨 Premium themes, accent color and game presets

### 🔀 Changed
• Performance is split into Non-Root Tweaks and Root Tweaks tabs
• Backups now include automation rules

### 🔐 Security update
• One key works on one phone only, checked by the Astral server
• Premium code is encrypted and only unlocks for a valid key on that phone
• First activation needs internet; offline use for up to 7 days between checks
• Older premium users: go online once after updating

### 📊 Live FPS meter and 🎨 Astral look
• Real-time FPS no longer sticks on N/A, starts when a game opens and stops when it closes (per game: Auto / Always on / Off)
• New embedded fonts, starfield background and glow accents, plus SUPPORT ME links

### ✅ Still free
Everything from v5.2.

🤖 GitHub : https://github.com/OfficialCurtyyy/Astral-Hub-Core
📥 Download : https://github.com/OfficialCurtyyy/Astral-Hub-Core/tree/main
💬 Channel Updates : https://t.me/curtyyytweaks
💬 Channel Discussion : https://t.me/+afRrNrNNfjU0NTU1
```
</details>

<details><summary><b>v5.2</b>: Game-only downscale (minor)</summary>

```
## 🌌 Astral Hub Core v5.2

• Per-game "Game only" resolution downscaling through Android Game Mode: lowers the game's resolution without resizing the screen
• Screen-resize downscaling is kept for Android 12 and below
• Better Game Mode detection and clearer logs

🤖 GitHub : https://github.com/OfficialCurtyyy/Astral-Hub-Core
📥 Download : https://github.com/OfficialCurtyyy/Astral-Hub-Core/tree/main
💬 Channel Updates : https://t.me/curtyyytweaks
💬 Channel Discussion : https://t.me/+afRrNrNNfjU0NTU1
```
</details>

<details><summary><b>v5.1</b>: Force-restart fix (minor)</summary>

```
## 🌌 Astral Hub Core v5.1

• Fixed the device force-restarting after flashing the module
• Render Engine no longer applies a live change; leftover values are cleared on flash
• Bootloop guard counters reset on flash

🤖 GitHub : https://github.com/OfficialCurtyyy/Astral-Hub-Core
📥 Download : https://github.com/OfficialCurtyyy/Astral-Hub-Core/tree/main
💬 Channel Updates : https://t.me/curtyyytweaks
💬 Channel Discussion : https://t.me/+afRrNrNNfjU0NTU1
```
</details>

<details><summary><b>v5.0</b>: Major update</summary>

```
## 🌌 Astral Hub Core v5.0: Major Update

• Smoother WebUI with advanced dropdowns, sliders and choosers
• Private DNS, Data Saver, Screen Timeout, zRAM and kernel tweaks, Compatibility Check
• Conflict Detection: flashing stops with the exact module name and reason on a major conflict
• Notification Meter (beta), safer device spoofing, bootloop protection

🤖 GitHub : https://github.com/OfficialCurtyyy/Astral-Hub-Core
📥 Download : https://github.com/OfficialCurtyyy/Astral-Hub-Core/tree/main
💬 Channel Updates : https://t.me/curtyyytweaks
💬 Channel Discussion : https://t.me/+afRrNrNNfjU0NTU1
```
</details>

<details><summary><b>v4.0</b>: Tools and themes</summary>

```
## 🌌 Astral Hub Core v4.0

• Tools tab, themes and banners, presets
• Backup and restore
• Spoof Engine integration

🤖 GitHub : https://github.com/OfficialCurtyyy/Astral-Hub-Core
📥 Download : https://github.com/OfficialCurtyyy/Astral-Hub-Core/tree/main
💬 Channel Updates : https://t.me/curtyyytweaks
💬 Channel Discussion : https://t.me/+afRrNrNNfjU0NTU1
```
</details>

<details><summary><b>v3.0</b>: New design</summary>

```
## 🌌 Astral Hub Core v3.0

• Device Info tab
• New crimson liquid-glass design

🤖 GitHub : https://github.com/OfficialCurtyyy/Astral-Hub-Core
📥 Download : https://github.com/OfficialCurtyyy/Astral-Hub-Core/tree/main
💬 Channel Updates : https://t.me/curtyyytweaks
💬 Channel Discussion : https://t.me/+afRrNrNNfjU0NTU1
```
</details>

<details><summary><b>v2.0 / v1.1 / v1.0</b></summary>

```
## 🌌 Astral Hub Core v1.1

• Non-root performance tweaks and new root tweaks
• Per-game profiles from the WebUI

(Add the v1.0 and v2.0 notes here.)

🤖 GitHub : https://github.com/OfficialCurtyyy/Astral-Hub-Core
📥 Download : https://github.com/OfficialCurtyyy/Astral-Hub-Core/tree/main
💬 Channel Updates : https://t.me/curtyyytweaks
💬 Channel Discussion : https://t.me/+afRrNrNNfjU0NTU1
```
</details>

---

## ⚠️ Disclaimer

Kernel and system tweaks can behave differently on different devices and ROMs. Use at your own risk. Back up your data, and keep a way to disable modules (for example your manager's safe mode) in case something goes wrong. This module does not modify games, and it is not affiliated with any game publisher.

---

## 💖 Credits

- **Curtyyy Official On TikTok**: author
- **Astral Hub Spoof Engine**: the device spoofing engine built into this module

<div align="center">

🤖 [GitHub](https://github.com/OfficialCurtyyy/Astral-Hub-Core) · 📥 [Download](https://github.com/OfficialCurtyyy/Astral-Hub-Core/tree/main) · 💬 [Channel Updates](https://t.me/curtyyytweaks) · 💬 [Channel Discussion](https://t.me/+afRrNrNNfjU0NTU1)

</div>
