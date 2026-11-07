# 📦 Installation

Download the latest build from the [Releases page](https://github.com/deeppacketdev-hub/onyx-launcher/releases/latest). Java is not required: Onyx downloads the right version for you.

| | macOS | Linux (beta) |
|---|---|---|
| **System** | macOS 14 Sonoma or newer | 64-bit distribution with glibc 2.35+ and WebKitGTK 4.1 |
| **CPU** | Apple Silicon or Intel (one universal app) | x86_64 or aarch64 |
| **Packages** | `.zip` or `.pkg` | `.AppImage` or `.deb` |

---

## 🍎 macOS

1. Download `Onyx.<version>.zip` or `Onyx.<version>.pkg`.
2. **Zip:** unpack it and drag **Onyx** into your **Applications** folder.
   **Pkg:** open it and follow the installer. Onyx is placed in **Applications**.
3. Open Onyx.

### "Onyx cannot be opened because it is from an unidentified developer"

Onyx is not notarized by Apple yet, so macOS asks you to confirm the first launch. You only need to do this once.

- **macOS 14:** in Finder, right-click (or Control-click) **Onyx** in **Applications**, choose **Open**, then click **Open** again.
- **macOS 15 and newer:** try to open Onyx once, then go to **System Settings > Privacy & Security**, scroll down and click **Open Anyway** next to Onyx.

### Updates

Onyx updates itself. When a new version is out, you will see an **Onyx update available** banner with **Download and Install** and **What's new?**. You can also check by hand in **Settings > Updates > Check for Updates**.

> [!NOTE]
> On Apple Silicon, very old Minecraft versions run on Intel Java through **Rosetta 2**. If macOS asks you to install Rosetta, accept it.

---

## 🐧 Linux (beta)

### AppImage (any distribution)

```bash
chmod +x Onyx_*_amd64.AppImage
./Onyx_*_amd64.AppImage
```

On ARM use `Onyx_*_aarch64.AppImage`.

> [!NOTE]
> AppImages need FUSE 2: `fuse2` on Arch and Artix, `libfuse2` on Debian and Ubuntu. Without it, run the file with `--appimage-extract-and-run`.

### Debian and Ubuntu

```bash
sudo apt install ./Onyx_*_amd64.deb
```

On ARM use `Onyx_*_arm64.deb`.

### Accounts and the keyring

Account tokens are stored in your system keyring through the Secret Service API (GNOME Keyring, KDE Wallet and similar). Make sure one is installed and unlocked.

### Updates

The AppImage and `.deb` builds update themselves from inside the app.

> [!IMPORTANT]
> The Linux version is a **beta**. Some features may not work on every distribution, desktop or GPU yet. Please [report problems](https://github.com/deeppacketdev-hub/onyx-launcher/issues) with your distribution name and desktop environment.

---

**Next:** [🏁 Getting Started](Getting-Started)
