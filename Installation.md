# Installation Guide

VoxelBridge is a **client-side** mod. It is not required on the server.

> [!WARNING]
> **Cloth Config API** is a **required dependency** on all supported platforms. The game will crash or fail to launch without it.

## Requirements

*   **Minecraft**
*   **Java** JDK 21
*   **Mod Loader**
    *   **NeoForge**
    *   **Fabric**
*   **Dependencies**:
    *   **Cloth Config API** (Required on both NeoForge and Fabric loader)
    *   **Fabric API** (Required on Fabric only)

## Installing

1.  Download the appropriate VoxelBridge JAR from [Modrinth](https://modrinth.com/mod/voxelbridge) (third-party) for your Minecraft version.
2.  **Important**: Download and install **Cloth Config API** and **Fabric API** for Fabric loader. The mod **will not launch** without these.
3.  Place the files into the `mods` folder.


## Compatibility

### Incompatible Mods
Avoid using with the following mods as they may modify the rendering pipeline and cause errors with tint or texture extraction:
*   **Sodium** / **Embeddium**
*   **Iris** / **Oculus**
*   **OptiFine**

And **Cerate** (which bypasses the vanilla rendering pipeline through **Flywheel**) is currently not supported (some entities/blocks cannot be exported).


### Compatible Mods and Features


*   **Yuushya Townscape** and **Yuushya Modelling**: Supported (Entity blocks).
*   **Connected Textures**: Supported (currently Continuity only).
*   **PBR Textures**: Supported (currently LabPBR Standard only).

> [!NOTE]
> About LabPBR Srandard
> [LabPBR Material Standard - shaderLABS](https://github.com/shaderLABS/LabPBR/wiki/Spec)
