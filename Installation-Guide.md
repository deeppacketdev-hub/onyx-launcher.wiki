# Installation & Setup Guide 🛠️

Onyx is optimized for macOS 14.0 (Sonoma) and newer. It is packaged as a Universal Binary, meaning it runs natively on both Apple Silicon (M1/M2/M3/M4...) and Intel processors.

### 1. Installation Steps
1. Navigate to the [Releases](https://github.com/deeppacketdev-hub/onyx-launcher/releases) page.
2. Download the latest **`Onyx.1.1.4.pkg`** installer.
3. Open the `.pkg` file and follow the onscreen wizard instructions.
4. Once completed, Onyx will be available in your **Applications** folder.

### 2. Bypassing macOS Gatekeeper Warning
Because Onyx is signed with an ad-hoc local signature, macOS may block its launch with a warning like *"Onyx cannot be opened because it is from an unidentified developer"*.

**To open the app safely:**
1. Open your **Applications** folder in Finder.
2. Right-click (or hold `Control` and click) **Onyx.app** and select **Open** from the menu.
3. A confirmation dialog will appear. Click **Open**.
4. You will only need to do this on the first launch. Subsequent launches will open normally.

### 3. Application Data Directory
Onyx stores all game files, instances, and configurations separately from the application bundle to ensure your data is safe during updates. All files are located at:
`~/Library/Application Support/com.onyx.launcher/`

*(To open this directory, open Finder, press `Cmd + Shift + G`, paste the path above, and press Enter).*
