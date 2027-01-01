# Furniture properties (chunk type 0x59)

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **Files** | 1 files under 1 file IDs, from 32922 to 32922 (see the [catalogue](../Catalog/README.md)) |
| **Size range** | 9056 to 9056 bytes |
| **Chunks** | 1 |
<!-- xidats:generated:end info -->

## What it is

This table describes Mog House furnishings: their models, footprints, height, and placement rules.
The client loads it when setting up the room. A footprint is the rectangle occupied by furniture on the room grid.
It shares file 32922 with the [plant models](Chunk_5B.md).

## Layout

All integers are little-endian. Offsets start at the payload, after the shared 16-byte
[resource header](../Basics/ResourceContainer.md).

```cpp
#include <stdint.h>
struct FurnitureProperty { // 8 bytes
    uint16_t placementFlags; // +0x00
    uint16_t modelNumber; // +0x02
    uint8_t x; // +0x04
    uint8_t z; // +0x05
    uint16_t height; // +0x06
};
```

The payload contains 1,024 consecutive records and no trailing bytes.

## Fields

Values cover 1,024 records in one chunk and one file.

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| `+0x00` | `placementFlags` | `uint16_t` | Placement and model-update flags. | Bit flags: each number is the sum of the masks of the bits that are on. See placementFlags bits below. |
| `+0x02` | `modelNumber` | `uint16_t` | Model number used by furniture resource lookup. | 0 to 511 and 3,584 to 4,095; one record per number |
| `+0x04` | `x` | `uint8_t` | Horizontal footprint along X before rotation. | `0`, `1`, `2`, `3`, `4`, `5`, `6`, `7`, `8`; grid cells |
| `+0x05` | `z` | `uint8_t` | Horizontal footprint along Z before rotation. | `0`, `1`, `2`, `3`, `4`, `5`, `6`, `8`; grid cells |
| `+0x06` | `height` | `uint16_t` | Support height; model collision height is height × 0.01. | 0 to 900 hundredths of a model coordinate unit; integer steps; 67 distinct values |

### placementFlags

| Bit | Mask | Meaning | Records with bit set |
|---|---|---|---|
| 0 | `0x1` | Can hang in a room placement slot. | 55 |
| 1 | `0x2` | Can support other furnishings. | 94 |
| 2 | `0x4` | Can stand on another furnishing. | 227 |
| 3 | `0x8` | Update the model from inventory attributes. | 10 |
| 4–15 | `0xFFF0` | No separate behavior uses these bits. All are clear in the installed files. | 0 |

For example, `12 = 0x4 + 0x8`: the rules for each set bit apply together.

### modelNumber

The client accepts these model-number ranges. The file contains 1,024 distinct numbers from 0 to 4,095.

| Model number | Resource id | Records |
|---|---|---|
| 0 to 255 | modelNumber + 32,927 | 256 |
| 256 to 511 | modelNumber + 51,183 | 256 |
| 512 to 3,583 | No resource (0) | 0 |
| 3,584 to 4,095 | modelNumber + 59,227 | 512 |
| 4,096 to 65,535 | Fallback resource 32,927 | 0 |

The constructor uses numbers 264 to 299 for skeleton furniture actors.
For ordinary furniture models it sets collision X/Z extents to `x × 0.6` and `z × 0.6`,
and collision height to `height × 0.01`.
Quarter-turn facing 1 or 3 exchanges the X and Z footprint extents.

## Reading it

1. Walk the resource chunks and select type `0x59`.
2. Read eight bytes per record; no byte transform applies.
3. For item numbers at least `0xE00`, subtract `0xC00` before indexing. Use other item numbers directly.

Run from the install directory.

```python
from pathlib import Path
from struct import unpack_from

data = Path("ROM/74/21.DAT").read_bytes()
pos = 0
while pos < len(data):
    word = unpack_from("<I", data, pos + 4)[0]
    size = ((word >> 7) & 0x7FFFF) * 16
    assert 16 <= size <= len(data) - pos
    if (word & 127) == 0x59:
        payload = data[pos + 16:pos + size]
        assert len(payload) % 8 == 0
        rows = [unpack_from("<HHBBH", payload, i)
                for i in range(0, len(payload), 8)]
        print(len(rows), rows[0])
    pos += size
```

## Not known yet

## Client functions

| Address | What it does with this data |
|---|---|
| `0x101D47E0` | Loads file 32922 and retains its type-0x59 resource. |
| `0x101D48A0` | Maps the furnishing item number to a record. |
| `0x101CEA70` | Reads model number, footprint, and height during construction. |
| `0x101D01B0` | Returns the X footprint after facing rotation. |
| `0x101D0200` | Returns the Z footprint after facing rotation. |
| `0x101D0290` | Returns support height. |
| `0x101D02A0` | Tests hanging flag bit 0. |
| `0x101D02B0` | Tests support flag bit 1. |
| `0x101D02C0` | Tests raised-placement flag bit 2. |
| `0x101D02D0` | Tests inventory-model flag bit 3. |
| `0x101CE4C0` | Maps model numbers to resource ids. |

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size (bytes) |
|---|---|---|
| 32922 | `ROM/74/21.DAT` | 9056 |
<!-- xidats:generated:end files -->
