# Chapter 4 — Input and Signals

> **Prerequisites:** Chapter 3 complete — GDScript fundamentals, variables, functions, delta.
> **Time estimate:** 60–90 minutes
> **Goal:** Make your game respond to player input, and connect game events using signals.

---

## Part 1: Input

Your game is currently a self-contained animation. Nothing the player does changes it. That changes now.

Godot has a flexible input system built around **actions** — named inputs that you can map to any key, button, or axis.

---

## Built-In Actions

Godot ships with a small set of default input actions you can use immediately:

| Action | Default keys |
|--------|-------------|
| `ui_up` | Up arrow, W |
| `ui_down` | Down arrow, S |
| `ui_left` | Left arrow, A |
| `ui_right` | Right arrow, D |
| `ui_accept` | Enter, Space |
| `ui_cancel` | Escape |

These are designed for UI navigation, but they work for simple game input too.

---

## Checking Input in `_process`

The most common pattern: check input every frame and respond.

```gdscript
func _process(delta):
    if Input.is_action_pressed("ui_right"):
        position.x += speed * delta
    if Input.is_action_pressed("ui_left"):
        position.x -= speed * delta
    if Input.is_action_pressed("ui_up"):
        position.y -= speed * delta
    if Input.is_action_pressed("ui_down"):
        position.y += speed * delta
```

**Note:** `position.y -= speed * delta` moves UP because in Godot (and most 2D graphics systems), Y increases downward. The top of the screen is Y=0.

### Input Methods

```gdscript
# True every frame the button is held down
Input.is_action_pressed("ui_right")

# True only on the single frame the button was first pressed
Input.is_action_just_pressed("ui_accept")

# True only on the single frame the button was released
Input.is_action_just_released("ui_jump")

# Float from -1.0 to 1.0 (useful for analog sticks or paired keys)
Input.get_axis("ui_left", "ui_right")   # -1.0 (left) to 1.0 (right)
```

`get_axis()` is clean for movement — it returns a single float instead of requiring two if statements.

---

## The Input Map

The **Input Map** lets you define custom actions and assign keys to them.

**Why use custom actions instead of checking key codes directly?**
- Your code says `is_action_pressed("jump")` not `is_action_pressed("key_space")`
- Later you can remap jump to any key without changing any code
- Players can have custom key bindings

**Setting up the Input Map:**
1. Go to **Project → Project Settings**
2. Click the **Input Map** tab
3. Type a name in the "Add New Action" field (e.g., `move_right`) → click Add
4. Click the `+` button next to your new action → press the desired key
5. Repeat for all your actions

**Common actions to set up for a basic game:**
- `move_left` → A / Left Arrow
- `move_right` → D / Right Arrow
- `move_up` → W / Up Arrow
- `move_down` → S / Down Arrow
- `jump` → Space
- `fire` → Left Mouse Button

Then in code:

```gdscript
if Input.is_action_pressed("move_right"):
    position.x += speed * delta
```

---

## A Clean Movement Pattern

Here's the idiomatic way to handle 2D top-down movement:

```gdscript
extends Node2D

@export var speed: float = 200.0

func _process(delta):
    var direction := Vector2.ZERO  # Start with no movement
    
    direction.x = Input.get_axis("move_left", "move_right")   # -1 to 1
    direction.y = Input.get_axis("move_up", "move_down")       # -1 to 1
    
    # Normalise to prevent diagonal movement being faster (Pythagoras problem)
    # Without this: moving diagonally = speed * √2 ≈ 1.41x speed
    if direction.length() > 0:
        direction = direction.normalized()
    
    position += direction * speed * delta
```

This gives you smooth movement in all 8 directions at consistent speed.

---

## Event-Based Input: `_input()` and `_unhandled_input()`

`_process()` is for continuous input (held keys). For discrete events (button press, mouse click), use these:

```gdscript
func _input(event):
    # Called for EVERY input event (keyboard, mouse, controller, etc.)
    if event is InputEventKey:
        print("Key pressed: ", event.keycode)
    
    if event is InputEventMouseButton:
        if event.pressed:
            print("Mouse clicked at: ", event.position)
```

