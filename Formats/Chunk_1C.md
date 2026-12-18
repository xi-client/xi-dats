# `Chunk_1C`

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **PS2 Name** | `unknown` |
| **Files** | `355` files, ids `356..84631` (see [catalogue](../Catalog/ROM.md)) |
| **Reachability** | `fixed 0 / mapped 0 / never-used 0 / unknown 355 / seen-unexplained 0` |
| **Readers** | `0x10071270`<br>`0x10071E00`<br>`0x10176F60`<br>`0x10176FB0`<br>`0x10179430`<br>`0x1017AF80`<br>`0x1017AFE0`<br>`0x1017A6D0`<br>`0x1017C820`<br>`0x10167F50`<br>`0x101679A0`<br>`0x10178720` |
<!-- xidats:generated:end info -->

## Description

Type `0x1C` contains a zone scenery layer: named mesh placements, transforms,
render controls, and offsets to additional spatial and registry data. The 355
catalogue rows contain 355 selected chunks and 70,830 placements. Catalogue rows
can refer to the same physical DAT; the census counts each listed row.

Walk the ordinary resource chunk chain: each header is 16 bytes,
`type = wordAt4 & 0x7F`, and
`chunkBytes = ((wordAt4 >> 7) & 0x7FFFF) * 16`, including the header.
Select type `0x1C`. The resource-loading path is described in
[ResourceContainer](../Basics/ResourceContainer.md). `0x10071270` selects the
implementation, `0x10176F60` constructs it, and `0x10071E00` copies the chunk,
including its header. Payload offset `p` then lies at resource offset `0x30 + p`.
The post-load hook `0x10176FB0` invokes `0x10179430`, except for a chunk named
`fune`. The catalogue marks none of these files as seen loaded;
that does not show they are never loaded.

Version `0x1B` and later use two obfuscation passes: a keyed inversion of payload
spans, followed by XOR `0x55` on each placement name. Version `0x1A` skips both.
All values below describe bytes after those passes, except the clear first eight
payload bytes. See [Reading / Unpacking](#reading--unpacking).

## Layout

Integers are little endian and floats are IEEE 754 binary32. Offsets start at the
payload, immediately after the enclosing 16-byte chunk header. The first eight
bytes are clear. Decode before interpreting subsequent bytes.

| Layout parameter | Bytes / field |
|---|---|
| **header-size** | `32` |
| **record-size** | `100` |
| **record-count-field** | `placementCount` |

```cpp
struct ZoneModelHeader {
    uint8_t encodedEnd[3];          // +0x00, little-endian 24-bit value
    uint8_t version;                // +0x03
    uint8_t placementCount[3];      // +0x04, little-endian 24-bit value
    uint8_t keySelector;            // +0x07
    uint32_t auxiliaryDataOffset;   // +0x08
    uint8_t xExtentFactor1;         // +0x0C
    uint8_t zExtentFactor1;         // +0x0D
    uint8_t xExtentFactor2;         // +0x0E
    uint8_t zExtentFactor2;         // +0x0F
    uint32_t treeOffset;            // +0x10
    uint32_t groupOffset;           // +0x14
    uint32_t registryTableOffset;   // +0x18
    uint8_t layerTypeMinusOne;      // +0x1C
    uint8_t auxiliaryFlags;         // +0x1D
    uint8_t unusedHeaderTail[2];    // +0x1E
};
struct ZoneModelPlacement {
    char resourceName[16];          // +0x00
    float position[3];             // +0x10
    float rotation[3];             // +0x1C
    float scale[3];                // +0x28
    uint32_t copiedValueC0;         // +0x34, copied without interpretation
    float rangeToSquare;           // +0x38
    float rangeToMaximize;          // +0x3C
    float secondRangeToSquare;     // +0x40
    uint8_t copiedFlag09;           // +0x44
    uint8_t copiedFlag0a;           // +0x45
    uint8_t placementFlags;         // +0x46
    uint8_t copiedFlag0d;           // +0x47
    uint32_t dataOffset;            // +0x48
    uint32_t copiedValueDc;         // +0x4C
    uint32_t copiedValueC4;         // +0x50
    uint32_t copiedValueE4;         // +0x54
    uint32_t copiedValueE8;         // +0x58
    uint32_t copiedValueEc;         // +0x5C
    uint32_t copiedValueF0;         // +0x60
};
```

These declarations have no implicit gaps: the header is `0x20` bytes and a
placement is `0x64` bytes. Exactly `placementCount` records begin at payload
`+0x20`. Assemble all three count bytes; for example `F5 02 00` means 757.
The census proves `groupOffset = 32 + 100 * placementCount` in every chunk.
The placement array is followed by variable data, so its count cannot be inferred
by dividing the entire remaining payload by 100.

For version `0x15` and later, `0x10179430` reads a group count at
`payload + groupOffset`, stores it at context `+0x2C`, and points context `+0x30`
at the following bytes. It passes `payload + treeOffset` to `0x1017C820`, which
rebases the tree's indices and offsets. The branch below version `0x15` uses a
direct-pointer representation. Detailed nested group/tree layouts and earlier
placement layouts remain **unverified**; the declared layout covers both versions
present in the census (`0x1A` and `0x1B`).

## Fields

The generated Census gives the complete distributions over 355 headers and 70,830
placements. Its ranges describe this install and do not impose encoding limits.
Names beginning with `copied` describe the verified transfer into a runtime
record; their later gameplay meaning is **unverified**.

### encodedEnd

Three clear bytes interpreted as a 24-bit little-endian end offset by
`0x10179430` at `0x1017945D..0x10179476`. For version `0x1B` and later it bounds
the keyed pass starting at byte 8. There are 279 distinct stored triples; the most
common is `A8 B1 04` (33 headers). All 14 version-`0x1A` headers store
`4D 5A 42`; that version skips decoding, so those bytes are not an end offset.

### version

`0x10179430` reads this byte at `0x10179445` and branches on `0x1B` for decoding,
`0x12` for registry/versioned placement fields, and `0x15` for the tree/group
representation. Values are `0x1A` in 14 headers and `0x1B` in 341 headers.
Earlier formats are **unverified** beyond the documented branches.

### placementCount

The full unsigned 24-bit number of placements, read by `0x10179430` at
`0x10179532` with mask `0xFFFFFF`. It sizes the runtime placement allocation and
bounds the placement loop. There are 152 distinct count triples. The proven
`groupOffset` relation gives counts from 1 through 5,936, totaling 70,830.
Check `32 + 100 * count <= payloadBytes` before accessing records.

### keySelector

Clear byte used by `0x10179430` at `0x10179467..0x1017947F` to load the initial
key from executable address `0x10376FEF - keySelector`. It is used only on the
version-`0x1B` decoding path. Values span 0 through 245, with 133 distinct values;
126 is the most common (38 headers). The complete table appears below.

### auxiliaryDataOffset

Payload-relative offset, ranging from 20,376 through 945,584, always divisible
by 8. `0x10179430` adds the payload base to a nonzero offset at
`0x1017A304..0x1017A319`, stores the resulting pointer at context `+0x0C`, and
passes that context to `0x10167F50`. That reader relocates the referenced spatial
data. Its complete nested encoding is **unverified** here.

ffximain's zone notes describe this section as the collision grid, as the client
sees it after relocation (offsets turned into pointers):

- The grid is made of 4-unit cells and is centred on world (0, 0) in X and Z;
  the extent factors give its size.
- Each cell node starts with a header word: bits 0–10 are the number of pairs,
  `0x1000` marks a tail node, `0x2000` tells the client to skip the node's
  pairs, bits 14–22 are the cell's X and bits 23–31 its Z. Pairs of (object,
  triangle block) follow, then the link to the next node.
