# Chapter 5 — Building Your First Game: Dodge the Boxes

> **Prerequisites:** Chapters 1–4 complete.
> **Time estimate:** 90–120 minutes
> **Goal:** Build a complete, playable game from scratch. Player moves left/right, boxes fall from above, dodge them for as long as possible.

---

## What We're Building

**Dodge the Boxes:**
- The player moves left and right along the bottom of the screen
- Boxes fall from random positions at the top
- Every second the player survives, score increases
- If a box hits the player, game over
- Press a key to restart

Simple mechanics, but you'll implement: scene instancing, physics bodies, collision detection, UI, scoring, and scene reloading. This is a real game.

---

## Project Structure

Before writing any code, plan your scenes:

```
res://
├── scenes/
│   ├── Player.tscn     ← Player character (CharacterBody2D)
│   ├── Box.tscn        ← Falling box (RigidBody2D)
│   ├── HUD.tscn        ← Score and game over UI
│   └── Game.tscn       ← Main game scene (ties everything together)
├── scripts/
│   ├── player.gd
│   ├── box.gd
│   ├── hud.gd
│   └── game.gd
└── icon.svg            ← We'll use this for all art initially
```

Create the `scenes/` and `scripts/` folders in the FileSystem panel now (right-click → New Folder).

---

## Step 1: The Player Scene

The player moves left/right using keyboard input and physically collides with boxes.

### Create `Player.tscn`

