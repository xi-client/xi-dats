# Spell records (chunk type 0x49)

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **Files** | 2 files under 2 file IDs, from 81 to 83 (see the [catalogue](../Catalog/README.md)) |
| **Size range** | 98384 to 403344 bytes |
| **Chunks** | 2 |
<!-- xidats:generated:end info -->

## What it is

Spell records drive the magic menu, MP checks, cast bars, recast timers, icons, and targeting.
File 81 supplies the 1,024-record table decoded during boot.
File 83 contains a separate 768-record table with shorter records and embedded English names.
These are sections of [menu tables](MenuTable.md); [ability records](Chunk_53.md) use the same byte rotation.

## Layout

All integers are little-endian. Offsets start at the payload, after the shared 16-byte
[resource header](../Basics/ResourceContainer.md).

```cpp
#include <stdint.h>
#pragma pack(push, 1)
struct SpellRecord { // 100 bytes
    int16_t spellId; // +0x00
    int16_t category; // +0x02
    uint16_t element; // +0x04
    uint16_t targetInfo; // +0x06
    uint16_t skill; // +0x08
    uint16_t magicPointCost; // +0x0A
    uint8_t castTime; // +0x0C
    uint8_t recastTime; // +0x0D
    uint16_t useLevel[24]; // +0x0E
    uint16_t sortIndex; // +0x3E
    uint16_t fallbackIconId; // +0x40
    uint16_t preferredIconId; // +0x42
    uint8_t requirements; // +0x44
    uint8_t range; // +0x45
    uint8_t areaRange; // +0x46
    uint8_t areaShapeType; // +0x47
    uint8_t cursorTargetType; // +0x48
    uint8_t unusedInterior[3]; // +0x49
    uint32_t areaFlags; // +0x4C
    uint8_t unusedBodyHead[3]; // +0x50
    uint8_t chargeThresholdBase; // +0x53
    uint8_t unusedBodyTail[8]; // +0x54
    uint32_t jobPointMask; // +0x5C
    uint8_t unusedTail[3]; // +0x60
    uint8_t endMarker; // +0x63
};

struct ShortSpellRecord { // 64 bytes
    uint16_t spellId; // +0x00
    uint16_t category; // +0x02
    uint16_t element; // +0x04
    uint16_t targetInfo; // +0x06
    uint16_t skill; // +0x08
    uint16_t magicPointCost; // +0x0A
    uint8_t castTime; // +0x0C
    uint8_t recastTime; // +0x0D
    uint8_t useLevel[24]; // +0x0E
    uint16_t sortIndex; // +0x26
    uint8_t fallbackIconId; // +0x28
    uint8_t nameBytes[22]; // +0x29
    uint8_t endMarker; // +0x3F
};
#pragma pack(pop)
```

The payload has no prefix or trailing bytes. File 81 contains 1,024 × 100 bytes; file 83 contains 768 × 64 bytes.
Decode each record independently before reading its fields.

## Fields

Values cover both chunks and both files. The first table covers all 1,024 long records;
the second covers all 768 short records. Array value counts count array elements.

### SpellRecord

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| `+0x00` | `spellId` | `int16_t` | Spell action id; equals record index. | 0 to 1,023; 1,024 distinct values |
| `+0x02` | `category` | `int16_t` | Magic menu category. | `0`, `1`, `2`, `3`, `4`, `5`, `6`, `7`, `8` |
| `+0x04` | `element` | `uint16_t` | Going by the values, the spell’s element. | Values below. |
| `+0x06` | `targetInfo` | `uint16_t` | Target-selection mask. | Bit flags: each number is the sum of the masks of the bits that are on. See targetInfo bits below. |
| `+0x08` | `skill` | `uint16_t` | Going by the values, the magic skill associated with the spell. | Values below. |
| `+0x0A` | `magicPointCost` | `uint16_t` | Base MP cost. | 0 to 666 MP; 221 distinct values |
| `+0x0C` | `castTime` | `uint8_t` | Cast-bar timeout in thirds of a second; 0 means zero duration. Example: 12 = 4 seconds. | `0`, `2`, `3`, `4`, `5`, `6`, `7`, `8`, `9`, `10`, `11`, `12`, `13`, `14`, `15`, `16`, `18`, `19`, `20`, `21`, `22`, `23`, `24`, `26`, `28`, `30`, `32`, `34`, `35`, `40`, `42`, `48`, `52`, `56`, `60`, `64`, `72`, `80`; integer duration units |
| `+0x0D` | `recastTime` | `uint8_t` | Recast duration in quarter seconds; 0 means zero duration. Example: 240 = 60 seconds. | 0 to 240 integer duration units; 86 distinct values |
| `+0x0E` | `useLevel` | `uint16_t[24]` | Job requirement words indexed by job id; main job can use job points when its jobPointMask bit is set. | 1 to 65,535 level or job points; 65535 is unavailable; 102 distinct values |
| `+0x3E` | `sortIndex` | `uint16_t` | Order in the spell list. | 0 to 973; 952 distinct values |
| `+0x40` | `fallbackIconId` | `uint16_t` | Fallback icon resource index. | Values below. |
| `+0x42` | `preferredIconId` | `uint16_t` | Preferred icon in menu image set 5 below 1000, or image set 6 at value − 1000; 65535 selects fallback. For example, Cure uses shape 86. | 16 to 65,535; 372 distinct values |
| `+0x44` | `requirements` | `uint8_t` | Job and status requirements, MP-cost rules, and special area display. | Bit flags: each number is the sum of the masks of the bits that are on. See requirements bits below. |
| `+0x45` | `range` | `uint8_t` | Index into the action distance table. | Values below. |
| `+0x46` | `areaRange` | `uint8_t` | Index for the area display radius. | Values below. |
| `+0x47` | `areaShapeType` | `uint8_t` | Targeting area mode. | Values below. |
| `+0x48` | `cursorTargetType` | `uint8_t` | Target-cursor classification. | Values below. |
| `+0x49` | `unusedInterior` | `uint8_t[3]` | Saved record bytes; spell selection, MP checks, targeting, icons, and cast bars never interpret them. | `0` |
| `+0x4C` | `areaFlags` | `uint32_t` | Area overrides and three packed classification codes. | Independent flag masks add together; bits 0–2, 3–6 and 7–22 are packed codes. See areaFlags bits below. |
| `+0x50` | `unusedBodyHead` | `uint8_t[3]` | Saved record bytes; spell selection, MP checks, targeting, icons, and cast bars never interpret them. | 0 to 255; 185 distinct values |
| `+0x53` | `chargeThresholdBase` | `uint8_t` | Geomancy area-radius input in distance units: threshold is 3 × value + 3, or 9 × value + 3 under status 508; 0 gives threshold 3. | `0`, `1`, `2`, `3`, `4`, `5`, `6`, `7`, `8`, `9`, `10`, `11`, `12`, `13`, `14`, `15`, `16`, `17`, `18`, `19`, `20`, `22`, `25`, `31`, `34`, `42`, `43`, `44` |
| `+0x54` | `unusedBodyTail` | `uint8_t[8]` | Saved record bytes; spell selection, MP checks, targeting, icons, and cast bars never interpret them. | 0 to 255; 197 distinct values |
| `+0x5C` | `jobPointMask` | `uint32_t` | One bit per job id; select job-point requirement instead of job level. | Bit flags: each number is the sum of the masks of the bits that are on. See jobPointMask bits below. |
| `+0x60` | `unusedTail` | `uint8_t[3]` | Saved record bytes; spell selection, MP checks, targeting, icons, and cast bars never interpret them. | Always 0 |
| `+0x63` | `endMarker` | `uint8_t` | Saved end marker, always 255. Spell record loading uses a fixed 100-byte stride instead of searching for this byte. | 255 in all 1,024 records |

