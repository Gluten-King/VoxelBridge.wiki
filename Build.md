# Build

This page describes the project structure and how to build VoxelBridge from source.

## Project Structure

- `common/` — shared cross-loader code and resources
- `core/` — core export pipeline and config/runtime logic
- `fabric/` — Fabric loader sources (versioned per Minecraft release)
- `neoforge/` — NeoForge loader sources (versioned per Minecraft release)
- `shared/` — shared assets and utilities used across loader modules

Version-specific source layout:
- `fabric/<version>/src/` — Fabric code/resources for that Minecraft version
- `neoforge/<version>/src/` — NeoForge code/resources for that Minecraft version

## Requirements

- **Java** 21 (JDK)
- **Gradle Wrapper** (included in the repo)

## Build Commands

> [!NOTE]
> Builds are performed with the Gradle wrapper from the repository root.

### Build All Modules
```
./gradlew build
```

### Build Fabric (All Versions)
```
./gradlew :fabric:build
```

### Build NeoForge (All Versions)
```
./gradlew :neoforge:build
```

### Build a Specific Version

Replace `<mcVersion>` with the target Minecraft version folder (e.g., `1.21.1`, `1.21.4`, `1.21.8`).

Fabric:
```
./gradlew :fabric:<mcVersion>:mod:build
```

NeoForge:
```
./gradlew :neoforge:<mcVersion>:mod:build
```

## Outputs

Build outputs are written under each module’s `build/` directory, for example:
- `fabric/<mcVersion>/mod/build/libs/`
- `neoforge/<mcVersion>/mod/build/libs/`