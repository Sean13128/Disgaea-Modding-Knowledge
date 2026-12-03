# Source packs: per-character faithfulness

How close each of the 240 characters brought into Disgaea 5 by the [source packs](source-packs.md) is to its source
game, part by part. Measured 2026-12-03. The method, the three states and the accepted types are explained in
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
| Animations | 43/44 | 13/38 | 5/12 | 98/146 | 159/240 |
| Art | 44/44 | 37/38 | 8/12 | 146/146 | 235/240 |
| Stats | 44/44 | 38/38 | 12/12 | 146/146 | 240/240 |
| Names | 44/44 | 38/38 | 12/12 | 146/146 | 240/240 |
| Descriptions | 42/44 | 38/38 | 12/12 | 118/146 | 210/240 |

Cells count characters that Match or are Accepted. Disgaea 1 Complete animations read 25/38 on 2026-11-30 and 13/38
on 2026-12-03 after a re-measurement; the cause of the change was not investigated for this page.

Largest open causes: Disgaea RPG "different picture in some motions" (47 characters), D1 Complete "motion differs"
(22), D2 weapon-slot and spawned-actor rules not yet proven against the source (6 each).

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
| Gig | unique | ✗ | ✓ | ✓ | ✓ | ✓ | — | anim: motion differs (two motions; D4 timing starts at tick 0, cause not traced) |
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
| Android (D4) | class | ✓ | ✓ | ✓ | ✓ | ✗ | — | desc: ellipsis added |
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

## Disgaea 1 Complete (38)

| Character | Kind | Anim | Art | Stats | Name | Desc | Voice | Notes |
|---|---|---|---|---|---|---|---|---|
| Alt. Overlord | unique | ✓ | ✓ | ✓ | ✓ | ≈ | silent (as source) | desc: source has no description |
| Antoire | unique | ✗ | ✓ | ✓ | ✓ | ✓ | own | anim: motion differs |
| Astro Cannon | unique | ✗ | ✓ | ✓ | ✓ | ≈ | silent (as source) | anim: classic art not renderable by the comparator · desc: source has no description |
| Astro Carter | unique | ✗ | ✓ | ✓ | ✓ | ≈ | silent (as source) | anim: motion differs · desc: source has no description |
| Astro-One | unique | ✗ | ✓ | ✓ | ✓ | ≈ | silent (as source) | anim: motion differs · desc: source has no description |
| Astro-Two | unique | ✗ | ✓ | ✓ | ✓ | ≈ | silent (as source) | anim: motion differs · desc: source has no description |
| Carter | unique | ✓ | ✓ | ✓ | ✓ | ≈ | silent (as source) | desc: source has no description |
| Dark Cannon | unique | ✗ | ✓ | ✓ | ✓ | ≈ | silent (as source) | anim: classic art not renderable by the comparator · desc: source has no description |
| Dark Durian | unique | ✓ | ✓ | ✓ | ✓ | ✓ | own |  |
| Dark Flonne | unique | ✗ | ✗ | ✓ | ✓ | ✓ | own | anim: blank where source draws; motion differs; source motion not carried · art: cut-in differs |
| Don Joaquin | unique | ✗ | ✓ | ✓ | ✓ | ≈ | silent (as source) | anim: motion differs · desc: source has no description |
| Dratti | unique | ✓ | ✓ | ✓ | ✓ | ≈ | silent (as source) | desc: source has no description |
| Gargo | unique | ✗ | ✓ | ✓ | ✓ | ≈ | silent (as source) | anim: motion differs · desc: source has no description |
| Ghoss | unique | ✓ | ✓ | ✓ | ✓ | ≈ | silent (as source) | desc: source has no description |
| Goleck | unique | ✓ | ✓ | ✓ | ✓ | ≈ | silent (as source) | desc: source has no description |
| Gordon | unique | ✗ | ✓ | ✓ | ✓ | ✓ | own | anim: blank where source draws; motion differs; source motion not carried |
| Hoggmeiser | unique | ✓ | ✓ | ✓ | ✓ | ✓ | silent (as source) |  |
| Jennifer | unique | ✗ | ✓ | ✓ | ✓ | ✓ | own | anim: motion differs; source motion not carried |
| Jn:Revamp | unique | ✗ | ✓ | ✓ | ✓ | ≈ | — | anim: motion differs; source motion not carried · desc: source has no description |
| Kurtis | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: source has no description |
| Lamington | unique | ✗ | ✓ | ✓ | ✓ | ≈ | own | anim: feet offset; motion differs · desc: source has no description |
| Maderas | unique | ✗ | ✓ | ✓ | ✓ | ≈ | silent (as source) | anim: motion differs · desc: source has no description |
| Manty | unique | ✓ | ✓ | ✓ | ✓ | ≈ | silent (as source) | desc: source has no description |
| Marjoly | unique | ✓ | ✓ | ✓ | ✓ | ✓ | own |  |
| Mega Cannon | unique | ✗ | ✓ | ✓ | ✓ | ≈ | silent (as source) | anim: classic art not renderable by the comparator · desc: source has no description |
| Prism Blue | unique | ✗ | ✓ | ✓ | ✓ | ≈ | silent (as source) | anim: motion differs · desc: source has no description |
| Prism Yellow | unique | ✗ | ✓ | ✓ | ✓ | ≈ | silent (as source) | anim: motion differs · desc: source has no description |
| Sardia | unique | ✗ | ✓ | ✓ | ✓ | ≈ | silent (as source) | anim: feet offset; motion differs; source motion not carried · desc: source has no description |
| Serra Winguard | unique | ✗ | ✓ | ✓ | ✓ | ✓ | own | anim: motion differs; source motion not carried |
| Shark King | unique | ✓ | ✓ | ✓ | ✓ | ✓ | own |  |
| Thursday | unique | ✗ | ✓ | ✓ | ✓ | ≈ | own | anim: motion differs · desc: source has no description |
| True Overlord | unique | ✓ | ✓ | ✓ | ✓ | ✓ | own |  |
| Vesuvius | unique | ✗ | ✓ | ✓ | ✓ | ✓ | own | anim: motion differs; source motion not carried |
| Vulcanus | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: source has no description |
| Vyers | unique | ✗ | ✓ | ✓ | ✓ | ≈ | own | anim: feet offset; held still where source animates; motion differs; source motion not carried · desc: source has no description |
| EDF Soldier | class | ✗ | ✓ | ✓ | ✓ | ✓ | silent (as source) | anim: motion differs; source motion not carried |
| Strider | class | ✗ | ✓ | ✓ | ✓ | ✓ | own | anim: motion differs; source motion not carried |
| Vampire | class | ✗ | ✓ | ✓ | ✓ | ✓ | own | anim: motion differs |

