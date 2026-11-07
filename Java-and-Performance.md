# ☕ Java and Performance

## Automatic Java

You never need to install Java yourself. On the first launch of an instance, Onyx downloads **Eclipse Temurin** in the version that Minecraft version needs:

| Minecraft needs | Onyx installs |
|---|---|
| Java 8 | Java 8 |
| Java 9-11 | Java 11 |
| Java 12-17 | Java 17 |
| Java 18-21 | Java 21 |
| Java 22-25 | Java 25 |

On Apple Silicon, Onyx uses native ARM Java whenever possible. Very old Minecraft versions use Intel Java through **Rosetta 2**.

**Settings > Java** lists the installed Java versions, and you can delete the ones you don't need. They are downloaded again when needed.

### Using your own Java

Open the instance's settings, go to **Java Settings** and set a **Custom Java Path**. Leave it empty to go back to **Auto (Recommended)**.

## Memory (RAM)

Set the memory in the instance's settings under **Memory (RAM)**. New instances start at **4096 MB**.

| What you play | Suggested RAM |
|---|---|
| Vanilla or a few mods | 2048-4096 MB |
| Medium modpacks, shaders | 4096-6144 MB |
| Large modpacks (200+ mods) | 6144-8192 MB |

> [!WARNING]
> More is not always better. Leave at least a third of your computer's memory to the system, and don't go above what the modpack actually needs: too much RAM can cause longer pauses.

## JVM arguments

**JVM Arguments** in the instance settings let advanced users pass extra flags to Java. Leave them empty unless a modpack asks for something specific.

## Getting more FPS

- On **Fabric** or **Quilt**, install **Sodium**, plus **Lithium** and **FerriteCore** from the [mod browser](Mods-and-Content).
- Lower the render distance in the game's video settings.
- Use a lighter shader pack, or turn shaders off.
- Close heavy apps running in the background.

---

**Next:** [📁 Files and Folders](Files-and-Folders)
