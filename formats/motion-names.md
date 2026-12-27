# Motion ids and what they mean, across games

Animation ids in [anm](anm.md) files are plain numbers. This page collects what is known about what each id *is* (walk,
idle, hit reaction, a weapon swing) and how that carries from one game to another. It exists because a number is a slot:
D4, D2 and Disgaea 5 share most numbers, D1 Complete renumbers some jobs, and a converter that does not check will pick
the wrong pose.

**Used by:** Disgaea 5, Disgaea 4, Disgaea D2, Disgaea 1 Complete (anm files); Disgaea RPG (Unity, names only).

Evidence labels are on every row group. Names are plain-word labels chosen by this project; where the Disgaea RPG developers
named the same drawing, that is said so. Nothing here reproduces game text or art.

## Are the motions named anywhere?

**Verified offline** (searched 2026-11-25): **no.** None of the anm files, the Disgaea 5 animation-table database, Disgaea 4's
animation-info file, the executable string tables of Disgaea 5, 4 or 1 Complete, or the function names recovered from the Disgaea 5 executable hold a table of pose names.

- anm animations carry a numeric id (u16) and no string table ([anm](anm.md)).
- Disgaea 5's `Anime_TableDataBase.dat` has 284 rows of three integers (row id, a motion base such as 1000, 1010, 1050,
  1500, 2070 or 4000, and a small parameter), grouped per body and closed by a `-1, -1` row. It lists which motion bases a
  body offers; it names nothing.
- Disgaea 4's `AnimeInfo.dat` holds 49 large multi-motion sheets whose purpose is **Unknown**.
- The only named animations are **Disgaea RPG's**: its sprite atlases name each drawing (stand, walk, damage, squat, dash,
  attack by weapon family, launch, lift, roll ...) and its animator clips name the situations (walk, wait, damage, dead, jump,
  lift, throw, magic start and end, attacks). RPG draws the same humanoid poses as Disgaea 5.

## How an id is built

