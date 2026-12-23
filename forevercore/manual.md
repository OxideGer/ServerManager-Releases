# ForeverCore Server Manager 1.0.0

Freeware • Tempritscher (OxideGer)


## Start

Extract the entire archive. Keep the executable, libraries and data together. Use a copy of the server folder for your first test.

- Windows x64 — run fcsm.exe. Requires the Microsoft Visual C++ x64 runtime. Unsigned.
- Linux x64 — unpack with tar -xzf and run ./fcsm in a graphical desktop session. Built for Ubuntu 24.04 with GTK 3.
- macOS — open ForeverCore Server Manager.app. This build is ad hoc signed, without an Apple Developer ID or notarization. macOS may block it.

On Linux and macOS run the app as the account that operates the server. Replaced configuration and backup files are private to that account (0600). Do not run as root. The app expects the ForeverCore repack layout. Native server variants may load configuration files in a different order.

## Editing

1. Open a repack directory or the server folder containing worldserver.conf. Search for Rate.Creature.HP.Normal, choose 3× or enter a custom multiplier and confirm.
2. Review pending changes with Save. Unsaved changes are lost on exit. Only the local overrides in worldserver.conf.d/zz-9-local.conf are written. Restart the server manually after saving.
3. Export all additionally pins eligible inherited settings to their current values. This prevents those settings from following future default changes. Sensitive and later overridden entries are excluded. Existing local entries are preserved unless explicitly changed.
4. The history button restores the last local file. Removing the last local entry removes the file after backup. Restoring also backs up the replaced state. Empty legacy backups cannot be restored automatically. Keep the server directory and zz-9-local.conf.fcsm.bak private. They may contain credentials.

## Remote servers (SSH/SFTP)

Edit a server that runs on another computer, for example a Linux server from your Windows PC. The cloud button opens the connection window.

1. Set up sign-in with an SSH key on the server first. The app does not support passwords and never asks for one. Use the user that runs the game server. SFTP must be enabled, which is the default of OpenSSH.
2. Enter the server address, port, user and the folder that contains worldserver.conf. On Windows servers write C:\WoW\server. The key file is optional. Without it, OpenSSH uses its default keys, ssh-agent and the entries in ~/.ssh/config.
3. On the first connection the app shows the fingerprint of the server. Compare it with the one from your host or from ssh-keygen -lf on the server. Continue only if they match. If the key changes later, the app refuses to connect.
4. Edit and save as usual. The app compares the files on the server first and stops if they have changed. New files are uploaded next to the old ones and then swapped. Owner and permissions stay the same on Linux. Backups are kept on the server.
5. Restart the server yourself. The app does not run commands on it.

- **Keys with a passphrase** — load the key into ssh-agent with ssh-add before you connect.
- **Key ignored on Windows** — OpenSSH refuses key files that other users can read. Remove their access to the file.
- **OpenSSH missing** — on Windows install OpenSSH Client under Optional features. Linux and macOS usually include it.

While connected, a copy of the configuration lies in the data folder of the app. It can contain credentials and is deleted when you disconnect or close the app, at the latest on the next start. Address, user, folder and key path are remembered, the key itself is not. Linked configuration files are not supported. Only one window can be connected at a time.

## Desktop tools

Use the side navigation on wide windows or the icon bar on smaller screens. Hover over an icon to see its function.

- **Setup wizard** — choose a language, a server folder, a new profile name and a play style. Choose Custom to start from current values. Adjust XP, loot, bots and difficulty, check warnings and review the result. The final save creates the named profile and writes changed server settings to zz-9-local.conf.
- **Game presets** — compare Blizzlike, Solo, Hardcore, Playerbot World, Funserver or Custom with your current values. Hardcore increases difficulty without enabling permanent death. Apply selected differences to the draft and use Save when ready. Use + to start from current gameplay values including pending edits. Edit your own presets with the pencil. Share portable JSON presets (fcsm.preset/1, 256 KiB maximum on import) separately from server profiles.
- **Server profiles** — save named sets of gameplay values per server. Apply a saved profile to its original server or import a portable JSON profile into the currently open server. Portable profiles exclude the source path, credentials and arbitrary strings. Review skipped keys and local conflicts. Import accepts a file path up to a 256 KiB file size.
- **Playerbot Manager** — browse bot settings by subsystem and toggle supported switches. Beginner mode narrows the visible list to common options. Expert mode exposes all supported keys. Review includes pending changes across all filters.
- **Conflict checks and live previews** — inspect level ranges, player limits, bot dependencies and selected port collisions. Warnings are advisory. Enter a sample base value in supported health, damage, XP or loot editors to preview one multiplier. The result excludes other game mechanics.
- **Update assistant** — open the app before a server update to establish the comparison baseline. Compare added, removed and changed inherited values afterwards. Review local overrides before accepting a new baseline. This does not install server updates.
- **Backup history** — inspect changed key names before restoring a snapshot. Older backups remain in worldserver.conf.d/.fcsm-history and are not deleted automatically. They may contain credentials. Keep this directory private.
- **Dictionary** — search offline even before opening a server. Selecting an active key opens its editor. The reference covers 1,372 keys from ForeverCore 0.1.43 in 30 languages. English and German entries were authored directly. The other 28 languages were rewritten in 0.4.2 with the terms used by the game client and its players. They were written with AI assistance and not yet reviewed by native speakers, so they stay marked with ✧ and show the English text alongside. New and third-party keys may lack translations.
- **Animated banner** — use the settings menu to turn off the moving lights independently from the rotating slogans. The banner respects reduced motion.

## Scope

Worldserver only. No database access. No separate aiplayerbot.conf or bnetserver.conf support. UTF-8 without BOM and a single section per configuration file are expected. Source order follows the Windows repack. A warning lists files without active assignments. Validation and detection of sensitive keys are heuristic. Review your changes and use the server configuration checker where available.

30 interface languages, six themes and rotating slogans. Original comments from worldserver.conf.dist remain available where present. Some errors remain in English.

