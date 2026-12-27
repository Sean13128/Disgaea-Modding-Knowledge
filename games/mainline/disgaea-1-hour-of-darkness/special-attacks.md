# Disgaea 1 Complete: special attacks

How Disgaea 1 Complete stores and plays a skill scene, and what it takes to play the same scene in Disgaea 5.

**Build:** Disgaea 1 Complete for Switch, v0 (`main` SHA-256
`8c6d9c85ae80f896b774dc49cf3562607520934ecd5e920090b577d606165d31`, image base `0x7100000000`). Addresses below are from
that executable. The general method and the Disgaea 5 side are in [porting special
attacks](../../../guides/porting-special-attacks.md).

A **scene** is the script that runs while a skill plays: poses, moves, camera, effects, sounds and damage.

## Where the pieces are

| Piece | Where |
|---|---|
| Scene scripts | `data/script.dat` (`script_fr.dat` for French), 3,822 events in the Switch copy |
| Skill rows (name, SP, area) | `SUBDATA.DAT` → `start.dat` member 40 ([data.md](data.md#magicdat--skills-and-spells)) |
| Effect models | `start.dat` member 33 |
| Unit and helper animations | `start.dat` member 98 ([assets.md](assets.md)) |
| A skill's own stage (Terminus Omega) | `start.dat` member 96, with a backdrop picture in member 27 |
| Sound effects and voices | tables in the executable, banks in `start.dat` members 64 to 70 ([functions.md](functions.md#sprite-and-animation-chain-switch-v0-2026-11-24-and-25)) |

## Which event runs

**From decomp.** The battle step (`0x7100020794`) takes the queued skill ID and asks for event
**2,000,000 + skill ID + 10,000 × facing quadrant** (the caster's facing relative to the camera, 0 to 3). If that event is
missing it uses the ID without the facing part, then the generic event 2,100,000. When an Options flag is set it uses a
parallel set 50,000 higher (generic 2,150,000).

A scene can also branch on the facing inside one event: script variable `0xEB29` holds the relative facing. In this
project's offline replays, 23 of 76 attacks differed by facing (**Verified offline**). Check all four before you treat one
replay as the whole attack.

## Script format

**Verified offline** for the framing (the files were parsed whole); the rest of this section is **From decomp**.

- The file is `u32 count`, `count` u32 offsets, `count` u32 event IDs, then the event bodies.
- A command is `opcode (u8), length (u8), operands`, little-endian. Two exceptions: the condition `07` has a u16 skip
  length, and `d0` is 5 bytes in all and is not framed by its length byte. Treating `d0` as framed desynchronises the
  rest of the event.
- The interpreter is `0x7100098370` (jump table `0x71001EDCC4`, signed 32-bit offsets, opcodes up to `0xd1`). Some
  higher opcodes reach a second case table: `cc`, `cd` and `ce` are `6f`, `71` and `72` with one extra leading u16 (an
  effect handle).
- **Conditions** (`07`): terms of `left, compare, right`, joined by `0x14` (and) or `0x15` (or). Compare codes: `0a` equal,
  `0b` less, `0c` greater, `0d` less or equal, `0e` greater or equal, `0f` not equal. Disgaea 5 uses the same codes.
- **Tasks:** one event can start others. `12` starts an event now; `61` starts one bound to an actor (that actor becomes
  "self"). Much of a scene, including some damage, can sit in bound events. A converter that does not follow them loses it.
- **Helpers belong to their task** and are freed when it ends.

### Timing

One interpreter tick is one displayed frame at 60 Hz, the same as a Disgaea 5 script frame (**From decomp**; the count of
presented frames in a captured run matched the scene's ticks, **Verified in game**). `01 n` resumes after **n + 1** ticks.
`68` waits until an actor's animation is ready, which also releases a key that loops "until released"
([functions.md](functions.md#sprite-and-animation-chain-switch-v0-2026-11-24-and-25)).

A static replay of one scene gave the same 239 commands, in order, as the game's interpreter run in an emulator
(**Verified offline**).

### Actor numbers

| Word | Actor |
|---|---|
| `0x65` to `0x6c` | casters (`0x65` = the caster) |
| `0x97` | first target |
| `0xa0` to `0xbf` | target slots |
| `0xc8` | self (the task's bound actor) |
| `0xc9` | none |
| `0xca` | all targets |
| `0xcb` | stage centre |
| `0xd2` | the attack's first area cell, on the ground |
| `0x40` to `0x5f` | helper actors this scene makes (pool of 64 records) |

Below `0x40` the number indexes the main unit table. A command on a helper the task never made is skipped.

### Positions, and the "home place"

Script positions are tenths of a world unit. Units stand at `12k + 6`, so one map panel is 12 units, the same scale as
Disgaea 5. **Y points down** in Disgaea 1 and up in Disgaea 5: negate it.

Each actor has a **home place** apart from its current position. The camera aim (`2c`), relative moves (`64`, `65`) and
effects with a layer below 100 use the home place. It changes only when a helper is moved in 0 ticks, or by `c8` sub `0x21`
("home = current place"). A converter that always uses the current position puts effects and camera in the wrong spot after
the caster dashes (**From decomp**).

## Opcodes

**From decomp** unless a row says otherwise. Operands are in file order. Where Disgaea PC's `SCRIPT.DAT` has the same
opcode, [its public names and layouts](scripts-reference.md) (pg_disatools, **Community-reported**) mostly agree with
the Switch interpreter, so use them as a second reading. Differences seen: `1b`, `88`, and the meanings of a few
one-byte fields.

### Flow

| Op | Operands | Meaning |
|---|---|---|
| `01` | ticks u16 | wait ticks + 1 |
| `02` | | end of event |
| `03`, `04` | start s16, end s16 | loop (value in variable `0x3f21`), loop end |
| `07`, `09` | terms | condition, end of block |
| `08`, `54` | flag u16, value, condition; flag u16 | set an event flag; wait until a flag is set |
| `12`, `61` | event u24; + actor u16 | start an event; start one bound to an actor |
| `78` | actor u8, action u8 | damage. Action `0x64 + n` shows the total divided by n; `0x1e` applies the HP loss |

### Actors

| Op | Operands | Meaning |
|---|---|---|
| `6e` | actor u16, value u16 | make a helper. Value 10000 or more: a copy of actor `value − 10000` (10101 copies the caster; it is not sprite 101). Below 10000: the look of that character ID |
| `23` | actor | release the actor |
| `27` | actor | put the actor back on its place |
| `64`, `65` | actor, reference actor, x, y, z, ticks, mode | move relative to another actor's home place. Mode 1 is a jump arc whose peak is the y value |
| `77` | actor, ticks, centre actor, x, z, end radius, sweep degrees | run in a circle |
| `2d` | actor, s16 | gravity (negative = default, 0 = float) |
| `66` | actor, motion s16 | play a motion number; negative mirrors it |
| `67` | actor, state s16, facing u8 | play the motion for a unit state (5 = hurt) ([table](functions.md#sprite-and-animation-chain-switch-v0-2026-11-24-and-25)) |
| `6a` | actor, family u16, facing u8 | play pose family f: motion 10f + direction |
| `68` | actor | wait until the animation is ready |
| `69` | actor, group u8 | give the actor a colour and deformation group (see `24`) |
| `6b` | actor, mode u8 | pose control: 0 none, 1 and 2 are two state-driven controllers |
| `73` | actor u8, ticks u16, rate s16 | turn the actor's facing over time |
| `79` | actor, u8 | shadow drawn or not |
| `7a` | actor, r, g, b, a (percent, s16), ticks | tint and fade the actor |
| `7b` | actor, weapon type, variant | change the weapon and its animation set |
| `ca` | actor, u8 | a draw flag; its visible effect is **Unknown** |
| `cb` | actor, s32 | **draw-depth bias**, not a colour |

### Camera and screen

| Op | Operands | Meaning |
|---|---|---|
| `0a` | level s8, ticks u16 | full-screen fade: positive is black, negative uses the scene colour; alpha target is twice the level |
| `0c` | mode, strength, ticks u16 | screen shake |
| `0e` | r, g, b | set the fade's scene colour (default white) |
| `1b` | ticks u16, 4 × 3 bytes | backdrop gradient: top left, top right, bottom left, bottom right, each R, G, B; each value is doubled and capped at 255. The corner and channel order were settled against game frames (**Verified offline**) |
| `24` | group u16, ticks u16, r, g, b, a (percent, u8), x, y, z degrees s16 | tween a group's colour and rotation to these values. Group 0 does nothing. The group table is **per task**, and applies to effects already on screen and to later spawns |
| `28` | mode u8 | camera follow mode. Mode 0 clears follow offsets; what the other modes do is **Unknown** |
| `29` | ticks u16, distance u16 | camera distance (0 = battle default; scenes mostly use 600 to 900) |
| `2a` | ticks u16, x, y, z degrees | turn the camera by an amount |
| `2e` | ticks u16, x, y, z degrees | set the camera's angles |
| `2b` | ticks u16, value u16 | lens (value / 16; 0 = 320) |
| `2c` | actor, x, y, z, ticks u16 | aim the camera relative to an actor's home place |
| `70` | | raise the corners of blocks in a scene's own stage field |

### Effects and sound

| Op | Operands | Meaning |
|---|---|---|
| `6f` | effect u16, anchor u16, x, y, z, size % u16, speed % s16, layer u16 | spawn an effect model |
| `71` | same 16 bytes | spawn attached; anchor 10000 or more means "aimed at the first target" (yaw and pitch are computed) |
| `72` | the 16 bytes, start u16, end u16 | play a frame range (end 0 = the model's end) |
| `74` | like `72` with a one-byte layer | aimed spawn with a frame range (`cf` adds the handle) |
| `d0`, `d1` | handle u16, u8; handle u16, s32 | change a live effect: a draw flag (model effects do not read it); its depth bias |
| `87` | selector u16 = slot × 10000 + character, volume u8 | voice from a character's list (character 0 = the caster) |
| `88` | record u16, volume u8 | one exact voice record (0 = the caster's default) |
| `8c` | sound ID u16, volume u8, u16 | sound effect |
| `8d` | volume u8, ticks u16 | fade the music volume (128 = full) |

`layer` is also the group number: a value of 100 or more means group `layer − 100`, and the effect uses the actor's
logical position instead of its home place. A negative speed plays the model backwards from its last frame. Effect IDs of
10000 and up go to a second effect system (`0x7100057118`).

### The system command `c8`

`c8 sub u16, value u24`. Subcommands read so far (**From decomp**):

| Sub | Meaning |
|---|---|
| `04` / `05` | freeze animation: a value below 10000 freezes that actor; 10000 + actor freezes everyone except that actor (`0x27d9`, "except none", freezes all) / resume all |
| `07` | clear event flags `0x3c` to `0x59` (scene setup) |
| `09` to `0d` | hide the map or stage, set a backdrop, rebuild the stage field mesh |
| `0e` | return to the map's own backdrop over `value` ticks |
| `0f` | camera reset |
| `14` | battle scene mode |
| `15` / `16` | clear / set a unit HUD flag (HP gauge and overlays) |
| `17` | panel highlight |
| `19`, `1a` | visibility |
| `1e` | depth bias for the **next** effect only. Every spawn command consumes it |
| `21` | home place = current place |
| `22` | draw bucket for the effect task |

## Effect models (member 33)

**From decomp** (the frame evaluator was also run in an emulator on real records and matched, **Verified offline**).

Member 33 is `u32 n`, `u32 data offset`, `n` u32 sizes, `n` u16 effect IDs, then the records (128 of them).

| Part of a record | Layout |
|---|---|
| Header, 32 bytes | 0, part count, a special part (−1), track count, alpha key count, mesh offset, mesh count, 0 (i32 each) |
| Tracks, 64 bytes each | position (file value × 0.1), rotation (0.1 degree), scale (percent), frame; f32 |
| Alpha keys, 4 bytes | value u16 (10000 = 1.0), frame u16 |
| Parts, 14 bytes | parent + 1, first track, track count, mesh (−1 = none; bit 15 a draw flag) (i16), flags u8 (bit 1 = billboard), u8 (low nibble 2 = alpha keys loop), first key, key count (i16) |
| Mesh | 32-byte header, 16-byte groups (colour, texture + 1, vertex count, blend byte, UV scroll), then float XYZ and float UV |
| Textures | 4-bit or 8-bit indexed with a B, G, R, A palette, or an `NMPLTEX1` BC7 picture ([ykcmp](../../../formats/ykcmp.md) type 4, Switch block-linear) |

- Values are linear between two tracks and held after the last. Position and scale are multiplied by the parent's scale.
- A BC7 texture **stores its Switch block height** (as a power of two) at byte +52 of the texture header. Computing it from
  the height alone scrambles the 512 × 512 textures into four half circles (**Verified offline**).
- A billboard part turns fully to face the camera (tilt and turn), not only upright (**Verified in game**, by comparing the
  converted effect in Disgaea 5).
- The group's blend byte + 1 indexes the blend table at `0x710020B0C0`: byte 0 is normal alpha, 1 adds light, 2 subtracts.
- The instance's frame advances by its speed (100 = one frame a tick) and it ends past the last track or key frame.
- Meshes with indexed vertices (header byte 3 set) exist and were not read by this project.

### Colour and tint

A vertex colour is the group's colour times the effect group's tint from opcode `24`, and alpha times the part's alpha.
Group colours and palettes are stored **B, G, R, A**, and the tint floats are filled in the same order. When a tint channel
is above 1.0 the engine halves all three and draws at double strength (**From decomp**). Getting the order wrong turns a
blue glow gold.

## Camera and depth

- The camera follows the commands above; distances and turns are absolute targets or deltas with a tick count (**From
  decomp**).
- Depth is a sort value: larger is nearer, as in Disgaea 5. The `cb`, `c8 1e` and `d1` biases are in screen-depth units of
  about 1/65535 of the depth range. A value such as +2000 in practice means "in front of everything" (**From decomp**).
- How many of these units make one Disgaea 5 depth unit is **Unknown** (not measured).

## Sounds

- `8c` looks its ID up in a table of 131 rows (kind, bank, clip, gain) at `0x7100231E9A`. Most clips are in `start.dat`
  members 64 and 66. Kind 4 rows stream music instead (**From decomp**).
- 30 of Disgaea 1's 112 effect clips are the **same recordings** as Disgaea 5 sound effects (mostly clip number =
  Disgaea 5 number in bank 0). 81 of the 112 clips have no Disgaea 5 equivalent (**Verified offline**, audio
  comparison).
- Voice lists, records and banks: [functions.md](functions.md#sprite-and-animation-chain-switch-v0-2026-11-24-and-25). Some
  clips are reached only by `88` and are in no character's list, so a voice importer that walks lists misses them
  (**Verified offline**).
- `8d` fades whatever music is playing. A scene that streams its own clip through `8c` uses it on that clip.

## Converting a scene to Disgaea 5

Command numbers are Disgaea 5 script commands. These rules come from converting this project's 76 Disgaea 1 attacks, with
offline tests and recordings in Disgaea 5.

| Disgaea 1 | Disgaea 5 | Note |
|---|---|---|
| wait, condition, loop, sub-events | the same structures | tick = frame |
| caster, first target, all targets | actors 1256, 3600, 3603 | |
| `6e` helper | `6410` (new actor or copy) | an invisible stand-in also works |
| `65` | `6642` | negate y, except the jump peak in mode 1 |
| `2d` | `6610` | see gravity below |
| `67`, `6a`, `66` | `6510` / `6500` | the motion numbers differ: map them through the imported bank |
| `c8` 04 / 05 | `6560` | freeze and resume |
| `69` | `6480`, `65a0`, `65b4` | tint, scale, turn |
| `6f` | `3c00`, `3c10`; `72` → `3c18`; attached → `3c20` | size and speed × 10 in per-mille |
| `24` | `3c80` (colour), `3c64` (rotation) | |
| `c8 1e`, `d1` | `3ca0` | the unit conversion is unmeasured |
| `cb` | `6492` | |
| `0a`, `0e` | `2810`, `2800` | |
| `1b`, `c8 0e` | `2830`, `2835` | same corner order |
| `29`, `2a`, `2c` | `3230`, `3260` (negated), `3210` | camera basis per facing not proven |
| `78` | `7220`, `7228` | keep the same damage shares |
| `7a` | `6480` | same operand order |
| `8c`, `87`, `88` | `4612`, `4632`, `4630` | |

Traps that cost the most time:

- **Gravity:** a negative gravity value makes a Disgaea 5 unit sink through the floor unless the unit is enrolled first with
  `6600 [unit, 1]` (**Verified in game**, Disgaea 5 Complete Steam build).
- **Alpha from zero:** `3c80` only multiplies. A model baked with alpha 0 never appears. Bake it opaque and start the
  slot at 0% (**Verified in game**, same build). `3c80` also caps at 199%.
- **Effect IDs:** if two source effects get one Disgaea 5 effect ID, one attack shows the other's effect. Check across the
  whole event tree, including the facing variants (**Verified in game**).
- **Effect slots:** free each slot with `3c02` before the scene ends.
- **Turn angles of effects:** the sign is not one rule. Mirroring x and z fits most models because y is negated, but some
  self-turning parts need the angles unchanged. Record the result and compare (**Verified in game** for the cases tried).
- **Facing:** build one body per facing when the source scene branches on it. The mapping between the two games' facing
  numbers is **Unknown**.

**Do not look for a ready-made command map.** Disgaea 5 has its own versions of 71 Disgaea 1 attacks, but when their
timelines were paired with tight timing and value matching only about 2% of Disgaea 1 events matched, and unrelated scenes
scored nearly as high. Translate from the handlers, and use single matched beats as examples (**Verified offline**).

## Capturing Disgaea 1's own frames

To compare a port you need the source scene on screen. This worked with a copy of the Switch build running on a computer
(**Verified in game**):

- Use a fixed time step, so that one presented frame is one scene tick. Without it, frame numbers are not ticks.
- To cast a skill a character has not learned, change the unit's class-table row index (unit `+0x668`) and level
  (`+0x660`) in a copy of a save. The specials list is rebuilt in battle from that row, so writing skill IDs into the unit
  does nothing.
- Cast from a place where the skill's range reaches a target.

## Open questions

- The conversion between the two games' depth units.
- What camera follow modes other than 0 do, and the meaning of the `ca` flag.
- How Disgaea 5's four facings map to Disgaea 1's quadrants.
- Which scenes, if any, draw a cut-in (the cut-in draw call found so far is on the combo-attack path).

## Sources

This project's offline tests, emulator runs and Disgaea 1 and Disgaea 5 recordings (2026-11 to 2026-12); the D5 Mod Kit
development fork's Disgaea 1 scene and effect readers; [pg_disatools](https://github.com/ProgSys/pg_disatools) script
command tables.
