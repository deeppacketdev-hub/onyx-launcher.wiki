# Troubleshooting & FAQ 🩺

Here are solutions to the most common issues users face when running Onyx.

### ☕ Java Issues
* **Error:** *"Java not found"* or *"Minecraft crashed during launch"*
* **Solution:** Onyx has an automatic Java downloader. If your Java files get corrupted, navigate to `~/Library/Application Support/com.onyx.launcher/java/` in Finder and delete the folders inside. Onyx will redownload a fresh, verified copy of JDK on the next game launch.

### 💾 RAM Allocation
* **Question:** How do I allocate more memory to the game?
* **Solution:** Click on the settings icon of your Instance, find the **RAM Allocation** slider, and adjust it (e.g., to 4096 MB or 8192 MB). Ensure you don't allocate more than 75% of your total system memory.

### 👤 Skins in Offline Mode
* **Question:** Why is my custom skin not showing?
* **Solution:** In offline mode, skins must be loaded locally. Onyx automatically installs the `CustomSkinLoader` mod to support local skin display. Make sure you select your skin inside the Account Profile Settings in the launcher.
