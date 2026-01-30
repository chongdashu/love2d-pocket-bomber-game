# Pocket Bomber Demo - Technical Design Document

## 1. Overview

This document provides the technical implementation plan for **Pocket Bomber Demo**, a Bomberman-style grid action game built with LÖVE 11.5. The game targets both desktop (keyboard) and mobile iOS (touch) platforms with a single codebase.

**Key Technical Goals:**
- Single codebase supporting desktop (keyboard) and iOS (touch)
- Shapes-only rendering (no external assets)
- Deterministic 960×540 logical resolution with letterboxing
- 60 FPS target with consistent dt-based movement
- Clean state machine architecture

---

## 2. Project Structure

```
pocket-bomber/
├── main.lua                 # Entry point, love callbacks
├── conf.lua                 # LÖVE configuration
├── src/
│   ├── globals.lua          # Shared state, constants
│   ├── utils.lua            # Math helpers, serialization
│   ├── colors.lua           # GDD color palette definitions
│   ├── state_machine.lua    # Game state management
│   ├── camera.lua           # Viewport/scaling for 960×540
│   ├── input.lua            # Keyboard + touch input abstraction
│   ├── touch_controls.lua   # Virtual joystick & buttons (mobile)
│   ├── grid.lua             # Tile grid, collision map
│   ├── level_data.lua       # 5 handcrafted level definitions
│   ├── level.lua            # Level loading, tile management
│   ├── player.lua           # Player entity + animation
│   ├── enemy.lua            # Enemy entity + AI
│   ├── bomb.lua             # Bomb entity + fuse timing
│   ├── explosion.lua        # Explosion propagation + damage
│   ├── particle.lua         # Visual effects system
│   ├── ui.lua               # HUD, menus, banners
│   └── save.lua             # High score persistence
└── docs/
    ├── gdd.md               # Game Design Document
    └── tdd.md               # This document
```

---

## 3. Core Architecture

### 3.1 Game Loop Flow

```
love.load()
    └── Initialize: camera, input, state machine, load high score

love.update(dt)
    └── State Machine
        ├── Menu: update menu UI animations
        ├── Playing: update player, enemies, bombs, explosions, particles
        ├── Paused: (freeze - no updates)
        └── GameOver: update death sequence timer

love.draw()
    └── Push camera transform
        └── State Machine draw
            ├── Draw background gradient
            ├── Draw grid/tiles
            ├── Draw entities (bombs, explosions, enemies, player)
            ├── Draw particles
            └── Draw UI (HUD, menus, touch controls)
        Pop camera transform
        └── Draw letterbox bars (if needed)
```

### 3.2 State Machine Implementation

```lua
-- src/state_machine.lua
local StateMachine = {
    states = {},
    current = nil,
    transitioning = false
}

function StateMachine:add(name, state)
    self.states[name] = state
    state._name = name
end

function StateMachine:switch(name, params)
    if self.current and self.states[self.current].exit then
        self.states[self.current]:exit()
    end
    self.current = name
    if self.states[name].enter then
        self.states[name]:enter(params)
    end
end

function StateMachine:update(dt)
    if self.current and self.states[self.current].update then
        self.states[self.current]:update(dt)
    end
end

function StateMachine:draw()
    if self.current and self.states[self.current].draw then
        self.states[self.current]:draw()
    end
end

-- Input delegation
function StateMachine:keypressed(key)
    local state = self.states[self.current]
    if state and state.keypressed then state:keypressed(key) end
end

function StateMachine:touchpressed(id, x, y)
    local state = self.states[self.current]
    if state and state.touchpressed then state:touchpressed(id, x, y) end
end

return StateMachine
```

### 3.3 Game States

| State | Responsibilities |
|-------|------------------|
| `menu` | Title, PLAY button, controls display, high score |
| `playing` | Active gameplay, level management, pause handling |
| `paused` | Dim overlay, resume/restart buttons, frozen gameplay |
| `gameover` | Death sequence, final score, retry/menu buttons |
| `level_transition` | "LEVEL CLEAR" banner, celebration, next level load |

---

## 4. Rendering & Viewport

### 4.1 Camera/Scaling System

Logical resolution: **960×540** (16:9)

```lua
-- src/camera.lua
local Camera = {
    LOGICAL_W = 960,
    LOGICAL_H = 540,
    scale = 1,
    offsetX = 0,
    offsetY = 0
}

function Camera:setup()
    local windowW, windowH = love.graphics.getDimensions()
    local scaleX = windowW / self.LOGICAL_W
    local scaleY = windowH / self.LOGICAL_H
    self.scale = math.min(scaleX, scaleY)
    self.offsetX = (windowW - self.LOGICAL_W * self.scale) / 2
    self.offsetY = (windowH - self.LOGICAL_H * self.scale) / 2
end

function Camera:toScreen(logicalX, logicalY)
    return logicalX * self.scale + self.offsetX,
           logicalY * self.scale + self.offsetY
end

function Camera:toLogical(screenX, screenY)
    return (screenX - self.offsetX) / self.scale,
           (screenY - self.offsetY) / self.scale
end

function Camera:apply()
    love.graphics.push()
    love.graphics.translate(self.offsetX, self.offsetY)
    love.graphics.scale(self.scale, self.scale)
end

function Camera:remove()
    love.graphics.pop()
end

-- Draw black letterbox bars
function Camera:drawLetterbox()
    local w, h = love.graphics.getDimensions()
    love.graphics.setColor(0, 0, 0, 1)
    -- Top/bottom or left/right bars depending on aspect ratio
    if self.offsetY > 0 then
        love.graphics.rectangle("fill", 0, 0, w, self.offsetY)
        love.graphics.rectangle("fill", 0, h - self.offsetY, w, self.offsetY)
    elseif self.offsetX > 0 then
        love.graphics.rectangle("fill", 0, 0, self.offsetX, h)
        love.graphics.rectangle("fill", w - self.offsetX, 0, self.offsetX, h)
    end
end

return Camera
```

### 4.2 Grid Layout

- **Tile size**: 48×48 px
- **Grid dimensions**: 13 columns × 9 rows
- **Grid pixel size**: 624×432 px
- **Grid position**: Centered horizontally, below 60px UI bar

```lua
-- Grid positioning calculations
GRID_COLS = 13
GRID_ROWS = 9
TILE_SIZE = 48
GRID_W = GRID_COLS * TILE_SIZE  -- 624
GRID_H = GRID_ROWS * TILE_SIZE  -- 432
UI_BAR_H = 60
TOUCH_ZONE_H = 120

-- Centered position
GRID_X = (960 - GRID_W) / 2  -- 168
GRID_Y = UI_BAR_H + 12       -- 72 (12px padding below UI bar)
```

---

## 5. Input System

### 5.1 Input Abstraction Layer

