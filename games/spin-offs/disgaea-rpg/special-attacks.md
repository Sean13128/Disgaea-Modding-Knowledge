# Disgaea RPG: Special Attacks

What a character's skill animation is made of, what an offline player must do to draw it, and how much of it can be
carried into Disgaea 5. Japanese Android client 4.6.2. Numbers come from a census of **292 skills**, two per character
on average for 146 characters, all of them character uniques.

Labels: **Verified offline** = read from the bundles; **From decomp** = read in the client's code (no addresses are given,
see [functions.md](functions.md)). Nothing here was checked in the Disgaea RPG client itself.

## In one paragraph

A special attack is not a script and not one effect model. It is a Unity UI **scene prefab** with one animation clip
(60 ticks a second) and a small controller component. The prefab is a 2D stage: image layers, flash and background
quads, copies of the caster and target sprites, and particle systems. The clip also carries named events for movement,
screen shake, hurt reactions, damage numbers, sound and voice. There is no command bytecode and no formula in the
prefab (**Verified offline**).

## Finding the scene for a skill

| Step | Rule | Label |
|---|---|---|
| Key | the `command` row's `resource_id`; when it is 0, the row's own `id` (nonzero on 148 of the 292 rows, 0 on 144) | From decomp |
| Path | `prefabs/effect/command/back/command<key>` for a player cast, `.../front/command<key>` for an enemy cast | From decomp |
| Colour variant | a character with a colour variation above 0 loads `command<key>_<n>`; 16 of the 292 have a `_1` prefab, all with the same clip length and events as the base | Verified offline |

**Front and back are separate animations.** 203 of 292 have the same cue list on both sides and 89 differ: 15 have
another clip length, 21 other sound, voice or shake cues and 35 other hit or visibility events. Don't derive one from the
other (**Verified offline**).

All 292 rows are `command_category` 3 with `circle_flg` 0, so none uses the spell (magic) path. 22 rows carry
`continuous_attack_rates = [0]`; hit timing is in the clip events, not in that array.

## What a scene contains

Measured over the 292 `back` prefabs (**Verified offline**).

| Measure | Value |
|---|---|
| Clip length | mean 9.89 s, median 9.34, 2.00 to 32.77 (39 under 5 s, 122 between 10 and 20 s, 9 over 20 s) |
| Clip events | 11,773 in total, median 37, max 132, 55 distinct function names |
| Animated curves | mean 200, max 3,058 (up to 32,218 keys) |
| Image layers (each with its own Canvas) | 23,208 in total, mean 80, max 668 |
| Particle systems | 31,478 in total, median 69, max 836 |
| Embedded textures | mean 19, max 50 |
| AssetBundle dependencies | mean 34 |

**Stage.** 640 × 1280, portrait, the battle scene's UI reference size (100 reference pixels per Unity unit). Player slot
`p1` is near (−78, 17) and enemy slot `e1` near (77, 183), y up.

### Image layers

The clip animates each layer's active flag, anchored position, size, scale, rotation (quaternion or Euler, in 3D),
sprite (a switch, not a blend), colour and the alpha of parent `CanvasGroup`s. An image with no sprite is still a solid
quad. Draw order is **sorting layer, then `m_SortingOrder` (0 to 50 in one checked scene), then hierarchy order**. A
separate `Shadow` sorting layer sits below the `Effect` layer; it occurs in 285 scenes and changes the visible order in
41. A few attacks give an image an additive material.

### Caster and target sprites

The controller holds image lists for the caster (`PlayerImageList`) and for up to five targets (`EnemyImageList`,
`EnemyImageListA` to `E`). Each listed image carries a placeholder sprite from a template atlas. Every frame the game
keeps the atlas role (`front`, `back`, `wait_front`, `wait_back`) and the sprite name, and replaces the character number
with the acting or target unit's (**From decomp**). 223 of the 292 skills draw at least one target this way, 17 draw the
caster this way, and 65 have no target list at all.

### Events

| Group | Functions (occurrences over the 292 `back` prefabs) |
|---|---|
| Sound, voice | `SEPlay` 6,662 (+ `SEPlayA` to `E`), `VoicePlay` 752, `FadeInBGM` / `FadeOutBGM` |
| Hits, reactions | `DispDamage` and `DispDamageA` to `E`, `TargetDamageMotionPlay` (+ `A` to `E`), `TargetJumpMotionPlay`, `DispRecovery`, `ReflectHp`, `CharaResurrectMotionPlay` |
| Root movement | `StartMoveToTarget` / `ToDefault` / `ToZero` and the matching `EndMove...` |
| Effect anchoring | `SetEffectTransformToEnemy`, `ResetTargetEffectPosition`, `ForceWorldPositionZero` |
| Real units | `DispPlayerEnable` / `Disable`, `DispEnemy...`, `DispAll...`, `SetPlayerPositionSibling`, `SetEffectSibling...`, `SetDefaultSibling` |
| Screen shake | `ShakeCustom`, `ShakeScreen`, `ShakeScreenBig`, `ShakeScreenSmall`, `ShakeStop` |

