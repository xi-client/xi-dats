# Ambient sound paths (chunk type 0x4A)

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **Files** | 126 files under 127 file IDs, from 101 to 83930 (see the [catalogue](../Catalog/README.md)) |
| **Size range** | 3138192 to 14934928 bytes |
| **Chunks** | 246 |
<!-- xidats:generated:end info -->

## What it is

These paths place ambient sounds along lines in a zone, such as a river or shoreline.
Each line connects two nodes with a position and radius.
A capsule is a line thickened by a radius; the client finds the nearest point on these thickened lines to the camera.
The [effect generator](Chunk_05.md) attaches this geometry to a sound when the zone's [resource container](../Basics/ResourceContainer.md) is used.

## Layout

Integers are little-endian; `float` is IEEE 754 binary32.
Offsets start at the payload, after the [16-byte chunk header](../Basics/ResourceContainer.md).
Every stored block offset counts bytes from the payload start.

```cpp
#include <stdint.h>
#pragma pack(push, 1)
struct SoundPathHeader {                 // 32 bytes
    char signature[4];                  // +0x00
    uint32_t version;                   // +0x04
    uint32_t storedWord08;              // +0x08
    uint32_t reserved0C;                // +0x0C
    uint32_t nodeBlockOffset;           // +0x10
    uint32_t railBlockOffset;           // +0x14
    uint32_t groupBlockOffset;          // +0x18
    uint32_t pathGroupBlockOffset;      // +0x1C
};
struct PathBlockHeader {                // 16 bytes, used twice
    int32_t count;                      // +0x00
    uint32_t reserved[3];               // +0x04
};
struct PathNode {                       // 32 bytes
    float x;                           // +0x00
    float y;                           // +0x04
    float z;                           // +0x08
    float radius;                      // +0x0C
    uint32_t reserved10[2];             // +0x10
    uint32_t storedWord18;              // +0x18
    uint32_t storedWord1C;              // +0x1C
};
struct PathRail {                       // 8 bytes
    uint32_t firstNodeAndFlags;         // +0x00
    uint32_t secondNodeAndFlags;        // +0x04
};
#pragma pack(pop)
```

| Payload region | Location and size |
|---|---|
| `SoundPathHeader` | `0x00`, 32 bytes |
| Zero padding | `0x20`, 16 bytes |
| Node block header | `nodeBlockOffset`, 16 bytes |
| Nodes | Immediately after node header, `nodeCount * 32` bytes |
| Rail block header | `railBlockOffset`, 16 bytes |
| Rails | Immediately after rail header, `railCount * 8` bytes |
| Zero padding | After rails through payload end, 16, 24, 32, or 40 bytes |

In every chunk, `nodeBlockOffset = 48` and `railBlockOffset = 64 + 32 * nodeCount`.
Both group offsets are zero and name no extra on-disk region.

## Fields

Values cover all 246 chunks in 126 installed files, including zone containers: 4,028 nodes and 3,461 rails.

### SoundPathHeader

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `signature` | `char[4]` | Stored path identifier. | ASCII `RAB` followed by NUL; four bytes; one distinct value in 246 chunks |
| 0x04 | `version` | `uint32_t` | Saved export version. Current path preparation and sound geometry never read it. | 5 in 15 chunks; 6 in 32; 7 in 199 |
| 0x08 | `storedWord08` | `uint32_t` | Going by the values, an export timestamp in seconds since the Unix epoch; zero means no timestamp. | 0 to 1665723939; 102 distinct values; seconds, if the timestamp interpretation is correct |
| 0x0C | `reserved0C` | `uint32_t` | Padding. | Always 0 |
| 0x10 | `nodeBlockOffset` | `uint32_t` | Byte offset from payload start to node block. | 48 in all 246 chunks; 16-byte aligned |
| 0x14 | `railBlockOffset` | `uint32_t` | Byte offset from payload start to rail block. | 45 values: 128, 160, 192, 224, 256, 288, 320, 352, 384, 416, 448, 480, 512, 544, 576, 608, 704, 768, 800, 832, 864, 896, 928, 960, 1024, 1056, 1088, 1120, 1216, 1248, 1344, 1376, 1408, 1440, 1472, 1504, 1568, 1600, 1632, 1952, 2624, 3392, 3520, 3616, 4704 bytes; 32-byte aligned |
| 0x18 | `groupBlockOffset` | `uint32_t` | Group offset, rebased during preparation but never followed by ambient-sound geometry. Every installed value is zero. | 0 in all 246 chunks; no separate block in the files |
| 0x1C | `pathGroupBlockOffset` | `uint32_t` | Group offset, rebased during preparation but never followed by ambient-sound geometry. Every installed value is zero. | 0 in all 246 chunks; no separate block in the files |