"Source motion not carried" here is the part *not* covered by the accepted ruling (motions D5 never plays are
accepted). Five D1 Complete descriptions are untranslated Japanese in the source's English file (Dark Flonne, Shark
King, True Overlord, Serra, Vesuvius) and are carried as the source has them. Vyers (Mid-Boss) has a 32-bit sprite page
the game never reaches; it was ruled out of scope.

## Disgaea D2 (12)

| Character | Kind | Anim | Art | Stats | Name | Desc | Voice | Notes |
|---|---|---|---|---|---|---|---|---|
| Alex | unique | ✗ | ✓ | ✓ | ✓ | ✓ | own | anim: source cell off page; source page not found yet; spawned-actor rule unproven; weapon-slot parts unbound; stands on D5 ground line |
| Baal Slave | unique | ✗ | ✓ | ✓ | ✓ | ✓ | silent (as source) | anim: motion differs |
| Barbara | unique | ✗ | ✓ | ✓ | ✓ | ✓ | own | anim: source page not found yet; spawned-actor rule unproven; weapon-slot parts unbound; stands on D5 ground line |
| Lilliel | unique | ✗ | ✓ | ✓ | ✓ | ✓ | own | anim: source page not found yet; spawned-actor rule unproven; weapon-slot parts unbound; stands on D5 ground line |
| Plume | unique | ✗ | ✓ | ✓ | ✓ | ✓ | own | anim: spawned-actor rule unproven; weapon-slot parts unbound; stands on D5 ground line |
| Pringer Z | unique | ≈ | ✓ | ✓ | ✓ | ✓ | silent (as source) | anim: stands on D5 ground line |
| Virunga | unique | ✗ | ✓ | ✓ | ✓ | ✓ | own | anim: source cell off page; source page not found yet; spawned-actor rule unproven; weapon-slot parts unbound; stands on D5 ground line |
| Xenolith | unique | ✗ | ✓ | ✓ | ✓ | ✓ | own | anim: source page not found yet; spawned-actor rule unproven; weapon-slot parts unbound; stands on D5 ground line |
| Golem | class | ≈ | ✗ | ✓ | ✓ | ✓ | own | anim: stands on D5 ground line · art: face differs |
| Lantern | class | ≈ | ✗ | ✓ | ✓ | ✓ | own | anim: stands on D5 ground line · art: face differs |
| Living Armor | class | ≈ | ✗ | ✓ | ✓ | ✓ | own | anim: stands on D5 ground line · art: face differs |
| Shark Dragon | class | ≈ | ✗ | ✓ | ✓ | ✓ | own | anim: stands on D5 ground line · art: face differs |

