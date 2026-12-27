# Disgaea 5 Complete: how a special attack is played

A skill's animation is a script ("scene") that moves actors, plays effect models, drives the camera and applies
damage. This page describes what the engine does with those commands. The event IDs, helper events and command
families are on [scripts.md](scripts.md); how to look at a scene without running the game is on
[Previewing attacks offline](../../../guides/previewing-attacks-offline.md).

Addresses are build **B** (current Steam build, see [functions.md](functions.md#which-build-an-address-belongs-to)).
**Verified in game** on this page means the Disgaea 5 Complete Steam build: frame recordings or memory reads taken
during a cast (2026-11 and 2026-12).

## Units and places

| Quantity | Value |
|---|---|
| Frame rate | 60 script frames per second |
| Map (world) unit | 10 script units |
| Panel | 12 world units = 120 script units (**Verified in game**, unit positions) |
| Vertical axis | Negative is up in memory (**Verified in game**) |
| Actor `1xxxx` | Where actor `xxxx` is now |
| Actor `7000 + i` | Effect slot `i` (`i` below 256) (**From decomp**, `0x1402EA570`) |

A place operand is read when the command runs. An effect shown with `3c10` / `3c18` keeps that position. An effect
shown with `3c20` / `3c22` on an actor is attached to the actor object and travels with it
(**From decomp**, `0x140179EE0`; **Verified in game**). Places and locators are not objects, so nothing follows them.

A scene actor has a position as soon as `6410` or `6402` runs, even while its sprite is still loading; `640a` waits
for the sprite (**From decomp**).

## Actors

### Looks

- `6402 actor, character ID` gives an actor a character's look. Character rows of kind 2 are 3D map-object models
  (a desk, an iron box), not sprites (**Verified offline**).
- `6430 actor, part, palette` sets a sprite's palette (handler `0x14016AB20`; part 1 is the body) (**From decomp**).
  `6410` copies in modes 0 and 1 copy the source's palette.
- A visibility change (`6488`) made while a sprite is still loading is stored (unit byte `+0x2E6`) and applied again
  when the sprite binds (**From decomp**, `0x14014A310`). Disgaea 4 instead turns drawing on when a late sprite binds.

### Gravity and the floor

- Every new scene object gets a gravity of 0.163 world units per frame². `6610 actor, v` sets it to v / 100
  (negative v restores 0.163) and clears the fall speed (**From decomp**, `0x1401705C0`; per-frame step
  `0x1402E62C0`). Object fields: fall speed `+0x24`, gravity `+0x2C`.
- The scene start (12000012) sets gravity 0 for all units and the end (12000011) restores it. Actors the scene creates
  keep the default unless the script says `6610 a, 0` (**From decomp**). Stock scripts do this 2,736 times
  (**Verified offline**).
- So a helper actor lifted into the air falls back, and everything attached to it falls too. Measured: a helper 66
  units up reached the ground in about 30 frames, taking six attached cloud effects with it
  (**Verified in game**).
- The same per-frame step also lifts an object that is **below** its floor back up, whatever its speed, unless the
  object is taken off the floor list with `6600 actor, 0` (**From decomp**). A scene platform below the target's ground
  therefore loses its actors. Adding `6600 a, 0` kept them on the platform (**Verified in game**). Disgaea 4 only
  lifts an object while it is falling, so `6610 a, 0` alone was enough there (**From decomp**, D4 `0x140200C00`).

## Sprite turns, shifts and size

(**From decomp** unless marked.)

| Command | What it does |
|---|---|
| `65b4` / `65b8` | Turn the sprite around a pivot; pivot operands are multiplied by 3 |
| `65ba` / `65bc` | Shift the sprite; operand × 3/16 sprite pixels. `65bc` mirrors x |
| `65b2` | Second scale pair, applied after the sprite's turn (used for squashes) |
| `6478` / `647c` | Shadow width and height: operand / 1000 × 5.0, set or eased |
| `6492` | Depth bias of the unit's sprite, value / 20; it changes both sorting and the depth test |
| `6730`, `6738`, `6740`, `6750` | Face a tile, face a point, copy a facing, reset it |
| `6420` / `6488` | Destroy a scene actor / hide or show it |

- The draw scale is `720 / depth × lens / 5120`. A sprite shift is multiplied by the draw scale only, not by the
  unit's own size (`0x1402F3430`, `0x1402F14F0`).
- Turns go around the point at minus the pivot in the sprite's y-down pixels. Stock scenes flip a unit in place with
  `65b8 actor, 0, 0, 333, 180`.
- Indexed sprite textures (ANM texture format byte 9) are sampled with nearest-point filtering; 32-bit ANM pictures
  and effect textures are filtered linearly (`0x1402F3650`).

## Attaching actors and effects (the node graph)

Actors and effect slots are nodes that can have a parent.

| Command | What it does |
|---|---|
| `6c00 child, parent, x, y, z` | Attach at an offset. The operands are script units (stored as map units) (`0x140185120`) |
| `6c04 child, parent` | Attach and keep the child's current world position (`0x140185320`) |
| `6c08` | Detach |
| `6c10`–`6c1c`, `6c40`–`6c4c` | Turn and scale a node, eased over frames; attached children's offsets turn and scale with it |
| `6c20` | Order of the three turn angles (mirrored on odd facings). Not a sprite direction |
| `6c60 slot, v` | Whether the child's offset goes through the parent's matrix (0: add the offset as stored). Not visibility (`0x140186350`, node flag `+0x1B4`) |
| `3cbc` / `3cbd` / `3cbe` | Which of rotation and scale an effect slot passes to, or takes from, its parent. Not visibility |

Source: **From decomp**; the `6c00` units, keep-world attach and the orbiting of offsets are also
**Verified in game**.

- A turn of an actor node also turns the **offsets** of effects attached to it. In one converted attack three streaks
  stayed 14.14 units from their own parents while their offsets rotated into a parallel stack
  (**Verified in game**, memory reads). `3c68` only spins an effect in place.
- A follow selector such as "all targets" (3603) walks every target.

## Effects

### Showing one (`3c18`)

Operand order (**From decomp**, `0x140179B00`, `0x1401794B0`): slot, place, x, y, z (tenths, y inverted), size
(1000 = 100 %), speed (1000 = one model frame per tick), repeat count, start frame, end frame, hold frame, hold time.
`3c10` is the short form and starts at frame 0.

A slot can stay in "playing" state after its animation has ended: with repeat 0 the model's active flag (instance
offset 462, frame counter offset 448; decimal) clears after the last frame while the pool state (offset 552)
stays 1 (**From decomp**). Check the active flag, not the state.

### Animation keys

Two keys at the **same frame** are a switch: the first ends the incoming curve and the second starts the outgoing one.
Keeping only the last one turns a switch into a slow blend. 91 of the 383 stock models with a readable track use such
switches (**Verified offline**; the effect on screen **Verified in game** on effect 2538).

### Which way a model is turned

The model's own rotations apply first (set A: `3c64`–`3c6c`; then set B: `3c70`–`3c77`), then a yaw for the cast
direction: `scale × A × B × Ry(facing × 90°) × translate`. A turn written in the script is therefore relative to the
caster's forward, whatever the effect is anchored on (**From decomp**, `0x1401794B0`, `0x1402FF650`;
**Verified in game** for facings 0 and 1; facings 2 and 3 have no recording).

