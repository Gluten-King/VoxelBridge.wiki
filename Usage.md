# Usage

The basic workflow is selecte a region and set exporting arguments then export selection into glTF.

## Controls (Hotkeys)

VoxelBridge supports **hotkeys** for quick operations. Hotkeys can be rebind through **Options > Key Binds** menu under the "VoxelBridge" category.

| Action | Default Key | Description |
| :--- | :--- | :--- |
| **Set Pos1** | `Numpad 7` | Set the first corner of the selection box. |
| **Set Pos2** | `Numpad 9` | Set the second corner of the selection box. |
| **Export** | `Numpad 5` | Start the export process for the current selection. |
| **Config** | `Numpad 8` | Open the in-game configuration screen. |
| **Clear** | `Numpad 0` | Clear the current selection and abort exporting. |

## Defining a Selection

A rectangular region (bounding box) needs to be defined before exporting. This is done by setting two corners: **Position 1 (Pos1)** and **Position 2 (Pos2)**.

### Use Hotkeys (Raycast)
Aim a block wtih crosshair in the world and press `Numpad 7` or `Numpad 9` to set Pos1/Pos2
A wireframe box will appear, showing the region to be exported.

### Use Commands
Useful for selecting a specific coordinate or in Survival mode.

*   **Set Current Position**:
    *   `/voxelbridge pos1` (Sets Pos1 to the block aimed at)
    *   `/voxelbridge pos2` (Sets Pos2 to the block aimed at)
    
*   **Set Specific Coordinates**:
    *   `/voxelbridge pos1 <x> <y> <z>`
    *   `/voxelbridge pos2 <x> <y> <z>`

*   **Relative Coordinates**:
    *   Supports vanilla-style relative coordinates (`~`).
    *   `/voxelbridge pos1 ~ ~ ~` (Sets Pos1 to player's current position)
    *   `/voxelbridge pos2 ~ ~ ~` (Sets Pos2 to player's current position)

## Exporting

Once a selection is defined
1.  run `/voxelbridge info` to confirm current exporting settings.
2.  Press `Numpad 5` (or run `/voxelbridge export`).
3.  Wait for exporting complete"

### Output Location
Exported files are saved in the game's folder (e.g., `<game_directory>/`):

`export/<YYYY-MM-DD_HH-MM-SS>/gltf/`

Inside this folder, you will find:
*   `<region>.gltf` (gltf head file)
*   `<region>.bin` (Binary geometry)
*   `textures/` (Atlases and colormaps)