Most D2 "Wrong" rows are comparison rules not yet proven ("not found yet"), not known faults: the spawned-actor
fallback and the unarmed weapon-slot rows stay unproven until D2's own spawn and equipment code is run, because a
blank pack could otherwise pass. The 18 weapon-slot rows that are proven are accepted.

## Disgaea RPG (146)

| Character | Kind | Anim | Art | Stats | Name | Desc | Voice | Notes |
|---|---|---|---|---|---|---|---|---|
| Aiko | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Aileen | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Ainikki | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Alexander | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Amagi | unique | ✗ | ✓ | ✓ | ✓ | ≈ | own | anim: different picture in some motions · desc: cut at D5 width |
| Amane | unique | ✗ | ✓ | ✓ | ✓ | ≈ | own | anim: different picture in some motions · desc: cut at D5 width |
| Ao | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Apricot | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Artina XENO | unique | ✗ | ✓ | ✓ | ✓ | ≈ | own | anim: different picture in some motions · desc: cut at D5 width |
| Asagi Asagiri | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Asagi Ghost | unique | ✗ | ✓ | ✓ | ✓ | ≈ | own | anim: different picture in some motions · desc: cut at D5 width |
| Ayame | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Barbara | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Beatrice | unique | ✗ | ✓ | ✓ | ✓ | ≈ | own | anim: different picture in some motions · desc: cut at D5 width |
| Berkanan | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Beyond X | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Bieko | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Black Pii-chan | unique | ✗ | ✓ | ✓ | ✓ | ✗ | own | anim: different picture in some motions · desc: source has no description |
| Black Rabbit Usa | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Breezy Satina | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Bruist | unique | ✗ | ✓ | ✓ | ✓ | ≈ | own | anim: different picture in some motions · desc: cut at D5 width |
| Ceefore | unique | ✗ | ✓ | ✓ | ✓ | ✗ | own | anim: different picture in some motions · desc: text differs |
| Cheshire Cat Majorita | unique | ≈ | ✓ | ✓ | ✓ | ✗ | own | anim: stands on D5 ground line · desc: source has no description |
| Citri Smart | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Colossal Prinny (Blue) | unique | ✗ | ✓ | ✓ | ✓ | ✗ | own | anim: different picture in some motions · desc: source has no description |
| Creator Asagi | unique | ✗ | ✓ | ✓ | ✓ | ≈ | own | anim: different picture in some motions · desc: cut at D5 width |
| Cute Chacha | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Cute Mei Ling | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Dark Lord Valvolga | unique | ✗ | ✓ | ✓ | ✓ | ✗ | own | anim: monster drawn smaller · desc: source has no description |
| Desco XENO | unique | ✗ | ✓ | ✓ | ✓ | ✗ | own | anim: different picture in some motions · desc: source has no description |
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
| Great Demon Fist Liezerota | unique | ≈ | ✓ | ✓ | ✓ | ✗ | own | anim: stands on D5 ground line · desc: source has no description |
| Haatan | unique | ✗ | ✓ | ✓ | ✓ | ✗ | own | anim: different picture in some motions · desc: source has no description |
| Hado Zesshosai | unique | ✗ | ✓ | ✓ | ✓ | ≈ | own | anim: different picture in some motions · desc: cut at D5 width |
| Hanako | unique | ✗ | ✓ | ✓ | ✓ | ≈ | own | anim: different picture in some motions · desc: cut at D5 width |
| Haru | unique | ✗ | ✓ | ✓ | ✓ | ≈ | silent (as source) | anim: different picture in some motions · desc: cut at D5 width |
| Hatter Sicily XENO | unique | ✓ | ✓ | ✓ | ✓ | ✓ | own |  |
| Henna | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Hibana | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Higan Zesshosai | unique | ≈ | ✓ | ✓ | ✓ | ≈ | own | anim: stands on D5 ground line · desc: cut at D5 width |
| Hundred Knight | unique | ✗ | ✓ | ✓ | ✓ | ≈ | own | anim: different picture in some motions · desc: cut at D5 width |
| Ice Empress Rozalin | unique | ≈ | ✓ | ✓ | ✓ | ≈ | own | anim: stands on D5 ground line · desc: cut at D5 width |
| Ivar | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Jusoso | unique | ✗ | ✓ | ✓ | ✓ | ≈ | own | anim: different picture in some motions · desc: cut at D5 width |
| Kagemaru | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Keke | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Krai Andrey | unique | ✓ | ✓ | ✓ | ✓ | ✗ | own | desc: text differs |
| Lanzarote | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Lavily Lalula La | unique | ✓ | ✓ | ✓ | ✓ | ✗ | own | desc: source has no description |
| Liam | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Liam's Pringer | unique | ✗ | ✓ | ✓ | ✓ | ✗ | silent (as source) | anim: different picture in some motions · desc: source has no description |
| Liz Smart | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Lord Desdeath | unique | ✗ | ✓ | ✓ | ✓ | ✗ | own | anim: art rescaled; different picture in some motions · desc: source has no description |
| Love Mist Asagi | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Love Oracle | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Lucy | unique | ✗ | ✓ | ✓ | ✓ | ≈ | own | anim: different picture in some motions · desc: cut at D5 width |
| Magistrate Akuma | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Majolene | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Malefic Archdemon Overlord Zenon | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Malia | unique | ≈ | ✓ | ✓ | ✓ | ≈ | own | anim: stands on D5 ground line · desc: cut at D5 width |
| Mao XENO | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| March Usalia | unique | ≈ | ✓ | ✓ | ✓ | ✗ | own | anim: stands on D5 ground line · desc: source has no description |
| Marlene | unique | ≈ | ✓ | ✓ | ✓ | ≈ | own | anim: stands on D5 ground line · desc: cut at D5 width |
| Master Big Star | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Mayfair | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Melodia | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Merome | unique | ✓ | ✓ | ✓ | ✓ | ✗ | own | desc: text differs |
| Misedor | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Mizuki | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Mochi Saber | unique | ✗ | ✓ | ✓ | ✓ | ✗ | own | anim: different picture in some motions · desc: text differs |
| Mr. Champloo | unique | ≈ | ✓ | ✓ | ✓ | ≈ | own | anim: stands on D5 ground line · desc: cut at D5 width |
| NA | unique | ≈ | ✓ | ✓ | ✓ | ≈ | own | anim: stands on D5 ground line · desc: cut at D5 width |
| Nagisa | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Nezaria | unique | ✗ | ✓ | ✓ | ✓ | ✓ | own | anim: different picture in some motions |
| Nitra | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Noel | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Nyandamon-chan | unique | ✗ | ✓ | ✓ | ✓ | ≈ | own | anim: different picture in some motions · desc: cut at D5 width |
| Overlord Asagi | unique | ✗ | ✓ | ✓ | ✓ | ≈ | own | anim: different picture in some motions · desc: cut at D5 width |
| Pii-chan | unique | ✗ | ✓ | ✓ | ✓ | ≈ | own | anim: art rescaled; different picture in some motions · desc: cut at D5 width |
| Pirilika | unique | ✗ | ✓ | ✓ | ✓ | ≈ | own | anim: different picture in some motions · desc: cut at D5 width |
| Piyori | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Piyori XENO | unique | ≈ | ✓ | ✓ | ✓ | ≈ | own | anim: stands on D5 ground line · desc: cut at D5 width |
| Pringer V3 | unique | ✗ | ✓ | ✓ | ✓ | ✗ | silent (as source) | anim: different picture in some motions · desc: text differs |
| Pringer V8 | unique | ✗ | ✓ | ✓ | ✓ | ✗ | silent (as source) | anim: different picture in some motions · desc: source has no description |
| Prism Black | unique | ✓ | ✓ | ✓ | ✓ | ✗ | own | desc: source has no description |
| Prism Green | unique | ✓ | ✓ | ✓ | ✓ | ✗ | own | desc: source has no description |
| Prism Indigo | unique | ✓ | ✓ | ✓ | ✓ | ✗ | own | desc: source has no description |
| Prism Orange | unique | ✓ | ✓ | ✓ | ✓ | ✗ | own | desc: source has no description |
| Prism Pink | unique | ✓ | ✓ | ✓ | ✓ | ✗ | own | desc: source has no description |
| Prism Purple | unique | ✓ | ✓ | ✓ | ✓ | ✗ | own | desc: source has no description |
| Prism White | unique | ✓ | ✓ | ✓ | ✓ | ✗ | own | desc: source has no description |
| Pudding Desco | unique | ✗ | ✓ | ✓ | ✓ | ≈ | own | anim: different picture in some motions; monster drawn smaller · desc: cut at D5 width |
| Rainier | unique | ✗ | ✓ | ✓ | ✓ | ≈ | own | anim: different picture in some motions · desc: cut at D5 width |
| Raspberyl XENO | unique | ✗ | ✓ | ✓ | ✓ | ≈ | own | anim: different picture in some motions · desc: cut at D5 width |
| Red Queen Seraphina | unique | ≈ | ✓ | ✓ | ✓ | ✗ | own | anim: stands on D5 ground line · desc: source has no description |
| Remilia | unique | ✓ | ✓ | ✓ | ✓ | ✓ | own |  |
| Rouen | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Rozala | unique | ✗ | ✓ | ✓ | ✓ | ✓ | own | anim: different picture in some motions |
| Ryubence | unique | ✓ | ✓ | ✓ | ✓ | ✗ | own | desc: source has no description |
| Saint Etna | unique | ✗ | ✓ | ✓ | ✓ | ≈ | own | anim: different picture in some motions · desc: cut at D5 width |
| Sakuya | unique | ✗ | ✓ | ✓ | ✓ | ≈ | own | anim: different picture in some motions · desc: cut at D5 width |
| Sapphire XENO | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Sardine Thief III | unique | ✗ | ✓ | ✓ | ✓ | ≈ | own | anim: art rescaled; different picture in some motions · desc: cut at D5 width |
| Seraphina XENO | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Sicily XENO | unique | ✗ | ✓ | ✓ | ✓ | ≈ | own | anim: different picture in some motions · desc: cut at D5 width |
| Siedl | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Songstress Officer Sakura | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Songstress Seashore | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Strategist Higan | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Suisen | unique | ✗ | ✓ | ✓ | ✓ | ≈ | own | anim: different picture in some motions · desc: cut at D5 width |
| Summoner Adell | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Surtr | unique | ✗ | ✓ | ✓ | ✓ | ≈ | own | anim: different picture in some motions · desc: cut at D5 width |
| Sweet Omega | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Taro | unique | ✗ | ✓ | ✓ | ✓ | ≈ | own | anim: different picture in some motions · desc: cut at D5 width |
| Thunderlord Laharl | unique | ≈ | ✓ | ✓ | ✓ | ≈ | own | anim: stands on D5 ground line · desc: cut at D5 width |
| Tia | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Tichelle | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Timmy | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Tink | unique | ✗ | ✓ | ✓ | ✓ | ✗ | own | anim: different picture in some motions; monster drawn smaller · desc: text differs |
| Tink XENO | unique | ✗ | ✓ | ✓ | ✓ | ≈ | own | anim: different picture in some motions; monster drawn smaller · desc: cut at D5 width |
| Tino Shade | unique | ✓ | ✓ | ✓ | ✓ | ✗ | own | desc: text differs |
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
| Yubana | unique | ✗ | ✓ | ✓ | ✓ | ≈ | own | anim: different picture in some motions · desc: cut at D5 width |
| Yui | unique | ✗ | ✓ | ✓ | ✓ | ✓ | silent (as source) | anim: different picture in some motions |
| Yukimaru | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |
| Zed | unique | ✓ | ✓ | ✓ | ✓ | ≈ | own | desc: cut at D5 width |