**element**

| Value | Meaning | Records |
|---|---|---:|
| 0 | Fire | 99 |
| 1 | Ice | 75 |
| 2 | Wind | 105 |
| 3 | Earth | 79 |
| 4 | Lightning | 65 |
| 5 | Water | 88 |
| 6 | Light | 325 |
| 7 | Dark | 101 |
| 15 | No element | 87 |

**skill**

| Value | Meaning | Records |
|---|---|---:|
| 0 | None (trusts and blank records) | 128 |
| 32 | Divine magic | 17 |
| 33 | Healing magic | 32 |
| 34 | Enhancing magic | 138 |
| 35 | Enfeebling magic | 56 |
| 36 | Elemental magic | 128 |
| 37 | Dark magic | 31 |
| 38 | Summoning magic | 22 |
| 39 | Ninjutsu | 43 |
| 40 | Singing | 113 |
| 43 | Blue magic | 256 |
| 44 | Geomancy | 60 |

### fallbackIconId

Indices select shapes in menu image set 5, described by [image sets](Chunk_31.md). The examples identify records that use each shape.

| Value | Meaning | Records |
|---|---|---|
| `0` | Image-set 5 shape; used by Barblizzard | 78 |
| `1` | Image-set 5 shape; used by Paralyze | 20 |
| `2` | Image-set 5 shape; used by Blink | 30 |
| `3` | Image-set 5 shape; used by Stoneskin | 19 |
| `4` | Image-set 5 shape; used by Barwater | 16 |
| `5` | Image-set 5 shape; used by Aquaveil | 21 |
| `6` | Image-set 5 shape; used by Cure | 124 |
| `7` | Image-set 5 shape; used by Voidstorm | 8 |
| `8` | Image-set 5 shape; used by Fire | 22 |
| `9` | Image-set 5 shape; used by Blizzard | 25 |
| `10` | Image-set 5 shape; used by Aero | 22 |
| `11` | Image-set 5 shape; used by Stone | 22 |
| `12` | Image-set 5 shape; used by Thunder | 22 |
| `13` | Image-set 5 shape; used by Water | 30 |
| `14` | Image-set 5 shape; used by Meteor | 4 |
| `15` | Image-set 5 shape; used by Comet | 49 |
| `16` | Image-set 5 shape; used by Fire Spirit | 2 |
| `17` | Image-set 5 shape; used by Ice Spirit | 2 |
| `18` | Image-set 5 shape; used by Air Spirit | 3 |
| `19` | Image-set 5 shape; used by Earth Spirit | 2 |
| `20` | Image-set 5 shape; used by Thunder Spirit | 2 |
| `21` | Image-set 5 shape; used by Water Spirit | 2 |
| `22` | Image-set 5 shape; used by Light Spirit | 132 |
| `23` | Image-set 5 shape; used by Dark Spirit | 5 |
| `24` | Image-set 5 shape; used by Katon: Ichi | 12 |
| `25` | Image-set 5 shape; used by Hyoton: Ichi | 6 |
| `26` | Image-set 5 shape; used by Monomi: Ichi | 9 |
| `27` | Image-set 5 shape; used by Doton: Ichi | 7 |
| `28` | Image-set 5 shape; used by Raiton: Ichi | 3 |
| `29` | Image-set 5 shape; used by Aisha: Ichi | 7 |
| `30` | Image-set 5 shape; used by Yain: Ichi | 3 |
| `31` | Image-set 5 shape; used by Kurayami: Ichi | 5 |
| `32` | Image-set 5 shape; used by Valor Minuet | 15 |
| `33` | Image-set 5 shape; used by Scop's Operetta | 10 |
| `34` | Image-set 5 shape; used by Sheepfoe Mambo | 11 |
| `35` | Image-set 5 shape; used by Knight's Minne | 15 |
| `36` | Image-set 5 shape; used by Sword Madrigal | 13 |
| `37` | Image-set 5 shape; used by Devotee Serenade | 7 |
| `38` | Image-set 5 shape; used by Foe Requiem | 38 |
| `39` | Image-set 5 shape; used by Light Carol | 4 |
| `56` | Image-set 5 shape; used by Self-Destruct | 16 |
| `57` | Image-set 5 shape; used by Ice Break | 8 |
| `58` | Image-set 5 shape; used by Refueling | 26 |
| `59` | Image-set 5 shape; used by Metallic Body | 13 |
| `60` | Image-set 5 shape; used by Blitzstrahl | 9 |
| `61` | Image-set 5 shape; used by Venom Shell | 18 |
| `62` | Image-set 5 shape; used by Pollen | 24 |
| `63` | Image-set 5 shape; used by MP Drainkiss | 23 |
| `64` | Image-set 5 shape; used by Screwdriver | 60 |

