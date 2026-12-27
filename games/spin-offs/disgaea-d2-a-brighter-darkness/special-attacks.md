# Disgaea D2: special attacks, and converting their scenes to Disgaea 5

What is known about D2's special attack scenes, mostly from moving them into Disgaea 5. D2 scenes use [Disgaea 4's scene
language](../../mainline/disgaea-4-a-promise-unforgotten/special-attacks.md), so read that page too. Rules that hold for
every source game are in [Bringing special attacks into Disgaea 5](../../../guides/porting-special-attacks.md).

**Builds.** D2 is PS3 BLUS31313, `script.dat` from `START_4.dat`. Addresses are marked 1.00 (disc) or 1.40 (update).
"Twin scenes" below are the 76 to 81 attacks that both D2 and D5 ship, so NIS's D5 version shows what NIS changed
(**Verified offline**, this project's comparison, 2026-11 to 12). A twin result says what NIS did, not what D5 will draw.

## Where the data is

| Data | Where |
|---|---|
| Scenes | `script.dat`; a skill's root event is `12,000,000 +` skill ID (**From decomp**, table at `0x1FDAC0`) |
| Weapon items a scene shows | `mitem.dat` in `START_4.dat` ([data](data.md#mitemdat-items)) |
| Event-only art (ids 9xxx) | `ANM_HI*.dat` |

## The language is Disgaea 4's

- Big-endian, with tagged operands (a literal of the declared width, or a 16-bit variable).
- The executable's typed command registrations give each operand's width: all 500 typed ones match the widths a
  Disgaea 4 / Disgaea 5 reader uses for the same numbers, so D2's widths are confirmed by D2's own code
  (**From decomp**). Six commands have their own layouts.
- D5 registers 238 of the 241 command numbers found in the twin scenes under the same number. **The same number is
  not always the same command** (**Verified offline**).
- D2 ships its own scene for every skill: the 34 skills that exist in both D4 and D2 all differ.

## What NIS changed in its own D5 ports

| D2 | D5 version | Note |
|---|---|---|
| `6800`, `6808`, `6810` (attach, follow, detach) | `6c00`, `6c04`, `6c08` | D5 also registers the `68xx` numbers, but they do something else |
| `6820` (turn an attached child; last operand: relative) | `6c10` when relative is 1, `6c14` when 0; last operand dropped | |
| `6830` (direction) | `6c20`; 5 becomes 0, 3 becomes 2, 4 becomes 3 | Other values are not settled |
| `6840` (scale, percent) | `6c40` (per mille), values x10 | x8 was seen where the frame operand is 6 or 24 |
| `5020` screen tint | Stays `5020`; red, green, blue 80 become 60 | |
| `4610` / `4612` / `4618` sound effects | Same effect ID in 4,685 of 4,803 cases; volume x about 0.63 (80 / 127) | The ratio is NIS's choice, not a loudness measurement. A few IDs loop in D5 |
| `4632` voice by actor | Same shape; D2 situations 1, 2, 4, 6, 7, 9 become D5 categories 2, 4, 6, 10, 11, 13 | |
| `6470` (unit shadow) | Second operand x3 | |
| `41a0` / `41a1` (absolute moves) | Offsets x 2/3 | |
| `3c00` effect spawn | Effect ID renumbered; none of 211 keeps its number | D2 and D4 use the same effect numbers: 158 of 169 shared IDs map to the same D5 effect |
| Camera commands `3220`, `3240`, `3258`, `3280` | Unchanged | |
| `6488` unit visibility | Kept (295 of 329) | |

The D2 and D5 versions of a twin scene also run the same length (median difference 0 frames on 26 held-out pairs; D4
ports run about 25 frames longer). A public gameplay video shows the same for D2: the skill-name banner stays up for
the scripted length (median difference 4 ticks on 11 attacks).

## Actors, places and created actors

- Numbering follows D4: caster 1064, main target 151, area targets 160 to 191, every target 202, scene-made actors
  from 1000. In D5 these become 1256, 3600, 3000+ and 3603.
- **`6488` hides the caster.** A scene that turns the caster into something else hides `1064` and draws a new actor in
  its place. If a converter drops `6488`, the caster stays standing under the new art; if it carries `6488` without
  the new art, the caster vanishes.
- **`6402` with a 9xxx look** loads an event sprite. The same number is not the same art in D5: D2's 9228 is a kart,
  D5's 9228 is an unrelated character. Import D2's bank under a free number.
- A D2 bank stores the transform's pivot index in the last word (`+6`), while D5 reads it from `+4`. Swap the two when
  importing **any** D2 bank, event sprites included. Without the swap every part is drawn from its corner: the sprite
  sits low and to one side. A check that compares the import with an equally unswapped source cannot see this; check
  that the feet sit on the origin. (**Verified offline**)
- **`6403` shows a weapon item**, `64c8` / `64cc` preload and release it. Item IDs and weapon art numbers are each
  game's own: match by NIS's own choices, then by name, then by comparing the art. Matching by art number fails.
- `6410` makes a copy of a unit. `6420` must still destroy such copies, and a `640a` wait on a visible copy must be
  kept.

## Voices

- `4632` asks the actor's own voice set and ports by category (table above).
- `4630` names one clip. It has no D5 counterpart unless you import that character's clips as D5 custom voice lines
  and point the command at the new line. Doing that for the imported unique characters covered 188 of 280 calls; the
  rest name clips that are not among the battle lines those characters had imported. (**Verified offline**)
- `4620` / `4622` play message-window voice lines; no D2 to D5 line map exists. **Unknown**

## Mounted attacks

D2's riding attacks are skills with group 11 (IDs 30111 to 32201). 29 of their 30 scenes call a helper event,
3170002, which copies the caster and the target and shows two portraits; no other skill calls it
(**Verified offline**). The scenes address ordinary actor numbers, so the rider pairing is inside the engine and is
**Unknown**. D5 has combination attacks and Magichange, but no mount.

## Watching a source scene

A build of the [native port](https://github.com/Sean13128/disgaea-d2-recomp) patched to call guest functions can play a
scene directly (**Verified in game**, port of version 1.00):

- Calling the guest function `0x8d8a4` with the event ID plays that scene. Run it from a battle map with a unit
  deployed; no skill or unit setup is needed.
- You get the scene's effects and camera, not a real cast: the caster's own pose is not shown, no damage resolves,
  and the battle stays locked afterwards, so start a fresh run for each scene.
- The first changed frame is 2 to 3 frames after the call, and the game runs at 60 frames per second of game time.

## Method: carry by default

Converting only a list of known commands lost visible parts of almost every attack (hearts, a storm cloud, a swirl,
whole prop sets), because effect movement, effect colour, blend modes, sprite turns and particles were not on the
list although D5 has them. Carrying every command D5 registers, with the changes above, and then dropping only what
NIS drops, matched NIS's scripts much better: same command and operands on 85 % of instructions in held-out pairs,
against 68 % for the list (**Verified offline**). Check for effects or backdrops left on screen at the end.

## Open

- 31 of the 33 converted attacks were judged from Disgaea 5 recordings: 29 passed, 2 need work (**Verified in game**,
  2026-12-26). A pass is one person's judgement of the look; timing and sound were not measured one by one.
- `44df` is kept by some NIS scenes and dropped by others; D4 appears to resize particle pools with it and D5 to
  reset them. **Unknown**
- Commands with no twin evidence: `2836`, `3cfd`, `6468`, `6720`, `6e24`, `6e30`, `6e32`.

## Sources

- This project's offline tests: D2 scene reader and converter, the D2/D5 twin-scene comparison, and native-port scene
  captures (2026-11 to 2026-12).
- Gameplay reference: "Disgaea D2: All Unique Character Skills + All DLC", YouTube `UKaWGejWax8`.
