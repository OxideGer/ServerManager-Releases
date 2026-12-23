[← All editions](../README.md)

<div align="center">

<img src="images/icon-256.png" alt="ForeverCore Server Manager icon" width="128" height="128">

# ForeverCore Server Manager

**One Tool to Rule Every Realm.**

A desktop app for configuring ForeverCore servers:
search a setting, read what it does, pick a value, review every change, save.

![Version](https://img.shields.io/badge/version-1.0.0-E9B95C)
![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20Linux%20%7C%20macOS-0078D6)
![License](https://img.shields.io/badge/license-freeware-8E6CC8)
![Languages](https://img.shields.io/badge/UI-30%20languages-4CAF50)

**[⬇ Download 1.0.0](https://github.com/OxideGer/ServerManager-Releases/releases/tag/v1.0.0)**

[Features](#features) · [Screenshots](#screenshots) · [Getting started](#getting-started) · [Safety](#your-files-stay-yours) · [Manual](manual.md) · [License](#license)

</div>

<p align="center">
  <img src="images/settings.png" alt="Settings overview with descriptions for every option" width="900">
</p>

> **Tip.** Try the app on a copy of your server folder first. The [manual](manual.md) lists what every tool does and where its limits are.

---

## Why this app

`worldserver.conf` holds more than a thousand options. Finding the right one, understanding it and not breaking anything takes time. The Server Manager puts a description next to every known option and writes your values to a separate file, so the default configuration stays untouched.

## Features

| | |
|---|---|
| 🧭 **Setup wizard** | Guided steps for play style, XP, loot, bots and difficulty |
| 🎮 **Game presets** | Blizzlike, Solo, Hardcore, Playerbot World, Funserver or your own |
| 📁 **Server profiles** | Save, switch, import and export complete setups |
| 🔎 **Dictionary** | 1,372 options explained in 30 languages, also offline |
| 🤖 **Playerbot Manager** | 746 bot options, sorted by topic |
| 📊 **Live preview** | See what a multiplier does to health, damage, XP or loot |
| 🛡️ **Conflict check** | Warns about common settings that clash |
| 🔄 **Update assistant** | Shows added, removed and changed values after a server update |
| 💾 **Backup history** | Compare and restore earlier versions |

Six themes, a beginner mode for the common options and an expert mode for everything.

## Screenshots

| Game presets | Playerbot Manager |
|---|---|
| ![Game presets](images/presets.png) | ![Playerbot Manager](images/playerbots.png) |

![Dictionary](images/dictionary.png)

<sub>Screenshots show version 0.4.2 with a reduced demo configuration.</sub>

## Getting started

1. Download the archive for your system from the [release page](https://github.com/OxideGer/ServerManager-Releases/releases/tag/v1.0.0) and extract it **completely**.
2. Start the app and open your repack directory, or the folder containing `worldserver.conf`.
3. Change what you like and press **Save** to review every change.
4. Restart the server.

| System | Start | Note |
|---|---|---|
| Windows x64 | `fcsm.exe` | Unsigned. Needs the Microsoft Visual C++ x64 runtime |
| Linux x64 | `./fcsm` | Built for Ubuntu 24.04 with GTK 3 |
| macOS | `ForeverCore Server Manager.app` | Ad hoc signed, not notarized. macOS may block it |

## Your files stay yours

- Changes go only into `worldserver.conf.d/zz-9-local.conf`.
- You see every change before it is written, and replaced versions are kept as backups.
- Servers on another computer are reached through SSH with your own key. The app never asks for a password.
- No database access.
- Backups may contain credentials. Keep the server folder private.

## Servers on another computer

Run the app on your own PC and edit a server on Linux or Windows through SSH. Press the cloud button, enter address, user and folder and compare the fingerprint of the server on the first connection. The app uses the OpenSSH client of your system with your key or ssh-agent.

Before saving, the app checks that nobody changed the files in the meantime. The backups stay on the server.

The [manual](manual.md) covers every tool and its limits.

## Languages

English and German were written directly. The other 28 languages were rewritten for 0.4.2 with the terms used by the game client and its players. They were created with AI assistance and have not been reviewed by native speakers yet. Corrections are welcome.

## Help and downloads

- Download only from the [releases of this page](https://github.com/OxideGer/ServerManager-Releases/releases/tag/v1.0.0) and compare the file with the SHA256SUMS file.
- If your antivirus reports a file, do not run it. Tell us the file name and the name of the detection on Discord.
- Questions and feedback: [ForeverCore Discord](https://discord.gg/vXBKZTMGVr)
- Like the app? [Buy me a coffee](https://www.paypal.com/paypalme/tempritscher/1) ☕

More apps: [ForeverLan](https://github.com/OxideGer/ForeverLan-Releases) · [RealmForge](https://github.com/OxideGer/RealmForge-Releases)

## License

The app is free and stays free. No resale, no modified versions, no re-uploads. Full terms in [LICENSE.txt](LICENSE.txt).

This repository holds downloads and documentation. The source code is not public. "Source code" on the release page only contains these pages.

Unofficial fan project. Not affiliated with, endorsed or sponsored by Blizzard Entertainment.

<div align="center">

**Made by Tempritscher (OxideGer)**

</div>
