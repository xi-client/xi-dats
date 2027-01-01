# Augment, Monstrosity, and skill tables (chunk type 0x04)

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **Files** | 1 files under 1 file IDs, from 81 to 81 (see the [catalogue](../Catalog/README.md)) |
| **Size range** | 403344 to 403344 bytes |
| **Chunks** | 3 |
<!-- xidats:generated:end info -->

## What it is

These three tables supply item augment help, the Monstrosity species menu, and skill scaling for spell targeting.
An augment is an extra property attached to an item.
The client finds the tables during boot inside the [menu container](MenuTable.md).
The four-byte chunk name selects the table: `mnc2`, `mon_`, or `levc`.

## Layout

Integers are little-endian. Offsets start at the payload, after the [16-byte chunk header](../Basics/ResourceContainer.md).
There is no byte rotation for these tables.

```cpp
#include <stdint.h>
#pragma pack(push, 1)
struct AugmentDetail {                    // 12 bytes
    int16_t opcodeIndices[4];             // +0x00
    uint32_t displayFlags;                // +0x08
};
struct AugmentDefinition {                // 76 bytes
    uint8_t storedPrefix[8];              // +0x00
    int16_t opcode;                       // +0x08
    int16_t operand;                      // +0x0A
    int16_t rankValues[32];               // +0x0C
};
struct AugmentTable {                     // mnc2, 164112 bytes
    uint16_t rankAmounts[2][32];          // +0x0000
    AugmentDetail details[1024];          // +0x0080
    AugmentDefinition definitions[1996];  // +0x3080
};
struct MonstrosityTable {                 // mon_, 1024 bytes
    uint16_t speciesAndVariants[512];     // +0x00
};
struct SkillTable {                       // levc, 512 bytes
    uint16_t skillLevelTenths[256];        // +0x00
};
#pragma pack(pop)
```

Each payload ends exactly at its last array element. None has trailing padding.
The `mnc2` size is `0x80 + 1024 * 12 + 1996 * 76 = 164112` bytes.

## Fields

Values cover all three chunks in one installed file: `ROM/118/114.DAT`, file ID 81.
The tables contain 1,024 detail rows, 1,996 definitions, 512 species slots, and 256 skill slots.

### AugmentTable

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x0000 | `rankAmounts` | `uint16_t[2][32]` | Points needed at the indexed rank for two point schedules. The item supplies the schedule and rank; remaining points equal this amount minus spent points. | 61 values: 0, 30, 50, 80, 120, 170, 220, 280, 340, 410, 480, 560, 650, 750, 860, 980, 1110, 1250, 1410, 1580, 1600, 1760, 1960, 2170, 2400, 2500, 2650, 2910, 3180, 3400, 3460, 3760, 4070, 4400, 4750, 5400, 6500, 7600, 8800, 10000, 11300, 12700, 14100, 15600, 17200, 18800, 20500, 22300, 24200, 26200, 28300, 30500, 32800, 35200, 37700, 40400, 43200, 46100, 49200, 52400, 55800 points |
| 0x0080 | `details` | `AugmentDetail[1024]` | Item-selected rows of definition indices and display flags. | 1,024 rows; zero-based row indices |
| 0x3080 | `definitions` | `AugmentDefinition[1996]` | Definitions selected by each detail row. | 1,996 records, 76 bytes each; index 0 ends a detail list |

### AugmentDetail

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `opcodeIndices` | `int16_t[4]` | Zero-based indices into definitions on this page, visited until the first zero. For example, 0 ends a list; each nonzero index selects one 76-byte definition. | 0 to 924, integer step; 924 distinct values; 0 ends the list (2,624 slots) |
| 0x08 | `displayFlags` | `uint32_t` | Controls an extra line before the numbered augment groups. | Bit flags: each number is the sum of the masks of the bits that are on. See displayFlags bits below. |

| Bit | Mask | Meaning | Records with bit set |
|---|---|---|---:|
| 0 | `0x00000001` | Prepend “Main hand:” when the first augment group exists (item-help message 1312) | 124 |
| 1–31 | `0xFFFFFFFE` | Stored in the file; the client never tests these display-flag bits. They are always zero. | 0 |

For example, `1 = 0x00000001`: prepend “Main hand:”.