```gdscript
func _unhandled_input(event):
    # Called only for events NOT already consumed by UI elements
    # Use this instead of _input() to avoid conflicts with buttons/menus
    if event.is_action_just_pressed("jump"):
        jump()
```

**Rule of thumb:**
- `_process()` → continuous input (held keys for movement)
- `_unhandled_input()` → discrete events (jump, fire, pause)

---

## Part 2: Signals

Signals are Godot's built-in event system. Understanding them is crucial — they're everywhere.

---

## What Is a Signal?

A signal is a way for a node to say: **"Something happened. Anyone who cares can respond."**

The node that fires the signal doesn't know or care who's listening. The listening nodes don't need to poke the signal-emitter every frame. They're just connected — and when the event fires, they get notified.

**Real-world analogy:** A fire alarm. The alarm doesn't know who's in the building. Everyone who hears it can respond however they want. The alarm doesn't care.

**Comparison to Apex:** Similar to Salesforce Platform Events or trigger handlers — one thing fires an event, other things react.

---

## Built-In Signals

Every Godot node type comes with built-in signals. Here are the common ones:

| Node | Signal | When it fires |
|------|--------|---------------|
| `Timer` | `timeout` | When the timer reaches zero |
| `Button` | `pressed` | When the button is clicked |
| `Area2D` | `body_entered(body)` | When a physics body enters the area |
| `Area2D` | `body_exited(body)` | When a physics body leaves the area |
| `AnimationPlayer` | `animation_finished(name)` | When an animation completes |
| `Node` | `tree_entered` | When the node enters the scene tree |

---

## Connecting a Signal in the Editor

This is the easiest way to connect signals:

1. Select the node that will **emit** the signal (e.g., a Timer)
2. In the Inspector/Node panel, click the **Node** tab (next to Inspector)
3. Click **Signals**
4. Find the signal you want (e.g., `timeout`)
5. Double-click it
6. A dialog appears — choose which node has the function that should be called
7. Godot suggests a function name (e.g., `_on_timer_timeout`) — accept or rename it
8. Click **Connect**

Godot automatically creates the function stub in the target script.

---

## Connecting a Signal in Code

You can also connect signals programmatically:

```gdscript
extends Node2D

@onready var timer: Timer = $Timer

func _ready():
    # Connect the Timer's 'timeout' signal to our '_on_timer_timeout' function
    timer.timeout.connect(_on_timer_timeout)

func _on_timer_timeout():
    print("Timer fired!")
    timer.start()  # Restart the timer
```

**Signal syntax:** `node.signal_name.connect(callable)`

A `callable` is just a function reference — you pass the function without calling it (no parentheses).

---

## Defining Custom Signals

You're not limited to built-in signals. Define your own:

```gdscript
extends Node2D

# Define a custom signal (with optional parameters)
signal health_changed(new_health: int)
signal player_died
signal item_collected(item_name: String, quantity: int)

var health: int = 100

func take_damage(amount: int) -> void:
    health -= amount
    health_changed.emit(health)          # Fire the signal with the new value
    
    if health <= 0:
        player_died.emit()               # Fire a signal with no parameters
```

Other nodes (like a HUD) can connect to `health_changed` to update a health bar — without the player needing to know the HUD exists.

---

## Why Signals Beat Direct References

Consider a Player and a HUD. Without signals:

```gdscript
# In player.gd — Player directly talks to HUD
@onready var hud = $"../HUD"   # Player needs to know HUD exists and where it is

func take_damage(amount: int):
    health -= amount
    hud.update_health(health)   # Player is tightly coupled to HUD
```

Problems:
- Player can't exist without a HUD (they're tightly coupled)
- Testing player logic requires a HUD to be present
- If you rename the HUD or change its path, player.gd breaks

With signals:

```gdscript
# In player.gd — Player doesn't know about HUD at all
signal health_changed(new_health: int)

func take_damage(amount: int):
    health -= amount
    health_changed.emit(health)  # "I changed. Whoever cares, here's the value."

# In hud.gd — HUD connects to Player's signal
@onready var player = $"../Player"

func _ready():
    player.health_changed.connect(_on_player_health_changed)

func _on_player_health_changed(new_health: int):
    $HealthLabel.text = "HP: %d" % new_health
```

