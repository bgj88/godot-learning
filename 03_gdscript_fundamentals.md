# Chapter 3 — GDScript Fundamentals

> **Prerequisites:** Chapter 2 complete — you understand how scripts attach to nodes and control them.
> **Time estimate:** 60–90 minutes
> **Goal:** Learn GDScript syntax in a Godot context, so every example connects directly to game behaviour.

---

## Why GDScript?

GDScript is Godot's built-in scripting language. It's:
- Python-inspired syntax (readable, whitespace-based)
- Tightly integrated with Godot's node/signal system
- Fast enough for almost everything you'll build
- Much easier to learn than C# for game-specific patterns

If you know Apex (and you do), you'll find GDScript familiar in concept but different in syntax. Both are object-oriented, both support typed variables, both have classes and methods. The main differences are in the small details.

---

## Variables and Types

### Basic Declaration

```gdscript
# Syntax: var name: Type = value
var health: int = 100
var speed: float = 200.0
var player_name: String = "Ben"
var is_alive: bool = true
```

### Type Inference

GDScript can infer types using `:=`:

```gdscript
var health := 100        # inferred as int
var speed := 200.0       # inferred as float
var name := "Ben"        # inferred as String
```

**Recommendation:** Use explicit types (`: int`, `: float`, etc.) for clarity. Type hints catch bugs early and make code easier to read.

### Variable Scope

Variables declared inside a function are local to that function. Variables declared at the top of the script (outside any function) are **member variables** — they persist for the lifetime of the node.

```gdscript
extends Node2D

var score: int = 0          # Member variable — lives as long as the node does
var player_name: String = "Ben"

func _ready():
    var temp_message := "Started!"   # Local — exists only inside _ready()
    print(temp_message)
    print(score)   # Fine — accessing member variable
```

**Comparison to Apex:** Same concept as instance variables vs. local variables in a method.

---

## Constants

Use `const` for values that never change:

```gdscript
const MAX_HEALTH = 100
const GRAVITY = 980.0
const TILE_SIZE = 32

# Constants can't be changed after declaration:
# MAX_HEALTH = 200   ← This would cause an error
```

By convention, constants are UPPER_SNAKE_CASE.

---

## Godot-Specific Types

These types are built into Godot and you'll use them constantly:

### `Vector2`

A 2D point or direction — has `x` and `y` components.

```gdscript
var pos: Vector2 = Vector2(100, 200)
var direction: Vector2 = Vector2(1, 0)  # Pointing right

# Useful constants:
Vector2.ZERO    # (0, 0)
Vector2.ONE     # (1, 1)
Vector2.UP      # (0, -1)  ← Note: Y increases downward in Godot
Vector2.DOWN    # (0, 1)
Vector2.LEFT    # (-1, 0)
Vector2.RIGHT   # (1, 0)

# Math:
var new_pos = pos + direction * 100  # Move 100 units in direction
var length = direction.length()       # Magnitude (1.0 for unit vectors)
var normalized = direction.normalized()  # Unit vector (same direction, length=1)
```

### `Color`

An RGBA colour value:

```gdscript
var c: Color = Color(1.0, 0.0, 0.0, 1.0)  # Full red, full opacity
var red: Color = Color.RED         # Built-in colour constant
var blue: Color = Color.BLUE
var transparent: Color = Color(1, 1, 1, 0)  # Fully transparent

# Assign to modulate to tint a node:
modulate = Color.GREEN
```

### `Rect2`

A rectangle defined by position and size:

```gdscript
var rect: Rect2 = Rect2(Vector2(0, 0), Vector2(100, 50))  # x, y, width, height
rect.size      # Vector2(100, 50)
rect.position  # Vector2(0, 0)
rect.end       # Vector2(100, 50) — bottom-right corner
```

### `NodePath`

A string-like type that references a node path:

```gdscript
var path: NodePath = ^"Sprite2D"        # ^ prefix = NodePath literal
get_node(^"Sprite2D")                   # Using NodePath
get_node("Sprite2D")                    # String also works (converted automatically)
```

You won't use `NodePath` directly much — `$Sprite2D` handles it for you.

---

## Functions

### Defining Functions

```gdscript
# Basic function
func greet():
    print("Hello!")

# With parameters
func move_to(x: float, y: float):
    position = Vector2(x, y)

# With return value
func get_distance_to(target: Vector2) -> float:
    return position.distance_to(target)

# With default parameter values
func take_damage(amount: int, source: String = "unknown"):
    health -= amount
    print("Took %d damage from %s" % [amount, source])
```