```lua
-- src/input.lua
local Input = {
    -- Movement: -1, 0, or 1 for each axis
    moveX = 0,
    moveY = 0,
    -- Actions
    bombPressed = false,    -- One-shot
    pausePressed = false,   -- One-shot
    -- Touch reference
    touchControls = nil
}

function Input:init()
    -- Initialize touch controls on mobile
    local os = love.system.getOS()
    if os == "iOS" or os == "Android" then
        local TouchControls = require("src.touch_controls")
        self.touchControls = TouchControls:new()
    end
end

function Input:update()
    -- Reset one-shot flags
    self.bombPressed = false
    self.pausePressed = false

    -- Keyboard input (always active)
    self.moveX = 0
    self.moveY = 0
    if love.keyboard.isDown("left", "a") then self.moveX = -1 end
    if love.keyboard.isDown("right", "d") then self.moveX = 1 end
    if love.keyboard.isDown("up", "w") then self.moveY = -1 end
    if love.keyboard.isDown("down", "s") then self.moveY = 1 end

    -- Touch overrides keyboard if active
    if self.touchControls then
        local tx, ty = self.touchControls:getMovement()
        -- Only override if touch has significant input
        if math.abs(tx) > 0.1 or math.abs(ty) > 0.1 then
            self.moveX = tx
            self.moveY = ty
        end
        if self.touchControls.bombPressed then
            self.bombPressed = true
            self.touchControls.bombPressed = false  -- Clear one-shot
        end
    end
end

function Input:keypressed(key)
    if key == "space" or key == "return" then
        self.bombPressed = true
    end
    if key == "p" or key == "escape" then
        self.pausePressed = true
    end
end

function Input:touchpressed(id, x, y)
    if self.touchControls then
        self.touchControls:touchpressed(id, x, y)
    end
end

function Input:touchmoved(id, x, y)
    if self.touchControls then
        self.touchControls:touchmoved(id, x, y)
    end
end

function Input:touchreleased(id, x, y)
    if self.touchControls then
        self.touchControls:touchreleased(id, x, y)
    end
end

function Input:drawTouchControls()
    if self.touchControls then
        self.touchControls:draw()
    end
end

return Input
```

### 5.2 Touch Controls Module

Per GDD Section 3, touch zones:
- **Left side**: Virtual joystick (bottom-left quadrant, centered ~160, 440)
- **Right side**: Action buttons (bottom-right quadrant)

```lua
-- src/touch_controls.lua
local TouchControls = {}
TouchControls.__index = TouchControls

function TouchControls:new()
    local self = setmetatable({}, TouchControls)

    -- Joystick config
    self.joystick = {
        active = false,
        touchId = nil,
        baseX = 160,
        baseY = 440,
        knobX = 160,
        knobY = 440,
        radius = 50,
        knobRadius = 22,
        deadzone = 0.15,
        fadeIn = 0  -- Animation timer
    }

    -- Buttons config
    self.bombButton = {
        x = 800,
        y = 440,
        radius = 45,
        active = false,
        touchId = nil,
        label = "BOMB"
    }

    self.pauseButton = {
        x = 880,
        y = 80,
        radius = 30,
        active = false,
        touchId = nil,
        label = "||"
    }

    -- Output
    self.moveX = 0
    self.moveY = 0
    self.bombPressed = false

    return self
end

function TouchControls:update(dt)
    -- Fade in animation
    if self.joystick.active and self.joystick.fadeIn < 1 then
        self.joystick.fadeIn = math.min(1, self.joystick.fadeIn + dt / 0.05)
    elseif not self.joystick.active then
        self.joystick.fadeIn = 0
    end
end

function TouchControls:getMovement()
    return self.moveX, self.moveY
end

function TouchControls:touchpressed(id, x, y)
    local logicalX, logicalY = Camera:toLogical(x, y)

    -- Check bomb button (with 1.2x touch radius for forgiveness)
    local bb = self.bombButton
    if self:pointInCircle(logicalX, logicalY, bb.x, bb.y, bb.radius * 1.2) then
        bb.active = true
        bb.touchId = id
        self.bombPressed = true
        return
    end

    -- Check pause button
    local pb = self.pauseButton
    if self:pointInCircle(logicalX, logicalY, pb.x, pb.y, pb.radius * 1.2) then
        pb.active = true
        pb.touchId = id
        -- Pause handled by state machine
        return
    end

    -- Check joystick zone (left half, bottom area)
    if logicalX < 480 and logicalY > 300 then
        local js = self.joystick
        js.active = true
        js.touchId = id
        js.baseX = logicalX
        js.baseY = logicalY
        js.knobX = logicalX
        js.knobY = logicalY
    end
end

function TouchControls:touchmoved(id, x, y)
    local logicalX, logicalY = Camera:toLogical(x, y)
    local js = self.joystick

    if js.active and js.touchId == id then
        local dx = logicalX - js.baseX
        local dy = logicalY - js.baseY
        local dist = math.sqrt(dx * dx + dy * dy)

        -- Clamp knob to radius
        if dist > js.radius then
            dx = dx / dist * js.radius
            dy = dy / dist * js.radius
            dist = js.radius
        end

        js.knobX = js.baseX + dx
        js.knobY = js.baseY + dy

        -- Normalize with deadzone
        local normalized = dist / js.radius
        if normalized < js.deadzone then
            self.moveX = 0
            self.moveY = 0
        else
            local scale = (normalized - js.deadzone) / (1 - js.deadzone)
            -- Snap to cardinal for grid movement
            if math.abs(dx) > math.abs(dy) then
                self.moveX = (dx > 0 and 1 or -1) * scale
                self.moveY = 0
            else
                self.moveX = 0
                self.moveY = (dy > 0 and 1 or -1) * scale
            end
        end
    end
end

function TouchControls:touchreleased(id, x, y)
    local js = self.joystick
    if js.touchId == id then
        js.active = false
        js.touchId = nil
        self.moveX = 0
        self.moveY = 0
    end

    if self.bombButton.touchId == id then
        self.bombButton.active = false
        self.bombButton.touchId = nil
    end

    if self.pauseButton.touchId == id then
        self.pauseButton.active = false
        self.pauseButton.touchId = nil
    end
end

function TouchControls:pointInCircle(px, py, cx, cy, r)
    local dx = px - cx
    local dy = py - cy
    return (dx * dx + dy * dy) <= (r * r)
end

function TouchControls:draw()
    local js = self.joystick

    -- Draw joystick
    if js.active then
        local alpha = js.fadeIn

        -- Base
        love.graphics.setColor(1, 1, 1, 0.25 * alpha)
        love.graphics.circle("fill", js.baseX, js.baseY, js.radius)
        love.graphics.setColor(1, 1, 1, 0.4 * alpha)
        love.graphics.circle("line", js.baseX, js.baseY, js.radius)

        -- Knob
        love.graphics.setColor(0.24, 0.82, 1, 0.7 * alpha)
        love.graphics.circle("fill", js.knobX, js.knobY, js.knobRadius)
        love.graphics.setColor(1, 1, 1, 0.5 * alpha)
        love.graphics.circle("line", js.knobX, js.knobY, js.knobRadius)
    end

    -- Draw bomb button
    local bb = self.bombButton
    if bb.active then
        love.graphics.setColor(0.1, 0.1, 0.1, 0.9)
    else
        love.graphics.setColor(0.1, 0.1, 0.1, 0.6)
    end
    love.graphics.circle("fill", bb.x, bb.y, bb.radius)
    love.graphics.setColor(1, 1, 1, 0.7)
    love.graphics.circle("line", bb.x, bb.y, bb.radius)

    -- Bomb label
    love.graphics.setColor(1, 1, 1, 0.9)
    local font = love.graphics.getFont()
    local textW = font:getWidth(bb.label)
    love.graphics.print(bb.label, bb.x - textW/2, bb.y - font:getHeight()/2)

    -- Draw pause button
    local pb = self.pauseButton
    if pb.active then
        love.graphics.setColor(0.3, 0.3, 0.3, 0.9)
    else
        love.graphics.setColor(0.3, 0.3, 0.3, 0.6)
    end
    love.graphics.circle("fill", pb.x, pb.y, pb.radius)
    love.graphics.setColor(1, 1, 1, 0.7)
    love.graphics.circle("line", pb.x, pb.y, pb.radius)
    local ptextW = font:getWidth(pb.label)
    love.graphics.print(pb.label, pb.x - ptextW/2, pb.y - font:getHeight()/2)

    love.graphics.setColor(1, 1, 1, 1)
end

return TouchControls
```