### PathBlockHeader

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `count` | `int32_t` | Number of records following this header. | Node block: 45 values: 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 20, 22, 23, 24, 25, 26, 27, 28, 30, 31, 32, 33, 36, 37, 40, 41, 42, 43, 44, 45, 47, 48, 49, 59, 80, 104, 108, 111, 145. Rail block: 43 values: 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 30, 32, 33, 38, 39, 41, 47, 49, 52, 58, 70, 72, 95, 109, 113, 138 |
| 0x04 | `reserved` | `uint32_t[3]` | Padding. | Always 0 |

### PathNode

All four floats are finite; no NaN or infinity occurs.
Positions and radii share the zone's coordinate units.

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `x` | `float` | Node X position. | -1347.43 to 820.087 zone units; 2531 distinct values |
| 0x04 | `y` | `float` | Node Y position. | -530 to 470 zone units; 850 distinct values |
| 0x08 | `z` | `float` | Node Z position. | -1112.73 to 780.094 zone units; 2536 distinct values |
| 0x0C | `radius` | `float` | Endpoint radius, interpolated along a rail. Also used as uniform scale by the geometry drawing routine. | -0.725 to 108.95 zone units; 531 distinct values; negative values occur |
| 0x10 | `reserved10` | `uint32_t[2]` | Padding. | Always 0 |
| 0x18 | `storedWord18` | `uint32_t` | Saved path metadata; ambient-sound positioning never interprets it. Preserve the listed value or mask. | 42 distinct stored values, listed directly below; no runtime unit. |
| 0x1C | `storedWord1C` | `uint32_t` | Saved path metadata; ambient-sound positioning never interprets it. Preserve the listed value or mask. | 0 in 4,016 nodes; 1 in 12 |

**storedWord18**

