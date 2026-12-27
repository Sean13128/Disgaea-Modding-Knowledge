# Disgaea 7 — Engine Functions

**Executable:** `Disgaea7.exe`, x64, Steam build 13254462 (scanned for this project). Ships with `NmplDLL.dll`,
`NmplDLLMemoryInterface.dll` and `lz4.dll`.

**Evidence:** **From decomp**. Not tested in the running game by this project.

## What's mapped

D7 has about 60,600 functions. Function matching links about 4,800 of them to Disgaea 5's, about 3,000 closely:
D5, D6 and D7 share much engine code, so D5's [function map](../disgaea-5-alliance-of-vengeance/functions.md) is a
useful guide. Only about 1,600 D7 functions have names, so most of D7's engine is still unlabelled. The function index
itself is private (derived from the game), not in this repo.

## Mod loading hook points

Makai Kit's loader runs inside the game through a `dinput8.dll` proxy and intercepts the game's file requests
(serving mods' `files/`) and database loading (serving the repacked tables). Which game functions it hooks is in its
source ([modloader-d7](https://github.com/HybridEidolon/makaikit)).

## Build 27310828 (December 2026 update)

`Disgaea7.exe` SHA-256 `2eb2a5583a9cc53f034e7c33c7b4790c6a4467ebcbcf9de0a020e14629d0b8ec`. Addresses in this section
apply to this build only. All **From decomp**, not checked in game.

### No Life King (Tyrant Valvatorez evility)

Evility id 947, one effect of type 154 (no other evility uses it): defeated enemies become retainers.

| Step | Function | What it does |
|---|---|---|
| Defeat | `0x140407820` | If killer and victim are hostile and the killer has effect 154, queue the victim with a new team (effect `0x133`, Absorption, has its own block in the same handler and converts nobody). The team is 3 for a player killer, 4 for an enemy killer, else 2 |
| Hostility | `0x1405EB120` | Team 3 is allied with team 0, team 4 with team 1; teams 2 and 5 only with themselves |
| Exclusions | `0x1403D7EC0` | Blocked for innocents, bosses, Item World bosses, rank-battle units, objects, event panels, lucky-board units and giants. Unique and DLC characters are not excluded |
| Conversion | `0x1405D9F60` | Saves team and AI, restores full HP and SP, sets the new team and an AI (default 200). No count limit |
| Stage end | `0x1405AF430` | Restores the saved team and AI: retainers last until the stage is cleared |

### Stealing on defeat (Embezzlement)

The Puppy Paw Stick's fixed item effect (type 296, 10% on defeating an enemy) is checked in the same handler. It **moves**
the victim's first stealable equipped item to your bag and empties the victim's slot; nothing is duplicated.

### Evility loadouts

The equipped list is rebuilt as own uniques, then chosen uniques, then generics whenever evilities change
(`0x1403DF170`). The equip menu checks cost only, not a number of slots (`0x1408C4620`).

## Open questions

- Names and roles for battle, AI, menus, saves and archive loading.
- Which D7 functions the closely matched D5 ones correspond to (needs a public, non-game-derived write-up).

## Sources

- This project's function-matching research (private).
- [Makai Kit](https://github.com/HybridEidolon/makaikit).

2026-12: build 27310828 notes from this project's decomp reading.