---

## 6. Entity Systems

### 6.1 Player Implementation

```lua
-- src/player.lua
local Player = {}
Player.__index = Player

-- Constants from GDD
Player.SIZE = 36
Player.SPEED = 180
Player.COLLISION_RADIUS = 14
Player.TILE_SIZE = 48

function Player:new(gridX, gridY)
    local self = setmetatable({}, Player)

    -- Position (pixel coordinates, centered on tile)
    self.x = gridX * self.TILE_SIZE + self.TILE_SIZE / 2
    self.y = gridY * self.TILE_SIZE + self.TILE_SIZE / 2

    -- Movement
    self.vx = 0
    self.vy = 0
    self.facingX = 0
    self.facingY = 1

    -- State
    self.isMoving = false
    self.isDead = false

    -- Animation timers
    self.idleTimer = 0
    self.walkTimer = 0
    self.placeBombTimer = 0
    self.bumpTimer = 0
    self.bumpDirX = 0
    self.bumpDirY = 0
    self.outlineFlash = 0

    -- Bomb pass rule tracking
    self.currentBombTile = nil  -- Tile player just placed bomb on

    return self
end

function Player:update(dt, input, grid, bombs)
    if self.isDead then return end

    self.idleTimer = self.idleTimer + dt
    self.walkTimer = self.walkTimer + dt
    self.placeBombTimer = math.max(0, self.placeBombTimer - dt)
    self.bumpTimer = math.max(0, self.bumpTimer - dt)
    self.outlineFlash = math.max(0, self.outlineFlash - dt)

    -- Handle movement with cornering assist and turn buffering
    self:handleMovement(dt, input, grid, bombs)

    -- Place bomb
    if input.bombPressed then
        self:tryPlaceBomb(grid, bombs)
    end
end

function Player:handleMovement(dt, input, grid, bombs)
    -- Determine desired direction from input
    local dx, dy = 0, 0

    -- Cardinal-only: prioritize the dominant axis
    if math.abs(input.moveX) > math.abs(input.moveY) then
        dx = input.moveX > 0.1 and 1 or (input.moveX < -0.1 and -1 or 0)
    else
        dy = input.moveY > 0.1 and 1 or (input.moveY < -0.1 and -1 or 0)
    end

    if dx ~= 0 or dy ~= 0 then
        self.facingX = dx ~= 0 and dx or self.facingX
        self.facingY = dy ~= 0 and dy or self.facingY
        self.isMoving = true
    else
        self.isMoving = false
    end

    -- Calculate target velocity
    local targetVx = dx * self.SPEED
    local targetVy = dy * self.SPEED

    -- Apply cornering assist (lane magnet)
    local tileCenterX = math.floor(self.x / self.TILE_SIZE) * self.TILE_SIZE + self.TILE_SIZE / 2
    local tileCenterY = math.floor(self.y / self.TILE_SIZE) * self.TILE_SIZE + self.TILE_SIZE / 2

    if dx ~= 0 then  -- Moving horizontally
        local distFromCenterY = self.y - tileCenterY
        if math.abs(distFromCenterY) < 10 then
            -- Gently bias toward center
            self.y = self.y - distFromCenterY * 5 * dt
        end
    elseif dy ~= 0 then  -- Moving vertically
        local distFromCenterX = self.x - tileCenterX
        if math.abs(distFromCenterX) < 10 then
            self.x = self.x - distFromCenterX * 5 * dt
        end
    end

    -- Attempt movement with collision
    local newX = self.x + targetVx * dt
    local newY = self.y + targetVy * dt

    -- Check collision and apply
    if not self:checkCollision(newX, self.y, grid, bombs) then
        self.x = newX
    else
        -- Wall bump effect
        if dx ~= 0 and self.bumpTimer <= 0 then
            self.bumpTimer = 0.10
            self.bumpDirX = dx
            self.bumpDirY = 0
            self.outlineFlash = 0.06
        end
    end

    if not self:checkCollision(self.x, newY, grid, bombs) then
        self.y = newY
    else
        if dy ~= 0 and self.bumpTimer <= 0 then
            self.bumpTimer = 0.10
            self.bumpDirX = 0
            self.bumpDirY = dy
            self.outlineFlash = 0.06
        end
    end

    -- Update current bomb tile tracking (bomb pass rule)
    local currentTileX = math.floor(self.x / self.TILE_SIZE)
    local currentTileY = math.floor(self.y / self.TILE_SIZE)
    if self.currentBombTile then
        local bx, by = self.currentBombTile.x, self.currentBombTile.y
        if currentTileX ~= bx or currentTileY ~= by then
            -- Left the bomb tile, now it's solid
            self.currentBombTile = nil
        end
    end
end

function Player:checkCollision(x, y, grid, bombs)
    -- Check tile bounds
    local tileX = math.floor(x / self.TILE_SIZE)
    local tileY = math.floor(y / self.TILE_SIZE)

    -- Check walls and blocks
    if grid:isSolid(tileX, tileY) then
        return true
    end

    -- Check bombs (with pass rule)
    if bombs then
        for _, bomb in ipairs(bombs) do
            local bx = math.floor(bomb.x / self.TILE_SIZE)
            local by = math.floor(bomb.y / self.TILE_SIZE)
            if tileX == bx and tileY == by then
                -- Allow if this is the bomb we just placed
                if not self.currentBombTile or
                   self.currentBombTile.x ~= bx or
                   self.currentBombTile.y ~= by then
                    return true
                end
            end
        end
    end

    return false
end

function Player:tryPlaceBomb(grid, bombs)
    local tileX = math.floor(self.x / self.TILE_SIZE)
    local tileY = math.floor(self.y / self.TILE_SIZE)

    -- Check if tile already has a bomb
    for _, bomb in ipairs(bombs) do
        local bx = math.floor(bomb.x / self.TILE_SIZE)
        local by = math.floor(bomb.y / self.TILE_SIZE)
        if tileX == bx and tileY == by then
            -- Denied placement feedback
            self.outlineFlash = 0.08
            return false
        end
    end

    -- Place bomb
    self.placeBombTimer = 0.07
    self.currentBombTile = {x = tileX, y = tileY}
    return true
end

function Player:getTilePosition()
    return math.floor(self.x / self.TILE_SIZE), math.floor(self.y / self.TILE_SIZE)
end

function Player:draw()
    if self.isDead then return end

    local size = self.SIZE
    local halfSize = size / 2

    -- Calculate animation offsets
    local bobY = 0
    local scaleX = 1
    local scaleY = 1
    local bumpOffsetX = 0
    local bumpOffsetY = 0

    -- Idle bob
    if not self.isMoving then
        local bob = math.sin(self.idleTimer / 1.2 * math.pi * 2)
        scaleY = 1 + bob * 0.04
    else
        -- Walk bob
        local walkBob = math.sin(self.walkTimer / 0.35 * math.pi * 2)
        bobY = walkBob * 2
    end

    -- Place bomb squash
    if self.placeBombTimer > 0 then
        local t = self.placeBombTimer / 0.07
        scaleX = 1 + 0.12 * t
        scaleY = 1 - 0.10 * t
    end

    -- Bump nudge
    if self.bumpTimer > 0 then
        local t = self.bumpTimer / 0.10
        bumpOffsetX = self.bumpDirX * 2 * t
        bumpOffsetY = self.bumpDirY * 2 * t
    end

    -- Draw position
    local drawX = self.x + bumpOffsetX
    local drawY = self.y + bobY + bumpOffsetY

    -- Colors
    local primaryColor = {0.24, 0.82, 1}  -- #3ED2FF
    local accentColor = {0.92, 0.97, 1}    -- #EAF8FF
    local outlineColor = {0.1, 0.1, 0.1, 1}

    -- Flash red on bump/denied
    if self.outlineFlash > 0 then
        outlineColor = {1, 0.3, 0.35, 1}  -- #FF4D5A
    end

    -- Draw player body (rounded square)
    love.graphics.push()
    love.graphics.translate(drawX, drawY)
    love.graphics.scale(scaleX, scaleY)

    -- Outline
    love.graphics.setColor(outlineColor)
    love.graphics.rectangle("fill", -halfSize - 2, -halfSize - 2, size + 4, size + 4, 8, 8)

    -- Body
    love.graphics.setColor(primaryColor)
    love.graphics.rectangle("fill", -halfSize, -halfSize, size, size, 6, 6)

    -- Visor/accent stripe
    love.graphics.setColor(accentColor)
    love.graphics.rectangle("fill", -halfSize + 4, -halfSize + 10, size - 8, 8, 2, 2)

    -- Subtle shading (bottom edge)
    love.graphics.setColor(0, 0, 0, 0.15)
    love.graphics.rectangle("fill", -halfSize, halfSize - 8, size, 8, 0, 0, 6, 6)

    love.graphics.pop()
    love.graphics.setColor(1, 1, 1, 1)
end

return Player
```

