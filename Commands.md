# Commands

VoxelBridge provides client-side commands for selection, export, and configuration. All commands are under `/voxelbridge` with `/vb` as a shortcut.

> [!NOTE]
> Commands update the same saved settings as the config screen, so settings persist between sessions.

## Selection

### Set Position 1
- **Command**: `/voxelbridge pos1`
- **Command**: `/voxelbridge pos1 <x y z>`
- **Description**: Sets Position 1 by raycast or by explicit coordinates.

### Set Position 2
- **Command**: `/voxelbridge pos2`
- **Command**: `/voxelbridge pos2 <x y z>`
- **Description**: Sets Position 2 by raycast or by explicit coordinates.

> [!NOTE]
> Relative coordinates are supported with `~` (e.g., `~ ~ ~`). Fabric builds also accept `?` as a relative prefix.

### Clear Selection
- **Command**: `/voxelbridge clear`
- **Description**: Clears the current selection.

### Selection Info
- **Command**: `/voxelbridge info`
- **Description**: Shows current selection and export settings.

## Export

### Export Selection
- **Command**: `/voxelbridge export`
- **Description**: Starts exporting the current selection.

## Config Screen

### Open Config
- **Command**: `/voxelbridge config`
- **Description**: Opens the in-game configuration screen.

## Settings (Short Options)

### Coordinate Mode
- **Command**: `/voxelbridge coords`
- **Command**: `/voxelbridge coords <centered|world>`
- **Description**: Shows or sets coordinate mode.

### Color Mode
- **Command**: `/voxelbridge colorMode`
- **Command**: `/voxelbridge colorMode <both|colormap|vertexcolor>`
- **Description**: Shows or sets color export mode.

### Texture Packing
- **Command**: `/voxelbridge texturePacking`
- **Command**: `/voxelbridge texturePacking <individual|atlas>`
- **Description**: Shows or sets texture packing mode.

### Atlas Size
- **Command**: `/voxelbridge atlasSize`
- **Command**: `/voxelbridge atlasSize <128|256|512|1024|2048|4096|8192>`
- **Description**: Shows or sets atlas tile size.

### Atlas Padding
- **Command**: `/voxelbridge texturePadding`
- **Command**: `/voxelbridge texturePadding <pixels>`
- **Description**: Shows or sets atlas padding (allowed: `0/4/8/12/16`).

### Export Threads
- **Command**: `/voxelbridge threads`
- **Command**: `/voxelbridge threads <count>`
- **Description**: Shows or sets export thread count.

### Animation Export
- **Command**: `/voxelbridge animation`
- **Command**: `/voxelbridge animation <on|off>`
- **Description**: Shows or toggles animated texture export.

### Fill Cave
- **Command**: `/voxelbridge fillCave`
- **Command**: `/voxelbridge fillCave <on|off>`
- **Description**: Shows or toggles dark cave_air culling.

### Decode LabPBR
- **Command**: `/voxelbridge decodePBR`
- **Command**: `/voxelbridge decodePBR <on|off>`
- **Description**: Shows or toggles LabPBR decode.

### Logging
- **Command**: `/voxelbridge log`
- **Command**: `/voxelbridge log <on|off>`
- **Description**: Shows or toggles VoxelBridge logging.

### Collapse Double-Sided
- **Command**: `/voxelbridge collapseDoubleSided`
- **Command**: `/voxelbridge collapseDoubleSided <on|off>`
- **Description**: Shows or toggles double-sided collapse.

### Nonsolid Culling
- **Command**: `/voxelbridge nonsolidCulling`
- **Command**: `/voxelbridge nonsolidCulling <on|off>`
- **Description**: Shows or toggles nonsolid culling.
