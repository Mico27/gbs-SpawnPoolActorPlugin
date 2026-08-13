# gbs-SpawnPoolActorPlugin

**Version 4.3.0 — Requires GB Studio ≥ 4.3.0**

Spawn actors at runtime on the Game Boy — where actors can't actually be created — by recycling a **pool of pre-placed scene actors**. One event does the engine part: **Spawn Actor From Pool** positions and activates the next inactive actor of a pool and writes its actor index to a variable. Everything else — timing, velocity, movement, spawn point, randomness, on/off — is plain scripting.

Works in every scene type. No stock engine files are overridden, so it is compatible with any other plugin. Pairs well with the Dynamic Actor Plugin (give spawned actors always-on behaviors) and the Actor By Index Plugin (configure the spawned actor via the returned index), but requires neither.

https://github.com/user-attachments/assets/2a57740a-d4d5-4352-9805-f5d923d2a329

---

## Table of Contents

1. [Concepts](#concepts)
2. [Project Setup](#project-setup)
3. [Size Limits and Restrictions](#size-limits-and-restrictions)
4. [Events Reference](#events-reference)
5. [Memory Footprint](#memory-footprint)
6. [Bank 0 (HOME) Usage](#bank-0-home-usage)
7. [Changelog](#changelog)

---

## Concepts

### What is a pool?

A pool is simply a run of actors placed one after another in a scene, all of them deactivated. "Spawning" moves the next inactive actor of that run to a position and activates it; "despawning" is just deactivating it again, which returns it to the pool.

Because the actors are ordinary scene actors, everything you can normally set up on an actor — its sprite, its *On Init* script, its movement, its collision — applies to the spawned copies too.

### Pool ordering

A pool is defined by its **first actor** plus a **size**: the first actor and the next *size − 1* actors in scene actor order. Actor order is creation order in the scene, so place the pool's actors consecutively and don't create unrelated actors in between.

---

## Project Setup

### 1. Make the pool

Place N actors consecutively in the scene. Don't mark them pinned or persistent.

In each pool actor's **On Init**, set up whatever the spawned actor should do (for example a Dynamic Actor behavior plus a velocity, or nothing at all for plain actors), then add **Deactivate Actor**. The setup survives deactivation, so spawned actors resume it.

### 2. Spawn from any script

Call **Spawn Actor From Pool** with the first pool actor, the pool size, and the X/Y position in pixels.

### 3. Let actors return to the pool

Spawned actors return to the pool automatically when the engine deactivates them off screen. Single-screen scenes never deactivate on-screen actors, so deactivate them from a script when they're done instead.

### 4. Per-spawn configuration (optional)

When spawns need to differ from one another, read the spawned index from the result variable and drive actor-by-index events with it.

### Recipes

- **Cannon**: cannon actor update script = *Loop* → *Wait 90 frames* → *Spawn Actor From Pool* at the muzzle position.
- **Random off-screen spawns**: *Loop* → *Wait (random frames)* → *Spawn Actor From Pool* at (random X, just-below-screen Y).
- **Toggleable spawner**: wrap the spawn call in an *If variable* check.

---

## Size Limits and Restrictions

- The pool size is the **maximum number of simultaneously spawned actors**. When every pool actor is already active the spawn fails and the result variable is set to **255**.
- Pool actors must be **consecutive** in scene actor order.
- Pool actors must not be **pinned or persistent**.
- Each spawn scans the pool, costing up to *size* flag checks.

---

## Events Reference

All events appear under the **Actor** group in the script editor.

---

### Spawn Actor From Pool

**`EVENT_SPAWN_POOL_ACTOR`**

Positions and activates the next inactive actor of a pool, and writes its actor index to a variable.

| Field | Description |
|-------|-------------|
| First pool actor | First actor of the pool (the pool is this actor plus the next *size − 1* actors in scene actor order). |
| Pool size | Number of pool actors, i.e. the maximum number spawned at once. |
| X (px) | Horizontal spawn position in pixels. |
| Y (px) | Vertical spawn position in pixels. |
| Variable | Receives the spawned actor's index; **255** means the pool was empty. |

---

### Spawn Actor From Pool By Index

**`EVENT_SPAWN_POOL_ACTOR_BY_INDEX`**

Same event, but the first pool actor is given as a raw actor index (a value or expression), the same convention used by the [Actor By Index Plugin](https://github.com/Mico27/gbs-ActorByIndexPlugin). Use this when the pool's starting index is computed at runtime, or to avoid an actor-picker reference when scripting pools generically.

| Field | Description |
|-------|-------------|
| First pool actor index | Index of the first actor of the pool. |
| Pool size | Number of pool actors, i.e. the maximum number spawned at once. |
| X (px) | Horizontal spawn position in pixels. |
| Y (px) | Vertical spawn position in pixels. |
| Variable | Receives the spawned actor's index; **255** means the pool was empty. |

---

## Memory Footprint

Measured against the stock GB Studio **4.3.0-e1** engine by `measure_plugin_memory.js` (per-file SDCC compile with GB Studio's own build flags, at default engine settings; report of 2026-08-13). Figures are this plugin's *delta* versus stock — a file that replaces a stock engine file counts only the difference, which is why a plugin can come out negative. Using the plugin's events additionally compiles a few bytes of GBVM script per call into your project's script banks, on top of the fixed cost below.

| Budget | Cost |
|---|---|
| Bank 0 (HOME) | 0 bytes |
| WRAM | 0 bytes |
| Banked ROM | +458 bytes |

- **Bank 0:** nothing. Every function the plugin adds is compiled into a switchable ROM bank.
- **WRAM:** none — spawning reuses actors the scene already has.
- **Banked ROM:** 458 bytes for the spawn helper.
- **Engine WRAM headroom:** a stock GB Studio 4.3.0 project leaves about **854 bytes** of WRAM free (usable engine WRAM is 7,776 bytes at 0xC0A0–0xDF00; the stock engine uses 6,922). With this plugin installed roughly **854 bytes** remain. That does not change with the number of global variables your project defines: the script memory array is a fixed 3,584 bytes at stock engine settings (VM_HEAP_SIZE + VM_MAX_CONTEXTS × VM_CONTEXT_STACK_SIZE = 768 + 16 × 64 words).
- **SRAM:** not used.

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

**This plugin costs nothing in bank 0.** Every one of its functions is compiled
into a switchable ROM bank; nothing it adds is resident in bank 0.
<!-- BANK0:END -->

## Changelog

Grouped by the date each change was merged into the official
[gb-studio-plugins](https://github.com/gb-studio-dev/gb-studio-plugins) repository.

Only bug fixes, new features and feature changes are listed. Engine version
bumps, patch regeneration, packaging fixes and documentation edits are omitted.

### 2026-08-02

- Fixed variable indirection.

### 2026-07-16

- Initial release: runtime actor spawning through a pre-placed pool of deactivated actors.