| Value | Meaning | Records |
|---|---|---|
| `0` | Saved path metadata; ambient-sound positioning never interprets it. Preserve the listed value or mask. | 3,919 |
| `57` | Saved path metadata; ambient-sound positioning never interprets it. Preserve the listed value or mask. | 1 |
| `72` | Saved path metadata; ambient-sound positioning never interprets it. Preserve the listed value or mask. | 1 |
| `90` | Saved path metadata; ambient-sound positioning never interprets it. Preserve the listed value or mask. | 1 |
| `155` | Saved path metadata; ambient-sound positioning never interprets it. Preserve the listed value or mask. | 1 |
| `201` | Saved path metadata; ambient-sound positioning never interprets it. Preserve the listed value or mask. | 2 |
| `256` | Saved path metadata; ambient-sound positioning never interprets it. Preserve the listed value or mask. | 7 |
| `293` | Saved path metadata; ambient-sound positioning never interprets it. Preserve the listed value or mask. | 1 |
| `321` | Saved path metadata; ambient-sound positioning never interprets it. Preserve the listed value or mask. | 1 |
| `387` | Saved path metadata; ambient-sound positioning never interprets it. Preserve the listed value or mask. | 1 |
| `390` | Saved path metadata; ambient-sound positioning never interprets it. Preserve the listed value or mask. | 1 |
| `424` | Saved path metadata; ambient-sound positioning never interprets it. Preserve the listed value or mask. | 1 |
| `446` | Saved path metadata; ambient-sound positioning never interprets it. Preserve the listed value or mask. | 1 |
| `465` | Saved path metadata; ambient-sound positioning never interprets it. Preserve the listed value or mask. | 2 |
| `572` | Saved path metadata; ambient-sound positioning never interprets it. Preserve the listed value or mask. | 1 |
| `658` | Saved path metadata; ambient-sound positioning never interprets it. Preserve the listed value or mask. | 2 |
| `692` | Saved path metadata; ambient-sound positioning never interprets it. Preserve the listed value or mask. | 1 |
| `796` | Saved path metadata; ambient-sound positioning never interprets it. Preserve the listed value or mask. | 1 |
| `1020` | Saved path metadata; ambient-sound positioning never interprets it. Preserve the listed value or mask. | 4 |
| `1023` | Saved path metadata; ambient-sound positioning never interprets it. Preserve the listed value or mask. | 1 |
| `1024` | Saved path metadata; ambient-sound positioning never interprets it. Preserve the listed value or mask. | 1 |
| `2046` | Saved path metadata; ambient-sound positioning never interprets it. Preserve the listed value or mask. | 6 |
| `2047` | Saved path metadata; ambient-sound positioning never interprets it. Preserve the listed value or mask. | 43 |
| `2048` | Saved path metadata; ambient-sound positioning never interprets it. Preserve the listed value or mask. | 2 |
| `3072` | Saved path metadata; ambient-sound positioning never interprets it. Preserve the listed value or mask. | 4 |
| `3299` | Saved path metadata; ambient-sound positioning never interprets it. Preserve the listed value or mask. | 1 |
| `3403` | Saved path metadata; ambient-sound positioning never interprets it. Preserve the listed value or mask. | 1 |
| `3404` | Saved path metadata; ambient-sound positioning never interprets it. Preserve the listed value or mask. | 1 |
| `3523` | Saved path metadata; ambient-sound positioning never interprets it. Preserve the listed value or mask. | 1 |
| `3592` | Saved path metadata; ambient-sound positioning never interprets it. Preserve the listed value or mask. | 1 |
| `3593` | Saved path metadata; ambient-sound positioning never interprets it. Preserve the listed value or mask. | 1 |
| `3630` | Saved path metadata; ambient-sound positioning never interprets it. Preserve the listed value or mask. | 2 |
| `3649` | Saved path metadata; ambient-sound positioning never interprets it. Preserve the listed value or mask. | 1 |
| `3671` | Saved path metadata; ambient-sound positioning never interprets it. Preserve the listed value or mask. | 1 |
| `3774` | Saved path metadata; ambient-sound positioning never interprets it. Preserve the listed value or mask. | 1 |
| `3802` | Saved path metadata; ambient-sound positioning never interprets it. Preserve the listed value or mask. | 1 |
| `3894` | Saved path metadata; ambient-sound positioning never interprets it. Preserve the listed value or mask. | 2 |
| `3940` | Saved path metadata; ambient-sound positioning never interprets it. Preserve the listed value or mask. | 1 |
| `4005` | Saved path metadata; ambient-sound positioning never interprets it. Preserve the listed value or mask. | 1 |
| `4023` | Saved path metadata; ambient-sound positioning never interprets it. Preserve the listed value or mask. | 1 |
| `4038` | Saved path metadata; ambient-sound positioning never interprets it. Preserve the listed value or mask. | 1 |
| `4078` | Saved path metadata; ambient-sound positioning never interprets it. Preserve the listed value or mask. | 4 |

### PathRail

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `firstNodeAndFlags` | `uint32_t` | Low 24 bits select first node; high byte is stored and ignored by the client. | Node index 0 to 144, integer step, always below this chunk’s node count; high-byte bits directly below |
| 0x04 | `secondNodeAndFlags` | `uint32_t` | Low 24 bits select second node; high byte is stored and ignored by the client. | Node index 0 to 144, integer step, always below this chunk’s node count; high byte always 0 |

The first endpoint's high byte contains bit flags: each number is the sum of the masks of the bits that are on. It is 0 in 3,215 rails, 1 in 244, and 3 in 2. For example, high byte `3 = 0x1 + 0x2` stores word masks `0x01000000 + 0x02000000`; both are ignored.

| Bit | Mask | Meaning | Records with bit set |
|---|---|---|---:|
| 24 | `0x01000000` | Saved path metadata; ambient-sound positioning never interprets it. Preserve the listed value or mask. | 246 |
| 25 | `0x02000000` | Saved path metadata; ambient-sound positioning never interprets it. Preserve the listed value or mask. | 2 |
| 26–31 | `0xFC000000` | Saved path metadata; ambient-sound positioning never interprets it. Preserve the listed value or mask. | 0 |

The client masks both endpoint words with `0x00FFFFFF` before indexing nodes.
For each nonzero-length rail, the client finds the closest axis point and subtracts the interpolated radius from its distance.
It clamps the result to zero and scales the axis offset to that clearance.
Inside the capsule, the offset is zero, so the sound follows the camera.
For zero-length rails, the offset points to the endpoint and ignores both radii.
Sound placement uses the resulting offset from the camera; the returned distance is discarded.

## Reading it

1. Walk the complete resource file by chunk length and select type `0x4A`.
2. Read the payload header and seek to its two block offsets.
3. Read each block count, then its node or rail array.
4. Mask endpoint indices to 24 bits. Keep the final zero padding when writing the chunk back.