### range

| Value | Meaning | Records |
|---|---|---|
| 0 | 0 distance units | 0 |
| 1 | 1 distance units | 0 |
| 2 | 3 distance units | 30 |
| 3 | 4 distance units | 0 |
| 4 | 5 distance units | 62 |
| 5 | 6 distance units | 0 |
| 6 | 7 distance units | 0 |
| 7 | 8 distance units | 6 |
| 8 | 10 distance units | 63 |
| 9 | 12 distance units | 41 |
| 10 | 14 distance units | 1 |
| 11 | 16 distance units | 43 |
| 12 | 20 distance units | 486 |
| 13 | 25 distance units | 0 |
| 14 | 30 distance units | 0 |
| 15 | 255 distance units | 292 |

### areaRange

| Value | Meaning | Records |
|---|---|---|
| 0 | 0 distance units | 691 |
| 1 | 1 distance units | 0 |
| 2 | 3 distance units | 0 |
| 3 | 4 distance units | 2 |
| 4 | 5 distance units | 64 |
| 5 | 6 distance units | 0 |
| 6 | 7 distance units | 0 |
| 7 | 8 distance units | 0 |
| 8 | 10 distance units | 250 |
| 9 | 12 distance units | 0 |
| 10 | 14 distance units | 0 |
| 11 | 16 distance units | 9 |
| 12 | 20 distance units | 0 |
| 13 | 25 distance units | 0 |
| 14 | 30 distance units | 0 |
| 15 | 255 distance units | 8 |

### areaShapeType

| Value | Meaning | Records |
|---|---|---|
| `0` | Single-target display; a nonzero radius adjustment changes it to an area display | 699 |
| `1` | Area display around the resolved target | 209 |
| `2` | Use selected-target resolution, then single-target display; going by the values, cone spells | 31 |
| `3` | Area display around the resolved target; going by the values, caster-centered spells | 85 |

Modes 1 and 3 produce the same area-display output; the cursor class determines the center. Other byte values produce no target-shape display; none occur in the files.

### cursorTargetType

| Value | Meaning | Records |
|---|---|---|
| 0 | Use input target; display state checks target compatibility | 8 |
| 1 | Force self target; display state 2 | 283 |
| 2 | Default to self; display state 2 | 122 |
| 3 | Default to self; display state 2 | 10 |
| 4 | Default to self; display state 7 | 0 |
| 5 | Default to self; display state 7 | 99 |
| 6 | Use input target; display state 2 for player actions or 3 for pet actions | 56 |
| 7 | Default to self; prefer input target; display state 2 | 5 |
| 8 | Default to self; prefer input target; display state 2 for player actions or 3 for pet actions | 0 |
| 9 | Prefer input target; force self target; display state 2 for player actions or 9 for pet actions | 0 |
| 10 | Use input target; display state 5 for player actions or 6 for pet actions | 22 |
| 11 | Use input target; display state 2 for player actions or 3 for pet actions | 0 |
| 12 | Use input target; display state 1 | 0 |
| 13 | Use input target; display state 7 | 319 |
| 14 | Allow pet's target; display state 7 | 94 |
| 15 | Default to self; display state 8 | 6 |
| 16 | Use input target; display state 1 | 0 |
| 17 | Use input target; display state 1 | 0 |

The client accepts cursor classes 0 through 17. Classes with zero records occur only in the client rules.
Display states choose which actors receive the target-area highlight. State 1 highlights none.
States 2 and 3 highlight living, compatible members of the target's six-member party.
States 5 and 6 highlight living, compatible members of the player's alliance.
States 2 and 5 exclude the local player's pet; states 3 and 6 include it through its owner.
State 7 highlights living, incompatible targets. State 8 permits dead compatible party members too.
State 9 highlights the local player and pet when living and compatible.
Compatibility means the client accepts the entity's relationship for friendly targeting.

Bit 7 is ignored by the highlight classifier but remains part of the target-selection byte. The client also handles these high-bit forms:

