# Chapter 1 — Nodes, Scenes, and the Scene Tree

> **Prerequisites:** Assignment 0 complete — Godot installed, editor familiar.
> **Time estimate:** 60–90 minutes
> **Goal:** Build the core mental model of how Godot organises everything in your game.

---

## The Most Important Thing to Understand

Before any code, before any art, before anything else — you need to understand one idea:

> **In Godot, everything is a node. Every scene is a tree of nodes.**

That's the whole engine. Once this clicks, everything else makes sense.

---

## What Is a Node?

A **node** is the atomic building block of a Godot game. Think of it like a Lego brick.

Every node:
- Has a **type** (which determines what it can do)
- Has a **name** (so you can find it in code)
- Can have **properties** (configurable in the Inspector)
- Can have **child nodes** (forming a tree)
- Can have a **script** attached to it (adding custom behaviour)

On its own, a single node doesn't do much. The power comes from combining nodes together in a tree.

---

## Common Node Types You'll Use

Godot has hundreds of node types. Here are the ones you'll use constantly:

### `Node2D`
The base node for 2D games. Everything 2D ultimately inherits from this.
- Has `position`, `rotation`, and `scale` properties
- Doesn't draw anything by itself — it's a container/parent
- Use it when you need a group of things that move together

### `Sprite2D`
Displays an image (texture) on screen.
- Has a `Texture` property — drag an image here to display it
- Inherits from Node2D, so it has position/rotation/scale too
- This is how you put art in your game

### `CollisionShape2D`
Defines the physical shape of an object for collision detection.
- Doesn't draw anything visible by default (you can toggle it in debug mode)
- Needs to be a child of a physics body (CharacterBody2D, RigidBody2D, etc.)
- Common shapes: RectangleShape2D, CircleShape2D, CapsuleShape2D

### `CharacterBody2D`
A physics body designed for **player-controlled characters**.
- You move it with code using `move_and_slide()`
- Handles collision detection — it won't fall through floors (when set up correctly)
- Does NOT have gravity by default — you implement gravity in your script
- Use this for: player characters, enemies with custom movement

### `RigidBody2D`
A physics body controlled by the **physics engine** — gravity, forces, collisions.
- You don't move it directly; you apply forces and the engine does the rest
- Use this for: falling objects, bouncing balls, debris

### `Area2D`
Detects when other objects overlap with it, but doesn't physically collide.
- Fires signals like `body_entered` and `body_exited`
- Use this for: collectibles, damage zones, triggers, sensors

### `Label`
Displays text on screen.
- Set the `text` property to change what it shows
- Has font, size, colour, and alignment settings in the Inspector

### `Timer`
Fires a `timeout` signal after a set amount of time.
- `wait_time` property — how long before it fires (in seconds)
- `one_shot` — if true, fires once and stops; if false, repeats
- You start it with `start()` and stop it with `stop()`
- Use this for: spawning enemies, cooldowns, countdowns

---

## What Is a Scene?

A **scene** is a saved tree of nodes — a reusable blueprint.

Think of a scene like a class definition in OOP. Just as a class describes what an object is without being the object itself, a scene file (`.tscn`) describes what a game object is without being an active game object.

Some scenes represent **entire levels** (a big tree with a background, platforms, enemies, a HUD). Some represent **individual objects** (a single enemy with its sprite and collision shape). Some represent **UI elements** (a health bar, a menu screen).

The key insight: **scenes can be nested inside other scenes.** This is how you build complexity from simple parts.

---

## The Scene Tree

When your game runs, Godot builds a **Scene Tree** — the live, active hierarchy of all nodes currently in your game.

```
SceneTree (the engine itself)
└── Root (a Window node)
    └── Game (your main scene)
        ├── Background (Sprite2D)
        ├── Player (CharacterBody2D)
        │   ├── Sprite2D
        │   └── CollisionShape2D
        └── HUD (CanvasLayer)
            └── ScoreLabel (Label)
```

A few rules about the tree:
- Every node has exactly **one parent** (except the root)
- A node can have **any number of children**
- **Transforms inherit downward:** if you move a parent, all its children move with it
- **Visibility inherits downward:** hiding a parent hides all children
- Nodes are processed top-to-bottom, then children, in each frame

---

## Parent-Child Relationships and Transform Inheritance

This is crucial and trips up beginners constantly.

When you set a node's `position`, you're setting it **relative to its parent**.

```
Player (position: 200, 300)
└── Sprite2D (position: 0, 0)    ← appears at (200, 300) in the world
└── Label (position: 0, -40)     ← appears at (200, 260) in the world
```

If you move `Player` to `(400, 300)`, both the Sprite2D and Label move with it automatically — you never touch them. This is the whole point of the parent-child relationship.

**Rule of thumb:** Put nodes under a parent when they should move/rotate/scale together as a unit.

---

## The Difference Between a `.tscn` File and a Node Instance

This is the part that confuses people who come from other engines.

- A `.tscn` file is **data on disk** — a description of a tree of nodes. It doesn't exist in your game until you put it there.
- A **node instance** is **a live object in memory** — created when the scene is loaded or instanced.

You can have **one `.tscn` file** and **ten instances** of it running simultaneously. Each instance is independent. Changing one doesn't affect the others.

The `.tscn` file is the cookie cutter. Instances are the cookies.

---

## Instancing — The Big Idea

**Instancing** means: "take this scene file and create a live copy of it in another scene."

This is how you put the same thing in your game multiple times without duplicating work:

