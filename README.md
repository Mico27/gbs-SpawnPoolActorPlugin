# gbs-SpawnPoolActorPlugin

**Version 4.3.0. Requires GB Studio 4.3.0 or newer.**

Spawns actors while the game runs by recycling a group of actors you place in the scene ahead of
time and leave deactivated. The Game Boy cannot create actors from nothing, so this is how bullets,
enemy waves and particles get done.

One event does the work. **Spawn Actor From Pool** takes the next unused actor from the group,
puts it where you ask, activates it, and writes its actor index to a variable. Timing, speed,
movement, spawn point, randomness and switching the spawner on and off are all normal scripting.

Works in every scene type and replaces no engine files, so it sits alongside any other plugin. It
pairs well with the Dynamic Actor plugin, which gives spawned actors always-on behaviour, and the
Actor By Index plugin, which configures a spawned actor from the index this event returns. Neither
is required.

https://github.com/user-attachments/assets/2a57740a-d4d5-4352-9805-f5d923d2a329

---

## Table of Contents

1. [Concepts](#concepts)
2. [Project Setup](#project-setup)
3. [Size Limits and Restrictions](#size-limits-and-restrictions)
4. [Events Reference](#events-reference)
5. [FAQ](#faq)
6. [Memory Footprint](#memory-footprint)
7. [Bank 0 (HOME) Usage](#bank-0-home-usage)
8. [Changelog](#changelog)

---

## Concepts

### What a pool is

A pool is a run of actors placed one after another in a scene, all deactivated. Spawning moves the
next unused one to a position and activates it. Despawning deactivates it again, which puts it back
in the pool.

They are ordinary scene actors, so everything you can set up on an actor applies to the spawned
copies: sprite, On Init script, movement, collision.

### How a pool is identified

A pool is its **first actor** plus a **size**: that actor and the next few after it in scene actor
order. Actor order follows the order you created them, so place a pool's actors one after another
and add nothing unrelated in between.

---

## Project Setup

### 1. Build the pool

Place the actors one after another in the scene. Leave them unpinned and non-persistent.

In each one's **On Init** script, set up what a spawned copy should do, for example a Dynamic Actor
behaviour and a speed, then add **Deactivate Actor**. That setup survives deactivation, so spawned
copies carry on from it.

### 2. Spawn from any script

Call **Spawn Actor From Pool** with the first pool actor, the pool size, and the X and Y position
in pixels.

### 3. Let actors go back to the pool

Spawned actors return automatically when GB Studio deactivates them off screen. Single-screen
scenes never deactivate an actor that is on screen, so deactivate those from a script when they are
finished.

### 4. Configure each spawn (optional)

To make spawns differ, read the index from the result variable and feed it to the actor-by-index
events.

### Recipes

- **Cannon**: cannon actor's update script runs **Loop**, then **Wait 90 frames**, then **Spawn
  Actor From Pool** at the muzzle position.
- **Random off-screen spawns**: **Loop**, then **Wait** a random number of frames, then **Spawn
  Actor From Pool** at a random X and a Y just below the screen.
- **Toggleable spawner**: wrap the spawn call in an **If variable** check.

---

## Size Limits and Restrictions

- The pool size is the **most actors you can have spawned at once**. When they are all in use the
  spawn fails and the result variable is set to **255**.
- Pool actors must be **consecutive** in scene actor order.
- Pool actors must not be **pinned or persistent**.
- Each spawn walks the pool, so a large pool costs a few more checks per call.

---

## Events Reference

Both events appear under the **Actor** group in the script editor.

### Spawn Actor From Pool

Positions and activates the next unused actor of a pool, and writes its index to a variable.

| Field | Description |
|-------|-------------|
| First pool actor | First actor of the pool. The pool is this actor plus the next few after it in scene actor order. |
| Pool size | How many actors the pool holds, which is the most that can be spawned at once. |
| X (px) | Horizontal spawn position in pixels. |
| Y (px) | Vertical spawn position in pixels. |
| Variable | Receives the spawned actor's index. **255** means the pool was empty. |

### Spawn Actor From Pool By Index

The same event, with the first pool actor given as an index, a value or an expression, the
convention used by the [Actor By Index plugin](https://github.com/Mico27/gbs-ActorByIndexPlugin).
Use it when the pool's starting index is worked out while the game runs.

| Field | Description |
|-------|-------------|
| First pool actor index | Index of the first actor of the pool. |
| Pool size | How many actors the pool holds, which is the most that can be spawned at once. |
| X (px) | Horizontal spawn position in pixels. |
| Y (px) | Vertical spawn position in pixels. |
| Variable | Receives the spawned actor's index. **255** means the pool was empty. |

---

## FAQ

**Can I create actors out of nothing while the game runs?**
No, and no plugin can. The Game Boy fixes the actor list when the scene loads. A pool gets you the
same result by keeping spare actors ready.

**How do I fire bullets from a cannon?**
Place eight deactivated bullet actors in a row, give each a **Deactivate Actor** at the end of its
On Init, and have the cannon's update script call **Spawn Actor From Pool** on a timer at the
muzzle position.

**My spawn returned 255. What does that mean?**
Every actor in the pool is already active. Either raise the pool size or make spawned actors
deactivate sooner.

**How do spawned actors get cleaned up?**
GB Studio deactivates actors that leave the screen, and that returns them to the pool. In a
single-screen scene nothing leaves, so deactivate them from a script when they are done.

**Can each spawned actor behave differently?**
Yes. The event writes the spawned actor's index into a variable. Pass that to the actor-by-index
events to set its speed, sprite, direction or anything else per spawn.

**Do the pool actors have to be next to each other?**
Yes, consecutive in the order you created them. Creating an unrelated actor in the middle of the
run breaks the pool.

**How many actors can a pool hold?**
As many as the scene allows. Every pool actor is a real scene actor, so it counts against the
scene's actor limit and its sprite tiles.

**Does it need the Dynamic Actor or Actor By Index plugin?**
No. They are useful alongside it and neither is required.

**Does it clash with other plugins?**
No. It replaces no engine files and works in every scene type.

**Can one scene have several pools?**
Yes. Each spawn event names its own first actor and size, so keep each pool's actors together and
point the events at the right starting actor.

---

## Memory Footprint

Measured against the stock GB Studio **4.3.0-e1** engine at default engine settings, report of
2026-08-13. Figures are the difference against a stock project. Each event you use also compiles a
few bytes of script into your project, on top of the fixed cost below.

| Budget | Cost |
|---|---|
| Bank 0 (HOME) | 0 bytes |
| WRAM | 0 bytes |
| Banked ROM | +458 bytes |

- **Bank 0:** nothing. Everything the plugin adds is compiled into a switchable ROM bank.
- **WRAM:** none. Spawning reuses actors the scene already has.
- **Banked ROM:** 458 bytes for the spawn code.
- **Engine WRAM headroom:** a stock GB Studio 4.3.0 project leaves about **854 bytes** of WRAM
  free (the engine has 7,776 bytes to work with and uses 6,922 of them). With this plugin
  installed roughly **854 bytes** remain. Adding more global variables to your project does not
  change that figure, because script memory is a fixed 3,584 byte block at stock engine settings.
- **SRAM:** not used.

---

<!-- BANK0:BEGIN -->
## Bank 0 (HOME) Usage

Bank 0 is the 16 KB fixed ROM bank shared by the GB Studio engine core, the
interrupt handlers and the GBDK runtime. Extra banked ROM is cheap to add,
bank 0 is not, so bank 0 is usually the first thing a project runs out of.

| | Bytes |
|---|---|
| Bank 0 used by this plugin | **0** |

**This plugin costs nothing in bank 0.** Everything it adds is compiled into a
switchable ROM bank.
<!-- BANK0:END -->

## Changelog

Grouped by the date each change was merged into the official
[gb-studio-plugins](https://github.com/gb-studio-dev/gb-studio-plugins) repository.

Only bug fixes, new features and feature changes are listed. Engine version bumps, patch
regeneration, packaging fixes and documentation edits are omitted.

### 2026-08-02

- Fixed variable indirection.

### 2026-07-16

- Initial release: spawning actors while the game runs, through a group of deactivated actors
  placed in the scene.
