# Disgaea 7 — Data Tables

**Version:** Disgaea 7: Vows of the Virtueless, PC (Steam app 2250600, build 13254462). **Stored in:** `data.dat` at
the install root.

**How to read and edit them:** [Makai Kit](https://github.com/HybridEidolon/makaikit) (HybridEidolon) defines
records as Rust structs (`databases-d7`) and unpacks tables to JSON; its D7 mod loader repacks tables from mods' JSON
at startup. So in D7 you work with **named fields** in JSON, not byte offsets. Field names below are Makai Kit's.

**Which tables:** the public GitHub source (last commit 2023-11-01) defines and repacks **37 tables** (listed below).
`data.dat` holds more tables than that; their names and fields aren't documented here yet (**Unknown**).

**On disk** (Makai Kit's `databases-serde`; **Verified offline**, source read and this project's readers): each table is
a member `data/database/<name>.dat`, usually `YKCMP_V1`-compressed. Decoded: `u32` record count, then each record as
`u32` byte size + the record. Inside a record, fields are little-endian in struct order; a string is a `u32` length
counting its terminating NUL (0 = empty) then UTF-8; a list is a `u32` count then its elements. Records are therefore
variable-length: you can't seek to row *n* without walking the ones before it. Makai Kit sorts records by ID when it
writes a table.

**Evidence:** table list and field names from Makai Kit's public structs. **Community-reported.**

## Tables in the public loader

`act`, `acteffect`, `actfeature`, `actlearn`, `actmap`, `ai`, `aiparts`, `anime`, `animebank`, `archive`, `area`,
`battleflag`, `bgm`, `bu`, `characlass`, `character`, `charafeature`, `charazukan`, `cheatsetting`, `doping`, `drink`,
`dungeon`, `evility`, `hospitalgacha`, `innocent`, `innocentaffinity`, `item`, `itemcustom`, `itemfeature`,
`itemshoplineup`, `itemstrengthen`, `itemtype`, `job`, `stage`, `string`, `wish`.

Text fields hold six languages.

## `character`

| Section | Fields |
|---|---|
| Identity | `enumName`, `name`, `tribalName`, `refID`, `classID`, `jobID`, `jobRank`, `charaRank`, `sex`, `looks`, `feature`, `featureAdd`, `personal`, `helpID`, `helpIndex` |
| Base stats | `baseHP`, `baseSP`, `baseParam` (stats), `equipRateParam` (aptitudes) |
| Combat | `moveRange`, `moveType`, `jump`, `attackRange`, `counter`, `throwRange`, `critical`, `attributeRate` (Fire, Wind, Ice, Star), `weaponResist`, `weaponMastarly` (sic), `goodWeapon`, `weaponHandType` |
| Evilities and skills | `uniqueEvilityID`, `evility[]`, `normalAttack`, `normalAttack_Giant`, `attack_Giant`, `act[]`, `actAdd[]`, `giantEffectID`, `makaiJingiID` |
| Growth and rewards | `levelUpNeedExpCorrect`, `expCoefficient`, `moneyCoefficient`, `manaCoefficient`, `jobCoefficient`, `togatherRate` |
| Appearance | `modelID`, `colorID`, `partsColorID`, `exColorID`, `scale2D`, `windowFaceID`, `cutInID`, `width`, `height`, `cellSize`, `cellType`, `hitRadius`, `activateRadius`, `isPileUp` |
| Voice and scripts | `voiceID`, `talkID`, `deadEffectScriptModule`, `deadEffectScriptEntry` |

Enum meanings for `moveType`, `looks` and `weaponHandType` are still guesses.

## `evility`

`name`, `help`, `icon`, `sortID`, `cost` (slots), `mana`, `type` (list categories), flags `isUnique`, `isShop`,
`isEnemyOnly`, `isNotExport`, `notRankBattle`, `condOnFlag` / `condOffFlag` (story flags), and `effect[]`: the effect
blocks (`EffectInfo` in Makai Kit's struct). What each effect, value and condition code means isn't documented here yet.

## `act` (skills)

`type`, `attackType`, `depend` (power stat), `attribute` (element), `weaponType`, `targetType`, `refID`, `actMap`
(area), `iconID`, `helpText`, `requiredFlag`, `validFeature` / `invalidFeature`, `effect[]` (→ `acteffect`).
A skill's animation and logic are Lua scripts (`data/script/*.lua`); see [modifiable.md](modifiable.md).

## `item`

`help`, `refID`, `type` (→ `itemtype`), `iconID`, `feature`, `baseHP`, `baseSP`, `baseParam`, `attributeRate`,
`moveRange`, `moveType`, `critical`, `price`, `actID` (granted skill), `useItemActID`, `modelID`,
`forceWeaponHandType`.

## `stage`

`refID` (copied from), `type`, `mapID`, `mapType`, `areaID`, `stageMission`, `bgmNo`, `texID` (1920 × 1080 preview
still), `conditionText`, `startDemoNo`, `endEventNo`, `loseEventNo`, `startPos` (base panel), `goalPos`,
`sortieDirection`, `sortieStock` (max deployed), `placementBattleID` (enemy group), `placementEnemyBasePanelID`,
`placementTownID`, `geoPanelID` (32 × 32 colour grid), story-flag requirements and results, and victory / defeat
condition lists.

## Build 27310828 (December 2026 update)

**Verified offline** (this project's table readers) unless noted. The tables above were described on build 13254462.

- The `evility` table grew from 816 to 918 rows. The highest evility id went from 890 to 1001, so ids just above the old
  maximum, which a mod might have taken as free, are now used by the game. Pick new ids far above the current maximum
  and recheck after every update.
- The update added playable characters, among them returning ones from other Disgaea games.
- Reading with Makai Kit's public schema: `f64` floats are 8 bytes. A reader that takes 4 drifts inside `effect[]` in
  `evility`, `gameeffect` and `itemeffect`. `value.max` is typed as an integer in the schema but holds `f32` bits.
- The `gamedefine` table holds the game's own limits (level, stat and currency caps).

## Save data

Structure as read by this project's save readers (PC, 2026-12). Back up saves before touching them.

| Part | Layout | Label |
|---|---|---|
| Container | `save.00N`: `YKCMP_V1` type 10 (raw LZMA) around a `SER` tree | **Verified offline** |
| `save.lst` | `YKCMP_V1` type 4: slot label, date and time per slot; no checksum | **Verified offline** |
| `SER` header | `SER\0`, u32, u32 total size, u32 string-table offset; entries from `0x10`; field names in the string table at the end | **Verified offline** |
| Entry | u8 tag, u32 name offset, u32 length, data. Tags 1, 3 and 4 have an extra u32 before the data (element count, child count, object id) that the length does not count; pointer id `0xFFFFFFFF` is null. Tags: 0 value, 1 packed array, 2 struct, 3 list or map, 4 pointer (object id = its file offset; others refer back), 5 string | **Verified offline** |
| Flags | A u64 bit array; flag N is bit N % 8 of byte N / 8. The `wish` table's flag columns index it | **Verified offline** |
| Learned evilities | A bitset of u64 words per character; bit N = evility id N | **Verified offline** |

- Character totals (`param_`, HP, combat power) are recalculated on load, so an edit must change the stored inputs
  (**Verified in game**, 2026-12-17).
- Item totals are **not** rebuilt on load; they are rebuilt when level, purity, innocents or Item World progress change
  (`FUN_14037A2C0`). A directly edited total loads and later disappears (**From decomp**, build 27310828).
- A skill's level and experience are stored separately; setting the level without its experience shows negative
  experience in game (**Verified in game**, 2026-12-17).
- Stat caps are higher for characters with the post-game limit release. Equipment aptitude is capped at 300, or 500 with
  the release (`FUN_1403E3130`, **From decomp**).
- Evility capacity is recalculated, not a free value: generic capacity starts at 5 and rises with level, mastered
  classes and one post-game flag (Rakshasa Baal, +6) to at most 30; unique capacity is the class's own uniques plus four
  flags (`FUN_1403E61C0`, `FUN_1403DE740`, **From decomp**; matched the stored values of 96 characters).

## Open questions

- Field meanings for most smaller tables.
- `sortieDirection` and the tables outside the public loader.

## Sources

- [Makai Kit](https://github.com/HybridEidolon/makaikit) by HybridEidolon (GPL-3.0): `databases-d7`.

2026-12: build 27310828 and save-structure notes from this project's table and save readers and decomp reading.
