# Plant model table (chunk type 0x5B)

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **Files** | 1 files under 1 file IDs, from 32922 to 32922 (see the [catalogue](../Catalog/README.md)) |
| **Size range** | 9056 to 9056 bytes |
| **Chunks** | 1 |
<!-- xidats:generated:end info -->

## What it is

This table selects the model shown for a growing Mog House plant.
The room loads it beside the [furniture properties](Chunk_59.md).
A row selects the plant kind; a column selects its growth step. The model numbers use the same resource mapping as [furniture](Chunk_59.md#modelnumber).

## Layout

All integers are little-endian. Offsets start at the payload, after the shared 16-byte
[resource header](../Basics/ResourceContainer.md).

```cpp
#include <stdint.h>
struct PlantModelHeader {
    uint32_t tableCount;         // +0x00
    uint32_t tableOffsets[8];    // +0x04; payload-relative byte offsets
};
struct PlantModelRow {
    uint32_t modelCount;         // +0x00 within row
    int32_t modelNumbers[12];    // +0x04 within row
};
struct PlantModelPadding {
    uint8_t padding[12];         // +0x1C4 within payload
};
```

The 36-byte header precedes eight 52-byte rows. Twelve zero bytes finish the 464-byte payload.

## Fields

Values cover one chunk in one file: one header, eight rows, and 96 model-number entries.

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| `+0x00` | `tableCount` | `uint32_t` | Number of row offsets. | 8 |
| `+0x04` | `tableOffsets` | `uint32_t[8]` | Byte offsets from payload start to each row. | 36, 88, 140, 192, 244, 296, 348, 400; each occurs once; step 52 bytes |

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| `+0x00` | `modelCount` | `uint32_t` | Number of model entries in the row. | 12 in each of the eight rows |
| `+0x04` | `modelNumbers` | `int32_t[12]` | Model number for each growth step; 999 means no plant model. | Values below |

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| `+0x1C4` | `padding` | `uint8_t[12]` | Padding | always 0 |

| Value | Meaning | Records |
|---|---|---|
| 156 | Plant model; resource 33083 | 3 |
| 157 | Plant model; resource 33084 | 4 |
| 158 | Plant model; resource 33085 | 1 |
| 159 | Plant model; resource 33086 | 1 |
| 160 | Plant model; resource 33087 | 1 |
| 161 | Plant model; resource 33088 | 3 |
| 162 | Plant model; resource 33089 | 4 |
| 163 | Plant model; resource 33090 | 1 |
| 164 | Plant model; resource 33091 | 1 |
| 165 | Plant model; resource 33092 | 1 |
| 166 | Plant model; resource 33093 | 3 |
| 167 | Plant model; resource 33094 | 4 |
| 168 | Plant model; resource 33095 | 1 |
| 169 | Plant model; resource 33096 | 1 |
| 170 | Plant model; resource 33097 | 1 |
| 171 | Plant model; resource 33098 | 3 |
| 172 | Plant model; resource 33099 | 4 |
| 173 | Plant model; resource 33100 | 1 |
| 174 | Plant model; resource 33101 | 1 |
| 175 | Plant model; resource 33102 | 1 |
| 226 | Plant model; resource 33153 | 3 |
| 227 | Plant model; resource 33154 | 4 |
| 228 | Plant model; resource 33155 | 1 |
| 229 | Plant model; resource 33156 | 1 |
| 230 | Plant model; resource 33157 | 1 |
| 231 | Plant model; resource 33158 | 3 |
| 232 | Plant model; resource 33159 | 4 |
| 233 | Plant model; resource 33160 | 1 |
| 234 | Plant model; resource 33161 | 1 |
| 235 | Plant model; resource 33162 | 1 |
| 236 | Plant model; resource 33163 | 3 |
| 237 | Plant model; resource 33164 | 4 |
| 238 | Plant model; resource 33165 | 1 |
| 239 | Plant model; resource 33166 | 1 |
| 240 | Plant model; resource 33167 | 1 |
| 241 | Plant model; resource 33168 | 3 |
| 242 | Plant model; resource 33169 | 4 |
| 243 | Plant model; resource 33170 | 1 |
| 244 | Plant model; resource 33171 | 1 |
| 245 | Plant model; resource 33172 | 1 |
| 999 | No plant model; skip model loading | 16 |

Each row starts immediately after the preceding row. Columns 0 and 1 contain 999 in all eight rows.
The client selects row `seedNumber - 1` and column `growthStep` from inventory attributes.
A negative row selects row 0. The shared resource mapping also accepts signed model numbers below 0 as `modelNumber + 32927`; none occur in this table. All model numbers other than 999 in this file are below 256,
so their resource id is `modelNumber + 32927`.

## Reading it

1. Select type `0x5B` in the resource container.
2. Read `tableCount` and that many payload-relative row offsets.
3. At each offset, read `modelCount` and that many signed model numbers.
4. Treat the remaining twelve zero bytes as padding.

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
    if (word & 127) == 0x5B:
        payload = data[pos + 16:pos + size]
        count = unpack_from("<I", payload)[0]
        offsets = unpack_from("<" + str(count) + "I", payload, 4)
        for offset in offsets:
            n = unpack_from("<I", payload, offset)[0]
            print(unpack_from("<" + str(n) + "i", payload, offset + 4))
    pos += size
```

## Not known yet

Going by the values, rows 0–7 are fruit seeds, herb seeds, grain seeds, vegetable seeds, cactus stems, tree cuttings, tree saplings, and wildgrass seeds.
Going by the values, columns 0–11 are empty, planted, first sprouts, first sprouts continued, first feeding, second sprouts, second sprouts continued, second feeding, second sprouts continued again, third sprouts, mature, and wilted.

## Client functions

| Address | What it does with this data |
|---|---|
| `0x101D47E0` | Loads the room resource and retains its type-0x5B child. |
| `0x101D7580` | Resolves a row offset and reads the selected model number. |
| `0x101CF120` | Selects plant kind and growth step from inventory attributes; skips model 999. |
| `0x101CE4C0` | Converts the selected model number to a resource id. |

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size (bytes) |
|---|---|---|
| 32922 | `ROM/74/21.DAT` | 9056 |
<!-- xidats:generated:end files -->
