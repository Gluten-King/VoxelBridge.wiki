# Configuration

VoxelBridge configuration is stored in a JSON file and exposed through the in-game config screen. Settings are grouped below by category and aligned with the corresponding commands.

> [!NOTE]
> The config file is located at `<game_directory>/config/voxelbridge.json` and is updated automatically when settings are changed.

## General

### Coordinate Mode
- **Key**: `coordinateMode`
- **UI Key**: `config.voxelbridge.coordinateMode`
- **UI Label**: `Coordinate Mode`
- **Default**: `CENTERED`
- **Description**: Determines whether the exported model is centered at the origin or keeps world coordinates.
- **Commands**: `/voxelbridge coords centered`, `/voxelbridge coords world`

### Color Mode
- **Key**: `colorMode`
- **UI Key**: `config.voxelbridge.colorMode`
- **UI Label**: `Color Mode`
- **Default**: `BOTH`
- **Description**: Controls how biome and block colors are exported.
  - `BOTH`: vertex colors + colormap
  - `COLORMAP`: colormap only
  - `VERTEX_COLOR`: vertex colors only
- **Commands**: `/voxelbridge colorMode both`, `/voxelbridge colorMode colormap`, `/voxelbridge colorMode vertexcolor`

### Vanilla Random Transform
- **Key**: `vanillaRandomTransformEnabled`
- **UI Key**: `config.voxelbridge.randomModel`
- **UI Label**: `Vanilla Random Transform`
- **Default**: `true`
- **Description**: Enables vanilla random offsets/rotations for blocks that use randomized models.
- **Commands**: `/voxelbridge randomModel on`, `/voxelbridge randomModel off`

### Export Animated Textures
- **Key**: `animationEnabled`
- **UI Key**: `config.voxelbridge.animation`
- **UI Label**: `Export Animated Textures`
- **Default**: `false`
- **Description**: Exports animated textures defined by `.mcmeta` as frame sequences.
- **Commands**: `/voxelbridge animation on`, `/voxelbridge animation off`

### Fill Cave (Dark cave_air)
- **Key**: `fillCaveEnabled`
- **UI Key**: `config.voxelbridge.fillCave`
- **UI Label**: `Fill Cave`
- **Default**: `false`
- **Description**: Treats dark `cave_air` (skylight = 0) as solid for culling. Exported meshes may be simplified in dark cave regions.
- **Commands**: `/voxelbridge fillCave on`, `/voxelbridge fillCave off`

> [!NOTE]
> Full sealing of all caves is not guaranteed with this option.
### LabPBR Decode
- **Key**: `pbrDecodeEnabled`
- **UI Key**: `config.voxelbridge.decodePBR`
- **UI Label**: `Decode LabPBR`
- **Default**: `false`
- **Description**: Decodes LabPBR maps and converts them to standard PBR channels from `_n/_s` textures.
- **Commands**: `/voxelbridge decodePBR on`, `/voxelbridge decodePBR off`

> [!NOTE]
> Export time may increase when this option is enabled, especially with large atlas sizes.
### Logging
- **Key**: `loggingEnabled`
- **UI Key**: `config.voxelbridge.logging`
- **UI Label**: `Logging`
- **Default**: `false`
- **Description**: Enables VoxelBridge logging output.
- **Commands**: `/voxelbridge log on`, `/voxelbridge log off`

### Collapse Double-Sided
- **Key**: `exportDoubleSidedEnabled`
- **UI Key**: `config.voxelbridge.exportDoubleSided`
- **UI Label**: `Collapse Double-Sided`
- **Default**: `true`
- **Description**: Collapses back-to-back faces for certain blocks to reduce mesh size. Z-fighting and self-intersection can be reduced.
- **Commands**: `/voxelbridge collapseDoubleSided on`, `/voxelbridge collapseDoubleSided off`

### Nonsolid Culling
- **Key**: `nonsolidCullingEnabled`
- **UI Key**: `config.voxelbridge.nonsolidCulling`
- **UI Label**: `Nonsolid Culling`
- **Default**: `true`
- **Description**: Removes nonsolid faces fully covered by solid neighbors; when disabled, faces are inset instead. Z-fighting can be reduced.
- **Commands**: `/voxelbridge nonsolidCulling on`, `/voxelbridge nonsolidCulling off`

## Texture Packing

### Texture Packing Mode
- **Key**: `atlasMode`
- **UI Key**: `config.voxelbridge.texturePacking`
- **UI Label**: `Texture Packing Mode`
- **Default**: `ATLAS`
- **Description**: Chooses between individual textures and packed UDIM atlases.
  - `INDIVIDUAL`: one texture per sprite
  - `ATLAS`: pack into UDIM tiles
- **Commands**: `/voxelbridge texturePacking individual`, `/voxelbridge texturePacking atlas`

### Atlas Size
- **Key**: `atlasSize`
- **UI Key**: `config.voxelbridge.atlasSize`
- **UI Label**: `Atlas Size`
- **Default**: `8192`
- **Description**: Size of each atlas tile in pixels. Larger values allow larger source textures to fit without downscaling.
- **Commands**: `/voxelbridge atlasSize 128|256|512|1024|2048|4096|8192`

> [!WARNING]
> The atlas size must be larger than the largest single texture in the selection.
### Atlas Padding
- **Key**: `atlasPadding`
- **UI Key**: `config.voxelbridge.texturePadding`
- **UI Label**: `Atlas Padding`
- **Default**: `0`
- **Description**: Padding in pixels between atlas sprites. Padding can reduce texture bleeding and helps avoid PBR artifacts at atlas seams.
- **Commands**: `/voxelbridge texturePadding <pixels>`

> [!WARNING]
> `atlasPadding` only accepts `0`, `4`, `8`, `12`, or `16`. Other values are rejected.

## Performance

### Export Threads
- **Key**: `exportThreadCount`
- **UI Key**: `config.voxelbridge.exportThreads`
- **UI Label**: `Export Threads`
- **Default**: `16`
- **Description**: Number of worker threads used for exporting. Higher values can improve export speed at the cost of higher CPU usage.
- **Commands**: `/voxelbridge threads <count>`

> [!NOTE]
> The command currently accepts `1`–`32`. Values above that range can still be stored in the config file (up to `128`).

## Legacy Keys

### Backward Compatibility
- **Key**: `cullNonsolidAgainstSolidEnabled`
- **Description**: Legacy key mapped to `nonsolidCullingEnabled` if present.