### 6.2 Enemy AI Implementation

```lua
-- src/enemy.lua
local Enemy = {}
Enemy.__index = Enemy

Enemy.SIZE = 34
Enemy.COLLISION_RADIUS = 14
Enemy.TILE_SIZE = 48

function Enemy:new(gridX, gridY, speed)
    local self = setmetatable({}, Enemy)

    self.x = gridX * self.TILE_SIZE + self.TILE_SIZE / 2
    self.y = gridY * self.TILE_SIZE + self.TILE_SIZE / 2

    self.speed = speed or 120
    self.dirX = 0
    self.dirY = 1  -- Start moving down

    self.wobbleTimer = 0
    self.dangerLevel = 0  -- Increases near bombs

    return self
end

function Enemy:update(dt, grid, bombs)
    self.wobbleTimer = self.wobbleTimer + dt

    -- Calculate danger level (proximity to bombs)
    self.dangerLevel = 0
    local tileX = math.floor(self.x / self.TILE_SIZE)
    local tileY = math.floor(self.y / self.TILE_SIZE)

    for _, bomb in ipairs(bombs) do
        local bx = math.floor(bomb.x / self.TILE_SIZE)
        local by = math.floor(bomb.y / self.TILE_SIZE)
        local manhattan = math.abs(tileX - bx) + math.abs(tileY - by)

        if manhattan <= 2 and bomb:getTimeRemaining() < 0.6 then
            self.dangerLevel = 1
            break
        elseif manhattan <= 3 then
            self.dangerLevel = math.max(self.dangerLevel, 0.4)
        end
    end

    -- AI: Choose direction at intersections
    self:updateAI(dt, grid, bombs, tileX, tileY)

    -- Move
    local newX = self.x + self.dirX * self.speed * dt
    local newY = self.y + self.dirY * self.speed * dt

    -- Check if we're at/near tile center for direction changes
    local tileCenterX = tileX * self.TILE_SIZE + self.TILE_SIZE / 2
    local tileCenterY = tileY * self.TILE_SIZE + self.TILE_SIZE / 2
    local atCenter = math.abs(self.x - tileCenterX) < 2 and math.abs(self.y - tileCenterY) < 2

    if atCenter then
        -- Check if next tile is blocked
        local nextX = tileX + self.dirX
        local nextY = tileY + self.dirY

        if grid:isSolid(nextX, nextY) or self:isBombAt(nextX, nextY, bombs) then
            -- Blocked - choose new direction
            self:chooseNewDirection(grid, bombs, tileX, tileY)
        end
    end

    -- Apply movement if not blocked
    if not self:checkCollision(newX, newY, grid, bombs) then
        self.x = newX
        self.y = newY
    else
        -- Hit wall - reverse
        self.dirX = -self.dirX
        self.dirY = -self.dirY
    end
end

function Enemy:updateAI(dt, grid, bombs, tileX, tileY)
    -- Only re-evaluate at tile centers
    local tileCenterX = tileX * self.TILE_SIZE + self.TILE_SIZE / 2
    local tileCenterY = tileY * self.TILE_SIZE + self.TILE_SIZE / 2

    if math.abs(self.x - tileCenterX) > 2 or math.abs(self.y - tileCenterY) > 2 then
        return  -- Not at center, continue current direction
    end

    -- Count available directions
    local directions = {}
    local dirs = {{0, -1}, {0, 1}, {-1, 0}, {1, 0}}

    for _, d in ipairs(dirs) do
        local nx, ny = tileX + d[1], tileY + d[2]
        if not grid:isSolid(nx, ny) and not self:isBombAt(nx, ny, bombs) then
            table.insert(directions, d)
        end
    end

    if #directions < 2 then
        return  -- Corridor or dead end, keep going or reverse handled elsewhere
    end

    -- At intersection - weighted choice
    -- If in danger, prefer directions away from bombs
    if self.dangerLevel > 0 then
        local safestDir = self:findSafestDirection(grid, bombs, tileX, tileY, directions)
        if safestDir then
            self.dirX, self.dirY = safestDir[1], safestDir[2]
            return
        end
    end

    -- Normal weighted random choice
    local r = math.random()
    local newDir

    -- 60% continue forward if possible
    local canContinue = false
    for _, d in ipairs(directions) do
        if d[1] == self.dirX and d[2] == self.dirY then
            canContinue = true
            break
        end
    end

    if canContinue and r < 0.60 then
        return  -- Continue current direction
    elseif r < 0.90 then
        -- 30% turn left/right (perpendicular)
        local perpDirs = {}
        for _, d in ipairs(directions) do
            if d[1] ~= self.dirX or d[2] ~= self.dirY then
                if d[1] ~= -self.dirX or d[2] ~= -self.dirY then
                    table.insert(perpDirs, d)
                end
            end
        end
        if #perpDirs > 0 then
            newDir = perpDirs[math.random(#perpDirs)]
        end
    else
        -- 10% reverse
        newDir = {-self.dirX, -self.dirY}
    end

    if newDir then
        self.dirX, self.dirY = newDir[1], newDir[2]
    end
end

function Enemy:findSafestDirection(grid, bombs, tileX, tileY, directions)
    -- Find direction that increases distance from nearest bomb
    local bestDir = nil
    local bestDist = 0

    for _, d in ipairs(directions) do
        local nx, ny = tileX + d[1], tileY + d[2]
        local minDist = math.huge

        for _, bomb in ipairs(bombs) do
            local bx = math.floor(bomb.x / self.TILE_SIZE)
            local by = math.floor(bomb.y / self.TILE_SIZE)
            local dist = math.abs(nx - bx) + math.abs(ny - by)
            minDist = math.min(minDist, dist)
        end

        if minDist > bestDist then
            bestDist = minDist
            bestDir = d
        end
    end

    return bestDir
end

function Enemy:isBombAt(tx, ty, bombs)
    for _, bomb in ipairs(bombs) do
        local bx = math.floor(bomb.x / self.TILE_SIZE)
        local by = math.floor(bomb.y / self.TILE_SIZE)
        if tx == bx and ty == by then return true end
    end
    return false
end

function Enemy:checkCollision(x, y, grid, bombs)
    local tileX = math.floor(x / self.TILE_SIZE)
    local tileY = math.floor(y / self.TILE_SIZE)

    if grid:isSolid(tileX, tileY) then return true end
    if self:isBombAt(tileX, tileY, bombs) then return true end

    return false
end

function Enemy:draw()
    local size = self.SIZE
    local halfSize = size / 2

    -- Wobble animation (amplitude increases with danger)
    local wobbleAmp = 0.05 + self.dangerLevel * 0.04
    local wobbleSpeed = 8 + self.dangerLevel * 4
    local wobble = math.sin(self.wobbleTimer * wobbleSpeed) * wobbleAmp

    love.graphics.push()
    love.graphics.translate(self.x, self.y)
    love.graphics.scale(1 + wobble, 1 - wobble)

    -- Colors
    local primaryColor = {1, 0.3, 0.35}    -- #FF4D5A
    local outlineColor = {0.62, 0.12, 0.18} -- #9E1F2D

    -- Outline (diamond shape)
    love.graphics.setColor(outlineColor)
    local pts = self:getDiamondPoints(0, 0, halfSize + 3)
    love.graphics.polygon("fill", pts)

    -- Body
    love.graphics.setColor(primaryColor)
    pts = self:getDiamondPoints(0, 0, halfSize)
    love.graphics.polygon("fill", pts)

    -- Angry eyes
    love.graphics.setColor(0, 0, 0, 0.8)
    love.graphics.rectangle("fill", -8, -4, 5, 3, 1, 1)
    love.graphics.rectangle("fill", 3, -4, 5, 3, 1, 1)

    -- Danger blink
    if self.dangerLevel > 0.5 then
        love.graphics.setColor(1, 1, 1, 0.3)
        pts = self:getDiamondPoints(0, 0, halfSize - 3)
        love.graphics.polygon("fill", pts)
    end

    love.graphics.pop()
    love.graphics.setColor(1, 1, 1, 1)
end

function Enemy:getDiamondPoints(cx, cy, radius)
    return {
        cx, cy - radius,      -- top
        cx + radius, cy,      -- right
        cx, cy + radius,      -- bottom
        cx - radius, cy       -- left
    }
end

return Enemy
```

