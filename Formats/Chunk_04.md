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
| 0x00 | `opcodeIndices` | `int16_t[4]` | Zero-based indices into `definitions`, visited in order until the first zero. | 0 to 924, integer step; 924 distinct values; 0 ends the list (2,624 slots) |
| 0x08 | `displayFlags` | `uint32_t` | Controls an extra line before the numbered augment groups. | 0 in 900 rows; 1 in 124 rows |

| Bit | Mask | Meaning | Records with bit set |
|---|---|---|---:|
| 0 | `0x00000001` | Prepend item-help message 1312 when the first augment group exists | 124 |
| 1–31 | `0xFFFFFFFE` | Never set in the files | 0 |

### AugmentDefinition

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `storedPrefix` | `uint8_t[8]` | Stored, not used by the client. | 222 distinct eight-byte sequences; individual bytes 0 to 255; not text |
| 0x08 | `opcode` | `int16_t` | Selects an item-help attribute or an expansion rule. | 0 to 2076, integer step; 129 distinct values; rules directly below |
| 0x0A | `operand` | `int16_t` | Candidate mask, nested opcode, or item-help message ID, selected by `opcode`. | 0 to 4096, integer step; 97 distinct values; rules directly below |
| 0x0C | `rankValues` | `int16_t[32]` | Value for rank 0 through 31. A selected zero value emits item-help message 1023. | −25 to 500, integer step; 148 distinct values; units depend on the attribute |

The client accepts these opcode rules. Ordinary opcodes below 2048 select an item-help message with the rank value.
Opcode 353 multiplies that value by ten.

| Opcode | Meaning of `operand` and result |
|---|---|
| 2049 | Mask selecting messages 9, 10, 11, 12, 13, 14, 15, 16, 17 |
| 2050 | Mask selecting messages 2002–2008; separates selections with 1999 and appends 2000. Mask `0x7F` emits 2009 and 2000. |
| 2051 | Mask selecting messages 1–8 |
| 2052 | Mask selecting messages 18, 20, 24 |
| 2053 | Mask selecting messages 19, 21, 133, 362 |
| 2054 | Mask selecting messages 23, 134, 22, 25 |
| 2055 | Mask selecting messages 18, 20, 19, 133, 23 |
| 2056 | Mask selecting messages 24, 133, 362, 134, 25 |
| 2064–2075 | Emit message 128, 2044, 135, 2045, 2043, 2042, 128, 128, 128, 128, 128, or 128, respectively, with value 1. Expand again using `operand` as the opcode. |
| 2076 | Emit message `operand` with value 1, then message 47 with the rank value |
| 4096 | Emit messages 2009 and 2000 with the rank value; absent as a top-level opcode, present as a nested operand |
| Other opcodes at least 2048 | No effect |

The 180 definitions with opcodes 2049–2056 use the following operand bits.
Bit position chooses the corresponding message in that opcode's list.

| Bit | Mask | Meaning | Records with bit set |
|---|---|---|---:|
| 0 | `0x0001` | Select list entry 0 | 154 |
| 1 | `0x0002` | Select list entry 1 | 75 |
| 2 | `0x0004` | Select list entry 2 | 139 |
| 3 | `0x0008` | Select list entry 3 | 40 |
| 4 | `0x0010` | Select list entry 4 | 35 |
| 5 | `0x0020` | Select list entry 5 | 39 |
| 6 | `0x0040` | Select list entry 6 | 32 |
| 7 | `0x0080` | Select list entry 7 | 1 |
| 8–15 | `0xFF00` | Never set in the files | 0 |

Nested operands in the 54 definitions with opcodes 2064–2075:

| Value | Meaning | Records |
|---|---|---:|
| `9` | Expand opcode 9 | 2 |
| `19` | Expand opcode 19 | 1 |
| `29` | Expand opcode 29 | 1 |
| `41` | Expand opcode 41 | 10 |
| `47` | Expand opcode 47 | 3 |
| `53` | Expand opcode 53 | 1 |
| `100` | Expand opcode 100 | 18 |
| `133` | Expand opcode 133 | 1 |
| `143` | Expand opcode 143 | 2 |
| `1285` | Expand opcode 1285 | 1 |
| `1296` | Expand opcode 1296 | 1 |
| `1313` | Expand opcode 1313 | 1 |
| `1314` | Expand opcode 1314 | 2 |
| `4096` | Emit messages 2009 and 2000 | 10 |

For opcode 2076, the 61 operand message IDs are 697 through 757, each in one definition.

### MonstrosityTable

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `speciesAndVariants` | `uint16_t[512]` | Menu order of species and variants. Zero skips a slot; 1–255 are species IDs; 256–511 select variant ID `value - 256`. | 0 to 511, integer step; 161 distinct values; zero in 352 slots |

The client includes a species only when its unlocked level is nonzero, and a variant only when its availability bit is set.
An active category filter also removes entries outside that category.
The displayed name and help use text resource ID `value + 61440`.

### SkillTable

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `skillLevelTenths` | `uint16_t[256]` | Skill denominator in tenths. Index comes from the spell’s bard use-level field. | 0 to 14,550 tenths; 256 distinct values; 0 gives no positive denominator |

For an equipped mode-4 record and a category-5 spell, the client first divides this word by ten using integer division.
It compares the player's singing skill with that denominator, producing `clamp((skill * 256 / denominator) - 256, 0, 256)`.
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

- Meanings of the eight stored prefix bytes in an augment definition.
- Attribute names and units for every item-help message ID.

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