The letter A to E is the target slot and the integer argument is the **hit index** of a multi-hit attack, not a damage
value. The damage amount is not in the prefab. Example: one multi-hit skill (command 3001941) calls `DispDamageA` to `E`
with indexes 0 to 5 and one hurt reaction at the end; Zed's Vortex Shoot (3000942, 12.75 s) has one hit, at frames 735
and 736, after five shots gated by active flags.

## Rules a player needs

Read in the client's code (**From decomp**); how often each matters is **Verified offline**.

| Rule | Detail | Skills affected |
|---|---|---|
| Root placement | the prefab root is placed at the caster's battle slot. Its own authored position is not used | 292 |
| Move to target | the root tweens over `n / 60` s to the target slot, minus (50, 50) for a player caster or plus (50, 50) for an enemy, with a per-slot adjustment (nonzero in 28 skills). `EndMove...` kills the tween and snaps | 236 (any move event) |
| Return | `StartMoveToDefault` goes back to the caster slot, `StartMoveToZero` to (0, 0) | 181 / 2 |
| World zero | `ForceWorldPositionZero` sets the listed objects' world position to (0, 0), keeping z | 104 |
| Effect on enemy | `SetEffectTransformToEnemy` puts the target effect base on the enemy's position | 244 |
| Shake | vertical only for `ShakeScreenSmall`, `ShakeScreen`, `ShakeScreenBig`: up to 5, 10 and 30 px, for the event's float seconds, fading out. `ShakeCustom` reads a parameter list in the prefab | 103 |
| Real units | the caster's unit is hidden at setup; `Disp...` events toggle real units while the prefab draws its own copies | 292 |

The tween's easing was not decoded (Unity's DOTween default, OutQuad, is assumed) and the shake's random phase can't be
reproduced.

## Drawing mistakes an offline player is likely to make

Each of these was a real fault in this project's player, found by comparing with a gameplay recording (**Verified
offline**). Note that a converter checked only against its own player can score perfectly while both are wrong, and
that sampling every 24th frame missed flipbook faults that were right on exactly those frames. Sample with a prime step.

- **Tight-packed effect sprites.** The sprite's `m_Rect` is the full logical rectangle and `m_RD.textureRect` plus
  `textureRectOffset` the cropped content. Pad the crop back into the full rectangle; stretching it distorts every effect
  layer. Character battle atlases are mostly not packed this way.
- **Rotation is 3D.** Use quaternion, else Euler x/y/z, else the static rotation, and project to 2D. Z only loses
  mirrors (Y 180°) and foreshortening. Compose nested tilts as 3D matrices: multiplying flat 2 × 2 parts squashed
  characters on tilted ground to a quarter of their height (139 of 292 scenes have such nesting).
- Watch the matrix convention: a transposed matrix turns pictures and particle offsets the wrong way.
- Apply each alpha source once (image colour and CanvasGroup).
- Multiply by the image colour. Without it a white flash sheet stays white.
- Fill-type images draw only part of their picture.

**Particles** (ordinary Unity `ParticleSystem`s, billboard quads and a few meshes, mostly additive):

- Sizes and shapes are in **world units**: at 100 pixels per unit, using raw pixels draws everything 100 times too small.
- Read the scaling mode. `Local` uses only the emitter's own scale; `Hierarchy` and `Shape` differ. Getting it wrong
  gives errors of up to 100 times.
- The clip overrides particle properties (start size, start rotation, simulation speed, looping, renderer pivot).
- Emit over the whole active interval, repeat bursts each cycle, filter by lifetime; honour start delay, prewarm,
  gravity and size limits; integrate speed and spin curves.
- Cones, spheres and planes are not flat discs. Non-uniform size over life and own width and height matter.
- Billboards turn clockwise. Flipbook sheets use the UV module (for example a 3 × 3 lightning sheet).

Still approximate in this project's player: noise, trails, speed limits, sub-emitters, force fields, sliced and tiled
images, masks and random seeds. Stretched particles are drawn along their flight by an inferred rule.

## Sound and voice

(**Verified offline** from the CRI cue sheets.) The 292 `back` scenes hold 6,721 effect events (331 cue names), 752 voice
events and 4 music fades.

- Effects come from **two places**: `Sound/SE/SE.acb` in the APK (221 cues used) and ten `sounds/se/se_a_XXXX` banks in
  the asset data (9 used; 110 cues, 534 events). Opening only `SE.acb` leaves 97 skills partly silent.