### 6.3 Bomb & Explosion System

```lua
-- src/bomb.lua
local Bomb = {}
Bomb.__index = Bomb

Bomb.TILE_SIZE = 48
Bomb.FUSE_TIME = 1.8

function Bomb:new(gridX, gridY, blastRadius)
    local self = setmetatable({}, Bomb)

    self.x = gridX * self.TILE_SIZE + self.TILE_SIZE / 2
    self.y = gridY * self.TILE_SIZE + self.TILE_SIZE / 2
    self.gridX = gridX
    self.gridY = gridY

    self.blastRadius = blastRadius or 2
    self.timer = self.FUSE_TIME
    self.blinkTimer = 0
    self.blinkInterval = 0.30
    self.visible = true

    -- Scale animation on spawn
    self.spawnScale = 0.6
    self.spawnTimer = 0.10

    return self
end

function Bomb:update(dt)
    self.timer = self.timer - dt

    -- Spawn animation
    if self.spawnTimer > 0 then
        self.spawnTimer = self.spawnTimer - dt
        local t = 1 - (self.spawnTimer / 0.10)
        self.spawnScale = 0.6 + 0.4 * t
    else
        self.spawnScale = 1
    end

    -- Blink rate acceleration
    local elapsed = self.FUSE_TIME - self.timer
    if elapsed < 1.0 then
        self.blinkInterval = 0.30
    elseif elapsed < 1.6 then
        self.blinkInterval = 0.18
    else
        self.blinkInterval = 0.10
    end

    self.blinkTimer = self.blinkTimer + dt
    if self.blinkTimer >= self.blinkInterval then
        self.visible = not self.visible
        self.blinkTimer = 0
    end

    return self.timer <= 0
end

function Bomb:getTimeRemaining()
    return self.timer
end

function Bomb:draw()
    if not self.visible then return end

    local size = 28 * self.spawnScale
    local halfSize = size / 2

    love.graphics.push()
    love.graphics.translate(self.x, self.y)

    -- Bomb body
    love.graphics.setColor(0.11, 0.11, 0.11)  -- #1B1B1B
    love.graphics.circle("fill", 0, 0, halfSize)

    -- Highlight
    love.graphics.setColor(0.23, 0.23, 0.23)  -- #3A3A3A
    love.graphics.circle("fill", -4, -4, halfSize * 0.3)

    -- Fuse
    love.graphics.setColor(0.8, 0.4, 0.2)
    love.graphics.rectangle("fill", 2, -halfSize - 4, 3, 6)

    love.graphics.pop()
    love.graphics.setColor(1, 1, 1, 1)
end

return Bomb
```

