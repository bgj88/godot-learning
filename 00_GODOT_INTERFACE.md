# Navigating Godot — A Room-by-Room Tour

> **Prerequisites:** None. This is your orientation.
> **Time estimate:** 30–60 minutes
> **Goal:** Get comfortable with the Godot 4 editor before writing a single line of code.

---

## Installing Godot 4

1. Go to [https://godotengine.org/download](https://godotengine.org/download)
2. Download **Godot Engine 4.x** — the standard version (not .NET/Mono unless you specifically want C#)
3. It's a single executable — no installer required. Just unzip and run.
4. On macOS, you may need to right-click → Open the first time to bypass Gatekeeper.
5. On Windows, you can put it anywhere — your Desktop, a `Tools/` folder, wherever.

That's it. Godot is famously lightweight. The whole engine is under 100MB.

---

## The Project Manager

When you first launch Godot, you see the **Project Manager** — a list of all your Godot projects.

Key things here:
- **New Project** — creates a new project folder with the required `project.godot` config file
- **Import** — opens an existing project from disk
- **Edit** — opens the selected project in the editor
- **Run** — runs the selected project without opening the editor (useful later)

At the top, you'll also see version tabs: make sure you're on **Godot 4.x**.

### Creating Your First Project

1. Click **New Project**
2. Give it a name: `GodotLearning` or whatever makes sense
3. Choose a folder on disk (Godot creates a subfolder automatically)
4. **Renderer:** Select **Compatibility** for now — it works everywhere and is fine for 2D
5. Click **Create & Edit**

The editor opens. Welcome to your new home.

---

## The Main Editor Layout

The Godot editor looks busy at first glance. It's not — every panel has a clear job. Let's do a room-by-room tour.

```
┌─────────────────────────────────────────────────────────────────┐
│  MENU BAR + TOOLBAR (top)                                       │
├──────────────┬──────────────────────────────┬───────────────────┤
│              │                              │                   │
│  SCENE PANEL │        VIEWPORT              │    INSPECTOR      │
│  (top-left)  │        (center)              │    (right)        │
│              │                              │                   │
├──────────────┤                              ├───────────────────┤
│  FILESYSTEM  │                              │  NODE PANEL       │
│  PANEL       │                              │  (Signals/Groups) │
│  (bot-left)  │                              │                   │
├──────────────┴──────────────────────────────┴───────────────────┤
│  BOTTOM BAR: Output | Debugger | Audio | Animation | ...        │
└─────────────────────────────────────────────────────────────────┘
```

---

### 1. Scene Panel (Top-Left)

**What it is:** The **Scene Tree** — a live view of all the nodes in your currently open scene.

Every game object in Godot is a **node**, and nodes are arranged in a tree (parent/child hierarchy). This panel shows that tree.

- The top node is the **root** of your scene
- Child nodes are indented under their parents
- You can click any node to select it
- Right-clicking a node gives you options: Add Child Node, Rename, Delete, etc.
- The `+` button at the top adds a new child node to whatever is selected
- The eye icon toggles visibility; the lock icon prevents selection in the viewport

**Think of it like:** A file explorer, but for your game objects instead of files.

---

### 2. FileSystem Panel (Bottom-Left)

**What it is:** Your **project files** — every file in your project folder, accessible from inside the editor.

- `res://` is the root of your project (like `/` in a filesystem)
- Scenes are `.tscn` files
- Scripts are `.gd` files
- Images, sounds, and other assets live here too
- Double-clicking a `.tscn` opens it in the editor
- Double-clicking a `.gd` opens it in the script editor
- You can drag assets from here directly into the Inspector or Viewport

**Important:** Always move/rename files from inside the Godot FileSystem panel, not from your OS file browser. Godot tracks references internally — doing it outside breaks those links.

---

### 3. Viewport (Center)

**What it is:** The **visual editor** — where you see and arrange your scene.

- The blue/grey rectangle represents your game's visible area (the camera frame)
- You can click and drag nodes to reposition them
- The toolbar at the top of the viewport has move, rotate, and scale tools (or press W, E, R)
- Use the scroll wheel to zoom in/out
- Hold the middle mouse button (or Space + left-click) to pan
- The **2D / 3D / Script / AssetLib** tabs at the very top switch between views

The Script tab is where you write code — we'll live there a lot.

---

### 4. Inspector (Right)

**What it is:** The **property editor** — shows all configurable properties of the currently selected node.

- Click any node in the Scene panel → its properties appear here
- Change a value here → the change is immediately reflected in the viewport
- This is where you assign textures, set sizes, tweak physics settings, etc.
- Properties marked with a grey dot on the left have been modified from their default
- Click that dot to reset to default

**Key insight:** Everything you can do in the Inspector, you can also do in code. The Inspector is just a visual shortcut.

---

### 5. Node Panel (Bottom-Right, next to Inspector tab)

**What it is:** The **Signals and Groups** panel for the selected node.

Click the **Node** tab next to **Inspector** to see it.

- **Signals tab:** Lists all signals this node can emit (think: events it can fire). You connect signals here by double-clicking them.
- **Groups tab:** Lets you add this node to named groups (e.g., "enemies", "collectibles"). Groups let you batch-process nodes in code.

We'll use this heavily in Chapter 4.

---

### 6. Bottom Bar

A row of tabs along the bottom. Most important ones:

| Tab | What it does |
|-----|-------------|
| **Output** | Print statements and general log messages appear here. Your debugging best friend. |
| **Debugger** | Stack traces when your game crashes. Also has profiler and visual debugger tools. |
| **Audio** | Preview and manage audio buses (volume, effects). |
| **Animation** | The AnimationPlayer editor — create frame-by-frame or tweened animations. |
| **Shader Editor** | Write GLSL shaders. Ignore this for now. |

Click **Output** after running your game — any `print()` calls in your code show up there.

---

## The Toolbar (Top)

The top of the editor has a few critical controls:

- **Menu bar:** Scene, Project, Debug, Editor, Help — standard menus
- **Play buttons (top center):**
  - ▶ **Play** (F5) — runs the entire project (from the main scene)
  - 🎬 **Play Scene** (F6) — runs only the currently open scene
  - ⏸ **Pause** — pauses a running game
  - ⏹ **Stop** — stops the running game
- **2D / 3D / Script / AssetLib tabs** — switch editor modes
- **Renderer toggle** — top-right corner, shows current renderer

The **AssetLib** tab is Godot's built-in asset store — free demos, plugins, and starter packs. Worth exploring later.

---

## Running Your Game

1. Press **F5** (or click the ▶ play button)
2. If no main scene is set, Godot will ask you to choose one
3. Your game runs in a separate window
4. Press **F8** or close the window to stop
5. Check the **Output** tab for any print messages or errors

**F6** runs just the current scene — very useful when testing a specific scene without the full game flow.

---

## Saving Scenes

- **Ctrl+S** (Cmd+S on Mac) saves the current scene
- If the scene hasn't been saved before, it asks you where to save it
- Save scenes with `.tscn` extension (Godot does this automatically)
- Scene files live in your project folder — anywhere under `res://`

**Convention:** Keep scenes in a `scenes/` folder and scripts in a `scripts/` folder. Godot doesn't enforce this, but it keeps things tidy.

---

## Creating and Switching Scenes

**To create a new scene:**
1. Go to **Scene** menu → **New Scene**
2. Or press **Ctrl+N**
3. Choose a root node type when prompted (for 2D games, start with Node2D or a specific type)

**To open an existing scene:**
1. Double-click it in the FileSystem panel
2. Or use **Scene** menu → **Open Scene** (Ctrl+O)

**Multiple scenes can be open at once** — they appear as tabs at the top of the viewport.

---

## What NOT to Worry About Yet

Godot has a lot of panels and features. Here's what to actively ignore until later:

- **3D viewport** — you're making 2D games
- **Shader Editor** — advanced visual effects, not beginner territory
- **Import tab** — for customising how assets are imported (you won't need this yet)
- **Remote tab** (appears during play) — live scene inspector, useful later for debugging
- **Profiler/Network Profiler in Debugger** — performance tools for later
- **VisualScript** — deprecated in Godot 4, ignore completely
- **Tilemap editor** — useful eventually, not now

---

## Quick Reference: Keyboard Shortcuts

| Action | Shortcut |
|--------|----------|
| Run game | F5 |
| Run current scene | F6 |
| Stop game | F8 |
| Save scene | Ctrl+S |
| New scene | Ctrl+N |
| Open scene | Ctrl+O |
| Move tool | W |
| Rotate tool | E |
| Scale tool | R |
| Zoom to fit | Numpad 0 or V |
| Duplicate node | Ctrl+D |
| Delete node | Delete |
| Undo | Ctrl+Z |

---

## Assignment 0

**Goal:** Get your hands on every panel before writing any code.

1. **Install Godot 4** from [godotengine.org](https://godotengine.org)
2. **Create a new 2D project** — call it whatever you like
3. **Open the editor** and spend 5 minutes just clicking around:
   - Find all 5 panels described above
   - Look at the toolbar buttons
   - Open the Output, Debugger, and Animation tabs in the bottom bar
4. **Create your first scene:**
   - Go to Scene → New Scene
   - When asked for a root node, choose **Node2D**
   - Look at the Scene panel — you should see one node called "Node2D"
   - Click on it and look at what appears in the Inspector
5. **Save the scene** as `Main.tscn` (Ctrl+S → navigate to your project folder → save)
6. **Run it** with F5 — you'll see a black window. That's your game. It's empty, but it runs.
7. Stop it. Look at the Output tab. You should see some startup messages.

That's it. You haven't written any code, and that's fine. The goal is just to know where everything lives.

**You're ready for Chapter 1 when:** You can navigate to every panel without hunting for it.

---

*Next: [Chapter 1 — Nodes, Scenes, and the Scene Tree](01_nodes_and_scenes.md)*
