# Chapter 2 — Scripts, Assets, and the Code↔Asset Link

> **Prerequisites:** Chapter 1 complete — you've built `Player.tscn` and instanced it.
> **Time estimate:** 60–90 minutes
> **Goal:** Firmly establish how code connects to visual objects on screen. This is the chapter that makes everything click.

---

## The Problem This Chapter Solves

When you write code in most contexts, code operates on abstract data. When you write code in Godot, your code **is** the game object. It controls a live thing on screen.

This chapter is specifically about building that mental bridge — from "I typed some text in a file" to "that text is controlling a sprite that moves on screen."

---

## What Is a Script in Godot?

A **script** is a `.gd` file (GDScript) that you attach to a node.

The key word is **attach**. A script doesn't exist independently — it's fastened to a specific node, and when it runs, it **becomes** that node.

One script per node (though a node can inherit from other scripts). One node per script instance.

---

## How to Attach a Script

**Method 1: In the editor**
1. Click a node in the Scene panel to select it
2. Click the **scroll icon** (Add Script) in the top-right of the Scene panel toolbar
3. Or right-click the node → **Attach Script**
4. A dialog appears — choose the script language (GDScript), template (Empty or Default), and name
5. Click Create

**Method 2: Drag and drop**
- If you already have a `.gd` file, drag it from the FileSystem panel onto a node

When a script is attached, a small scroll icon appears next to the node in the Scene panel. Click it to open the script.

---

## The Anatomy of a GDScript File

Open any script and you'll see something like this:

```gdscript
extends Sprite2D

func _ready():
    pass

func _process(delta):
    pass
```

Let's break every line down.

---

### `extends Sprite2D`

This is the most important line in the file.

It means: **"This script is an extension of the Sprite2D node type."**

When this script is attached to a Sprite2D node and the game runs, the script and the node **merge into a single object**. The script gains all the properties and methods of Sprite2D (position, texture, modulate, etc.), and the node gains all the custom behaviour you write.

You're not writing code *about* a sprite. You are writing code that *is* the sprite.

**What `extends` maps to in other contexts:**
- In Java/C#/Apex: this is like `class MyPlayer extends Sprite2D { ... }`
- The node type in the extends line should match the type of node the script is attached to

If you attach this script to a Node2D instead of a Sprite2D, Godot will give you an error. The extends must match (or be a parent class of) the node type.

---

### `func _ready()`

This function is **called once, automatically, when the node enters the scene**.

"Enters the scene" means: the scene loads, or this node is added to the tree with `add_child()`.

Use `_ready()` for:
- Setting up initial state
- Getting references to other nodes
- Starting timers
- Anything that should happen once at the beginning

```gdscript
func _ready():
    print("Player is ready!")
    position = Vector2(100, 200)  # Start at this position
```

---

### `func _process(delta)`

