# Mod & Content Browser 🧩

Onyx features an advanced, built-in Mod Browser that connects directly to the **Modrinth** and **CurseForge** APIs.

### 1. Installing Content from the App
You can download Mods, Resource Packs, and Shaders directly through the launcher interface.
1. Select the Minecraft instance you want to modify.
2. Click **Browse Mods** (or select the Shaders/Resource Packs tab).
3. Search for the desired content.
4. Click the checkbox next to the item to add it to your download queue.
5. Review all items in the queue and click **Install**. The files will be placed in their correct game subfolders automatically.

### 2. Compatibility & Version Filters
Onyx prevents game crashes by automatically filtering compatibility:
* **Minecraft Version Matching:** The browser only requests files released for your instance's exact game version (e.g., `1.20.4`).
* **Loader Filtering:** If your instance uses Fabric, the search will only return Fabric-compatible mods.
* If a mod shows **"No compatible version found"**, it means the mod author hasn't released a version matching your combination of Minecraft version and mod loader.

### 3. Manual Installation (Finder)
If you want to manually copy `.jar` mod files or `.zip` shader/resource packs:
1. Open the settings for your specific instance.
2. Click **Show Instance Folder** to open its directory in Finder.
3. Navigate to the `.minecraft` folder, then open `mods`, `resourcepacks`, or `shaderpacks` folders.
4. Drop your downloaded files there.
