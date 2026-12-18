# `MenuTable`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | catalogue format not yet identified |
| **Readers** | none documented yet |
<!-- xidats:generated:end info -->

## Description

The "menu" files are [resource containers](../Basics/ResourceContainer.md) whose chunks are named with lowercase
four-character tags. Two kinds exist:

- **Data menu** (file `81`, `ROM/118/114.DAT`, 403,344 bytes, one file for every language). It holds the game
  tables the client copies into memory at boot: the spell table (`mgc_`), the job-ability and weapon-skill
  table (`comm`), the augment rank tables (`mnc2`), the Monstrosity species order (`mon_`) and the song-area skill
  table (`levc`).
- **Text menu** (file `80`, `ROM/118/113.DAT`, 472,272 bytes, Japanese; file `82`, `ROM/118/115.DAT`, 481,392
  bytes, English). It holds named text categories such as mission and quest titles and descriptions. Each
  chunk payload begins with the eight bytes `menu    `.

The client picks these files through its localized resource table: row 90 selects `80` for Japanese and `82` for
English, German and French; row 91 selects `81` for every language. Both rows are requested during boot. File `83`
(`ROM/118/116.DAT`, 98,384 bytes) has the same `mgc_`/`comm` chunk types but is not in any localized row and has
no identified reader; it is too small to hold the full spell and ability tables (see [Gaps](#gaps)).

The catalogue lists these files under the chunk-type pages [Chunk_49](Chunk_49.md),
[Chunk_4D](Chunk_4D.md), [Chunk_4F](Chunk_4F.md), [Chunk_51](Chunk_51.md) and [Chunk_53](Chunk_53.md), because it
classifies a container by its chunk types.

Unless a line says otherwise, the facts on this page come from the client source in
[ffximain](https://github.com/xi-client/ffximain). Names and readings taken from community
projects are credited where they are used and in [Sources](#sources). Lines marked *inferred* are conclusions drawn
from layout or use, not from a named field.

## Layout

```cpp
// Every section is one resource-container chunk.
struct MenuSectionHeader {          // 16 bytes
    char     tag[4];                // lowercase, e.g. "mgc_", "comm", "end\0"
    uint32_t typeAndLength;         // type = v & 0x7F
                                    // totalBytes = ((v >> 7) & 0x7FFFF) * 16, header included
    uint8_t  zero[8];
};

// File = "menu" chunk (type 1, 32 bytes: header + 16 zero bytes)
//      + one or more sections
//      + "end\0" chunk (type 0, 16 bytes).

// ---- Data menu (file 81) --------------------------------------------------
// Offsets below are file offsets of each section header.
//   0x00000 "menu" type 1    32 bytes
//   0x00020 "mnc2" type 4    0x28120 bytes (payload 0x28110)
//   0x28140 "mon_" type 4    0x410   bytes (payload 0x400)
//   0x28550 "levc" type 4    0x210   bytes (payload 0x200)
//   0x28760 "mgc_" type 73   0x19010 bytes (payload 0x19000 = 1024 x 0x64)
//   0x41770 "comm" type 83   0x21010 bytes (payload 0x21000 = 2816 x 0x30)
//   0x62780 "end\0" type 0   16 bytes          -> file size 0x62790 = 403,344

struct Mnc2Payload {                        // "mnc2"
    uint16_t rankAmounts[2][32];            // +0x0000
    struct Mnc2DetailRecord {               // +0x0080, 1024 records
        int16_t  opcodeIndices[4];
        uint32_t detailFlags;
    } detail[1024];                         // 12 bytes each
    struct Mnc2OpcodeDefinition {           // +0x3080
        uint8_t  prefix[8];
        int16_t  opcodeKind;                // +0x08
        uint16_t selectionMask;             // +0x0A
        int16_t  rankValues[32];            // +0x0C
    } opcodes[1996];                        // 76 bytes each (count inferred)
};

struct MonPayload {                         // "mon_"
    uint16_t speciesOrVariant[512];
};

struct LevcPayload {                        // "levc"
    uint16_t skillTenths[256];              // by song level; meaning inferred
};

struct SpellRecord {                        // "mgc_", 0x64 bytes, stored rotated
    int16_t  spellId;            // +0x00
    int16_t  magicType;          // +0x02
    uint16_t element;            // +0x04  (community; not read by the client paths traced)
    uint16_t validTargets;       // +0x06
    uint16_t skill;              // +0x08  (community; not read by the client paths traced)
    uint16_t mpCost;             // +0x0A
    uint8_t  castTime;           // +0x0C
    uint8_t  recastTime;         // +0x0D
    uint16_t jobLevel[24];       // +0x0E  index = job number (0 unused)
    uint16_t listOrder;          // +0x3E
    uint16_t iconId;             // +0x40
    uint16_t iconOverride;       // +0x42
    uint8_t  requirements;       // +0x44
    uint8_t  range;              // +0x45
    uint8_t  areaRange;          // +0x46
    uint8_t  areaShape;          // +0x47
    uint8_t  cursorTarget;       // +0x48
    uint8_t  unknown49[3];       // +0x49
    uint32_t areaFlags;          // +0x4C
    uint8_t  unknown50[3];       // +0x50
    uint8_t  chargeBase;         // +0x53
    uint8_t  unknown54[8];       // +0x54
    uint32_t jobPointJobs;       // +0x5C
    uint8_t  unknown60[3];       // +0x60
    uint8_t  endMarker;          // +0x63  0xFF
};

struct AbilityRecord {                      // "comm", 0x30 bytes, stored rotated
    uint16_t id;                 // +0x00
    uint8_t  abilityType;        // +0x02
    uint8_t  iconId;             // +0x03
    uint16_t listIconId;         // +0x04
    uint16_t mpCost;             // +0x06
    uint16_t recastGroup;        // +0x08
    uint16_t validTargets;       // +0x0A
    int16_t  tpCost;             // +0x0C
    uint8_t  timerKind;          // +0x0E
    uint8_t  requiredLevel;      // +0x0F
    uint8_t  range;              // +0x10
    uint8_t  areaRange;          // +0x11
    uint8_t  areaShape;          // +0x12
    uint8_t  actionType;         // +0x13
    uint8_t  recordData;         // +0x14
    uint8_t  tpScalingMode;      // +0x15
    int16_t  tpValues[3];        // +0x16
    uint16_t targetRuleKind;     // +0x1C
    uint16_t targetRuleSubtype;  // +0x1E
    uint8_t  unknown20[2];       // +0x20
    uint16_t targetItemId;       // +0x22
    uint8_t  unknown24[11];      // +0x24
    uint8_t  endMarker;          // +0x2F  0xFF
};

// ---- Text menu (files 80, 82) ---------------------------------------------
struct MenuTextPayload {                    // chunk types 77, 79, 81
    char     magic[8];                      // "menu    "
    char     category[8];                   // NUL-padded, e.g. "ws_qs_e"
    uint32_t zero;
    uint32_t entryCount;
    struct MenuTextEntry {                  // 20 bytes
        uint32_t id;
        uint32_t name1Offset;               // offsets are from the payload start
        uint32_t name2Offset;
        uint32_t descriptionLinesOffset;    // -> MenuTextLines
        uint32_t noteLinesOffset;           // -> MenuTextLines
    } entries[entryCount];
    // then, per entry: MenuTextLines (description), MenuTextLines (note)
    // then, per entry: name1, name2, description lines, note lines (encoded strings)
    // then zero padding to a 16-byte boundary
};

struct MenuTextLines {
    uint32_t count;
    uint32_t offsets[count];                // from the payload start
};
```

## Fields

### Section header

`tag` is the section's four-character name. In the data menu the tags are lowercase (`mnc2`, `mon_`, `levc`, `mgc_`,
`comm`) and the terminator is `end` followed by a NUL. `typeAndLength` uses the resource-container encoding: the low
seven bits are the chunk type, and bits 7..25 are the section length in 16-byte units including this 16-byte header.
The payload therefore starts 16 bytes after the tag and is `totalBytes − 16` long. xi-tinkerer writes the same value
as `((payloadLength + 16) << 3) | type` and reads the length as `((v & 0xFFFFFF80) >> 3) − 16`, which gives the same
number.

The chunk types used here, with the names ffximain's type registry gives them, are:

| Type | Name | Used by |
|---|---|---|
| 0 | Terminate | `end\0` |
| 1 | Rmp | the 32-byte `menu` header chunk |
| 4 | Bin | `mnc2`, `mon_`, `levc` |
| 73 (`0x49`) | Mgb | `mgc_` |
| 77 (`0x4D`) | Qdt | text categories in files 80/82 |
| 79 (`0x4F`) | Mdt | text categories in files 80/82 |
| 81 (`0x51`) | Sdt | text categories in files 80/82 |
| 83 (`0x53`) | Acb | `comm` |

The client finds each data section by type and tag, not by position: the boot loader asks the resource manager for
type 73, type 83, and type-4 chunks named `mon_`, `mnc2` and `levc`. Each table pointer it keeps is the chunk's
in-memory node plus `0x30`, i.e. the payload that follows the client's own resource header.

### mnc2: augment rank tables

Read only by the item-help augment text builder (`AugmentTextRecord::DecodeHeader`, `0x101015A0`, and
`AppendValuePairs`, `0x101016B0`). The payload has three parts:

- **`rankAmounts[2][32]`** (`+0x0000`): two rows of 32 unsigned words.
- **`detail[1024]`** (`+0x0080`): 12-byte records. Each holds four signed opcode indices into `opcodes` and a
  32-bit flag word. The augment header on the item selects one record by a signed index.
- **`opcodes`** (`+0x3080`): 76-byte definitions. The first eight bytes are copied whole by the text builder;
  `opcodeKind` (`+0x08`) selects how the value is printed, with kinds `2050`–`2053` handled as special groups;
  `selectionMask` (`+0x0A`) is a bit mask; `rankValues[32]` (`+0x0C`) holds the value for each rank. A zero value at
  the current rank makes the builder print message `1023` in place of a number.

The augment header that drives these lookups packs a path letter in bits 0–1, a rank in bits 18–22, a limit of
`5 × (((h >> 23) & 3) + 3)` capped at 30 in bits 23–24, and a table path in bits 26–27. *Inferred:* this is the
rank-and-path augment shown on Odyssey-style gear; the client code does not name it.

The opcode count `1996` is *inferred* from the section size: `0x28110 − 0x3080 = 151,696 = 1,996 × 76`. No client
code reads a count.

### mon_: Monstrosity species order

512 unsigned words, read by the Monstrosity species list (`CXiEntityVisibilityFilterRecordList::RebuildRecords`,
`0x10143E30`). The list walks the words in order, so the table is the display
order of the species menu:

- `0`: empty slot, skipped.
- `1..255`: a species id. Shown only when the character has a level in that species.
- `256` and up: a variant id plus 256. Shown only when that variant is unlocked.

Each shown row uses item resource `value + 0xF000` for its name and help text. xi-tinkerer reads this section as
64-byte records and ShiningFantasia as another shape; the client reads it only as this word list.

### levc: song skill table

256 unsigned words, indexed by level. The client reads the table in one place, and only to size the
**Area Display** circle for a song played on a string instrument.

Area Display is a retail option (Config, Misc. 3; the `/areaeffect` command toggles the same setting). While you
pick the target for an area spell or ability, it draws a circle on the ground around the target and marks the
characters standing inside it. For most actions the circle's radius comes from the action's own range data. For
songs, a string instrument makes the area grow with the player's skill:

1. Each frame of target selection, the action-menu state resolver
   (`MenuActionState::ResolveMenuActionState`, `0x1022CFF0`) checks the sixteen equipment slots. When an equipped
   item's mode byte is 4 and the selected spell is a song (`magicType` 5), it reads `levc[jobLevel[10]]`, where
   `jobLevel[10]` is the Bard level of the song, and divides the word by 10.
2. It works out `((stringSkill & 0x7FFF) << 8) / (levc / 10) − 256` and clamps it to `0..256`. `stringSkill` is skill
   slot 41, String Instrument.
3. That number is a radius scale. The circle and the in-range marks use
   `baseRadius × (256 + scale) / 256`, capped at 40, so the circle runs from 1× the song's radius (skill at or
   below the table value) to 2× (skill at twice the table value or more).

The client returns before any of this in Monstrosity, so the circle is never resized there.

*Confirmed in the client source:* the single read of the table, the formula, the clamp, the skill slot, the Bard
level index, the song check and the radius use. *Inferred:* that each word is a String Instrument skill value in
tenths for a song of that level, and that equipment mode byte 4 marks a string instrument. Community sources
describe the same game rule independently: harp songs start at 10′ and grow with String skill to 20′
([HorizonXI wiki, String Instrument](https://horizonffxi.wiki/String_Instrument), CC BY-SA 4.0; the fact is stated here in our own words).
The circle is only a display; the server decides who the song actually reaches. The table values have
not been checked against a local file (see [Gaps](#gaps)).

### mgc_: spell records

1,024 records of `0x64` bytes. The boot loader decodes them in place (see [Reading](#reading--unpacking)) and
keeps the table as the spell list.

- **`spellId`** (`+0x00`): the action id. The client indexes the spell recast array with it and the PS2 retail
  executable calls the matching field `no`. xi-tinkerer and POLUtils call this field `index` and call `+0x3E` `id`;
  the client's use shows the reverse.
- **`magicType`** (`+0x02`): 0 none, 1 white magic, 2 black magic, 3 summoning, 4 ninjutsu, 5 song, 6 blue magic,
  7 geomancy, 8 trust (values from xi-tinkerer). The client tests 4 and 5.
- **`element`** (`+0x04`): 0 fire, 1 ice, 2 wind, 3 earth, 4 lightning, 5 water, 6 light, 7 dark, `0x0F` none
  (xi-tinkerer). Not read by the client paths traced.
- **`validTargets`** (`+0x06`): bits `0x01` self, `0x02` player, `0x04` party, `0x08` ally, `0x10` NPC,
  `0x20` enemy, `0x80` dead only (xi-tinkerer; `0x40` unknown).
- **`skill`** (`+0x08`): the magic skill, using the skill numbers `0x20` divine through `0x2C` geomancy
  (xi-tinkerer). Not read by the client paths traced.
- **`mpCost`** (`+0x0A`).
- **`castTime`** (`+0x0C`): the cast bar uses `castTime × 20` (cast-bar code, `0x1022CAE0`).
  *Inferred:* units of a quarter second.
- **`recastTime`** (`+0x0D`): the recast timer is set to `recastTime × 15` (`SetSpellRecastTimer`,
  `0x1022CA40`). *Inferred:* units of a quarter second.
- **`jobLevel[24]`** (`+0x0E`): the level at which each job learns the spell, indexed by job number
  (1 WAR, 2 MNK, 3 WHM, 4 BLM, 5 RDM, 6 THF, 7 PLD, 8 DRK, 9 BST, 10 BRD, 11 RNG, 12 SAM, 13 NIN, 14 DRG, 15 SMN,
  16 BLU, 17 COR, 18 PUP, 19 DNC, 20 SCH, 21 GEO, 22 RUN, 23 MON). `0xFFFF` means the job cannot learn it
  (xi-tinkerer). The client compares each word unsigned with the job's level or job points; *inferred:* values
  above 99 are job-point requirements.
- **`listOrder`** (`+0x3E`): the sort key for the spell selection list (`MagicSpellList::RebuildFilteredEntries`,
  `0x1022D780`).
- **`iconId`** (`+0x40`) and **`iconOverride`** (`+0x42`): the client uses `iconOverride` unless it is `0xFFFF`,
  in which case it uses `iconId`. Values of `0x3E8` and above select a type-6 icon numbered `value − 0x3E8`.
- **`requirements`** (`+0x44`): flag byte; the client tests bit 5.
- **`range`** (`+0x45`), **`areaRange`** (`+0x46`): distance codes. xi-tinkerer maps 0 none, 1→1, 2→3, 3→4, 4→5,
  5→6, 6→7, 7→8, 8→10, 9→12, 10→14, 11→16, 12→20, 13→25, 14→30 yalms, 15 self; the client turns the code into a
  distance through its own table.
- **`areaShape`** (`+0x47`): 0 single target, 1 sphere around the target, 2 cone, 3 sphere around the caster
  (xi-tinkerer).
- **`cursorTarget`** (`+0x48`): the targeting-cursor type.
- **`areaFlags`** (`+0x4C`): flag word that overrides area handling; the client tests `0x20000000`.
- **`chargeBase`** (`+0x53`): base for charge thresholds; the client compares `3 × value + 3` against its 16
  charge steps.
- **`jobPointJobs`** (`+0x5C`): one bit per job; the client tests the bit of the current main job.
- **`endMarker`** (`+0x63`): always `0xFF` (xi-tinkerer checks it).

The bytes at `+0x49`, `+0x50`, `+0x54` and `+0x60` are not read by any client path traced. xi-tinkerer's test reads
spell record 14 as white magic, light, targets self/party/ally/NPC, healing magic, 8 MP, cast 4, recast 20,
WHM 6, SCH 10, MON 6, icon 6.

### comm: ability records

2,816 (`0xB00`) records of `0x30` bytes, decoded the same way as `mgc_`.

- **`id`** (`+0x00`): the ability id. ResourceExtractor groups ids in bands (`0x000`–`0x1FF` weapon skills,
  `0x200`–`0x5FF` job abilities, `0x600`–`0x6FF` traits, `0x700` and up monster abilities and mounts); the bands are
  community readings and the upper band is disputed.
- **`abilityType`** (`+0x02`): 0 general, 1 job ability, 2 pet command, 3 weapon, 4 trait, 6 blood pact: rage,
  8 corsair roll, 9 quick draw, 10 blood pact: ward, 11 samba, 12 waltz, 13 step, 14 flourish I, 15 stratagem,
  16 jig, 17 flourish II, 18 monster/ready, 19 flourish III, 20 weapon skill, 21 rune, 22 ward, 23 effusion
  (xi-tinkerer).
- **`iconId`** (`+0x03`): fallback icon byte. Ashita names this byte the element; the client uses it as an icon.
- **`listIconId`** (`+0x04`): icon used in lists; xi-tinkerer leaves it unnamed.
- **`mpCost`** (`+0x06`). ShiningFantasia reads this word as charges.
- **`recastGroup`** (`+0x08`): the shared recast timer id.
- **`validTargets`** (`+0x0A`): same bits as `mgc_`.
- **`tpCost`** (`+0x0C`): compared with the character's TP.
- **`timerKind`** (`+0x0E`): charge or timer group; the client tests `0x0B` and `0x0C`. Ashita calls it
  `MenuCategoryId`.
- **`requiredLevel`** (`+0x0F`): compared with the main-job level. Ashita calls it `MonsterLevel`.
- **`range`** (`+0x10`): distance code as for spells.
- **`areaRange`** (`+0x11`), **`areaShape`** (`+0x12`): xi-tinkerer reads these as for spells. ffximain names them
  `targetSelectionIndex` and `targetMode` from how the targeting code uses them; both readings fit.
- **`actionType`** (`+0x13`), **`recordData`** (`+0x14`): read by the targeting code; meaning not settled.
- **`tpScalingMode`** (`+0x15`): 0 means the values below scale with TP.
- **`tpValues[3]`** (`+0x16`): values shown at 1000, 2000 and 3000 TP.
- **`targetRuleKind`** (`+0x1C`), **`targetRuleSubtype`** (`+0x1E`): extra targeting rules.
- **`targetItemId`** (`+0x22`): an item the ability targets or needs.
- **`endMarker`** (`+0x2F`): always `0xFF`.

The PS2 retail executable has a 48-byte ability record too, but its field order differs, so its names are not used
here.

### Text categories

Files 80 and 82 hold one section per text category. Every payload starts with `menu    `, then an eight-byte
category name, a zero word and an entry count. The English categories carry an `_e` suffix and the Japanese ones do
not. The English file holds `sd_ms_e`, `bs_ms_e`, `ws_ms_e`, `zl_ms_e`, `at_ms_e`, `as_ms_e` and `pr_sc_e`
(missions), `sd_qs_e`, `bs_qs_e`, `ws_qs_e`, `jn_qs_e`, `fr_qs_e`, `ot_qs_e` and `at_qs_e` (quests) and `sc_item_`
(key items) (list from xi-tools). Storylines added after these files were last extended are not in them.

Each 20-byte entry gives an id and offsets (from the payload start) to two names, a description line list and a
note line list. A line list is a count followed by that many offsets. The line lists for every entry come right
after the entry table, then all strings. xi-tinkerer's tests read `ws_q` entry 29 as id 63,
"Curses, Foiled A-Golem!?" / "WS Quest 63" with ten description lines and the note "quest", and `sc_i` entry 761 as
id 850, "a" / "story of a diligent chocobo".

*Inferred:* the three chunk types follow the category: quest categories (`*_qs`) use type 77 (Qdt), mission
categories (`*_ms`, `pr_sc`) use type 79 (Mdt) and the key-item category uses type 81 (Sdt), matching the type
names. This has not been checked tag by tag.

### end

The `end\0` chunk has type 0 and no payload; it closes the file.

## Reading / Unpacking

1. Read sections from file offset `0x20` (after the 32-byte `menu` chunk). For each, take the tag, compute
   `totalBytes = ((v >> 7) & 0x7FFFF) × 16`, and stop at tag `end`.
2. `mnc2`, `mon_`, `levc` are plain little-endian data.
3. `mgc_` and `comm` records are stored rotated. For each record, count the set bits of bytes 2, 11 and 12 (these
   three bytes are stored plain), take `n = |pop(b2) − pop(b11) + pop(b12)| mod 5`, and rotate every other byte right
   by `{7, 1, 6, 2, 5}[n]` bits. The client does the same with left/right rotations of `{1, 1, 2, 2, 3}` bits.
   Records are decoded one at a time; the boot loader steps 100 bytes for spells and 48 for abilities.
4. Text strings are NUL-terminated and padded to a four-byte boundary. Each string is rotated on its own:
   with `n = |pop(s[1]) − pop(s[0])| mod 5`, rotate right by `{1, 7, 2, 6, 3}[n]`; a string whose first two bytes are
   zero is stored plain. A one-character string includes its terminator in this test (xi-tinkerer). xi-tools treats
   the whole text as a plain one-bit rotation; that reading has not been confirmed.

The client reads these files as follows:

- **Boot** (`InitializeBootResources`, `0x10168890`, called from `CXiNetMain::Boot`): loads row 91
  (file 81), finds the five data sections, decodes all 1,024 spell and 2,816 ability records in place, and keeps the
  five table pointers.
- **Menu text directory** (`dmsg::LoadImageDirectory`, `0x10230360`, from the menu-subsystem setup):
  reads row 90 (file 80 or 82) in 0x200-byte steps from offset 32 and records, for up to 32 sections, the 16 bytes at
  payload offset 0 (`menu    ` plus the category name) as a key and the payload's file offset. It stops at `end`.
  The two lookup helpers for this directory have no identified retail callers, so the code that reads the entry
  tables has not been traced.

## Readers

<!-- xidats:generated:begin readers -->
_No reader functions documented yet._
<!-- xidats:generated:end readers -->

## Gaps

- File `83` has the `mgc_` and `comm` chunk types but is only 98,384 bytes, far less than the 0x19000 + 0x21000 bytes
  those tables take in file 81. xi-tools calls `118/116` "mgc_ icon data". No public source and no client reader
  identifies it.
- The mnc2 opcode count, the meaning of each levc word, the string-instrument mode byte and the text chunk-type
  split are inferred as noted.
- `comm` `+0x03`, `+0x04` and `+0x06` are read three different ways by community projects; this page follows the
  client.
- Element and skill in spell records are community readings; the client paths traced do not read them.
- Nothing on this page has been measured against a local copy of the files yet; the section offsets above come from
  xi-tools' description of a 2026 install and match the file size.

## Sources

- [ffximain](https://github.com/xi-client/ffximain): `src/dat/DatBootResourceInitialization.cpp`,
  `include/game/player/ability/SpellRecord.h`, `AbilityRecord.h`, `AbilitySkillLevel.h`,
  `include/game/item/augment/Mnc2AugmentTable.h`, `Mnc2OpcodeDefinition.h`,
  `include/ui/menu/player/monstrosity/MonstrosityMenuDataRecord.h`,
  `src/ui/menu/status/monstrosity/CXiEntityVisibilityFilterRecordList.cpp`,
  `src/ui/menu/battle/MenuActionState.cpp`, `src/dat/records/PackedBitStream.cpp`,
  `src/dat/records/LocalizedDatSelectResourceIdTable.cpp`, `src/engine/text/strings/DmsgImageDirectory.cpp`,
  `src/motion/resource/ProcessorRegistry.cpp`, `src/actor/target/CTkInputCtrl.cpp`,
  `src/world/actor/entity/YyObject.cpp`, `CYyWorldEntity.cpp`, `EntityAggroUpdater.cpp`,
  `src/ui/menu/battle/CXiPendingInventoryRecordList.cpp`, `src/chat/command/ConfigValueCommands.cpp`.
- [xi-tinkerer](https://github.com/InoUno/xi-tinkerer) by InoUno (AGPL-3.0): section parser, record walks, text
  entry layout, string rotation, enum values and test facts
  ([`crates/dats/src/formats/menu_table.rs`](https://github.com/InoUno/xi-tinkerer/blob/HEAD/crates/dats/src/formats/menu_table.rs),
  [`crates/dats/src/utils.rs`](https://github.com/InoUno/xi-tinkerer/blob/HEAD/crates/dats/src/utils.rs),
  [`crates/dats/src/enums.rs`](https://github.com/InoUno/xi-tinkerer/blob/HEAD/crates/dats/src/enums.rs),
  [`crates/dats/src/id_mapping.rs`](https://github.com/InoUno/xi-tinkerer/blob/HEAD/crates/dats/src/id_mapping.rs)).
- [POLUtils](https://github.com/Windower/POLUtils) (Apache-2.0): older spell and ability readers; field names
  compared.
- [ResourceExtractor](https://github.com/Windower/ResourceExtractor) (no license; facts only): ability id bands.
- [Ashita v4](https://github.com/AshitaXI/Ashita-v4beta) SDK headers (LGPL-3.0): ability field names compared.
- [ShiningFantasia](https://github.com/clanofartisans/ShiningFantasia) (GPL-3.0): other `comm` and `mon_` readings.
- [xi-tools](https://github.com/vekien/xi-tools) (GPL-3.0): section offsets of file 81 and the text category list.
- [HorizonXI wiki](https://horizonffxi.wiki/String_Instrument) (CC BY-SA 4.0): the in-game size of harp song
  areas, used to check the `levc` reading.
- [Square Enix FFXI forum thread on Area Display in Monstrosity](https://forum.square-enix.com/ffxi/threads/63430-Monstrosity-Area-Display-doesn-t-function):
  where the Area Display option sits and that it does not show in Monstrosity.

See [References](../References.md) for the full list of community projects.

## Files

<!-- xidats:generated:begin files -->
_No files are catalogued under this name yet._
<!-- xidats:generated:end files -->
