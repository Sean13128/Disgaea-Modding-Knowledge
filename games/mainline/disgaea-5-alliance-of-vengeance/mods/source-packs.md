# Source packs: classes and characters from other Disgaea games

- **Author:** Sean13128 (with AI agents), built on D5 Mod Kit · **Game:** Disgaea 5 Complete PC (Steam build)
- **Status (2026-12-26):** 237 characters from four games installed and playable; game systems proven on imports from
  every source game; about 190 special attacks installed with their own scenes, 157 of the 170 judged so far passed by
  the owner · **License:** the tools are MIT; packs are built from each user's own game copies

This page documents what the packs do and how they interact with the game. It does not reproduce them. How close each
character is to its source game: [per-character faithfulness](source-packs-characters.md).

## What they do

| Source | In scope | State |
|---|---|---|
| **Disgaea 4** | 26 unique characters and 18 class families (six ranks each), plus voices | Installed. Animations 43 of 44, descriptions 42 of 44; art, stats and names 44 of 44; 80 special attacks rebuilt from NIS's own D5 ports of D4 attacks |
| **Disgaea 1 Complete** | 32 unique characters and 3 class families (HD art from the Switch/PS4 release) | Installed. Animations 26 of 35, art 34 of 35; stats, names and descriptions 35 of 35; 76 special attacks converted by a D1 Complete scene converter |
| **Disgaea D2** | 8 unique characters and 4 class families | Installed. Animations 6 of 12 (one unproven rule covers the other six); everything else 12 of 12; 33 special attacks |
| **Disgaea RPG** | 146 unique characters, plus outfits (costumes) on high class ids | Installed. Animations 123 of 146, descriptions 145 of 146; art, stats and names 146 of 146 (Japanese text; English from the community wiki); the first special attacks are in trial |

Counts are characters that match the source or differ only in a ruled, accepted way (**Verified offline**; method in
[Judging whether a ported character is faithful](../../../../guides/judging-faithfulness.md)). Where the same class
exists in several games, one version is kept: D5 first, then D4, then D2, then D1 Complete. Disgaea 2 and Disgaea 3
are out of scope.

**Game systems on imports** (**Verified in game**, one live proof per source game, by a test that can fail): recruit,
weapon mastery, subclass, reincarnation, and save and reload including a Character Bank save, all proven for all four
source games.

## How they load
As D5 Mod Kit mods: archive overlays and the Kit's executable patches. The class and evility extensions come from the
Kit's development fork.

## What they touch

| Part of the game | How |
|---|---|
| `char.dat`, `JobRank.dat` | Six rank rows per class with the source game's stored stats, aptitudes, titles, movement, jump, throw, counter, crit and elemental resistances. Weapon mastery, weapon resistances and animation timing come from a D5 template class (D4 has no per-class equivalents). Star resistance 0 (D4 has no Star element) |
| Class IDs | Reserved "Dummy" families first, then new families outside the game's own ranges, with the inlined "is generic" tests widened ([D5 modifiable](../modifiable.md#generic-classes)) |
| Unlock flags | `17283 + 6 × family index + rank`, in the game's class-unlock block |
| Class mastery | Spare mastery slots 47–52 in the unit record (six classes at a time), leased per family for good |
| `Skill.dat` (evilities) | New rows owned by the class. The source's innate evility is built in; rank evilities become **character-type** Skill Shop entries (`source = 4`, since `source = 3` crashed the shop for classes without mastery). Each new evility **works like** a mapped D5 evility with D5's numbers, labelled exact / adapted / lookalike |
| `magic.dat` (skills) | New rows copied from the mapped D5 skill and its animation, learned at the source game's levels |
| Sprites, faces, cut-ins | Source sprites converted to D5's anm format and fitted into the template's animations; ten palettes per class from the source; white backgrounds made transparent |
| Voices | D4 lines converted to D5's format; six D4 situations mapped so far |

## Problems found and fixed
These became general rules on [D5 modifiable](../modifiable.md#crash-causes-found-in-practice):
- A stray `%` in an evility description crashed the Skill Shop (descriptions are printf formats).
- A long class description froze the Recruiter (fixed 256-byte field).
- Male classes given female vanilla voice sets spoke with female voices.
- Class titles over 18 characters overran their box.
- Imported classes and Overlord's both claimed unlock flags 17283+, mastery slots 47–52 and rows 1350–1355.

## Lessons for modders
- Stats can be copied faithfully. Evilities mostly can't, because D5's evility behavior is code: label every
  adaptation.
- Special-attack scenes can be converted with their own choreography. For D4, NIS's own D5 ports of D4 attacks are
  the answer key ([porting special attacks](../../../../guides/porting-special-attacks.md#use-niss-own-ports-as-the-answer-key)).
- Most hard work was in the art: fitting another game's complete poses into D5's multi-part animations.
- Count "not measured" as wrong, rule on types of difference rather than items, and never record "the source has
  none" without proof ([judging faithfulness](../../../../guides/judging-faithfulness.md)).

## Sources
This project's generated finish-line status and tracker (2026-12-26), ruling log, prior-art map (2026-10-26), D4 → D5
porting handoff and playtest triage reports; D5 Mod Kit development fork `docs/D4_IMPORT.md`, `docs/CLASSES.md`,
`docs/MASTERY.md`.
