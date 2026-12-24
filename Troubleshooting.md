# 🛠️ Troubleshooting

Find your problem below. If nothing helps, [report a bug](#reporting-a-bug).

**Jump to:** [Installation](#installation) · [Launching and crashes](#launching-and-crashes) · [Java](#java) · [Account problems](#account-problems) · [Skins](#skins) · [Mods](#mods-and-modpacks) · [Friends](#friends-and-multiplayer) · [Servers](#servers) · [Disk space](#disk-space) · [Linux](#linux)

---

## Installation

### macOS says Onyx is from an unidentified developer
Onyx is not notarized by Apple yet. Open it once, then go to **System Settings > Privacy & Security** and click **Open Anyway**. On macOS 14 you can also right-click the app and choose **Open**. See [Installation](Installation#onyx-cannot-be-opened-because-it-is-from-an-unidentified-developer).

### Import from another launcher finds nothing
"No instances found" means Onyx didn't find instances in the folder you picked. Choose the launcher's main data folder, or a single instance folder.

---

## Launching and crashes

### "The game could not start"
This is the **Crash Doctor**. When mods stop the game from starting, it shows what went wrong and how to fix it: install a missing dependency or replace a wrong version.

- **Fix and play** applies the fixes and starts the game again.
- **Fix only** applies them without starting the game.
- **Show log** opens the game log.

### "Game crashed (exit code ...)"
1. Turn on **Show Console on Launch** in Settings and launch again to see what happens.
2. Open the instance's `.minecraft/crash-reports` folder and `logs/latest.log` (right-click the instance > **Open Folder**).
3. The most common causes:
   - **A mod conflict or a missing mod.** Look for `Exception` or `Missing dependency` in the log. Disable recently added mods in **Manage Content** one by one.
   - **Not enough memory.** Raise **Memory (RAM)** in the instance settings. See [Java and Performance](Java-and-Performance#memory-ram).
   - **A mod for the wrong loader or version.** Install mods through the browser, which checks this for you.

### "Another game is already running"
Onyx runs one game at a time. Close the running game first (or click **Stop Game** in the Console).

### The game window is black or the game runs slowly
Lower the render distance, turn shaders off, and install **Sodium** on Fabric or Quilt. Make sure you haven't given the game more RAM than your computer can spare.

---

## Java

### "Failed to download Java" or "Failed to extract Java archive"
1. Check your internet connection. Java is downloaded from `api.adoptium.net`.
2. Delete the broken Java version in **Settings > Java** and launch again.
3. On Apple Silicon, old Minecraft versions need **Rosetta 2**. Install it when macOS asks, or run `softwareupdate --install-rosetta` in Terminal.
4. As a last resort, set a **Custom Java Path** in the instance settings.

---

## Account problems

### "This Microsoft account does not have a Minecraft license"
The account doesn't own **Minecraft: Java Edition**. Buy it on [minecraft.net](https://www.minecraft.net), or sign in with the account that owns it.

### "Not linked to Xbox Live"
Sign in once at [xbox.com](https://www.xbox.com) to create an Xbox profile, then add the account in Onyx again.

### "Authorization expired. Please try again."
Your Microsoft sign-in is no longer valid. Remove the account and add it again.

### "Failed to prepare Ely.by skin engine"
Onyx couldn't download authlib-injector from GitHub. Check your connection and click **Try Again**.

---

## Skins

### My offline skin doesn't show in game
- Use a **Fabric** or **Forge** instance. Vanilla can't show custom skins for offline accounts.
- Keep **Download skin mod automatically** turned on in Settings.
- Make sure the skin is applied to the account you are playing with.

### My Ely.by skin doesn't change
Ely.by limits how often a skin can change: wait a minute and try again. If Onyx asks you to, sign in to the Ely.by account again. You can also set the skin on the Ely.by website.

---

## Mods and modpacks

### "Missing Dependencies"
The mod needs other mods. Choose **Download All** to install them together.

### "This modpack is made for a different Minecraft version or mod loader"
Create a new instance with the version and loader the modpack needs, or install the modpack from the **Modpacks** category, which sets it up for you.

### A mod I want is not in the list
The browser only shows mods that work with your instance. If a mod is missing, the author hasn't released the mod for your Minecraft version and loader yet. Try another version of Minecraft or a similar mod.

### "Download manually from CurseForge"
The author only allows downloads from the CurseForge website. Download the file there and drop it into the instance's **mods** folder.

---

## Friends and multiplayer

| Message | What to do |
|---|---|
| **Not connected to the Friends server** | Check your internet connection and that you are logged in to Onyx Friends |
| **Your friend's world is no longer open to LAN** | Your friend needs to press **Open to LAN** again |
| **Different Minecraft version** | Play the same version as your friend |
| **Connected through Server Relay** | It works, but can be slower. Turn on **UPnP** in your router for a direct connection |
| **This Friends account was signed in on another device** | Log in again on the device you want to use |

Still can't join? Check **Multiplayer > LAN worlds** in the game, and restart both launchers.

---

## Servers

- **Can't join a "Licence required" server** - these need a Microsoft account that owns Minecraft. Offline and Ely.by accounts can only join servers marked **No licence needed**.
- **"Install and play" fails** - the server's mod loader or a mod has no version for that Minecraft. Let the server owner know, or check your connection and try again.

---

## Disk space

Use **Settings > Storage > Clear Cache**. It removes downloaded game files, libraries and assets, which are downloaded again when needed. Your instances and worlds stay safe.

---

## Linux

- **The AppImage doesn't start** - install FUSE 2 (`libfuse2` or `fuse2`), or run it with `--appimage-extract-and-run`.
- **Accounts are not remembered** - make sure a keyring (GNOME Keyring, KDE Wallet) is installed and unlocked.
- **Launcher log** - `~/.local/state/com.onyx.launcher/logs/core.log`.

---

## Reporting a bug

Open **Support** in the sidebar and send a bug report: you get the reply right there. Or [open an issue](https://github.com/deeppacketdev-hub/onyx-launcher/issues/new). Please include:

1. Your Onyx version (**Settings > About**) and your system (macOS version, or Linux distribution and desktop).
2. What you did, what you expected and what happened.
3. The instance's Minecraft version and mod loader.
4. `logs/latest.log` or the crash report, if the game crashed. You can use **Copy all** in the Console.

> [!NOTE]
> Sign-in tokens are hidden from the Console log, but read through your log before posting and remove anything personal.