```lua
-- src/explosion.lua
local Explosion = {}
Explosion.__index = Explosion

Explosion.TILE_SIZE = 48
Explosion.EXPAND_TIME = 0.06
Explosion.HOLD_TIME = 0.18
Explosion.FADE_TIME = 0.10
Explosion.TOTAL_TIME = 0.34
Explosion.DAMAGE_TIME = 0.12  -- When damage actually occurs

function Explosion:new(gridX, gridY, radius, grid)
    local self = setmetatable({}, Explosion)

    self.x = gridX
    self.y = gridY
    self.radius = radius
    self.timer = 0
    self.damageDealt = false
    self.nearMissTriggered = false

    -- Calculate affected tiles (cross shape)
    self.tiles = {{x = gridX, y = gridY}}  -- Center

    -- Four directions
    local dirs = {{0, -1}, {0, 1}, {-1, 0}, {1, 0}}
    for _, d in ipairs(dirs) do
        for r = 1, radius do
            local tx = gridX + d[1] * r
            local ty = gridY + d[2] * r

            -- Stop at indestructible walls
            if grid:isIndestructible(tx, ty) then
                break
            end

            table.insert(self.tiles, {x = tx, y = ty})

            -- Stop at destructible blocks (but include the block)
            if grid:isDestructible(tx, ty) then
                break
            end
        end
    end

    return self
end

function Explosion:update(dt, player, enemies, grid)
    self.timer = self.timer + dt

    -- Damage tick
    if not self.damageDealt and self.timer >= self.DAMAGE_TIME then
        self:dealDamage(player, enemies, grid)
        self.damageDealt = true
    end

    -- Near-miss check (0.20 sec before damage)
    if not self.nearMissTriggered and
       self.timer >= self.DAMAGE_TIME - 0.20 and
       self.timer < self.DAMAGE_TIME then
        self:checkNearMiss(player)
    end

    return self.timer >= self.TOTAL_TIME
end

function Explosion:dealDamage(player, enemies, grid)
    -- Check player
    local px = math.floor(player.x / self.TILE_SIZE)
    local py = math.floor(player.y / self.TILE_SIZE)

    -- Forgiving: check if player center is in explosion tile
    for _, tile in ipairs(self.tiles) do
        if px == tile.x and py == tile.y then
            -- Check center point more precisely
            local tileCenterX = tile.x * self.TILE_SIZE + self.TILE_SIZE / 2
            local tileCenterY = tile.y * self.TILE_SIZE + self.TILE_SIZE / 2
            local dist = math.sqrt((player.x - tileCenterX)^2 + (player.y - tileCenterY)^2)

            if dist < 14 then  -- Player collision radius
                player.isDead = true
            end
            break
        end
    end

    -- Check enemies
    for i = #enemies, 1, -1 do
        local enemy = enemies[i]
        local ex = math.floor(enemy.x / self.TILE_SIZE)
        local ey = math.floor(enemy.y / self.TILE_SIZE)

        for _, tile in ipairs(self.tiles) do
            if ex == tile.x and ey == tile.y then
                table.remove(enemies, i)
                break
            end
        end
    end

    -- Destroy destructible blocks
    for _, tile in ipairs(self.tiles) do
        if grid:isDestructible(tile.x, tile.y) then
            grid:destroyBlock(tile.x, tile.y)
        end
    end
end

function Explosion:checkNearMiss(player)
    local px = math.floor(player.x / self.TILE_SIZE)
    local py = math.floor(player.y / self.TILE_SIZE)

    -- Check if player was in explosion tile but left
    for _, tile in ipairs(self.tiles) do
        if px ~= tile.x or py ~= tile.y then
            -- Player exited this tile recently
            self.nearMissTriggered = true
            -- Trigger near-miss reward (handled by game state)
            return true
        end
    end
    return false
end

function Explosion:getAffectedTiles()
    return self.tiles
end

function Explosion:draw()
    local phase, t
    if self.timer < self.EXPAND_TIME then
        phase = "expand"
        t = self.timer / self.EXPAND_TIME
    elseif self.timer < self.EXPAND_TIME + self.HOLD_TIME then
        phase = "hold"
        t = 1
    else
        phase = "fade"
        t = 1 - (self.timer - self.EXPAND_TIME - self.HOLD_TIME) / self.FADE_TIME
    end

    local tileSize = self.TILE_SIZE
    local coreColor = {1, 0.95, 0.65, t}      -- #FFF2A6
    local edgeColor = {1, 0.61, 0.26, t}      -- #FF9B42

    for _, tile in ipairs(self.tiles) do
        local x = tile.x * tileSize
        local y = tile.y * tileSize

        if phase == "expand" then
            local scale = t
            local offset = (1 - scale) * tileSize / 2
            love.graphics.setColor(coreColor)
            love.graphics.rectangle("fill",
                x + offset, y + offset,
                tileSize * scale, tileSize * scale)
        else
            -- Core
            love.graphics.setColor(coreColor)
            love.graphics.rectangle("fill", x + 8, y + 8, tileSize - 16, tileSize - 16)

            -- Edge
            love.graphics.setColor(edgeColor)
            love.graphics.rectangle("fill", x, y, tileSize, tileSize)
            love.graphics.setColor(coreColor)
            love.graphics.rectangle("fill", x + 4, y + 4, tileSize - 8, tileSize - 8)
        end
    end

    love.graphics.setColor(1, 1, 1, 1)
end

return Explosion
```

---

## 7. Grid & Level System

### 7.1 Grid Implementation

```lua
-- src/grid.lua
local Grid = {}
Grid.__index = Grid

Grid.TILE_EMPTY = 0
Grid.TILE_WALL = 1       -- Indestructible
Grid.TILE_BLOCK = 2      -- Destructible

function Grid:new(cols, rows)
    local self = setmetatable({}, Grid)

    self.cols = cols or 13
    self.rows = rows or 9
    self.tiles = {}

    -- Initialize empty
    for y = 1, self.rows do
        self.tiles[y] = {}
        for x = 1, self.cols do
            self.tiles[y][x] = self.TILE_EMPTY
        end
    end

    return self
end

function Grid:setTile(x, y, type)
    if x >= 1 and x <= self.cols and y >= 1 and y <= self.rows then
        self.tiles[y][x] = type
    end
end

function Grid:getTile(x, y)
    if x >= 1 and x <= self.cols and y >= 1 and y <= self.rows then
        return self.tiles[y][x]
    end
    return self.TILE_WALL  -- Out of bounds = wall
end

function Grid:isSolid(x, y)
    local tile = self:getTile(x, y)
    return tile == self.TILE_WALL or tile == self.TILE_BLOCK
end

function Grid:isIndestructible(x, y)
    return self:getTile(x, y) == self.TILE_WALL
end

function Grid:isDestructible(x, y)
    return self:getTile(x, y) == self.TILE_BLOCK
end

function Grid:destroyBlock(x, y)
    if self:isDestructible(x, y) then
        self:setTile(x, y, self.TILE_EMPTY)
        return true
    end
    return false
end

function Grid:draw(tileSize, colors)
    for y = 1, self.rows do
        for x = 1, self.cols do
            local tile = self.tiles[y][x]
            local px = (x - 1) * tileSize
            local py = (y - 1) * tileSize

            if tile == self.TILE_EMPTY then
                -- Floor tile (checker pattern)
                if (x + y) % 2 == 0 then
                    love.graphics.setColor(colors.floorA)
                else
                    love.graphics.setColor(colors.floorB)
                end
                love.graphics.rectangle("fill", px, py, tileSize, tileSize)

            elseif tile == self.TILE_WALL then
                -- Indestructible wall
                love.graphics.setColor(colors.wallShadow)
                love.graphics.rectangle("fill", px + 2, py + 2, tileSize, tileSize)
                love.graphics.setColor(colors.wall)
                love.graphics.rectangle("fill", px, py, tileSize - 2, tileSize - 2, 2, 2)

            elseif tile == self.TILE_BLOCK then
                -- Destructible block
                love.graphics.setColor(colors.block)
                love.graphics.rectangle("fill", px, py, tileSize, tileSize, 3, 3)
                love.graphics.setColor(colors.blockHighlight)
                love.graphics.rectangle("fill", px + 4, py + 4, 12, 12, 2, 2)
                love.graphics.setColor(0, 0, 0, 0.2)
                love.graphics.rectangle("fill", px, py + tileSize - 6, tileSize, 6, 0, 0, 3, 3)
            end
        end
    end
    love.graphics.setColor(1, 1, 1, 1)
end

return Grid
```

### 7.2 Level Data

