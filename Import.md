# Import (Blender)

This page describes how to import VoxelBridge exports into Blender and use **Vertex Color** and **Colormap** data correctly.

> [!NOTE]
> The examples below assume glTF 2.0 (`.gltf` + `.bin` + `textures/`) exported by VoxelBridge.

## Importing glTF

1. In Blender, select `File` > `Import` > `glTF 2.0 (.glb/.gltf)`.
2. Select the exported `.gltf` file (the `.bin` and `textures/` directory must be in the same folder).
3. Import the file and confirm that the meshes and materials are created.

## Texture Set up

Set **Source** of **BASE COLOR** to **UDIM Tiles** if exported textures have multiple UDIM Tiles in each channels.

### Vertex Color mode

VoxelBridge exports vertex colors as the **COLOR_0** attribute.

- Set **Color Attribute** node's value to **"color"**.
- Multiply **Color Attribute** with **Base Color** and set **Factor** to **1**.

**Example in Blender**

<img alt="nodes_vertexcolor" src="https://github.com/user-attachments/assets/2642d9af-db71-4257-ba69-da37b0a7dd2e" width="600" height="300">


## Colormap Mode

VoxelBridge can export a colormap (biome tint) as a separate texture and UV channel.

- Add an **Image Texture** node and load the colormap texture from `textures/colormap`.
- Set **Source** of **colormap.png** to **UDIM Tiles** if eported colormaps have multiple UDIM Tiles.
- Add a **UV Map** node and connect to the colormap texture's **vector** input.
- Set UV sets to **"UVMap.001"**.
- Multiply **Color Attribute** with **Base Color** and set **Factor** to **1**.

**Example in Blender**

<img alt="nodes_colormap" src="https://github.com/user-attachments/assets/177d3a0d-e1c9-417d-b0ee-0cb30e0a6a55" width="600" height="300" />

### Notes
- The vertex colors is stored in the **COLOR_0** by glTF import. It may appear as `Color` depending on Blender's naming.
- The colormap UV is stored in **TEXCOORD_1** by glTF import. It may appear as `UVMap.001` depending on Blender's naming.
- When `Color Mode` is set to `Colormap`, vertex colors are not included, and the colormap alone should be used.

## Troubleshooting

### Colors look incorrect
- Verify that the `Color` attribute is used for the vertex color input.
- Verify that the colormap texture uses the secondary UV set (`UVMap.001`).
- Confirm that the correct color mode was used during export.

### Some faces are black in Cycles render
- Turn on `Collapse Double-Sided` and `Nonsolid Culling`.
- Try `Edit Mode` > `Vertex` > `Merge Vertices` > `By Distance`.
