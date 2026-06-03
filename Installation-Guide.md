# Installation & Setup Guide 🛠️

Installing Onyx is very straightforward, but because it is distributed outside the Mac App Store, macOS security checks (Gatekeeper) require a minor manual step.

### 1. Running the Installer
1. Download **`Onyx.1.1.5.pkg`** from the [Releases](https://github.com/deeppacketdev-hub/onyx-launcher/releases) page.
2. Open the downloaded `.pkg` file.
3. Follow the installation wizard prompts and click **Install**. 
4. The launcher will be added to your **Applications** folder.

### 2. Troubleshooting Gatekeeper ("App is damaged" or "Unidentified Developer")
Since Onyx is signed with an ad-hoc signature, macOS might block its launch with a warning.
* **How to open it:** 
  1. Open your **Applications** folder in Finder.
  2. Right-click (or holding Control) on **Onyx.app** and choose **Open**.
  3. A popup will ask for confirmation. Click **Open**.
  4. You only need to do this once; subsequent launches will work normally by clicking the icon.

### 3. First Launch
On the first launch, Onyx will automatically create the necessary directories at:
`~/Library/Application Support/com.onyx.launcher/`

It will also check for the default Java version matching your hardware architecture (Apple Silicon vs. Intel).
