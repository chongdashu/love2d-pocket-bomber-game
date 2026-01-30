<img src="docs/preview.gif" alt="Pocket Bomber gameplay" width="480">

# Pocket Bomber — Love2D Bomberman for Desktop & iOS

This repo is the companion project for the YouTube build:
**"How to Vibe Code iOS Games with Claude Code"** ([watch on YouTube](https://www.youtube.com/watch?v=B8cRapWSGeI))

It includes:
- A complete Bomberman-style action game built with **LÖVE (Love2D) 11.5** in Lua — shapes-only visuals, no external sprites.
- 5 handcrafted levels with 3 enemy types, bomb/explosion mechanics, and a high-score system.
- Touch controls (virtual joystick + action buttons) for iOS deployment.
- The **Agent Skills** used in the video (Claude Code for Love2D game dev & iOS builds).

## Want more?

If you want the all-in-one workflow kit I use across **Claude Code, Codex CLI, and Cursor**—including ready-to-run agents/skills/rules and full source from my YouTube builds—check out [BuilderPack.ai](https://www.builderpack.ai/?utm_campaign=claude_20&utm_source=github&utm_medium=readme).

---

## Running the Game

Requires [LÖVE 11.5](https://love2d.org/) installed.

```bash
love .
```

No build step, no external dependencies — runs directly from source.

## Project Structure

```
main.lua              # LÖVE callbacks, game loop
conf.lua              # LÖVE configuration
src/
  state_machine.lua   # Menu → Playing → Paused → Game Over
  camera.lua          # Logical 960×540 viewport scaling
  grid.lua            # 13×9 tile grid (empty, permanent wall, breakable wall)
  player.lua          # Movement, bomb placement, death animation
  enemy.lua           # Basic / Fast / Tank AI with roaming behavior
  bomb.lua            # 2s fuse, accelerating blink
  explosion.lua       # Cross-shaped propagation, grace window
  particle.lua        # Score popups, debris effects
  level_data.lua      # 5 handcrafted level definitions
  level.lua           # Level loading & progression
  touch_controls.lua  # Virtual joystick & buttons for mobile
  input.lua           # Keyboard input abstraction
  save.lua            # High-score persistence
  colors.lua          # Hex → LÖVE RGB palette
  globals.lua         # Shared state & constants
  utils.lua           # Grid ↔ world coordinate helpers
  ui.lua              # HUD rendering
docs/
  gdd.md              # Game Design Document
  tdd.md              # Technical Design Document
```

## License

MIT
