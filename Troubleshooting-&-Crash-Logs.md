# Troubleshooting & Crash Logs 🩺

If you experience game crashes or launch failures, here is how to diagnose and resolve them.

### 1. Finding Crash Logs & Game Output
If your game crashes, the crash report files contain critical information detailing what went wrong (usually a mod conflict or out-of-memory error).

**To find the logs:**
1. Open the folder of the crashing instance (via the **Show Instance Folder** button in the launcher settings).
2. Open the `.minecraft` directory.
3. Check the following folders:
   * **`crash-reports/`**: Contains detailed reports with timestamps (e.g., `crash-2026-06-03_15.00.00-client.txt`).
   * **`logs/latest.log`**: Contains the complete console output of the last launch session.

### 2. Common Errors & Fixes

#### A. The Game Crashes Immediately After Launch
* **Cause 1: Mod Conflict.** You may have installed a mod that requires a different loader or has missing dependencies. Check the `logs/latest.log` for lines containing `Exception` or `Missing dependency`.
* **Cause 2: Out of Memory.** The game ran out of allocated RAM. Increase the RAM slider in your instance settings.

#### B. Java Download Failures
* **Symptom:** The launcher gets stuck on "Downloading Java..." or returns a download error.
* **Fix:** 
  1. Close the launcher.
  2. Open Finder, press `Cmd + Shift + G` and navigate to:
     `~/Library/Application Support/com.onyx.launcher/`
  3. Delete the `java` folder entirely.
  4. Relaunch Onyx and try starting the instance again. It will trigger a fresh, clean Java download.
