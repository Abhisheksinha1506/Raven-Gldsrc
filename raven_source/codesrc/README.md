# Raven Source Code (codesrc/)

This directory contains the core C++ source code for the Raven Half-Life mod.

## Directory Structure

```
codesrc/
├── cl_dll/              # Client-side DLL (rendering, HUD, input)
├── dlls/                # Server-side DLL (game logic, AI, physics)
├── common/              # Shared code between client and server
├── engine/              # Engine interface code
├── game_shared/         # Shared game logic
├── pm_shared/           # Player movement shared code
├── utils/               # Build utilities and tools
├── hl/                  # Half-Life specific files
├── src_dll.sln          # Visual Studio solution file
└── src_dll.suo          # Visual Studio user options
```

## Build System

### Solution File
- **src_dll.sln** - Visual Studio solution for building both client and server DLLs
- Contains projects for:
  - `cl_dll` - Client DLL
  - `hl` - Server DLL (game logic)

### Building
1. Open `src_dll.sln` in Visual Studio
2. Select configuration (Debug/Release)
3. Build Solution (F7)
4. Output DLLs will be in build directories

## Component Overview

### cl_dll/ (Client DLL)
Handles all client-side operations:
- Rendering (models, sprites, HUD)
- Input processing
- Network message handling
- Visual effects
- VGUI interface

**Key files:**
- `cdll_int.cpp` - DLL entry point
- `hud.cpp` - Main HUD implementation
- `view.cpp` - View rendering
- `ev_hldm.cpp` - Client-side events

### dlls/ (Server DLL)
Handles all server-side game logic:
- AI and monster behavior
- Weapon systems
- Entity implementation
- Physics simulation
- Game rules

**Key files:**
- `game.cpp` - Game initialization
- `player.cpp` - Player implementation
- `monsters.cpp` - Monster base classes
- `weapons.cpp` - Weapon base classes

### common/ (Shared Code)
Code shared between client and server:
- Data structures
- Engine interfaces
- Math libraries
- Network protocols

**Key files:**
- `const.h` - Constants and definitions
- `mathlib.h` - Math functions
- `interface.h` - Engine interfaces
- `alias_shared.h` - Quake model shared data

### engine/ (Engine Interface)
Engine-specific modifications and interfaces.

### game_shared/ (Shared Game Logic)
Game logic shared between client and server:
- Weapon prediction
- Movement code
- Shared entity logic

### pm_shared/ (Player Movement)
Player movement physics shared between client and server:
- `pm_shared.c` - Core movement code
- Prediction and validation

### utils/ (Utilities)
Build tools and utilities:
- Common utilities
- VGUI utilities

## Key Features Implementation

### Quake 1 Model Support
- **Client:** `cl_dll/aliasrenderer.cpp/h`
- **Shared:** `common/alias_shared.cpp/h`
- **Server:** `dlls/quakemonster.cpp/h`

### Custom Rendering
- **Studio renderer:** `cl_dll/StudioModelRenderer.cpp/h`
- **Stencil shadows:** `cl_dll/svd_render.cpp/h`, `cl_dll/svdformat.cpp/h`
- **Per-vertex lighting:** `cl_dll/elightlist.cpp/h`

### Visual Effects
- **Black hole:** `cl_dll/blackhole.cpp/h`
- **Weather:** `cl_dll/weather.cpp/h`
- **Fog:** `cl_dll/fog.cpp/h`

### New Weapons
- **Server implementation:** `dlls/deagle.cpp`, `dlls/displacer.cpp`, etc.
- **Client events:** `cl_dll/ev_hldm.cpp`

### New Entities
- **Server:** Entity implementations in `dlls/`
- **Client:** Rendering in `cl_dll/entity.cpp`

## Development Workflow

### Adding a New Weapon
1. Create server-side file in `dlls/` (e.g., `myweapon.cpp`)
2. Add client-side event handling in `cl_dll/ev_hldm.cpp`
3. Add HUD elements in `cl_dll/hud.cpp`
4. Update `dlls/weapons.h` if needed

### Adding a New Entity
1. Create server-side implementation in `dlls/`
2. Add client-side rendering in `cl_dll/entity.cpp`
3. Update FGD file in mod directory

### Modifying Rendering
1. Edit `cl_dll/StudioModelRenderer.cpp` for studio models
2. Edit `cl_dll/aliasrenderer.cpp` for Quake models
3. Test with both model types

## Code Conventions

### Naming
- Classes: `C` prefix (e.g., `CBaseMonster`)
- Member variables: `m_` prefix
- Hungarian notation for types
- Functions: PascalCase for public, camelCase for private

### File Organization
- Headers in `.h` files
- Implementations in `.cpp` files
- One class per file preferred
- Shared code in `common/`

### Comments
- Valve-style copyright headers
- Function documentation
- Inline comments for complex logic

## Dependencies

### External Libraries
- Half-Life SDK
- OpenGL
- Windows API (platform-specific)

### Internal Dependencies
- `common/` - Included by both client and server
- `pm_shared/` - Movement code
- `game_shared/` - Shared game logic

## Testing

### Unit Testing
- Test individual components in isolation
- Verify AI behavior
- Test weapon mechanics

### Integration Testing
- Test client-server communication
- Verify model loading
- Test new entities in maps

### Performance Testing
- Profile rendering code
- Check memory usage
- Verify network performance

## Documentation

- [cl_dll/README.md](cl_dll/README.md) - Client DLL details
- [dlls/README.md](dlls/README.md) - Server DLL details
- [common/README.md](common/README.md) - Shared code details

## Troubleshooting

### Build Errors
- Ensure Half-Life SDK is properly configured
- Check include paths in project settings
- Verify all dependencies are available

### Runtime Errors
- Check console output for error messages
- Verify all assets are in correct directories
- Test with debug build for detailed information

### Rendering Issues
- Verify OpenGL driver compatibility
- Check shader compilation logs
- Test with different graphics settings
