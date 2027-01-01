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
| `+0x04` | `element` | `uint16_t` | Going by the values, element of the spell. Not used by the client. | Values below. |
| `+0x06` | `targetInfo` | `uint16_t` | Target-selection mask. | Bits below. |
| `+0x08` | `skill` | `uint16_t` | Going by the values, magic skill the spell uses. Not used by the client. | Values below. |
| `+0x0A` | `magicPointCost` | `uint16_t` | Base MP cost. | 0 to 666 MP; 221 distinct values |
| `+0x0C` | `castTime` | `uint8_t` | Cast-bar timeout: stored value × 20 ticks = value / 3 seconds. | `0`, `2`, `3`, `4`, `5`, `6`, `7`, `8`, `9`, `10`, `11`, `12`, `13`, `14`, `15`, `16`, `18`, `19`, `20`, `21`, `22`, `23`, `24`, `26`, `28`, `30`, `32`, `34`, `35`, `40`, `42`, `48`, `52`, `56`, `60`, `64`, `72`, `80`; integer duration units |
| `+0x0D` | `recastTime` | `uint8_t` | Recast duration: stored value × 15 ticks = value / 4 seconds. | 0 to 240 integer duration units; 86 distinct values |
| `+0x0E` | `useLevel` | `uint16_t[24]` | Job requirement words indexed by job id; main job can use job points when its jobPointMask bit is set. | 1 to 65,535 level or job points; 65535 is unavailable; 102 distinct values |
| `+0x3E` | `sortIndex` | `uint16_t` | Order in the spell list. | 0 to 973; 952 distinct values |
| `+0x40` | `fallbackIconId` | `uint16_t` | Fallback icon resource index. | Values below. |
| `+0x42` | `preferredIconId` | `uint16_t` | Preferred icon; 65535 selects fallback. | 16 to 65,535; 372 distinct values |
| `+0x44` | `requirements` | `uint8_t` | Job and status requirements, MP-cost rules, and special area display. | Bits below. |
| `+0x45` | `range` | `uint8_t` | Index into the action distance table. | Values below. |
| `+0x46` | `areaRange` | `uint8_t` | Index for the area display radius. | Values below. |
| `+0x47` | `areaShapeType` | `uint8_t` | Targeting area mode. | Values below. |
| `+0x48` | `cursorTargetType` | `uint8_t` | Target-cursor classification. | Values below. |
| `+0x49` | `unusedInterior` | `uint8_t[3]` | Stored, not used by the client. | `0` |
| `+0x4C` | `areaFlags` | `uint32_t` | Packed area overrides and spell classifications. | Bits below. |
| `+0x50` | `unusedBodyHead` | `uint8_t[3]` | Stored, not used by the client. | 0 to 255; 185 distinct values |
| `+0x53` | `chargeThresholdBase` | `uint8_t` | Area-radius base for category 7; threshold limit is `3 * base + 3`, or `9 * base + 3` under status 508. | `0`, `1`, `2`, `3`, `4`, `5`, `6`, `7`, `8`, `9`, `10`, `11`, `12`, `13`, `14`, `15`, `16`, `17`, `18`, `19`, `20`, `22`, `25`, `31`, `34`, `42`, `43`, `44` |
| `+0x54` | `unusedBodyTail` | `uint8_t[8]` | Stored, not used by the client. | 0 to 255; 197 distinct values |
| `+0x5C` | `jobPointMask` | `uint32_t` | One bit per job id; select job-point requirement instead of job level. | Bits below. |
| `+0x60` | `unusedTail` | `uint8_t[3]` | Stored, not used by the client. | Always 0 |
| `+0x63` | `endMarker` | `uint8_t` | Stored record marker. | 255 in all 1,024 records |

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