`3c64` stores its degrees unchanged, except that the mirror switch negates the y and z turns (`0x14017B4C0`).

**Aiming** (`3c6c` for set A, `3c77` for set B, `0x140178F10`): the vector to the target is first turned back by the
cast direction. Then pitch = `atan2(−dy, hypot(dx, dz))` and yaw = `atan2(dx, dz)`; the command's three angles are
added, and the result is eased over the given frames (0 frames snaps) (**From decomp**).

### Which models face the camera

| Byte | Meaning |
|---|---|
| Object record `+0x10` (signed byte) = 1 | Faces the camera |
| = 2 | Stands upright and turns with the camera (rolls about the view direction) |
| Any other value | Stays in the world |
| Part record `+0x0C` exactly 1 | That part faces the camera, only if the model's byte is 0 |

- `cmd_3cd8` overrides the model byte when its value is not −1 (0 turns billboarding off). `cmd_3ca5` also turns it
  off (**From decomp**, `0x14017DE30`, `0x1402FF650`, per part `0x1402FD4A0`).
- Read one byte, not the 32-bit word. Byte `+0x11` is the texture scroll interval; `+0x12` and `+0x13` are padding the
  game ignores, and converted or third-party models often have junk there.
- Stock data: 383 models, 272 with byte 0, 102 with 1, 9 with 2 (**Verified offline**). Modes 0 and 2 are
  **Verified in game**; no recording isolates mode 1.

### Draw order and depth

- `3ca0 slot, v` moves an effect toward the camera by a bias of `v / −20`, added to clip-space W and Z while x and y
  are scaled by `1 + bias / W`, so the screen position does not change (**From decomp**, `0x14017D4F0`; the stored
  value **Verified in game**).
- A bias larger than the distance makes W negative and the effect is clipped away although its animation keeps
  running. A converted value ten times too large did exactly that (**Verified in game**, memory reads and frames).
