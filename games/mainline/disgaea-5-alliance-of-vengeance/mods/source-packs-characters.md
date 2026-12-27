# Source packs: per-character faithfulness

How close each of the 237 characters brought into Disgaea 5 by the [source packs](source-packs.md) is to its source
game, part by part. Measured 2026-12-26 (before that 2026-12-03, with three more characters: the Disgaea 1 Complete
cannon units, which were dropped from the set). The method, the three states and the accepted types are explained in
[Judging whether a ported character is faithful](../../../../guides/judging-faithfulness.md).

Each cell compares the installed pack with the source game (**Verified offline**: renders and data read from the
user's own game copies, compared by script; nothing here is from game files):

| Mark | Meaning |
|---|---|
| ✓ | Matches the source |
| ≈ | Accepted difference (a ruled type; see the guide) |
| ✗ | Wrong, or not proven yet. The Notes column gives the cause the comparison found |

- **Anim**: every motion the pack carries, rendered beside the source motion at the source's key times.
- **Art**: cut-in and face.
- **Stats**: the source row's stored values (base stats, aptitudes, movement and the rest) against the pack's row.
- **Name** and **Desc**: the headline language slot (English; Japanese for Disgaea RPG, whose English release ended).
  Text is compared as hashes; no text is stored.
- **Voice**: *own* = the source game's own lines converted; *silent (as source)* = the source character has no voice;
  *—* = not recorded by the tracker.

Not in this table: evilities (Disgaea 4 and D2 map to D5 evilities labelled exact / adapted / lookalike; Disgaea 1
Complete uses stand-ins; designed ones for D1 Complete and Disgaea RPG come later) and special attacks (summary at the
end).

## Totals

| Part | Disgaea 4 | Disgaea 1 Complete | Disgaea D2 | Disgaea RPG | All |
|---|---|---|---|---|---|
| Animations | 43/44 | 26/35 | 6/12 | 123/146 | 198/237 |
| Art | 44/44 | 34/35 | 12/12 | 146/146 | 236/237 |
| Stats | 44/44 | 35/35 | 12/12 | 146/146 | 237/237 |
| Names | 44/44 | 35/35 | 12/12 | 146/146 | 237/237 |
| Descriptions | 42/44 | 35/35 | 12/12 | 145/146 | 234/237 |

Cells count characters that Match or are Accepted. On 2026-12-03 the animation row read 159 of 240. Part of the gain is
real: Disgaea RPG monsters now play the source game's own timelines and their own normal attack. A large part is the
comparison getting better: it had looked up Disgaea 1 Complete motions by Disgaea 5's motion number, although that game
numbers its motions differently ([motion names](../../../../formats/motion-names.md)), and it had not scored the monsters'
cast and attack motions at all. The nine Disgaea 1 Complete characters still marked ✗ look like comparison faults too: a
recheck on 2026-12-26 found their monster motions equal to the source part by part, with the difference in how the
checking tool draws mirrored cells and child sprites (**Verified offline**). They stay ✗ until the comparison itself
shows it ([why the comparison needs its own control](../../../../guides/judging-faithfulness.md)).

A sixth part was added on 2026-12-24: the other numbers a character row copies from its source game. No character fails it
(**Verified offline**): all 44 Disgaea 4, 12 Disgaea D2 and 146 Disgaea RPG characters pass, and the 35 Disgaea 1 Complete
characters are undecided. What is compared depends on what the source game stores:

| Source | Compared |
|---|---|
| Disgaea 4 | Movement, jump, throw, counter, critical rate, attack range, movement type, elemental resistances (it stores no weapon mastery per class) |
| Disgaea D2 | The same, without star resistance, plus mastery of the seven weapons |
| Disgaea RPG | Elemental resistances, and nine weapon ranks turned into Disgaea 5 mastery values by a fixed rule |
| Disgaea 1 Complete | Movement, jump, throw, counter, movement type, weapon mastery. Undecided: its mastery uses another scale (9 characters), and 29 characters have a value Disgaea 5 packs do not carry over, mostly "cannot throw" |

Largest open causes: Disgaea RPG "different picture in some motions" (22 characters), Disgaea 1 Complete "motion differs"
(7), and a Disgaea D2 rule for spawned actors that is not proven against the source yet (6).

## Disgaea 4 (44)

| Character | Kind | Anim | Art | Stats | Name | Desc | Voice | Notes |
|---|---|---|---|---|---|---|---|---|
| Arsailles | unique | ✓ | ✓ | ✓ | ✓ | ✓ | — |  |
| Ash | unique | ✓ | ✓ | ✓ | ✓ | ✓ | — |  |
| Asuka | unique | ✓ | ✓ | ✓ | ✓ | ✓ | — |  |
| Baltis | unique | ✓ | ✓ | ✓ | ✓ | ✓ | — |  |
| Chief | unique | ✓ | ✓ | ✓ | ✓ | ✓ | — |  |
| Des X | unique | ✓ | ✓ | ✓ | ✓ | ✓ | — |  |
| Garatea | unique | ✓ | ✓ | ✓ | ✓ | ✓ | — |  |
| Gig | unique | ✗ | ✓ | ✓ | ✓ | ✓ | — | anim: motion differs (two motions; Disgaea 4 timing starts at tick 0, cause not traced) |
| Graceus | unique | ✓ | ✓ | ✓ | ✓ | ✓ | — |  |
| Hugo | unique | ✓ | ✓ | ✓ | ✓ | ✓ | — |  |
| Krichevskoy | unique | ✓ | ✓ | ✓ | ✓ | ✓ | — |  |
| Kuro | unique | ✓ | ✓ | ✓ | ✓ | ✓ | — |  |
| Kyoko | unique | ✓ | ✓ | ✓ | ✓ | ✓ | — |  |
| Main Hero B | unique | ✓ | ✓ | ✓ | ✓ | ✓ | — |  |
| Marona | unique | ✓ | ✓ | ✓ | ✓ | ≈ | — | desc: cut at D5 width |
| Nagi | unique | ✓ | ✓ | ✓ | ✓ | ✓ | — |  |
| Nemo | unique | ✓ | ✓ | ✓ | ✓ | ✓ | — |  |
| Pirohiko Ichimonji | unique | ✓ | ✓ | ✓ | ✓ | ✓ | — |  |
| Pringer X | unique | ✓ | ✓ | ✓ | ✓ | ✗ | silent (as source) | desc: generated text, not source |
| Prinny Kurtis | unique | ✓ | ✓ | ✓ | ✓ | ✓ | — |  |
| Prism Red | unique | ✓ | ✓ | ✓ | ✓ | ≈ | — | desc: cut at D5 width |
| Psylos | unique | ✓ | ✓ | ✓ | ✓ | ✓ | — |  |
| Reprachon | unique | ✓ | ✓ | ✓ | ✓ | ✓ | — |  |
| Senator Kojiro | unique | ✓ | ✓ | ✓ | ✓ | ≈ | — | desc: cut at D5 width |
| Toro | unique | ✓ | ✓ | ✓ | ✓ | ✓ | — |  |
| Tromayer | unique | ✓ | ✓ | ✓ | ✓ | ✓ | — |  |
| Android (D4) | class | ✓ | ✓ | ✓ | ✓ | ✗ | — | desc: an ellipsis was added |
| Armor Knight (D4) | class | ✓ | ✓ | ✓ | ✓ | ✓ | — |  |
| Battle Suit (D4) | class | ✓ | ✓ | ✓ | ✓ | ✓ | — |  |
| Bouncer (D4) | class | ✓ | ✓ | ✓ | ✓ | ✓ | — |  |
| Death (D4) | class | ✓ | ✓ | ✓ | ✓ | ✓ | — |  |
| Death Saber (D4) | class | ✓ | ✓ | ✓ | ✓ | ✓ | — |  |
| Demon Beast (D4) | class | ✓ | ✓ | ✓ | ✓ | ✓ | — |  |
| Dragon (D4) | class | ✓ | ✓ | ✓ | ✓ | ✓ | — |  |
| Dragon Zombie (D4) | class | ✓ | ✓ | ✓ | ✓ | ✓ | — |  |
| Masked Hero (D4) | class | ✓ | ✓ | ✓ | ✓ | ✓ | — |  |
| Medic (D4) | class | ✓ | ✓ | ✓ | ✓ | ✓ | — |  |
| Mystic Beast (D4) | class | ✓ | ✓ | ✓ | ✓ | ✓ | — |  |
| Necromancer (D4) | class | ✓ | ✓ | ✓ | ✓ | ✓ | — |  |
| Prism Ranger (D4) | class | ✓ | ✓ | ✓ | ✓ | ✓ | — |  |
| Rifle Demon (D4) | class | ✓ | ✓ | ✓ | ✓ | ✓ | — |  |
| Roc (D4) | class | ✓ | ✓ | ✓ | ✓ | ✓ | — |  |
| Spirit (D4) | class | ✓ | ✓ | ✓ | ✓ | ✓ | — |  |
| Wood Golem (D4) | class | ✓ | ✓ | ✓ | ✓ | ✓ | — |  |

Classes are counted once per class family (six ranks each).

## Disgaea 1 Complete (35)

| Character | Kind | Anim | Art | Stats | Name | Desc | Voice | Notes |
|---|---|---|---|---|---|---|---|---|
| Alt. Overlord | unique | ✓ | ✓ | ✓ | ✓ | ≈ | silent (as source) | desc: source has no description |
| Antoire | unique | ✗ | ✓ | ✓ | ✓ | ✓ | own | anim: motion differs |
| Astro Carter | unique | ✓ | ✓ | ✓ | ✓ | ≈ | silent (as source) | desc: source has no description |
| Astro-One | unique | ✓ | ✓ | ✓ | ✓ | ≈ | silent (as source) | desc: source has no description |
| Astro-Two | unique | ✓ | ✓ | ✓ | ✓ | ≈ | silent (as source) | desc: source has no description |
| Carter | unique | ✓ | ✓ | ✓ | ✓ | ≈ | silent (as source) | desc: source has no description |
| Dark Durian | unique | ✓ | ✓ | ✓ | ✓ | ✓ | own |  |
| Dark Flonne | unique | ✗ | ✗ | ✓ | ✓ | ✓ | own | anim: blank where source draws · art: cut-in differs |
| Don Joaquin | unique | ✓ | ✓ | ✓ | ✓ | ≈ | silent (as source) | desc: source has no description |
| Dratti | unique | ✓ | ✓ | ✓ | ✓ | ≈ | silent (as source) | desc: source has no description |
| Gargo | unique | ✗ | ✓ | ✓ | ✓ | ≈ | silent (as source) | anim: motion differs · desc: source has no description |
| Ghoss | unique | ✓ | ✓ | ✓ | ✓ | ≈ | silent (as source) | desc: source has no description |
| Goleck | unique | ✓ | ✓ | ✓ | ✓ | ≈ | silent (as source) | desc: source has no description |
| Gordon | unique | ✗ | ✓ | ✓ | ✓ | ✓ | own | anim: blank where source draws |
| Hoggmeiser | unique | ✓ | ✓ | ✓ | ✓ | ✓ | silent (as source) |  |
| Jennifer | unique | ≈ | ✓ | ✓ | ✓ | ✓ | own | anim: motions D5 never plays are left out |
| Jn:Revamp | unique | ≈ | ✓ | ✓ | ✓ | ≈ | — | anim: motions D5 never plays are left out · desc: source has no description |
| Kurtis | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: source has no description |
| Lamington | unique | ✗ | ✓ | ✓ | ✓ | ≈ | own | anim: motion differs; timing differs · desc: source has no description |
| Maderas | unique | ✗ | ✓ | ✓ | ✓ | ≈ | silent (as source) | anim: motion differs · desc: source has no description |
| Manty | unique | ✓ | ✓ | ✓ | ✓ | ≈ | silent (as source) | desc: source has no description |
| Marjoly | unique | ✓ | ✓ | ✓ | ✓ | ✓ | own |  |
| Prism Blue | unique | ✓ | ✓ | ✓ | ✓ | ≈ | silent (as source) | desc: source has no description |
| Prism Yellow | unique | ✓ | ✓ | ✓ | ✓ | ≈ | silent (as source) | desc: source has no description |
| Sardia | unique | ✗ | ✓ | ✓ | ✓ | ≈ | silent (as source) | anim: feet offset; motion differs · desc: source has no description |
| Serra Winguard | unique | ≈ | ✓ | ✓ | ✓ | ✓ | own | anim: motions D5 never plays are left out |
| Shark King | unique | ✓ | ✓ | ✓ | ✓ | ✓ | own |  |
| Thursday | unique | ✗ | ✓ | ✓ | ✓ | ≈ | own | anim: motion differs · desc: source has no description |
| True Overlord | unique | ✓ | ✓ | ✓ | ✓ | ✓ | own |  |
| Vesuvius | unique | ≈ | ✓ | ✓ | ✓ | ✓ | own | anim: motions D5 never plays are left out |
| Vulcanus | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: source has no description |
| Vyers | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: source has no description |
| EDF Soldier | class | ≈ | ✓ | ✓ | ✓ | ✓ | silent (as source) | anim: motions D5 never plays are left out |
| Strider | class | ≈ | ✓ | ✓ | ✓ | ✓ | own | anim: motions D5 never plays are left out |
| Vampire | class | ✗ | ✓ | ✓ | ✓ | ✓ | own | anim: motion differs |

Motions that Disgaea 5 never plays are left out of the packs; that is an accepted type. Five D1 Complete descriptions
are untranslated Japanese in the source's English file (Dark Flonne, Shark King, True Overlord, Serra, Vesuvius) and are
carried as the source has them. Vyers (Mid-Boss) has a 32-bit sprite page the game never reaches; it was ruled out of
scope.

## Disgaea D2 (12)

| Character | Kind | Anim | Art | Stats | Name | Desc | Voice | Notes |
|---|---|---|---|---|---|---|---|---|
| Alex | unique | ✗ | ✓ | ✓ | ✓ | ✓ | own | anim: spawned-actor rule unproven |
| Baal Slave | unique | ≈ | ✓ | ✓ | ✓ | ✓ | silent (as source) | anim: stands on D5 ground line |
| Barbara | unique | ✗ | ✓ | ✓ | ✓ | ✓ | own | anim: spawned-actor rule unproven |
| Lilliel | unique | ✗ | ✓ | ✓ | ✓ | ✓ | own | anim: spawned-actor rule unproven |
| Plume | unique | ✗ | ✓ | ✓ | ✓ | ✓ | own | anim: spawned-actor rule unproven |
| Pringer Z | unique | ≈ | ✓ | ✓ | ✓ | ✓ | silent (as source) | anim: stands on D5 ground line |
| Virunga | unique | ✗ | ✓ | ✓ | ✓ | ✓ | own | anim: spawned-actor rule unproven |
| Xenolith | unique | ✗ | ✓ | ✓ | ✓ | ✓ | own | anim: spawned-actor rule unproven |
| Golem | class | ≈ | ✓ | ✓ | ✓ | ✓ | own | anim: stands on D5 ground line |
| Lantern | class | ≈ | ✓ | ✓ | ✓ | ✓ | own | anim: stands on D5 ground line |
| Living Armor | class | ≈ | ✓ | ✓ | ✓ | ✓ | own | anim: stands on D5 ground line |
| Shark Dragon | class | ≈ | ✓ | ✓ | ✓ | ✓ | own | anim: stands on D5 ground line |

The six D2 "Wrong" rows are one comparison rule that is not proven yet, not a known fault: what a unit draws when its
script spawns another actor stays open until D2's own spawn code is run, because a blank pack could otherwise pass. The
class faces that were listed as different on 2026-12-03 are equal: the comparison had not put both icons on the same
background.

## Disgaea RPG (146)

| Character | Kind | Anim | Art | Stats | Name | Desc | Voice | Notes |
|---|---|---|---|---|---|---|---|---|
| Aiko | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Aileen | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Ainikki | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Alexander | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Amagi | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Amane | unique | ✗ | ✓ | ✓ | ✓ | ≈ | own | anim: different picture in some motions · desc: cut at D5 width |
| Ao | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Apricot | unique | ✗ | ✓ | ✓ | ✓ | ≈ | own | anim: different picture in some motions · desc: cut at D5 width |
| Artina XENO | unique | ✗ | ✓ | ✓ | ✓ | ≈ | own | anim: different picture in some motions · desc: cut at D5 width |
| Asagi Asagiri | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Asagi Ghost | unique | ✗ | ✓ | ✓ | ✓ | ≈ | own | anim: different picture in some motions · desc: cut at D5 width |
| Ayame | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Barbara | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Beatrice | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Berkanan | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Beyond X | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Bieko | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Black Pii-chan | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Black Rabbit Usa | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Breezy Satina | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Bruist | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Ceefore | unique | ✗ | ✓ | ✓ | ✓ | ≈ | own | anim: different picture in some motions · desc: cut at D5 width |
| Cheshire Cat Majorita | unique | ≈ | ✓ | ✓ | ✓ | ≈ | own | anim: stands on D5 ground line · desc: cut at D5 width |
| Citri Smart | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Colossal Prinny (Blue) | unique | ✗ | ✓ | ✓ | ✓ | ✗ | own | anim: different picture in some motions · desc: source has no description |
| Creator Asagi | unique | ✗ | ✓ | ✓ | ✓ | ≈ | own | anim: different picture in some motions · desc: cut at D5 width |
| Cute Chacha | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Cute Mei Ling | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Dark Lord Valvolga | unique | ✗ | ✓ | ✓ | ✓ | ≈ | own | anim: monster drawn smaller · desc: cut at D5 width |
| Desco XENO | unique | ✓ | ✓ | ✓ | ✓ | ✓ | own |  |
| Diez | unique | ≈ | ✓ | ✓ | ✓ | ≈ | own | anim: stands on D5 ground line · desc: cut at D5 width |
| Emizel XENO | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Fallen Lord Valvatorez | unique | ≈ | ✓ | ✓ | ✓ | ≈ | own | anim: stands on D5 ground line · desc: cut at D5 width |
| Fenrich XENO | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Fighting Game Asagi | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Flame Empress Majorita | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Freyja | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Fubuki | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Fuji | unique | ✗ | ✓ | ✓ | ✓ | ≈ | own | anim: different picture in some motions · desc: cut at D5 width |
| Fuka XENO | unique | ✗ | ✓ | ✓ | ✓ | ≈ | own | anim: different picture in some motions · desc: cut at D5 width |
| Garbage | unique | ≈ | ✓ | ✓ | ✓ | ≈ | own | anim: stands on D5 ground line · desc: cut at D5 width |
| Gelato Valentine | unique | ✗ | ✓ | ✓ | ✓ | ≈ | own | anim: different picture in some motions · desc: cut at D5 width |
| Great Demon Fist Liezerota | unique | ≈ | ✓ | ✓ | ✓ | ✓ | own | anim: stands on D5 ground line |
| Haatan | unique | ✓ | ✓ | ✓ | ✓ | ✓ | own |  |
| Hado Zesshosai | unique | ✗ | ✓ | ✓ | ✓ | ≈ | own | anim: different picture in some motions · desc: cut at D5 width |
| Hanako | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Haru | unique | ✗ | ✓ | ✓ | ✓ | ≈ | silent (as source) | anim: different picture in some motions · desc: cut at D5 width |
| Hatter Sicily XENO | unique | ✓ | ✓ | ✓ | ✓ | ✓ | own |  |
| Henna | unique | ✗ | ✓ | ✓ | ✓ | ≈ | own | anim: different picture in some motions · desc: cut at D5 width |
| Hibana | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Higan Zesshosai | unique | ≈ | ✓ | ✓ | ✓ | ≈ | own | anim: stands on D5 ground line · desc: cut at D5 width |
| Hundred Knight | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Ice Empress Rozalin | unique | ≈ | ✓ | ✓ | ✓ | ≈ | own | anim: stands on D5 ground line · desc: cut at D5 width |
| Ivar | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Jusoso | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Kagemaru | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Keke | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Krai Andrey | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Lanzarote | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Lavily Lalula La | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Liam | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Liam's Pringer | unique | ✓ | ✓ | ✓ | ✓ | ✓ | silent (as source) |  |
| Liz Smart | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Lord Desdeath | unique | ✗ | ✓ | ✓ | ✓ | ✓ | own | anim: art rescaled; different picture in some motions |
| Love Mist Asagi | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Love Oracle | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Lucy | unique | ✗ | ✓ | ✓ | ✓ | ≈ | own | anim: different picture in some motions · desc: cut at D5 width |
| Magistrate Akuma | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Majolene | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Malefic Archdemon Overlord Zenon | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Malia | unique | ≈ | ✓ | ✓ | ✓ | ≈ | own | anim: stands on D5 ground line · desc: cut at D5 width |
| Mao XENO | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| March Usalia | unique | ≈ | ✓ | ✓ | ✓ | ≈ | own | anim: stands on D5 ground line · desc: cut at D5 width |
| Marlene | unique | ≈ | ✓ | ✓ | ✓ | ≈ | own | anim: stands on D5 ground line · desc: cut at D5 width |
| Master Big Star | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Mayfair | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Melodia | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Merome | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Misedor | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Mizuki | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Mochi Saber | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Mr. Champloo | unique | ≈ | ✓ | ✓ | ✓ | ≈ | own | anim: stands on D5 ground line · desc: cut at D5 width |
| NA | unique | ≈ | ✓ | ✓ | ✓ | ≈ | own | anim: stands on D5 ground line · desc: cut at D5 width |
| Nagisa | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Nezaria | unique | ✓ | ✓ | ✓ | ✓ | ✓ | own |  |
| Nitra | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Noel | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Nyandamon-chan | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Overlord Asagi | unique | ✗ | ✓ | ✓ | ✓ | ≈ | own | anim: different picture in some motions · desc: cut at D5 width |
| Pii-chan | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Pirilika | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Piyori | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Piyori XENO | unique | ≈ | ✓ | ✓ | ✓ | ≈ | own | anim: stands on D5 ground line · desc: cut at D5 width |
| Pringer V3 | unique | ✓ | ✓ | ✓ | ✓ | ✓ | silent (as source) |  |
| Pringer V8 | unique | ✓ | ✓ | ✓ | ✓ | ✓ | silent (as source) |  |
| Prism Black | unique | ✓ | ✓ | ✓ | ✓ | ✓ | own |  |
| Prism Green | unique | ✓ | ✓ | ✓ | ✓ | ✓ | own |  |
| Prism Indigo | unique | ✓ | ✓ | ✓ | ✓ | ✓ | own |  |
| Prism Orange | unique | ✓ | ✓ | ✓ | ✓ | ✓ | own |  |
| Prism Pink | unique | ✓ | ✓ | ✓ | ✓ | ✓ | own |  |
| Prism Purple | unique | ✓ | ✓ | ✓ | ✓ | ✓ | own |  |
| Prism White | unique | ✓ | ✓ | ✓ | ✓ | ✓ | own |  |
| Pudding Desco | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Rainier | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Raspberyl XENO | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Red Queen Seraphina | unique | ≈ | ✓ | ✓ | ✓ | ✓ | own | anim: stands on D5 ground line |
| Remilia | unique | ✓ | ✓ | ✓ | ✓ | ✓ | own |  |
| Rouen | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Rozala | unique | ✗ | ✓ | ✓ | ✓ | ✓ | own | anim: different picture in some motions |
| Ryubence | unique | ✓ | ✓ | ✓ | ✓ | ✓ | own |  |
| Saint Etna | unique | ≈ | ✓ | ✓ | ✓ | ≈ | own | anim: stands on D5 ground line · desc: cut at D5 width |
| Sakuya | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Sapphire XENO | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Sardine Thief III | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Seraphina XENO | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Sicily XENO | unique | ✗ | ✓ | ✓ | ✓ | ≈ | own | anim: different picture in some motions · desc: cut at D5 width |
| Siedl | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Songstress Officer Sakura | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Songstress Seashore | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Strategist Higan | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Suisen | unique | ✗ | ✓ | ✓ | ✓ | ≈ | own | anim: different picture in some motions · desc: cut at D5 width |
| Summoner Adell | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Surtr | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Sweet Omega | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Taro | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Thunderlord Laharl | unique | ≈ | ✓ | ✓ | ✓ | ≈ | own | anim: stands on D5 ground line · desc: cut at D5 width |
| Tia | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Tichelle | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Timmy | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Tink | unique | ✗ | ✓ | ✓ | ✓ | ✓ | own | anim: different picture in some motions |
| Tink XENO | unique | ✗ | ✓ | ✓ | ✓ | ≈ | own | anim: different picture in some motions · desc: cut at D5 width |
| Tino Shade | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Torachiyo | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Trenia | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Tria | unique | ✗ | ✓ | ✓ | ✓ | ≈ | own | anim: different picture in some motions · desc: cut at D5 width |
| Urumi | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Virunga | unique | ≈ | ✓ | ✓ | ✓ | ≈ | own | anim: stands on D5 ground line · desc: cut at D5 width |
| Visco | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| White Rabbit Salia | unique | ≈ | ✓ | ✓ | ✓ | ✓ | own | anim: stands on D5 ground line |
| Wise | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Yasuko | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Yeyasu | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Yubana | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Yui | unique | ✓ | ✓ | ✓ | ✓ | ✓ | silent (as source) |  |
| Yukimaru | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Zed | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |

Many Disgaea RPG animation rows also stand on D5's ground line, which is accepted; only the other causes are listed.
Twenty characters listed on 2026-12-03 as "source has no description" do have one, in another field or on a card found by
name. Only Colossal Prinny (Blue) has none: its fields are empty, a scan of all 267 master tables finds the name in five
other places without a text, and the community wiki has nothing (**Verified offline**).

## Special attacks

189 special attacks were installed when this was last counted by script (2026-12-15): Disgaea 4 80, Disgaea 1 Complete 76,
Disgaea D2 33. Since then three Disgaea 1 Complete healing attacks, one Disgaea 4 healing attack and the first Disgaea RPG
attacks were added. More than 100 others are held, or use Disgaea 5's own copy of the same attack.

The owner compares each attack, recorded in Disgaea 5, with footage or a capture of its source game. State on 2026-12-26,
counting the latest verdict on each attack, including three Disgaea 1 Complete attacks outside the 189 (**Verified in
game**, Disgaea 5 Complete Steam build):

| Source | Judged | Passed | Needs work |
|---|---:|---:|---:|
| Disgaea 4 | 73 | 68 | 5 |
| Disgaea 1 Complete | 61 | 60 | 1 |
| Disgaea D2 | 31 | 29 | 2 |
| Disgaea RPG | 5 | 0 | 5 |

A pass is one person's judgement of a clip, not a measured match, and some passes were given on a build that was changed
later. On 2026-12-01 the same count was 20 of 44 for Disgaea 4, and nothing had been judged for the other games. What
changed in between is on [porting special attacks](../../../../guides/porting-special-attacks.md) and on each game's own
page: [Disgaea 4](../../disgaea-4-a-promise-unforgotten/special-attacks.md),
[Disgaea 1 Complete](../../disgaea-1-hour-of-darkness/special-attacks.md),
[Disgaea D2](../../../spin-offs/disgaea-d2-a-brighter-darkness/special-attacks.md),
[Disgaea RPG](../../../spin-offs/disgaea-rpg/special-attacks.md).

## Sources
This project's generated finish-line status and per-character tracker (2026-12-26), its ruling log (accepted
differences), clip verdicts by the owner (2026-12-01 to 2026-12-26), and its text comparison (hashes only).
