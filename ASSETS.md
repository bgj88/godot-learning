# Finding and Generating Placeholder Assets

> **Purpose:** You shouldn't let "I don't have good art" block you from learning mechanics. This guide covers every option, from zero-effort to making your own.

---

## The Right Mindset

While learning, **art is the last thing you should worry about**. A spinning coloured rectangle is a valid player sprite. The Godot icon is a valid enemy. Real games are prototyped with programmer art first — professional artists come in later.

That said, working with real assets does help the learning stick. Here's every option.

---

## Option 1: Godot Built-ins (Zero Effort)

Godot ships with a few built-in assets that are always available in every project.

### The Godot Icon

```
res://icon.svg
```

This is always there. You've already been using it. It's small, has a transparent background, and works fine for testing mechanics.

```gdscript
texture = preload("res://icon.svg")
```

### PlaceholderTexture2D

A Godot resource that generates a solid-coloured rectangle — no image file needed.

1. In the Inspector → Texture slot → click dropdown → select **New PlaceholderTexture2D**
2. Set the `Size` property to whatever dimensions you want (e.g., 64×64)
3. It shows as a grey-and-purple checkerboard — immediately visible and useful

Or in code:
```gdscript
var placeholder = PlaceholderTexture2D.new()
placeholder.size = Vector2(64, 64)
$Sprite2D.texture = placeholder
```

### ColorRect Node

If you just need a coloured box, skip Sprite2D entirely:

1. Add a **ColorRect** node instead of Sprite2D
2. Set `Color` and `Size` in the Inspector
3. Done — instant coloured rectangle, no asset needed

---

## Option 2: Kenney.nl — The Best Free Asset Source

