# Advanced Settings & Performance ⚙️

Customize how your game runs to get the best performance and frame rates on macOS.

### 1. RAM Allocation
By default, Minecraft is allocated a safe minimum amount of memory (typically 2GB or 4GB). If you run heavy modpacks or high-end shaders, you might need to allocate more:
1. Open the **Instance Settings**.
2. Locate the **RAM Allocation** slider.
3. Set your desired value (e.g., `4096 MB` for lightweight modpacks, `8192 MB` for heavy modpacks).
* **Important:** Do not allocate more than 75% of your Mac's total RAM, as the OS requires memory to run.

### 2. Automatic Java Management (JDK)
Onyx completely automates Java installations so you don't have to manage them manually.
* The launcher detects whether you are on **Apple Silicon (M1/M2/M3/M4)** or **Intel (x86_64)**.
* It downloads the optimal architecture-specific **Eclipse Temurin JDK** matching your game version (e.g., Java 8 for older versions, Java 17/21 for modern versions).
* Java runtimes are stored in `~/Library/Application Support/com.onyx.launcher/java/`.

### 3. Discord Rich Presence (RPC)
Onyx integrates with Discord to show your friends what you are playing. It automatically displays:
* The name of your active Minecraft instance.
* Your current version (e.g., `Fabric 1.21.1`).
* Your active session playtime.
This integration is built-in and starts automatically if your Discord app is running on your Mac.