| Value | Meaning | Records |
|---|---|---|
| 0 | Icon resource index | 78 |
| 1 | Icon resource index | 20 |
| 2 | Icon resource index | 30 |
| 3 | Icon resource index | 19 |
| 4 | Icon resource index | 16 |
| 5 | Icon resource index | 21 |
| 6 | Icon resource index | 124 |
| 7 | Icon resource index | 8 |
| 8 | Icon resource index | 22 |
| 9 | Icon resource index | 25 |
| 10 | Icon resource index | 22 |
| 11 | Icon resource index | 22 |
| 12 | Icon resource index | 22 |
| 13 | Icon resource index | 30 |
| 14 | Icon resource index | 4 |
| 15 | Icon resource index | 49 |
| 16 | Icon resource index | 2 |
| 17 | Icon resource index | 2 |
| 18 | Icon resource index | 3 |
| 19 | Icon resource index | 2 |
| 20 | Icon resource index | 2 |
| 21 | Icon resource index | 2 |
| 22 | Icon resource index | 132 |
| 23 | Icon resource index | 5 |
| 24 | Icon resource index | 12 |
| 25 | Icon resource index | 6 |
| 26 | Icon resource index | 9 |
| 27 | Icon resource index | 7 |
| 28 | Icon resource index | 3 |
| 29 | Icon resource index | 7 |
| 30 | Icon resource index | 3 |
| 31 | Icon resource index | 5 |
| 32 | Icon resource index | 15 |
| 33 | Icon resource index | 10 |
| 34 | Icon resource index | 11 |
| 35 | Icon resource index | 15 |
| 36 | Icon resource index | 13 |
| 37 | Icon resource index | 7 |
| 38 | Icon resource index | 38 |
| 39 | Icon resource index | 4 |
| 56 | Icon resource index | 16 |
| 57 | Icon resource index | 8 |
| 58 | Icon resource index | 26 |
| 59 | Icon resource index | 13 |
| 60 | Icon resource index | 9 |
| 61 | Icon resource index | 18 |
| 62 | Icon resource index | 24 |
| 63 | Icon resource index | 23 |
| 64 | Icon resource index | 60 |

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
| 0 | Single target | 699 |
| 1 | Area around target | 209 |
| 2 | Cone | 31 |
| 3 | Area around caster | 85 |

### cursorTargetType

| Value | Meaning | Records |
|---|---|---|
| 0 | Use input target; display state checks target compatibility | 8 |
| 1 | Force self target | 283 |
| 2 | Default to self | 122 |
| 3 | Default to self | 10 |
| 4 | Default to self; display state 7 | 0 |
| 5 | Default to self; display state 7 | 99 |
| 6 | Use input target; display state 2 for player actions or 3 for pet actions | 56 |
| 7 | Default to self; prefer input target | 5 |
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
| 0 | `0x1` | Self. | 512 |
| 1 | `0x2` | Player. | 8 |
| 2 | `0x4` | Party member. | 97 |
| 3 | `0x8` | Alliance member. | 36 |
| 4 | `0x10` | NPC. | 36 |
| 5 | `0x20` | Enemy. | 520 |
| 6 | `0x40` | Adds required-target flag 2 without excluding target flags. | 0 |
| 7 | `0x80` | Dead target. | 6 |
| 8–15 | `0xFF00` | Never set in the files; no effect in the target-mask translation | 0 |

The client accepts bit 6 even though no installed spell uses it. Bit 7 adds required-target flag 2 and excludes flags `0x1800`.
Target names follow xi-tinkerer. Before casting, the client can expand mask 1 to mask 5
for category 5 with status 409, or category 7 with status 584 and requirement bit 5 clear.

### requirements

| Bit | Mask | Meaning | Records with bit set |
|---|---|---|---|
| 0 | `0x1` | Accession can double white-magic MP cost while Light Arts or Addendum: White is active. | 74 |
| 1 | `0x2` | Manifestation can double black-magic MP cost while Dark Arts or Addendum: Black is active. | 27 |
| 2 | `0x4` | Scholar requires status 401 or 416 for white magic, or 402 or 416 for black magic. | 29 |
| 3 | `0x8` | Scholar requires status 377; the normal spell list requires Scholar as main job. | 2 |
| 4 | `0x10` | Main-job check requires Monstrosity job 23 or status 79. | 1 |
| 5 | `0x20` | Requires Geomancer main job; enables the separate area-radius display for category 7. | 30 |
| 6 | `0x40` | Area elemental spells of the `-ra` family, such as Fira and Thundara II | 18 |
| 7 | `0x80` | Only Death and spell 893 | 2 |

