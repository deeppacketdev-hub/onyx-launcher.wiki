# 🧱 Instances

Each instance is its own Minecraft installation: its own version, mod loader, mods, worlds, resource packs and settings. Nothing is shared between instances, so a heavy modpack can never break your vanilla survival world.

## Mod loaders

| Loader | Good for |
|---|---|
| **Fabric** | Lightweight and performance mods (Sodium, Iris and many more) |
| **Quilt** | Fabric-compatible loader with extra tooling |
| **Forge** | Classic large mods and older modpacks |
| **NeoForge** | Modern fork of Forge for recent versions |

Onyx only shows loaders that actually exist for the version you picked, and you can choose the exact loader version. The recommended one is marked **Stable**.

## Instance settings

Right-click an instance and choose **Edit** to open **Instance Settings**:

- **Instance Name** and **Icon** - pick any image, or **Remove Icon** to go back to the default.
- **Memory (RAM)** - how much memory the game may use. New instances start at 4096 MB. See [Java and Performance](Java-and-Performance).
- **JVM Arguments** - extra Java flags for advanced users.
- **Game Window** - width and height, or **Fullscreen**. Leave the size empty to use the default.
- **Java Settings** - **Auto (Recommended)**, or a **Custom Java Path**.
- **Quick Connect** - join a server automatically as soon as the game starts.
- **Playtime** - how long you have played this instance.

## Right-click menu

| Action | What it does |
|---|---|
| **Launch** | Starts the game (same as double-click) |
| **Edit** | Opens Instance Settings |
| **Duplicate** | Makes a full copy of the instance |
| **Export** | Saves the instance as a ZIP file |
| **Change Version** | Moves the instance to another Minecraft version |
| **Add to Desktop** | Adds a desktop shortcut that starts the instance without opening the launcher window |
| **Transfer Content** | Copies mods, shaders, packs and worlds to another instance |
| **Open Folder / Mods / Shaders / Resource Packs / Screenshots** | Opens that folder in Finder or your file manager |
| **Delete** | Moves the instance to the Trash |

> [!NOTE]
> Only one game can run at a time, and an instance can't be deleted while it is running.

## Export and import

**Export** creates a ZIP and lets you choose what goes in: mods, configs, resource packs, shaders, worlds and `options.txt`. The archive also works with other launchers: unpack it into a `.minecraft` folder.

**Import** an Onyx ZIP with **Import ZIP**, or drag the file onto the window.

**From another launcher** - Onyx can copy instances from **Prism Launcher**, **MultiMC** and the **official Minecraft Launcher**. Your files are copied, and the other launcher is left untouched. You can find this in the first-run setup and in Settings.

## Change Version (upgrading)

**Change Version** moves an instance to a newer (or older) Minecraft version and looks up a matching version of every mod on Modrinth and CurseForge. Each mod gets a status:

| Status | Meaning |
|---|---|
| **Available** | A matching version was found and will be installed |
| **Already compatible** | The current file already works with the new version |
| **Not found** / **Not updated** | The author has not released a version for the new Minecraft yet |
| **Unrecognized** | The file is not on Modrinth or CurseForge (for example a mod you added by hand) |
| **Manual download required** | The author only allows downloads from the CurseForge website |

When you upgrade in place, mods without a compatible version are **disabled, not deleted**, and the replaced files are kept in a backup folder.

## Transfer Content

**Transfer Content** copies mods, shaders, resource packs and worlds from one instance to another. Mods can only be moved between instances that use the same loader.

---

**Next:** [🧩 Mods and Content](Mods-and-Content)