- An object holds a 4×4 matrix at `+0x00`, used as its world matrix, flags at
  `+0xA4` whose bit 0 flips the winding, and at `+0xBC` a sub-area tag compared
  with the current sub-area ID.
- A triangle block holds a vertex array at `+0x00`, a normal array at `+0x04`
  and a triangle array at `+0x08`, a signed 16-bit count at `+0x0C` and a signed
  16-bit skip flag at `+0x0E`.
- A triangle is 8 bytes: three vertex indexes and a normal index, masked with
  `0x7FFF`, `0x3FFF`, `0x3FFF` and `0x7FFF`.

How these structures are stored before relocation has not been measured.

### xExtentFactor1

First X extent factor. `0x10179430` zero-extends it into context `+0x10` at
`0x10179516`. `0x10167F50` multiplies it by `xExtentFactor2` to derive the X
extent and a grid dimension; `0x101679A0` uses the same product for grid indexing.
Values range from 2 through 50, with 19 distinct values. The client does not
separately identify which factor represents a count versus spacing.

### zExtentFactor1

First Z extent factor, zero-extended to context `+0x14` by `0x10179430` at
`0x1017951E`. `0x10167F50` multiplies it by `zExtentFactor2` to derive the other
extent and grid dimension; `0x101679A0` uses the product when forming grid
indices. Values range from 2 through 50, with 18 distinct values.

### xExtentFactor2

Second X extent factor. `0x10179430` copies it to context `+0x18` at
`0x10179524`; `0x10167F50` multiplies it by the factor at context `+0x10`.
It is 40 in 354 headers and 80 in one header. It equals `zExtentFactor2` in
every header.

### zExtentFactor2

Second Z extent factor. `0x10179430` copies it to context `+0x1C` at
`0x1017952C`; `0x10167F50` multiplies it by the factor at context `+0x14`.
It is 40 in 354 headers and 80 in one header.

### treeOffset

Payload-relative tree offset, ranging from 148 through 593,648, always divisible
by 4. For version `0x15` and later, `0x10179430` adds the payload base at
`0x1017A2A3`, stores the tree root in context `+0x38`, and passes it to
`0x1017C820` for relocation. The older branch sets the runtime tree pointer to
zero. The internal tree encoding is **unverified** here.

ffximain's zone notes give the node layout after relocation: 96 bytes holding
eight world-space corners (three floats each), then at `+0x60` a pointer to an
array of element pointers (nonzero only on a leaf), at `+0x64` the element
count, and at `+0x68` through `+0x74` four child pointers. In the file the
pointers are stored as element indexes and offsets, which `0x1017C820` turns
into pointers.

### groupOffset

Payload-relative offset immediately following the placements: the census proves
`groupOffset = 100 * placementCount + 32`. Values range from 132 through 593,632.
`0x10179430` reads it at `0x1017A289` and, for version `0x15` and later, reads a
32-bit group count there, uses the following bytes as group records, and records
whether the count is nonzero. The nested records are **unverified** here.

### registryTableOffset

Payload-relative offset to 256 entries of 76 bytes, ranging from 920 through
926,128 and always divisible by 8. For version `0x12` and later, `0x10179430`
adds the base to a nonzero offset at `0x10179541..0x10179557` and calls
`0x1017A6D0`. That reader skips zero first words, passes nonzero 32-bit keys to
`0x10178720`, stores the returned registry pointer at entry `+4`, and copies its
slot byte into a parallel array. `0x10178720` finds an equal or empty slot among
256 registry entries, increments its reference count and records the key. These
readers do not read the final 68 bytes of an entry; their meaning is **unverified**.

### layerTypeMinusOne

`0x10179430` reads this byte at `0x101794E8`, adds one, and stores the resulting
layer type at context `+0x00`. It is zero in all 355 headers, producing type 1.
`0x10167F50` compares that type with 1 before selecting a spatial table pointer.

ffximain's zone notes give two uses of the layer type. A layer of type 3 (a
stored byte of 2) rides the zone's animated path, built from the chunk tagged
`c000`: the draw folds the inverse of the path matrix into that layer's culling
matrix. The collision grid is filled only for a layer of type 1 (a stored byte
of 0); for any other type the grid reports no cells.

### auxiliaryFlags

Passed by `0x10179430` at `0x1017A31C` to `0x10167F50`. That reader extracts
bits 0, 2, 3 and 4 into four separate runtime controls. The byte is zero in all
355 headers. The later effects of those controls are **unverified**.

### unusedHeaderTail

Both bytes are zero in all 355 headers. The client never reads them in the
payload/placement readers checked here: `0x10179430`, `0x1017AF80`,
`0x1017AFE0`, `0x1017A6D0`, `0x1017C820` and `0x10167F50`. The enclosing chunk
copy `0x10071E00` preserves them along with the rest of the payload.

### resourceName

Sixteen bytes naming the placement's mesh resource. `0x10179430` XORs each byte
with `0x55` at version `0x1B` and later, then passes the name to `0x1017AF80`.
`0x1017AFE0` copies all 16 bytes, trims trailing bytes no greater than space when
finding the name suffix, and resolves low/medium/high variants. It also checks
the first character: `_` selects name flag 1 and `#` selects flag 2.
The census has 5,882 distinct names, all bytes in the printable range 32..122.
Names are space-padded and need not have a terminating zero; read exactly 16 bytes.

