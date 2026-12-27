# Previewing a special attack without running the game

[D5 Mod Kit](https://github.com/eraser4521/D5ModKit) contains a skill simulator: it runs the skill's scripts, keeps a
model of the stage frame by frame and draws it. It answers in seconds what a live test answers in minutes: which
motion an actor plays, when a hit lands, where an effect or the camera is. It is a model, not the game, so this page
also lists where it goes wrong and how to check it against a recording. What the commands do is on
[how a special attack is played](../games/mainline/disgaea-5-alliance-of-vengeance/scene-engine.md).

## What is public

Checked 2026-12-26.

| Tool | Where | What it gives |
|---|---|---|
| Skills and Animations page, Timeline editor | Both [upstream](https://github.com/eraser4521/D5ModKit) and the [fork](https://github.com/Sean13128/D5ModKit) | Interactive preview with sound |
| `tools/render_skill.py` | Both | Renders frames and a contact sheet of a skill, no window |
| Frame fixes listed below | Fork only | Screen layer at 1280 × 720, portrait bars, attach offsets, gravity and depth |
| `d5view` (MP4 / GIF, normal attacks, single sprites and effects, a list of unmodelled commands, loading a mod that is not installed) | **Not public** (development version) | Named here so a reader does not look for it in vain |

```sh
python tools/render_skill.py SKILL OUTDIR [--caster=SPRITE] [--target=SPRITE] [--facing=0-3] [--dist=PANELS]
    [--map=ID] [--panel=I,J] [--every=N] [--from=F] [--to=F] [--frames=F1,F2] [--size=WxH] [--mod=FOLDER]
    [--enemies=all|X,Y;X,Y] [--no-area]
```

`SKILL` is a `magic.dat` id or a scene event id. It needs a real OpenGL 4.1 driver; do not set
`QT_QPA_PLATFORM=offscreen`, which has no OpenGL. Read the script's own help for details.

Run it on each cast facing you care about. The facing is the direction from caster panel to target panel: toward +y is
facing 0, toward +x is facing 1 (**From decomp**).

## What a preview gets wrong

A preview draws only what someone has modelled. A command it ignores changes nothing on screen, so a broken scene can
look right. Each line below cost this project a live run or more to find (2026-11 to 2026-12).

| Trap | What happened |
|---|---|
| Missing gravity | A storm cloud looked high in the sky in preview and lay on the units in game: the helper actor holding it fell (**Verified in game**). Fixed in the fork |
| Effect aim and node turns | Aimed beams and turning rings are static or wrong where `3c6c`/`3c77` and `6c10`/`6c40` are not modelled (public versions, **Verified offline**) |
| Effect billboard flag read as a 32-bit word | Converted walls and floors turn to face the camera. The game reads one signed byte. Still so in the public versions (**Verified offline**) |
| Camera roll | Rolling about the view axis is wrong: roll 180 should also flip the pitch ([camera](../games/mainline/disgaea-5-alliance-of-vengeance/scene-engine.md#camera)). Still so in the public versions (**Verified offline**) |
| Depth bias | An effect given ten times the right bias drew in the preview and was clipped away in game (**Verified in game**) |
| Effect culling | The game drops some effects that are behind or far beside the camera; the preview keeps them (**From decomp**) |
| Map blocks a scene places | Floor placed by `5048` is not drawn, so things it hides in game show through (**Verified in game** that the floor is there) |
| Message windows, screen noise, 3D model actors | Not drawn (**Verified offline**) |

Two habits keep this manageable:

- **Treat a preview fix as proven only against a recording.** A rule checked only against the tool's own tests once
  turned every non-aimed effect 180 degrees on two of the four facings. Recordings at those facings showed it.
- **A change that fixes one scene can break another.** Following the code on billboard node placement improved three
  recorded scenes and covered the screen in two. It was held back.

## Comparing with a recording

The Kit can record the game's own frames plus a per-frame log of the camera and drawn actors (development settings;
see `docs/SKILL_EDITOR.md` in the Kit).

1. Cast from the **same panels** for every run you compare. A different distance changes the camera framing and the
   damage numbers.
2. Find the tick offset between recording and preview at a sharp event (a flash or fade). In one 1,320-frame scene the
   offset was a constant 14 ticks across every fade (**Verified in game**). Then compare frame for frame.
3. Compare per-actor cue ticks (motion changes, hits) first. They are exact and do not depend on drawing.
4. Before calling a colour different, match frames within a few ticks. A flickering beam can be white in one frame and
   blue in the next; totals over a time window settle it (**Verified in game**).
5. Do not assume the game ran at 60 frames per wall-clock second while recording: a hidden window here ran at about
   twice that. Count game ticks, not seconds. A key press sent "during the scene" can land after the window you meant
   to test.
6. To locate a fault, hide one effect slot or actor at a time in the preview and see which one explains the difference.

## Answering position questions from memory reads

"Is this actor inside the picture at that moment?" does not always need a new cast. If an earlier run stored unit
positions and the camera's view-projection matrix, project the positions the new script asks for through the recorded
matrix. In one test the prediction agreed with the next live read in 57 of 62 cases; all misses were while the camera
was moving (**Verified offline** against game reads). It says nothing about how the frame looks, and it is invalid once
the camera script changes.

## Sources

This project's offline renders, game recordings and memory reads (2026-11 to 2026-12);
[D5 Mod Kit](https://github.com/eraser4521/D5ModKit) by eraser4521 and the
[fork](https://github.com/Sean13128/D5ModKit), contents checked 2026-12-26.
