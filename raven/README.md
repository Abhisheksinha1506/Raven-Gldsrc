# Raven Mod Directory

This directory contains the compiled Half-Life mod assets and runtime files.

## Directory Structure

```
raven/
├── cl_dlls/              # Client-side DLL
├── dlls/                 # Server-side DLL
├── maps/                 # Game maps (.bsp files)
├── models/               # 3D models (.mdl files)
├── sound/                # Audio files
├── sprites/              # Sprite graphics
├── gfx/                  # Graphics and palette files
├── media/                # Media files
├── events/               # Event scripts
├── scripts/              # Game scripts
├── SAVE/                 # Save game files
├── config.cfg            # Player configuration
├── game.cfg              # Game configuration
├── skill.cfg             # Difficulty settings
├── titles.txt            # Title definitions
├── valve.rc              # Auto-executed commands
├── raven.fgd             # Hammer editor configuration
├── opfor.wad             # Opposing Force texture WAD
├── op4ctf.wad            # Opposing Force CTF texture WAD
└── raven_bsp.wad         # Custom texture WAD
```

## Configuration Files

### config.cfg
Player-specific settings including controls, graphics options, and network settings.

### game.cfg
Game-specific configuration and mod settings.

### skill.cfg
Defines damage values and difficulty parameters for different skill levels.

### titles.txt
Text definitions for in-game titles and messages.

## Assets

### Maps
- `rc_outskirts1.bsp` - Example map showcasing new entities
- Map source available in `raven_source/mapsrc/`

### Models
- Half-Life studio models (.mdl)
- Quake 1 alias models (if using Quake model support)
- Custom models for new weapons and entities

### Sounds
- Weapon sounds
- Ambient sounds
- Entity sounds
- Music files

### Graphics
- `gfx/palette.lmp` - Required for Quake 1 model support
- Custom sprites for HUD elements
- Textures and decals

## Scripts

### scripts/models/
Auto-generated animation scripts for Quake 1 models. These are created based on frame names in the model files.

### scripts/
Game scripts for weapons, events, and other game logic.

## Editor Files

### raven.fgd
Hammer World Editor configuration file defining all custom entities:
- `env_weather`
- `env_setsequence`
- `env_modelcamera`
- `env_modeltracktrain`
- `env_modeltrain`
- `env_sync`
- `env_q1model`
- `env_model`
- `env_elight`
- `env_fog`
- Quake 1 monsters and weapons

## WAD Files

Texture archives containing level textures:
- `opfor.wad` - Opposing Force textures
- `op4ctf.wad - Opposing Force CTF textures
- `raven_bsp.wad` - Custom mod textures

## Installation

Place this folder in your Half-Life directory structure:
```
Half-Life/
└── raven/        (this directory)
```

Launch Half-Life with: `hl.exe -game raven`

## Requirements for Full Features

### Quake 1 Model Support
- Copy `palette.lmp` from Quake 1 to `gfx/` directory
- Place Quake 1 MDL files in `models/` directory
- Optional: Custom palettes beside models (same name, `.lmp` extension)

### Stencil Shadows
- Set `r_shadows 2` in console
- Requires Paranoia's `opengl32.dll` (copy from `dlls/` to Half-Life root)
- **Warning:** VAC ban risk if used online

## Save Games

Save files are stored in the `SAVE/` directory.

## Custom Content

### Text Schemes
Multiple resolution-specific text scheme files:
- `320_textscheme.txt` through `1600_textscheme.txt`
- `640_textscheme.txt` (default)

### Launch Script
- `!Launch.bat` - Quick launch script for the mod
