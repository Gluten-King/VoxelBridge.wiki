# Configuration

VoxelBridge configuration is stored in a JSON file. This page documents the JSON fields only.

> [!NOTE]
> The config file is located at `<game_directory>/config/voxelbridge.json`.

> [!NOTE]
> The file is saved automatically when settings are changed through the config screen.

## General

### Coordinate Mode
- **Key**: `coordinateMode`
- **Default**: `CENTERED`
- **Description**: Controls whether exported coordinates are centered or kept in world space.

### Color Mode
- **Key**: `colorMode`
- **Default**: `BOTH`
- **Description**: Controls how biome and block colors are exported.

### Vanilla Random Transform
- **Key**: `vanillaRandomTransformEnabled`
- **Default**: `true`
- **Description**: Enables vanilla random offsets/rotations for randomized models.

### Export Animated Textures
- **Key**: `animationEnabled`
- **Default**: `false`
- **Description**: Exports animated textures defined by `.mcmeta`.

### Fill Cave
- **Key**: `fillCaveEnabled`
- **Default**: `false`
- **Description**: Treats dark `cave_air` (skylight = 0) as solid for culling.

### LabPBR Decode
- **Key**: `pbrDecodeEnabled`
- **Default**: `false`
- **Description**: Decodes LabPBR maps from `_n/_s` textures.

### Logging
- **Key**: `loggingEnabled`
- **Default**: `false`
- **Description**: Enables VoxelBridge logging output.

### Collapse Double-Sided
- **Key**: `exportDoubleSidedEnabled`
- **Default**: `true`
- **Description**: Collapses back-to-back faces for certain blocks.

### Nonsolid Culling
- **Key**: `nonsolidCullingEnabled`
- **Default**: `true`
- **Description**: Removes nonsolid faces covered by solid neighbors; when disabled, faces are inset.

## Texture Packing

### Texture Packing Mode
- **Key**: `atlasMode`
- **Default**: `ATLAS`
- **Description**: Chooses between individual textures and packed UDIM atlases.

### Atlas Size
- **Key**: `atlasSize`
- **Default**: `8192`
- **Description**: Size of each atlas tile in pixels.

### Atlas Padding
- **Key**: `atlasPadding`
- **Default**: `0`
- **Description**: Padding in pixels between atlas sprites.

## Performance

### Export Threads
- **Key**: `exportThreadCount`
- **Default**: `16`
- **Description**: Number of worker threads used for exporting.

## Legacy Keys

### Backward Compatibility
- **Key**: `cullNonsolidAgainstSolidEnabled`
- **Description**: Legacy key mapped to `nonsolidCullingEnabled` if present.