```lua
-- src/level_data.lua
local LevelData = {}

-- Tile codes: . = empty, # = wall, B = block, S = spawn, E = enemy spawn

LevelData.levels = {
    -- Level 1: 2 enemies, blast radius 2, medium destructibles
    {
        enemies = 2,
        blastRadius = 2,
        enemySpeed = 120,
        map = {
            "#############",
            "#S..B.B.B..#",
            "#.#B#B#B#B#.#",
            "#B.B.B.B.B.B#",
            "#.#B#.#B#B#.#",
            "#B.B.B.B.B.B#",
            "#.#B#B#B#B#.#",
            "#..B.B.B.B..#",
            "#############"
        },
        enemySpawns = {{11, 2}, {11, 8}}
    },
    -- Level 2: 3 enemies, blast radius 2, more destructibles
    {
        enemies = 3,
        blastRadius = 2,
        enemySpeed = 120,
        map = {
            "#############",
            "#S..B.B.B..#",
            "#.#B#B#B#B#.#",
            "#B.B.B.B.B.B#",
            "#B#B#.#B#B#B#",
            "#B.B.B.B.B.B#",
            "#.#B#B#B#B#.#",
            "#..B.B.B.B..#",
            "#############"
        },
        enemySpawns = {{11, 2}, {11, 5}, {11, 8}}
    },
    -- Level 3: 4 enemies, blast radius 3, speed 130
    {
        enemies = 4,
        blastRadius = 3,
        enemySpeed = 130,
        map = {
            "#############",
            "#S..B.B.B..#",
            "#B#B#B#B#B#B#",
            "#..B.B.B.B..#",
            "#B#B#.#B#B#B#",
            "#..B.B.B.B..#",
            "#B#B#B#B#B#B#",
            "#..B.B.B.B..#",
            "#############"
        },
        enemySpawns = {{11, 2}, {11, 4}, {11, 6}, {11, 8}}
    },
    -- Level 4: 5 enemies, blast radius 3, speed 130
    {
        enemies = 5,
        blastRadius = 3,
        enemySpeed = 130,
        map = {
            "#############",
            "#S..B.B.B..#",
            "#B#B#B#B#B#B#",
            "#B.B.B.B.B.B#",
            "#.#B#.#B#B#.#",
            "#B.B.B.B.B.B#",
            "#B#B#B#B#B#B#",
            "#..B.B.B.B..#",
            "#############"
        },
        enemySpawns = {{11, 2}, {11, 3}, {11, 5}, {11, 7}, {11, 8}}
    },
    -- Level 5: 6 enemies, blast radius 3, speed 140, danger tint
    {
        enemies = 6,
        blastRadius = 3,
        enemySpeed = 140,
        dangerTint = true,
        map = {
            "#############",
            "#S..B.B.B..#",
            "#B#B#B#B#B#B#",
            "#B.B.B.B.B.B#",
            "#B#B#.#B#B#B#",
            "#B.B.B.B.B.B#",
            "#B#B#B#B#B#B#",
            "#..B.B.B.B..#",
            "#############"
        },
        enemySpawns = {{11, 2}, {11, 3}, {11, 4}, {11, 6}, {11, 7}, {11, 8}}
    }
}

function LevelData:get(levelNum)
    return self.levels[levelNum]
end

return LevelData
```

---

## 8. UI System

```lua
-- src/ui.lua
local UI = {}

-- Colors from GDD
UI.colors = {
    text = {0.95, 0.96, 1},           -- #F2F5FF
    danger = {1, 0.3, 0.35},          -- #FF4D5A
    accent = {0.24, 0.82, 1},         -- #3ED2FF
    buttonBg = {0.15, 0.18, 0.25},
    buttonHover = {0.25, 0.28, 0.35}
}

function UI.drawHUD(score, level, maxLevel, enemiesRemaining)
    -- Top bar background
    love.graphics.setColor(0.06, 0.09, 0.15, 0.8)
    love.graphics.rectangle("fill", 0, 0, 960, 60)

    -- Score (left)
    love.graphics.setColor(UI.colors.text)
    love.graphics.print("Score: " .. score, 20, 20)

    -- Level (center)
    local levelText = string.format("Level %d / %d", level, maxLevel)
    local font = love.graphics.getFont()
    local textW = font:getWidth(levelText)
    love.graphics.print(levelText, 480 - textW / 2, 20)

    -- Enemies remaining (right)
    local enemyText = "Enemies: " .. enemiesRemaining
    local enemyW = font:getWidth(enemyText)
    love.graphics.print(enemyText, 960 - enemyW - 20, 20)

    love.graphics.setColor(1, 1, 1, 1)
end

function UI.drawMenu(highScore)
    -- Title
    love.graphics.setColor(UI.colors.accent)
    local title = "Pocket Bomber Demo"
    local font = love.graphics.getFont()
    local titleW = font:getWidth(title)
    love.graphics.print(title, 480 - titleW / 2, 150)

    -- Play button
    local btnX, btnY = 380, 250
    local btnW, btnH = 200, 60

    love.graphics.setColor(UI.colors.buttonBg)
    love.graphics.rectangle("fill", btnX, btnY, btnW, btnH, 8, 8)
    love.graphics.setColor(UI.colors.accent)
    love.graphics.rectangle("line", btnX, btnY, btnW, btnH, 8, 8)

    local playText = "PLAY"
    local playW = font:getWidth(playText)
    love.graphics.setColor(UI.colors.text)
    love.graphics.print(playText, btnX + btnW / 2 - playW / 2, btnY + 20)

    -- Controls
    love.graphics.setColor(0.7, 0.7, 0.7)
    local controls = "Move: WASD/Arrows    Bomb: Space/Enter    Pause: P/Esc"
    local ctrlW = font:getWidth(controls)
    love.graphics.print(controls, 480 - ctrlW / 2, 350)

    -- High score
    love.graphics.setColor(UI.colors.accent)
    local scoreText = "Best: " .. highScore
    local scoreW = font:getWidth(scoreText)
    love.graphics.print(scoreText, 480 - scoreW / 2, 400)

    love.graphics.setColor(1, 1, 1, 1)
end

function UI.drawPauseOverlay()
    -- Dim background
    love.graphics.setColor(0, 0, 0, 0.6)
    love.graphics.rectangle("fill", 0, 0, 960, 540)

    -- Paused text
    love.graphics.setColor(UI.colors.text)
    local font = love.graphics.getFont()
    local text = "PAUSED"
    local textW = font:getWidth(text)
    love.graphics.print(text, 480 - textW / 2, 200)

    love.graphics.setColor(1, 1, 1, 1)
end

function UI.drawGameOver(score, highScore, isNewBest)
    -- Dim background
    love.graphics.setColor(0, 0, 0, 0.8)
    love.graphics.rectangle("fill", 0, 0, 960, 540)

    -- Game Over text
    love.graphics.setColor(UI.colors.danger)
    local font = love.graphics.getFont()
    local text = "GAME OVER"
    local textW = font:getWidth(text)
    love.graphics.print(text, 480 - textW / 2, 150)

    -- Score
    love.graphics.setColor(UI.colors.text)
    local scoreText = "Score: " .. score
    local scoreW = font:getWidth(scoreText)
    love.graphics.print(scoreText, 480 - scoreW / 2, 220)

    -- High score
    if isNewBest then
        love.graphics.setColor(UI.colors.accent)
        local bestText = "NEW BEST!"
        local bestW = font:getWidth(bestText)
        love.graphics.print(bestText, 480 - bestW / 2, 260)
    else
        love.graphics.setColor(0.7, 0.7, 0.7)
        local bestText = "Best: " .. highScore
        local bestW = font:getWidth(bestText)
        love.graphics.print(bestText, 480 - bestW / 2, 260)
    end

    love.graphics.setColor(1, 1, 1, 1)
end

function UI.drawBanner(text, progress)
    -- Slide in from top
    local yOffset = -100 + (100 * math.min(1, progress * 5))  -- 0.2s slide in

    if progress > 0.7 then  -- Start fade out
        yOffset = yOffset * (1 - (progress - 0.7) / 0.3)
    end

    love.graphics.setColor(0, 0, 0, 0.7)
    love.graphics.rectangle("fill", 200, yOffset, 560, 60, 8, 8)

    love.graphics.setColor(UI.colors.accent)
    local font = love.graphics.getFont()
    local textW = font:getWidth(text)
    love.graphics.print(text, 480 - textW / 2, yOffset + 20)

    love.graphics.setColor(1, 1, 1, 1)
end

return UI
```

