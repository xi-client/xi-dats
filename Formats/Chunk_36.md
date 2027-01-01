# Zone boxes and interaction regions (chunk type 0x36)

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **Files** | 273 files under 279 file IDs, from 102 to 83936 (see the [catalogue](../Catalog/README.md)) |
| **Size range** | 54240 to 15495456 bytes |
| **Chunks** | 471 |
<!-- xidats:generated:end info -->

## What it is

This chunk places solid boxes and invisible regions in a [zone](ZoneData.md). Regions support zone exits, map selection, position markers, and lifts. An oriented box is a box rotated around its center; these boxes rotate around the Y axis. The client builds their runtime collision records during resource preparation, then joins solid boxes to the [terrain collision grid](Chunk_1C.md).

## Layout

Integers are little-endian; `float` means IEEE 754 binary32.

Offsets start at the payload, after the shared 16-byte [resource header](../Basics/ResourceContainer.md).

```cpp
#include <stdint.h>
#pragma pack(push, 1)
struct RegionHeader { // 64 bytes
    char signature[4]; // +0x00
    uint32_t version; // +0x04
    uint32_t reserved[2]; // +0x08
    uint32_t sectionOffsets[8]; // +0x10
    int32_t recordCount; // +0x30
    uint8_t padding[12]; // +0x34
};
struct Region { // 64 bytes
    float position[3]; // +0x00
    int32_t textureMap; // +0x0C
    float rotationY; // +0x10
    int32_t entityId; // +0x14
    float scale[3]; // +0x18
    char id[4]; // +0x24
    int32_t secondId; // +0x28
    int32_t mapNumber; // +0x2C
    uint32_t flags; // +0x30
    int16_t firstFloor; // +0x34
    int16_t secondFloor; // +0x36
    int32_t tail[2]; // +0x38
};
#pragma pack(pop)
```

`RegionHeader` is followed immediately by `recordCount` records of `Region`. In every payload, `payloadBytes == 64 + 64 * recordCount`; there is no alignment tail. The client takes the absolute value of each scale, then transforms a local unit cube by scale, Y rotation, and translation.

## Fields

The files contain 476 chunks in 277 physical DATs, including orphan paths. All 6,597 region records occupy 452,672 payload bytes with their headers. All float values are finite; none is NaN or infinity.

### RegionHeader

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `signature` | `char[4]` | File signature. | ASCII `RID` followed by NUL; 476 records. |
| 0x04 | `version` | `uint32_t` | Saved export revision; region construction uses the same fixed record layout without reading this number. | Revision counts below. |
| 0x08 | `reserved` | `uint32_t[2]` | Reserved bytes. | Always 0. |
| 0x10 | `sectionOffsets` | `uint32_t[8]` | Payload-relative byte offsets for section slots; slot 0 names the count header. | Slot 0: 48 (476); slots 1..7: always 0. The rectangle reader uses the fixed locations below. |
| 0x30 | `recordCount` | `int32_t` | Number of 64-byte rectangle records. | 62 values: 1; 2; 3; 4; 5; 6; 7; 8; 9; 10; 11; 12; 13; 14; 16; 17; 18; 19; 20; 22; 23; 24; 25; 26; 27; 28; 29; 30; 32; 33; 34; 35; 36; 37; 38; 39; 40; 41; 43; 44; 46; 48; 49; 50; 51; 52; 53; 56; 58; 59; 60; 62; 63; 64; 65; 69; 71; 74; 75; 77; 80; 92 records; step 1 |
| 0x34 | `padding` | `uint8_t[12]` | Padding. | Always 0. |