### AugmentDefinition

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `storedPrefix` | `uint8_t[8]` | Stored in the file; the client never reads this eight-byte prefix. It contains 222 different byte patterns. | 222 distinct eight-byte sequences; individual bytes 0 to 255; not text |
| 0x08 | `opcode` | `int16_t` | Selects an item-help attribute or an expansion rule. | 129 stored opcodes from 0 to 2076; ordinary labels and every accepted expansion rule below. |
| 0x0A | `operand` | `int16_t` | Candidate mask, nested opcode, or item-help message ID, selected by `opcode`. | 97 stored values from 0 to 4096; masks, nested opcodes and weapon-skill labels below. |
| 0x0C | `rankValues` | `int16_t[32]` | Display value selected by rank 0 through 31. Zero displays a separator line (item-help message 1023). | −25 to 500, integer step; 148 distinct values; units depend on the attribute |

The client accepts ordinary signed opcodes below 2048 as [item-help label IDs](DMsg.md). They display the selected rank value; `operand` is not used. For example, 18 displays Accuracy and 41 displays Damage taken as a percentage. Opcode 353 multiplies its value by ten. A selected rank value of 0 displays the separator message 1023 instead of expanding the opcode.

**Ordinary opcodes in the files**

| Value | Meaning | Records |
|---|---|---|
| `0` | Line break | 1,072 |
| `9` | HP; signed rank value | 13 |
| `10` | MP; signed rank value | 5 |
| `11` | STR; signed rank value | 12 |
| `12` | DEX; signed rank value | 12 |
| `13` | VIT; signed rank value | 4 |
| `14` | AGI; signed rank value | 5 |
| `15` | INT; signed rank value | 6 |
| `16` | MND; signed rank value | 4 |
| `17` | CHR; signed rank value | 2 |
| `18` | Accuracy; signed rank value | 16 |
| `19` | Attack; signed rank value | 40 |
| `20` | Rng. Acc.; signed rank value | 4 |
| `21` | Rng. Atk.; signed rank value | 12 |
| `22` | Evasion; signed rank value | 10 |
| `23` | DEF; signed rank value | 8 |
| `24` | Mag. Acc.; signed rank value | 12 |
| `25` | Mag. Evasion; signed rank value | 8 |
| `26` | Critical hit rate; signed rank value in percent | 14 |
| `29` | Enmity; signed rank value | 15 |
| `30` | DMG; signed rank value | 138 |
| `32` | Haste; signed rank value in percent | 3 |
| `36` | Spell interruption rate down; rank value in percent | 5 |
| `37` | Phys. dmg. taken; signed rank value in percent | 1 |
| `50` | Occ. inc. resist. to stat. ailments; signed rank value | 3 |
| `55` | Damage taken -; rank value in percent | 11 |
| `133` | "Mag. Atk. Bns."; signed rank value | 24 |
| `134` | "Mag. Def. Bns."; signed rank value | 3 |
| `137` | "Regen"; signed rank value | 4 |
| `138` | "Refresh"; signed rank value | 2 |
| `139` | "Rapid Shot"; signed rank value | 1 |
| `140` | "Fast Cast"; signed rank value in percent | 5 |
| `141` | "Conserve MP"; signed rank value | 2 |
| `142` | "Store TP"; signed rank value | 23 |
| `143` | "Double Attack"; signed rank value in percent | 14 |
| `144` | "Triple Attack"; signed rank value in percent | 13 |
| `145` | "Counter"; signed rank value | 3 |
| `176` | "Resist Sleep"; signed rank value | 1 |
| `180` | "Resist Silence"; signed rank value | 1 |
| `185` | "Resist Bind"; signed rank value | 1 |
| `188` | "Resist Charm"; signed rank value | 1 |
| `194` | "Kick Attacks"; signed rank value | 1 |
| `195` | "Subtle Blow"; signed rank value | 3 |
| `211` | "Snapshot"; signed rank value | 4 |
| `212` | "Recycle"; signed rank value | 2 |
| `232` | "True Shot"; signed rank value | 1 |
| `251` | "Daken"; signed rank value | 3 |
| `285` | Shield skill; signed rank value | 2 |
| `286` | Parrying skill; signed rank value | 1 |
| `288` | Healing magic skill; signed rank value | 3 |
| `289` | Enha. mag. skill; signed rank value | 3 |
| `290` | Enfb. mag. skill; signed rank value | 2 |
| `292` | Dark magic skill; signed rank value | 1 |
| `321` | "Avatar perpetuation cost" -; rank value | 1 |
| `322` | Song spellcasting time -; rank value in percent | 1 |
| `326` | Weapon Skill Acc.; signed rank value | 1 |
| `327` | Weapon skill damage; signed rank value in percent | 9 |
| `328` | Critical hit damage; signed rank value in percent | 1 |
| `329` | "Cure" potency; signed rank value in percent | 4 |
| `330` | "Waltz" potency; signed rank value in percent | 1 |
| `332` | Skillchain dmg.; signed rank value in percent | 8 |
| `343` | "Drain" and "Aspir" potency +; rank value | 2 |
| `353` | TP Bonus; signed rank value; value × 10 | 3 |
| `354` | Quadruple Attack; signed rank value in percent | 6 |
| `356` | Pot. of "Cure" effect rec.; signed rank value in percent | 1 |
| `362` | Magic Damage; signed rank value | 13 |
| `363` | Chance of successful block; signed rank value | 4 |
| `368` | "Phalanx" received; signed rank value | 3 |
| `369` | "Blood Pact" damage; signed rank value | 7 |
| `371` | "Regen" potency; signed rank value | 2 |
| `374` | Enh. Mag. received dur.; signed rank value in percent | 1 |
| `379` | Enmity for each Utsusemi; signed rank value | 1 |
| `380` | Physical damage limit; signed rank value in percent | 12 |
| `515` | Sword enhancement spell damage; signed rank value in percent | 3 |
| `1248` | Enhancing magic effect duration; signed rank value in percent | 1 |
| `1249` | Helix eff. dur.; signed rank value in percent | 1 |
| `1251` | Enfeebling magic effect duration; signed rank value in percent | 1 |
| `1282` | Potency of "Regen" effect received; signed rank value | 1 |
| `1283` | TP gained when landing critical hits; signed rank value | 1 |
| `1284` | "Drain" potency; signed rank value in percent | 2 |
| `1285` | Magic burst damage; signed rank value | 2 |
| `1286` | Magic burst damage II; signed rank value | 8 |
| `1287` | Magic burst accuracy; signed rank value | 2 |
| `1288` | Additional ammo damage; signed rank value in percent | 1 |
| `1289` | Additional ammo accuracy; signed rank value | 1 |
| `1290` | "Dagan" potency; signed rank value in percent | 1 |
| `1291` | "Myrkr" potency; signed rank value in percent | 1 |
| `1292` | "Atonement" enmity; signed rank value | 1 |
| `1293` | Elemental weapon skill damage; signed rank value in percent | 1 |
| `1294` | TP during evasion; signed rank value | 1 |
| `1295` | Song effects: "Double Attack"; signed rank value in percent | 1 |
| `1296` | Chance of double damage; signed rank value in percent | 1 |
| `1297` | Chance of double ranged damage; signed rank value in percent | 1 |
| `1298` | Chance of follow-up attack; signed rank value in percent | 1 |
| `1299` | Chance of ranged follow-up attack; signed rank value in percent | 1 |
| `1300` | Healing magic recast time -; rank value in percent | 1 |
| `1301` | Ninjutsu recast time -; rank value in percent | 1 |
| `1302` | "Double Attack" damage; signed rank value in percent | 2 |
| `1303` | "Counter" damage; signed rank value in percent | 1 |
| `1304` | "Mana Wall"; signed rank value in percent | 1 |
| `1305` | "Triple Attack" damage; signed rank value in percent | 2 |
| `1307` | Ninjutsu casting time -; rank value in percent | 1 |
| `1308` | Chance of doubling "Blood Pact" status; signed rank value in percent | 1 |
| `1309` | Luopan duration; signed rank value in percent | 1 |
| `1310` | "Vivacious Pulse" potency; signed rank value in percent | 1 |
| `1311` | All Jumps: Damage; signed rank value in percent | 1 |
| `1536` | "Subtle Blow II"; signed rank value | 3 |
| `1600` | "Chakra"; signed rank value | 1 |
| `1601` | "Afflatus Misery" stored; signed rank value in percent | 1 |
| `1604` | "Sekkanoki" recast time -; rank value in percent | 1 |
| `1605` | "Sekkanoki": Weapon skill damage; signed rank value in percent | 1 |
| `1606` | "Chain Affinity" recast time -; rank value in percent | 1 |
| `1607` | "Burst Affinity" recast time -; rank value in percent | 1 |
| `1608` | "Phantom Roll" effect duration; signed rank value | 1 |
| `1609` | "Phantom Roll"; signed rank value | 1 |
| `1610` | "Phantom Roll 11": Recover HP & MP; signed rank value in percent | 1 |
| `1611` | "Flourish" recast time -; rank value in percent | 1 |
| `1612` | "Step" duration; signed rank value | 1 |