| Value | Meaning | Records |
|---|---|---|
| `128` | Use input target; highlight depends on target compatibility | 0 |
| `129` | Use input target; display state 2 for player actions or 3 for pet actions | 0 |
| `130` | Use input target; display state 2 for player actions or 3 for pet actions | 0 |
| `131` | Use input target; display state 2 for player actions or 3 for pet actions | 0 |
| `132` | Use input target; display state 7 | 0 |
| `133` | Use input target; display state 7 | 0 |
| `134` | Use input target; display state 2 for player actions or 3 for pet actions | 0 |
| `135` | Use input target; display state 2 for player actions or 3 for pet actions | 0 |
| `136` | Use input target; display state 2 for player actions or 3 for pet actions | 0 |
| `137` | Use input target; display state 2 for player actions or 9 for pet actions | 0 |
| `138` | Use input target; display state 5 for player actions or 6 for pet actions | 0 |
| `139` | Use input target; display state 2 for player actions or 3 for pet actions | 0 |
| `140` | Use input target; display state 1 | 0 |
| `141` | Use input target; display state 7 | 0 |
| `142` | Use input target; display state 7 | 0 |
| `143` | Use input target; display state 8 | 0 |
| `144` | Use input target; display state 1 | 0 |
| `145` | Use input target; display state 1 | 0 |

### category

| Value | Meaning | Records |
|---|---|---|
| 0 | No magic category | 1 |
| 1 | White magic | 200 |
| 2 | Black magic | 201 |
| 3 | Summoning | 22 |
| 4 | Ninjutsu | 43 |
| 5 | Song | 113 |
| 6 | Blue magic | 256 |
| 7 | Geomancy | 60 |
| 8 | Trust | 128 |

The category names follow xi-tinkerer. The client uses category 5 for song-radius scaling,
category 7 for the separate area-radius display, and categories 1, 4, and 6 for special targeting rules.

### targetInfo

| Bit | Mask | Meaning | Records with bit set |
|---|---|---|---|
| 0 | `0x1` | Self | 512 |
| 1 | `0x2` | Charmed entities | 8 |
| 2 | `0x4` | Party member | 97 |
| 3 | `0x8` | Alliance member | 36 |
| 4 | `0x10` | Player characters and other friendly, targetable entities | 36 |
| 5 | `0x20` | Enemy | 520 |
| 6 | `0x40` | Allow non-monster NPCs without excluding fellows or alter egos | 0 |
| 7 | `0x80` | Allow non-monster NPCs except fellows and alter egos | 6 |
| 8–15 | `0xFF00` | No separate behavior uses these bits. All are clear in the installed files. | 0 |

For example, `5 = 0x1 + 0x4`: self or party member.

Before casting, the client can expand mask 1 to mask 5 for category 5 with status 409, or category 7 with status 584 and requirement bit 5 clear.

### requirements

| Bit | Mask | Meaning | Records with bit set |
|---|---|---|---|
| 0 | `0x1` | Accession can double white-magic MP cost while Light Arts or Addendum: White is active. | 74 |
| 1 | `0x2` | Manifestation can double black-magic MP cost while Dark Arts or Addendum: Black is active. | 27 |
| 2 | `0x4` | Scholar requires status 401 or 416 for white magic, or 402 or 416 for black magic. | 29 |
| 3 | `0x8` | Scholar requires status 377; the normal spell list requires Scholar as main job. | 2 |
| 4 | `0x10` | Main-job check requires Monstrosity job 23 or status 79. | 1 |
| 5 | `0x20` | Requires Geomancer main job; enables the separate area-radius display for category 7. | 30 |
| 6 | `0x40` | Going by the values, marks the `-ra` elemental spells, such as Fira and Thundara II. | 18 |
| 7 | `0x80` | Going by the values, marks Death and Full Cure. It does not add a client-side requirement. | 2 |

For example, `6 = 0x2 + 0x4`: the requirements of each set bit apply together.

### areaFlags

This word mixes independent flags with three packed codes. Within each code, add the listed contributions; do not treat its bits as independent spell properties.

| Bit | Mask | Meaning | Records with bit set |
|---|---|---|---|
| 0 | `0x1` | Contributes 1 to the low three-bit code; any nonzero code prevents Convergence from removing the area for blue magic | 553 |
| 1 | `0x2` | Contributes 2 to the low three-bit code; any nonzero code prevents Convergence from removing the area for blue magic | 26 |
| 2 | `0x4` | Contributes 4 to the low three-bit code; any nonzero code prevents Convergence from removing the area for blue magic | 0 |
| 3 | `0x8` | Contributes 1 to the four-bit code in bits 3–6; codes 0–7 permit Convergence to remove the area when bits 0–2 are zero | 0 |
| 4 | `0x10` | Contributes 2 to the four-bit code in bits 3–6; codes 0–7 permit Convergence to remove the area when bits 0–2 are zero | 0 |
| 5 | `0x20` | Contributes 4 to the four-bit code in bits 3–6; codes 0–7 permit Convergence to remove the area when bits 0–2 are zero | 0 |
| 6 | `0x40` | Contributes 8 to the four-bit code in bits 3–6; codes 0–7 permit Convergence to remove the area when bits 0–2 are zero | 0 |
| 7 | `0x80` | Contributes 1 to the code in bits 7–22; code 4 enables the white-magic area override | 478 |
| 8 | `0x100` | Contributes 2 to the code in bits 7–22; code 4 enables the white-magic area override | 351 |
| 9 | `0x200` | Contributes 4 to the code in bits 7–22; code 4 enables the white-magic area override | 236 |
| 10 | `0x400` | Contributes 8 to the code in bits 7–22; code 4 enables the white-magic area override | 129 |
| 11 | `0x800` | Contributes 16 to the code in bits 7–22; code 4 enables the white-magic area override | 261 |
| 12 | `0x1000` | Contributes 32 to the code in bits 7–22; code 4 enables the white-magic area override | 0 |
| 13 | `0x2000` | Contributes 64 to the code in bits 7–22; code 4 enables the white-magic area override | 0 |
| 14 | `0x4000` | Contributes 128 to the code in bits 7–22; code 4 enables the white-magic area override | 0 |
| 15 | `0x8000` | Contributes 256 to the code in bits 7–22; code 4 enables the white-magic area override | 0 |
| 16 | `0x10000` | Contributes 512 to the code in bits 7–22; code 4 enables the white-magic area override | 0 |
| 17 | `0x20000` | Contributes 1024 to the code in bits 7–22; code 4 enables the white-magic area override | 0 |
| 18 | `0x40000` | Contributes 2048 to the code in bits 7–22; code 4 enables the white-magic area override | 0 |
| 19 | `0x80000` | Contributes 4096 to the code in bits 7–22; code 4 enables the white-magic area override | 0 |
| 20 | `0x100000` | Contributes 8192 to the code in bits 7–22; code 4 enables the white-magic area override | 0 |
| 21 | `0x200000` | Contributes 16384 to the code in bits 7–22; code 4 enables the white-magic area override | 0 |
| 22 | `0x400000` | Contributes 32768 to the code in bits 7–22; code 4 enables the white-magic area override | 0 |
| 23 | `0x800000` | Accession changes the display to an area around the target with radius index 8 | 74 |
| 24 | `0x1000000` | Manifestation changes the display to an area around the target with radius index 8 | 27 |
| 25 | `0x2000000` | Going by the values, marks spells granted by Addendum: White or Addendum: Black. | 29 |
| 26 | `0x4000000` | Going by the values, marks Embrava and Kaustra. It does not change the targeting display. | 2 |
| 27 | `0x8000000` | Going by the values, marks Meteor. | 1 |
| 28 | `0x10000000` | Going by the values, marks the 30 Geo- spells. | 30 |
| 29 | `0x20000000` | With status 519, reduce area-radius index by 4, with minimum 1 | 18 |
| 30 | `0x40000000` | Going by the values, marks Death and Full Cure. It does not change the targeting display. | 2 |
| 31 | `0x80000000` | No separate behavior uses these bits. All are clear in the installed files. | 0 |

