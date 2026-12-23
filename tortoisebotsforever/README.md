[← All editions](../README.md)

<div align="center">

![TortoiseBots Forever Server Manager](images/banner.png)

<img src="images/mascot.png" width="128" alt="">

# TortoiseBots Forever Server Manager

### Two worlds. One shell.

A desktop app for configuring servers that run [TortoiseBotsForever](https://gitlab.com/tortoisebots/TortoiseBotsForever).<br>
Search a setting, read what it does, pick a value, review, save.

![Version](https://img.shields.io/badge/version-1.0.0-ffcc78?style=for-the-badge&labelColor=0d1b20)
![Platforms](https://img.shields.io/badge/Windows_•_Linux_•_macOS-6fe0ee?style=for-the-badge&labelColor=0d1b20)
![Server](https://img.shields.io/badge/ForeverCore-8fe38a?style=for-the-badge&labelColor=0d1b20)
![License](https://img.shields.io/badge/license-freeware-d0a8ff?style=for-the-badge&labelColor=0d1b20)

**[⬇ Download 1.0.0](https://github.com/OxideGer/ServerManager-Releases/releases/tag/v1.0.0-tortoisebotsforever)**

[Features](#features) · [Screenshots](#screenshots) · [Getting started](#getting-started) · [Your files](#your-files) · [Manual](manual.md) · [License](#license)

</div>

![Playerbot Manager](images/playerbots.png)

## Features

| | |
|---|---|
| 🐢 **Playerbot Manager** | about 4,200 bot options from your own files, grouped by topic |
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

1. Download the archive for your system from the [release page](https://github.com/OxideGer/ServerManager-Releases/releases/tag/v1.0.0-tortoisebotsforever) and extract it **completely**.
2. Start the app and open the folder that contains `worldserver.conf`.
3. Change what you like and press **Save** to review every change.
4. Restart the server.

| System | Start | Note |
|---|---|---|
| Windows x64 | `tbfsm.exe` | Unsigned. Needs the Microsoft Visual C++ x64 runtime |
| Linux x64 | `./tbfsm` | Built for Ubuntu 24.04 with GTK 3 |
| macOS | `TortoiseBots Forever Server Manager.app` | Ad hoc signed, not notarized. macOS may block it |

> [!IMPORTANT]
> This edition was tested with the configuration templates of TortoiseBotsForever, not yet on a running server. Try it on a copy of your configuration first.

## Your files

- Server and module settings go into `worldserver.conf.d/zz-9-local.conf`. The files they come from stay untouched.
- `aiplayerbot.conf` has no override file, so the app edits it directly. Comments, order and line endings stay as they are.
- A setting you never touched is not written.
- Replaced versions are kept as `*.fcsm.bak` and in `.fcsm-history`. They may contain credentials, so keep the folder private.
- Servers on another computer are reached through SSH with your own key. The app never asks for a password.
- No database access.

## Servers on another computer

Run the app on your own PC and edit a server on Linux or Windows through SSH. Press the cloud button, enter address, user and folder and compare the fingerprint of the server on the first connection. The app uses the OpenSSH client of your system with your key or ssh-agent.

Before saving, the app checks that nobody changed the files in the meantime. The backups stay on the server.

## Languages

The interface is available in 30 languages. Server settings are explained in all of them. Descriptions of bot settings come from your server files and are in English. Many entries in `aiplayerbot.conf` have no description there.

## Help and downloads

- Download only from the [releases of this page](https://github.com/OxideGer/ServerManager-Releases/releases/tag/v1.0.0-tortoisebotsforever) and compare the file with the SHA256SUMS file.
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
- Playerbots: [TortoiseBotsForever](https://gitlab.com/tortoisebots/TortoiseBotsForever) by **Sagiroth** and contributors
- Banner: based on the artwork of [TortoiseBotsForeverManager](https://gitlab.com/tortoisebots/TortoiseBotsForeverManager) (MIT License, [notice](licenses/tortoisebots-artwork.txt)), combined with the ForeverCore Server Manager banner

An independent tool, not an official part of the TortoiseBots project.
