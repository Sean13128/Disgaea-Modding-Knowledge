# Bringing special attacks into Disgaea 5 with their own scenes

How a special attack from Disgaea 4, Disgaea D2 or Disgaea 1 Complete can play its **own** scene in Disgaea 5
(poses, movement, camera, effects, sound and hit timing), rather than a borrowed D5 animation with the source
game's numbers. This page covers how each source game stores its scenes, the conversion rules that turned out to
matter, and the traps that make a converted scene look right in a preview but wrong in the game.

All of this converts from the user's own game copies at build time. Nothing here ships game data. For how a
converter finds those copies, see [Building character packs from your own game copies](building-packs-from-your-own-game-copies.md).

Status (2026-11-27): one attack per source game was converted with shared rules and played in a Disgaea 5 battle:
Dragon Claw (D4), Gigantic (D2) and Thursday's Robo Attack (D1 Complete). In each, every motion cue landed on the
expected frame, damage applied once per target, skip worked at the start and midway, and control returned
(**Verified in game**, Disgaea 5 Complete Steam build). A
D1 Complete → D5 scene converter for all attacks, and bulk D4/D2 conversion with the rules below, are built offline
(**Verified offline**).

Update (2026-12-03): all 80 installed D4 attacks were rebuilt from NIS's own D5 ports of D4 attacks (below) and judged
against real D4 footage: 20 of 44 judged so far pass. For how this project decides that an attack matches, see
[Judging whether a ported character is faithful](judging-faithfulness.md).

Cryswar reports that he already ports D1 Complete, D4 and D2 specials with their animations
(**Community-reported**: Disgaea modding Discord). The work on this page was done independently; comparing the two
would be a good check.

## How each game stores a scene

| Game | Where | Form | Route |
|---|---|---|---|
| Disgaea 4 | `script.dat` | The same command language as D5: groups of typed commands, the same actor numbers | Translate command by command (**Verified in game**) |
| Disgaea D2 (PS3) | scene scripts | D4's command language in big-endian byte order; 490 of 500 typed command records have the same operand widths as D4 | Byte-swap, then the D4 route (**Verified in game**) |
| Disgaea 1 Complete (Switch, PS4) | `script.dat`, effects in `start.dat` member 33 | Its own bytecode: `op u8, length u8, args` (op 7 uses a u16 length); event id = 2,000,000 + skill id | New decoder, then lower to D5 commands (**Verified in game**) |
| Disgaea RPG (JP) | Unity prefab `prefabs/effect/command/{back,front}/command<id>` | One Animator clip at 60 Hz, with named events (sound, voice, per-target hits, shake, move) and Unity particle systems | Cues convert; the particle visuals have no D5 equivalent (**Verified offline**) |

### Disgaea 1 Complete details (Switch v0 `main`)

- **Dispatch.** The battle code requests event `2,000,000 + skill + 10,000 × relative quadrant`, falls back to the
  base id, then to `2,100,000` (**From decomp**, confirmed by an emulated run of the interpreter).
- **Interpreter.** A shared VM with a 0xD2-entry opcode table at `0x71001edcc4`, interpreter `0x7100098370`
  (**From decomp**). Useful opcodes: `01` wait, `03/04` loop, `07` conditional block (u16 skip length), `12/61`
  start another event, `28/29/2c/0c` camera follow, distance, position and shake, `65` move relative to an actor,
  `66/67/6a` motions, `68` wait for animation ready, `24/6f` effect set-up and spawn, `78` damage display (`0x65`) and
  apply (`0x1e`), `87/88` voice, `8c` sound effect.
- **Actors.** `0x65` caster, `0x97` first target, `0xca` all targets, `0xa0..0xbf` mapped target slots.
- **Widths.** The handlers, not the length byte, decide some command widths (op `d0` consumes three payload bytes).
  A scanner that trusts the length byte loses commands.
- **Timing.** One D1 Complete tick maps to one D5 frame (both 60 per second) (**Verified in game**).
- **Effects.** Keyframed textured quads (position, rotation in 0.1°, scale %, frame, alpha keys), textures BC7 in the
  Switch's swizzled layout or 16-colour palettes stored B,G,R,A. They convert to D5 effect models (**Verified in game**).

### Disgaea RPG details (JP Android, il2cpp)