For example, stored word `0x02800201 = 0x02000000 + 0x00800000 + 0x200 + 0x1`: the Addendum and Accession flags, code 4 in bits 7–22, and low code 1. The white-magic override applies with Divine Seal and learned ability 1093, or an equipped mode-1 item. It selects area mode 1 and radius index 8.

For category 7, the radius threshold table is `0, 1, 3, 4, 5, 6, 7, 8, 10, 12, 14, 16, 20, 25, 30, 255`. The client selects the last entry at most `3 * chargeThresholdBase + 3`, or `9 * chargeThresholdBase + 3` under status 508, using index 0 when none qualifies. That index replaces `areaRange`.

**Bits 0–2 code**

| Value | Meaning | Records |
|---|---|---|
| `0` | Permit Convergence to remove the blue-magic area when the bits 3–6 code is at most 7 | 445 |
| `1` | Keep the blue-magic area under Convergence | 553 |
| `2` | Keep the blue-magic area under Convergence | 26 |
| `3` | Keep the blue-magic area under Convergence | 0 |
| `4` | Keep the blue-magic area under Convergence | 0 |
| `5` | Keep the blue-magic area under Convergence | 0 |
| `6` | Keep the blue-magic area under Convergence | 0 |
| `7` | Keep the blue-magic area under Convergence | 0 |

**Bits 3–6 code**

| Value | Meaning | Records |
|---|---|---|
| `0` | Permit Convergence to remove the blue-magic area when bits 0–2 are zero | 1,024 |
| `1` | Permit Convergence to remove the blue-magic area when bits 0–2 are zero | 0 |
| `2` | Permit Convergence to remove the blue-magic area when bits 0–2 are zero | 0 |
| `3` | Permit Convergence to remove the blue-magic area when bits 0–2 are zero | 0 |
| `4` | Permit Convergence to remove the blue-magic area when bits 0–2 are zero | 0 |
| `5` | Permit Convergence to remove the blue-magic area when bits 0–2 are zero | 0 |
| `6` | Permit Convergence to remove the blue-magic area when bits 0–2 are zero | 0 |
| `7` | Permit Convergence to remove the blue-magic area when bits 0–2 are zero | 0 |
| `8` | Keep the blue-magic area under Convergence | 0 |
| `9` | Keep the blue-magic area under Convergence | 0 |
| `10` | Keep the blue-magic area under Convergence | 0 |
| `11` | Keep the blue-magic area under Convergence | 0 |
| `12` | Keep the blue-magic area under Convergence | 0 |
| `13` | Keep the blue-magic area under Convergence | 0 |
| `14` | Keep the blue-magic area under Convergence | 0 |
| `15` | Keep the blue-magic area under Convergence | 0 |

**Bits 7–22 code**

| Value | Meaning | Records |
|---|---|---|
| `0` | No effect in the white-magic area override | 257 |
| `1` | No effect in the white-magic area override | 151 |
| `2` | No effect in the white-magic area override | 15 |
| `3` | No effect in the white-magic area override | 190 |
| `4` | Enable the white-magic area override | 7 |
| `6` | No effect in the white-magic area override | 79 |
| `7` | No effect in the white-magic area override | 32 |
| `8` | No effect in the white-magic area override | 3 |
| `9` | No effect in the white-magic area override | 3 |
| `11` | No effect in the white-magic area override | 6 |
| `12` | No effect in the white-magic area override | 13 |
| `13` | No effect in the white-magic area override | 4 |
| `14` | No effect in the white-magic area override | 1 |
| `15` | No effect in the white-magic area override | 2 |
| `16` | No effect in the white-magic area override | 150 |
| `17` | No effect in the white-magic area override | 8 |
| `18` | No effect in the white-magic area override | 4 |
| `19` | No effect in the white-magic area override | 1 |
| `20` | No effect in the white-magic area override | 1 |
| `28` | No effect in the white-magic area override | 16 |
| `29` | No effect in the white-magic area override | 60 |
| `31` | No effect in the white-magic area override | 21 |