**Expansion opcodes accepted by the client**

| Value | Meaning | Records |
|---|---|---|
| `2049` | Operand bits select HP, MP, STR, DEX, VIT, AGI, INT, MND, CHR, in that order; each receives the selected rank value | 1 |
| `2050` | Operand bits select STR, DEX, VIT, AGI, INT, MND, CHR, in that order; each receives the selected rank value. Separate selected names with “/”, then append the rank value. Mask 0x7F displays “All Attr.” and the value | 58 |
| `2051` | Operand bits select Fire element icon, Ice element icon, Wind element icon, Earth element icon, Lightning element icon, Water element icon, Light element icon, Dark element icon, in that order; each receives the selected rank value | 0 |
| `2052` | Operand bits select Accuracy, Rng. Acc., Mag. Acc., in that order; each receives the selected rank value | 108 |
| `2053` | Operand bits select Attack, Rng. Atk., "Mag. Atk. Bns.", Magic Damage, in that order; each receives the selected rank value | 12 |
| `2054` | Operand bits select DEF, "Mag. Def. Bns.", Evasion, Mag. Evasion, in that order; each receives the selected rank value | 1 |
| `2055` | Operand bits select Accuracy, Rng. Acc., Attack, "Mag. Atk. Bns.", DEF, in that order; each receives the selected rank value | 0 |
| `2056` | Operand bits select Mag. Acc., "Mag. Atk. Bns.", Magic Damage, "Mag. Def. Bns.", Mag. Evasion, in that order; each receives the selected rank value | 0 |
| `2064` | Prefix “Pet:”, then expand operand as another opcode | 30 |
| `2065` | Prefix “Wyvern:”, then expand operand as another opcode | 3 |
| `2066` | Prefix “Avatar:”, then expand operand as another opcode | 15 |
| `2067` | Prefix “Automaton:”, then expand operand as another opcode | 5 |
| `2068` | Prefix “Luopan:”, then expand operand as another opcode | 1 |
| `2069` | Prefix “Alter Ego:”, then expand operand as another opcode | 0 |
| `2070` | Prefix “Pet:”, then expand operand as another opcode | 0 |
| `2071` | Prefix “Pet:”, then expand operand as another opcode | 0 |
| `2072` | Prefix “Pet:”, then expand operand as another opcode | 0 |
| `2073` | Prefix “Pet:”, then expand operand as another opcode | 0 |
| `2074` | Prefix “Pet:”, then expand operand as another opcode | 0 |
| `2075` | Prefix “Pet:”, then expand operand as another opcode | 0 |
| `2076` | Prefix the weapon-skill name selected by operand, then display DMG as a signed percentage of the rank value (message 47) | 61 |
| `4096` | Emits the All Attributes label and the signed rank value. This branch does not consult operand. | 0 |

