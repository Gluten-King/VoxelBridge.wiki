# VoxelBridge

VoxelBridge is a client-side mod for NeoForge and Fabric that exports in-game blocks, fluids, entities/block entities, and modded blocks to the glTF 2.0 format while preserving biome tinting.

The exported files can be directly used in DCC software such as Blender or other rendering tools.

## Features

*   Exports blocks, fluids, and entities/block entities.
*   Exports biome tinting (grass, foliage, water, and other vegetation).
*   Supports individual textures or UDIM packed atlases (up to 8192x8192 pixels per tile).
*   Supports world coordinates or centered coordinates.
*   Adjustable atlas size and export thread count.
*   Automatically creates timestamped export folders (`export/<timestamp>/`).
*   Supports most modded blocks, resource packs, and custom models.
*   Supports model and texture randomization (e.g., random offsets for grass, resource pack texture variants).
*   Supports material animation (exports frame sequences).


## Compatibility

**Incompatible Mods**
Avoid using with the following mods as they may modify the rendering pipeline and cause errors with tint or texture extraction:
*   Sodium / Embeddium
*   Iris
*   OptiFine

**Supported Features**
*   Most modded blocks.
*   Most resource packs and custom models within them.
*   Block-modeled entities.
*   **Note**: 100% compatibility with all mods is not guaranteed.


## PBR and CTM Support

*   **Connected Textures**: Supported (requires Continuity).
*   **PBR**: Supported (LabPBR format only).
    *   Includes a built-in `decodePBR` feature to convert LabPBR textures to standard PBR textures (disabled by default).

**LabPBR Details**
The mod exports LabPBR's raw format (channel-packed properties in `_n` and `_s` textures). If `decodePBR` is disabled, you must manually discard these channels in your DCC software.
Reference: [LabPBR Material Standard - shaderLABS](https://shaderlabs.org/wiki/LabPBR_Material_Standard)