- A skill whose `resource_id` is 0 falls back to its own command id (`BattleCommandData.SetCommand`)
  (**From decomp**). With that rule every roster skill resolves to a prefab.
- The clip's events (`SEPlay`, `VoicePlay`, `DispDamageA..E`, `TargetDamageMotionPlay`, `ShakeCustom`,
  `StartMoveToTarget`) map onto D5 scene cues; the particle systems (often 20-150 per skill) do not
  (**Verified offline**).

## Rules that mattered (D4 and D2 into D5)

- **Don't whitelist commands.** A converter that kept only commands it knew lost whole visual groups that D5 plays
  natively: attached effects (`3c20/3c22`), effect moves, rotation, colour, speed and fade steps, blend mode,
  backdrop gradients, sprite turns and offsets, following (`6c00/6c04/6c08`),
  draw depth (`6492`), gravity (`6610`), sound effects and particles. Count and list every command you don't carry.
- **Effect slots as actors.** D4 and D2 address effect slot *i* as actor **700 + i**; D5 uses **7000 + i**
  (and 10700 + i → 17000 + i). Passing 700 + i through puts the effect at the scene origin
  (**Verified in game**).
- **"All targets" selector.** For follow and sprite-turn commands, D4 and D2's selector 202 means every target; map it
  to D5's 3603, not to the main target. Otherwise only the main target stops following and the others end up
  off their panels (**Verified offline**).
- **Sprite pixel scale.** D4 scales sprite offsets by 3/s but also draws with the same s, so the two cancel; carry the
  values unchanged (**From decomp**).
- **Sound effects.** D4 and D2 sound ids can be mapped to D5's bank by comparing the audio. Ids that D5 loops forever
  must be dropped (**Verified offline**; loudness not yet checked).
- **Particles.** None of the three games has a particle table: emitters are built inline in the scene. The atlas has
  the same 12 cells in the same order, and colour operands widen from u8 to u16 (**Verified offline**).

## Use NIS's own ports as the answer key

Disgaea 5 already contains NIS's own conversions of many Disgaea 4 special attacks (returning characters' specials,
monster and weapon specials, some generic skills). Each one is a **twin**: the same attack in D4's script and in D5's.
Diffing the twins tells you what NIS carried, replaced and dropped, which is far stronger evidence than reading
handlers and guessing. This replaced guesswork as the basis of this project's D4 converter.

**Finding twins.** Pair D4 and D5 skills by English name (case and punctuation folded), plus any mapping you already
have. Flatten both scenes into call order and align them by opcode (a plain sequence diff works). Keep a pair only if
both sides have at least 50 instructions, the larger share of aligned instructions is at least 0.70 and the smaller
at least 0.35. Those thresholds sit above a control set of 194 deliberately mismatched pairs (best control: 0.62 and
0.30). Read D4's skill id as a u16 at row offset 40 of `magic.dat`; reading it as u32 mis-reads 21 rows. Result: 57
distinct D5 scenes (59 pairs; two D5 scenes are each played by two D4 skills). Same name is not enough: two pairs
share a name but not the choreography (**Verified offline**).

**How close NIS stayed.** Example: D4 Tyrant Flughude against its D5 port. 1,856 of 1,996 D4 instructions pair with
the same opcode and 1,264 with identical operands; camera numbers are mostly identical (**Verified offline**).

**What the twins say, per D4 opcode** (204 opcodes seen in twins; "thin" = one or two attacks of evidence):

| Outcome | Opcodes | Notes |
|---|---:|---|
| Carry unchanged | 86 (+3 thin) | NIS kept the bytes |
| Carry with an operand rule | 29 | A consistent conversion, for example an actor or effect-id offset |
| Carry, operands vary | 29 (+1 thin) | NIS retuned values per attack; learning per-value rules added nothing |
| Substitute | 3 (+2 thin) | See below |
| Drop | 18 (+6 thin) | Includes `3cf4` (1,130 uses), `6e12`, `6e16`, `2840` |
| Unresolved | 24 (+3 thin) | NIS sometimes keeps and sometimes drops them |

Substitutions that hold across several attacks (**Verified offline**):

| D4 | D5 | Note |
|---|---|---|
| `6808` | `6c04` | The D4 node family `68xx` moves to D5 `6cxx` (+0x400), although D5 also registers `68xx` with the same widths. "Same number, same command" is not safe here |
| `6830` | `6c20` | |
| `6840` | `6c40` | Units change: D4 percent, D5 per mille. Take each substitution's operand relation from the twins |