### jobPointMask

| Bit | Mask | Meaning | Records with bit set |
|---|---|---|---|
| 1 | `0x2` | Require spent job points for Warrior instead of its job level | 0 |
| 2 | `0x4` | Require spent job points for Monk instead of its job level | 0 |
| 3 | `0x8` | Require spent job points for White Mage instead of its job level | 2 |
| 4 | `0x10` | Require spent job points for Black Mage instead of its job level | 8 |
| 5 | `0x20` | Require spent job points for Red Mage instead of its job level | 11 |
| 6 | `0x40` | Require spent job points for Thief instead of its job level | 0 |
| 7 | `0x80` | Require spent job points for Paladin instead of its job level | 1 |
| 8 | `0x100` | Require spent job points for Dark Knight instead of its job level | 2 |
| 9 | `0x200` | Require spent job points for Beastmaster instead of its job level | 0 |
| 10 | `0x400` | Require spent job points for Bard instead of its job level | 8 |
| 11 | `0x800` | Require spent job points for Ranger instead of its job level | 0 |
| 12 | `0x1000` | Require spent job points for Samurai instead of its job level | 0 |
| 13 | `0x2000` | Require spent job points for Ninja instead of its job level | 1 |
| 14 | `0x4000` | Require spent job points for Dragoon instead of its job level | 0 |
| 15 | `0x8000` | Require spent job points for Summoner instead of its job level | 0 |
| 16 | `0x10000` | Require spent job points for Blue Mage instead of its job level | 0 |
| 17 | `0x20000` | Require spent job points for Corsair instead of its job level | 0 |
| 18 | `0x40000` | Require spent job points for Puppetmaster instead of its job level | 0 |
| 19 | `0x80000` | Require spent job points for Dancer instead of its job level | 0 |
| 20 | `0x100000` | Require spent job points for Scholar instead of its job level | 16 |
| 21 | `0x200000` | Require spent job points for Geomancer instead of its job level | 13 |
| 22 | `0x400000` | Require spent job points for Rune Fencer instead of its job level | 1 |
| 23 | `0x800000` | Require spent job points for Monstrosity instead of its job level | 0 |
| 0 | `0x1` | Require spent job points for unused job slot 0; never set in the files | 0 |
| 24–31 | `0xFF000000` | No separate behavior uses these bits. All are clear in the installed files. | 0 |

For example, `8 = 0x8` selects White Mage (job 3).

When the main job bit is set, availability requires level 99 or higher and enough spent job points.
Otherwise either the main or support job level can satisfy its `useLevel` word.
Of the 24,576 requirement words, 20,299 are 65535, marking unavailable job/spell pairs.
The 24 words cover job ids 0 through 23, including unused job id 0.

| Job id | Job |
|---|---|
| 0 | Unused |
| 1 | Warrior |
| 2 | Monk |
| 3 | White Mage |
| 4 | Black Mage |
| 5 | Red Mage |
| 6 | Thief |
| 7 | Paladin |
| 8 | Dark Knight |
| 9 | Beastmaster |
| 10 | Bard |
| 11 | Ranger |
| 12 | Samurai |
| 13 | Ninja |
| 14 | Dragoon |
| 15 | Summoner |
| 16 | Blue Mage |
| 17 | Corsair |
| 18 | Puppetmaster |
| 19 | Dancer |
| 20 | Scholar |
| 21 | Geomancer |
| 22 | Rune Fencer |
| 23 | Monstrosity |

### Icons

The client selects `preferredIconId` when its display setting permits and the word is not 65535.
Otherwise it selects `fallbackIconId`. Selected values at least 1000 use icon type 6 and subtract 1000.

### ShortSpellRecord

An older copy of the same table, with English names in it. Its fields mean the same as in `SpellRecord`, but the numbers are out of date: for example, MP costs, levels and the list order differ for many spells.

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| `+0x00` | `spellId` | `uint16_t` | Spell number; equals the record index. | 0 to 767 |
| `+0x02` | `category` | `uint16_t` | Magic menu category. | Values below. |
| `+0x04` | `element` | `uint16_t` | Element, as above. | Element meanings and separate short-table counts below. |
| `+0x06` | `targetInfo` | `uint16_t` | Who the spell can target, as above. | Bit flags: each number is the sum of the masks of the bits that are on. See targetInfo bits below. |
| `+0x08` | `skill` | `uint16_t` | Going by the values, 1 marks blue-magic records; other numbers follow the long table. | Skill meanings and separate short-table counts below. |
| `+0x0A` | `magicPointCost` | `uint16_t` | MP cost. | 0 to 674; 158 different values |
| `+0x0C` | `castTime` | `uint8_t` | Casting time, in the same unit as above. | 0 to 80; 54 different values |
| `+0x0D` | `recastTime` | `uint8_t` | Recast time in quarter seconds. | 0 to 240; 101 different values |
| `+0x0E` | `useLevel` | `uint8_t[24]` | Level at which each job learns the spell, by job number; 255 = never. | 1 to 255; 76 different values |
| `+0x26` | `sortIndex` | `uint16_t` | Order in the spell list. | 0 to 611; 612 different values |
| `+0x28` | `fallbackIconId` | `uint8_t` | Icon number. | 0 to 64; 56 different values |
| `+0x29` | `nameBytes` | `uint8_t[22]` | English name, ending in a zero byte. | 601 different names, up to 18 bytes |
| `+0x3F` | `endMarker` | `uint8_t` | End marker. | Always 255 |