---

## 9. Save System

```lua
-- src/save.lua
local Save = {}

Save.FILENAME = "pocket_bomber_demo_highscore.txt"

function Save:loadHighScore()
    local content = love.filesystem.read(self.FILENAME)
    if content then
        local score = tonumber(content)
        return score or 0
    end
    return 0
end

function Save:saveHighScore(score)
    love.filesystem.write(self.FILENAME, tostring(score))
end

return Save
```

---

## 10. iOS Build Configuration

### 10.1 conf.lua

```lua
-- conf.lua
function love.conf(t)
    -- Game identity
    t.identity = "pocket_bomber_demo"
    t.version = "11.5"

    -- Window settings (desktop)
    t.window.title = "Pocket Bomber Demo"
    t.window.width = 960
    t.window.height = 540
    t.window.resizable = true
    t.window.minwidth = 640
    t.window.minheight = 360
    t.window.vsync = 1

    -- Enable touch for mobile
    t.modules.touch = true
    t.modules.mouse = true
    t.modules.keyboard = true

    -- Disable unused modules
    t.modules.joystick = false
    t.modules.physics = false
    t.modules.video = false
    t.modules.thread = false
end
```

### 10.2 iOS Build Script

```bash
#!/bin/bash
# build-ios.sh

# Configuration
GAME_DIR="$(cd "$(dirname "$0")" && pwd)"
LOVE_IOS_DIR="$HOME/Downloads/love-11.5-ios-source"
XCODE_DIR="$LOVE_IOS_DIR/platform/xcode"

# Colors for output
RED='\033[0;31m'
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
NC='\033[0m' # No Color

echo -e "${YELLOW}Building Pocket Bomber Demo for iOS...${NC}"

# Step 1: Create game.love
echo -e "${YELLOW}Creating game.love...${NC}"
cd "$GAME_DIR"
rm -f game.love
zip -9 -r game.love . -x "*.git*" -x "*.DS_Store" -x "docs/*" -x "*.md" -x "build-ios.sh"

if [ ! -f game.love ]; then
    echo -e "${RED}Failed to create game.love${NC}"
    exit 1
fi
echo -e "${GREEN}game.love created successfully${NC}"

# Step 2: Copy to Xcode project
echo -e "${YELLOW}Copying to Xcode project...${NC}"
cp game.love "$XCODE_DIR/ios/"

if [ $? -ne 0 ]; then
    echo -e "${RED}Failed to copy game.love${NC}"
    exit 1
fi
echo -e "${GREEN}Copied to Xcode project${NC}"

# Step 3: Verify libraries exist
if [ ! -d "$XCODE_DIR/ios/libraries" ]; then
    echo -e "${RED}iOS libraries not found!${NC}"
    echo -e "${YELLOW}Download love-11.5-apple-libraries.zip and extract to:$NC"
    echo -e "${YELLOW}$LOVE_IOS_DIR/platform/xcode/ios/libraries/${NC}"
    exit 1
fi

echo -e "${GREEN}Build complete! Open Xcode and build (Cmd+R)${NC}"
echo -e "${YELLOW}Xcode project: $XCODE_DIR/love.xcodeproj${NC}"
```

### 10.3 iOS Setup Checklist

1. **Download LÖVE iOS Source**
   - Get `love-11.5-ios-source.zip` from https://love2d.org/
   - Get `love-11.5-apple-libraries.zip` (same location)

2. **Extract and Setup**
   ```bash
   unzip love-11.5-ios-source.zip
   unzip love-11.5-apple-libraries.zip
   cp -r love-apple-dependencies/iOS/libraries/* \
         love-11.5-ios-source/platform/xcode/ios/libraries/
   ```

3. **Fix Deployment Target**
   ```bash
   cd love-11.5-ios-source/platform/xcode
   find . -name "*.pbxproj" -exec sed -i '' \
     's/IPHONEOS_DEPLOYMENT_TARGET = 8.0/IPHONEOS_DEPLOYMENT_TARGET = 15.0/g' {} \;
   ```

4. **Configure Xcode**
   - Open `love.xcodeproj`
   - Select **love-ios** target
   - Signing & Capabilities → Select your Team
   - Change Bundle Identifier (e.g., `com.yourname.pocketbomber`)
   - Add `game.love` to Copy Bundle Resources

5. **Build and Deploy**
   - Connect iOS device
   - Select device as run destination
   - Press ⌘R
   - Trust developer certificate on device if needed

---

## 11. Implementation Order

### Phase 1: Foundation
1. `conf.lua` - Window configuration
2. `src/globals.lua` - Constants, shared state
3. `src/colors.lua` - GDD color palette
4. `src/camera.lua` - Viewport/scaling
5. `main.lua` - Basic structure with state machine

### Phase 2: Core Gameplay
6. `src/grid.lua` - Tile grid system
7. `src/level_data.lua` - 5 level definitions
8. `src/player.lua` - Player movement, animation
9. `src/input.lua` - Keyboard input
10. `src/bomb.lua` - Bomb placement, fuse
11. `src/explosion.lua` - Cross propagation, damage

### Phase 3: Enemies & Progression
12. `src/enemy.lua` - AI, movement
13. `src/level.lua` - Level loading, management
14. State implementations: `menu`, `playing`, `paused`, `gameover`

### Phase 4: Polish & Mobile
15. `src/particle.lua` - Visual effects
16. `src/ui.lua` - HUD, menus, banners
17. `src/touch_controls.lua` - Virtual joystick, buttons
18. `src/save.lua` - High score persistence
19. iOS build testing

### Phase 5: Juice
20. Screen shake, flashes
21. Floating text, animations
22. Near-miss detection
23. Death sequence

---

## 12. Performance Considerations

- **Entity counts**: Max ~10 enemies + ~20 bombs + explosions
- **Particle limit**: Cap at 100 particles
- **Grid size**: 13×9 = 117 tiles (trivial)
- **Target**: 60 FPS on iPhone 8+ and equivalent Android

### Optimization Tips
- Use `love.graphics.setColor` batching
- Avoid table allocation in `update()`
- Pool particles instead of creating/destroying
- Use local variables for frequently accessed globals

---

## 13. Testing Checklist

### Desktop (Keyboard)
- [ ] Movement: WASD and Arrow keys
- [ ] Bomb placement: Space/Enter
- [ ] Pause: P/Escape
- [ ] Window resize maintains aspect ratio
- [ ] Fullscreen toggle works

### Mobile (Touch)
- [ ] Virtual joystick appears on touch
- [ ] Joystick deadzone feels right
- [ ] Bomb button places bomb
- [ ] Pause button works
- [ ] Controls don't obscure gameplay
- [ ] Touch targets >= 44 points

### Gameplay
- [ ] All 5 levels completable
- [ ] Enemy counts match GDD
- [ ] Blast radius progression correct
- [ ] Score tracking accurate
- [ ] High score persists
- [ ] Death sequence plays
- [ ] Near-miss detection works

---

## 14. References

- **GDD**: `docs/gdd.md` - Game Design Document
- **Love2D Wiki**: https://love2d.org/wiki
- **Lua Reference**: https://www.lua.org/manual/5.1/
- **iOS Deployment**: See `.claude/skills/love2d-ios/`