### areaFlags

| Bit | Mask | Meaning | Records with bit set |
|---|---|---|---|
| 0 | `0x1` | Unknown; on about half of all spells, from Cure to blue magic | 553 |
| 1 | `0x2` | Unknown; blue magic such as Cocoon, Metallic Body and Pollen, plus a few unused records | 26 |
| 7 | `0x80` | Part of the number in mask `0x7FFF80`; meaning unknown | 478 |
| 8 | `0x100` | Part of the number in mask `0x7FFF80`; meaning unknown | 351 |
| 9 | `0x200` | Part of the number in mask `0x7FFF80`; meaning unknown | 236 |
| 10 | `0x400` | Part of the number in mask `0x7FFF80`; meaning unknown | 129 |
| 11 | `0x800` | Part of the number in mask `0x7FFF80`; meaning unknown | 261 |
| 23 | `0x800000` | Status 366 changes targeting to area mode 1 and range index 8. | 74 |
| 24 | `0x1000000` | Status 367 changes targeting to area mode 1 and range index 8. | 27 |
| 25 | `0x2000000` | Spell that Addendum: White or Addendum: Black gives a Scholar, such as Paralyna, Raise II, Fire V and Break | 29 |
| 26 | `0x4000000` | Unknown; only spells 478 and 502 | 2 |
| 27 | `0x8000000` | Only Meteor | 1 |
| 28 | `0x10000000` | Geomancy spell placed in the world: the 30 `Geo-` spells | 30 |
| 29 | `0x20000000` | Status 519 reduces the area range index by 4, with a minimum of 1. | 18 |
| 30 | `0x40000000` | Only Death and spell 893 | 2 |
| 2–6, 12–22, 31 | — | Never set in the files | 0 |

Bits 0–2 and 3–6 form groups used by status 355 for category-6 targeting.
Mask `0x7FFF80` is compared with `0x200` by category-1 targeting rules.

The radius threshold table is `0, 1, 3, 4, 5, 6, 7, 8, 10, 12, 14, 16, 20, 25, 30, 255`.
For category 7, the client selects the last entry at most the threshold limit, using index 0 when none qualifies.
The selected index replaces `areaRange`. Requirement bit 5 also enables the separate area-radius display.

### jobPointMask

| Bit | Mask | Meaning | Records with bit set |
|---|---|---|---|
| 3 | `0x8` | Require job points for job id 3. | 2 |
| 4 | `0x10` | Require job points for job id 4. | 8 |
| 5 | `0x20` | Require job points for job id 5. | 11 |
| 7 | `0x80` | Require job points for job id 7. | 1 |
| 8 | `0x100` | Require job points for job id 8. | 2 |
| 10 | `0x400` | Require job points for job id 10. | 8 |
| 13 | `0x2000` | Require job points for job id 13. | 1 |
| 20 | `0x100000` | Require job points for job id 20. | 16 |
| 21 | `0x200000` | Require job points for job id 21. | 13 |
| 22 | `0x400000` | Require job points for job id 22. | 1 |
| 0–2, 6, 9, 11–12, 14–19, 23–31 | — | Never set in the files | 0 |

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
| `+0x04` | `element` | `uint16_t` | Element, as above. | 0, 1, 2, 3, 4, 5, 6, 7, 15 |
| `+0x06` | `targetInfo` | `uint16_t` | Who the spell can target, as above. | 1, 5, 29, 32, 63, 157 |
| `+0x08` | `skill` | `uint16_t` | Going by the values, 1 marks blue-magic records; other numbers follow the long table. | 1, 32, 33, 34, 35, 36, 37, 38, 39, 40 |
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

- Which client path uses file 83 and its short records?
- What does the client do with requirement bits 6 and 7, and what do area-flag bits 0, 1 and 7 to 22 mean?
- How does the nominal casting time relate to the client bar timeout?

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
