# Server DLL (dlls/)

This directory contains the server-side DLL code for the Raven mod. The server DLL handles all game logic, AI, physics, weapons, and entity behavior.

## Directory Structure

```
dlls/
├── wpn_shared/           # Shared weapon code
├── cbase.cpp/h           # Base entity classes
├── player.cpp/h          # Player implementation
├── monsters.cpp/h        # Monster base classes
├── weapons.cpp/h         # Weapon base classes
├── combat.cpp            # Combat system
├── AI_BaseNPC_Schedule.cpp # AI scheduling
├── schedule.cpp/h        # Schedule system
├── nodes.cpp/h           # AI node graph
├── gamerules.cpp/h       # Game rules
├── effects.cpp/h         # Effects system
├── triggers.cpp          # Trigger entities
├── doors.cpp             # Door entities
├── plats.cpp             # Platform entities
├── func_break.cpp/h      # Breakable objects
├── quakemonster.cpp/h    # Quake monster base class
├── quakesoldier.cpp      # Quake soldier
├── quakeshambler.cpp     # Quake shambler
├── quakedog.cpp          # Quake dog
├── deagle.cpp            # Desert Eagle
├── displacer.cpp         # Displacer weapon
├── m40a1.cpp             # Sniper rifle
├── nailgun.cpp           # Nailgun
├── saw.cpp               # M249 SAW
├── scopedrifle.cpp       - Scoped rifle
├── fgrunt.cpp            - Opposing Force grunt
├── hl.vcxproj            # Visual Studio project
└── Makefile              # Linux build file
```

## Core Systems

### Entity System

#### Base Classes
- **Files:** `cbase.cpp/h`
- `CBaseEntity` - All entities inherit from this
- `CBaseDelay` - Delayed actions
- `CBaseToggle` - Toggleable entities
- `CBaseMonster` - Monster base class
- `CBasePlayer` - Player class

#### Entity Types
- **Monsters:** AI-controlled enemies
- **Weapons:** Player weapons
- **Items:** Pickups and powerups
- **Triggers:** Area triggers
- **Doors:** Interactive doors
- **Platforms:** Moving platforms
- **Breakables:** Destructible objects

### AI System

#### AI Scheduling
- **Files:** `AI_BaseNPC_Schedule.cpp`, `schedule.cpp/h`
- Task-based AI system
- Condition evaluation
- Schedule selection
- Task execution

#### Node Graph
- **Files:** `nodes.cpp/h`
- AI navigation nodes
- Pathfinding
- Visibility checks
- Node graph compilation

#### Monster AI
- **Files:** `monsters.cpp/h`, `defaultai.cpp/h`
- Base monster behavior
- Combat AI
- Movement AI
- Reaction system

### Weapon System

#### Base Weapons
- **Files:** `weapons.cpp/h`
- `CBasePlayerWeapon` - Weapon base class
- `CBasePlayerItem` - Item base class
- Weapon prediction
- Ammo management

#### Custom Weapons
- **deagle.cpp** - Desert Eagle (Opposing Force remake)
- **displacer.cpp** - Displacer with black hole effect
- **m40a1.cpp** - M40A1 sniper rifle
- **nailgun.cpp** - Nailgun (Quake-style)
- **saw.cpp** - M249 SAW machine gun
- **scopedrifle.cpp** - Scoped sniper rifle
- **q1shotgun.cpp** - Quake 1 shotgun

#### Quake Weapons
- **q1shotgun.cpp** - Quake 1 shotgun implementation
- Uses Quake model and behavior

### Monster System

#### Base Monster
- **Files:** `monsters.cpp/h`, `basemonster.h`
- `CBaseMonster` - All monsters inherit from this
- `CSquadMonster` - Squad-based monsters
- `CTalkMonster` - Conversational monsters
- `CFlyingMonster` - Flying monsters

#### Quake Monsters
- **quakemonster.cpp/h** - Base class for Quake monsters
- **quakesoldier.cpp** - Quake soldier (Grunt)
- **quakeshambler.cpp** - Quake shambler
- **quakedog.cpp** - Quake dog

#### Half-Life Monsters
- **agrunt.cpp** - Alien Grunt
- **hgrunt.cpp** - Human Grunt
- **fgrunt.cpp** - Opposing Force grunt
- **barney.cpp** - Security guard
- **scientist.cpp** - Scientist
- And many more...

### Game Rules

#### Multiplayer
- **Files:** `multiplay_gamerules.cpp`, `teamplay_gamerules.cpp/h`
- Deathmatch rules
- Teamplay rules
- Scoring system
- Spawn management

