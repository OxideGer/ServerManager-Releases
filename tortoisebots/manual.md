# TortoiseBots Server Manager 1.0.0

Freeware • Tempritscher (OxideGer)

For servers that run TortoiseBots by Sagiroth: https://gitlab.com/tortoisebots/TortoiseBots

## Start

Extract the entire archive and keep the files together. Use a copy of your configuration for the first test.

- Windows x64: run tbsm.exe. Requires the Microsoft Visual C++ x64 runtime. Unsigned.
- Linux x64: unpack with tar -xzf and run ./tbsm in a graphical desktop session. Built for Ubuntu 24.04 with GTK 3.
- macOS: open TortoiseBots Server Manager.app. Ad hoc signed, not notarized. macOS may block it.

On Linux and macOS run the app as the account that owns the configuration. Do not run it as root.

## Files

Open the folder that contains mangosd.conf. The subfolders server, etc, conf and bin are searched as well. The app writes mangosd.conf, aiplayerbot.conf and modules/tortoise_bots.conf. Files that do not exist are skipped, so install the module first.

- The app edits your three configuration files directly, because the server has no override file. Comments, order and line endings stay as they are.
- A documented default such as # AiPlayerbot.EnableGreet = 1 stays, and your value is added below it.
- A setting that is active in two files is kept equal in both.

The .dist templates next to your files provide descriptions, defaults and settings that are missing from your own file. Without them the app uses the comments in your own files.

## Remote servers (SSH/SFTP)

Edit a server that runs on another computer, for example a Linux server from your Windows PC. The cloud button opens the connection window.

1. Set up sign-in with an SSH key on the server first. The app does not support passwords and never asks for one. Use the user that runs the game server. SFTP must be enabled, which is the default of OpenSSH.
2. Enter the server address, port, user and the folder that contains mangosd.conf. On Windows servers write C:\WoW\server. The key file is optional. Without it, OpenSSH uses its default keys, ssh-agent and the entries in ~/.ssh/config.
3. On the first connection the app shows the fingerprint of the server. Compare it with the one from your host or from ssh-keygen -lf on the server. Continue only if they match. If the key changes later, the app refuses to connect.
4. Edit and save as usual. The app compares the files on the server first and stops if they have changed. New files are uploaded next to the old ones and then swapped. Owner and permissions stay the same on Linux. Backups are kept on the server.
5. Restart the server yourself. The app does not run commands on it.

- **Keys with a passphrase** — load the key into ssh-agent with ssh-add before you connect.
- **Key ignored on Windows** — OpenSSH refuses key files that other users can read. Remove their access to the file.
- **OpenSSH missing** — on Windows install OpenSSH Client under Optional features. Linux and macOS usually include it.

While connected, a copy of the configuration lies in the data folder of the app. It can contain credentials and is deleted when you disconnect or close the app, at the latest on the next start. Address, user, folder and key path are remembered, the key itself is not. Linked configuration files are not supported. Only one window can be connected at a time.

## Tools

- Setup wizard: play style, XP, loot, bots and difficulty, with a review at the end.
- Game presets: compare with your values, pick the differences and apply them to the draft. Hardcore raises difficulty without permanent death.
- Server profiles: named sets of gameplay numbers per server. Import and export as JSON without credentials or text values.
- Playerbot Manager: all bot settings by topic. Beginner mode shows the common ones.
- Conflict check: advisory. It knows common limits, not every dependency.
- Update assistant: compares the .dist defaults before and after a server update. It does not install updates.
- Backup history: pick a file and version, see the changed setting names, restore. Restoring creates a backup too.

## Scope

No database access. UTF-8 without BOM is expected. rate.conf, mods.conf and realmd.conf are not supported. Detection of credentials is heuristic. Backups may contain credentials, so keep the folder private. Tested with the project templates, not yet on a running server. Restart the server after saving.