Many Disgaea RPG animation rows also stand on D5's ground line, which is accepted; only the other causes are listed.
"Source has no description" is **not found yet** for Disgaea RPG (unlike Disgaea 1 Complete, no proof with a control
has been recorded), so it stays Wrong. Some "different picture" rows are known comparison limits rather than pack
faults (a cast motion whose timing now follows the source matched the old samples only by chance).

## Special attacks

189 special attacks are installed (Disgaea 4: 80, Disgaea 1 Complete: 76, Disgaea D2: 33); 114 more are held or reuse
Disgaea 5's own copy of the same attack. None is yet Matched or Accepted under the blind six-beat review the guide
describes. What exists instead, by game:

- **Disgaea 4:** all 80 rebuilt from NIS's own Disgaea 5 conversions
  ([how](../../../../guides/porting-special-attacks.md#use-niss-own-ports-as-the-answer-key)). The owner compared 44
  of them with real Disgaea 4 gameplay footage: 20 passed, 24 need work (2026-12-01; for example missing floating
  skulls and two extra white lines on Keeper of Abyss, a gap between arm and spinning part on Flying Press, a missing
  green eye glow on Dragon Assassinator). Fixes since then await a second look (**Verified in game** for the passes).
- **Disgaea D2:** 4 of 5 trial attacks on the same route cast and were recorded; the substituted node commands are
  not proven in game.
- **Disgaea 1 Complete:** converted by its own scene converter; 72 of 76 compared with the source by a frame tool,
  which is no longer accepted as proof on its own.

## Sources
This project's generated finish-line status and per-character tracker (2026-12-03), its ruling log (accepted
differences), clip-review verdicts by the owner (2026-12-01), and its text comparison (hashes only).
