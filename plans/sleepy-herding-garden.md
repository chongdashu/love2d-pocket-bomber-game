# Pocket Bomber Implementation Plan

## Overview
Implement a Bomberman-style grid action game using LÖVE 11.5 that works on desktop (keyboard) and iOS (touch). The implementation follows the GDD and TDD documents.

## Project Structure
```
pocket-bomber/
├── conf.lua                 # LÖVE configuration
├── main.lua                 # Entry point
├── src/
│   ├── globals.lua          # Constants and shared state
│   ├── colors.lua           # GDD color palette
│   ├── utils.lua            # Math helpers, serialization
│   ├── camera.lua           # 960x540 viewport with scaling
│   ├── save.lua             # High score persistence
│   ├── input.lua            # Keyboard + touch abstraction
│   ├── touch_controls.lua   # Virtual joystick & buttons
│   ├── state_machine.lua    # Game state management
│   ├── grid.lua             # Tile grid (13x9)
│   ├── level_data.lua       # 5 handcrafted levels
│   ├── level.lua            # Level management
│   ├── player.lua           # Player entity with animation
│   ├── enemy.lua            # Enemy AI
│   ├── bomb.lua             # Bomb with fuse timing
│   ├── explosion.lua        # Cross propagation, damage timing
│   ├── particle.lua         # Visual effects system
│   ├── ui.lua               # HUD, menus, banners
│   └── states/
│       ├── menu.lua
│       ├── playing.lua
│       ├── paused.lua
│       └── gameover.lua
```

## Implementation Phases

### Phase 1: Foundation Files
1. **conf.lua** - Window config, identity, module toggles
2. **src/globals.lua** - Game constants (tile size, speeds, timers)
3. **src/colors.lua** - Hex to RGB conversion for all GDD colors
4. **src/camera.lua** - Logical 960x540 resolution with letterboxing
5. **src/utils.lua** - Serialization, math helpers
6. **src/save.lua** - High score file I/O

### Phase 2: Input System
7. **src/input.lua** - Unified keyboard/touch input
8. **src/touch_controls.lua** - Virtual joystick (left), bomb/pause buttons (right)

### Phase 3: Core Game Systems
9. **src/state_machine.lua** - State switching with enter/exit callbacks
10. **src/grid.lua** - Tile grid with collision
11. **src/level_data.lua** - 5 level definitions with enemy spawns
12. **src/level.lua** - Level loading and management

### Phase 4: Entities
13. **src/player.lua** - Movement, cornering assist, bomb pass rule, animations
14. **src/enemy.lua** - Roam AI, bomb avoidance, wobble animation
15. **src/bomb.lua** - Fuse timing with accelerating blink
16. **src/explosion.lua** - Cross propagation, damage timing, near-miss
17. **src/particle.lua** - Floating text, debris effects

### Phase 5: Game States
18. **src/states/menu.lua** - Title, play button, controls, high score
19. **src/states/playing.lua** - Game loop, entity updates, level progression
20. **src/states/paused.lua** - Dim overlay, resume/restart
21. **src/states/gameover.lua** - Death sequence, final score, retry

### Phase 6: UI and Polish
22. **src/ui.lua** - HUD, banners, buttons
23. **main.lua** - Love callbacks, initialization

### Phase 7: Testing & iOS Prep
24. Test all 5 levels
25. Test touch controls
26. Create iOS build script

## Key Technical Requirements
- 60 FPS target with dt-based movement
- Shapes-only rendering (no external assets)
- Keyboard (WASD/Arrows + Space) + Touch (joystick + buttons)
- Persistent high score via love.filesystem
- Grace window (0.12s) for explosions
- Near-miss detection (0.20s before damage)

## Verification Steps
1. Run with `love .` - game starts to menu
2. Press Space/Enter or click PLAY - enters level 1
3. Move with WASD/Arrows - player moves cardinally
4. Press Space - bomb placed, fuse blinks accelerating
5. Explosion destroys blocks and enemies
6. Clear all enemies - "LEVEL CLEAR" banner, advances to next level
7. Die - death sequence, game over screen
8. High score persists between sessions
9. On iOS: touch controls visible, joystick moves player, bomb button works