**URL:** [https://kenney.nl](https://kenney.nl)

Kenney is a one-person operation that has produced hundreds of high-quality game asset packs, all released under **CC0 (Creative Commons Zero)** — meaning you can use them for anything, forever, with zero attribution required.

### Recommended Starter Packs

| Pack | What's in it | Good for |
|------|-------------|----------|
| **Platformer Pack Redux** | Characters, tiles, backgrounds, UI | Side-scrolling games |
| **Top Down Tanks** | Tank sprites, bullets, terrain tiles | Top-down shooters |
| **Puzzle Pack 2** | Gems, tiles, UI elements | Puzzle games |
| **Sci-Fi RTS** | Spaceships, planets, effects | Space games |
| **Input Prompts** | Keyboard key images, controller buttons | Tutorial UI |
| **Game Icons** | 300+ game icons | HUD elements |

### How to Use Kenney Assets in Godot

1. Download the pack (usually a `.zip`)
2. Unzip and find the PNG files you want
3. Drag them into your Godot project's FileSystem panel (or copy to the project folder)
4. They appear under `res://` and are ready to use

All Kenney assets are pre-sized and named logically. Most use transparent backgrounds. Pixel art packs are typically 16×16 or 64×64.

---

## Option 3: itch.io Free Assets

**URL:** [https://itch.io/game-assets/free](https://itch.io/game-assets/free)

itch.io has a massive collection of free game assets contributed by independent artists.

**How to find good ones:**
- Filter by **Free** (already on the /free page)
- Filter by tag: **2D**, **Pixel Art**, **Top Down**, **Platformer**
- Sort by **Most Downloads** or **Highest Rated**

**License check:** Always read the license before using. Most are free for personal use; some require attribution. Look for "CC0" or "Public Domain" for no-strings-attached use.

**Popular finds:**
- "Tiny Dungeon" — complete roguelike tileset
- "0x72 DungeonTilesetII" — popular dungeon tiles
- Many character and enemy sprite sheets with animations

---

## Option 4: OpenGameArt.org

**URL:** [https://opengameart.org](https://opengameart.org)

Community-contributed assets focused on open licensing. Strong selection of:
- Music and sound effects (excellent source for audio)
- Spritesheets with multiple animation frames
- Backgrounds and tilesets

**Best for:** Audio. OGA has a strong music and SFX library. Kenney is usually better for art.

Filter by license — CC0 and CC-BY are the easiest to use.

---

## Option 5: AI-Generated Art

Great for quick placeholder sprites that look better than programmer art.

### Free Options

**Bing Image Creator (Microsoft):**
- [https://www.bing.com/images/create](https://www.bing.com/images/create)
- Free, powered by DALL-E
- Good prompt: `"pixel art game sprite, [character description], transparent background, 64x64, top-down view, white background"`

**Stable Diffusion (local, free):**
- Run locally via [Automatic1111 WebUI](https://github.com/AUTOMATIC1111/stable-diffusion-webui) or [ComfyUI](https://github.com/comfyanonymous/ComfyUI)
- Complete control, no usage limits
- Steeper setup

### Prompt Tips for Sprites

```
pixel art game sprite, small robot character, white background, 
simple design, game asset, top-down view, 32x32 pixels

pixel art enemy, green slime, transparent background, 
cute, 2D game, side-scrolling style

retro 8-bit style spaceship, simple sprite, white background, 
top-down view, game asset, single character
```

### Cleaning Up Backgrounds

AI art rarely has clean transparent backgrounds. Fix them:
- **remove.bg** (web app, free tier) — auto-removes backgrounds
- **GIMP** (free) — use the "Fuzzy Select" tool to select and delete the background
- **Photopea** (web-based Photoshop) — free, no install

---

## Option 6: Make Your Own Pixel Art

Pixel art is one of the most achievable DIY art styles. A 16×16 or 32×32 sprite can be made in 30 minutes.

### Tools

| Tool | Cost | Platform | Notes |
|------|------|----------|-------|
| **Aseprite** | ~$20 (or free from source) | Win/Mac/Linux | Best-in-class pixel art tool |
| **Libresprite** | Free | Win/Mac/Linux | Free fork of older Aseprite |
| **Pixilart** | Free | Web browser | No install, good for learning |
| **Piskel** | Free | Web browser | Simple, works well |

### Aseprite from Source (Free)

Aseprite's source code is open — you can compile it for free. The [GitHub README](https://github.com/aseprite/aseprite/blob/main/INSTALL.md) has instructions for each OS.

### Tips for Beginner Pixel Art

1. **Start small.** 16×16 or 32×32 forces you to make clear design decisions
2. **Limited palette.** Pick 4–8 colours and stick to them. Use [Lospec](https://lospec.com/palette-list) for pre-made palettes
3. **Outlines first.** Draw the silhouette, then fill in details
4. **Import settings:** In Godot, for pixel art, set the import filter to **Nearest** (not Linear) — this prevents blurry scaling
   - In FileSystem panel, click the image → Import tab (top-center) → Change filter to Nearest → Reimport

---

## Option 7: Godot Asset Library (In-Editor)

Godot has a built-in asset library with free plugins, demos, and complete starter projects — all downloadable from inside the editor.

**How to use:**
1. Open Godot editor
2. Click the **AssetLib** tab at the top center (between 3D and Script)
3. Browse or search
4. Click a project → **Download** → **Install**

**Search terms to try:**
- "starter" — complete beginner-friendly projects
- "platformer demo" — playable example with source
- "godot beginner" — projects with learning focus
- "2D shooter demo"

These come with full source code — great for seeing how things are structured by experienced developers.

---

## Sound and Music

### Sound Effects

**freesound.org** — [https://freesound.org](https://freesound.org)
- Huge library of community-contributed sounds
- Many CC0 and CC-BY licenses
- Search for exactly what you need: "jump", "coin", "explosion", "game over"
- **Filter by license** — click the CC0 filter to only see fully free sounds

**Kenney Game Assets (Audio)**
- kenney.nl also has audio packs — all CC0
- Packs like "Interface Sounds", "Impact Sounds", "Sci-Fi Sounds"

### Music

**Incompetech** — [https://incompetech.com](https://incompetech.com)
- Free music by Kevin MacLeod (prolific game music composer)
- License: CC BY — requires attribution ("Music by Kevin MacLeod")
- Huge variety: chiptune, adventure, tension, victory

**itch.io Music Packs**
- Many free music packs from indie composers
- Filter: free + music + game

---

## Practical Workflow for Learning

Don't get stuck in asset procurement. Follow this progression:

### Phase 1: Pure Mechanics (Use Built-ins)
- Use `res://icon.svg` for everything
- Use `ColorRect` where shapes are more intuitive
- Focus entirely on getting the mechanic working

### Phase 2: Visual Polish (Use Kenney)
- Download one Kenney pack that fits your game type
- Swap out the placeholder icons for actual sprites
- This is when the game starts to "feel" like a game

### Phase 3: Custom Art (If Motivated)
- Make simple sprites in Aseprite or Pixilart
- Even badly drawn sprites are more satisfying than someone else's
- It's optional — plenty of shipped games use Kenney assets

---

## Using Assets in Godot: Quick Reference

```gdscript
# Load at runtime (path determined at runtime)
var tex = load("res://assets/player.png")

# Preload at compile time (path must be known, preferred)
var tex = preload("res://assets/player.png")

# Assign to a Sprite2D
$Sprite2D.texture = preload("res://assets/player.png")

# Load a sound into an AudioStreamPlayer
$AudioStreamPlayer.stream = preload("res://audio/jump.wav")
$AudioStreamPlayer.play()
```

### Import Settings for Pixel Art

To keep pixel art crisp (not blurry) when scaled:
1. Click the image in the FileSystem panel
2. Click the **Import** tab in the top bar
3. Change **Filter** from `Linear` to `Nearest`
4. Click **Reimport**

---

## Summary Recommendation

For learning Godot mechanics (which is what you're doing), this is the fastest path:

1. **Start with `icon.svg`** — it's right there, use it
2. **Grab one Kenney pack** when you want things to look nicer
3. **Use freesound.org** when you want audio
4. **Don't stress the art** — the mechanics are what you're learning

The best game you never ship is worse than the ugly game you actually built. Build first, beautify second.

---

*Back to: [Chapter 5 — Building Your First Game](05_first_game.md)*