- Voice cues play on the acting unit's battle bank
  ([assets.md](assets.md#voice-banks-in-detail-jp-android-client-2026-11-verified-offline)). All 752 events resolve; 12
  skills have no voice event.
- Some cues hold several notes: layers with start delays, or random alternative takes. One cue (`se_0410_pitch`) plays at
  half speed. Two cues are empty in the source itself.
- 112 used streams decode shorter than the cue sheet declares (by 82 ms to 6 s). No used stream loops.

## Carrying a scene into Disgaea 5

D5's own skill scenes are 3D battle-world scripts. A Disgaea RPG scene is flat, screen-space and layered, so the natural
target is D5's **2D screen layer** (1280 × 720): compile each scene into one sprite-animation
([ANM](../../../formats/anm.md)) bank and play it from a short event script that keeps D5's own targeting, damage, SP
and skip. Two such scenes ran in the game with picture, sound and damage (**Verified in game**, Disgaea 5 Complete Steam
build, 2026-12-24). See the D5 [scene
engine](../../mainline/disgaea-5-alliance-of-vengeance/scene-engine.md#screen-layer-portraits-and-backdrop) for the
screen-layer commands.

### What converts

| Part of the source scene | In D5 |
|---|---|
| Image layers, transforms, tint, sprite switches, order | ANM nodes and keys; additive blending is cell byte `+5` |
| Particles | Baked: separate quads where they fit, else flipbooks. The busiest scenes lose detail |
| Root moves and shake | Baked into the frames |
| Voice lines | Exact line by id (`voice_play`) |
| Sound effects | Mostly present already: of 325 effect streams used, 249 are the same recording at the same length in D5's 381-clip effect bank, 16 more match with a different length, 60 have no good match |
| Damage events | D5 hit commands at the same frames, with D5's damage. Do not copy the hit index as a number |
| Music fades | No direct mapping (can be left out) |
| Real target looks | A baked bank can't show every target; a chosen stand-in look is drawn |
| Portrait stage on a landscape screen | A choice, below |

**Framing.** Measured over 4,557 sampled frames with actors (**Verified offline**):

| Option | Effect |
|---|---|
| Whole stage at 720 px high (a 360 × 720 centre panel) | nothing cut; recommended. Scenes with no background of their own show a hard edge where the panel ends |
| Full width at 2×, cropped to follow the action | 38.6% of actor frames cut, 33% of hit frames |
| 0.75× over a blurred copy | still crops 25% of the height; not measured over all scenes |

### Traps on the D5 side

- **Depth.** `cmd_6492` pulls a sprite toward the camera. Above about **860** a screen-layer picture passes the near
  plane: the bank loads, the animation runs, the quads are queued and nothing is drawn. Stock screen pictures use 150 to
  600; 300 works (**Verified in game**).
- Putting the picture in draw queue 2 (`cmd_6468`) lost the additive parts in the same test.
- Sprite numbers 10000 to 19999 and 30000 to 39999 are drawn at 0.67 scale (**From decomp**, `0x1402f1a90`), so use 9xxx.
- A skip during the scene restarts it as event + 200000; the stock skip wrapper's cleanup then removes the actor. Skip
  has to be allowed by the game, and the first use of a skill can't be skipped midway (**Verified in game**).

### Limits that decide whether a scene fits

Addresses are for the Disgaea 5 build named in D5
[functions.md](../../mainline/disgaea-5-alliance-of-vengeance/functions.md) (**From decomp**).

| Limit | Value | Where |
|---|---|---|
| Vertex groups (10 points each) in one bank | 6,553: the point count is 16-bit. This stops the busiest scenes | bank header |
| Cell, colour or transform index in a key | 32,767 (signed) | key record |
| Animation nodes, all actors together | 16,384, surplus dropped | `0x1402F0840`, `0x1402F6950` |
| Draw commands in the units' queue | 20,000, not checked | `0x14030BE50` |
| Vertices per frame | 4 MiB, about 12,480 mesh quads, not checked | `0x1403077D0`, `0x14030F7B0` |

Stock animations draw at most 106 nodes. Compiled scenes draw several hundred; most have **not been tried in the game**.

### Results at scale (offline only)

One compiler run over all 292 scenes compiled 291 (the failure needed 70,200 points). 228 matched this project's own
source player and 63 did not, 33 of those in only one or two compared frames. A second run over the 238 skills that have a
D5 skill, with particles thinned harder, matched 195. These compare one renderer with another; they are **not** checks
against the phone game or a game test of Disgaea 5. Compressed size was about 4 GB for 291 banks (about 14 MB each,
35 MB loaded).

## Open questions

- The exact easing and shake phase. Particle behaviour in the features listed above as approximate.
- Whether D5 holds up with the node and quad counts of the busy scenes.
- How the Global client differs.

## Sources

This project's offline census, player and Disgaea 5 conversion tests of the JP client's skill scenes, and two recorded
Disgaea 5 casts (2026-12).