Other opcodes at least 2048 have no effect; none occur in the files.

**Operand bits for opcodes 2049–2056**

Bit flags: each number is the sum of the masks of the bits that are on. Each opcode above gives its list in bit order. A bit beyond that list has no effect.

| Bit | Mask | Meaning | Records with bit set |
|---|---|---|---|
| 0 | `0x1` | Select entry 0 from the opcode’s list: 2049: HP, 2050: STR, 2051: Fire element icon, 2052: Accuracy, 2053: Attack, 2054: DEF, 2055: Accuracy, 2056: Mag. Acc. | 154 |
| 1 | `0x2` | Select entry 1 from the opcode’s list: 2049: MP, 2050: DEX, 2051: Ice element icon, 2052: Rng. Acc., 2053: Rng. Atk., 2054: "Mag. Def. Bns.", 2055: Rng. Acc., 2056: "Mag. Atk. Bns." | 75 |
| 2 | `0x4` | Select entry 2 from the opcode’s list: 2049: STR, 2050: VIT, 2051: Wind element icon, 2052: Mag. Acc., 2053: "Mag. Atk. Bns.", 2054: Evasion, 2055: Attack, 2056: Magic Damage | 139 |
| 3 | `0x8` | Select entry 3 from the opcode’s list: 2049: DEX, 2050: AGI, 2051: Earth element icon, 2053: Magic Damage, 2054: Mag. Evasion, 2055: "Mag. Atk. Bns.", 2056: "Mag. Def. Bns." | 40 |
| 4 | `0x10` | Select entry 4 from the opcode’s list: 2049: VIT, 2050: INT, 2051: Lightning element icon, 2055: DEF, 2056: Mag. Evasion | 35 |
| 5 | `0x20` | Select entry 5 from the opcode’s list: 2049: AGI, 2050: MND, 2051: Water element icon | 39 |
| 6 | `0x40` | Select entry 6 from the opcode’s list: 2049: INT, 2050: CHR, 2051: Light element icon | 32 |
| 7 | `0x80` | Select entry 7 from the opcode’s list: 2049: MND, 2051: Dark element icon | 1 |
| 8 | `0x100` | Select entry 8 from the opcode’s list: 2049: CHR | 0 |
| 9–15 | `0xFE00` | Outside the selectable candidate bits. Under opcode 2050, any set high bit prevents the All Attributes shortcut: only operand 127 selects it. | 0 |

