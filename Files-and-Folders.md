# 📁 Files and Folders

Onyx keeps all its data in one folder, separate from the app, so updates never touch your instances or worlds.

| System | Data folder |
|---|---|
| **macOS** | `~/Library/Application Support/com.onyx.launcher/` |
| **Linux** | `~/.local/share/com.onyx.launcher/` (or `$XDG_DATA_HOME/com.onyx.launcher/`) |

The quickest way there: **Settings > Data Directory > Open Folder**.

> [!TIP]
> **macOS:** in Finder, press **Cmd + Shift + G**, paste the path and press **Return**.

## What's inside

```
com.onyx.launcher/
├── instances/          your instances
│   └── <name>/
│       ├── instance.json
│       └── .minecraft/
│           ├── mods/
│           ├── resourcepacks/
│           ├── shaderpacks/
│           ├── saves/          worlds
│           ├── screenshots/
│           ├── backups/        world backups made by Onyx
│           ├── logs/           latest.log
│           └── crash-reports/
├── java/               Java runtimes downloaded by Onyx
├── cache/              game files, libraries and assets (safe to clear)
├── skins/              your skin library
├── icons/              custom instance icons
└── config.json         launcher settings
```

Right-click an instance and use **Open Folder**, **Open Mods**, **Open Shaders**, **Open Resource Packs** or **Open Screenshots** to jump straight to a folder.

## Logs

| Log | Where |
|---|---|
| Game log (last session) | `instances/<name>/.minecraft/logs/latest.log` |
| Crash reports | `instances/<name>/.minecraft/crash-reports/` |
| Live game output | The **Console** window (turn on **Show Console on Launch**) |
| Launcher log, macOS | **Console.app**, filter by `com.onyx.launcher` |
| Launcher log, Linux | `~/.local/state/com.onyx.launcher/logs/core.log` |

## Backing up

To back up everything, copy the whole data folder while Onyx is closed. To back up a single world, use **Backup** in the [Worlds](Worlds-and-Screenshots) section.

---

**Next:** [🛠️ Troubleshooting](Troubleshooting)