**category**

| Value | Meaning | Records |
|---|---|---:|
| 0 | None | 1 |
| 1 | White magic | 147 |
| 2 | Black magic | 152 |
| 3 | Summoning | 32 |
| 4 | Ninjutsu | 36 |
| 5 | Song | 144 |
| 6 | Blue magic | 256 |

**ShortSpellRecord.fallbackIconId**

Indices select shapes in menu image set 5, described by [image sets](Chunk_31.md). The examples identify records that use each shape.

| Value | Meaning | Records |
|---|---|---|
| `0` | Image-set 5 shape; used by Barblizzard | 166 |
| `1` | Image-set 5 shape; used by Paralyze | 9 |
| `2` | Image-set 5 shape; used by Blink | 15 |
| `3` | Image-set 5 shape; used by Stoneskin | 7 |
| `4` | Image-set 5 shape; used by Barwater | 6 |
| `5` | Image-set 5 shape; used by Aquaveil | 9 |
| `6` | Image-set 5 shape; used by Cure | 88 |
| `8` | Image-set 5 shape; used by Fire | 16 |
| `9` | Image-set 5 shape; used by Blizzard | 15 |
| `10` | Image-set 5 shape; used by Aero | 16 |
| `11` | Image-set 5 shape; used by Stone | 15 |
| `12` | Image-set 5 shape; used by Thunder | 15 |
| `13` | Image-set 5 shape; used by Water | 23 |
| `14` | Image-set 5 shape; used by (magic 244) | 1 |
| `15` | Image-set 5 shape; used by Meteor | 43 |
| `16` | Image-set 5 shape; used by Fire Spirit | 18 |
| `17` | Image-set 5 shape; used by Ice Spirit | 3 |
| `18` | Image-set 5 shape; used by Air Spirit | 3 |
| `19` | Image-set 5 shape; used by Earth Spirit | 3 |
| `20` | Image-set 5 shape; used by Thunder Spirit | 3 |
| `21` | Image-set 5 shape; used by Water Spirit | 3 |
| `22` | Image-set 5 shape; used by Light Spirit | 3 |
| `23` | Image-set 5 shape; used by Dark Spirit | 4 |
| `24` | Image-set 5 shape; used by Katon: Ichi | 16 |
| `25` | Image-set 5 shape; used by Hyoton: Ichi | 7 |
| `26` | Image-set 5 shape; used by Huton: Ichi | 10 |
| `27` | Image-set 5 shape; used by Doton: Ichi | 7 |
| `28` | Image-set 5 shape; used by Raiton: Ichi | 4 |
| `29` | Image-set 5 shape; used by Suiton: Ichi | 7 |
| `30` | Image-set 5 shape; used by (magic 484) | 1 |
| `31` | Image-set 5 shape; used by Kurayami: Ichi | 4 |
| `32` | Image-set 5 shape; used by Valor Minuet | 13 |
| `33` | Image-set 5 shape; used by Scop's Operetta | 10 |
| `34` | Image-set 5 shape; used by Sheepfoe Mambo | 11 |
| `35` | Image-set 5 shape; used by Knight's Minne | 14 |
| `36` | Image-set 5 shape; used by Sword Madrigal | 13 |
| `37` | Image-set 5 shape; used by Devotee Serenade | 7 |
| `38` | Image-set 5 shape; used by Foe Requiem | 48 |
| `39` | Image-set 5 shape; used by Light Carol | 4 |
| `40` | Image-set 5 shape; used by (magic 494) | 1 |
| `41` | Image-set 5 shape; used by (magic 495) | 1 |
| `42` | Image-set 5 shape; used by (magic 496) | 1 |
| `43` | Image-set 5 shape; used by (magic 497) | 1 |
| `44` | Image-set 5 shape; used by (magic 498) | 1 |
| `45` | Image-set 5 shape; used by (magic 499) | 1 |
| `46` | Image-set 5 shape; used by (magic 500) | 1 |
| `47` | Image-set 5 shape; used by (magic 501) | 1 |
| `56` | Image-set 5 shape; used by Self-Destruct | 8 |
| `57` | Image-set 5 shape; used by Ice Break | 6 |
| `58` | Image-set 5 shape; used by Refueling | 12 |
| `59` | Image-set 5 shape; used by Metallic Body | 8 |
| `60` | Image-set 5 shape; used by Blitzstrahl | 4 |
| `61` | Image-set 5 shape; used by Venom Shell | 6 |
| `62` | Image-set 5 shape; used by Pollen | 12 |
| `63` | Image-set 5 shape; used by MP Drainkiss | 11 |
| `64` | Image-set 5 shape; used by Screwdriver | 33 |

**ShortSpellRecord.element**

| Value | Meaning | Records |
|---|---|---|
| `0` | Fire | 278 |
| `1` | Ice | 29 |
| `2` | Wind | 43 |
| `3` | Earth | 32 |
| `4` | Lightning | 24 |
| `5` | Water | 35 |
| `6` | Light | 283 |
| `7` | Dark | 43 |
| `15` | No element | 1 |

**ShortSpellRecord.skill**

| Value | Meaning | Records |
|---|---|---|
| `1` | Going by the values, blue magic | 256 |
| `32` | Divine magic | 25 |
| `33` | Healing magic | 24 |
| `34` | Enhancing magic | 98 |
| `35` | Enfeebling magic | 50 |
| `36` | Elemental magic | 80 |
| `37` | Dark magic | 23 |
| `38` | Summoning magic | 32 |
| `39` | Ninjutsu | 36 |
| `40` | Singing | 144 |

**ShortSpellRecord.targetInfo**