1. Scene → New Scene
2. Root node: **CharacterBody2D** — rename it to `Player`
3. Add child: **Sprite2D** (displays the player's image)
4. Add child: **CollisionShape2D** (defines the player's physical hitbox)

**Important:** A `CharacterBody2D` without a `CollisionShape2D` will give you an error. Godot's physics bodies always need a shape.

**Set up the Sprite2D:**
- Select `Sprite2D` in the scene tree
- Inspector → Texture → drag `res://icon.svg` into the slot
- The sprite will be large — scale it down: In Inspector, `Transform → Scale` → set to `(0.5, 0.5)`

**Set up the CollisionShape2D:**
- Select `CollisionShape2D`
- Inspector → Shape → click the empty slot → select **RectangleShape2D**
- In the viewport, you should see a green rectangle around the sprite
- Adjust the shape's size to roughly match the sprite (drag the orange handles, or type values)

**Save as:** `res://scenes/Player.tscn`

### Write `player.gd`

Attach a script to the `Player` (CharacterBody2D) root node. Save as `res://scripts/player.gd`.

```gdscript
extends CharacterBody2D

# Speed in pixels per second — editable in the Inspector
@export var speed: float = 300.0

# We'll use this to track if the player is alive
var alive: bool = true

func _physics_process(delta):
    # Don't move if dead
    if not alive:
        return
    
    # Get horizontal input: -1 (left), 0 (none), or 1 (right)
    var direction_x = Input.get_axis("ui_left", "ui_right")
    
    # Set velocity — CharacterBody2D uses 'velocity' instead of directly changing position
    velocity.x = direction_x * speed
    
    # move_and_slide() moves the body and handles collisions automatically
    # It uses the 'velocity' variable we just set
    move_and_slide()

func die():
    alive = false
    # Make the player visually distinct when dead
    $Sprite2D.modulate = Color.RED
```

**Key point:** `CharacterBody2D` uses `_physics_process(delta)` instead of `_process(delta)`. Physics processing runs at a fixed rate (default 60Hz) independent of rendering FPS. Always use `_physics_process` for physics bodies.

**`move_and_slide()` explained:**
- Reads the `velocity` variable (a Vector2)
- Moves the body by that velocity (scaled by delta internally)
- If it hits something, it slides along the surface instead of stopping dead
- Returns information about collisions

---

## Step 2: Clamping Player to Screen

We should prevent the player from walking off the edges. Add this to `player.gd`:

```gdscript
func _physics_process(delta):
    if not alive:
        return
    
    var direction_x = Input.get_axis("ui_left", "ui_right")
    velocity.x = direction_x * speed
    move_and_slide()
    
    # Clamp position to keep player within the screen bounds
    var screen_width = get_viewport().get_visible_rect().size.x
    position.x = clamp(position.x, 0, screen_width)
```

`clamp(value, min, max)` — returns `value` constrained between `min` and `max`. Built-in GDScript function.

---

## Step 3: The Box Scene

Boxes fall under gravity automatically — we use `RigidBody2D` for this.

### Create `Box.tscn`

1. Scene → New Scene
2. Root node: **RigidBody2D** — rename to `Box`
3. Add child: **Sprite2D** — assign `icon.svg`, scale down to `(0.3, 0.3)` or similar
4. Add child: **CollisionShape2D** — add a `RectangleShape2D`, match to sprite

**Save as:** `res://scenes/Box.tscn`

### Write `box.gd`

Attach a script to the Box root (RigidBody2D):

```gdscript
extends RigidBody2D

# How fast the box falls — modifies gravity scale
@export var fall_speed_multiplier: float = 1.0

func _ready():
    # gravity_scale multiplies the default gravity (9.8 m/s² in Godot physics)
    # Setting it to 2.0 makes the box fall twice as fast as default
    gravity_scale = fall_speed_multiplier

func _process(delta):
    # If the box has fallen off the bottom of the screen, delete it
    var screen_height = get_viewport().get_visible_rect().size.y
    if position.y > screen_height + 100:
        queue_free()  # Removes this node from the scene and frees memory
```

**`queue_free()`** — the safe way to delete a node. It queues the node for deletion at the end of the current frame (not mid-frame, which could cause crashes).

**`RigidBody2D` and gravity:** By default, a RigidBody2D falls under the project's gravity. You don't need any code for that — just create it and it falls.

---

## Step 4: The HUD Scene

The HUD (Heads-Up Display) shows score and the game over message.

### Create `HUD.tscn`

1. Scene → New Scene
2. Root node: **CanvasLayer** — rename to `HUD`
   - `CanvasLayer` keeps UI elements fixed on screen regardless of camera movement
3. Add child: **Label** — rename to `ScoreLabel`
   - Inspector → Text: `"Score: 0"`
   - Position it at the top-left (e.g., position `(10, 10)`)
4. Add child: **Label** — rename to `GameOverLabel`
   - Inspector → Text: `"GAME OVER\nPress R to restart"`
   - Center it on screen (position roughly `(300, 250)`)
   - Set `Horizontal Alignment` to `Center`
   - In `Visibility → Visible`, **uncheck** to hide it by default
5. Add child: **Label** — rename to `HighScoreLabel`
   - Inspector → Text: `"Best: 0"`
   - Position near ScoreLabel

**Save as:** `res://scenes/HUD.tscn`

### Write `hud.gd`

Attach a script to the HUD root:

```gdscript
extends CanvasLayer

@onready var score_label: Label = $ScoreLabel
@onready var game_over_label: Label = $GameOverLabel
@onready var high_score_label: Label = $HighScoreLabel

func update_score(score: int) -> void:
    score_label.text = "Score: %d" % score

func update_high_score(high_score: int) -> void:
    high_score_label.text = "Best: %d" % high_score

func show_game_over() -> void:
    game_over_label.visible = true

func hide_game_over() -> void:
    game_over_label.visible = false
```

---

## Step 5: The Game Scene

`Game.tscn` is the director — it creates boxes, tracks score, detects collisions, and manages game state.

### Create `Game.tscn`

1. Scene → New Scene
2. Root node: **Node2D** — rename to `Game`
3. Add child: instance `Player.tscn` (chain-link icon or drag from FileSystem)
4. Add child: instance `HUD.tscn`
5. Add child: **Timer** — rename to `SpawnTimer`
   - `Wait Time`: `1.0` (spawn a box every second)
   - `One Shot`: `false` (repeats)
   - `Autostart`: `true` (starts when the scene loads)
6. Add child: **Timer** — rename to `ScoreTimer`
   - `Wait Time`: `1.0`
   - `One Shot`: `false`
   - `Autostart`: `true`
7. Add child: **Area2D** — rename to `PlayerHitArea`
   - Add a **CollisionShape2D** child to it
   - Give it a RectangleShape2D — make it about the same size as the player
   - This is what detects when a box hits the player

**Save as:** `res://scenes/Game.tscn`

---

## Step 6: The Game Script

This is the heart of the game. Attach a script to the `Game` node:

```gdscript
extends Node2D

# Load the Box scene — we'll create instances of this dynamically
const BOX_SCENE = preload("res://scenes/Box.tscn")

# Node references — set up when the scene is ready
@onready var player = $Player
@onready var hud = $HUD
@onready var spawn_timer: Timer = $SpawnTimer
@onready var score_timer: Timer = $ScoreTimer

# Game state
var score: int = 0
var high_score: int = 0
var game_over: bool = false

func _ready():
    # Position player at the bottom-center of the screen
    var viewport_size = get_viewport().get_visible_rect().size
    player.position = Vector2(viewport_size.x / 2, viewport_size.y - 80)
    
    # Connect timer signals
    spawn_timer.timeout.connect(_on_spawn_timer_timeout)
    score_timer.timeout.connect(_on_score_timer_timeout)
    
    # Update the HUD
    hud.update_score(score)
    hud.update_high_score(high_score)
    hud.hide_game_over()

func _process(delta):
    # Check for restart when game is over
    if game_over and Input.is_action_just_pressed("ui_accept"):
        restart_game()

# Called every second by ScoreTimer
func _on_score_timer_timeout():
    if game_over:
        return
    
    score += 1
    hud.update_score(score)
    
    # Speed up box spawning as score increases (every 5 points)
    if score % 5 == 0:
        spawn_timer.wait_time = max(0.3, spawn_timer.wait_time - 0.1)
        print("Boxes spawning faster! New interval: ", spawn_timer.wait_time)

# Called every SpawnTimer interval to create a new falling box
func _on_spawn_timer_timeout():
    if game_over:
        return
    
    # Create an instance of Box.tscn
    var box = BOX_SCENE.instantiate()
    
    # Choose a random X position across the screen width
    var viewport_width = get_viewport().get_visible_rect().size.x
    box.position = Vector2(randf_range(50, viewport_width - 50), -50)  # Start above screen
    
    # Add the box to this scene — it's now a live node in the tree
    add_child(box)
    
    # Connect this specific box's body_entered signal (via its collision)
    # We need to detect when THIS box hits the player
    # We'll do this differently — see collision detection below

# Handle game over state
func trigger_game_over():
    if game_over:
        return  # Prevent triggering multiple times
    
    game_over = true
    player.die()
    spawn_timer.stop()
    score_timer.stop()
    
    # Update high score
    if score > high_score:
        high_score = score
        hud.update_high_score(high_score)
    
    hud.show_game_over()
    print("Game Over! Score: %d, High Score: %d" % [score, high_score])

func restart_game():
    # Reload the current scene — the simplest way to reset everything
    get_tree().reload_current_scene()
```

---

## Step 7: Collision Detection

We need to know when a box hits the player. There are two main approaches:

### Approach A: Area2D on the Player (Recommended for beginners)

Add an `Area2D` with `CollisionShape2D` to your `Player.tscn`:

1. Open `Player.tscn`
2. Add a child: **Area2D** — rename to `HitArea`
3. Add child to HitArea: **CollisionShape2D** — make it slightly larger than the player sprite
4. In the Area2D Inspector, set `Monitoring` to `true`

In `player.gd`, connect the Area2D's signal:

```gdscript
extends CharacterBody2D

@export var speed: float = 300.0
var alive: bool = true

# Signal that tells the Game scene the player was hit
signal hit

@onready var hit_area: Area2D = $HitArea

func _ready():
    # Connect the Area2D's body_entered signal
    hit_area.body_entered.connect(_on_hit_area_body_entered)

func _on_hit_area_body_entered(body):
    # 'body' is whatever entered — check it's a Box (RigidBody2D)
    if body is RigidBody2D:
        hit.emit()   # Tell the Game scene we were hit

func _physics_process(delta):
    if not alive:
        return
    
    var direction_x = Input.get_axis("ui_left", "ui_right")
    velocity.x = direction_x * speed
    move_and_slide()
    
    var screen_width = get_viewport().get_visible_rect().size.x
    position.x = clamp(position.x, 0, screen_width)

func die():
    alive = false
    $Sprite2D.modulate = Color.RED
```

In `game.gd`, connect the player's `hit` signal:

```gdscript
func _ready():
    # ... existing code ...
    
    # Connect player's hit signal
    player.hit.connect(trigger_game_over)
```

### Collision Layers and Masks

Godot uses **collision layers** to control what collides with what. By default, everything is on layer 1 and masks layer 1 — so everything interacts with everything.

For this game, defaults are fine. In more complex games, you'll use layers to prevent enemies from colliding with each other, etc.

To configure: select a physics body → Inspector → `Collision` section → `Layer` and `Mask`.

---

## Step 8: Putting It All Together

Open `Game.tscn`. Set it as the main scene:
**Project → Project Settings → Application → Run → Main Scene → res://scenes/Game.tscn**

Press **F5**. You should have a working game.

**Debugging checklist if something's wrong:**
- Boxes not falling? Check that `Box.tscn` has both a `RigidBody2D` root AND a `CollisionShape2D`
- Player not moving? Check that `CharacterBody2D` also has a `CollisionShape2D`
- No collision? Check that the Area2D on Player has a CollisionShape2D and `Monitoring = true`
- Error about signals? Check that node names in `$NodeName` match the actual node names in the Scene panel
- Check the **Output** tab for error messages — they usually tell you exactly what's wrong

---

## Complete Script Reference

Here are all scripts collected for easy reference:

### `player.gd`

```gdscript
extends CharacterBody2D

@export var speed: float = 300.0
var alive: bool = true
signal hit

@onready var hit_area: Area2D = $HitArea

func _ready():
    hit_area.body_entered.connect(_on_hit_area_body_entered)

func _on_hit_area_body_entered(body):
    if body is RigidBody2D:
        hit.emit()

func _physics_process(delta):
    if not alive:
        return
    var direction_x = Input.get_axis("ui_left", "ui_right")
    velocity.x = direction_x * speed
    move_and_slide()
    var screen_width = get_viewport().get_visible_rect().size.x
    position.x = clamp(position.x, 0, screen_width)

func die():
    alive = false
    $Sprite2D.modulate = Color.RED
```

### `box.gd`

```gdscript
extends RigidBody2D

@export var fall_speed_multiplier: float = 1.0

func _ready():
    gravity_scale = fall_speed_multiplier

func _process(delta):
    var screen_height = get_viewport().get_visible_rect().size.y
    if position.y > screen_height + 100:
        queue_free()
```

### `hud.gd`

```gdscript
extends CanvasLayer

@onready var score_label: Label = $ScoreLabel
@onready var game_over_label: Label = $GameOverLabel
@onready var high_score_label: Label = $HighScoreLabel

func update_score(score: int) -> void:
    score_label.text = "Score: %d" % score

func update_high_score(high_score: int) -> void:
    high_score_label.text = "Best: %d" % high_score

func show_game_over() -> void:
    game_over_label.visible = true

func hide_game_over() -> void:
    game_over_label.visible = false
```

### `game.gd`

```gdscript
extends Node2D

const BOX_SCENE = preload("res://scenes/Box.tscn")

@onready var player = $Player
@onready var hud = $HUD
@onready var spawn_timer: Timer = $SpawnTimer
@onready var score_timer: Timer = $ScoreTimer

var score: int = 0
var high_score: int = 0
var game_over: bool = false

func _ready():
    var viewport_size = get_viewport().get_visible_rect().size
    player.position = Vector2(viewport_size.x / 2, viewport_size.y - 80)
    
    spawn_timer.timeout.connect(_on_spawn_timer_timeout)
    score_timer.timeout.connect(_on_score_timer_timeout)
    player.hit.connect(trigger_game_over)
    
    hud.update_score(score)
    hud.update_high_score(high_score)
    hud.hide_game_over()

func _process(delta):
    if game_over and Input.is_action_just_pressed("ui_accept"):
        restart_game()

func _on_score_timer_timeout():
    if game_over:
        return
    score += 1
    hud.update_score(score)
    if score % 5 == 0:
        spawn_timer.wait_time = max(0.3, spawn_timer.wait_time - 0.1)

func _on_spawn_timer_timeout():
    if game_over:
        return
    var box = BOX_SCENE.instantiate()
    var viewport_width = get_viewport().get_visible_rect().size.x
    box.position = Vector2(randf_range(50, viewport_width - 50), -50)
    add_child(box)

func trigger_game_over():
    if game_over:
        return
    game_over = true
    player.die()
    spawn_timer.stop()
    score_timer.stop()
    if score > high_score:
        high_score = score
        hud.update_high_score(high_score)
    hud.show_game_over()

func restart_game():
    get_tree().reload_current_scene()
```

---

## Assignment 5

**Goal:** Get the game running, then pick at least ONE extension.

### Base Task

Follow every step above. Get the game running: boxes fall, player dodges, game over, restart.

Don't skip steps. If something doesn't work, check the Output tab for errors and read the message carefully — Godot's error messages are usually very clear about what's missing or wrong.

### Extensions (pick one)

#### Option A: Persistent High Score with Autoload

`get_tree().reload_current_scene()` resets everything — including `high_score`. To persist it, use an **Autoload** (Godot's global singleton pattern).

1. Create a new script: `res://scripts/global.gd`

```gdscript
extends Node

var high_score: int = 0
```

2. Register it: **Project → Project Settings → Autoload** → add `global.gd`, name it `Global`
3. Now `Global` is a singleton accessible from any script:

```gdscript
# In game.gd — use Global.high_score instead of local high_score
if score > Global.high_score:
    Global.high_score = score
hud.update_high_score(Global.high_score)
```

Now the high score persists through restarts because `Global` is never reloaded.

#### Option B: Progressive Box Spawning

Boxes should spawn faster over time. The basic `game.gd` already includes this in `_on_score_timer_timeout()` (every 5 points). Enhance it:

```gdscript
# In game.gd
func _on_score_timer_timeout():
    if game_over:
        return
    score += 1
    hud.update_score(score)
    
    # Gradually increase spawn rate
    var new_wait_time = max(0.2, 1.0 - (score * 0.05))
    spawn_timer.wait_time = new_wait_time
    
    # Also increase fall speed for newly spawned boxes
    # (already handled in _on_spawn_timer_timeout by changing fall_speed_multiplier)
```

And in `_on_spawn_timer_timeout()`, vary the fall speed:
```gdscript
box.fall_speed_multiplier = 1.0 + (score * 0.1)  # Boxes fall faster as score grows
```

#### Option C: Warning Indicator

Add a second `Area2D` to the player, larger than the actual hitbox. When a box enters this larger area (close but not quite hitting), change the player's colour to yellow — a warning before they die.

```gdscript
# In player.gd
@onready var warning_area: Area2D = $WarningArea  # Add this larger Area2D to Player.tscn

func _ready():
    hit_area.body_entered.connect(_on_hit_area_body_entered)
    warning_area.body_entered.connect(_on_warning_area_entered)
    warning_area.body_exited.connect(_on_warning_area_exited)

func _on_warning_area_entered(body):
    if body is RigidBody2D and alive:
        $Sprite2D.modulate = Color.YELLOW  # Warning!

func _on_warning_area_exited(body):
    if body is RigidBody2D and alive:
        $Sprite2D.modulate = Color.WHITE  # Back to normal
```

---

## What You've Built

A complete game with:
- ✅ Multiple scene types (player, enemy, UI, game)
- ✅ Scene instancing (boxes spawned dynamically)
- ✅ Physics bodies (CharacterBody2D and RigidBody2D)
- ✅ Collision detection (Area2D + signals)
- ✅ UI (CanvasLayer with Labels)
- ✅ Game state (alive, dead, restart)
- ✅ Signals connecting scenes without coupling them
- ✅ Dynamic difficulty (faster boxes over time)

These are the foundations of virtually every 2D game. What you've learned here scales up to any Godot project.

---

*Previous: [Chapter 4 — Input and Signals](04_input_and_signals.md) | Bonus: [Finding and Using Assets](ASSETS.md)*
