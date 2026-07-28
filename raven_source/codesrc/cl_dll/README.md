# Client DLL (cl_dll/)

This directory contains the client-side DLL code for the Raven mod. The client DLL handles all rendering, input processing, HUD, and client-side game logic.

## Directory Structure

```
cl_dll/
├── hl/                  # Half-Life specific client code
├── StudioModelRenderer.cpp/h    # Custom studio model renderer
├── GameStudioModelRenderer.cpp/h
├── aliasrenderer.cpp/h          # Quake 1 model renderer
├── blackhole.cpp/h              # Black hole shader effect
├── weather.cpp/h                # Weather system
├── fog.cpp/h                    # Fog system
├── svd_render.cpp/h             # Stencil shadow rendering
├── svdformat.cpp/h              # Shadow data format
├── elightlist.cpp/h             # Per-vertex lighting
├── hud.cpp/h                    # Main HUD implementation
├── view.cpp                     # View rendering
├── input.cpp                    # Input handling
├── entity.cpp                   # Entity rendering
├── ev_hldm.cpp/h                # Client-side events
├── ammo.cpp/h                   # Ammo display
├── health.cpp/h                 # Health display
├── vgui_*.cpp/h                 # VGUI interface components
├── cdll_int.cpp                 # DLL entry point
└── cl_dll.vcxproj               # Visual Studio project
```

## Core Systems

### Rendering Pipeline

#### Studio Model Renderer
- **Files:** `StudioModelRenderer.cpp/h`, `GameStudioModelRenderer.cpp/h`
- Custom implementation of Half-Life's studio model rendering
- Integrates with Half-Life's animation system
- Supports custom rendering effects

#### Quake 1 Model Renderer
- **Files:** `aliasrenderer.cpp/h`
- Loads and renders Quake 1 MDL models
- Handles palette conversion
- Integrates with Half-Life's coordinate system
- Uses custom animation system

#### Stencil Shadows
- **Files:** `svd_render.cpp/h`, `svdformat.cpp/h`
- Renders stencil shadows for models
- Loads optimized shadow data (.svd files)
- Based on BUzer's implementation

### Visual Effects

#### Black Hole Effect
- **Files:** `blackhole.cpp/h`
- ARB shader-based black hole rendering
- Affects particles and temporary entities
- Used by displacer weapon
- Includes vertex and fragment shaders

#### Weather System
- **Files:** `weather.cpp/h`
- Snow particle rendering
- Client-side only
- Configurable through `env_weather` entity

#### Fog System
- **Files:** `fog.cpp/h`
- Volumetric fog rendering
- Controlled by `env_fog` entity
- Distance-based fog calculation

#### Per-Vertex Lighting
- **Files:** `elightlist.cpp/h`
- Custom per-vertex light implementation
- Controlled by `env_elight` entity
- Optimized for model rendering

### HUD System

#### Main HUD
- **File:** `hud.cpp/h`
- Central HUD management
- Coordinates all HUD elements
- Handles screen space calculations

#### Health Display
- **Files:** `health.cpp/h`
- Health bar rendering
- Damage indicators
- Health pickup feedback

#### Ammo Display
- **Files:** `ammo.cpp/h`, `ammohistory.cpp/h`
- Current ammo display
- Ammo history
- Weapon switching indicators

#### Status Icons
- **File:** `status_icons.cpp`
- Status condition icons
- Poison, radiation, etc.

### Input System

#### Input Handling
- **Files:** `input.cpp`, `inputw32.cpp`
- Keyboard and mouse input
- Movement commands
- Action handling

#### Camera
- **Files:** `in_camera.cpp`, `modelcamera.cpp/h`
- Camera control
- Model-attached cameras
- Cinematic sequences

### Event System

#### Client Events
- **File:** `ev_hldm.cpp/h`
- Client-side event handling
- Weapon effects
- Impact effects
- Muzzle flashes

### VGUI Interface

#### VGUI Components
- **Files:** `vgi_*.cpp/h`
- Score panel
- Team menu
- Spectator panel
- Server browser
- MOTD window
- Custom objects

## Key Classes

### CBlackHole
Manages black hole effects with ARB shaders.

### CAliasRenderer
Handles Quake 1 model loading and rendering.

### CStudioModelRenderer
Custom studio model rendering implementation.

### CHud
Main HUD class managing all HUD elements.

### CView
Handles view rendering and camera calculations.

## Integration Points

### Engine Interface
- `cdll_int.cpp` - DLL entry point
- Engine callbacks and exports
- Initialization and shutdown

### Network Messages
- `parsemsg.cpp/h` - Message parsing
- `hud_msg.cpp` - HUD messages
- Server-to-client communication

### Shared Code
- Uses `common/` for shared structures
- `alias_shared.h` for Quake model data
- `pm_shared/` for movement prediction

## Development Notes

### Adding New HUD Elements
1. Create new class in `hud_*.cpp`
2. Add to `CHud` in `hud.cpp`
3. Implement `Draw()` and `Init()`
4. Register in `MsgFunc_*` for network updates

### Adding New Visual Effects
1. Create effect class (e.g., `myeffect.cpp/h`)
2. Add rendering in `view.cpp` or appropriate renderer
3. Handle cleanup in shutdown
4. Add network message if needed

### Modifying Rendering
- Studio models: Edit `StudioModelRenderer.cpp`
- Quake models: Edit `aliasrenderer.cpp`
- Shadows: Edit `svd_render.cpp`
- Lighting: Edit `elightlist.cpp`

### VGUI Customization
- Edit `vgi_TeamFortressViewport.cpp` for main UI
- Add custom panels in `vgi_CustomObjects.cpp`
- Modify schemes in `vgi_SchemeManager.cpp`

## Performance Considerations

### Rendering Optimization
- Batch similar draw calls
- Minimize state changes
- Use optimized shadow data
- Cache frequently used resources

### Memory Management
- Clean up textures on shutdown
- Release shader programs
- Free model data on unload

## Dependencies

### External
- OpenGL
- Windows API (platform-specific)
- VGUI library

### Internal
- `common/` - Shared structures
- `game_shared/` - Shared game logic
- `pm_shared/` - Movement code

## Testing

### Visual Testing
- Verify model rendering
- Check effects (black hole, weather, fog)
- Test HUD elements
- Validate shadow rendering

### Performance Testing
- Profile rendering code
- Check frame rates
- Monitor memory usage
- Test with many entities

### Compatibility Testing
- Test with different OpenGL versions
- Verify on different hardware
- Check shader compilation