### Region

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `position` | `float[3]` | World-space center, XYZ, in scene units. | X: -1075.85 to 940.001<br>Y: -649.65 to 196.214<br>Z: -939.832 to 1174.92 |
| 0x0C | `textureMap` | `int32_t` | For m/M, a nonzero value excludes the record from generated collision regions; position lookup still sees the source record. | 17 values: 0; 56; 57; 500; 501; 502; 503; 520; 521; 547; 548; 549; 550; 555; 556; 557; 558 step 1 |
| 0x10 | `rotationY` | `float` | Rotation around Y, in radians. | 0 to 6.28319 radians (0 to 360 degrees) |
| 0x14 | `entityId` | `int32_t` | PS2 XiRect names this ent_id, an entity identifier. Every installed value is zero. | Always 0. |
| 0x18 | `scale` | `float[3]` | Signed size along local X, Y, Z, in scene units; the client uses each magnitude. Local bounds are -0.5 to +0.5 before scaling. | X: -170 to 1400<br>Y: -7.6 to 240<br>Z: -16.3 to 1500 |
| 0x24 | `id` | `char[4]` | Four-byte identifier; byte 0 selects the region kind. Values below. | ASCII; 6,203 distinct; byte range 0 to 122; 4 bytes; preserve all four bytes; includes NUL and space bytes. |
| 0x28 | `secondId` | `int32_t` | Second identifier; nonzero selects z/Z and m/M records for copied marker lists and z/Z transition searches. | 0 to 2053976954 step 1 |
| 0x2C | `mapNumber` | `int32_t` | Map number returned by m/M segment queries and used by m/M position lookup. | 0 to 640 step 1 |
| 0x30 | `flags` | `uint32_t` | Packed material and map cell ID fields, plus independent flags. | Bit flags: each number is the sum of the masks of the bits that are on. See region flag bits below. Material and map cell bits form numeric selectors. |
| 0x34 | `firstFloor` | `int16_t` | Signed first-floor Y offset, in 1/256 scene units; world Y = position.y + value/256. | 14 values: 0; 1728; 3750; 3776; 3818; 3845; 3856; 4516; 4644; 4795; 4900; 5184; 6308; 6564 step 1 |
| 0x36 | `secondFloor` | `int16_t` | Signed second-floor Y offset, in 1/256 scene units; world Y = position.y + value/256. | 13 values: -6105; -5849; -3801; -3673; -3520; -3392; -3301; -2345; -339; -337; -115; 0; 798 step 1 |
| 0x38 | `tail` | `int32_t[2]` | PS2 XiRect names these dummy2 and for_ohno. Both words are zero in every installed record. | Always 0. |

### version

| Value | Meaning | Records |
|---|---|---|
| 2 | Saved export revision; region construction uses the same fixed record layout without reading this number. | 5 |
| 3 | Saved export revision; region construction uses the same fixed record layout without reading this number. | 1 |
| 4 | Saved export revision; region construction uses the same fixed record layout without reading this number. | 2 |
| 5 | Saved export revision; region construction uses the same fixed record layout without reading this number. | 36 |
| 6 | Saved export revision; region construction uses the same fixed record layout without reading this number. | 432 |

### id

| First byte | Meaning | Records |
|---|---|---|
| 0x00 | Named region with no built-in NUL-specific action. It does not create an underscore collision box. Exact-ID lookup can still find it. | 2 |
| 0x40 (`@`) | Lift region. | 17 |
| 0x5F (`_`) | Solid collision box. | 3846 |
| 0x65 (`e`) | Return this identifier when a line crosses the box; e/E query. | 546 |
| 0x66 (`f`) | Named region with no built-in f-specific action. It does not create an underscore collision box. Exact-ID lookup can still find it. | 119 |
| 0x6D (`m`) | Map-selection region and position marker. | 372 |
| 0x7A (`z`) | Zone-transition region and position marker. | 1695 |
| 0x45 (`E`) | Return this identifier when a line crosses the box; e/E query. | 0 |
| 0x4D (`M`) | Map-selection region and position marker. | 0 |
| 0x5A (`Z`) | Zone-transition region and position marker. | 0 |
| 0x53 (`S`) | Return this identifier when a line crosses the box; s/S query. | 0 |
| 0x73 (`s`) | Return this identifier when a line crosses the box; s/S query. | 0 |

