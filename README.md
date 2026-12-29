# Raven Half-Life Mod

A sandbox modification for Half-Life featuring custom rendering systems, Quake 1 model support, and experimental game entities.

![Raven-Gldsrc Architecture](docs/architecture.svg)

<details>
<summary>Technical Architecture &amp; Audit Flowchart (Mermaid)</summary>

```mermaid
flowchart TB
    subgraph Entry["1. Entry & Interface (C++/C)"]
        UI["player.cpp, nodes.cpp"]
    end
    subgraph Core["2. Audited Code Modules"]
        Logic["CMarine"]
    end
    subgraph Data["3. State, Assets & Integrations"]
        Store["Local Runtime"]
        Audit["[AUDIT] No CI/CD workflow (.github/workflows)"]
    end
    UI -->|"Invokes / Events"| Logic
    Logic -->|"Reads / Writes"| Store
    Logic -.->|"Audit Finding"| Audit
```

</details>

## Overview

**Raven** is an experimental Half-Life mod created by Andrew Lucas. It serves as a sandbox for testing various game engine modifications, including custom rendering pipelines, cross-game model loading, and new entity types.

## Project Structure

```
Raven-Gldsrc/
├── raven/                 # Compiled mod directory (game assets)
└── raven_source/          # Source code directory
    └── codesrc/           # C++ source code
        ├── cl_dll/        # Client-side DLL code
        ├── dlls/          # Server-side DLL code
        ├── common/        # Shared code and headers
        ├── utils/         # Build utilities
        └── engine/        # Engine modifications
```

## Key Features

### Quake 1 Model Support
- Load and render Quake 1 MDL models in Half-Life
- Custom palette support per model
- Automatic animation script generation
- `CQuakeMonster` class bridges Half-Life AI with Quake models

### Custom Rendering System
- Custom studio model renderer
- Per-vertex lighting (`env_elight`)
- Stencil shadow support (generates `.svd` files)
- ARB shader-based visual effects

### New Weapons
- **Opposing Force remakes:** Sniper Rifle, Desert Eagle, M249 SAW
- **Custom weapons:** Displacer (black hole effect), Nailgun
- **Quake 1 weapons:** Shotgun

### New Entities
- `env_weather` - Snow effects
- `env_fog` - Volumetric fog
- `env_elight` - Per-vertex lighting for models
- `env_modelcamera` - Camera attachment to models
- `env_modeltrain` / `env_modeltracktrain` - Model-based trains
- `env_sync` - Entity synchronization
- `env_q1model` - Quake 1 model display

### Quake 1 Monsters
- Soldier
- Shambler
- Dog

## Building

### Requirements
- Visual Studio (Windows)
- Half-Life SDK
- OpenGL development libraries

### Build Steps
1. Open `raven_source/codesrc/src_dll.sln` in Visual Studio
2. Build the solution to generate client and server DLLs
3. Copy compiled DLLs to `raven/cl_dlls/` and `raven/dlls/`

## Installation

1. Copy the `raven/` folder to your Half-Life directory as a mod
2. Ensure `palette.lmp` from Quake 1 is in `raven/gfx/` for Quake model support
3. Launch Half-Life with the `-game raven` parameter

## Configuration

### Stencil Shadows
- Set `r_shadows` to `2` to enable stencil shadows
- Requires Paranoia's `opengl32.dll` or copy from `raven/dlls/` to Half-Life folder
- **Warning:** May cause VAC bans if used online

### Quake 1 Models
- Place Quake 1 MDL files in `raven/models/`
- Optional: Place custom palettes (`.lmp`) beside models with same name
- Animation scripts auto-generated in `raven/scripts/models/`

## Documentation

- [raven/README.md](raven/README.md) - Mod-specific documentation
- [raven_source/README.md](raven_source/README.md) - Source code documentation
- [raven_source/codesrc/README.md](raven_source/codesrc/README.md) - Code structure details

## Credits

- **Author:** Andrew Lucas
- **Base:** Half-Life SDK (Valve LLC)
- **Shadow implementation:** Based on BUzer's work
- **License:** Non-commercial enhancements only (Valve SDK license)

## Points of Interest in Source Code

### Client-Side
- `aliasrenderer.cpp/h` - Quake 1 model rendering
- `blackhole.cpp/h` - Black hole shader effect
- `svd_render.cpp/h` - Stencil shadow rendering
- `weather.cpp/h` - Weather system
- `fog.cpp/h` - Fog system

### Server-Side
- `quakemonster.cpp/h` - Quake monster base class
- `quakesoldier.cpp` - Quake soldier implementation
- `quakeshambler.cpp` - Quake shambler implementation
- `displacer.cpp` - Displacer weapon

## License

This product contains software technology licensed from Id Software, Inc. ("Id Technology"). Use, distribution, and modification of this source code is restricted to non-commercial enhancements to products from Valve LLC.