ffximain's zone notes describe the variant lookup. The client first looks the
name up as written, and a match fills all three level-of-detail slots (near,
medium and far). If the last non-blank character is `h`, `m` or `l`, it then
retries with that character replaced: by `m` (a match fills all three slots),
then by `h` (a match sets the near slot and fills any slot still empty), then by
`l` (a match sets the far slot and fills any slot still empty). The first
character also sets the alpha class: a name starting with `_` turns alpha
testing on, a name starting with `#` turns it off and uses clamp texture
addressing, and any other name has alpha testing off with wrap addressing.

### position

Three world-position floats. `0x10179430` copies the triple from placement
`+0x10` into runtime record `+0x1C`, uses it to build the translation transform,
and compares coordinates for a zone-specific branch. The census has 41,237
distinct triples with component values from -788.987 through 900. A precise
physical unit is **unverified**.

### rotation

Three rotation angles in radians. `0x10179430` copies them from placement `+0x1C`
to runtime `+0x28` and applies sine/cosine while composing rotation matrices.
There are 24,017 distinct triples, with component values from 0 through 6.283192;
10,780 triples are all zero.

### scale

Three dimensionless scale factors. `0x10179430` copies them from placement `+0x28`
to runtime `+0x34` and composes the scale matrix with the rotation and translation
matrices. There are 12,179 distinct triples, with component values from -1.8
through 7; `(1, 1, 1)` occurs 36,034 times. Negative components are retained.

When `scale.x × scale.z` is negative, the client flips the triangle winding for
this placement (ffximain zone notes).

### copiedValueC0

Four bytes copied unchanged by `0x10179430` at `0x1017A12F` to runtime `+0xC0`.
The census below treats them as unsigned bits because this read performs no
floating-point operation or numeric conversion. There are 349 distinct values
from 0 through 2,036,676,217; zero occurs 70,397 times. The later interpretation
is **unverified**.

ffximain's zone notes call this word a group key. Placements whose key has `_`
or `@` as its low byte are gathered into post-pass groups of identical keys,
drawn in the layer's post-pass; a group stores at most four members, and
further members are taken but not drawn by that path. A placement whose key is
nonzero and not `_` has its environment key (`copiedValueDc`) cleared.

### rangeToSquare

Float squared by `0x10179430` at `0x1017A138..0x1017A13F` into runtime `+0xC8`.
There are 16 distinct values, from 0 through 1,210; 10 occurs 61,518 times.
The runtime distance-test interpretation and physical unit are **unverified**.

ffximain's zone notes describe runtime `+0xC8` and `+0xCC` as the squared
distance thresholds the draw uses to pick a level of detail.

### rangeToMaximize

Float compared with `rangeToSquare` by `0x10179430` at `0x1017A147..0x1017A162`;
the greater value is squared into runtime `+0xCC`. There are 13 distinct values,
from 0 through 240; 100 occurs 64,794 times. The later use is **unverified**.

It is the second of the two squared level-of-detail thresholds (ffximain zone
notes; see `rangeToSquare`).

### secondRangeToSquare

Float squared by `0x10179430` at `0x1017A16A..0x1017A171` into runtime `+0xD0`.
There are 41 distinct values from 0 through 1,000. The most common is 1,000
(16,088 records); zero occurs 6,765 times. The later use is **unverified**.

ffximain's zone notes call it the placement's far limit, kept squared. When bit
0 of `placementFlags` is set, the draw multiplies it by the zone's draw-distance
scale.

### copiedFlag09

Byte copied by `0x10179430` at `0x1017A177` into runtime `+0x09`.
Values are 0 (67,475 records), 1 (3,320 records), and 101 (35 records).
The later interpretation is **unverified**; it is not restricted to Boolean data.

### copiedFlag0a

Byte copied by `0x10179430` at `0x1017A17D` into runtime `+0x0A`.
Values are 0 (22,842 records), 1 (2,836 records), and 2 (45,152 records).
The later interpretation is **unverified**.

### placementFlags

`0x10179430` reads this byte twice at `0x1017A18B` and `0x1017A194`. It copies
bit 0 to runtime `+0x0B` and bit 2 to runtime `+0x0F`; the other bits are ignored
on this path. Values are 0 (7,683 records), 1 (45,309 records), 2 (14,037 records),
3 (3,754 records), 5 (8 records), and 6 (39 records). In particular, input 2
clears both destinations, while input 6 sets only the bit-2 destination.

ffximain's zone notes give the meanings: bit 0 makes the far limit
(`secondRangeToSquare`) scale with the draw distance, and bit 2 defers the
placement, which is queued and drawn after the layer's main loop.

### copiedFlag0d

Byte copied by `0x10179430` at `0x1017A129` into runtime `+0x0D`.
It is 0 in 4,354 records and 1 in 66,476 records. The later interpretation is
**unverified**; there is no universal equality with `placementFlags`.

### dataOffset

Payload-relative offset. `0x10179430` reads it at `0x1017A1BC`, stores zero at
runtime `+0xD8` if it is zero, and otherwise stores `payload + dataOffset` there.
There are 22 distinct values from 0 through 77,648, all divisible by 4; zero
occurs 69,043 times. The pointed-to encoding is **unverified** here.

### copiedValueDc

Four bytes copied unchanged by `0x10179430` at `0x1017A1DA` to runtime `+0xDC`.
Values are 0 (53,007 records), 808,547,941 (17,395 records), 825,259,621
(387 records), and 1,818,391,923 (41 records). The later interpretation is
**unverified**.