- You make `Enemy.tscn` once (the enemy's design)
- You instance it 20 times in `Level.tscn` (20 live enemies)
- You change `Enemy.tscn` once — all 20 instances update automatically

In the editor, you instance a scene by:
1. Clicking the **chain-link icon** (Instance Child Scene) in the Scene panel toolbar
2. Or dragging a `.tscn` file from the FileSystem panel into the Scene panel

In code, you instance a scene like this:
```gdscript
var enemy_scene = preload("res://scenes/Enemy.tscn")
var new_enemy = enemy_scene.instantiate()
add_child(new_enemy)
```

We'll cover the code version in later chapters.

---

## Real-World Analogies

These analogies help — pick whichever clicks for you:

### LEGO Analogy
- **Nodes** = individual LEGO bricks (each has a type and properties)
- **Scenes** = a LEGO set (a defined assembly of bricks with instructions)
- **Instancing** = stamping out copies of that set — you can have 5 copies of the same LEGO set assembled, each independent

### OOP Analogy (since you know Apex)
- **Node type** = a class (defines what the thing can do)
- **Scene** = a prefab or template class with specific configuration
- **Node instance** = an object (a live instantiation of that class)
- **Instancing a scene** = calling `new MyClass()` — creating a live object from the definition

### Architecture Analogy
- **Scene file** = architectural blueprint (describes the building, not the building itself)
- **Instance** = an actual building constructed from that blueprint

---

## The Key Mental Model: Scene as File AND Object

> **A scene is both a file on disk AND a live object in your game. When you instance it, Godot reads the file and creates a fresh, independent copy in memory.**

This is why you can:
- Edit a scene file and have every instance of it update
- Modify an instance's properties without affecting other instances or the file
- Nest scenes inside scenes to build complex games from simple pieces

---

## A Practical Walk-Through

Let's trace what happens when you build a game with a player and enemies.

**You create:**
1. `Player.tscn` — a CharacterBody2D with a Sprite2D and CollisionShape2D child
2. `Enemy.tscn` — similar setup with different art and a different script
3. `Level.tscn` — a Node2D with Background, one instance of Player, and five instances of Enemy

**What exists on disk:**
```
res://scenes/Player.tscn
res://scenes/Enemy.tscn
res://scenes/Level.tscn
```

**What exists when the game runs:**
```
Level (live Node2D instance)
├── Background (live Sprite2D)
├── Player (live CharacterBody2D — from Player.tscn)
└── Enemies (live Node2D group)
    ├── Enemy (live CharacterBody2D — instance 1 of Enemy.tscn)
    ├── Enemy (live CharacterBody2D — instance 2 of Enemy.tscn)
    ├── Enemy (live CharacterBody2D — instance 3 of Enemy.tscn)
    ├── Enemy (live CharacterBody2D — instance 4 of Enemy.tscn)
    └── Enemy (live CharacterBody2D — instance 5 of Enemy.tscn)
```

Five enemies in the game. One `Enemy.tscn` file. That's instancing.

---

## Modifying an Instanced Scene

When you instance a scene and change a property on the instance, that change is **local to that instance only**.

Example: You have `Enemy.tscn` with a red sprite. In `Level.tscn`, you instance it and change the colour to blue on that one instance. The `Enemy.tscn` file still has a red sprite. Other instances are still red. Only that one instance is blue.

This is incredibly useful — you can create variants from the same base scene.

---

## Assignment 1

**Goal:** Create your first multi-scene setup with instancing.

### Step 1: Create `Player.tscn`

1. Go to **Scene → New Scene**
2. When prompted for a root node, search for and choose **Sprite2D**
3. Rename the node to `Player` (click it in the Scene panel, then press F2 or double-click)
4. In the **Inspector**, find the `Texture` property
   - Click the empty slot next to Texture
   - Click **Load** and navigate to `res://icon.svg` (the Godot icon — it's always there)
   - Or drag `icon.svg` from the FileSystem panel directly onto the Texture slot
5. Add a child node: right-click `Player` in the Scene panel → **Add Child Node** → search for **Label** → click Add
6. In the Inspector (with Label selected), set `Text` to `"Player"`
7. With the Label still selected, use the move tool (W) in the Viewport to position it above the sprite, or type a `Position` offset directly in the Inspector (e.g., `-40` on Y to move it up)
8. **Save the scene:** Ctrl+S → save as `Player.tscn` (create a `scenes/` folder if you like)

### Step 2: Create `Main.tscn`

1. **Scene → New Scene**
2. Root node: **Node2D**, rename to `Main`
3. Add `Player.tscn` as an instance — three ways to do this:
   - Click the **chain-link icon** in the Scene panel toolbar → navigate to `Player.tscn`
   - Or drag `Player.tscn` from FileSystem into the Scene panel
   - Or drag it into the Viewport directly
4. You should see a Player instance appear in the Scene panel as a child of Main
5. With that Player instance selected, use the move tool to position it
6. **Add two more:** repeat — drag `Player.tscn` in two more times
7. Position all three Player instances at **different spots** in the viewport
8. Save as `Main.tscn`

### Step 3: Run it

1. With `Main.tscn` open, press **F6** (run current scene)
2. Or press **F5** and set Main.tscn as the main scene when prompted
3. You should see three Godot icons, each with a "Player" label, positioned differently

**What you should observe:**
- All three players show the same art — because they're all instances of the same `Player.tscn`
- They're in different positions — because you moved each instance independently

**Bonus:** Go back to `Player.tscn`, change the Label text to `"Hero"`, save it. Switch back to `Main.tscn` and run. All three instances should now say `"Hero"` — you changed the template, all copies updated.

**You're ready for Chapter 2 when:** You understand why all three players updated when you edited `Player.tscn`.

---

*Previous: [Navigating Godot](00_GODOT_INTERFACE.md) | Next: [Chapter 2 — Scripts, Assets, and the Code↔Asset Link](02_scripts_and_assets.md)*