```python
import struct
import sys
from pathlib import Path

data = Path(sys.argv[1]).read_bytes()
at = 0
while at < len(data):
    assert at + 16 <= len(data)
    word = struct.unpack_from('<I', data, at + 4)[0]
    size = ((word >> 7) & 0x7ffff) * 16
    assert 16 <= size <= len(data) - at
    if word & 127 == 0x4a:
        p = data[at + 16:at + size]
        node_at, rail_at = struct.unpack_from('<II', p, 0x10)
        node_count = struct.unpack_from('<i', p, node_at)[0]
        rail_count = struct.unpack_from('<i', p, rail_at)[0]
        assert node_at == 48 and rail_at == node_at + 16 + node_count * 32
        nodes = [struct.unpack_from('<4f4I', p, node_at + 16 + i * 32)
                 for i in range(node_count)]
        rails = [struct.unpack_from('<II', p, rail_at + 16 + i * 8)
                 for i in range(rail_count)]
        assert all((a & 0xffffff) < node_count and (b & 0xffffff) < node_count
                   for a, b in rails)
        assert not any(p[rail_at + 16 + rail_count * 8:])
        print(at, node_count, rail_count)
    at += size
```

## Not known yet

Going by the values, storedWord08 is an export timestamp. PS2 NodeData names the two final node words dummy; path geometry never interprets them.
The version is saved metadata; current path preparation has no version branch. Each rail uses only the low 24 bits of each endpoint word. High endpoint flags do not affect ambient sound geometry.
All installed group offsets are zero. Preparation rebases the offsets, but path drawing and sound-distance queries never follow group or path-group data.

## Client functions

| Address | What it does with this data |
|---|---|
| `0x100730C0` | Loads a resource file when requested. |
| `0x10073520` | Builds the resource tree. |
| `0x10071360` | Creates the type-0x4A resource. |
| `0x10071EF0` | Copies its complete descriptor and payload. |
| `0x100563B0` | Prepares the path header. |
| `0x10056320` | Adds the payload address to all four stored block offsets. |
| `0x10055C90` | Enumerates type-0x4A paths for the geometry update routine. |
| `0x10055FA0` | Walks node and rail arrays for geometry drawing. |
| `0x10055CF0` | Reads node position and radius into a transform matrix. |
| `0x10055D90` | Reads endpoint positions and radii to construct the sides of a rail. |
| `0x10056260` | Walks rails, masks endpoint indices, and selects the nearest offset. |
| `0x10056060` | Computes the point-to-capsule offset using endpoint positions and radii. |
| `0x1004E8D0` | Generator command 0x6B attaches sound geometry and finds its offset from the camera. |
| `0x100368B0` | Moves an attached sound to the nearest path position as the camera moves. |

## Files

<!-- xidats:generated:begin files -->
<details><summary>Files</summary>

