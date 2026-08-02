# GBS Spawn Pool Actor Plugin

Spawn actors at runtime on the Game Boy — where actors can't actually be created — by
recycling a **pool of pre-placed scene actors**. One event does the engine part:

**Spawn Actor From Pool** positions and activates the next inactive actor of a pool and
writes its actor index to a variable (**255** = no free actor). Everything else —
timing, velocity, movement, spawn point, randomness, on/off — is plain scripting.

Works in every scene type (GBS 4.3.0). No stock engine files are overridden, so it is
compatible with any other plugin. Pairs well with the Dynamic Actor Plugin (give
spawned actors always-on behaviors) and actor-by-index plugins (configure the spawned
actor via the returned index), but requires neither.


https://github.com/user-attachments/assets/2a57740a-d4d5-4352-9805-f5d923d2a329


## Usage

1. **Make the pool**: place N actors consecutively (created one after another) in the
   scene. Don't mark them pinned or persistent. In each pool actor's *On Init*, set up
   whatever the spawned actor should do (e.g. Dynamic Actor behavior + velocity, or
   nothing for plain actors), then **Deactivate Actor** — the setup survives
   deactivation, so spawned actors resume it.
2. **Spawn from any script**: call **Spawn Actor From Pool** with the first pool actor,
   the pool size, and the X/Y position in pixels.
3. Spawned actors **return to the pool automatically** when the engine deactivates them
   off screen (single-screen scenes never deactivate on-screen actors — deactivate them
   from a script when they're done instead).
4. **Per-spawn configuration** (when spawns differ): read the spawned index from the
   result variable and drive actor-by-index events with it.

## Recipes

- **Bullet-bill cannon**: cannon actor update script = *Loop* → *Wait 90 frames* →
  *Spawn Actor From Pool* at the muzzle position.
- **Random off-screen spawns** (cheep-cheeps): *Loop* → *Wait (random frames)* →
  *Spawn Actor From Pool* at (random X, just-below-screen Y).
- **Toggleable spawner**: wrap the spawn call in an *If variable* check.

## Events

**Spawn Actor From Pool** — pick the first pool actor from the actor picker.

**Spawn Actor From Pool By Index** — same event, but the first pool actor is given as
a raw actor index (a value/expression), the same convention used by the
[Actor By Index Plugin](https://github.com/Mico27/gbs-ActorByIndexPlugin). Use this
when the pool's starting index is computed at runtime, or to avoid an actor-picker
reference when scripting pools generically.

| Field | Meaning |
|---|---|
| First pool actor / First pool actor index | First actor of the pool (pool = this actor + the next *size - 1* actors in scene actor order) |
| Pool size | Number of pool actors (max simultaneously spawned) |
| X / Y (px) | Spawn position in pixels |
| Variable | Receives the spawned actor's index; 255 = pool empty |

## Cost

- ROM: one small native function. RAM: none.
- Each spawn scans the pool (up to *size* flag checks) once.

---

<!-- BANK0:BEGIN -->
## Bank 0 (HOME) Usage

Bank 0 is the 16 KB non-switchable ROM bank that the GB Studio engine core,
the interrupt handlers and the GBDK runtime all share. Banked ROM is cheap
(add another bank), bank 0 is not, so it is usually the first thing a project
runs out of.

| | Bytes |
|---|---|
| Bank 0 used by this plugin | **0** |
| Bank 0 free with this plugin installed | **1,451** of 16,384 (91% used) |

**This plugin costs nothing in bank 0.** All of its code lives in a switchable
ROM bank; nothing it adds is resident in bank 0.

<details><summary>How this was measured</summary>

GB Studio 4.3.2, DMG target, default engine settings. Each module's bank 0
contribution is the `A _HOME size` record that SDCC writes into its `.rel`
object, summed over the engine sources this plugin provides. Stock sizes come
from building projects whose only plugin ships no engine C, so every module in
them is the untouched engine; two such builds were compared and agreed on all
73 shared modules.

The "free" figure is a stock project with this plugin and nothing else. Your
own number will differ: other plugins, and any engine settings that change what
the core compiles, move it independently of this plugin.

</details>
<!-- BANK0:END -->