For example, the stored operand `131 = 0x1 + 0x2 + 0x80` under opcode 2049 selects HP, MP and MND. Bit 8 is accepted under 2049 for CHR, with zero records.

**Nested operand opcodes in the files (2064–2075)**

| Value | Meaning | Records |
|---|---|---|
| `9` | HP; signed rank value | 2 |
| `19` | Attack; signed rank value | 1 |
| `29` | Enmity; signed rank value | 1 |
| `41` | Damage taken; signed rank value in percent | 10 |
| `47` | DMG; signed rank value in percent | 3 |
| `53` | TP Bonus; signed rank value | 1 |
| `100` | Accuracy Mag. Acc.; signed rank value | 18 |
| `133` | "Mag. Atk. Bns."; signed rank value | 1 |
| `143` | "Double Attack"; signed rank value in percent | 2 |
| `1285` | Magic burst damage; signed rank value | 1 |
| `1296` | Chance of double damage; signed rank value in percent | 1 |
| `1313` | Absorbs damage taken; signed rank value in percent | 1 |
| `1314` | Special attack damage; signed rank value in percent | 2 |
| `4096` | Emits the All Attributes label and the signed rank value. This branch does not consult operand. | 10 |

A nested opcode accepts the same complete rule set as a top-level opcode.

**Weapon-skill operand messages (opcode 2076)**

| Value | Meaning | Records |
|---|---|---|
| `697` | "Final Heaven": | 1 |
| `698` | Ascetic's Fury: | 1 |
| `699` | Stringing Pummel: | 1 |
| `700` | Victory Smite: | 1 |
| `701` | Mercy Stroke: | 1 |
| `702` | Pyrrhic Kleos: | 1 |
| `703` | Mandalic Stab: | 1 |
| `704` | Mordant Rime: | 1 |
| `705` | Rudra's Storm: | 1 |
| `706` | Knights of Round: | 1 |
| `707` | Death Blossom: | 1 |
| `708` | Expiacion: | 1 |
| `709` | Chant du Cygne: | 1 |
| `710` | Randgrith: | 1 |
| `711` | Mystic Boon: | 1 |
| `712` | Scourge: | 1 |
| `713` | Torcleaver: | 1 |
| `714` | Onslaught: | 1 |
| `715` | Primal Rend: | 1 |
| `716` | Cloudsplitter: | 1 |
| `717` | Metatron Torment: | 1 |
| `718` | King's Justice: | 1 |
| `719` | Ukko's Fury: | 1 |
| `720` | Catastrophe: | 1 |
| `721` | Insurgency: | 1 |
| `722` | Quietus: | 1 |
| `723` | Geirskogul: | 1 |
| `724` | Drakesbane: | 1 |
| `725` | Camlann's Torment: | 1 |
| `726` | Blade: Metsu: | 1 |
| `727` | Blade: Kamu: | 1 |
| `728` | Blade: Hi: | 1 |
| `729` | Tachi: Kaiten: | 1 |
| `730` | Tachi: Rana: | 1 |
| `731` | Tachi: Fudo: | 1 |
| `732` | Gate of Tartarus: | 1 |
| `733` | Omniscience: | 1 |
| `734` | Vidohunir: | 1 |
| `735` | Garland of Bliss: | 1 |
| `736` | Namas Arrow: | 1 |
| `737` | Jishnu's Radiance: | 1 |
| `738` | Trueflight: | 1 |
| `739` | Coronach: | 1 |
| `740` | Leaden Salute: | 1 |
| `741` | Wildfire: | 1 |
| `742` | Dimidiation: | 1 |
| `743` | Exudation: | 1 |
| `744` | Shijin Spiral: | 1 |
| `745` | Exenterator: | 1 |
| `746` | Requiescat: | 1 |
| `747` | Upheaval: | 1 |
| `748` | Entropy: | 1 |
| `749` | Stardiver: | 1 |
| `750` | Blade: Shun: | 1 |
| `751` | Tachi: Shoha: | 1 |
| `752` | Realmrazer: | 1 |
| `753` | Shattersoul: | 1 |
| `754` | Resolution: | 1 |
| `755` | Ruinator: | 1 |
| `756` | Last Stand: | 1 |
| `757` | Apex Arrow: | 1 |

