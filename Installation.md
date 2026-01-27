# Installation Guide

VoxelBridge is a **client-side** mod. You only need to install it on your game client. It is not required on the server.

> [!WARNING]
> **Cloth Config API** is a **required dependency** for both platforms. The game will crash or fail to launch without it.

## Requirements

*   **Minecraft**
*   **Java** JDK 21
*   **Mod Loader**
    *   **NeoForge**
    *   **Fabric**
*   **Dependencies**:
    *   **Cloth Config API** (Required for both NeoForge and Fabric)
    *   **Fabric API** (Required for Fabric only)

## Installing

1.  Download the appropriate VoxelBridge JAR from [Modrinth](https://modrinth.com/mod/voxelbridge) (third-party) for your Minecraft version.
2.  **Important**: Download and install **Cloth Config API** and **Fabric API** for Fabric loader. The mod **will not launch** without these.
3.  Navigate to your Minecraft game directory (e.g., `.minecraft`).
4.  Place the files into the `mods` folder.
5.  Launch the game.

## Compatibility

### Incompatible Mods
Avoid using with the following mods as they may modify the rendering pipeline and cause errors with tint or texture extraction:
*   Sodium / Embeddium
*   Iris / Oculus
*   OptiFine

### Supported Features
*   Most modded blocks.
*   Most resource packs and custom models within them.
*   Block-modeled entities.
*   **Note**: 100% compatibility with all mods is not guaranteed.

### PBR & CTM
*   **Connected Textures**: Supported (requires Continuity).
*   **PBR**: Supported (LabPBR format only).

### Important Notes
The atlas tile size **must** be larger than the resolution of the textures in your resource pack. For example, if using a 256x resource pack, set the atlas size to at least 512 using `/voxelbridge atlasSize 512` or via the config menu.