**Return type annotation (`-> float`):** Optional but highly recommended. It documents intent and helps catch bugs.

### Calling Functions

```gdscript
greet()
move_to(100, 200)
var dist = get_distance_to(Vector2(300, 400))
take_damage(10)              # source defaults to "unknown"
take_damage(20, "fireball")  # source = "fireball"
```

**Comparison to Apex:** Nearly identical syntax. Godot functions use `func` instead of access modifiers, and return types go after `->` instead of before the function name.

---

## Control Flow

### If / Elif / Else

```gdscript
if health <= 0:
    print("Dead!")
elif health < 30:
    print("Low health!")
else:
    print("Healthy")

# One-liner (only for very simple conditions):
if is_dead(): return
```

**Important:** Godot uses **indentation** to define code blocks (like Python). No curly braces. Get this wrong and you'll get confusing errors.

### Match (Switch)

```gdscript
var state: String = "running"

match state:
    "idle":
        print("Standing still")
    "running":
        print("Moving fast")
    "jumping":
        print("In the air")
    _:           # Default case (like 'else' or 'default:')
        print("Unknown state")
```

Match works with any type — strings, ints, enums. Use it when you have many discrete states.

---

## Loops

### For Loop

```gdscript
# Loop N times:
for i in range(5):    # i = 0, 1, 2, 3, 4
    print(i)

for i in range(1, 6): # i = 1, 2, 3, 4, 5
    print(i)

# Iterate over an array:
var enemies = ["goblin", "troll", "dragon"]
for enemy in enemies:
    print("Fighting: ", enemy)
```

### While Loop

```gdscript
var count: int = 0
while count < 5:
    print(count)
    count += 1
```

---

## Arrays

```gdscript
# Declaration
var inventory: Array = []
var scores: Array[int] = []     # Typed array (Godot 4)

# Adding elements
inventory.append("sword")
inventory.append("shield")
inventory.push_back("potion")   # Same as append

# Accessing
var first_item = inventory[0]
var last_item = inventory[-1]   # Negative index counts from end

# Size and checks
var count = inventory.size()
if inventory.is_empty():
    print("Nothing in inventory")
if "sword" in inventory:
    print("Has sword")

# Removing
inventory.erase("sword")        # Remove by value
inventory.remove_at(0)          # Remove by index

# Iterating
for item in inventory:
    print(item)
```

---

## Dictionaries

```gdscript
# Declaration
var stats: Dictionary = {}
var player_data = {
    "name": "Ben",
    "health": 100,
    "level": 1
}

# Accessing
var name = player_data["name"]
var level = player_data.get("level", 0)  # Safe access with default

# Adding/modifying
player_data["experience"] = 500
player_data["health"] = 80

# Checking
if "name" in player_data:
    print("Has a name")

# Iterating
for key in player_data:
    print(key, ": ", player_data[key])
```

**Comparison to Apex:** Similar to `Map<String, Object>` in Apex. Godot dictionaries are dynamically typed by default.

---

## The `delta` Parameter — Frame-Rate Independence

`_process(delta)` receives `delta` — the time in seconds since the last frame.

At 60 FPS: `delta ≈ 0.0167` (1/60)
At 30 FPS: `delta ≈ 0.0333` (1/30)
At 120 FPS: `delta ≈ 0.0083` (1/120)

### Why It Matters

```gdscript
func _process(delta):
    # ❌ BAD: speed depends on frame rate
    position.x += 5
    # At 60 FPS: moves 5 × 60 = 300 pixels/second
    # At 30 FPS: moves 5 × 30 = 150 pixels/second
    # Player moves at different speeds on different machines!

    # ✅ GOOD: speed is consistent regardless of frame rate
    position.x += speed * delta
    # At 60 FPS: moves speed × (1/60) × 60 = speed pixels/second
    # At 30 FPS: moves speed × (1/30) × 30 = speed pixels/second
    # Consistent on all machines.
```

**Rule:** Always multiply movement, rotation, and any time-based value by `delta` in `_process()`.

---

## Printing and Debugging

```gdscript
print("Simple message")
print("Health: ", health)          # Comma-separated — prints both
print("Position: ", position)      # Prints Vector2 as "(x, y)"

# String formatting
print("Health: %d" % health)                        # Integer
print("Speed: %.2f" % speed)                        # Float (2 decimal places)
print("Name: %s, HP: %d" % [player_name, health])  # Multiple values

# Print to debugger output — use a lot during development
# It all shows up in the Output tab at the bottom of the editor
```