- The game skips an effect instance when the cosine between the camera's forward and the direction to it is below 0.4,
  or it is closer than 20 units, unless `3ca5` switched it to a fixed screen matrix (**From decomp**,
  `0x1401A8F50`; the other condition, an instance flag, is set for every effect at creation and no script command clears
  it). An effect far to the side can be missing in game although a preview draws it.

## Camera

The camera is a target point, a distance and three angles. The view matrix is `Rx(−pitch) × Rz(−roll) × Ry(−yaw)`
(row vectors), and the eye is `distance` world units from the target along it (**From decomp**, `0x140309C70`;
matrices in **game recordings** match this formula). Roll sits between pitch and yaw, so it is **not** a turn about
the view axis: pitch p with roll 180 looks along pitch −p, upside down.

| Command | Operands and units (**From decomp**) |
|---|---|
| `3210` / `3220` | Aim at a place plus offset (offsets / 10; x negated on a mirrored cast); `3220` eases |
| `3230` / `3240` | Distance in world units; **0 means the default, 700** |
| `3250` / `3258` | Lens; vertical field of view = 27,008 / value degrees; 0 means 5120 |
| `3260` / `3280` | Turn **by** the stated degrees (no wrapping; a full 360 goes all the way round) |
| `3268 frames, a, b, c` | Turn **to** pitch `30 − a`, yaw `view yaw − b`, roll `−c`. A mirrored cast negates b and c |
| `3290` | Back to the battle angles (pitch 30°) |
| `32a0` | Shake: amplitudes / 10; negative frame count = until stopped |

- Turns **to** an angle (`3268`, `3290`) take the short way round in each angle (**From decomp**).
- Eases use `p = 1 + value / 1000`: each frame's step is p times the last.

## Screen layer, portraits and backdrop

- The screen layer is **1280 × 720**. `6660` (place) and `6664` (move) compute `x / 10 + 640`, `y / 10 + 360`; a
  mirrored cast uses `1280 − x`; an actor ID above 10000 means "relative to its current position"; the last operand of
  `6660` is a frame count (**From decomp**, `0x140171220`, `0x140171430`).
- Scene sprites on the screen layer (`6460`) are drawn 1:1 in 720p pixels, with no bars or dimming.
- A portrait cut-in (`6411`, picture files 10000 and up, authored 336 × 1080) is drawn at 2/3 size, with black bars
  over about the top 23 % and bottom 20 % of the screen and the battle dimmed to about half
  (**Verified in game**).
- `2800 r, g, b` sets the colour used by a **negative** fade level; positive levels fade to black
  (**From decomp**, `0x140177A50`, `0x1403F8FE0`).
- `2830`–`2834` set a backdrop gradient. Stock D5 scenes end one with `2835 frames` (back to the map's sky); the shared
  end event restores nothing (**Verified offline**). In game the sky was still normal after a scene that never restored
  it (**Verified in game**).
- `5030` shows or hides map layers (layer 0: the terrain); `5048` / `5050` place and remove a block of floor at an actor
  (**From decomp**).

## Start, end and skip

- The shared start (12000010, which reaches 12000012) sets gravity 0 and, two frames later, sets game flag 2211
  (`1447 $2211, 1`) which opens skipping (**Verified offline**).
- A skip mid-scene restarts the skill as event + 200,000 only while that flag is set, the skip key is down, no message
  is open and the skill has been seen (**From decomp**, `0x14018F880`).
- **Every damage-finalize command (`7228`) clears the flag** (`0x140162D40`). So a scene can be skipped midway only
  until its first `7228` (**From decomp**; **Verified in game** on three scenes, with a press after the window as the
  control). 577 of 610 stock skill scenes work this way, 25 clear the flag themselves and 8 never close it
  (**Verified offline**). Stock finalizers come a median of about 40 frames after the last hit.
- The shared end (12000011) detaches nodes, resets sprite turns, shifts and depth, resets all particle emitters and
  restores gravity (**Verified offline**).

## Open

- Model z direction and node placement of camera-facing models: the code says camera axes, two recorded scenes look
  wrong when a preview follows that (**Unknown**).
- Whether scene tint `5020` is drawn the same as map colour `2820` (**Unknown**).
- `668a`, `6684` and `4180` also move objects; their formulas are not described here.

## Sources

This project's decomp reading, game recordings, memory reads and offline tests (2026-11 to 2026-12). Sorrow's Disgaea 5
engine research and eraser4521's D5 Mod Kit pointed the way to several of these functions. Points that rest only on
Sorrow's unpublished notes are left out.