### MonstrosityTable

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `speciesAndVariants` | `uint16_t[512]` | Menu order of species and variants. Zero skips a slot; 1–255 are species IDs; 256–511 select variant ID `value - 256`. Names come from [localized text](DMsg.md). | 0 to 511, integer step; 161 distinct values; zero in 352 slots |

The client includes a species only when its unlocked level is nonzero, and a variant only when its availability bit is set.
An active category filter also removes entries outside that category.
The displayed name and help use text resource ID `value + 61440`. For example, value 1 selects species 1 and text 61441; value 256 selects variant 0 and text 61696.

### SkillTable

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `skillLevelTenths` | `uint16_t[256]` | Skill denominator in tenths. Index comes from the spell’s bard use-level field. | 0 to 14,550 tenths; 256 distinct values; 0 gives no positive denominator |

For an equipped mode-4 record and a category-5 spell, the client first divides this word by ten using integer division.
It compares the player's string instrument skill with that denominator, producing `clamp((skill * 256 / denominator) - 256, 0, 256)`.
That result is a radius multiplier adjustment in 1/256 units.
The displayed radius is `clamp(floor(baseRadius * (256 + adjustment) / 256), 0, 40)` distance units.

## Reading it

1. Walk the whole [resource container](../Basics/ResourceContainer.md) by each chunk's byte length.
2. For type `0x04`, select the payload structure by the chunk name.
3. Read the fixed arrays and all definitions. Keep definition index zero as the list terminator.

```python
import struct
import sys
from pathlib import Path

data = Path(sys.argv[1]).read_bytes()
at = 0
while at < len(data):
    assert at + 16 <= len(data)
    tag, word = struct.unpack_from('<4sI', data, at)
    size = ((word >> 7) & 0x7ffff) * 16
    assert 16 <= size <= len(data) - at
    p = data[at + 16:at + size]
    if word & 127 == 4:
        if tag == b'mnc2':
            assert len(p) >= 0x3080 and (len(p) - 0x3080) % 76 == 0
            amounts = struct.unpack_from('<64H', p)
            details = list(struct.iter_unpack('<4hI', p[0x80:0x3080]))
            definitions = list(struct.iter_unpack('<8shh32h', p[0x3080:]))
            print(tag, len(amounts), len(details), len(definitions))
        elif tag in (b'mon_', b'levc'):
            values = [x for (x,) in struct.iter_unpack('<H', p)]
            print(tag, len(values), min(values), max(values))
        else:
            raise ValueError('unknown type-4 table')
    at += size
```

## Not known yet

Stored in the file; the client never reads the eight-byte augment-definition prefix. The 1,996 definitions contain 222 different prefixes.
An ordinary augment opcode is a localized item-help text row number. A row outside the installed table displays no text. It does not select an undocumented extra property.

## Client functions

| Address | What it does with this data |
|---|---|
| `0x100730C0` | Loads a requested resource file. |
| `0x10073520` | Creates and links chunks into a resource tree. |
| `0x10071360` | Creates base resource objects for type 0x04. |
| `0x10071EF0` | Copies the descriptor and payload. |
| `0x10074400` | Starts a resource type-and-name query. |
| `0x10074470` | Matches the requested type and name. |
| `0x100744C0` | Advances the resource query. |
| `0x10168890` | Finds the three named tables and retains their payload pointers at boot. |
| `0x10101590` | Returns the augment table pointer. |
| `0x101015A0` | Reads rank amounts, detail indices, and display flags. |
| `0x101016B0` | Expands definitions into item-help messages and values. |
| `0x10101B90` | Reads operand mask bits and the selected rank value. |
| `0x1013C770` | Uses copied detail flag bit 0 to prepend item-help message 1312. |
| `0x10143E30` | Reads species and variants in menu order and filters unavailable entries. |
| `0x1022CFF0` | Reads a skill-table word for spell targeting-area scaling. |
| `0x1009AFB0` | Converts the skill adjustment to a displayed radius. |

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size (bytes) |
|---|---|---|
| 81 | `ROM/118/114.DAT` | 403344 |
<!-- xidats:generated:end files -->