The client also accepts uppercase `E`, `M`, `Z` and either `s` or `S` in the corresponding segment-query paths. None of those uppercase or s/S kinds occurs in the files. An underscore record builds a box with eight vertices, six face normals, and twelve triangles. Its grid cells are four scene units wide. When X or Z size exceeds seven, the builder samples the box footprint to find its covered cells.

### flags

For example, a stored flag word `0x00000370 = 0x00000010 + 0x00000020 + 0x00000040 + 0x00000100 + 0x00000200` has bit 8 set, so its generated faces are excluded from the filtered world trace (1 records).

| Bit | Mask | Meaning | Records set |
|---|---|---|---|
| 0 | 0x00000001 | PS2 XiRect names this arrow_fg, an arrow-display flag. Current rectangle behavior does not test it. | 846 |
| 1 | 0x00000002 | PS2 XiRect names this rect_atari, a rectangle-collision flag. Current solid-box creation uses the underscore ID instead. | 159 |
| 4 | 0x00000010 | Material bit 0. | 237 |
| 5 | 0x00000020 | Material bit 1. | 76 |
| 6 | 0x00000040 | Material bit 2. | 267 |
| 7 | 0x00000080 | Material bit 3; signed material sign bit. | 3 |
| 8 | 0x00000100 | Exclude generated faces from the filtered world trace. | 261 |
| 9 | 0x00000200 | Saved flag bit; collision and region queries never interpret it. | 46 |
| 15 | 0x00008000 | Indoor flag copied into generated box collision metadata. | 72 |
| 16 | 0x00010000 | Map cell ID bit 0 → instance flag bit 3. | 33 |
| 17 | 0x00020000 | Map cell ID bit 1 → instance flag bit 4. | 49 |
| 18 | 0x00040000 | Map cell ID bit 2 → instance flag bit 5. | 12 |
| 19 | 0x00080000 | Map cell ID bit 3 → instance flag bit 26. | 8 |
| 20 | 0x00100000 | Map cell ID bit 4 → instance flag bit 27. | 25 |
| 21 | 0x00200000 | Saved flag bit; collision and region queries never interpret it. | 2 |
| 2..3, 10..14, 22..31 | 0xFFC07C0C | No separate behavior uses these bits. All are clear in the installed files. | 0 |

Bits 16..20 form a five-bit map cell ID. The map uses it with the zone ID to choose coordinates and party markers. The client accepts 0 to 31.
For example, map cell ID 3 combines masks `0x00010000 + 0x00020000`; these are the two low bits of an index, not two independent options.

| Value | Meaning | Records |
|---|---|---|
| 0 | Zone-specific map grid. | 6498 |
| 1 | Zone-specific map grid. | 18 |
| 2 | Zone-specific map grid. | 30 |
| 3 | Zone-specific map grid. | 9 |
| 4 | Zone-specific map grid. | 3 |
| 5 | Zone-specific map grid. | 1 |
| 6 | Zone-specific map grid. | 4 |
| 7 | Zone-specific map grid. | 1 |
| 8 | Zone-specific map grid. | 1 |
| 9 | Zone-specific map grid. | 2 |
| 10 | Zone-specific map grid. | 2 |
| 14 | Zone-specific map grid. | 1 |
| 15 | Zone-specific map grid. | 2 |
| 16 | Zone-specific map grid. | 25 |
| 11, 12, 13, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31 | Zone-specific map grid; unused cell IDs in the files. | 0 |

Material occupies bits 4..7. The table below describes generated triangle hits, which use unsigned values 0 to 15. Lift surfaces use the signed region value instead: nibbles 8 to 15 become -8 to -1. Their footstep-key byte is signed material + 0x30, and those negative values do not enable footprint markers.