| Bit | Mask | Meaning | Records with bit set |
|---|---|---|---|
| 0 | `0x1` | Self | 295 |
| 1 | `0x2` | Charmed entities | 7 |
| 2 | `0x4` | Party member | 65 |
| 3 | `0x8` | Alliance member | 30 |
| 4 | `0x10` | Player characters and other friendly, targetable entities | 30 |
| 5 | `0x20` | Enemy | 480 |
| 6 | `0x40` | Allow non-monster NPCs without excluding fellows or alter egos | 0 |
| 7 | `0x80` | Allow non-monster NPCs except fellows and alter egos | 5 |
| 8–15 | `0xFF00` | No separate behavior uses these bits. All are clear in the installed files. | 0 |

For example, `5 = 0x1 + 0x4`: self or party member.

## Reading it

1. Walk the resource container and select type `0x49`.
2. Select stride 100 for a 102,400-byte payload or stride 64 for a 49,152-byte payload.
3. Decode each record with the rotation below. In the long records bytes 2, 11 and 12 are not rotated. In the short records every byte is.
4. Read little-endian fields from the decoded record.

Run from the install directory.

```python
from pathlib import Path
from struct import unpack_from

def decode(row):
    row = bytearray(row)
    score = row[2].bit_count() - row[11].bit_count() + row[12].bit_count()
    shift = (1, 7, 2, 6, 3)[abs(score) % 5]
    for i, value in enumerate(row):
        if len(row) == 64 or i not in (2, 11, 12):
            row[i] = ((value << shift) | (value >> (8 - shift))) & 255
    return row

for path in ("ROM/118/114.DAT", "ROM/118/116.DAT"):
    data = Path(path).read_bytes()
    pos = 0
    while pos < len(data):
        word = unpack_from("<I", data, pos + 4)[0]
        size = ((word >> 7) & 0x7FFFF) * 16
        assert 16 <= size <= len(data) - pos
        if (word & 127) == 0x49:
            payload = data[pos + 16:pos + size]
            stride = {102400: 100, 49152: 64}[len(payload)]
            rows = [decode(payload[i:i + stride])
                    for i in range(0, len(payload), stride)]
            assert all(unpack_from("<H", r)[0] == i
                       for i, r in enumerate(rows))
            print(path, len(rows), unpack_from("<H", rows[1])[0])
        pos += size
```

## Not known yet

File 83 is a legacy short-record table. Boot reads file 81 and decodes 1,024 100-byte spell records; current spell names come from localized text files. No current loading path for the short table is identified.
Going by the values, bit 6 marks the -ra elemental spells. Bit 7 marks Death and Full Cure. Neither adds a client-side requirement.

The bar lasts stored castTime divided by 3 seconds. A nominal quarter-second cast time reaches 75% of that bar. Action-completion messages can close it earlier.

## Client functions

| Address | What it does with this data |
|---|---|
| `0x10168890` | Selects the long table and decodes 1,024 records. |
| `0x1021FF80` | Rotates each record using selector bytes 2, 11, and 12. |
| `0x1022CA40` | Reads spell id and recast duration to update the timer. |
| `0x1022CAE0` | Reads cast duration for the cast bar. |
| `0x1022CB40` | Walks all 1,024 records and scans 24 requirement words. |
| `0x1022CEE0` | Checks level or spent job points using the job mask. |
| `0x1022CF60` | Reads the distance index. |
| `0x1022CFF0` | Reads category, area, cursor, requirement, and charge fields for targeting. |
| `0x1022D780` | Builds spell-list order from category and sortIndex. |
| `0x1022DAB0` | Filters the spell list by category and availability. |
| `0x1022DE80` | Returns the indexed spell record. |
| `0x1022DEB0` | Reads targetInfo before starting target selection. |
| `0x1022E570` | Selects preferred or fallback icon. |
| `0x10222450` | Resolves icon type and index. |
| `0x1022E640` | Checks MP cost and spell availability. |
| `0x1015A830` | Translates targetInfo bits to required and excluded target masks. |
| `0x10102520` | Expands a self-only target mask for selected status effects. |
| `0x10102330` | Applies job, level, requirement-flag, and job-point rules. |
| `0x10102290` | Converts status effects to the flags used by job checks. |
| `0x10102140` | Uses requirement bits 0 and 1 in MP-cost adjustments. |
| `0x10101F40` | Collects active status effects for MP-cost adjustments. |
| `0x1022EA80` | Resolves the cursor class to an input, self, or pet target. |
| `0x1008F5F0` | Uses display state to choose target-area highlights. |
| `0x1022EC20` | Converts cursor class and pet mode to display state. |
| `0x1022E9A0` | Converts target modes to single-target or area-display outputs. |
| `0x101E0DF0` | Reads spell icons while rebuilding blue-magic list rows. |
| `0x101E1420` | Reads blue-magic job requirement word. |
| `0x101E14F0` | Reads blue-magic job requirement word. |
| `0x101F6280` | Draws preferred or fallback spell icons in list cells. |
| `0x1022CCE0` | Matches a spell name and checks job availability. |
| `0x1022CDF0` | Matches a spell name and checks its learned bitmap bit. |
| `0x1022DDA0` | Filters spell list rows by category. |
| `0x1022E450` | Reads MP cost, category, and requirements for the selected spell details. |

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size (bytes) |
|---|---|---|
| 81 | `ROM/118/114.DAT` | 403344 |
| 83 | `ROM/118/116.DAT` | 98384 |
<!-- xidats:generated:end files -->

## Sources

- [xi-tinkerer](https://github.com/InoUno/xi-tinkerer) by InoUno (AGPL-3.0): spell category, area-mode, job, and target-mask names.