#### Single Player
- **File:** `singleplay_gamerules.cpp`
- Single-player rules
- Save/load integration
- Difficulty scaling

### Physics and Movement

#### Player Movement
- **Files:** `player.cpp/h`
- Player physics
- Movement prediction
- Collision detection
- Use of `pm_shared/` for shared movement code

#### General Physics
- **Files:** `util.cpp/h`, `vector.h`
- Vector math
- Collision detection
- Trace functions
- Physics utilities

### Effects System

#### Effects
- **Files:** `effects.cpp/h`
- Particle effects
- Light effects
- Sound effects
- Visual feedback

### Triggers and Interactables

#### Triggers
- **File:** `triggers.cpp`
- `trigger_once`, `trigger_multiple`
- `trigger_hurt`, `trigger_push`
- `trigger_changelevel`

#### Doors and Platforms
- **Files:** `doors.cpp`, `plats.cpp`
- Rotating doors
- Sliding doors
- Platforms and elevators
- Trains and track trains

#### Breakables
- **Files:** `func_break.cpp/h`
- Destructible brushes
- Breakable models
- Debris generation

## Key Classes

### CQuakeMonster
Base class for Quake 1 monsters:
- Bridges Half-Life AI with Quake models
- Handles Quake animation system
- Integrates with Half-Life schedule system

### CBasePlayer
Player implementation:
- Movement and physics
- Weapon management
- Health and damage
- Input handling

### CBaseMonster
Monster base class:
- AI behavior
- Combat system
- Movement
- Animation

### CBasePlayerWeapon
Weapon base class:
- Firing logic
- Reload system
- Ammo management
- Client-side prediction

## New Entities

### Environment Entities
- `env_weather` - Weather control (snow)
- `env_fog` - Fog control
- `env_elight` - Per-vertex lighting
- `env_model` - Model display
- `env_q1model` - Quake model display

### Model-Based Entities
- `env_modeltrain` - Model-based train
- `env_modeltracktrain` - Model-based track train
- `env_modelcamera` - Camera attached to model
- `env_setsequence` - Sequence control
- `env_sync` - Entity synchronization

### Quake Entities
- `monster_q1soldier` - Quake soldier
- `monster_q1shambler` - Quake shambler
- `monster_q1dog` - Quake dog
- `weapon_q1shotgun` - Quake shotgun

## Development Notes

### Adding a New Weapon
1. Create `myweapon.cpp` in `dlls/`
2. Inherit from `CBasePlayerWeapon`
3. Implement `Precache()`, `GetItemInfo()`, `PrimaryAttack()`
4. Add client events in `cl_dll/ev_hldm.cpp`
5. Add to weapon list in `weapons.cpp`

### Adding a New Monster
1. Create `mymonster.cpp` in `dlls/`
2. Inherit from `CBaseMonster` or `CQuakeMonster`
3. Implement AI schedules and tasks
4. Add animations and sounds
5. Add to FGD file

### Adding a New Entity
1. Create entity class in appropriate file
2. Implement `Spawn()`, `Think()`, `Use()`
3. Add keyvalue handling
4. Update FGD file
5. Add client-side rendering if needed

### Modifying AI
1. Edit `schedule.cpp` for schedules
2. Edit `AI_BaseNPC_Schedule.cpp` for tasks
3. Add conditions in `monsters.cpp`
4. Test with various scenarios

## Integration Points

### Engine Interface
- `game.cpp` - Game initialization
- `h_export.cpp` - DLL exports
- Engine callbacks and functions

### Client Communication
- `client.cpp/h` - Client management
- Network message sending
- Entity state updates

### Shared Code
- Uses `common/` for shared structures
- `pm_shared/` for movement
- `game_shared/` for shared game logic

## Performance Considerations

### AI Optimization
- Limit AI think frequency
- Use efficient pathfinding
- Optimize node graph
- Batch AI updates

### Network Optimization
- Minimize network traffic
- Use delta compression
- Optimize entity updates
- Prioritize important entities

## Dependencies

### External
- Half-Life SDK
- Standard C++ library

### Internal
- `common/` - Shared structures
- `pm_shared/` - Movement code
- `game_shared/` - Shared game logic

## Testing

### AI Testing
- Test monster behavior
- Verify pathfinding
- Check combat logic
- Test squad behavior

### Weapon Testing
- Verify weapon mechanics
- Check damage values
- Test ammo system
- Validate client prediction

### Entity Testing
- Test new entities
- Verify triggers
- Check physics
- Test interactions

### Performance Testing
- Monitor server CPU
- Check memory usage
- Test with many entities
- Profile AI performance
