# Bringing special attacks into Disgaea 5 with their own scenes

How a special attack from Disgaea 4, Disgaea D2 or Disgaea 1 Complete can play its **own** scene in Disgaea 5
(poses, movement, camera, effects, sound and hit timing), rather than a borrowed D5 animation with the source
game's numbers. This page covers how each source game stores its scenes, the conversion rules that turned out to
matter, and the traps that make a converted scene look right in a preview but wrong in the game.

All of this converts from the user's own game copies at build time. Nothing here ships game data. For how a
converter finds those copies, see [Building character packs from your own game copies](building-packs-from-your-own-game-copies.md).

**Status (2026-12-26).** 189 attacks have their own converted scenes: 80 from Disgaea 4, 33 from Disgaea D2 and 76
from Disgaea 1 Complete. A verdict comes from a recording of the Disgaea 5 game beside footage of the source game. The
latest verdict per attack (**Verified in game**, Disgaea 5 Complete Steam build):

| Source | Pass | Needs work | Not judged |
|---|---:|---:|---:|
| Disgaea 4 (80) | 68 | 5 | 7 |
| Disgaea D2 (33) | 29 | 2 | 2 |
| Disgaea 1 Complete (76) | 57 | 1 | 18 |

"Pass" means a reviewer accepted the look on one build. It is not a claim that every command was carried (many are
not), and a rebuilt attack needs a new look. Some of the unjudged are second copies of an attack already judged under
another character. Three Disgaea 1 Complete attacks outside these 189 also passed; the
[per-character page](../games/mainline/disgaea-5-alliance-of-vengeance/mods/source-packs-characters.md#special-attacks)
counts them. Disgaea RPG attacks are separate work. How a match is decided:
[Judging whether a ported character is faithful](judging-faithfulness.md).

Per game: [Disgaea 4](../games/mainline/disgaea-4-a-promise-unforgotten/special-attacks.md),
[Disgaea 1 Complete](../games/mainline/disgaea-1-hour-of-darkness/special-attacks.md),
[Disgaea D2](../games/spin-offs/disgaea-d2-a-brighter-darkness/special-attacks.md),
[Disgaea RPG](../games/spin-offs/disgaea-rpg/special-attacks.md).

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

The bytecode, actor numbers, timing and effect format of Disgaea 1 Complete are on
[its page](../games/mainline/disgaea-1-hour-of-darkness/special-attacks.md); Disgaea RPG's prefab and event scheme is on
[its page](../games/spin-offs/disgaea-rpg/special-attacks.md); Disgaea D2's is on
[its page](../games/spin-offs/disgaea-d2-a-brighter-darkness/special-attacks.md).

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
  values unchanged (**From decomp**). This covers offsets in sprite pixels only; world offsets placed beside a sprite
  are a different matter (see below).
- **Sound effects.** D4 and D2 sound ids can be mapped to D5's bank by comparing the audio. Ids that D5 loops forever
  must be replaced by a one-shot copy or dropped (**Verified offline**; loudness not yet checked).
- **Particles.** None of the three games has a particle table: emitters are built inline in the scene. The atlas has
  the same 12 cells in the same order, and colour operands widen from u8 to u16 (**Verified offline**).

## Rules that hold for any source game

| Rule | Why | Evidence |
|---|---|---|
| Remap every operand that names an actor, place or effect slot, not only the first | An unmapped second operand sends an effect to the wrong place | **Verified offline** |
| Give a copy of the caster a sprite it can find. A D5 copy of a unit (`6410` modes 0 and 1) uses bank `sprite ID + k`, where k is the last digit of the caster's bound art file if that digit is 1 or 2 (ids below 3000), else 0 | An imported character with sprite id 922 made its copies ask for bank 924: bound, visible, positioned, and nothing drawn (function `0x14014A220`, build B). Give imported sprites a base id ending in 0 or 3 to 9, or make the offset bank complete | **Verified in game** |
| Preload any art a scene creates that the battle has not loaded (portraits, event sprites) | A late bind can leave the object with no picture | **Verified in game** |
| Check the value the source handler receives, not the operand in the file | The operand's decoder, not its width, decides whether a variable is scaled. A converter that scaled every 4-byte variable sent an integer operand ten times too large and the effect was not drawn | **Verified in game** |
| Treat a substitute effect model or sprite as a different picture | Size, blend mode and colour differ ([examples](../games/mainline/disgaea-4-a-promise-unforgotten/special-attacks.md#effect-models)) | **Verified offline** |
| Compare sprite pixels per world unit between the engines before moving offsets | D4 and D5 differ by about 0.81, so parts drift off a body | **From decomp** |
| Watch where one engine has two objects and D5 has one | A hide meant for the battle unit hid the D5 caster | **From decomp** |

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

Corrections (2026-12): a `6840` on a drawn parent needs both `6c40` and D5's `6840`, because D4's command also scales
the parent's sprite. `6e12` and `6e16`, dropped in the twins, are needed when a scene creates art the battle has not
loaded. See [the Disgaea 4 page](../games/mainline/disgaea-4-a-promise-unforgotten/special-attacks.md#commands-that-differ).

Three substitutions seen in one first probe do **not** generalise: across all twins NIS carries `3c80` and `6684`
unchanged, and drops `2840` (backdrop end) without writing `2835`.

**Effect ids are renumbered.** D4 and D5 number effects differently (for example D4 55 → D5 506, 110 → 906, 164 → 2001).
The twins give a D4 → D5 effect-id map of about 180 ids, each from aligned spawns where both games create the effect at
the same point. Use D5's own effect where the map has one, but check its size and blend: several are only look-alikes
([2026-12 findings](../games/mainline/disgaea-4-a-promise-unforgotten/special-attacks.md#effect-models)).

**Measured gain.** On 21 twins held out of the learning set, a converter that carries every D5-registered command by
default, plus the learned actor, variable and effect-id maps and a short exception list, reproduced NIS's script better
than an approved-list converter on all but one attack: same-opcode share 0.865 vs 0.773, same opcode and operands 0.691
vs 0.600. Almost all of the gain came from "carry by default" plus the maps (**Verified offline**).

**First results (2026-12-01).** Five attacks built this way were compared by the owner with real D4 gameplay footage and
judged "95-99% accurate"; all 80 installed D4 attacks were then rebuilt the same way, and 78 of 79 cast and returned
control with no crash. Of 44 clips then judged, 20 passed and 24 needed work, mostly single missing or extra effects
(**Verified in game**, Disgaea 5 Complete Steam build). Later counts are at the top of this page.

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

**What the method got wrong later** (2026-12; all corrected by reading the handlers or the game):

- A twin "drop" can be an alignment artifact. A command next to a substituted one looked dropped in every pair, but
  both games' handlers were the same and it carries (`6c20`, **From decomp**).
- "NIS kept the bytes" does not mean the engines agree. NIS keeps offsets that D5 draws about 23 % further from the
  sprite, and keeps scale commands whose meaning differs.
- A rule copied from one or two twins often fails on the next attack. Change one thing and look at it.
- The twins say nothing about commands that never occur in one. Compare the two handlers for those.

## Record every command you do not carry

A converter should write, for every source command, either what it emitted or why it did not. Check that
**source = emitted + dropped with a reason + replaced by design**, per attack. These failures all hid behind a clean
log (all **Verified offline**):

| Blind spot | Measured |
|---|---|
| Receipts covered only the one-target body | Of 46,448 dropped instances in 80 D4 attacks, 35,594 were in multi-target bodies |
| Only one of four facing variants was replayed (D1 Complete) | 20,029 presentation commands in one, 80,071 over all four; 23 of 76 attacks differ by facing |
| A command skipped before the drop counter | The effect preload `3cf4` vanished with a count of zero |
| A rule list that never registered some "carry" opcodes | Five opcodes documented as carried were dropped every time |
| The installed scenes were not built by the current converter | All 33 D2 attacks differed; a rebuild would have lost about 10,000 carried commands. Keep the converter that built a pack with the pack |
| Too many targets for the event's local registers | An 8-target D2 attack needs more than 15 locals and fell back to a stock scene |

## Ranking gaps

- Separate drops **by design** (the damage commands D5's wrapper replaces, preloads that do nothing, setup flags) from
  drops that lose something.
- Rank by attacks affected, then instances. Raw counts mislead: one loop can produce thousands.
- Ask whether the command changes the picture or sound at all. A reset that does nothing visible is not a gap.
- A list of dropped commands is not a measure of how different it looks. A command that **was** carried can also be the
  cause (wrong units, wrong slot, a different handler), so judge what is on screen.
- Add new carries behind a switch, off by default, and turn them on for an attack only after looking at it. Carries
  change attacks that already passed: one batch touched 46 attacks, 34 of them accepted.

## Checking the result

- A verdict stands for one build. To see whether an accepted attack changed, compare the event trees with internal ids
  normalised, and hash the effect models they load.
- Check the recording before the converter. A "freeze" was a recorder that cut frames at an outdated scene length; a
  "missing particles" report was partly a cast on one target beside footage of three; a "missing glass dome" was a
  battlefield object in the source footage (look at the attack before and after).
- Find which element is wrong before fixing it. Two glows and a rectangle were first blamed on the wrong effect slot;
  reading every live slot, or comparing old and new frames pixel by pixel, settled it.

## Skip and damage

- Skipping midway restarts the scene as event + 200,000, but only while game flag 2211 is set
  (`0x14018F880`, build **B**). D5's stock set-up event sets it two frames in, and **every** damage-finalize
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

- **Camera cone.** D5 does not draw an effect whose base point is more than about 66 degrees off the camera's forward
  direction (cosine under 0.4) or nearer than 20 map units, unless `3ca5 slot, 1` was given, which also switches the
  effect to a fixed screen matrix and so does not help a world effect (`0x1401A8F50`, build B, **From decomp**). The
  part of a large effect that would be on screen disappears with it. A lava eruption that vanished in game is explained
  by this test (code reading and simulation). Disgaea 4 has the same test.

## Tools

[D5 Mod Kit](../tools/README.md) (eraser4521) provides the D5 side: the script reader, the scene simulator
(`choreo`), the Skills timeline editor and the effect model reader and writer. Its preview did not model several of
the traps above when this was written.

## Credits

Cryswar (Overlord Edition), Sorrow (Disgaea 5 engine research: effect model format and render notes), eraser4521
(D5 Mod Kit).

## Sources

- This project's offline tests, handler comparisons and Disgaea 5 recordings (2026-11 to 2026-12).
- NIS's Disgaea 4 attacks as shipped in Disgaea 5, compared command by command.