This function is **called every frame** — typically 60 times per second (or whatever the game's FPS is).

`delta` is the time in seconds since the last frame. At 60 FPS, delta ≈ 0.0167. Use it to make movement **frame-rate independent** (more on this in Chapter 3).

Use `_process()` for:
- Continuous movement
- Checking input
- Updating UI
- Anything that needs to happen every frame

```gdscript
func _process(delta):
    position.x += 100 * delta  # Move right at 100 pixels/second, regardless of FPS
```

---

## ⚡ THE KEY MENTAL MODEL

> **The script IS the node. When you write `extends Sprite2D`, your script becomes the Sprite2D node it's attached to.**

This means:
- You don't need to "get a reference to the sprite" — you ARE the sprite
- Node properties are directly accessible as if they were variables in your script
- `self` refers to the node itself

### Properties You Can Access Directly

When your script `extends Sprite2D`, you can read and write these properties directly:

```gdscript
extends Sprite2D

func _ready():
    # These are all properties of the Sprite2D node this script is attached to:
    position = Vector2(200, 300)     # Move the sprite to (200, 300)
    rotation = 1.5                   # Rotate it (in radians)
    scale = Vector2(2.0, 2.0)        # Double its size
    visible = false                  # Hide it
    modulate = Color.RED             # Tint it red
    modulate.a = 0.5                 # Make it 50% transparent
    
    # position is a Vector2, so you can access its components:
    position.x += 50                 # Move right by 50 pixels
    position.y -= 30                 # Move up by 30 pixels
```

You didn't write `sprite.position` — just `position`. Because you ARE the sprite.

---

## Referencing Other Nodes

Your script IS one node, but you often need to interact with *other* nodes in the scene.

### `$NodeName` — The Shorthand

The `$` operator is shorthand for `get_node("NodeName")`. It finds a child node by name.

```gdscript
extends CharacterBody2D

func _ready():
    # This script is on CharacterBody2D
    # But we want to change the Sprite2D child's texture:
    $Sprite2D.texture = preload("res://icon.svg")
    
    # Or change a Label child's text:
    $Label.text = "Hello!"
    
    # Or access a nested child:
    $UI/HealthBar.value = 100    # Use / for nested children
```

The `$` path is relative to the node the script is on. If you have:
```
CharacterBody2D  ← script is here
├── Sprite2D
└── CollisionShape2D
```
Then `$Sprite2D` finds the Sprite2D child.

### `@onready` — Caching References

Calling `$Sprite2D` every frame is slightly inefficient. More importantly, it can fail if called in `_init()` before children exist. The idiomatic pattern is to cache the reference:

```gdscript
extends CharacterBody2D

@onready var sprite: Sprite2D = $Sprite2D
@onready var label: Label = $Label

func _ready():
    sprite.modulate = Color.BLUE   # Use the cached reference
    label.text = "Ready!"

func _process(delta):
    sprite.rotation += 0.01        # Fast — no node lookup each frame
```

`@onready` means: "assign this variable when `_ready()` runs" — at which point all children exist.

Think of it like lazy initialisation in Apex: the value is set when the class is fully initialised, not during construction.

---

## Referencing Assets from Code

Assets are files: images, sounds, fonts. You load them by their `res://` path.

### `load()` vs `preload()`

```gdscript
# load() — happens at runtime when this line executes
var texture = load("res://assets/player.png")

# preload() — happens at compile time, before the game starts
# Preferred: no runtime hitching, and Godot validates the path exists
var texture = preload("res://assets/player.png")
```

**Always prefer `preload()` for assets you know you'll need.** Use `load()` only when the path is dynamic (determined at runtime).

### Assigning Assets to Nodes

```gdscript
extends Sprite2D

func _ready():
    # Assign a texture directly to this Sprite2D (self)
    texture = preload("res://icon.svg")
    
    # Assign a texture to a child Sprite2D
    $Sprite2D.texture = preload("res://assets/enemy.png")
```

### The `res://` Path

`res://` is the root of your project. It maps to wherever your `project.godot` file lives on disk.

```
Project folder/
├── project.godot
├── icon.svg          → res://icon.svg
├── scenes/
│   └── Player.tscn   → res://scenes/Player.tscn
└── assets/
    └── player.png    → res://assets/player.png
```

Always use `res://` paths in code — never absolute disk paths. Godot's `res://` works on all platforms.

---

## Exported Variables — The Bridge Between Code and the Inspector

This is one of the most powerful features in Godot, and it's deceptively simple.

The `@export` annotation makes a variable appear in the **Inspector** — where you can change its value without touching the code.

```gdscript
extends Sprite2D

@export var speed: float = 200.0
@export var health: int = 100
@export var player_name: String = "Hero"
@export var sprite_texture: Texture2D
```

When you add `@export`, you'll see those variables appear in the Inspector panel when that node is selected. You can type different values there, and those values override the defaults in code.

### Why This Matters

Without `@export`:
- To change the player's speed, you edit the code: find the file, find the line, change `200.0` to `150.0`, save, test.

With `@export`:
- To change the player's speed, you click the node in the editor, see "Speed: 200.0" in the Inspector, type `150.0`, done.

This is the workflow for tuning game feel. Designers and developers iterate much faster when values live in the Inspector.

### Exporting Node References

You can also export references to other nodes:

```gdscript
@export var target: Node2D  # Drag any Node2D here in the Inspector
```

Or export a texture that you can assign in the Inspector rather than in code:

```gdscript
@export var player_texture: Texture2D

func _ready():
    texture = player_texture  # Apply whatever was assigned in the Inspector
```

---

## A Worked Example: Sprite That Changes Colour on Start

Let's put it all together. Here's a Sprite2D that:
1. Has its texture set by code
2. Prints a message when ready
3. Changes colour when the game starts
4. Spins slowly

```gdscript
extends Sprite2D

# Exported — change these in the Inspector without touching code
@export var tint_color: Color = Color.CYAN
@export var spin_speed: float = 1.0  # Radians per second

func _ready():
    # 'texture' is a property of Sprite2D — we ARE a Sprite2D, so access it directly
    texture = preload("res://icon.svg")
    
    # 'modulate' tints the sprite — Color.WHITE is no tint (default)
    modulate = tint_color
    
    print("Sprite is ready at position: ", position)

func _process(delta):
    # Rotate slowly — 'rotation' is in radians
    # We multiply by delta to keep speed consistent regardless of frame rate
    rotation += spin_speed * delta
```

Save this script, attach it to a Sprite2D node, run the game. You'll see a cyan spinning Godot icon.

Now click the node in the editor. In the Inspector, you should see "Tint Color" and "Spin Speed". Change Tint Color to red. Run again. Red spinning icon — no code changes needed.

**This is the code↔asset link in action.** You wrote code, but the values that drive the visual result are editable from the Inspector.

---

## The Full Picture: How Code Connects to Screen

Let's trace the complete chain:

```
1. A .tscn file describes a tree of nodes (Sprite2D, CharacterBody2D, etc.)

2. You attach a .gd script to a node. The script 'extends' that node type.

3. When the game runs, Godot creates instances of those nodes in memory.

4. The script and node merge — the script IS the node.

5. Properties like 'position', 'texture', 'modulate' directly control what
   appears on screen, in real-time.

6. 'texture = preload("res://icon.svg")' loads an image file from disk
   and assigns it to the Sprite2D's texture slot.
   
7. Changing 'position' in _process() moves the sprite every frame.

8. The @export annotation makes values editable in the Inspector,
   creating a two-way link between code and the editor.
```

There's no mystery. No hidden layer. The code directly controls the node, the node directly controls what's on screen.

---

## Common Mistakes (and Why They Happen)

### "My node reference returns null"

```gdscript
var sprite = $Sprite2D   # WRONG: in _init() or at top level, children don't exist yet

@onready var sprite = $Sprite2D  # RIGHT: assigned when _ready() runs, children exist
```

### "I changed the texture in code but nothing changed"

Make sure you're changing it on the right node. If your script is on `CharacterBody2D`, but the `Sprite2D` is a child, you need `$Sprite2D.texture = ...`, not `texture = ...` (because `CharacterBody2D` doesn't have a texture property).