| Stored material nibble | Meaning | Records |
|---|---|---|
| 0 | No material-specific footsteps | 6,322 |
| 1 | Select footstep sound/effect keys using material digit 1 | 0 |
| 2 | Select footstep sound/effect keys using material digit 2 | 0 |
| 3 | Material-specific footsteps and footprint markers; optional alternate sound | 5 |
| 4 | Material-specific footsteps and footprint markers | 0 |
| 5 | Select footstep sound/effect keys using material digit 5 | 196 |
| 6 | Select footstep sound/effect keys using material digit 6 | 38 |
| 7 | Select footstep sound/effect keys using material digit 7 | 33 |
| 8 | Material-specific footsteps and footprint markers | 0 |
| 9 | Water for generated triangle hits; signed -7 in a generated region | 3 |
| 10 | Select footstep sound/effect keys with material byte `0x3A` | 0 |
| 11 | Select footstep sound/effect keys with material byte `0x3B` | 0 |
| 12 | Select footstep sound/effect keys with material byte `0x3C` | 0 |
| 13 | Select footstep sound/effect keys with material byte `0x3D` | 0 |
| 14 | Select footstep sound/effect keys with material byte `0x3E` | 0 |
| 15 | Select footstep sound/effect keys with material byte `0x3F` | 0 |

## Reading it

1. Walk the resource stream and select type 0x36.

2. Read the count at payload +0x30, then 64-byte records from +0x40.

3. Treat first-byte kinds separately; keep identifiers as exact four-byte values.

Save the sample as `reader.py` and run `python reader.py path/to/file.DAT`.

```python
import pathlib
import struct
import sys

def chunks(data):
    at = 0
    while at < len(data):
        if at + 16 > len(data):
            raise ValueError("short header")
        word = struct.unpack_from("<I", data, at + 4)[0]
        size = ((word >> 7) & 0x7FFFF) * 16
        if size < 16 or at + size > len(data):
            raise ValueError("bad chunk size")
        yield data[at:at+4], word & 127, memoryview(data)[at+16:at+size]
        at += size

data = pathlib.Path(sys.argv[1]).read_bytes()
for name, kind, payload in chunks(data):
    if kind != 0x36:
        continue
    signature, version = struct.unpack_from("<4sI", payload)
    count = struct.unpack_from("<i", payload, 48)[0]
    if signature != b"RID\0" or count < 0 or len(payload) != 64 + 64*count:
        raise ValueError("region layout")
    for i in range(count):
        row = struct.unpack_from("<3fifi3f4siiIhhii", payload, 64 + 64*i)
        center = row[:3]
        identifier, flags = row[9], row[12]
        floor_y = (center[1] + row[13]/256, center[1] + row[14]/256)
        print(name, version, identifier, center, flags, floor_y)
```

## Not known yet

NUL and f records pass through ordinary region construction. Neither has a built-in collision, exit, or map-selection action. Exact-ID lookup can still return a matching region.

Material 9 is water. Other material numbers select footstep and contact-effect resources; terrain names have not been established.

Bits 9 and 21 are preserved but never interpreted by collision construction or region queries.

## Client functions

| Address | What it does with this data |
|---|---|
| `0x10071360` | Creates the dedicated type-0x36 resource. |
| `0x10071EF0` | Copies its serialized bytes. |
| `0x101786A0` | Constructs the resource. |
| `0x101786F0` | Passes its payload to the collision-record builder. |
| `0x101752D0` | Builds transformed region boxes; excludes m/M records with a nonzero texture-map number. |
| `0x10172FF0` | Makes collision geometry and covered grid cells for an underscore box. |
| `0x10169190` | Adds generated box nodes to the zone’s collision grid. |
| `0x101750E0` | Copies m/M source records with a nonzero second ID. |
| `0x10175210` | Copies z/Z source records with a nonzero second ID. |
| `0x101751A0` | Finds an m/M record’s position by map number. |
| `0x10175090` | Exports copied record positions as homogeneous vectors. |
| `0x101761D0` | Draws debug markers from copied region records. |
| `0x10176580` | Draws source rectangle wireframes and generated debug labels; no caller. |
| `0x10175EB0` | Finds a generated region by its four-byte ID. |
| `0x10177270` | Tests a movement segment against z/Z regions. |
| `0x10176FD0` | Tests z/Z regions with a nonzero second ID for zone transitions. |
| `0x10177510` | Tests a movement segment against e/E regions. |
| `0x101777B0` | Returns the map number of an intersected m/M region. |
| `0x10177A50` | Tests s/S regions; none are stored in these files. |
| `0x10177CE0` | Tests @ regions used by the lift lookup. |
| `0x10178490` | Enables or disables generated underscore collision boxes. |
| `0x1017C400` | Reads a matched region’s reference height for a lift. |
| `0x1017C390` | Copies the matched region’s two floor heights. |
| `0x10182890` | Reads the five-bit map cell ID from terrain beneath a position. |
| `0x101F8D10` | Uses that ID to find map grid coordinates. |
| `0x101F95D0` | Shows a party marker only on its matching map cell. |
| `0x100D4CB0` | Selects material-specific footsteps, footprint markers, and water effects. |

