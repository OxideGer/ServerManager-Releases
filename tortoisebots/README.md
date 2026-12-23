[← All editions](../README.md)

<div align="center">

![TortoiseBots Server Manager](images/banner.png)

<img src="images/mascot.png" width="128" alt="">

# TortoiseBots Server Manager

### Slow and steady clears the raid.

A desktop app for configuring servers that run [TortoiseBots](https://gitlab.com/tortoisebots/TortoiseBots).<br>
Search a setting, read what it does, pick a value, review, save.

![Version](https://img.shields.io/badge/version-1.0.0-a6d65c?style=for-the-badge&labelColor=10190f)
![Platforms](https://img.shields.io/badge/Windows_•_Linux_•_macOS-5fe0d0?style=for-the-badge&labelColor=10190f)
![Server](https://img.shields.io/badge/Tortoise_WoW_1.18.1-ffc45e?style=for-the-badge&labelColor=10190f)
![License](https://img.shields.io/badge/license-freeware-d0a8ff?style=for-the-badge&labelColor=10190f)

**[⬇ Download 1.0.0](https://github.com/OxideGer/ServerManager-Releases/releases/tag/v1.0.0-tortoisebots)**

[Features](#features) · [Screenshots](#screenshots) · [Getting started](#getting-started) · [Your files](#your-files) · [Manual](manual.md) · [License](#license)

</div>

![Playerbot Manager](images/playerbots.png)

## Features

| | |
|---|---|
| 🐢 **Playerbot Manager** | about 4,500 bot options from your own files, grouped by topic |
| 🧭 **Setup wizard** | Guided steps for play style, XP, loot, bots and difficulty |
| 🎮 **Game presets** | Blizzlike, Solo, Hardcore, Playerbot World, Funserver or your own |
| 📁 **Server profiles** | Save, switch, import and export gameplay values |
| 📊 **Live preview** | See what a multiplier does to health, damage, XP or loot |
| 🛡️ **Conflict check** | Warns about common settings that clash, such as more minimum than maximum bots |
| 🔄 **Update assistant** | Shows added, removed and changed defaults after an update |
| 💾 **Backup history** | Compare and restore earlier versions of every file |

Six themes, 30 interface languages, a beginner and an expert mode.

## Screenshots

| All settings | Game presets |
|---|---|
| ![All settings](images/settings.png) | ![Game presets](images/presets.png) |

![Start page](images/start.png)

<sub>Screenshots show version 0.4.2 with a demo configuration.</sub>

## Getting started

1. Download the archive for your system from the [release page](https://github.com/OxideGer/ServerManager-Releases/releases/tag/v1.0.0-tortoisebots) and extract it **completely**.
2. Start the app and open the folder that contains `mangosd.conf`.
3. Change what you like and press **Save** to review every change.
4. Restart the server.

| System | Start | Note |
|---|---|---|
| Windows x64 | `tbsm.exe` | Unsigned. Needs the Microsoft Visual C++ x64 runtime |
| Linux x64 | `./tbsm` | Built for Ubuntu 24.04 with GTK 3 |
| macOS | `TortoiseBots Server Manager.app` | Ad hoc signed, not notarized. macOS may block it |

> [!IMPORTANT]
> This edition was tested with the configuration templates of TortoiseBots, not yet on a running server. Try it on a copy of your configuration first.

## Your files

- The app edits your three configuration files directly, because the server has no override file. Comments, order and line endings stay as they are.
- A documented default such as `# AiPlayerbot.EnableGreet = 1` stays, and your value is added below it.
- A setting that is active in two files is kept equal in both.
- Replaced versions are kept as `*.fcsm.bak` and in `.fcsm-history`. They may contain credentials, so keep the folder private.
- Servers on another computer are reached through SSH with your own key. The app never asks for a password.
- No database access.

## Servers on another computer

Run the app on your own PC and edit a server on Linux or Windows through SSH. Press the cloud button, enter address, user and folder and compare the fingerprint of the server on the first connection. The app uses the OpenSSH client of your system with your key or ssh-agent.

Before saving, the app checks that nobody changed the files in the meantime. The backups stay on the server.

## Languages

The interface is available in 30 languages. Setting descriptions come from the templates next to your configuration and are in English. Settings that ForeverCore shares also have a translated text.

## Help and downloads

- Download only from the [releases of this page](https://github.com/OxideGer/ServerManager-Releases/releases/tag/v1.0.0-tortoisebots) and compare the file with the SHA256SUMS file.
- If your antivirus reports a file, do not run it. Tell us the file name and the name of the detection on Discord.
- Questions and feedback: [TortoiseBots Discord](https://discord.gg/TCXVzQW2Dt) · [ForeverCore Discord](https://discord.gg/vXBKZTMGVr)
- Like the app? [Buy me a coffee](https://www.paypal.com/paypalme/tempritscher/1) ☕

More apps: [ForeverLan](https://github.com/OxideGer/ForeverLan-Releases) · [RealmForge](https://github.com/OxideGer/RealmForge-Releases)

## License

The app is free and stays free. No resale, no modified versions, no re-uploads. Full terms in [LICENSE.txt](LICENSE.txt).

This repository holds downloads and documentation. The source code is not public. "Source code" on the release page only contains these pages.

Unofficial fan project. Not affiliated with, endorsed or sponsored by Blizzard Entertainment.

## Credits

- App: **Tempritscher (OxideGer)**
- Playerbots: [TortoiseBots](https://gitlab.com/tortoisebots/TortoiseBots) by **Sagiroth**
- Banner: based on the artwork of [TortoiseBotsForeverManager](https://gitlab.com/tortoisebots/TortoiseBotsForeverManager) (MIT License, [notice](licenses/tortoisebots-artwork.txt))

An independent tool, not an official part of the TortoiseBots project.
