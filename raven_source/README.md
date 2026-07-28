# Raven Source Code

This directory contains the complete source code for the Raven Half-Life mod.

## Directory Structure

```
raven_source/
├── codesrc/              # Main source code directory
│   ├── cl_dll/          # Client-side DLL code
│   ├── dlls/            # Server-side DLL code
│   ├── common/          # Shared code and headers
│   ├── engine/          # Engine modifications
│   ├── game_shared/     # Shared game code
│   ├── pm_shared/       # Player movement shared code
│   └── utils/           # Build utilities and tools
├── mapsrc/              # Map source files (.map)
├── modelsrc/            # Model source files
├── compile/             # Map compilation tools
├── compile.bat          # Map compilation script
├── compile-fastvis.bat  # Fast VIS compilation
└── compile-onlyents.bat # ENTITIES-only compilation
```

## Building the Mod

### Prerequisites
- Visual Studio (recommended VS 2010 or later)
- Half-Life SDK
- Windows SDK
- OpenGL development libraries

### Build Steps

1. **Open Solution**
   ```
   Open: codesrc/src_dll.sln
   ```

2. **Configure Build**
   - Select Release or Debug configuration
   - Ensure platform is set to Win32

3. **Build**
   - Build Solution (F7)
   - Output DLLs will be generated in appropriate build directories

4. **Install**
   - Copy `cl_dll.dll` to `raven/cl_dlls/`
   - Copy `hl.dll` to `raven/dlls/`

## Map Compilation

### Standard Compilation
```batch
compile.bat
```
Runs full compilation (VIS, RAD, etc.)

### Fast VIS
```batch
compile-fastvis.bat
```
Uses faster VIS algorithm (lower quality, faster compile)

### ENTITIES Only
```batch
compile-onlyents.bat
```
Recompiles only entities (fastest, for entity changes only)

## Source Code Overview

### Client DLL (cl_dll/)
Handles all client-side rendering, input, and HUD:
- Custom model rendering (Quake 1 models, studio models)
- Visual effects (black hole, weather, fog)
- HUD elements (health, ammo, weapons)
- Input handling
- VGUI interface

### Server DLL (dlls/)
Handles all server-side game logic:
- AI and monster behavior
- Weapon logic
- Entity implementation
- Physics and movement
- Game rules

### Shared Code (common/)
Code shared between client and server:
- Data structures
- Engine interfaces
- Math libraries
- Network messages

## Key Features in Source

### Quake 1 Model Support
- `common/alias_shared.h/cpp` - Shared model data
- `cl_dll/aliasrenderer.h/cpp` - Rendering implementation
- `dlls/quakemonster.h/cpp` - AI integration

### Custom Rendering
- `cl_dll/StudioModelRenderer.h/cpp` - Studio model renderer
- `cl_dll/svd_render.h/cpp` - Stencil shadow rendering
- `cl_dll/elightlist.h/cpp` - Per-vertex lighting

### Visual Effects
- `cl_dll/blackhole.h/cpp` - Black hole shader effect
- `cl_dll/weather.h/cpp` - Weather system
- `cl_dll/fog.h/cpp` - Fog system

### New Weapons
- `dlls/deagle.cpp` - Desert Eagle
- `dlls/displacer.cpp` - Displacer with black hole
- `dlls/m40a1.cpp` - Sniper rifle
- `dlls/nailgun.cpp` - Nailgun
- `dlls/saw.cpp` - M249 SAW
- `dlls/scopedrifle.cpp` - Scoped rifle

### Quake 1 Monsters
- `dlls/quakesoldier.cpp` - Quake soldier
- `dlls/quakeshambler.cpp` - Quake shambler
- `dlls/quakedog.cpp` - Quake dog

## Development Notes

### Code Style
- Follows Half-Life SDK conventions
- C++ with some C-style code
- Hungarian notation for variables
- Valve-style comments and headers

### Dependencies
- Half-Life SDK headers
- OpenGL headers
- Windows API (for platform-specific code)

### Testing
- Test with both debug and release builds
- Verify Quake model loading with `palette.lmp`
- Test stencil shadows with appropriate OpenGL DLL
- Validate new entities in test map

## Documentation

- [codesrc/README.md](codesrc/README.md) - Detailed code structure
- [cl_dll/README.md](codesrc/cl_dll/README.md) - Client code details
- [dlls/README.md](codesrc/dlls/README.md) - Server code details

## Credits

- **Original Author:** Andrew Lucas
- **Based on:** Half-Life SDK (Valve LLC)
- **Shadow code:** Based on BUzer's implementation