## Files

<!-- xidats:generated:begin files -->
| File id | Path | Size (bytes) |
|---|---|---|
| 102–114 (13 files) | `ROM3/0/1.DAT` to `ROM3/0/13.DAT` | 3643104 to 14650688 |
| 116–128 (13 files) | `ROM3/0/15.DAT` to `ROM3/0/27.DAT` | 4804512 to 13564048 |
| 132–138 (7 files) | `ROM3/0/31.DAT` to `ROM3/5/1.DAT` | 5577936 to 14180448 |
| 143–144 (2 files) | `ROM3/5/6.DAT` to `ROM3/5/7.DAT` | 7624048 to 10248176 |
| 146–148 (3 files) | `ROM4/0/0.DAT` to `ROM4/0/2.DAT` | 7350544 to 10603376 |
| 150–230 (81 files) | `ROM4/0/3.DAT` to `ROM2/12/107.DAT` | 4170784 to 15495456 |
| 233 | `ROM9/0/22.DAT` | 9859952 |
| 236–282 (47 files) | `ROM5/0/21.DAT` to `ROM5/0/29.DAT` | 3321520 to 12176000 |
| 284 | `ROM/1/13.DAT` | 9800656 |
| 289–309 (21 files) | `ROM9/0/22.DAT` to `ROM2/0/22.DAT` | 1766160 to 11156016 |
| 311–317 (7 files) | `ROM2/0/23.DAT` to `ROM/254/9.DAT` | 1342112 to 13200400 |
| 319–321 (3 files) | `ROM5/0/32.DAT` to `ROM/1/25.DAT` | 1527312 to 6629456 |
| 327–353 (27 files) | `ROM/1/29.DAT` to `ROM/258/111.DAT` | 4115408 to 10848624 |
| 356–358 (3 files) | `ROM/1/20.DAT` to `ROM/1/22.DAT` | 1051696 to 1163296 |
| 388–392 (5 files) | `ROM/1/23.DAT` to `ROM9/0/2.DAT` | 696896 to 2091648 |
| 640–641 (2 files) | `ROM3/0/47.DAT` to `ROM3/0/48.DAT` | 5991504 to 6518448 |
| 644 | `ROM3/0/51.DAT` | 4754352 |
| 659 | `ROM4/5/7.DAT` | 5253200 |
| 693 | `ROM9/6/116.DAT` | 1801616 |
| 33176 | `ROM/76/14.DAT` | 79264 |
| 33180 | `ROM/76/18.DAT` | 54240 |
| 51687 | `ROM/76/14.DAT` | 79264 |
| 51691 | `ROM/76/18.DAT` | 54240 |
| 83791 | `ROM/309/10.DAT` | 7957280 |
| 83806–83809 (4 files) | `ROM/332/96.DAT` to `ROM/351/57.DAT` | 254544 to 1208992 |
| 83891–83916 (26 files) | `ROM9/0/3.DAT` to `ROM9/8/10.DAT` | 4712688 to 13424032 |
| 83923–83924 (2 files) | `ROM/332/99.DAT` to `ROM/337/59.DAT` | 9911584 to 13027936 |
| 83926 | `ROM/342/73.DAT` | 12242944 |
| 83933 | `ROM/361/85.DAT` | 12175968 |
| 83936 | `ROM5/0/30.DAT` | 1695792 |
<!-- xidats:generated:end files -->