Three substitutions seen in one first probe do **not** generalise: across all twins NIS carries `3c80` and `6684`
unchanged, and drops `2840` (backdrop end) without writing `2835`.

**Effect ids are renumbered.** D4 and D5 number effects differently (for example D4 55 → D5 506, 110 → 906,
164 → 2001). The twins give a D4 → D5 effect-id map of about 180 ids, each from aligned spawns where both games
create the effect at the same point. Use D5's own effect where the map has one instead of converting D4's.

**Measured gain.** On 21 twins held out of the learning set, a converter that carries every D5-registered command by
default, plus the learned actor, variable and effect-id maps and a short exception list, reproduced NIS's script better
than an approved-list converter on all but one attack: same-opcode share 0.865 vs 0.773, same opcode and operands 0.691
vs 0.600. Almost all of the gain came from "carry by default" plus the maps (**Verified offline**).

**In game.** Five attacks built this way were compared by the owner with real D4 gameplay footage and judged "95-99%
accurate"; all 80 installed D4 attacks were then rebuilt the same way, and 78 of 79 cast and returned control with no
crash. Of 44 clips judged against footage, 20 passed and 24 need work, mostly single missing or extra effects
(**Verified in game**, Disgaea 5 Complete Steam build, 2026-12-01).

**Limits.**
- The twins show what NIS kept, not that D4's and D5's engines read those bytes the same way.
- An operand-width table built by copying D5's widths and overriding a few D4 ones cannot then be cited as evidence
  that "425 of 440 widths are equal": that is how it was built. Independent evidence is D4's own operand parsers run
  offline (42 opcodes so far) and byte-exact round-tripping of D4's whole `script.dat` (24,004 of 24,036 events).
- D4 scenes run a median 25 frames longer than NIS's ports; carrying more commands does not change timing.
- 18 opcodes the old converter dropped never occur in a twin, so there is no evidence for them.
- Objects a D4 attack creates outside its skill script (the floating skulls of Keeper of Abyss) are not in the twin.

This works for D4 because D5 has many D4 twins. D1 Complete has 57 skills whose D5 copy is reused as is, D2 4; this
project has not used them as an answer key for those converters.

## Skip and damage

- Skipping midway restarts the scene as event + 200,000, but only while game flag 2211 is set
  (`script_frame_driver` 0x14018F880). D5's stock set-up event sets it two frames in, and **every** damage-finalize
  command clears it (**From decomp**, behaviour **Verified in game**).
- So a scene can be skipped midway only until its first damage finalize. 577 of 610 stock skill scenes work this
  way. A "skip doesn't work" report is usually a press after that point.

## Traps: looks right in a preview, wrong in the game

- **Effect vertex colour order.** In D5 effect models the four colour floats at vertex +0x24 are **A, R, G, B**, and the
  shader doubles them. Writing R, G, B, A turned a blue effect lime green in game (**Verified in game**).
- **Effect node position units.** D5 builds each node's translation as (x·10, −y·10, z·10) and uses vertex positions
  as stored. Storing node positions in vertex units puts every part ten times too far out (**Verified in game**).
- **Helpers fall.** A scene-created helper actor that is lifted into the air is pulled back down by D5's gravity.
  Effects attached to it come down with it: D2's Gigantic storm cloud ended at unit height (**Verified in game**).
  D5 gives every new object a gravity of 0.163 per frame²; command `6610 actor, v` sets it (v/100, 0 = float). D4 and
  D2 have the same command with the same meaning, and their scripts already float such helpers with `6610 a, 0`.
  Carrying `6610` keeps the cloud in the sky (**Verified in game**); it changed positions in 73 of 77 D4 and 26 of 32
  D2 attacks (**Verified offline**).
- **Draw depth.** `6492` sets a per-unit sort bias; without it, a large copy of the caster draws in front of everything
  (**From decomp**).

## Tools

[D5 Mod Kit](../tools/README.md) (eraser4521) provides the D5 side: the script reader, the scene simulator
(`choreo`), the Skills timeline editor and the effect model reader and writer. Its preview did not model several of
the traps above when this was written.

## Credits

Cryswar (Overlord Edition), Sorrow (Disgaea 5 engine research: effect model format and render notes), eraser4521
(D5 Mod Kit).