| File id | Path | Size (bytes) |
|---|---|---|
| 101–102 (2 files) | `ROM3/0/0.DAT` to `ROM3/0/1.DAT` | 6384496 to 11350576 |
| 104 | `ROM3/0/3.DAT` | 11620496 |
| 111–112 (2 files) | `ROM3/0/10.DAT` to `ROM3/0/11.DAT` | 10980896 to 11400768 |
| 124–127 (4 files) | `ROM3/0/23.DAT` to `ROM3/0/26.DAT` | 6785072 to 13564048 |
| 131–133 (3 files) | `ROM3/0/30.DAT` to `ROM3/0/32.DAT` | 7358208 to 11566528 |
| 139–144 (6 files) | `ROM3/5/2.DAT` to `ROM3/5/7.DAT` | 5613248 to 11162240 |
| 150–153 (4 files) | `ROM4/0/3.DAT` to `ROM4/0/6.DAT` | 4745680 to 13158704 |
| 162–163 (2 files) | `ROM4/0/15.DAT` to `ROM4/0/16.DAT` | 8562304 to 11529376 |
| 165 | `ROM4/0/18.DAT` | 12999872 |
| 170 | `ROM4/5/106.DAT` | 14185440 |
| 180–185 (6 files) | `ROM5/0/0.DAT` to `ROM5/0/5.DAT` | 9497456 to 14566368 |
| 187–189 (3 files) | `ROM5/0/7.DAT` to `ROM5/0/9.DAT` | 10110864 to 14934928 |
| 195–196 (2 files) | `ROM5/0/15.DAT` to `ROM5/0/16.DAT` | 11208560 to 13770960 |
| 198–199 (2 files) | `ROM5/0/18.DAT` to `ROM5/0/19.DAT` | 10997632 to 14591856 |
| 201 | `ROM/0/121.DAT` | 11404832 |
| 203–207 (5 files) | `ROM/0/102.DAT` to `ROM/0/124.DAT` | 9335568 to 13149840 |
| 211 | `ROM/0/72.DAT` | 11132416 |
| 213 | `ROM2/0/0.DAT` | 8108064 |
| 215–216 (2 files) | `ROM/0/127.DAT` to `ROM/1/0.DAT` | 10507600 to 10812144 |
| 218 | `ROM/0/71.DAT` | 11490992 |
| 220 | `ROM/1/2.DAT` | 12185616 |
| 223–224 (2 files) | `ROM2/0/4.DAT` to `ROM2/0/5.DAT` | 12691136 to 13108352 |
| 226 | `ROM/0/58.DAT` | 12405488 |
| 230 | `ROM2/12/107.DAT` | 14711984 |
| 234 | `ROM2/12/108.DAT` | 10795984 |
| 236 | `ROM5/0/21.DAT` | 10117888 |
| 239–241 (3 files) | `ROM/1/6.DAT` to `ROM/1/7.DAT` | 5943504 to 10936064 |
| 243 | `ROM/0/88.DAT` | 10953328 |
| 245 | `ROM/0/104.DAT` | 11274112 |
| 249 | `ROM/0/99.DAT` | 11509952 |
| 251 | `ROM/0/63.DAT` | 10619504 |
| 253 | `ROM2/0/8.DAT` | 10025392 |
| 259–260 (2 files) | `ROM2/0/10.DAT` to `ROM2/12/110.DAT` | 8493552 to 8811040 |
| 266–267 (2 files) | `ROM/1/10.DAT` to `ROM/0/108.DAT` | 5004992 to 8034752 |
| 269 | `ROM/0/65.DAT` | 10296880 |
| 272 | `ROM/1/11.DAT` | 7312080 |
| 276 | `ROM2/0/15.DAT` | 9812432 |
| 281 | `ROM2/12/115.DAT` | 6132256 |
| 285–286 (2 files) | `ROM2/12/116.DAT` to `ROM2/12/117.DAT` | 8216096 to 8739120 |
| 305 | `ROM2/0/20.DAT` | 10153856 |
| 311 | `ROM2/0/23.DAT` | 6379744 |
| 316–317 (2 files) | `ROM/254/8.DAT` to `ROM/254/9.DAT` | 10095184 to 10465824 |
| 330–332 (3 files) | `ROM/1/31.DAT` to `ROM/0/113.DAT` | 6403008 to 9838800 |
| 334–337 (4 files) | `ROM/1/34.DAT` to `ROM/1/37.DAT` | 8772608 to 9550176 |
| 340–341 (2 files) | `ROM/0/80.DAT` to `ROM/0/81.DAT` | 8287312 to 9281824 |
| 344 | `ROM/1/40.DAT` | 8691776 |
| 346 | `ROM/1/42.DAT` | 9914576 |
| 348–352 (5 files) | `ROM/1/43.DAT` to `ROM2/0/27.DAT` | 6308816 to 7871472 |
| 354 | `ROM/258/112.DAT` | 11996304 |
| 643 | `ROM3/0/50.DAT` | 5953232 |
| 646 | `ROM3/3/83.DAT` | 10780304 |
| 684 | `ROM9/5/48.DAT` | 6255408 |
| 83791 | `ROM/309/10.DAT` | 7957280 |
| 83891–83904 (14 files) | `ROM9/0/3.DAT` to `ROM9/0/16.DAT` | 6977344 to 13424032 |
| 83907–83908 (2 files) | `ROM9/0/19.DAT` to `ROM9/0/20.DAT` | 8353280 to 9815376 |
| 83913 | `ROM/375/123.DAT` | 7792224 |
| 83915–83917 (3 files) | `ROM/309/10.DAT` to `ROM/315/102.DAT` | 4711536 to 7957280 |
| 83920 | `ROM/306/54.DAT` | 7420560 |
| 83924 | `ROM/337/59.DAT` | 13027936 |
| 83926–83930 (5 files) | `ROM/342/73.DAT` to `ROM/355/3.DAT` | 3138192 to 12242944 |

</details>
<!-- xidats:generated:end files -->