### "My @export variable shows in the Inspector but does nothing"

You exported the variable, but you haven't used it anywhere in code. Exporting just makes it visible in the Inspector — you still need to write code that reads the variable and does something with it.

---

## Assignment 2

**Goal:** Use scripts to control the visual appearance of your Player node.

### Step 1: Attach a Script to Player

1. Open `Player.tscn` from Chapter 1
2. The root node should be a Sprite2D named `Player`
3. Right-click `Player` in the Scene panel → **Attach Script**
4. Template: Empty, Language: GDScript, name it `player.gd` (or keep the default)
5. Click Create

### Step 2: Make It Tint Red on Start

In the script, write:

```gdscript
extends Sprite2D

func _ready():
    modulate = Color.RED
```

Run the game (open `Main.tscn` first, or just run `Player.tscn` directly with F6). All three Player instances should be tinted red.

### Step 3: Make It Spin

Add a `_process` function:

```gdscript
func _process(delta):
    rotation += 0.01
```

Run it. The player spins. (It's fast — we'll fix that next.)

### Step 4: Add an Exported Spin Speed

Replace the hardcoded `0.01` with an exported variable:

```gdscript
extends Sprite2D

@export var spin_speed: float = 0.01

func _ready():
    modulate = Color.RED

func _process(delta):
    rotation += spin_speed
```

Now:
1. Save the script
2. Go to `Main.tscn`
3. Click one of the Player instances in the Scene panel
4. Look at the Inspector — you should see "Spin Speed" under "Player"
5. Change it to `0.05`
6. Click a different Player instance — it still shows `0.01`
7. Run the game — one player spins faster than the others

**What you should notice:** Each instance has its own copy of the exported variable. You're controlling individual instances through the Inspector, with no code changes.

### Bonus: Use `delta` for frame-rate independence

```gdscript
@export var spin_speed: float = 1.0  # Now in radians per second (sensible unit)

func _process(delta):
    rotation += spin_speed * delta
```

`1.0` radians/second = about one full rotation every 6 seconds. Change `spin_speed` to `6.28` in the Inspector and it spins about once per second (2π radians = one full circle).

**You're ready for Chapter 3 when:** You understand why `rotation += spin_speed * delta` is better than `rotation += 0.01`.

---

*Previous: [Chapter 1 — Nodes, Scenes, and the Scene Tree](01_nodes_and_scenes.md) | Next: [Chapter 3 — GDScript Fundamentals](03_gdscript_fundamentals.md)*
