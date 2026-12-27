# Disgaea 4: special attacks, and converting their scenes to Disgaea 5

What is known about Disgaea 4's special attack scenes at the command (opcode) level, mostly from moving them into
Disgaea 5. Rules that hold for every source game, and the method, are in
[Bringing special attacks into Disgaea 5](../../../guides/porting-special-attacks.md). Dispatch and the call scheme
are in [functions.md](functions.md#skills-from-battle-to-animation).

**Builds.** D4 is Complete+ for PC (Steam build 6150765); D4 addresses are for `Disgaea4pc.exe`. D5 addresses are
[build B](../disgaea-5-alliance-of-vengeance/functions.md#which-build-an-address-belongs-to). A D5 *effect*, *anm* or
*command* number below is the number as D5's files use it.

Read "carry" as "emit the same command in the D5 scene". Most entries are **From decomp**: the two games' handlers
were compared. That is a lead, not proof of what appears on screen.

## Where the data is

| Data | Where |
|---|---|
| Scenes | `script.dat` inside the database archive; event `12,000,000 + skill ID` |
| Effect models | `Data/DATA/<LANG>/EFFECT.dat` |
| Sprites, including event-only art (ids 9xxx) | `Data/DATA/ANM_HI.dat` |
| Particle pictures | `particle.nmt`, 128 x 128; D5's `particle.txf` is 256 x 256 with the same 12 cells (**Verified offline**) |

## Commands that are the same

About 200 distinct opcodes occur in the scenes of 80 converted attacks, and most carry unchanged once actor, variable
and effect numbers are remapped. These were checked by comparing handlers (**From decomp**) and are easy to misread:

| D4 opcode | Meaning | Note |
|---|---|---|
| `6560 sel, on` | Stop or run a unit's animation | The second operand is used (a decompiler export can drop it). Selector `10000 + actor` inverts the flag in both games |
| `6488 sel, on` | Unit visible | Same in both |
| `6600 sel, on` | Object motion enable | Same number and shape; the D4 field is not proven to be D5's flag |
| `2838`, `283a` | Backdrop gradient grid and mirror | Same meaning |
| `6520` | Show or hide sprite part 16 | |
| `6700` | Unit facing mode (0 normal, 1 camera, 2 eight-way, 4 four-way) | |
| `66a0` | Unit shadow on or off | |
| `6422` | Destroy all script-made actors | D5's own end event uses it |
| `6c20` | Set a scene node's direction | |
| `2800` | Fade colour, three signed bytes | |
| `3cd8`, `3cde` | Write one byte of an effect slot | D5's field sits 4 bytes later for `3cde` |
| `44da` | Eased particle rotation | |
| `640d`, `640e` | Load a 3D object model by character row, and wait | The row id must be mapped to D5's; D4-only props have none |
| `6e12`, `6e16`, `6e18` | Load an anm file into slot 2 to 5, wait, release | Wait only on a slot you loaded |
| `7864` | Post-effect layer state (save, restore, reset, on, off). D4 has 3 slots, D5 2 | Not a unit state write |
| `4644`, `4646` | Do nothing in either game (stubs) | |
| `3cf4` | Effect preload | A no-op in D5, safe to drop |

Both games' `65a0` (sprite size) is a plain set, so the last write in a tick wins. Both multiply node offsets the same
way: a child or effect placed at a parent plus an offset sits at the parent's position plus offset / 10, with up
negative (**Verified in game**, memory reads in the D5 Steam build).

## Commands that differ

| Topic | D4 | D5 | Evidence |
|---|---|---|---|
| Node family | `68xx` | Use `6cxx` (+0x400), which NIS's own ports do. D5 also registers `68xx` with the same widths, so the same number is not the same command | **Verified offline** |
| Scale units | `6840` in percent, scales the parent's own sprite **and** its children | `6c40` is per mille and scales children only. D5's `6840` scales the unit's sprite. A drawn parent needs both | **From decomp** |
| Attached spin | `6820 a, f, x, y, z, m` | `6c10` when `m` is 1, else `6c14` | **Verified offline** |
| Node turns and effect offsets | Turns live on the sprite, so attached effect offsets do not rotate with them | Turns live on the scene node and the offsets orbit. `6c60 slot_actor, 0` keeps the offset in world axes | **Verified in game** (positions read in D5) |
| Scene tint | `5020 r, g, b, frames` | D5 registers `0x5020` separately from the map colour command `2820`. Carry it as `5020`. An earlier rewrite to `2820` lost the terrain and unit tint. The kept `5020` has not been judged on screen, and whether the two games' handlers are equivalent is open | **From decomp** |
| Unit tint switch | `5030` turns unit tinting on and off with the same colour | No counterpart carried. D5's `5030` is a different command (it shows or hides map layers), so do not emit it for this | **From decomp** |
| Integer operand fed by a script variable | The float is cast to int (`3ca0` operand 1, `2860`, `2870`, `2880`, `2881` operands) | D5's integer decoder does the same, with no x10. The trap is a converter that flattens the call and multiplies every 4-byte variable by ten: emit the value D4 actually receives. Petting Zoo's dust got a depth ten times too far that way and was not drawn | **Verified in game** (the fix, D5 Steam build) |
| Late sprite load | When the load finishes, the sprite's draw bit is forced on, undoing an earlier hide | D5 restores the stored hide. Add `6488 actor, 1` where D4 shows the unit again | **Verified in game** |
| Registers above the call arguments | Calls zero-fill unused registers | Calls inherit the parent's ([details](functions.md#which-commands-behave-the-same-in-d4-and-d5)) | **From decomp** |
| `6b00` | Computes a vector between two places into three script variables | Not registered. It needs positions at conversion time | **From decomp** |
| Message window (`6e2a` to `6e38`) | String ids of D4's table | Handlers match, but the string ids have no D5 mapping | **From decomp** |

## Actors and places

- Actor, target and place numbers: see [functions.md](functions.md#d4-special-attack-scenes-as-a-source-2026-11).
  Remap **every** operand that names an actor or a place, including the second operand of the effect moves `4140` and
  `4170` (caster, place, target, group, and effect slot `700 + i`, which is D5 `7000 + i`). NIS does (**Verified offline**).
- `10000` (every party unit) stays `10000`. Check it per command: it is valid for `6560`, `6600`, `6488`, `6610`.
- D4 keeps the battle unit (actors 101 to 110) apart from the scene actor that draws the caster (1064). D5 has one
  object. A D4 command that hides actor 101 makes the D5 caster vanish; drop the hide and keep the restore
  (**From decomp**, seen as a vanishing caster in D5).
- Portraits: `6410 actor, 60000 + source` makes a portrait copy of the source in both games (art id = source sprite +
  colour + 10000). Preload it in D5 with `6e12 slot, id` and `6e16 slot` before the `6410`; otherwise D5 binds it
  late as a plain skeleton and draws nothing. Carry the screen-placement commands `6460` and `6660` too, or the
  portrait stays in the middle of the frame (**Verified in game**, D5 Steam build).

## Art that is not a character

| D4 | D5 |
|---|---|
| `6402 actor, 9xxx` event sprites | In D5 a 9xxx look is an anm file number, not a character. NIS ported some D4 event art under new numbers (D4 7370 is pixel-identical to D5 9267; D4 9109 to D5 9271). Others have no copy: import the D4 anm under a free number. Imported ones draw (**Verified in game** for two of them) |
| 9002, the emote bubbles | A resident block, pixel-identical in both games. NIS writes D4 animation `n` as `n - 1` in D5 (**Verified offline**) |
| 9100 | An empty animation in both games. Drawing nothing is correct |
| Weapons on scene actors (`6403`, `64c8`, `64cc`) | The item tables differ. The hundreds block of the weapon art keeps the type (31xx swords, 32xx spears, 35xx axes); pick within it |
| Props that are 3D models (character rows with sprite 0) | No sprite exists. Needs a model port |

D5 draws some ids at a different size: the event sprite 9271 carries an extra 0.67 node compared with D4's 9109, and
portraits are drawn at 0.67 (**Verified offline** and **From decomp**).

## Size and position

- **Sprite pixels per world unit differ.** At the default field of view D4 draws 8.795 sprite pixels per world unit and
  D5 10.854 (ratio 0.81). Body art has the same pixel heights in both games, and NIS keeps D4's offsets, so a part or
  effect placed at a fixed offset from a sprite sits about 23 % further out in D5. Multiplying sprite-relative offsets
  by 0.81 closed visible gaps (**From decomp**; checked on recorded D5 frames).
- Projection code: D4 `0x1402627d0`, `0x140435b50`, `0x140436750`; D5 `0x140309F70`, `0x1402F3430`, `0x1402F3F20`.
- **Effects behind the camera cone are not drawn**: see the
  [guide](../../../guides/porting-special-attacks.md#traps-looks-right-in-a-preview-wrong-in-the-game). D4 has the same
  test (`0x14015CF90`, `0x14015D470`).
- An object moved with `6672` mode 0 and a camera moved with `3220` ease differently when the ease is negative, so two
  that travel together can drift apart mid-move. D4's object mover is the same code; a larger D4 plane probably hides it
  (D4's camera handler was not checked). A `6630` onto the camera's look-at point reads the previous frame's
  value (**From decomp**).

## Effect models

D4 and D5 number effects differently. NIS's twin attacks give a map of about 180 ids. A mapped D5 model is a **look
substitute, not an equivalent**:

| Difference | Example | What to do |
|---|---|---|
| Size | Common ratio between a D4 model and its D5 partner is 1.2. D4 228 to D5 1906 is 6 x 5 smaller, which broke a grid built from pieces; D4 232 (180 x 100) to D5 1918 (160 x 90) left frame edges | Keep the converted D4 model, or scale the size operand |
| Blend | Several D4 reverse-subtract (darkening) models map to additive D5 ones, so black auras turn bright | Add `3cd6 slot, 3` after loading |
| Colour under neutral tint | D4 168 draws white-grey, D5 106 orange | Keep D4's model |

(**Verified offline**.)

## Voice, sound and palette

- `4632` takes `situation * 10000 + actor` and a volume. It asks the unit's **own** voice set, so it survives porting
  with no clip ids. D5's command has the same shape. The D5 Mod Kit development fork maps D4 situations 0 to 7 to D5
  voice categories 0, 1 and 2, 4, 6, 9, 10, 11, 13. The mapping is inferred from which events call each situation and
  only some rows are traced. `4630` names a voice by id and does not transfer this way.
- A D4 sound can match a D5 id that loops forever (D4 802 matches D5 2001). Use a one-shot copy then (**Verified offline**).
- `6430 actor, part, palette` recolours sprite parts. Carrying it gave D4's colour-coded ranger team its colours in D5
  (**Verified in game**, D5 Steam build).

## Open

- Why D4 keeps the Big Splash eruption upright when the camera tilts past 90 degrees and D5 does not: both use the
  same camera formulas in the code read so far. **Unknown**.
- D4 operand widths used by the converters were largely copied from D5; only some are independently checked.
- Multi-target bodies of converted attacks have mostly not been watched in game.

## Sources

- This project's offline tests, decompiled-handler comparisons and D5 recordings (2026-11 to 2026-12).
- [functions.md](functions.md) for dispatch, shared commands and actor numbers.