**Tip:** `print()` is your best friend for debugging. Sprinkle it liberally, check the Output tab, remove it when done.

---

## Null Safety

Nodes and objects can be `null` — attempting to access a property or call a method on `null` crashes your game.

```gdscript
# Risky:
$Sprite2D.visible = false  # Crashes if Sprite2D doesn't exist

# Safe:
if $Sprite2D != null:
    $Sprite2D.visible = false

# Even safer — use 'is_instance_valid()':
if is_instance_valid(some_node):
    some_node.do_thing()
```

**When to worry about null:**
- When a node might not exist (optional children, dynamically added nodes)
- When you store node references and the node might be freed
- When you call `get_node()` with a path that might not exist

The `@onready` pattern (from Chapter 2) reduces null issues because the assignment happens after children are guaranteed to exist.

---

## Type Hints and Why They Help

GDScript is dynamically typed by default, but you can add type hints:

```gdscript
# Without type hints (valid but risky):
var health = 100
func take_damage(amount):
    health -= amount

# With type hints (recommended):
var health: int = 100
func take_damage(amount: int) -> void:
    health -= amount
```

**Benefits of type hints:**
1. Godot can detect type errors before you run the game
2. Autocompletion in the editor is more accurate
3. Code is self-documenting — you know what type each variable holds
4. Performance: Godot can optimize typed code better

**For node references:**
```gdscript
@onready var sprite: Sprite2D = $Sprite2D    # Typed reference
@onready var label: Label = $Label
```

This gives you full autocomplete on `sprite.` — the editor knows it's a Sprite2D.

---

## Brief Comparison to Apex

Since you know Apex, here are the key parallels:

| Apex | GDScript |
|------|----------|
| `Integer x = 100;` | `var x: int = 100` |
| `String name = 'Ben';` | `var name: String = "Ben"` |
| `Boolean isAlive = true;` | `var is_alive: bool = true` |
| `public void doThing() { }` | `func do_thing(): ...` |
| `public Integer getVal() { return x; }` | `func get_val() -> int: return x` |
| `if (x > 0) { }` | `if x > 0:` |
| `for (Integer i : list) { }` | `for i in list:` |
| `new MyClass()` | No constructor call — scene instancing handles this |
| `this.property` | `self.property` (or just `property`) |
| Semicolons required | No semicolons |
| Curly braces | Indentation |

The biggest mental shift: Godot code is **always attached to a node**. There's no standalone class that runs independently. Every script is a node.

---

## Assignment 3

**Goal:** Add a health system to your Player.

### Step 1: Add Member Variables

Open `player.gd` (or whatever you called your script from Chapter 2). Add health tracking:

```gdscript
extends Sprite2D

@export var spin_speed: float = 1.0
var health: int = 100
```

### Step 2: Add Functions

```gdscript
func take_damage(amount: int) -> void:
    health -= amount
    print("Took %d damage! Health is now: %d" % [amount, health])
    if is_dead():
        print("Player is dead!")

func is_dead() -> bool:
    return health <= 0
```

### Step 3: Call on Ready

```gdscript
func _ready():
    modulate = Color.RED
    take_damage(30)
    print("Is dead? ", is_dead())
```

Run the game. Check the Output tab. You should see:
```
Took 30 damage! Health is now: 70
Is dead? false
```

### Step 4: Display Health on a Label

In `_ready()`, make sure your Player.tscn still has a Label child. Then update the label each frame:

```gdscript
func _process(delta):
    rotation += spin_speed * delta
    
    # Update label text every frame with current health
    # %d formats the integer into the string
    $Label.text = "HP: %d" % health
```

Run it. You should see "HP: 70" displayed on each player (since all instances took 30 damage).

### Bonus: Take Damage Over Time

Instead of calling `take_damage(30)` once in `_ready()`, create a timer in the scene or use a variable:

```gdscript
var damage_timer: float = 0.0

func _process(delta):
    rotation += spin_speed * delta
    $Label.text = "HP: %d" % health
    
    # Take 1 damage every second
    damage_timer += delta
    if damage_timer >= 1.0:
        damage_timer = 0.0
        if not is_dead():
            take_damage(5)
```

Watch the health count down in real-time on screen. When it hits 0, it stops.

**You're ready for Chapter 4 when:** You're comfortable with variables, functions, if/else, and using `delta` in `_process`.

---

*Previous: [Chapter 2 — Scripts, Assets, and the Code↔Asset Link](02_scripts_and_assets.md) | Next: [Chapter 4 — Input and Signals](04_input_and_signals.md)*