ffximain's zone notes call it an environment key: four ASCII characters, so
`0x30317665` (808,547,941) is `ev10`. The other two values read `ev01` and
`subl`. The client creates one environment node per distinct nonzero key and
points each placement at the node with its key, or at the zone's root
environment when none matches; see [Chunk_2F](Chunk_2F.md#description).

### copiedValueC4

32-bit value copied unchanged by `0x10179430` at `0x1017A22A` to runtime `+0xC4`.
It is 0 in 70,827 records and 999 in three records. The later interpretation is
**unverified**.

ffximain's zone notes call it a sub-area tag, compared with the ID of the
sub-area the player is in. A later layer's collision is attached through the
placement whose tag matches the sub-area being loaded.

### copiedValueE4

32-bit value copied unchanged by `0x10179430` at `0x1017A1EC` to runtime `+0xE4`
when `version >= 0x12`; the older branch writes zero. There are 35 distinct
values from 0 through 35; zero occurs 57,188 times. The later interpretation
is **unverified**.

ffximain's zone notes describe `copiedValueE4` through `copiedValueF0` as the
placement's four light IDs, with 0 meaning none. Each ID indexes the layer's
light table at `registryTableOffset` (256 entries of 76 bytes).

### copiedValueE8

32-bit value copied unchanged by `0x10179430` at `0x1017A1F5` to runtime `+0xE8`
when `version >= 0x12`; the older branch writes zero. There are 30 distinct
values from 0 through 34; zero occurs 63,306 times. The later interpretation
is **unverified**.

### copiedValueEc

32-bit value copied unchanged by `0x10179430` at `0x1017A1FE` to runtime `+0xEC`
when `version >= 0x12`; the older branch writes zero. Values cover all integers
from 0 through 8; zero occurs 70,511 times. The later interpretation is
**unverified**.

### copiedValueF0

32-bit value copied unchanged by `0x10179430` at `0x1017A207` to runtime `+0xF0`
when `version >= 0x12`; the older branch writes zero. It is 0 in 70,673 records,
2 in one record, and 4 in 156 records. The later interpretation is
**unverified**.

## Census

<!-- xidats:generated:begin census -->
Generated from every file of this page in the install (`355` of `355` catalogued files read), every record of each struct below. The classes, values and relations are measured by a program, not written by hand.

| Struct | Read | Records | Files |
|---|---|---|---|
| `ZoneModelHeader` | once per type-0x1C chunk payload | 355 | 355 |
| `ZoneModelPlacement` | repeated after the 32-byte payload prefix (`placementCount` records) | 70,830 | 355 |

| Field | Type | Offset | Class | Values |
|---|---|---|---|---|
| `encodedEnd` | `uint8_t[3]` | +0x00 | widely variable | 279 distinct; element values 0 .. 255 (0xFF); most common `A8B104` ×33, `4D5A42` ×14, `0CC40F` ×3 |
| `version` | `uint8_t` | +0x03 | small set (2 values) | `26 (0x1A)` ×14, `27 (0x1B)` ×341; bits set: 0, 1, 3, 4 (always set: 1, 3, 4) |
| `placementCount` | `uint8_t[3]` | +0x04 | widely variable | 152 distinct; element values 0 .. 254 (0xFE); most common `640000` ×35, `130000` ×9, `1E0000` ×9 |
| `keySelector` | `uint8_t` | +0x07 | widely variable | 0 .. 245 (0xF5), 133 distinct; most common `126 (0x7E)` ×38, `0` ×16, `4` ×6, `70 (0x46)` ×6, `88 (0x58)` ×6 |
| `auxiliaryDataOffset` | `uint32_t` | +0x08 | bounded range | 20376 (0x4F98) .. 945584 (0xE6DB0), 271 distinct; every value a multiple of 8; most common `79184 (0x13550)` ×33, `37856 (0x93E0)` ×4, `23144 (0x5A68)` ×3, `24928 (0x6160)` ×3, `31080 (0x7968)` ×3 |
| `xExtentFactor1` | `uint8_t` | +0x0C | widely variable | 2 .. 50 (0x32), 19 distinct; most common `40 (0x28)` ×137, `20 (0x14)` ×63, `42 (0x2A)` ×50, `10 (0xA)` ×41, `2` ×11 |
| `zExtentFactor1` | `uint8_t` | +0x0D | widely variable | 2 .. 50 (0x32), 18 distinct; most common `40 (0x28)` ×138, `20 (0x14)` ×66, `42 (0x2A)` ×50, `10 (0xA)` ×41, `2` ×11 |
| `xExtentFactor2` | `uint8_t` | +0x0E | small set (2 values) | `40 (0x28)` ×354, `80 (0x50)` ×1; every value a multiple of 40; bits set: 3, 4, 5, 6 |
| `zExtentFactor2` | `uint8_t` | +0x0F | small set (2 values) | `40 (0x28)` ×354, `80 (0x50)` ×1; every value a multiple of 40; bits set: 3, 4, 5, 6 |
| `treeOffset` | `uint32_t` | +0x10 | bounded range | 148 (0x94) .. 593648 (0x90EF0), 162 distinct; every value a multiple of 4; most common `10048 (0x2740)` ×35, `1948 (0x79C)` ×9, `3048 (0xBE8)` ×9, `6648 (0x19F8)` ×6, `7148 (0x1BEC)` ×6 |
| `groupOffset` | `uint32_t` | +0x14 | bounded range | 132 (0x84) .. 593632 (0x90EE0), 152 distinct; every value a multiple of 4; most common `10032 (0x2730)` ×35, `1932 (0x78C)` ×9, `3032 (0xBD8)` ×9, `6432 (0x1920)` ×6, `6632 (0x19E8)` ×6 |
| `registryTableOffset` | `uint32_t` | +0x18 | bounded range | 920 (0x398) .. 926128 (0xE21B0), 271 distinct; every value a multiple of 8; most common `59728 (0xE950)` ×33, `18400 (0x47E0)` ×4, `3688 (0xE68)` ×3, `5472 (0x1560)` ×3, `11624 (0x2D68)` ×3 |
| `layerTypeMinusOne` | `uint8_t` | +0x1C | always zero | `0` |
| `auxiliaryFlags` | `uint8_t` | +0x1D | always zero | `0` |
| `unusedHeaderTail` | `uint8_t[2]` | +0x1E | always zero | all 2 bytes are 0 |
| `resourceName` | `char[16]` | +0x00 | widely variable | 5,882 distinct; element values 32 (0x20) .. 122 (0x7A); most common `"_tu_w07_h       "` ×6,051, `"flat            "` ×3,300, `"_tu_w12_h       "` ×3,246 |
| `position` | `float[3]` | +0x10 | widely variable | 41,237 distinct; element values -788.987 .. 900; most common `000000000000000000000000` ×76, `0100FA42AE47A1BE1AEE8042` ×51, `0000A041000000000000A0C1` ×45 |
| `rotation` | `float[3]` | +0x1C | widely variable | 24,017 distinct; element values 0 .. 6.283192; most common `000000000000000000000000` ×10,780, `00000000EB0FC93F00000000` ×2,378, `00000000F1CB964000000000` ×2,093 |
| `scale` | `float[3]` | +0x28 | widely variable | 12,179 distinct; element values -1.8 .. 7; most common `0000803F0000803F0000803F` ×36,034, `000080BF0000803F0000803F` ×1,768, `0000803F0000803F000080BF` ×369 |
| `copiedValueC0` | `uint32_t` | +0x34 | widely variable | 0 .. 2036676217 (0x79653679), 349 distinct; most common `0` ×70,397, `808597343 (0x3032375F)` ×24, `808543839 (0x3031665F)` ×4, `825321055 (0x3131665F)` ×4, `842098271 (0x3231665F)` ×4 |
| `rangeToSquare` | `float` | +0x38 | small set (16 values) | `0` ×113, `10` ×61,518, `12` ×10, `20` ×1,438, `24` ×204, `25` ×48, `30` ×4,736, `40` ×1,140, `50` ×141, `60` ×1,085, `80` ×219, `100` ×6, `120` ×116, `160` ×41, `1120` ×3, `1210` ×12 |
| `rangeToMaximize` | `float` | +0x3C | small set (13 values) | `0` ×46, `10` ×55, `30` ×187, `40` ×1,514, `50` ×2,515, `60` ×714, `70` ×1, `80` ×617, `84` ×1, `100` ×64,794, `120` ×94, `160` ×3, `240` ×289 |
| `secondRangeToSquare` | `float` | +0x40 | widely variable | 0 .. 1000, 41 distinct; most common `1000` ×16,088, `30` ×8,047, `0` ×6,765, `100` ×6,486, `48` ×6,390 |
| `copiedFlag09` | `uint8_t` | +0x44 | small set (3 values) | `0` ×67,475, `1` ×3,320, `101 (0x65)` ×35; bits set: 0, 2, 5, 6 |
| `copiedFlag0a` | `uint8_t` | +0x45 | small set (3 values) | `0` ×22,842, `1` ×2,836, `2` ×45,152 |
| `placementFlags` | `uint8_t` | +0x46 | small set (6 values) | `0` ×7,683, `1` ×45,309, `2` ×14,037, `3` ×3,754, `5` ×8, `6` ×39 |
| `copiedFlag0d` | `uint8_t` | +0x47 | small set (2 values) | `0` ×4,354, `1` ×66,476 |
| `dataOffset` | `uint32_t` | +0x48 | bounded range | 0 .. 77648 (0x12F50), 22 distinct; every value a multiple of 4; most common `0` ×69,043, `44036 (0xAC04)` ×310, `77648 (0x12F50)` ×269, `14536 (0x38C8)` ×144, `13136 (0x3350)` ×131 |
| `copiedValueDc` | `uint32_t` | +0x4C | small set (4 values) | `0` ×53,007, `808547941 (0x30317665)` ×17,395, `825259621 (0x31307665)` ×387, `1818391923 (0x6C627573)` ×41 |
| `copiedValueC4` | `uint32_t` | +0x50 | small set (2 values) | `0` ×70,827, `999 (0x3E7)` ×3; every value a multiple of 999; bits set: 0, 1, 2, 5, 6, 7, 8, 9 |
| `copiedValueE4` | `uint32_t` | +0x54 | widely variable | 0 .. 35 (0x23), 35 distinct; most common `0` ×57,188, `1` ×8,757, `2` ×2,122, `3` ×1,650, `4` ×589 |
| `copiedValueE8` | `uint32_t` | +0x58 | widely variable | 0 .. 34 (0x22), 30 distinct; most common `0` ×63,306, `2` ×5,269, `1` ×757, `3` ×597, `4` ×481 |
| `copiedValueEc` | `uint32_t` | +0x5C | small set (9 values) | `0` ×70,511, `1` ×4, `2` ×1, `3` ×277, `4` ×10, `5` ×16, `6` ×4, `7` ×2, `8` ×5 |
| `copiedValueF0` | `uint32_t` | +0x60 | small set (3 values) | `0` ×70,673, `2` ×1, `4` ×156; every value a multiple of 2; bits set: 1, 2 |

Relations found in every record:

- `xExtentFactor2` equals `zExtentFactor2` in every record of `ZoneModelHeader`.
- `groupOffset` = 100 × the record count + 32 in every record.

Reads in listed readers: every listed reader was decoded and each memory read is matched to a field by its displacement (reads based on ESP or EBP are left out as stack reads, so a field the code reads through EBP shows as `none`). A match is a lead for what the client does with the field, not proof; `none` means no listed reader reads that displacement.

| Field | Struct | Reads at this displacement |
|---|---|---|
| `encodedEnd` | `ZoneModelHeader` | `0x101679A0` (+0x10 from the chunk start at 0x10167A24); `0x10167F50` (+0x10 from the chunk start at 0x1016805F); `0x10179430` (+0x10 from the chunk start at 0x1017A2A3, 0x1017A2BD); `0x1017AFE0` (+0x10 from the chunk start at 0x1017B09F) |
| `version` | `ZoneModelHeader` | `0x10179430` (+0x3 at 0x10179445) |
| `placementCount` | `ZoneModelHeader` | `0x10071270` (+0x14 from the chunk start at 0x1007187A); `0x10071E00` (+0x4 at 0x10071E08); `0x101679A0` (+0x4 at 0x10167A7A); `0x101679A0` (+0x14 from the chunk start at 0x101679F3); `0x10167F50` (+0x4 at 0x10168030, 0x10168081, 0x101680BD, 0x101680DA and 9 more); `0x10167F50` (+0x14 from the chunk start at 0x1016804E); `0x10178720` (+0x4 at 0x10178748); `0x10179430` (+0x4 at 0x10179532, 0x101798AD, 0x101798C5, 0x101798FE); `0x10179430` (+0x14 from the chunk start at 0x1017A289); `0x1017AF80` (+0x14 from the chunk start at 0x1017AFA2, 0x1017AFC1); `0x1017AFE0` (+0x14 from the chunk start at 0x1017B092, 0x1017B0CB) |
| `keySelector` | `ZoneModelHeader` | `0x10071270` (+0x17 from the chunk start at 0x1007189F); `0x10179430` (+0x7 at 0x10179467) |
| `auxiliaryDataOffset` | `ZoneModelHeader` | `0x101679A0` (+0x8 at 0x101679BE, 0x101679C1, 0x10167AB5); `0x101679A0` (+0x18 from the chunk start at 0x10167A21); `0x10167F50` (+0x8 at 0x10168039, 0x10168086, 0x101680E6, 0x10168111 and 7 more); `0x10167F50` (+0x18 from the chunk start at 0x10168048); `0x10179430` (+0x8 at 0x101798B6, 0x101798CE, 0x1017991A, 0x1017A304); `0x10179430` (+0x18 from the chunk start at 0x10179541, 0x101798D4); `0x1017AFE0` (+0x18 from the chunk start at 0x1017B0BE) |
| `xExtentFactor1` | `ZoneModelHeader` | `0x10071270` (+0x1C from the chunk start at 0x1007186F); `0x101679A0` (+0xC at 0x101679AB, 0x101679BB); `0x101679A0` (+0x1C from the chunk start at 0x101679F0); `0x10167F50` (+0xC at 0x1016803F, 0x1016809A, 0x1016823D, 0x10168256); `0x10179430` (+0xC at 0x10179516); `0x10179430` (+0x1C from the chunk start at 0x101794E8, 0x101798DB) |
| `zExtentFactor1` | `ZoneModelHeader` | `0x10179430` (+0xD at 0x1017951E); `0x10179430` (+0x1D from the chunk start at 0x1017A31C) |
| `xExtentFactor2` | `ZoneModelHeader` | `0x10179430` (+0xE at 0x10179524) |
| `zExtentFactor2` | `ZoneModelHeader` | `0x10179430` (+0xF at 0x1017952C) |
| `treeOffset` | `ZoneModelHeader` | `0x101679A0` (+0x10 at 0x10167A24); `0x10167F50` (+0x10 at 0x1016805F); `0x10176FB0` (+0x20 from the chunk start at 0x10176FBD); `0x10179430` (+0x10 at 0x1017A2A3, 0x1017A2BD); `0x10179430` (+0x20 from the chunk start at 0x101798E1); `0x1017AFE0` (+0x10 at 0x1017B09F) |
| `groupOffset` | `ZoneModelHeader` | `0x10071270` (+0x14 at 0x1007187A); `0x10071270` (+0x24 from the chunk start at 0x10071319, 0x1007132B, 0x10071361, 0x10071374); `0x101679A0` (+0x14 at 0x101679F3); `0x10167F50` (+0x14 at 0x1016804E); `0x10179430` (+0x14 at 0x1017A289); `0x10179430` (+0x24 from the chunk start at 0x1017955C, 0x1017957C, 0x101795A9, 0x1017A12F and 1 more); `0x1017AF80` (+0x14 at 0x1017AFA2, 0x1017AFC1); `0x1017AFE0` (+0x14 at 0x1017B092, 0x1017B0CB) |
| `registryTableOffset` | `ZoneModelHeader` | `0x101679A0` (+0x18 at 0x10167A21); `0x10167F50` (+0x18 at 0x10168048); `0x10179430` (+0x18 at 0x10179541, 0x101798D4); `0x10179430` (+0x28 from the chunk start at 0x1017A138, 0x1017A147, 0x1017A156); `0x1017AFE0` (+0x18 at 0x1017B0BE); `0x1017C820` (+0x28 from the chunk start at 0x1017C854) |
| `layerTypeMinusOne` | `ZoneModelHeader` | `0x10071270` (+0x1C at 0x1007186F); `0x101679A0` (+0x1C at 0x101679F0); `0x10179430` (+0x1C at 0x101794E8, 0x101798DB); `0x10179430` (+0x2C from the chunk start at 0x1017A14A, 0x1017A15B) |
| `auxiliaryFlags` | `ZoneModelHeader` | `0x10179430` (+0x1D at 0x1017A31C) |
| `unusedHeaderTail` | `ZoneModelHeader` | none |
| `resourceName` | `ZoneModelPlacement` | offset 0: not matched (every plain register read would match) |
| `position` | `ZoneModelPlacement` | `0x101679A0` (+0x10 at 0x10167A24); `0x10167F50` (+0x10 at 0x1016805F); `0x10179430` (+0x10 at 0x1017A2A3, 0x1017A2BD); `0x1017AFE0` (+0x10 at 0x1017B09F) |
| `rotation` | `ZoneModelPlacement` | `0x10071270` (+0x1C at 0x1007186F); `0x101679A0` (+0x1C at 0x101679F0); `0x10179430` (+0x1C at 0x101794E8, 0x101798DB) |
| `scale` | `ZoneModelPlacement` | `0x10179430` (+0x28 at 0x1017A138, 0x1017A147, 0x1017A156); `0x1017C820` (+0x28 at 0x1017C854) |
| `copiedValueC0` | `ZoneModelPlacement` | `0x10167F50` (+0x34 at 0x10167FE3); `0x10179430` (+0x34 at 0x1017A177) |
| `rangeToSquare` | `ZoneModelPlacement` | `0x10179430` (+0x38 at 0x1017A1BC, 0x1017A39B) |
| `rangeToMaximize` | `ZoneModelPlacement` | `0x10167F50` (+0x3C at 0x10167FDC); `0x10179430` (+0x3C at 0x1017993A, 0x1017A1DA) |
| `secondRangeToSquare` | `ZoneModelPlacement` | `0x10179430` (+0x40 at 0x1017A22A) |
| `copiedFlag09` | `ZoneModelPlacement` | `0x10179430` (+0x44 at 0x1017A1EC) |
| `copiedFlag0a` | `ZoneModelPlacement` | none |
| `placementFlags` | `ZoneModelPlacement` | none |
| `copiedFlag0d` | `ZoneModelPlacement` | none |
| `dataOffset` | `ZoneModelPlacement` | `0x10167F50` (+0x48 at 0x1016840D); `0x10179430` (+0x48 at 0x1017A1F5, 0x1017A366) |
| `copiedValueDc` | `ZoneModelPlacement` | `0x10167F50` (+0x4C at 0x10168413); `0x10179430` (+0x4C at 0x1017A1FE) |
| `copiedValueC4` | `ZoneModelPlacement` | `0x10167F50` (+0x50 at 0x1016806A, 0x1016825D); `0x10179430` (+0x50 at 0x1017A207) |
| `copiedValueE4` | `ZoneModelPlacement` | `0x10167F50` (+0x54 at 0x1016806D) |
| `copiedValueE8` | `ZoneModelPlacement` | `0x10167F50` (+0x58 at 0x10168276, 0x101682C7) |
| `copiedValueEc` | `ZoneModelPlacement` | `0x10167F50` (+0x5C at 0x10168279) |
| `copiedValueF0` | `ZoneModelPlacement` | `0x10167F50` (+0x60 at 0x10168410); `0x1017C820` (+0x60 at 0x1017C829) |

Readers decoded: `0x10071270`, `0x10071E00`, `0x101679A0`, `0x10167F50`, `0x10176F60`, `0x10176FB0`, `0x10178720`, `0x10179430`, `0x1017A6D0`, `0x1017AF80`, `0x1017AFE0`, `0x1017C820`. Block copies (a field may move without a displacement read): `0x10071E00` at 0x10071E1F, 0x10071E26, `0x10179430` at 0x1017A062, 0x1017A094, 0x1017A0C6, 0x1017A0F8.
<!-- xidats:generated:end census -->

## Reading / Unpacking

Step 1: walk the chunk chain from the file start with the standard rule
(`type = wordAt4 & 0x7F`, `chunkBytes = ((wordAt4 >> 7) & 0x7FFFF) * 16`, including
the 16-byte header), reject zero lengths, truncated headers and chunks past EOF,
and copy the payload of the type `0x1C` chunk (chunk bytes minus 16).

Step 2: undo the keyed pass. When `version >= 0x1B`, walk the payload from byte 8:
each step takes the current key byte, advances the cursor by
`((key >> 4) & 7) + 0x10` bytes, and — only when the key byte is odd and
`cursor + size < encodedEnd - 8` — inverts (bitwise NOT) those bytes. The key is
then increased by the 1-based step number: `key += n`. The first key byte depends
only on `keySelector`: it is one byte of a fixed 256-byte table in the client's
executable, indexed so that table entry `i` is byte `0x10376FEF - i` of the
September image. With all 256 bytes, the sample decoder processes all 355 files:
70,830 placement names decode to printable text and the record and table-end
relationships match in every file.

Step 3: undo the per-record XOR. For `version >= 0x1B`, XOR the first 16 bytes of
each of the `placementCount` records (starting at payload `+0x20`, stride 100)
with `0x55`.

Step 4: read the header fields. `position`, `rotation`, `scale`, the flag bytes and
the offsets are plain little-endian at the offsets in the layout. Note that
`encodedEnd`, `version`, `placementCount` and `keySelector` sit in
`0x00..0x07` and are stored in the clear; do not decorate them.

The decoding tables and steps were checked against September 2026. [xi-tinkerer](https://github.com/InoUno/xi-tinkerer) by InoUno (AGPL-3.0) has the same table values and a similar decoder; we have not established whether this sample used it.

The following C# sample reads a DAT file, extracts its first type `0x1C` chunk,
decodes the payload and prints each placement's resource name and position:

```csharp
using System;
using System.IO;
using System.Text;

class Program
{
static readonly byte[] KeyTable = {
    0xD0, 0xA0, 0x7F, 0x98, 0x7B, 0x5B, 0x99, 0xA2, 0x09, 0x40, 0xC6, 0x49, 0x45, 0x9F, 0x19, 0x46,
    0x58, 0x7C, 0x49, 0x43, 0x6E, 0xE5, 0xC1, 0x0B, 0xA5, 0x62, 0x71, 0x2E, 0xA5, 0x25, 0x91, 0xD2,
    0x2D, 0x6A, 0x22, 0x3D, 0x06, 0x39, 0x58, 0xEE, 0x23, 0xE8, 0x39, 0x52, 0x60, 0x1A, 0x1F, 0x4B,
    0xA2, 0x94, 0x65, 0x39, 0x51, 0xAA, 0x69, 0xAF, 0xEB, 0x9D, 0xC4, 0x74, 0x2A, 0x1A, 0x3A, 0x95,
    0x74, 0xD2, 0xDD, 0x16, 0x24, 0xCB, 0x70, 0x08, 0xC8, 0x56, 0x5F, 0xA2, 0xF0, 0x5A, 0xF7, 0x90,
    0x38, 0x63, 0xB5, 0x93, 0x08, 0x9E, 0x3F, 0xBF, 0xD6, 0xA4, 0xED, 0xDC, 0x55, 0x54, 0x05, 0x3A,
    0xCC, 0x16, 0xE7, 0x04, 0xAB, 0x41, 0xF4, 0x5C, 0xF3, 0x01, 0x5C, 0xCE, 0x90, 0xF7, 0x90, 0xE8,
    0x49, 0xFB, 0x2C, 0x77, 0x51, 0xA1, 0xEB, 0xCC, 0x2D, 0x81, 0x0C, 0x7B, 0xEA, 0xDC, 0x3A, 0xF2,
    0x6F, 0x18, 0xEB, 0xF0, 0xC2, 0x2C, 0x29, 0x9F, 0x32, 0x84, 0x46, 0x6F, 0xAA, 0x6F, 0x0A, 0xE6,
    0x18, 0x10, 0x2D, 0x8F, 0xBD, 0x79, 0xCE, 0x2D, 0x45, 0x62, 0xAD, 0xEC, 0x03, 0xA2, 0xD5, 0xB6,
    0xA9, 0xDD, 0x07, 0x45, 0xE6, 0x82, 0x86, 0xCA, 0x27, 0x1E, 0x29, 0x20, 0x03, 0x21, 0xB9, 0x66,
    0xFE, 0xF9, 0x8E, 0x06, 0x35, 0xCC, 0x78, 0x79, 0x0D, 0x96, 0xD9, 0xCD, 0x08, 0x77, 0x85, 0xBF,
    0x5D, 0x11, 0x4A, 0x73, 0xE6, 0x9E, 0x38, 0x19, 0x0A, 0x33, 0x84, 0x02, 0xAC, 0xCD, 0xAA, 0x81,
    0xE6, 0x34, 0x1E, 0x0F, 0xF0, 0xAA, 0xB1, 0x11, 0x05, 0x15, 0x88, 0xC1, 0xB8, 0x10, 0xAD, 0x8D,
    0x81, 0x81, 0xBD, 0xEC, 0x69, 0x40, 0x9F, 0x0A, 0xA4, 0x48, 0x49, 0x39, 0x91, 0x20, 0x98, 0x1A,
    0xD0, 0xDE, 0x9A, 0xDE, 0x7F, 0x81, 0xF4, 0x15, 0x42, 0xF4, 0x26, 0xED, 0xA9, 0x06, 0xE5, 0xE2
};

static byte[] FindPayload(byte[] file)
{
    for (int at = 0; at <= file.Length - 16; )
    {
        uint wordAt4 = BitConverter.ToUInt32(file, at + 4);
        int chunkBytes = (int)(((wordAt4 >> 7) & 0x7FFFF) * 16);
        if (chunkBytes < 16 || chunkBytes > file.Length - at)
            throw new InvalidDataException("Invalid chunk length");
        if ((wordAt4 & 0x7F) == 0x1C)
        {
            byte[] payload = new byte[chunkBytes - 16];
            Buffer.BlockCopy(file, at + 16, payload, 0, payload.Length);
            return payload;
        }
        at += chunkBytes;
    }
    throw new InvalidDataException("No type 0x1C chunk");
}

static byte[] Decode(byte[] payload)
{
    if (payload.Length < 32) throw new InvalidDataException("Short payload header");
    int version = payload[3];
    int regionEnd = payload[0] | payload[1] << 8 | payload[2] << 16;
    int count = payload[4] | payload[5] << 8 | payload[6] << 16;
    if (count > (payload.Length - 32) / 100)
        throw new InvalidDataException("Placement count exceeds payload");
    if (version >= 0x1B)
    {
        if (regionEnd < 8 || regionEnd > payload.Length)
            throw new InvalidDataException("Encoded end exceeds payload");
        int total = regionEnd - 8;
        int key = KeyTable[payload[7]];
        for (int n = 1, at = 0; at < total; n++)
        {
            int size = ((key >> 4) & 7) + 0x10;
            if ((key & 1) != 0 && at + size < total)
                for (int i = 0; i < size; i++)
                    payload[8 + at + i] = (byte)~payload[8 + at + i];
            at += size;
            key = (key + n) & 0xFF;
        }
        for (int r = 0; r < count; r++)
            for (int i = 0; i < 16; i++)
                payload[0x20 + 100 * r + i] ^= 0x55;
    }
    return payload;
}

static void Print(byte[] payload)
{
    int count = payload[4] | payload[5] << 8 | payload[6] << 16;
    for (int r = 0; r < count; r++)
    {
        int at = 0x20 + 100 * r;
        string material = Encoding.ASCII.GetString(payload, at, 16).TrimEnd('\0', ' ');
        float x = BitConverter.ToSingle(payload, at + 0x10);
        float y = BitConverter.ToSingle(payload, at + 0x14);
        float z = BitConverter.ToSingle(payload, at + 0x18);
        float yaw = BitConverter.ToSingle(payload, at + 0x20);
        Console.WriteLine($"{material} pos ({x}, {y}, {z}) rotY {yaw}");
    }
}

static void Main(string[] args)
{
    byte[] file = File.ReadAllBytes(args[0]);
    Print(Decode(FindPayload(file)));
}
}
```

## Readers

The September client uses these functions on this path:

- `0x10071270`: selects the resource implementation for chunk type `0x1C`.
- `0x10071E00`: copies the enclosing chunk, including payload, into the resource.
- `0x10176F60`: constructs the resource object and installs its behavior.
- `0x10176FB0`: post-load hook; calls the payload parser unless the chunk name is `fune`.
- `0x10179430`: the payload parser; undoes both obfuscation passes and reads the header and placement records.
- `0x10167F50`: reads and relocates the auxiliary-data structure and consumes the control bits at header `+0x1D`.
- `0x1017AF80`: binds one placement to the model's resource list using the record's first 16 bytes.
- `0x1017AFE0`: resolves a resource name, including its low/medium/high variants, and flags `_` and `#` names.
- `0x1017A6D0`: registers the 256 entry keys of the table at `registryTableOffset`.
- `0x1017C820`: resolves tree placement indices through the runtime placement table and relocates group-data pointers.
- `0x101679A0`: uses the paired extent factors to index the spatial grid.
- `0x10178720`: finds or inserts a 32-bit registry key and increments its reference count.

<!-- xidats:generated:begin readers -->
- `0x10071270`
- `0x10071E00`
- `0x10176F60`
- `0x10176FB0`
- `0x10179430`
- `0x1017AF80`
- `0x1017AFE0`
- `0x1017A6D0`
- `0x1017C820`
- `0x10167F50`
- `0x101679A0`
- `0x10178720`
<!-- xidats:generated:end readers -->

## Sources

- [ffximain](https://github.com/xi-client/ffximain): `docs/systems/world.md` (layer types, placement field meanings, level-of-detail name lookup, cull-tree nodes and the collision grid).

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size | Reachability |
|---|---|---|---|
| 356 | `ROM/1/20.DAT` | 1115344 | unknown |
| 357 | `ROM/1/21.DAT` | 1163296 | unknown |
| 358 | `ROM/1/22.DAT` | 1051696 | unknown |
| 359 | `ROM/1/48.DAT` | 829456 | unknown |
| 360 | `ROM/1/49.DAT` | 739072 | unknown |
| 361 | `ROM/1/50.DAT` | 933280 | unknown |
| 362 | `ROM/1/51.DAT` | 1402336 | unknown |
| 363 | `ROM/1/52.DAT` | 730304 | unknown |
| 364 | `ROM/1/53.DAT` | 1390288 | unknown |
| 365 | `ROM/1/54.DAT` | 1384576 | unknown |
| 366 | `ROM/1/55.DAT` | 1375664 | unknown |
| 367 | `ROM/1/56.DAT` | 908432 | unknown |
| 368 | `ROM/1/57.DAT` | 1140640 | unknown |
| 369 | `ROM/1/58.DAT` | 1097312 | unknown |
| 370 | `ROM/1/59.DAT` | 994416 | unknown |
| 371 | `ROM/1/60.DAT` | 883072 | unknown |
| 372 | `ROM/0/40.DAT` | 1299696 | unknown |
| 373 | `ROM/0/40.DAT` | 1299696 | unknown |
| 374 | `ROM/1/61.DAT` | 1561040 | unknown |
| 375 | `ROM/1/62.DAT` | 1417504 | unknown |
| 376 | `ROM/1/63.DAT` | 1347328 | unknown |
| 377 | `ROM/1/64.DAT` | 1398800 | unknown |
| 378 | `ROM/1/65.DAT` | 1319632 | unknown |
| 379 | `ROM/1/66.DAT` | 1298640 | unknown |
| 380 | `ROM/1/67.DAT` | 1313712 | unknown |
| 381 | `ROM/1/68.DAT` | 1450608 | unknown |
| 382 | `ROM/1/69.DAT` | 1451728 | unknown |
| 383 | `ROM/1/70.DAT` | 1506016 | unknown |
| 384 | `ROM/1/71.DAT` | 1386160 | unknown |
| 385 | `ROM/1/72.DAT` | 1239360 | unknown |
| 386 | `ROM/1/73.DAT` | 1290592 | unknown |
| 387 | `ROM/1/74.DAT` | 1256944 | unknown |
| 388 | `ROM/1/23.DAT` | 1002272 | unknown |
| 389 | `ROM/1/45.DAT` | 696896 | unknown |
| 390 | `ROM/1/46.DAT` | 793072 | unknown |
| 391 | `ROM/1/47.DAT` | 745872 | unknown |
| 392 | `ROM9/0/2.DAT` | 2091648 | unknown |
| 393 | `ROM/1/75.DAT` | 1073024 | unknown |
| 394 | `ROM/1/76.DAT` | 1400928 | unknown |
| 395 | `ROM/1/77.DAT` | 1242144 | unknown |
| 396 | `ROM/1/78.DAT` | 796880 | unknown |
| 397 | `ROM/1/79.DAT` | 803696 | unknown |
| 398 | `ROM/1/80.DAT` | 796608 | unknown |
| 399 | `ROM/1/81.DAT` | 1142944 | unknown |
| 400 | `ROM/1/82.DAT` | 1263024 | unknown |
| 401 | `ROM/1/83.DAT` | 1395712 | unknown |
| 402 | `ROM/1/84.DAT` | 1133792 | unknown |
| 403 | `ROM/1/85.DAT` | 649328 | unknown |
| 404 | `ROM/1/86.DAT` | 703296 | unknown |
| 405 | `ROM/1/87.DAT` | 648112 | unknown |

305 more files; the full list is in the [catalogue](../Catalog/ROM.md).
<!-- xidats:generated:end files -->

---

_This data is current as of the September 2026 retail client (image 471011C8)._
