# Settings

VoxelBridge settings are available in the in-game configuration screen (open through `Numpad 8` by default or mod menu) and can also be changed through commands. Settings are grouped below by category and aligned with the in-game labels.

> [!NOTE]
> Settings are saved and persist between sessions. Commands update the same saved settings, so export settings should be checked before each export.

## General

### Coordinate Mode
- **UI Label**: `Coordinate Mode`
- **Default**: `Centered`
- **Description**: Controls the coordinate space of the exported model. `Centered` moves the selection to the origin. `World` preserves original world coordinates.
- **Commands**: `/voxelbridge coords <centered|world>`

### Color Mode
- **UI Label**: `Color Mode`
- **Default**: `Both`
- **Description**: Controls how biome and block colors are exported. `Both` exports vertex colors and a colormap. `Colormap` exports colormap only. `Vertex Color` exports vertex colors only.
- **Commands**: `/voxelbridge colorMode <both|colormap|vertexcolor>`

### Vanilla Random Transform
- **UI Label**: `Vanilla Random Transform`
- **Default**: `On`
- **Description**: Applies vanilla position-based random offsets and rotations to blocks that use randomized models.
- **Commands**: `/voxelbridge randomModel <on|off>`

### Export Animated Textures
- **UI Label**: `Export Animated Textures`
- **Default**: `Off`
- **Description**: Exports animated textures defined by `.mcmeta` as frame sequences. This increases output size and export work.
- **Commands**: `/voxelbridge animation <on|off>`

### Fill Cave
- **UI Label**: `Fill Cave`
- **Default**: `Off`
- **Description**: Treats dark `cave_air` (skylight = 0) as solid for culling. Exported meshes may be simplified in dark cave regions.
- **Commands**: `/voxelbridge fillCave <on|off>`

> [!NOTE]
> Full sealing of all caves is not guaranteed with this option.

### Decode LabPBR
- **UI Label**: `Decode LabPBR`
- **Default**: `Off`
- **Description**: Decodes LabPBR maps and converts them to standard PBR channels from `_n/_s` textures.
- **Commands**: `/voxelbridge decodePBR <on|off>`

> [!NOTE]
> Export time may increase when this option is enabled, especially with large atlas sizes.

### Logging
- **UI Label**: `Logging`
- **Default**: `Off`
- **Description**: Enables VoxelBridge log output.
- **Commands**: `/voxelbridge log <on|off>`

### Collapse Double-Sided
- **UI Label**: `Collapse Double-Sided`
- **Default**: `On`
- **Description**: Collapses back-to-back faces for certain blocks to reduce mesh size, reducing Z-fighting and self-intersection.
- **Commands**: `/voxelbridge collapseDoubleSided <on|off>`

### Nonsolid Culling
- **UI Label**: `Nonsolid Culling`
- **Default**: `On`
- **Description**: Removes nonsolid faces fully covered by solid neighbors; when disabled, faces are inset instead, reducing Z-fighting and self-intersection.
- **Commands**: `/voxelbridge nonsolidCulling <on|off>`

## Texture Packing

### Texture Packing Mode
- **UI Label**: `Texture Packing Mode`
- **Default**: `Atlas`
- **Description**: Chooses between individual textures and packed UDIM atlases. `Individual` exports one texture per sprite. `Atlas` packs sprites into UDIM tiles.
- **Commands**: `/voxelbridge texturePacking <individual|atlas>`

### Atlas Size
- **UI Label**: `Atlas Size`
- **Default**: `8192x8192 (Maximum)`
- **Description**: Sets the size of each atlas tile in pixels. Larger values allow larger source textures to fit without downscaling.
- **Commands**: `/voxelbridge atlasSize <128|256|512|1024|2048|4096|8192>`

> [!WARNING]
> The atlas size must be larger than the largest single texture in the selection.

### Atlas Padding
- **UI Label**: `Atlas Padding`
- **Default**: `0 px`
- **Description**: Sets padding in pixels between atlas sprites. Padding can reduce texture bleeding and helps avoid PBR artifacts at atlas seams.
- **Commands**: `/voxelbridge texturePadding <pixels>`

> [!WARNING]
> `atlasPadding` only accepts `0`, `4`, `8`, `12`, or `16`. Other values are rejected.

## Performance

### Export Threads
- **UI Label**: `Export Threads`
- **Default**: `16`
- **Description**: Sets the number of worker threads used for exporting. Higher values can improve export speed at the cost of higher CPU usage.
- **Commands**: `/voxelbridge threads <count>`

> [!NOTE]
> The command accepts `1`–`32`. Higher values can be configured through the config screen or config file (up to `128`).