**From decomp** (D5 and D4 code; D1 Complete from its state table): a motion id is **pose number × 10 + facing digit**. The
front view ends in 1, the back view in 7 (front + 6); the engine mirrors the other directions
(see [anm](anm.md#variants-by-game)). So `1001` is pose 100 seen from the front and `1007` the same from behind.

Pose numbers the game code itself writes (**From decomp**; D4 re-checked in its executable, D5 from the decomp, D1 Complete from its own state table):

| Pose | Meaning | Where seen |
|---|---|---|
| 100 | Idle | D5, D4 |
| 1 | Walk (set while a unit moves) | D5, D4 |
| 10 | "Ready" while an action sequence runs | D4 |
| 106 | A unit being carried | D5, D4 |
| 110 | The lifter | D5, D4 |
| 113 | Holding | D5, D4 |
| 114 | Dangling carried unit (alias of 106) | D5 |
| 115 | Being hit (field) | D5 |
| 118 | Hit reaction, about 60 frames | D5 |

Weapon swings are one id per weapon family, with the same family order in D4 and D5 (**From decomp** for D4, via the script
that starts the attack event; **Verified offline** for D5 cells): 2001 fist, 2011 sword, 2021 spear, 2031 bow, 2041 gun,
2051 axe, 2061 staff or arms-up pose. 3001-3061 repeats the set in D5 (the second attack of a pair).

## The number is a slot: ask who requests it

**Corrected 2026-12-21.** This page used to say that no single table of names fits all games. That is too broad. What
holds:

- **Disgaea 4, D2 and Disgaea 5 use the same numbers for the same jobs.** A difference in pictures or timing is mostly a
  redrawn motion, not a moved one.
- **Disgaea 1 Complete renumbers several jobs** (tables below).
- A motion is known by **who asks for it**, never by its number alone. "Motion 1581" on a Disgaea 5 body is a slot.

To classify a motion on a ported body, ask in this order:

1. Who asks Disgaea 5 for this slot on this kind of body? The engine (stand, walk, hurt), the normal attack, a skill, or
   nobody.
2. Which source motion does the same job? Same number in D4 and D2, often another in D1 Complete, a clip name in
   Disgaea RPG.
3. Does this character's source body draw that motion? Read its whole motion list from the game file.
4. What did the port really put in the slot? Compare its pictures with every motion of the source body. Do not trust the
   number or a label.

| Result | Meaning |
|---|---|
| Same / renumbered | Source motion, same or another number |
| One-for-many | D5's 13 hit slots (1141 to 1261) and 1071 / 1081 all show the source's one hurt motion, 1061 |
| Stand-in | The source never drew it and D5 can ask for it. Judge only whether it looks sensible |
| Filler | The source never drew it and nothing traced asks this kind of body for it. Weaker than a stand-in verdict: untraced requesters may exist |
| Number clash | The source's own motion with this number means something else in D5 |
| Fault | The source has the right motion and the port plays another, or stands still |

On one project's ports this mattered: a rig that sent D1 Complete monster motions to the wrong numbers had 143 wrong front
slots in 25 banks, and the status page had labelled many of them "not in the source" (**Verified offline**, fixed
2026-12-21).

### D4 and D2 keep Disgaea 5's numbers

**Verified offline**: monsters NIS shipped in more than one game, checking whether the same number draws the same
pictures. Nearly every miss is a motion that was redrawn (no picture in common).

| Slot | D2 to D4 (133 monsters) | D4 to D5 (42) | D2 to D5 (50) |
|---|---|---|---|
| 1 stand | 112 of 114 | 33 of 38 | 38 of 45 |
| 1051 jump | 72 of 72 | 33 of 36 | 41 of 45 |
| 1091 cast | 49 of 49 | 20 of 22 | 30 of 32 |
| 1141 hit reaction | 63 of 66 | 29 of 33 | 31 of 36 |
| 2071 normal attack | 48 of 48 | 18 of 20 | 23 of 25 |

Humanoids use other sheets, so pictures cannot be compared. Of 36 shared D4 / D5 slots with pictures, 33 have the same
last key time (not 11, 21, 3031). D4's and D2's extra ids 10000 to 14081 are copies of the base motion (14 of 14 sampled
D4 pairs).

### D1 Complete monsters: seven jobs moved

**Verified offline** (picture match against NIS's twins in D5, D4 and D2, and separately the script that requests each
pose).

| D5 slot | Job | D1 Complete motion |
|---|---|---|
| 2071 | Normal attack | 1501 |
| 1091 | Cast a spell | 1071 |
| 3071 | Monster skill pose 307 | 2031 |
| 4001, 4011, 4021 | Monster skill poses 400, 401, 402 | 2001, 2011, 2021 |
| 1141 to 1261 | Hit reactions | 1061 |

1, 11, 21, 1001, 1011, 1021, 1031, 1041, 1051 and 1061 keep their number. So D1 Complete's 1071 is casting, not an attack.
Exceptions named by their own attack events: one unique (id 2200) attacks with 2031, and the Vampire body plays 1601 then
1501.

### D1 Complete humanoids: the shared set, read key for key

Pictures and key times identical (**Verified offline**), D5 slot from D1 Complete motion:

| D5 slot | D1C | D5 slot | D1C | D5 slot | D1C |
|---|---|---|---|---|---|
| 1, 11, 21, 1021 to 1061 | same | 2031 | 2541 | 3021 | 2561 |
| 101 | 1 | 2041 | 2551 | 3031 | 2641 |
| 1101, 1111 | 1091 | 2051 | 2571 | 4001 | 1601 |
| 1131 | 2671 | 2061 | 2071 | 4021 | 2111 |
| 2001 | 1501 | 3001 | 2511 | 4031 | 2141 |
| 2011 | 2521 | 3011 | 2661 | 4041, 4051 | 2161, 2101 |
| 2021 | 2531 | | | | |

Same pictures but D5's own timing or order: 31, 41, 1091, 3041, 3051, 3061, 4011. D5 plays 1091 (cast) with a 2-tick stand
before the arm rises, while D1 Complete's 1071 holds the raised arm from the first tick. That is how D5 animates every
humanoid, not a port fault. The same holds for weapons: D5's staff attack (2061) shows what D1 Complete calls 2071,
while D1 Complete's own staff attack is 2571, the axe swing.

### Monster normal attacks need a script too

A monster's normal attack and counter are a script event, not a fixed motion. D5 starts event `12010000 + sprite id`;
for a character id up to 2000 (outside a table at `0x140A0D968`) it starts `12010000 + id // 10 * 10` (**From decomp**:
the function at `0x140544580`, build **B**). If the event does not exist it plays the default `11000000`: pose 200 for
18 ticks, never 2071, so a correct 2071 is never shown (**Verified in game**, 2026-12-21: a ported monster stood still
through its attack until the event was added).

## Which motions each kind of body has

**Verified offline** (animation files of D5, D4, D2, D1 Complete, and the Disgaea RPG clip sets, 2026-12):

- No monster body has the weapon-type attack set, the lifter pose (1101) or the holding pose (1131; D1 Complete 2671):
  none of 66 D5, 38 D4, 49 D2 and 99 D1 Complete monster bodies.
- Take out weapon (1041) is on a few Prinny-type monsters only (3 D5 banks).
- No humanoid has the monster normal attack (2071 / 3071: 0 of 80 D5 bodies; no `attack` clip on 133 Disgaea RPG
  humanoids).
- Disgaea RPG monster looks do carry lift and throw clips (36 of 37), unlike the other games' monsters.

## The bridge: shared humanoid drawings

The names of Disgaea RPG can be carried to D5 and D1 Complete because they **draw the same poses**:

- **D5 and D1 Complete** (**Verified offline**): D1 Complete draws an HD humanoid with D5's own animation module. Its shared
  block 1 is D5's resident block 1 renumbered: across the 15 humanoid D1 Complete packs studied, all 120 distinct (texture,
  rectangle) cells it draws exist in D5's block 1 with the same rectangle. Cell *numbers* differ after about index 42, so
  match by rectangle. Of 105 D1 Complete motions, 93 equal a D5 resident motion key for key.
- **D5 and Disgaea RPG** (**Verified offline**): the RPG humanoid atlas holds the same drawings. A calibration over 18 vanilla
  D5 generic classes against their RPG twins gave exact pixel matches on most cells, and RPG's 48 front and 43 back "standard
  humanoid" rectangles equal named atlas sprites for 127 of 170 RPG looks (75%); the rest are monsters and other layouts.
- **D4 and DD2** (**Verified offline**): **no bridge.** They draw humanoids with their own art and cell sizes (a walk cell of
  96 × 176 against 112 × 192): 1 of 140 distinct D4 cells equals a D5 cell, 1 of 544 for DD2. A silhouette matcher calibrated on
  D1 Complete (where the answer is known) found only 31% exact and 43% same-family, too weak to name anything.
- **Monsters** have no shared cells, but **corrected 2026-12-06**: the Disgaea RPG atlases can still name their drawings,
  one body at a time (next section).

## Monster motion names on Disgaea 5's templates

**Verified offline** (2026-12-06): the sprite names of Disgaea RPG joined to the drawings of 21 vanilla D5 monster classes.
A name says which drawing the slot shows, not when the game plays it.

| D5 slot | Shows | Templates agreeing, of 21 |
|---|---|---|
| 2071 | Attack | 20 |
| 3071 | Attack drawings (own role not measured) | 19 |
| 1091 | Cast | 17 |
| 1111 | Held stand | 15 (narrow) |
| 1141 to 1251 | Damage drawing | 15 |
| 1261 | Damage drawing | 19 |
| 1121 | Squat (a weak description, not a name) | 8 |
| 8000 | Draws nothing | |

1501 to 1561 and 4001 to 4021 show each body's own attack, magic or lift drawings; there is no common name. No name was
found for 1571 to 1681, 8601, 8611, 2, 4 and 8.

## What is established

Confidence grades used here: **confirmed by code** (game code requests that pose for that game, and the cells agree where the
bridge exists); **consistent** (cells, an RPG clip and structure agree); **single source** (one of them only).

| Motion (front id) | Draws | D5 | D1 Complete | D4 |
|---|---|---|---|---|
| 1 | Stand pose | confirmed by code | single source | confirmed by code (pose 0) |
| 11 | Walk cycle (six poses, back to the first) | confirmed by code | consistent | confirmed by code |
| 21, 1011 | Also a walk cycle (not a hurt, not an alternate idle) | consistent | consistent | not established |
| 31 | One held walk pose (spawn) | single source | not present | not established |
| 41 | Walk poses in reverse order | single source | not present | not established |
| 1001 | Idle loop (the body's own wait cells) | confirmed by code (alias of 6001) | confirmed by code | confirmed by code |
| 1021, 1031 | A hop: stand, squat, dash (or walk pose), squat, stand. Not damage | consistent | consistent | 1031 confirmed by code (move hop), 1021 structural only |
| 1041 | Taking out a weapon | single source | single source | single source |
| 1051 | Jump | single source | single source | confirmed by code (level-up reaction) |
| 1061 | Damage (limp) pose, also the carried pose | confirmed by code | consistent | confirmed by code |
| 1071-1081, 1141-1261 | Aliases of 1061 in D5, so most D5 hit ids play the damage cell | single source / confirmed by code (1141, 1151, 1181) | 1071: one arm up | hit-reaction helper sets A, B, C (our letters) |
| 1101 | Lifter, arms up | confirmed by code | (1091) single source | confirmed by code |
| 1131 | Holding, arms up | confirmed by code | (2671) consistent | confirmed by code |
| 2001-2061 | Weapon swings by family; 2061 is the staff attack (script data requests pose 206 for staves) | consistent (fist, spear, bow, gun) / single source (sword, axe, 2061) | 1501 fist; 2511-2571 other weapons | confirmed by code |
| 1601 | Launch then arms up | single source | single source | not established |

In D1 Complete **humanoids** (not monsters, where 2001 to 2031 are skill poses) the numbers in the 2001-2071 range are
the **weapon-carrying variants of states 0-6** (+1000), not attacks; its real attacks are 1501 (unarmed) and 2511-2571
(weapon types).

Open: hit reactions beyond the damage cell, throw, victory, per-weapon attacks in D4 and D2, and the monster slots
listed above. Settling D4 and D2 needs the D4 script events traced to the pose numbers they set, or a pose-level
comparison against RPG by eye.

## Method

1. Take the **drawings** a motion plays (the cells under its keys, in key order), not the id.
2. Match cells across games by **rectangle** where a bridge exists (above), by pixel comparison otherwise.
3. Name the cell sequence with the RPG sprite names; check it against the RPG clip that plays the same sprites in the same order.
4. Check any pose number the game writes in code (decomp) against the sequence.
5. Record each name's evidence separately so a reader can tell "named by code" from "named by the look of the cells".

A table built by pairing a conversion tool's sheet-row assignments with ids is a *conversion choice*, not a claim about the
game: 16 of the D5 and 13 of the D1 Complete rows in one such table disagreed with the cells.

## Aliases (D5 resident block 1)

**Verified offline.** Many motions have no cell of their own; their first key plays another motion: 1001 plays 6001 (the body's
own idle), 1011 plays 11 (walk), 1071, 1081 and 1141-1261 play 1061, 1501-series ids play 7001. This agrees with live
observation that hits select ids in the 1181-1217 range and then settle on 1061.

## Sources

Disgaea 5 Steam build B, Disgaea 1 Complete Switch v0, Disgaea 4 and Disgaea RPG data read with the D5 Mod Kit development
fork's readers (a fork of [eraser4521's D5 Mod Kit](https://github.com/eraser4521/D5ModKit), MIT); that fork's `docs/ANM.md` and
`docs/IMPORT_GATES.md`; this project's offline research,
2026-11-25.

2026-12: the slot-and-requester method, the renumbering tables, the body-kind counts and the monster names are from this
project's offline tests; the attack-event rule was also checked in game.