Now:
- Player doesn't know HUD exists
- HUD knows about Player, but Player doesn't know about HUD (one-way dependency)
- Removing the HUD doesn't break the player
- You can add multiple things that listen to `health_changed` without touching player.gd

This pattern — **loose coupling via signals** — is the Godot way.

---

## Practical Example: Button Changes Player Colour

Here's a complete example connecting a Button signal to player behaviour:

**Scene structure:**
```
Game (Node2D)
├── Player (Sprite2D + script)
└── ColorButton (Button)
```

**player.gd:**
```gdscript
extends Sprite2D

var colors := [Color.RED, Color.GREEN, Color.BLUE, Color.YELLOW, Color.WHITE]
var color_index: int = 0

func cycle_color():
    color_index = (color_index + 1) % colors.size()
    modulate = colors[color_index]
```

**game.gd (on the Game node):**
```gdscript
extends Node2D

@onready var player = $Player
@onready var color_button: Button = $ColorButton

func _ready():
    # Connect the button's 'pressed' signal to our handler
    color_button.pressed.connect(_on_color_button_pressed)
    
    # Set button label
    color_button.text = "Change Colour"

func _on_color_button_pressed():
    player.cycle_color()
```

Click the button → player changes colour. The button doesn't know what it's doing to the player. The player doesn't know a button exists. They're connected but not coupled.

---

## Assignment 4

**Goal:** Create a scene with player movement, a space bar jump, and a timer-based reset.

### Step 1: Create `Game.tscn`

1. New Scene → root node: **Node2D**, rename to `Game`
2. Add your `Player.tscn` as a child instance
3. Add a **Label** node (rename to `Prompt`) — set its text to "Press SPACE to jump"
4. Position the label near the top of the screen
5. Add a **Timer** node (rename to `ResetTimer`) — set `Wait Time` to `3.0`, check `One Shot` = false (so it repeats)
6. Save as `Game.tscn`

### Step 2: Add a Game Script

Attach a script to the `Game` node. Write:

```gdscript
extends Node2D

@onready var player = $Player
@onready var reset_timer: Timer = $ResetTimer
@onready var prompt_label: Label = $Prompt

var screen_center: Vector2

func _ready():
    # Find the center of the screen
    screen_center = get_viewport().get_visible_rect().size / 2
    player.position = screen_center
    
    # Start the reset timer
    reset_timer.start()
    
    # Connect the timeout signal to our handler
    reset_timer.timeout.connect(_on_reset_timer_timeout)

func _process(delta):
    # Check for spacebar press (just pressed = single frame only)
    if Input.is_action_just_pressed("ui_accept"):
        jump()

func jump():
    player.position.y -= 100  # Simple jump (not real physics)
    prompt_label.text = "Jumped!"

func _on_reset_timer_timeout():
    player.position = screen_center
    prompt_label.text = "Press SPACE to jump"
    print("Player reset to center")
```

### Step 3: Run It

1. Set `Game.tscn` as your main scene (Project → Project Settings → Application → Run → Main Scene)
2. Press F5
3. Press Space — player jumps up
4. After 3 seconds — player resets to center

**What to observe:**
- `is_action_just_pressed` fires once per keypress, not repeatedly
- The Timer signal fires on a schedule without any code explicitly calling it
- The Game scene coordinates Player and UI without them talking to each other directly

### Bonus: Add Left/Right Movement

Add movement to the `_process` function in game.gd (or in a player.gd script):

```gdscript
func _process(delta):
    var direction_x = Input.get_axis("ui_left", "ui_right")
    player.position.x += direction_x * 200 * delta
    
    if Input.is_action_just_pressed("ui_accept"):
        jump()
```

**You're ready for Chapter 5 when:** You can make something move with keys and connect a signal from a Timer or Button.

---

*Previous: [Chapter 3 — GDScript Fundamentals](03_gdscript_fundamentals.md) | Next: [Chapter 5 — Building Your First Game](05_first_game.md)*
