# Judging whether a ported character is faithful

How this project decides whether a character or special attack brought into Disgaea 5 is "the same" as in its source
game, and how it keeps those decisions honest over hundreds of items. It came out of porting 240 characters and 189
special attacks from Disgaea 4, Disgaea 1 Complete, Disgaea D2 and Disgaea RPG (November and December 2026). The
methods are general; the numbers are this project's.

For the per-character results, see [Source packs: per-character faithfulness](../games/mainline/disgaea-5-alliance-of-vengeance/mods/source-packs-characters.md).
For how to measure a sprite, stat or cut-in against its source, see
[Checking an import against its source game](porting-characters.md#checking-an-import-against-its-source-game-by-measurement).

## Three states, no "probably fine"

Every item (one part of one character, or one special attack) is in exactly one state:

| State | Meaning |
|---|---|
| **Matches** | Measured equal to the source game. |
| **Accepted difference** | A *type* of difference someone ruled on once, with an example, and recorded in a ruling log. |
| **Wrong** | Everything else, **including "not measured yet"**. |

Done means nothing is Wrong. Counting unmeasured items as Wrong is the point: a status page can then never look better
than the evidence behind it.

For a character, the parts are animations, art (cut-in and face), stats, names and descriptions. Evilities, voices and
special-attack scenes were judged separately or later.

## The ruling log

Rule on **types** of difference, not on items. Item-by-item review does not scale and drifts. Each ruling is one entry
with fixed fields, so a script can apply it and a person can overturn it:

```
### <short title>
- type: <what kind of difference, precise enough to test>
- example: <one concrete character or attack and what differs>
- who accepted: <the owner, or "accepted by coordinator" so the owner can find and overturn it>
- date: YYYY-MM-DD
- cost to fix: <what fixing it would take>
- matcher: game=<game> component=<part> cause=<cause code, or *> [char=<id>]
```

A status generator reads the log and moves an item from Wrong to Accepted only when **every** one of its faults is
covered by a matcher. An entry without a game and a part, or with an unknown approver, is ignored with a warning.
Overturning a ruling is deleting its entry and re-running the generator.

Two rules that kept the log honest:

- **The "cost to fix" line is required.** It makes the ruler say what accepting costs, and it is what a later reader
  needs to reopen the question.
- **A matcher needs a cause code, and cause codes come from the comparison tool**, not from prose. If the tool does
  not yet emit the cause a ruling names, the ruling waits; it does not apply to items by eye.

### Rulings made so far (Disgaea 5 imports)

These are the types this project accepted. Each says what the import does instead of the source, and why that is the
right look *inside Disgaea 5*.

| Type | Games | Why it is accepted | Cost to fix |
|---|---|---|---|
| Description cut at the widest vanilla Disgaea 5 description line of its language (EN 610 layout units; JP 598, FR 599, CHN 598, KOR 574). The start of the source text is kept, in order | Disgaea RPG (owner's ruling), Disgaea 4 | D5's description box is fixed; a longer line overruns | Measure the panel live per language and allow about 1,105 EN units |
| No description because the source game has none (the character row points at a blank record in every language file; proved with a control character the same walk finds) | Disgaea 1 Complete (24 characters) | There is nothing to match; new text would be a designed difference | Write 24 descriptions in 5 languages |
| The unit stands on Disgaea 5's own ground line, not the source's | Disgaea RPG, Disgaea D2 | Matching the source origin lifts or sinks units off D5's ground. Pure offsets: after alignment the pictures are identical | None needed for the look |
| A source motion with no twin in the pack because Disgaea 5 never asks for it (8-direction hub motions, body-reference stubs, poses only a not-yet-converted attack scene uses) | Disgaea 1 Complete | Not visible in play | Added when an attack scene that uses it is converted |
| Weapon-slot parts that the source draws only when an item of that type is equipped, using the item's own art | Disgaea D2 | An unequipped source render has nothing to compare; D5 also draws the equipped weapon | None |

Not accepted, on purpose (they stay Wrong and are ranked as faults): camera framing, per-beat timing beyond tolerance,
colour or palette, and missing text bubbles in special attacks; and a whole attack shifted by a uniform delay until
it is verified per attack against matching start markers.

## Absence needs proof

"Not in the source", "doesn't exist" and "the game has none" are claims, and they were the claims most often wrong.
Record one only with all three of:

1. **Where you looked**: the file, table or search, exactly enough to repeat.
2. **A control**: the same search finds the item for a character that does have it.
3. **A community check**: whether wikis, forums or Discord were searched.

Without all three, the label is **"not found yet"**, never "absent", and nothing downstream (a status page, an
accepted difference, a decision to skip work) may treat it as settled.

Why this rule exists. Each of these was recorded as absent and later reversed, or never verified:

- Disgaea D2's 665 "missing" motions were in the source; the importer just did not carry them.
- Disgaea 1 Complete's Japanese battle-voice names were "absent"; they are named in the executable.
- Disgaea D2 Xenolith (Final) "has missing actions": not true.
- Disgaea RPG "idle is one still": not true.
- Disgaea RPG "monster bodies are shrunk in the source": not verified.

The accepted D1 Complete "no description" ruling above is what a good absence record looks like: the pointer walked,
the blank record found in every language file, and the same walk finding another character's text as the control.

## Lessons about the evidence itself

- **The comparison tool needs a control run before its rows mean anything.** Comparing Disgaea 5 recordings of
  unchanged attacks against each other, the special-attack comparator called 74 of 104 pairs "different"; camera, cut
  and action rows made up 72% of that noise, and effect/glow noise overlapped real faults. Only the whole-attack time
  offset separated noise from real faults (noise up to 18 ticks, tolerance 20). After that control, raw difference rows
  became prompts for a review, not faults (**Verified offline**).
- **A blind, structured review decides special attacks.** A reviewer looks at a fixed, time-labelled side-by-side of
  the whole cast before seeing the tool's verdict and marks six beats (poses, movement, camera and cut-ins, hits, main
  effects, sound) as equivalent, different or unreadable. Any unreadable beat leaves the attack Wrong.
- **Sound needs runtime evidence from both games.** A static comparison of the sound cues in the scripts was rejected
  as proof: the source cue list came from the project's own converter (a shared-reader risk), and a uniform delay or a
  swap of two cues both passed it. A static "differs" can block a Match; a static "match" cannot make one.
- **A rigged source capture can be worse than none.** One Disgaea 4 capture cast the attack with a stand-in character,
  restored the real character's data three seconds in, did not record facing, and counted time from presented frames.
  It produced "camera too close, effects missing, 70 to 120 ticks late". Stepping through real gameplay footage of the
  same attack showed the port's timing and swirl direction were right and the rig was wrong. Check a reference against
  ordinary gameplay before believing a fault it shows.
- **A test that cannot fail is not a proof.** "Stats 240 of 240" graded against the importer's own rule may not be able
  to fail. Grade against an independent reader or the game's own code where possible.
- **Status is generated, never typed.** One script writes the numbers from the tracker, the attack ledger and the
  ruling log. Hand-written status pages drifted within days.
- **Rebuilding a database can drop tables silently.** A tracker rebuild that kept only a fixed list of tables lost the
  owner's clip verdicts and the text-comparison table. Keep owner input in a store the rebuild never touches, or test
  that every table survives.

## Credits

This method was developed in this project's Disgaea 5 import work, with second opinions from other AI reviewers on the
contested rulings. It builds on D5 Mod Kit (eraser4521).
