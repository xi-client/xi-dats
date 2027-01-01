# Effect geometry (chunk type 0x1F)

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **Files** | 9742 files under 10203 file IDs, from 0 to 109133 (see the [catalogue](../Catalog/README.md)) |
| **Size range** | 848 to 15495456 bytes |
| **Chunks** | 71841 |
<!-- xidats:generated:end info -->

## What it is

This chunk holds triangles for model effects, including distorted and specular effects.
A vertex is one triangle corner; every three consecutive vertices make one triangle, without an index array.
The client prepares the geometry and resolves its [texture](Chunk_20.md) names when registering the resource.
Effect elements draw it and project its positions to find screen bounds.
The chunk lives inside a [resource container](../Basics/ResourceContainer.md).

## Layout

Offsets start at the payload, after the shared 16-byte resource header.
Integers are little-endian; floats are IEEE 754 binary32.

```cpp
#include <stdint.h>
#pragma pack(push, 1)
struct GeometryHeader {         // 8 bytes
    uint16_t radiusAndMode;     // +0x00; radius in bits 4..15
    uint16_t flags;             // +0x02
    uint8_t textureCount;       // +0x04
    uint8_t trailingCount;      // +0x05
    uint16_t triangleCount;     // +0x06
};
struct GroupCount {
    uint16_t triangles;         // +0x00
};
struct TextureReference {
    char key[16];              // +0x00
};
struct GeometryVertex {        // 36 bytes
    float position[3];         // +0x00; x, y, z
    float normal[3];           // +0x0C; x, y, z
    uint32_t color;            // +0x18; B, G, R, A bytes
    float uv[2];               // +0x1C; u, v
};
struct StoredByte {
    uint8_t value;             // +0x00; skipped regions and tail
};
#pragma pack(pop)
```

Let `n = textureCount`, `c = n + trailingCount`, and `m = radiusAndMode & 15`.
The group table starts at byte 8 and contains `c` words.
For modes 5 and 6, the reference start is `8 + 2*(c - c%4 + (c%4 ? 3 : 0))`.
Mode 7 uses the same start when `n != 0`, and byte 8 when `n == 0`.
Other modes reserve four count words at bytes 8..15 and four references at bytes 16..79.
Their vertices start at byte 80; modes 5..7 place vertices immediately after `n` references.
There are `3*triangleCount` vertex records.
Preserve skipped count bytes, unused fixed reference slots, and all bytes after the vertex array.

### Mode conversion

Before computing radius or copying vertices, the client can change mode 5 or 6 to mode 7.
With textures, conversion occurs when the first `n` count words sum to more than `3*triangleCount`.
Without textures, conversion occurs if any first-three normal length lies outside 0.1..2, or any corresponding position or UV is nonfinite.
The test uses the original vertex start; after conversion, recompute reference and vertex starts.
In the files, two mode-6 chunks convert; both have no textures.
For mode 7 without textures, the count-table, reference-workspace, and vertex views start together at byte 8.
The client stores its vertex-buffer pointer in the reference workspace after copying vertices.

## Fields

These values cover 71,841 chunks in 9,742 physical DAT files addressed by file IDs.
Vertex ranges use the client-selected layout after mode conversion.
No float field contains infinity.
Only `position.y` and the three normal components contain NaN; all other float components are finite.
The layout accounts for all 442,070,176 payload bytes; four count-table bytes also belong to the overlapping vertex view.
Counts and radius use integer steps of one; radius uses the position coordinate unit.
Reference and vertex byte offsets are aligned to 2 bytes.
Positions and float normals use binary32 precision rather than a fixed coordinate grid; normals and UVs are dimensionless.

### GeometryHeader

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `radiusAndMode` | `uint16_t` | Low nibble selects layout; upper 12 bits store a radius, initially zero. | Modes below; stored radius `0`. |
| 0x02 | `flags` | `uint16_t` | Runtime initialization and alpha-test flags. | Bit flags: each number is the sum of the masks of the bits that are on. `0` (71,841) on disk has no masks; bits below. |
| 0x04 | `textureCount` | `uint8_t` | Number of texture references and textured triangle groups. | `0`; `1`; `2`; `3`; `5`; `6`; `8`; `10`; `13` |
| 0x05 | `trailingCount` | `uint8_t` | Presence of an extra untextured group. | `0` (68,465); `1` (3,376) |
| 0x06 | `triangleCount` | `uint16_t` | Total triangles; three vertices each. | 1 to 8774 |

| Mode | Meaning | Chunks on disk |
|---|---|---|
| 0 | Fixed four-group, four-reference prefix. | 0 |
| 1 | Fixed four-group, four-reference prefix. | 0 |
| 2 | Fixed four-group, four-reference prefix. | 0 |
| 3 | Fixed four-group, four-reference prefix. | 234 |
| 4 | Fixed four-group, four-reference prefix. | 0 |
| 5 | Packed count and reference tables. | 80 |
| 6 | Packed count and reference tables. | 71,527 |
| 7 | Packed tables; zero textures use the overlapping byte-8 view. | 0 |
| 8 | Fixed four-group, four-reference prefix. | 0 |
| 9 | Fixed four-group, four-reference prefix. | 0 |
| 10 | Fixed four-group, four-reference prefix. | 0 |
| 11 | Fixed four-group, four-reference prefix. | 0 |
| 12 | Fixed four-group, four-reference prefix. | 0 |
| 13 | Fixed four-group, four-reference prefix. | 0 |
| 14 | Fixed four-group, four-reference prefix. | 0 |
| 15 | Fixed four-group, four-reference prefix. | 0 |

The client accepts every low-nibble value through these layout branches; mode 7 occurs only after conversion in the files.

| Bit | Mask | Meaning | Records set on disk |
|---|---|---|---|
| 0 | 0x0001 | Enables alpha test: keep alpha greater than 96. | 0 |
| 7 | 0x0080 | Initialization latch: either latch skips preparation; preparation sets both. | 0 |
| 15 | 0x8000 | Initialization latch: either latch skips preparation; preparation sets both. | 0 |
| 1..6, 8..14 | 0x7F7E | Never set, not used by the client. | Not interpreted by current client geometry paths. Only bit 0 and initialization bits 7 and 15 control behavior; these other bits are preserved. |

Preparation sets both initialization latches.
The computed radius is half the position bounding-box diagonal, plus one, truncated and capped at 4095.
Modes 5 and 6 share the packed layout; mode 7 also permits the zero-texture overlap described above.
Modes outside 5..7 use the fixed prefix, including the stored mode 3.

### GroupCount

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `triangles` | `uint16_t` | Triangles in one group; rendering advances three vertices per triangle. | 1 to 3974 |

The ordinary draw path draws textured groups first, then all remaining triangles when `trailingCount` is nonzero.
The distortion path can use the trailing count word directly.
For packed geometry without textures, distortion processing skips two initial projection vertices and can omit the first triangle.
Group counts need not sum to the total triangle count.

### TextureReference

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `key` | `char[16]` | Fixed-width texture lookup key; spaces are significant. | 16 bytes; no NUL terminator required; 27,939 distinct keys; raw lookup bytes; the client compares bytes without text decoding; byte values 32 to 146; preserve space padding. |

Resolution uses the full key, with a fallback comparison of bytes 8..15.
It replaces the first four key bytes with a texture pointer; the first reference also receives a vertex-buffer pointer at byte 4.
Keep the on-disk key when saving an edited file.

### GeometryVertex

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `position` | `float[3]` | Position in model coordinates. | x: -120.426 to 120.426; y: -3.15027e+38 to 1.9008e+38; 12 NaN; 0 infinity; z: -3.91679e+30 to 3.32309e+28 |
| 0x0C | `normal` | `float[3]` | Surface direction used for lighting. | nx: -1.9739e+38 to 3.30621e+38; 15,252 NaN; 0 infinity; ny: -2.88114e+38 to 4.77699e+37; 15,238 NaN; 0 infinity; nz: -1.84094e+22 to 1.016; 15,232 NaN; 0 infinity |
| 0x18 | `color` | `uint32_t` | Diffuse color, packed as 0xAARRGGBB. | color: 0 to 4294967295 |
| 0x1C | `uv` | `float[2]` | Texture coordinates; one unit spans a full texture. | u: -0.164062 to 1.53596e+34; v: -9.85938 to 2.26359e+35 |

The indexed map-layer option doubles all four color bytes and saturates each at 255 before upload.
The GPU vertex format includes position, normal, diffuse color, and one texture-coordinate pair.
Each color channel ranges from 0 to 255 in the files.

### StoredByte

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `value` | `uint8_t` | Going by the values, exporter padding and leftover buffer bytes outside the selected count/reference/vertex spans; preserve verbatim. Nonzero examples include path, index, and float fragments. | 0 to 255; do not replace with zero. |

Skipped count-region bytes: 285,238; values 0 to 255.
Unused fixed reference slots: 11,440 bytes, always zero.
After the selected vertices, tail lengths are `0`; `2`; `6`; `8`; `10`; `14`; `16`; `20` bytes.
The tails contain 254,392 bytes; 106 are nonzero.

Unassigned DAT paths contain another 413 chunks in 57 files. They follow the same layout branches.

## Reading it

1. Walk the shared resource headers and select type 0x1F.
2. Read the eight-byte header and locate the original count, reference, and vertex regions.
3. Apply mode conversion, then locate the final vertex region.
4. Read texture keys and three vertices per triangle; preserve every skipped and trailing byte.

```python
import math
import struct
import sys

def geometry(p):
    packed, flags, n, extra, triangles = struct.unpack_from('<HHBBH', p)
    mode, count = packed & 15, n + extra
    refs = 8 + 2*(count if count % 4 == 0 else count-count % 4+3)
    if not 5 <= mode <= 7: refs = 16
    if mode == 7 and n == 0: refs = 8
    vertex = refs + 16*n if 5 <= mode <= 7 else 80
    if mode in (5, 6):
        promote = False
        if n:
            promote = sum(struct.unpack_from('<'+'H'*n, p, 8)) > 3*triangles
        else:
            for i in range(3):
                r = struct.unpack_from('<6fI2f', p, vertex+36*i)
                length = math.sqrt(sum(x*x for x in r[3:6]))
                if length > 2 or length < 0.1 or not all(
                        math.isfinite(r[j]) for j in (0, 1, 2, 7, 8)):
                    promote = True
        if promote:
            mode = 7
            if n == 0: refs = vertex = 8
    end = vertex + 108*triangles
    assert end <= len(p)
    return {'mode': mode, 'triangles': triangles, 'flags': flags,
            'radius': packed >> 4, 'payload': bytes(p),
            'groups': struct.unpack_from('<'+'H'*count, p, 8),
            'textures': [bytes(p[refs+16*i:refs+16*i+16]) for i in range(n)],
            'vertices': list(struct.iter_unpack('<6fI2f', p[vertex:end])),
            'tail': bytes(p[end:])}

def read(path):
    data = memoryview(open(path, 'rb').read())
    at = 0
    while at < len(data):
        word, = struct.unpack_from('<I', data, at+4)
        size = ((word >> 7) & 0x7ffff)*16
        assert size >= 16 and at+size <= len(data)
        if word & 127 == 0x1f:
            yield geometry(data[at+16:at+size])
        at += size

if __name__ == '__main__':
    for mesh in read(sys.argv[1]):
        print(mesh['mode'], mesh['triangles'], len(mesh['vertices']))
```

## Not known yet

- Physical scale of model coordinates after effect-element and world transforms; no fixed metre conversion has been established.
Going by the values, exporter padding and leftover buffer bytes outside the selected count/reference/vertex spans; preserve verbatim. Nonzero examples include path, index, and float fragments.
Not interpreted by current client geometry paths. Only bit 0 and initialization bits 7 and 15 control behavior; these other bits are preserved.
- Whether extreme normal and UV values are intentional source data; current loader behavior alone cannot establish author intent.

## Client functions

| Address | What it does with this data |
|---|---|
| `0x10071360` | Creates the geometry resource for type 0x1F. |
| `0x10071EF0` | Copies the complete chunk into the resource. |
| `0x1003FCB0` | Selects the zero-texture packed projection rule. |
| `0x1003FCD0` | Returns the packed radius. |
| `0x1003FCE0` | Returns the group count table. |
| `0x1003FCF0` | Locates texture references. |
| `0x1003FD70` | Locates vertices. |
| `0x1003FDA0` | Measures the position bounds. |
| `0x1003FEE0` | Converts modes, resolves textures, computes radius, and uploads vertices. |
| `0x100401C0` | Releases the vertex buffer and clears initialization latches. |
| `0x10040220` | Draws ordinary textured and untextured groups. |
| `0x10040670` | Draws distortion groups and applies the alpha-test flag. |
| `0x10040E20` | Projects model positions for screen bounds. |
| `0x10040FB0` | Projects effect-model positions for screen bounds. |
| `0x100412B0` | Draws geometry with specular texture stages. |
| `0x10043320` | Copies geometry and projects distorted texture coordinates. |
| `0x10075610` | Resolves texture keys in place. |

## Files

<!-- xidats:generated:begin files -->
<details><summary>Files</summary>

| File id | Path | Size (bytes) |
|---|---|---|
| 0 | `ROM/0/0.DAT` | 539776 |
| 101–105 (5 files) | `ROM3/0/0.DAT` to `ROM3/0/4.DAT` | 6384496 to 12421904 |
| 107–108 (2 files) | `ROM3/0/6.DAT` to `ROM3/0/7.DAT` | 8681120 to 14650688 |
| 111–112 (2 files) | `ROM3/0/10.DAT` to `ROM3/0/11.DAT` | 10980896 to 11400768 |
| 115 | `ROM/240/106.DAT` | 11248032 |
| 127–128 (2 files) | `ROM3/0/26.DAT` to `ROM3/0/27.DAT` | 7500608 to 7619872 |
| 144–148 (5 files) | `ROM3/5/7.DAT` to `ROM4/0/2.DAT` | 7350544 to 10603376 |
| 150–199 (50 files) | `ROM4/0/3.DAT` to `ROM5/0/19.DAT` | 4745680 to 15495456 |
| 203 | `ROM/0/102.DAT` | 11164496 |
| 207 | `ROM/0/124.DAT` | 9335568 |
| 213–214 (2 files) | `ROM2/0/0.DAT` to `ROM2/0/1.DAT` | 8108064 to 12091360 |
| 221 | `ROM2/0/2.DAT` | 13245824 |
| 227–229 (3 files) | `ROM/1/3.DAT` to `ROM5/0/20.DAT` | 4170784 to 7760896 |
| 232–233 (2 files) | `ROM/240/108.DAT` to `ROM9/0/22.DAT` | 9859952 to 10203216 |
| 236–238 (3 files) | `ROM5/0/21.DAT` to `ROM5/0/23.DAT` | 9314192 to 11150208 |
| 255–258 (4 files) | `ROM5/0/24.DAT` to `ROM/1/9.DAT` | 5804480 to 9873664 |
| 260 | `ROM2/12/110.DAT` | 8493552 |
| 263–264 (2 files) | `ROM2/12/111.DAT` to `ROM5/0/26.DAT` | 3321520 to 9974464 |
| 270–271 (2 files) | `ROM2/0/12.DAT` to `ROM5/0/27.DAT` | 4051136 to 9378800 |
| 275 | `ROM5/0/28.DAT` | 10169168 |
| 279 | `ROM2/0/16.DAT` | 5752000 |
| 282 | `ROM5/0/29.DAT` | 12176000 |
| 284–285 (2 files) | `ROM/1/13.DAT` to `ROM2/12/116.DAT` | 8739120 to 9800656 |
| 289 | `ROM9/0/22.DAT` | 9859952 |
| 296 | `ROM/1/16.DAT` | 10756320 |
| 299 | `ROM5/0/31.DAT` | 1766160 |
| 304–305 (2 files) | `ROM/1/18.DAT` to `ROM2/0/20.DAT` | 8160976 to 10153856 |
| 311 | `ROM2/0/23.DAT` | 6379744 |
| 314–329 (16 files) | `ROM4/0/33.DAT` to `ROM/373/34.DAT` | 1342112 to 13200400 |
| 336 | `ROM/1/36.DAT` | 8772608 |
| 340 | `ROM/0/80.DAT` | 8287312 |
| 345 | `ROM/1/41.DAT` | 8804400 |
| 348 | `ROM/1/43.DAT` | 7822896 |
| 353–355 (3 files) | `ROM/258/111.DAT` to `ROM/258/113.DAT` | 6865888 to 11996304 |
| 359–369 (11 files) | `ROM/1/48.DAT` to `ROM/1/58.DAT` | 730304 to 1402336 |
| 371 | `ROM/1/60.DAT` | 883072 |
| 374–388 (15 files) | `ROM/1/61.DAT` to `ROM/1/23.DAT` | 1002272 to 1561040 |
| 391 | `ROM/1/47.DAT` | 745872 |
| 393–409 (17 files) | `ROM/1/75.DAT` to `ROM/1/91.DAT` | 595216 to 1400928 |
| 411 | `ROM/1/93.DAT` | 1060864 |
| 415–423 (9 files) | `ROM/1/94.DAT` to `ROM/1/102.DAT` | 349184 to 1458672 |
| 426–433 (8 files) | `ROM/1/103.DAT` to `ROM/1/110.DAT` | 1376608 to 1621856 |
| 435–444 (10 files) | `ROM/1/111.DAT` to `ROM/1/120.DAT` | 1356064 to 1580624 |
| 449–459 (11 files) | `ROM/1/121.DAT` to `ROM/2/3.DAT` | 923056 to 1636464 |
| 461 | `ROM/2/5.DAT` | 1514832 |
| 464–469 (6 files) | `ROM/2/6.DAT` to `ROM/2/11.DAT` | 319184 to 1469696 |
| 479–493 (15 files) | `ROM/2/18.DAT` to `ROM/2/32.DAT` | 801744 to 1427392 |
| 495–499 (5 files) | `ROM/2/34.DAT` to `ROM/2/38.DAT` | 701456 to 840448 |
| 501–506 (6 files) | `ROM/2/39.DAT` to `ROM/2/44.DAT` | 863648 to 1314752 |
| 508–513 (6 files) | `ROM/2/46.DAT` to `ROM/2/51.DAT` | 901408 to 1343248 |
| 516–524 (9 files) | `ROM/2/52.DAT` to `ROM/2/60.DAT` | 379296 to 1408176 |
| 528 | `ROM/2/64.DAT` | 929424 |
| 532 | `ROM/2/66.DAT` | 1347040 |
| 534 | `ROM/2/68.DAT` | 1347040 |
| 536 | `ROM/2/70.DAT` | 1353344 |
| 538–541 (4 files) | `ROM/2/72.DAT` to `ROM/2/75.DAT` | 858384 to 1250768 |
| 543–552 (10 files) | `ROM/2/76.DAT` to `ROM/2/85.DAT` | 905216 to 1506608 |
| 554–566 (13 files) | `ROM/2/86.DAT` to `ROM/2/98.DAT` | 795344 to 1481696 |
| 568–569 (2 files) | `ROM/2/99.DAT` to `ROM/2/100.DAT` | 1255920 to 1286080 |
| 571–577 (7 files) | `ROM/2/102.DAT` to `ROM/2/108.DAT` | 341184 to 830768 |
| 580–582 (3 files) | `ROM/2/109.DAT` to `ROM/2/111.DAT` | 1325856 to 1394032 |
| 584–585 (2 files) | `ROM/2/113.DAT` to `ROM/2/114.DAT` | 653904 to 1350496 |
| 587–591 (5 files) | `ROM/2/115.DAT` to `ROM/2/119.DAT` | 1182608 to 1328256 |
| 593 | `ROM/2/121.DAT` | 654352 |
| 595–598 (4 files) | `ROM/2/122.DAT` to `ROM/2/125.DAT` | 820208 to 821520 |
| 614–615 (2 files) | `ROM2/0/36.DAT` to `ROM2/0/37.DAT` | 754576 to 1163104 |
| 659–671 (13 files) | `ROM4/5/7.DAT` to `ROM4/0/50.DAT` | 652592 to 5253200 |
| 674–678 (5 files) | `ROM4/4/123.DAT` to `ROM4/4/127.DAT` | 1008960 to 1523136 |
| 684 | `ROM9/5/48.DAT` | 6255408 |
| 693 | `ROM9/6/116.DAT` | 1801616 |
| 1308–1316 (9 files) | `ROM/97/58.DAT` to `ROM/97/66.DAT` | 76720 to 513472 |
| 1351 | `ROM/3/25.DAT` | 77120 |
| 1353–1355 (3 files) | `ROM/3/27.DAT` to `ROM/3/29.DAT` | 34624 to 95936 |
| 1357 | `ROM/142/100.DAT` | 134928 |
| 1428 | `ROM/3/102.DAT` | 256480 |
| 1500–1501 (2 files) | `ROM/4/46.DAT` to `ROM/4/47.DAT` | 317968 to 340736 |
| 1513 | `ROM/4/59.DAT` | 267984 |
| 1515 | `ROM/4/61.DAT` | 410880 |
| 1521 | `ROM/4/67.DAT` | 472256 |
| 1525 | `ROM/4/71.DAT` | 281952 |
| 1527 | `ROM/4/73.DAT` | 298752 |
| 1531 | `ROM/4/77.DAT` | 363408 |
| 1589 | `ROM/259/11.DAT` | 571296 |
| 1598 | `ROM/151/84.DAT` | 50896 |
| 1602 | `ROM/95/68.DAT` | 263424 |
| 1614–1615 (2 files) | `ROM/97/80.DAT` to `ROM/97/80.DAT` | 72768 to 72768 |
| 1621–1625 (5 files) | `ROM4/7/116.DAT` to `ROM/154/107.DAT` | 262224 to 375072 |
| 1627 | `ROM/142/93.DAT` | 59792 |
| 1641 | `ROM/249/50.DAT` | 502976 |
| 1643 | `ROM4/7/119.DAT` | 502976 |
| 1673 | `ROM/5/39.DAT` | 277936 |
| 1675 | `ROM/5/39.DAT` | 277936 |
| 1689–1690 (2 files) | `ROM/5/47.DAT` to `ROM/97/12.DAT` | 771200 to 800016 |
| 1706 | `ROM/258/56.DAT` | 400720 |
| 1736–1743 (8 files) | `ROM/5/71.DAT` to `ROM/5/78.DAT` | 76816 to 219568 |
| 1817 | `ROM/288/85.DAT` | 1300432 |
| 1908–1911 (4 files) | `ROM/258/58.DAT` to `ROM/146/70.DAT` | 2063968 to 2064032 |
| 2024–2034 (11 files) | `ROM/130/95.DAT` to `ROM/130/105.DAT` | 182016 to 358480 |
| 2059 | `ROM/130/107.DAT` | 284016 |
| 2064–2065 (2 files) | `ROM/128/82.DAT` to `ROM/128/83.DAT` | 299648 to 400992 |
| 2067 | `ROM/128/85.DAT` | 280480 |
| 2069 | `ROM/128/87.DAT` | 287312 |
| 2078–2079 (2 files) | `ROM/123/9.DAT` to `ROM/123/10.DAT` | 72832 to 874704 |
| 2083 | `ROM/172/74.DAT` | 1850944 |
| 2089–2091 (3 files) | `ROM/7/80.DAT` to `ROM/97/86.DAT` | 514432 to 769680 |
| 2099 | `ROM/97/75.DAT` | 929104 |
| 2120 | `ROM/7/101.DAT` | 293424 |
| 2260–2262 (3 files) | `ROM/8/113.DAT` to `ROM/92/102.DAT` | 86496 to 86528 |
| 2265–2269 (5 files) | `ROM/174/64.DAT` to `ROM/241/93.DAT` | 89120 to 89152 |
| 2278 | `ROM/142/99.DAT` | 166288 |
| 2296 | `ROM/156/110.DAT` | 70064 |
| 2345 | `ROM/262/101.DAT` | 70448 |
| 2356–2363 (8 files) | `ROM/130/119.DAT` to `ROM/130/126.DAT` | 133264 to 216512 |
| 2372–2373 (2 files) | `ROM3/10/31.DAT` to `ROM3/10/32.DAT` | 1194176 to 3695280 |
| 2377–2380 (4 files) | `ROM3/9/83.DAT` to `ROM/258/109.DAT` | 46784 to 2060336 |
| 2402–2408 (7 files) | `ROM3/5/31.DAT` to `ROM3/5/37.DAT` | 41280 to 303952 |
| 2410–2417 (8 files) | `ROM3/5/38.DAT` to `ROM3/9/38.DAT` | 278400 to 696608 |
| 2419–2424 (6 files) | `ROM3/9/39.DAT` to `ROM3/9/43.DAT` | 521616 to 690608 |
| 2426–2435 (10 files) | `ROM3/9/44.DAT` to `ROM3/8/15.DAT` | 504288 to 705424 |
| 2437–2444 (8 files) | `ROM3/8/16.DAT` to `ROM3/9/51.DAT` | 504256 to 705312 |
| 2451–2452 (2 files) | `ROM3/10/36.DAT` to `ROM/258/59.DAT` | 1422000 to 1422272 |
| 2454 | `ROM3/10/39.DAT` | 1638336 |
| 2457–2458 (2 files) | `ROM/258/61.DAT` to `ROM/258/62.DAT` | 641264 to 641264 |
| 2461–2469 (9 files) | `ROM3/10/46.DAT` to `ROM/258/63.DAT` | 38544 to 38576 |
| 2479–2481 (3 files) | `ROM/150/14.DAT` to `ROM/150/16.DAT` | 514768 to 956912 |
| 2507 | `ROM/156/25.DAT` | 1180800 |
| 2540–2541 (2 files) | `ROM/148/93.DAT` to `ROM/148/94.DAT` | 252384 to 307840 |
| 2543 | `ROM/148/96.DAT` | 331104 |
| 2547–2548 (2 files) | `ROM/148/99.DAT` to `ROM/148/100.DAT` | 107744 to 302656 |
| 2566 | `ROM/156/32.DAT` | 2390096 |
| 2613–2614 (2 files) | `ROM/161/2.DAT` to `ROM/161/3.DAT` | 72816 to 145200 |
| 2636 | `ROM/158/9.DAT` | 17472 |
| 2639 | `ROM/157/56.DAT` | 112368 |
| 2667–2678 (12 files) | `ROM3/10/66.DAT` to `ROM3/10/77.DAT` | 986336 to 1025152 |
| 2682 | `ROM/222/24.DAT` | 17760 |
| 2687–2692 (6 files) | `ROM/170/57.DAT` to `ROM/170/62.DAT` | 204224 to 273584 |
| 2800–3087 (288 files) | `ROM/10/8.DAT` to `ROM/263/47.DAT` | 7680 to 291568 |
| 3089–3280 (192 files) | `ROM/168/3.DAT` to `ROM/13/22.DAT` | 16288 to 456672 |
| 3282–3306 (25 files) | `ROM/196/88.DAT` to `ROM/13/31.DAT` | 28736 to 123664 |
| 3308 | `ROM/13/33.DAT` | 119760 |
| 3311–3312 (2 files) | `ROM/13/36.DAT` to `ROM/92/108.DAT` | 38448 to 41168 |
| 3400–3415 (16 files) | `ROM/97/97.DAT` to `ROM/97/112.DAT` | 42480 to 269424 |
| 3418–3703 (286 files) | `ROM/159/62.DAT` to `ROM/289/42.DAT` | 15904 to 371424 |
| 3705–3738 (34 files) | `ROM/306/50.DAT` to `ROM/318/51.DAT` | 19440 to 232320 |
| 3740–3815 (76 files) | `ROM/321/65.DAT` to `ROM/361/69.DAT` | 44672 to 446896 |
| 3818–3819 (2 files) | `ROM/373/57.DAT` to `ROM/373/58.DAT` | 75504 to 77792 |
| 3901–3915 (15 files) | `ROM/13/39.DAT` to `ROM/13/53.DAT` | 17248 to 199360 |
| 3917–4405 (489 files) | `ROM/13/55.DAT` to `ROM/118/118.DAT` | 13008 to 404912 |
| 4412–4418 (7 files) | `ROM/15/89.DAT` to `ROM/15/95.DAT` | 28352 to 67536 |
| 4420–4434 (15 files) | `ROM/15/97.DAT` to `ROM/15/111.DAT` | 8448 to 52192 |
| 4436 | `ROM/15/113.DAT` | 32000 |
| 4438–4452 (15 files) | `ROM/15/115.DAT` to `ROM/16/1.DAT` | 28848 to 71040 |
| 4492–4613 (122 files) | `ROM/92/109.DAT` to `ROM/198/2.DAT` | 18864 to 380736 |
| 4615–4698 (84 files) | `ROM/212/27.DAT` to `ROM/287/40.DAT` | 23712 to 346112 |
| 4700–4751 (52 files) | `ROM/287/24.DAT` to `ROM/369/65.DAT` | 19264 to 331680 |
| 4912–4949 (38 files) | `ROM/16/41.DAT` to `ROM/92/100.DAT` | 10176 to 71440 |
| 4959–4965 (7 files) | `ROM/119/89.DAT` to `ROM/172/87.DAT` | 29424 to 149792 |
| 4968–5014 (47 files) | `ROM/131/10.DAT` to `ROM/16/76.DAT` | 17872 to 130784 |
| 5016–5027 (12 files) | `ROM/16/78.DAT` to `ROM/16/89.DAT` | 6000 to 80800 |
| 5029–5036 (8 files) | `ROM/16/91.DAT` to `ROM/16/98.DAT` | 15536 to 275632 |
| 5038–5042 (5 files) | `ROM/16/100.DAT` to `ROM/95/83.DAT` | 7200 to 53760 |
| 5044–5075 (32 files) | `ROM/95/85.DAT` to `ROM2/23/99.DAT` | 10800 to 103664 |
| 5077–5094 (18 files) | `ROM2/23/101.DAT` to `ROM2/23/118.DAT` | 6784 to 275088 |
| 5098–5111 (14 files) | `ROM2/23/122.DAT` to `ROM2/23/106.DAT` | 42480 to 226464 |
| 5158–5191 (34 files) | `ROM3/8/30.DAT` to `ROM/173/111.DAT` | 92928 to 1072048 |
| 7419 | `ROM/266/123.DAT` | 81536 |
| 7575–7577 (3 files) | `ROM/263/76.DAT` to `ROM/263/78.DAT` | 78128 to 94160 |
| 7581 | `ROM/266/114.DAT` | 95712 |
| 7596 | `ROM/214/14.DAT` | 78384 |
| 8372 | `ROM/240/76.DAT` | 42960 |
| 8866 | `ROM/376/38.DAT` | 25200 |
| 8875 | `ROM/352/99.DAT` | 45216 |
| 8886–8889 (4 files) | `ROM/272/122.DAT` to `ROM/272/125.DAT` | 25232 to 34912 |
| 9519–9526 (8 files) | `ROM/272/126.DAT` to `ROM/273/5.DAT` | 23888 to 38976 |
| 9567–9569 (3 files) | `ROM/376/39.DAT` to `ROM/376/41.DAT` | 23840 to 28240 |
| 10061–10063 (3 files) | `ROM/32/45.DAT` to `ROM/123/14.DAT` | 111536 to 127872 |
| 10073–10083 (11 files) | `ROM/259/82.DAT` to `ROM/338/97.DAT` | 87984 to 566512 |
| 10595 | `ROM/266/124.DAT` | 80064 |
| 10751–10753 (3 files) | `ROM/263/79.DAT` to `ROM/263/81.DAT` | 78096 to 95920 |
| 10757 | `ROM/266/115.DAT` | 97488 |
| 10772 | `ROM/214/73.DAT` | 77968 |
| 11548 | `ROM/240/77.DAT` | 42160 |
| 12042 | `ROM/376/42.DAT` | 25200 |
| 12051 | `ROM/352/100.DAT` | 45216 |
| 12062–12065 (4 files) | `ROM/273/70.DAT` to `ROM/273/73.DAT` | 25232 to 34912 |
| 12695–12702 (8 files) | `ROM/273/74.DAT` to `ROM/273/81.DAT` | 23888 to 37184 |
| 12743–12745 (3 files) | `ROM/376/43.DAT` to `ROM/376/45.DAT` | 23840 to 28112 |
| 13237–13239 (3 files) | `ROM/37/18.DAT` to `ROM/123/23.DAT` | 123424 to 133808 |
| 13249–13259 (11 files) | `ROM/259/85.DAT` to `ROM/338/100.DAT` | 87984 to 578592 |
| 13771 | `ROM/266/125.DAT` | 82560 |
| 13927–13929 (3 files) | `ROM/263/82.DAT` to `ROM/263/84.DAT` | 79392 to 96208 |
| 13933 | `ROM/266/116.DAT` | 97888 |
| 13948 | `ROM/214/90.DAT` | 79888 |
| 14724 | `ROM/240/78.DAT` | 43264 |
| 15218 | `ROM/376/46.DAT` | 25200 |
| 15227 | `ROM/352/101.DAT` | 45216 |
| 15238–15241 (4 files) | `ROM/273/82.DAT` to `ROM/273/85.DAT` | 25232 to 34912 |
| 15871–15878 (8 files) | `ROM/273/86.DAT` to `ROM/273/93.DAT` | 23888 to 39488 |
| 15919–15921 (3 files) | `ROM/376/47.DAT` to `ROM/376/49.DAT` | 23840 to 29072 |
| 16413–16415 (3 files) | `ROM/41/119.DAT` to `ROM/123/32.DAT` | 123968 to 138528 |
| 16425–16435 (11 files) | `ROM/259/88.DAT` to `ROM/338/103.DAT` | 87984 to 590016 |
| 16947 | `ROM/266/126.DAT` | 79552 |
| 17103–17105 (3 files) | `ROM/263/85.DAT` to `ROM/263/87.DAT` | 76768 to 95872 |
| 17109 | `ROM/266/117.DAT` | 97568 |
| 17124 | `ROM/214/101.DAT` | 79808 |
| 17900 | `ROM/240/79.DAT` | 42576 |
| 18394 | `ROM/376/50.DAT` | 25200 |
| 18403 | `ROM/352/102.DAT` | 45216 |
| 18414–18417 (4 files) | `ROM/273/94.DAT` to `ROM/273/97.DAT` | 25232 to 34912 |
| 19047–19054 (8 files) | `ROM/273/98.DAT` to `ROM/273/105.DAT` | 23888 to 36544 |
| 19095–19097 (3 files) | `ROM/376/51.DAT` to `ROM/376/53.DAT` | 23840 to 28368 |
| 19589–19591 (3 files) | `ROM/46/80.DAT` to `ROM/123/41.DAT` | 124896 to 135680 |
| 19601–19611 (11 files) | `ROM/259/91.DAT` to `ROM/338/106.DAT` | 87984 to 576704 |
| 20123 | `ROM/266/127.DAT` | 59904 |
| 20279–20281 (3 files) | `ROM/263/88.DAT` to `ROM/263/90.DAT` | 56400 to 80720 |
| 20285 | `ROM/266/118.DAT` | 82768 |
| 20300 | `ROM/214/109.DAT` | 58704 |
| 21076 | `ROM/240/80.DAT` | 36880 |
| 21570 | `ROM/376/54.DAT` | 25200 |
| 21579 | `ROM/352/103.DAT` | 45216 |
| 21590–21593 (4 files) | `ROM/273/106.DAT` to `ROM/273/109.DAT` | 25232 to 34912 |
| 22223–22230 (8 files) | `ROM/273/110.DAT` to `ROM/273/117.DAT` | 23888 to 36992 |
| 22271–22273 (3 files) | `ROM/376/55.DAT` to `ROM/376/57.DAT` | 23840 to 27984 |
| 22765–22767 (3 files) | `ROM/51/42.DAT` to `ROM/123/50.DAT` | 103024 to 115648 |
| 22777–22787 (11 files) | `ROM/259/94.DAT` to `ROM/338/109.DAT` | 87984 to 561120 |
| 22989–22991 (3 files) | `ROM/51/76.DAT` to `ROM/123/59.DAT` | 103024 to 115648 |
| 23001–23011 (11 files) | `ROM/259/97.DAT` to `ROM/338/112.DAT` | 87984 to 561120 |
| 23523 | `ROM/267/0.DAT` | 81296 |
| 23679–23681 (3 files) | `ROM/263/91.DAT` to `ROM/263/93.DAT` | 79264 to 97184 |
| 23685 | `ROM/266/119.DAT` | 98784 |
| 23700 | `ROM/214/120.DAT` | 80224 |
| 24476 | `ROM/240/81.DAT` | 42432 |
| 24970 | `ROM/376/58.DAT` | 25200 |
| 24979 | `ROM/352/104.DAT` | 45216 |
| 24990–24993 (4 files) | `ROM/273/118.DAT` to `ROM/273/121.DAT` | 25232 to 34912 |
| 25623–25630 (8 files) | `ROM/273/122.DAT` to `ROM/274/1.DAT` | 23888 to 37504 |
| 25671–25673 (3 files) | `ROM/376/59.DAT` to `ROM/376/61.DAT` | 23840 to 28112 |
| 26165–26167 (3 files) | `ROM/56/46.DAT` to `ROM/123/68.DAT` | 131104 to 141632 |
| 26177–26187 (11 files) | `ROM/259/100.DAT` to `ROM/338/115.DAT` | 87984 to 599376 |
| 26699 | `ROM/267/1.DAT` | 85024 |
| 26855–26857 (3 files) | `ROM/263/94.DAT` to `ROM/263/96.DAT` | 81408 to 97024 |
| 26861 | `ROM/266/120.DAT` | 98352 |
| 26876 | `ROM/215/0.DAT` | 76720 |
| 27652 | `ROM/240/82.DAT` | 43104 |
| 28146 | `ROM/376/62.DAT` | 25200 |
| 28155 | `ROM/352/105.DAT` | 45216 |
| 28166–28169 (4 files) | `ROM/274/2.DAT` to `ROM/274/5.DAT` | 25232 to 34912 |
| 28799–28806 (8 files) | `ROM/274/6.DAT` to `ROM/274/13.DAT` | 23888 to 37184 |
| 28847–28849 (3 files) | `ROM/376/63.DAT` to `ROM/376/65.DAT` | 23840 to 28240 |
| 29341–29343 (3 files) | `ROM/61/13.DAT` to `ROM/123/77.DAT` | 132064 to 134288 |
| 29353–29363 (11 files) | `ROM/259/103.DAT` to `ROM/338/118.DAT` | 87984 to 593664 |
| 31004–31022 (19 files) | `ROM/62/113.DAT` to `ROM3/0/45.DAT` | 93824 to 1294400 |
| 31024–31025 (2 files) | `ROM4/4/106.DAT` to `ROM4/4/107.DAT` | 970000 to 1004352 |
| 32334–32336 (3 files) | `ROM/10/9.DAT` to `ROM/12/2.DAT` | 16592 to 53088 |
| 32454–32455 (2 files) | `ROM/71/39.DAT` to `ROM/71/40.DAT` | 256528 to 256576 |
| 32759 | `ROM/72/114.DAT` | 225744 |
| 33013 | `ROM/74/107.DAT` | 166816 |
| 33015 | `ROM/74/109.DAT` | 125456 |
| 33030 | `ROM/74/124.DAT` | 156192 |
| 33042–33045 (4 files) | `ROM/75/8.DAT` to `ROM/75/11.DAT` | 53776 to 152704 |
| 33047–33048 (2 files) | `ROM/75/13.DAT` to `ROM/75/14.DAT` | 182352 to 182768 |
| 33065 | `ROM/75/31.DAT` | 146688 |
| 33072–33073 (2 files) | `ROM/75/38.DAT` to `ROM/75/39.DAT` | 31792 to 46080 |
| 33081 | `ROM/75/47.DAT` | 142448 |
| 33086 | `ROM/75/52.DAT` | 34464 |
| 33096 | `ROM/75/62.DAT` | 74464 |
| 33101 | `ROM/75/67.DAT` | 105136 |
| 33106–33107 (2 files) | `ROM/75/72.DAT` to `ROM/75/73.DAT` | 44512 to 76672 |
| 33123–33124 (2 files) | `ROM/75/89.DAT` to `ROM/75/90.DAT` | 52880 to 91376 |
| 33126 | `ROM/75/92.DAT` | 31376 |
| 33130 | `ROM/75/96.DAT` | 54496 |
| 33132 | `ROM/75/98.DAT` | 52672 |
| 33134–33142 (9 files) | `ROM/75/100.DAT` to `ROM/75/108.DAT` | 88624 to 106144 |
| 33149–33152 (4 files) | `ROM/75/115.DAT` to `ROM/75/118.DAT` | 121264 to 177968 |
| 33227–33228 (2 files) | `ROM/76/29.DAT` to `ROM/76/30.DAT` | 82160 to 120560 |
| 33231–33408 (178 files) | `ROM/76/33.DAT` to `ROM/76/104.DAT` | 79712 to 698288 |
| 33410 | `ROM/76/106.DAT` | 210272 |
| 33412–33482 (71 files) | `ROM/76/108.DAT` to `ROM/76/29.DAT` | 30448 to 859504 |
| 33995–33996 (2 files) | `ROM/78/35.DAT` to `ROM/78/36.DAT` | 82160 to 125376 |
| 33999–34176 (178 files) | `ROM/78/39.DAT` to `ROM/78/110.DAT` | 82160 to 713520 |
| 34178 | `ROM/78/112.DAT` | 213104 |
| 34180–34250 (71 files) | `ROM/78/114.DAT` to `ROM/78/35.DAT` | 30448 to 899168 |
| 34763–34764 (2 files) | `ROM/80/31.DAT` to `ROM/80/32.DAT` | 82160 to 127520 |
| 34767–34944 (178 files) | `ROM/80/35.DAT` to `ROM/80/106.DAT` | 80016 to 730384 |
| 34946 | `ROM/80/108.DAT` | 212432 |
| 34948–35018 (71 files) | `ROM/80/110.DAT` to `ROM/80/31.DAT` | 30448 to 896976 |
| 35531–35532 (2 files) | `ROM/82/30.DAT` to `ROM/82/31.DAT` | 82160 to 129632 |
| 35535–35712 (178 files) | `ROM/82/34.DAT` to `ROM/82/105.DAT` | 82160 to 705120 |
| 35714 | `ROM/82/107.DAT` | 213424 |
| 35716–35786 (71 files) | `ROM/82/109.DAT` to `ROM/82/30.DAT` | 30448 to 874944 |
| 36299–36300 (2 files) | `ROM/84/26.DAT` to `ROM/84/27.DAT` | 82160 to 104144 |
| 36303–36480 (178 files) | `ROM/84/30.DAT` to `ROM/84/101.DAT` | 66032 to 679376 |
| 36482 | `ROM/84/103.DAT` | 213264 |
| 36484–36554 (71 files) | `ROM/84/105.DAT` to `ROM/84/26.DAT` | 30448 to 853184 |
| 37067–37068 (2 files) | `ROM/86/22.DAT` to `ROM/86/23.DAT` | 82160 to 121216 |
| 37071–37248 (178 files) | `ROM/86/26.DAT` to `ROM/86/97.DAT` | 82160 to 747648 |
| 37250 | `ROM/86/99.DAT` | 218928 |
| 37252–37322 (71 files) | `ROM/86/101.DAT` to `ROM/86/22.DAT` | 30448 to 908656 |
| 37835–37836 (2 files) | `ROM/88/18.DAT` to `ROM/88/19.DAT` | 82160 to 128128 |
| 37839–38016 (178 files) | `ROM/88/22.DAT` to `ROM/88/93.DAT` | 82160 to 722752 |
| 38018 | `ROM/88/95.DAT` | 223104 |
| 38020–38090 (71 files) | `ROM/88/97.DAT` to `ROM/88/18.DAT` | 30448 to 888960 |
| 38604 | `ROM/90/15.DAT` | 446816 |
| 38700 | `ROM/90/21.DAT` | 474144 |
| 38796 | `ROM/90/27.DAT` | 525392 |
| 38892 | `ROM/90/33.DAT` | 435312 |
| 38988 | `ROM/90/39.DAT` | 436816 |
| 39084 | `ROM/90/45.DAT` | 476656 |
| 39180 | `ROM/90/51.DAT` | 557760 |
| 39283–39290 (8 files) | `ROM/5/71.DAT` to `ROM/5/77.DAT` | 76816 to 219568 |
| 39319 | `ROM/143/68.DAT` | 173712 |
| 39351 | `ROM/143/69.DAT` | 182800 |
| 39383 | `ROM/143/70.DAT` | 239424 |
| 39415 | `ROM/143/71.DAT` | 194848 |
| 39447 | `ROM/143/72.DAT` | 241824 |
| 39479 | `ROM/143/73.DAT` | 211408 |
| 39511 | `ROM/143/74.DAT` | 183232 |
| 41258–41259 (2 files) | `ROM/273/6.DAT` to `ROM/273/7.DAT` | 39216 to 40912 |
| 42538–42539 (2 files) | `ROM/274/14.DAT` to `ROM/274/15.DAT` | 39216 to 40912 |
| 43818–43819 (2 files) | `ROM/274/19.DAT` to `ROM/274/20.DAT` | 39216 to 40912 |
| 45098–45099 (2 files) | `ROM/274/24.DAT` to `ROM/274/25.DAT` | 39216 to 40912 |
| 46378–46379 (2 files) | `ROM/274/29.DAT` to `ROM/274/30.DAT` | 39216 to 40912 |
| 47658–47659 (2 files) | `ROM/274/34.DAT` to `ROM/274/35.DAT` | 39216 to 40912 |
| 48938–48939 (2 files) | `ROM/274/39.DAT` to `ROM/274/40.DAT` | 39216 to 40912 |
| 49391–49530 (140 files) | `ROM/118/21.DAT` to `ROM/118/101.DAT` | 16592 to 341904 |
| 49532–49576 (45 files) | `ROM/159/64.DAT` to `ROM/363/35.DAT` | 16576 to 526512 |
| 50160–50310 (151 files) | `ROM/159/42.DAT` to `ROM/123/6.DAT` | 16592 to 370640 |
| 50316–50322 (7 files) | `ROM/128/12.DAT` to `ROM/128/18.DAT` | 30208 to 159984 |
| 50324–50325 (2 files) | `ROM/128/20.DAT` to `ROM/128/21.DAT` | 171888 to 173312 |
| 50327–50349 (23 files) | `ROM/128/23.DAT` to `ROM/128/45.DAT` | 30192 to 712816 |
| 50354–50384 (31 files) | `ROM/128/50.DAT` to `ROM/130/92.DAT` | 30192 to 184688 |
| 50387–50422 (36 files) | `ROM/135/103.DAT` to `ROM/142/65.DAT` | 30192 to 158880 |
| 50428–50429 (2 files) | `ROM/136/56.DAT` to `ROM/142/71.DAT` | 70000 to 70016 |
| 50436–50578 (143 files) | `ROM/136/57.DAT` to `ROM3/9/3.DAT` | 5808 to 336208 |
| 50580–50606 (27 files) | `ROM/249/101.DAT` to `ROM/249/115.DAT` | 41664 to 284608 |
| 50608–50640 (33 files) | `ROM/249/117.DAT` to `ROM/149/103.DAT` | 36080 to 289936 |
| 50645–50770 (126 files) | `ROM/151/31.DAT` to `ROM/158/79.DAT` | 30400 to 563200 |
| 50772–50803 (32 files) | `ROM/159/53.DAT` to `ROM4/5/116.DAT` | 62064 to 454224 |
| 50806–50868 (63 files) | `ROM/258/64.DAT` to `ROM/160/47.DAT` | 44368 to 343456 |
| 50870–50875 (6 files) | `ROM/250/55.DAT` to `ROM/250/60.DAT` | 110656 to 222992 |
| 50877–50885 (9 files) | `ROM4/7/33.DAT` to `ROM4/7/41.DAT` | 67536 to 280688 |
| 50888–50894 (7 files) | `ROM4/7/44.DAT` to `ROM4/7/50.DAT` | 67520 to 159600 |
| 50899–50908 (10 files) | `ROM/165/47.DAT` to `ROM4/7/67.DAT` | 130208 to 186816 |
| 50911–50917 (7 files) | `ROM4/7/70.DAT` to `ROM4/7/76.DAT` | 120864 to 213120 |
| 50920–50971 (52 files) | `ROM/161/35.DAT` to `ROM/169/6.DAT` | 49424 to 367680 |
| 50974–50986 (13 files) | `ROM/169/47.DAT` to `ROM/169/62.DAT` | 73408 to 377152 |
| 50989–51003 (15 files) | `ROM/169/65.DAT` to `ROM/169/102.DAT` | 30752 to 291520 |
| 51006–51016 (11 files) | `ROM/170/15.DAT` to `ROM/172/65.DAT` | 79888 to 233360 |
| 51018–51157 (140 files) | `ROM/173/41.DAT` to `ROM/262/125.DAT` | 47872 to 518944 |
| 51183–51204 (22 files) | `ROM/10/9.DAT` to `ROM/123/116.DAT` | 16592 to 496944 |
| 51206–51250 (45 files) | `ROM/128/52.DAT` to `ROM3/7/47.DAT` | 848 to 383600 |
| 51253–51288 (36 files) | `ROM3/9/5.DAT` to `ROM3/10/2.DAT` | 7536 to 434800 |
| 51290–51309 (20 files) | `ROM3/10/4.DAT` to `ROM/155/22.DAT` | 8960 to 426448 |
| 51311–51411 (101 files) | `ROM/155/24.DAT` to `ROM/166/111.DAT` | 6752 to 1570240 |
| 51413–51423 (11 files) | `ROM/168/20.DAT` to `ROM/169/84.DAT` | 2464 to 306720 |
| 51425–51433 (9 files) | `ROM/169/86.DAT` to `ROM/173/42.DAT` | 21520 to 200032 |
| 51436–51437 (2 files) | `ROM/170/96.DAT` to `ROM/170/97.DAT` | 47504 to 100048 |
| 51464 | `ROM/301/98.DAT` | 242928 |
| 51477–51478 (2 files) | `ROM/355/27.DAT` to `ROM/352/98.DAT` | 53024 to 104608 |
| 51502–51503 (2 files) | `ROM/184/107.DAT` to `ROM/184/108.DAT` | 88528 to 153856 |
| 51506–51508 (3 files) | `ROM/184/110.DAT` to `ROM/184/112.DAT` | 157424 to 163456 |
| 51546–51550 (5 files) | `ROM/198/30.DAT` to `ROM/259/31.DAT` | 68832 to 107696 |
| 51554–51556 (3 files) | `ROM/222/81.DAT` to `ROM/222/83.DAT` | 97552 to 144592 |
| 51608 | `ROM/226/13.DAT` | 40352 |
| 51612–51616 (5 files) | `ROM/220/13.DAT` to `ROM/220/17.DAT` | 41520 to 41520 |
| 51621 | `ROM/250/90.DAT` | 34400 |
| 51633 | `ROM/226/14.DAT` | 55552 |
| 51637–51642 (6 files) | `ROM/221/48.DAT` to `ROM/226/15.DAT` | 28464 to 173248 |
| 51645–51653 (9 files) | `ROM/75/100.DAT` to `ROM/75/108.DAT` | 88624 to 106144 |
| 51660–51663 (4 files) | `ROM/75/115.DAT` to `ROM/75/118.DAT` | 121264 to 177968 |
| 51796–51804 (9 files) | `ROM/184/39.DAT` to `ROM4/1/109.DAT` | 86160 to 314080 |
| 51812 | `ROM4/1/117.DAT` | 456608 |
| 51820 | `ROM4/1/125.DAT` | 81536 |
| 51838 | `ROM4/2/15.DAT` | 214064 |
| 51851–51874 (24 files) | `ROM4/2/28.DAT` to `ROM4/2/51.DAT` | 37952 to 45280 |
| 51891–51893 (3 files) | `ROM4/2/68.DAT` to `ROM4/2/70.DAT` | 656672 to 732768 |
| 51895–51896 (2 files) | `ROM4/7/124.DAT` to `ROM4/7/125.DAT` | 1116720 to 1154656 |
| 51934–51937 (4 files) | `ROM4/8/35.DAT` to `ROM4/8/38.DAT` | 1171056 to 2013120 |
| 51959–51961 (3 files) | `ROM4/12/1.DAT` to `ROM4/12/3.DAT` | 1299536 to 2106864 |
| 51972–51973 (2 files) | `ROM4/12/14.DAT` to `ROM4/12/15.DAT` | 1401248 to 1407728 |
| 51975–51976 (2 files) | `ROM4/12/17.DAT` to `ROM4/12/18.DAT` | 951440 to 970032 |
| 51999–52000 (2 files) | `ROM4/12/41.DAT` to `ROM4/12/42.DAT` | 1001184 to 1153504 |
| 52015–52016 (2 files) | `ROM/301/113.DAT` to `ROM/310/36.DAT` | 819968 to 825024 |
| 52020 | `ROM4/12/59.DAT` | 319104 |
| 52027 | `ROM/249/62.DAT` | 1607680 |
| 52069–52071 (3 files) | `ROM4/12/91.DAT` to `ROM4/12/92.DAT` | 1210736 to 1628912 |
| 52079 | `ROM4/12/99.DAT` | 1012176 |
| 52085–52087 (3 files) | `ROM4/12/104.DAT` to `ROM/172/67.DAT` | 65936 to 146576 |
| 52103–52104 (2 files) | `ROM/258/98.DAT` to `ROM/286/76.DAT` | 795632 to 795696 |
| 52113 | `ROM4/12/115.DAT` | 275968 |
| 52115–52120 (6 files) | `ROM/258/100.DAT` to `ROM/258/105.DAT` | 387552 to 520128 |
| 52124 | `ROM/239/127.DAT` | 4095296 |
| 52129 | `ROM4/12/122.DAT` | 1454672 |
| 52164–52165 (2 files) | `ROM4/13/8.DAT` to `ROM4/13/9.DAT` | 48128 to 48768 |
| 52191 | `ROM4/13/35.DAT` | 122896 |
| 52211–52226 (16 files) | `ROM/293/50.DAT` to `ROM/293/65.DAT` | 134880 to 210400 |
| 52267–52269 (3 files) | `ROM/280/7.DAT` to `ROM/286/105.DAT` | 642704 to 1446096 |
| 52271 | `ROM/162/110.DAT` | 572416 |
| 52276 | `ROM/162/115.DAT` | 586368 |
| 52281 | `ROM/162/120.DAT` | 634208 |
| 52286 | `ROM/162/125.DAT` | 559312 |
| 52353 | `ROM/268/11.DAT` | 4330432 |
| 52356–52358 (3 files) | `ROM/268/0.DAT` to `ROM/268/2.DAT` | 878448 to 892432 |
| 52363 | `ROM/268/7.DAT` | 278384 |
| 52367 | `ROM5/6/45.DAT` | 537216 |
| 52388–52389 (2 files) | `ROM/277/7.DAT` to `ROM/277/8.DAT` | 900832 to 925376 |
| 52391 | `ROM/277/10.DAT` | 1651680 |
| 52397 | `ROM/267/23.DAT` | 886048 |
| 52407 | `ROM5/6/85.DAT` | 615856 |
| 52431–52447 (17 files) | `ROM/262/110.DAT` to `ROM5/6/125.DAT` | 94864 to 1446048 |
| 52466 | `ROM5/7/16.DAT` | 1172048 |
| 52469–52470 (2 files) | `ROM/239/72.DAT` to `ROM/240/110.DAT` | 75824 to 3171424 |
| 52484–52485 (2 files) | `ROM5/7/34.DAT` to `ROM5/7/35.DAT` | 1518208 to 1621808 |
| 52490–52491 (2 files) | `ROM/280/31.DAT` to `ROM/284/14.DAT` | 884192 to 1219856 |
| 52496 | `ROM/286/110.DAT` | 884752 |
| 52500–52501 (2 files) | `ROM/258/48.DAT` to `ROM/258/49.DAT` | 549760 to 1187648 |
| 52503 | `ROM/258/51.DAT` | 400720 |
| 52505–52508 (4 files) | `ROM/250/69.DAT` to `ROM/240/109.DAT` | 879968 to 893952 |
| 52517–52524 (8 files) | `ROM/222/119.DAT` to `ROM5/9/35.DAT` | 91344 to 2167264 |
| 52590 | `ROM/222/16.DAT` | 197152 |
| 52595 | `ROM5/8/71.DAT` | 163504 |
| 52608–52617 (10 files) | `ROM5/8/84.DAT` to `ROM5/8/93.DAT` | 63728 to 189488 |
| 52620–52626 (7 files) | `ROM/250/54.DAT` to `ROM/218/92.DAT` | 60272 to 287984 |
| 52630–52632 (3 files) | `ROM5/8/106.DAT` to `ROM5/8/108.DAT` | 85232 to 396752 |
| 52634–52635 (2 files) | `ROM5/8/110.DAT` to `ROM5/8/111.DAT` | 122192 to 132288 |
| 52637 | `ROM5/8/113.DAT` | 42576 |
| 52643 | `ROM/188/70.DAT` | 553952 |
| 52646–52652 (7 files) | `ROM6/0/12.DAT` to `ROM6/0/18.DAT` | 76704 to 700144 |
| 52657 | `ROM7/0/10.DAT` | 655280 |
| 52661–52662 (2 files) | `ROM7/0/14.DAT` to `ROM/258/122.DAT` | 470848 to 4032416 |
| 52675–52676 (2 files) | `ROM/245/35.DAT` to `ROM/245/36.DAT` | 353600 to 683712 |
| 52678 | `ROM/249/67.DAT` | 1850912 |
| 52680 | `ROM/249/69.DAT` | 502976 |
| 52683 | `ROM/249/72.DAT` | 1634848 |
| 52686 | `ROM/250/74.DAT` | 2167264 |
| 52688–52694 (7 files) | `ROM/250/76.DAT` to `ROM/258/124.DAT` | 128912 to 1229824 |
| 52697 | `ROM/240/111.DAT` | 205568 |
| 52699 | `ROM/247/22.DAT` | 27840 |
| 52705–52708 (4 files) | `ROM/261/110.DAT` to `ROM/261/114.DAT` | 53904 to 138752 |
| 52710 | `ROM/263/55.DAT` | 125760 |
| 52712 | `ROM/267/58.DAT` | 197088 |
| 52715–52721 (7 files) | `ROM/288/107.DAT` to `ROM/372/19.DAT` | 25760 to 111024 |
| 52741–52743 (3 files) | `ROM/322/125.DAT` to `ROM/328/76.DAT` | 30512 to 118048 |
| 52751 | `ROM/338/74.DAT` | 30496 |
| 52763 | `ROM/343/14.DAT` | 698144 |
| 52766–52769 (4 files) | `ROM/351/105.DAT` to `ROM/355/11.DAT` | 30768 to 254256 |
| 52773–52774 (2 files) | `ROM/378/111.DAT` to `ROM/384/122.DAT` | 59776 to 254288 |
| 52785–52788 (4 files) | `ROM/333/35.DAT` to `ROM/375/109.DAT` | 67072 to 116736 |
| 52795–52797 (3 files) | `ROM9/0/28.DAT` to `ROM9/0/30.DAT` | 844384 to 844384 |
| 52800–52802 (3 files) | `ROM9/0/33.DAT` to `ROM9/0/35.DAT` | 639568 to 640016 |
| 52805–52807 (3 files) | `ROM9/0/38.DAT` to `ROM9/0/40.DAT` | 1440608 to 1443760 |
| 52815–52816 (2 files) | `ROM9/0/48.DAT` to `ROM9/0/49.DAT` | 1386864 to 1390304 |
| 52820–52821 (2 files) | `ROM9/0/53.DAT` to `ROM9/0/54.DAT` | 1396736 to 1408080 |
| 52826 | `ROM9/0/59.DAT` | 564400 |
| 52830–52833 (4 files) | `ROM9/0/63.DAT` to `ROM/364/117.DAT` | 610352 to 612656 |
| 52835–52836 (2 files) | `ROM9/0/68.DAT` to `ROM9/0/69.DAT` | 414048 to 414048 |
| 52865–52867 (3 files) | `ROM/326/110.DAT` to `ROM9/0/100.DAT` | 868128 to 868400 |
| 52870 | `ROM9/0/103.DAT` | 481648 |
| 52875–52877 (3 files) | `ROM/335/60.DAT` to `ROM/335/61.DAT` | 1387584 to 1388432 |
| 52890–52892 (3 files) | `ROM/310/112.DAT` to `ROM/364/119.DAT` | 989968 to 990464 |
| 52915–52917 (3 files) | `ROM9/1/20.DAT` to `ROM9/1/22.DAT` | 1835984 to 1836096 |
| 52920–52923 (4 files) | `ROM9/1/25.DAT` to `ROM9/1/28.DAT` | 42240 to 1123536 |
| 52930–52931 (2 files) | `ROM9/1/35.DAT` to `ROM9/1/36.DAT` | 2184608 to 2184608 |
| 52965–52970 (6 files) | `ROM9/1/70.DAT` to `ROM9/1/75.DAT` | 1162208 to 1752912 |
| 52973–52975 (3 files) | `ROM9/1/78.DAT` to `ROM9/1/80.DAT` | 1162320 to 2082064 |
| 52988–52989 (2 files) | `ROM9/1/93.DAT` to `ROM9/1/94.DAT` | 1162208 to 1380176 |
| 52997 | `ROM9/1/102.DAT` | 176864 |
| 53018 | `ROM/311/35.DAT` | 376848 |
| 53020 | `ROM/311/36.DAT` | 600592 |
| 53040 | `ROM9/2/17.DAT` | 559840 |
| 53042 | `ROM9/2/19.DAT` | 639008 |
| 53075–53078 (4 files) | `ROM9/2/52.DAT` to `ROM9/2/55.DAT` | 74992 to 191728 |
| 53084 | `ROM9/2/61.DAT` | 74992 |
| 53090 | `ROM9/2/67.DAT` | 116448 |
| 53100 | `ROM9/2/77.DAT` | 59584 |
| 53109–53110 (2 files) | `ROM9/2/86.DAT` to `ROM9/2/87.DAT` | 69088 to 71360 |
| 53118–53122 (5 files) | `ROM9/2/95.DAT` to `ROM9/2/99.DAT` | 110784 to 191936 |
| 53125 | `ROM9/2/102.DAT` | 110720 |
| 53128 | `ROM9/2/105.DAT` | 136544 |
| 53145–53160 (16 files) | `ROM/289/56.DAT` to `ROM/289/71.DAT` | 150144 to 224160 |
| 53174 | `ROM/306/68.DAT` | 800016 |
| 53176 | `ROM/309/7.DAT` | 715376 |
| 53179–53180 (2 files) | `ROM/310/115.DAT` to `ROM/310/116.DAT` | 2167264 to 2167264 |
| 53183 | `ROM/311/0.DAT` | 263408 |
| 53202–53203 (2 files) | `ROM/313/69.DAT` to `ROM/313/70.DAT` | 719632 to 783744 |
| 53206 | `ROM/318/22.DAT` | 760656 |
| 53209–53211 (3 files) | `ROM/318/23.DAT` to `ROM/320/103.DAT` | 141472 to 1126016 |
| 53213 | `ROM/325/113.DAT` | 973584 |
| 53217 | `ROM/328/85.DAT` | 1219856 |
| 53227–53229 (3 files) | `ROM/335/84.DAT` to `ROM/337/34.DAT` | 978672 to 1679344 |
| 53233–53234 (2 files) | `ROM/343/16.DAT` to `ROM/343/17.DAT` | 1678560 to 3687392 |
| 53236–53238 (3 files) | `ROM/343/19.DAT` to `ROM/345/111.DAT` | 251728 to 2323664 |
| 53243–53245 (3 files) | `ROM/353/0.DAT` to `ROM/353/3.DAT` | 471744 to 973584 |
| 56585–56610 (26 files) | `ROM/16/41.DAT` to `ROM/372/36.DAT` | 8416 to 254864 |
| 56614 | `ROM/371/13.DAT` | 50272 |
| 56685–56695 (11 files) | `ROM/10/9.DAT` to `ROM/173/45.DAT` | 13904 to 300832 |
| 56697–56702 (6 files) | `ROM/173/47.DAT` to `ROM/173/58.DAT` | 9456 to 260080 |
| 56704–56707 (4 files) | `ROM/173/90.DAT` to `ROM/181/47.DAT` | 15984 to 163248 |
| 56710–56743 (34 files) | `ROM/181/50.DAT` to `ROM/184/24.DAT` | 1712 to 994064 |
| 56745–56805 (61 files) | `ROM/184/31.DAT` to `ROM/187/109.DAT` | 12816 to 370688 |
| 56807–56820 (14 files) | `ROM/187/111.DAT` to `ROM/188/35.DAT` | 32816 to 373840 |
| 56822–56830 (9 files) | `ROM/188/42.DAT` to `ROM/188/65.DAT` | 9776 to 270768 |
| 56832–56838 (7 files) | `ROM/189/41.DAT` to `ROM/196/104.DAT` | 28912 to 281392 |
| 56840–56894 (55 files) | `ROM/197/0.DAT` to `ROM/211/112.DAT` | 7536 to 1349488 |
| 56896–56909 (14 files) | `ROM/211/114.DAT` to `ROM/212/45.DAT` | 9504 to 577840 |
| 56911–56939 (29 files) | `ROM/212/47.DAT` to `ROM/214/58.DAT` | 6560 to 734272 |
| 58041–58087 (47 files) | `ROM/191/54.DAT` to `ROM/268/37.DAT` | 157520 to 286176 |
| 58425–58471 (47 files) | `ROM/192/2.DAT` to `ROM/268/38.DAT` | 161488 to 274384 |
| 58809–58855 (47 files) | `ROM/192/78.DAT` to `ROM/268/39.DAT` | 158032 to 289632 |
| 59193–59239 (47 files) | `ROM/193/26.DAT` to `ROM/268/40.DAT` | 162064 to 280512 |
| 59577–59623 (47 files) | `ROM/193/102.DAT` to `ROM/268/41.DAT` | 144272 to 267552 |
| 59961–60007 (47 files) | `ROM/194/50.DAT` to `ROM/268/42.DAT` | 160608 to 299648 |
| 60345–60391 (47 files) | `ROM/195/4.DAT` to `ROM/268/43.DAT` | 162224 to 292880 |
| 60730–60809 (80 files) | `ROM/272/91.DAT` to `ROM/200/120.DAT` | 32096 to 260544 |
| 60811–60841 (31 files) | `ROM/197/116.DAT` to `ROM/211/124.DAT` | 24688 to 477920 |
| 60843–60888 (46 files) | `ROM/213/32.DAT` to `ROM/223/72.DAT` | 38496 to 401424 |
| 60890–60936 (47 files) | `ROM/222/125.DAT` to `ROM/231/76.DAT` | 23888 to 437616 |
| 60938–61238 (301 files) | `ROM/238/60.DAT` to `ROM/286/123.DAT` | 7936 to 829312 |
| 61451–61466 (16 files) | `ROM/199/75.DAT` to `ROM/76/29.DAT` | 82160 to 348768 |
| 61499–61514 (16 files) | `ROM/199/78.DAT` to `ROM/78/35.DAT` | 54672 to 442144 |
| 61547–61562 (16 files) | `ROM/199/37.DAT` to `ROM/80/31.DAT` | 82160 to 253248 |
| 61595–61610 (16 files) | `ROM/202/39.DAT` to `ROM/82/30.DAT` | 82160 to 280368 |
| 61643–61658 (16 files) | `ROM/199/88.DAT` to `ROM/84/26.DAT` | 82160 to 409344 |
| 61691–61706 (16 files) | `ROM/199/109.DAT` to `ROM/86/22.DAT` | 82160 to 453232 |
| 61739–61754 (16 files) | `ROM/199/79.DAT` to `ROM/88/18.DAT` | 82160 to 415968 |
| 62812 | `ROM/226/31.DAT` | 197808 |
| 62846–62851 (6 files) | `ROM/267/80.DAT` to `ROM/250/67.DAT` | 70128 to 100448 |
| 62870–62873 (4 files) | `ROM/245/45.DAT` to `ROM/250/68.DAT` | 70128 to 100912 |
| 62877 | `ROM/278/121.DAT` | 81872 |
| 62879 | `ROM/282/4.DAT` | 86288 |
| 62888–62889 (2 files) | `ROM/259/56.DAT` to `ROM/259/57.DAT` | 38096 to 60960 |
| 62901 | `ROM/259/69.DAT` | 65936 |
| 62903 | `ROM/264/7.DAT` | 187248 |
| 62925–62939 (15 files) | `ROM/327/119.DAT` to `ROM/351/51.DAT` | 25264 to 208672 |
| 62964 | `ROM/355/30.DAT` | 318192 |
| 63434 | `ROM/267/16.DAT` | 82080 |
| 63659 | `ROM/263/98.DAT` | 17424 |
| 63667 | `ROM/266/74.DAT` | 39680 |
| 63669 | `ROM/266/97.DAT` | 24608 |
| 63672 | `ROM/269/43.DAT` | 33264 |
| 63674–63712 (39 files) | `ROM/270/56.DAT` to `ROM/273/48.DAT` | 23760 to 38880 |
| 63720–63721 (2 files) | `ROM/279/16.DAT` to `ROM/279/17.DAT` | 26224 to 39872 |
| 63723–63725 (3 files) | `ROM/286/18.DAT` to `ROM/280/16.DAT` | 25440 to 36192 |
| 63733–63734 (2 files) | `ROM/288/1.DAT` to `ROM/288/2.DAT` | 38944 to 75968 |
| 63882 | `ROM/267/17.DAT` | 84992 |
| 64107 | `ROM/263/99.DAT` | 17424 |
| 64115 | `ROM/266/75.DAT` | 39680 |
| 64117 | `ROM/266/98.DAT` | 24608 |
| 64120 | `ROM/269/44.DAT` | 33296 |
| 64122–64160 (39 files) | `ROM/270/57.DAT` to `ROM/274/81.DAT` | 23760 to 38880 |
| 64168–64169 (2 files) | `ROM/279/25.DAT` to `ROM/279/26.DAT` | 26224 to 39872 |
| 64171–64173 (3 files) | `ROM/286/24.DAT` to `ROM/280/17.DAT` | 25440 to 36192 |
| 64181–64182 (2 files) | `ROM/288/3.DAT` to `ROM/288/4.DAT` | 38944 to 75968 |
| 64330 | `ROM/267/18.DAT` | 85008 |
| 64555 | `ROM/263/100.DAT` | 17424 |
| 64563 | `ROM/266/76.DAT` | 39680 |
| 64565 | `ROM/266/99.DAT` | 24608 |
| 64568 | `ROM/269/45.DAT` | 33296 |
| 64570–64608 (39 files) | `ROM/270/58.DAT` to `ROM/274/119.DAT` | 23760 to 38880 |
| 64616–64617 (2 files) | `ROM/279/34.DAT` to `ROM/279/35.DAT` | 26224 to 39872 |
| 64619–64621 (3 files) | `ROM/286/30.DAT` to `ROM/280/18.DAT` | 25440 to 36192 |
| 64629–64630 (2 files) | `ROM/288/5.DAT` to `ROM/288/6.DAT` | 38944 to 75968 |
| 64778 | `ROM/267/19.DAT` | 84384 |
| 65003 | `ROM/263/101.DAT` | 17424 |
| 65011 | `ROM/266/77.DAT` | 39680 |
| 65013 | `ROM/266/100.DAT` | 24608 |
| 65016 | `ROM/269/46.DAT` | 33296 |
| 65018–65056 (39 files) | `ROM/270/59.DAT` to `ROM/275/29.DAT` | 23760 to 38880 |
| 65064–65065 (2 files) | `ROM/279/43.DAT` to `ROM/279/44.DAT` | 26224 to 39872 |
| 65067–65069 (3 files) | `ROM/286/36.DAT` to `ROM/280/19.DAT` | 25440 to 36192 |
| 65077–65078 (2 files) | `ROM/288/7.DAT` to `ROM/288/8.DAT` | 38944 to 75968 |
| 65226 | `ROM/267/20.DAT` | 68448 |
| 65451 | `ROM/263/102.DAT` | 17424 |
| 65459 | `ROM/266/78.DAT` | 39680 |
| 65461 | `ROM/266/101.DAT` | 24608 |
| 65464 | `ROM/269/47.DAT` | 33296 |
| 65466–65504 (39 files) | `ROM/270/60.DAT` to `ROM/275/67.DAT` | 23760 to 38880 |
| 65512–65513 (2 files) | `ROM/279/52.DAT` to `ROM/279/53.DAT` | 26224 to 39872 |
| 65515–65517 (3 files) | `ROM/286/44.DAT` to `ROM/280/20.DAT` | 25440 to 36192 |
| 65525–65526 (2 files) | `ROM/288/9.DAT` to `ROM/288/10.DAT` | 38944 to 75968 |
| 65674 | `ROM/267/21.DAT` | 86816 |
| 65899 | `ROM/263/103.DAT` | 17424 |
| 65907 | `ROM/266/79.DAT` | 39680 |
| 65909 | `ROM/266/102.DAT` | 24608 |
| 65912 | `ROM/269/48.DAT` | 33296 |
| 65914–65952 (39 files) | `ROM/270/61.DAT` to `ROM/275/105.DAT` | 23760 to 38880 |
| 65960–65961 (2 files) | `ROM/279/61.DAT` to `ROM/279/62.DAT` | 26224 to 39872 |
| 65963–65965 (3 files) | `ROM/286/50.DAT` to `ROM/280/21.DAT` | 25440 to 36192 |
| 65973–65974 (2 files) | `ROM/288/11.DAT` to `ROM/288/12.DAT` | 38944 to 75968 |
| 66122 | `ROM/267/22.DAT` | 86736 |
| 66347 | `ROM/263/104.DAT` | 17424 |
| 66355 | `ROM/266/80.DAT` | 39680 |
| 66357 | `ROM/266/103.DAT` | 24608 |
| 66360 | `ROM/269/49.DAT` | 33296 |
| 66362–66400 (39 files) | `ROM/270/62.DAT` to `ROM/276/15.DAT` | 23760 to 38880 |
| 66408–66409 (2 files) | `ROM/279/70.DAT` to `ROM/279/71.DAT` | 26224 to 39872 |
| 66411–66413 (3 files) | `ROM/286/56.DAT` to `ROM/280/22.DAT` | 25440 to 36192 |
| 66421–66422 (2 files) | `ROM/288/13.DAT` to `ROM/288/14.DAT` | 38944 to 75968 |
| 66475 | `ROM/263/105.DAT` | 17424 |
| 66483 | `ROM/266/81.DAT` | 39680 |
| 66485 | `ROM/266/104.DAT` | 24416 |
| 66488 | `ROM/269/50.DAT` | 33296 |
| 66491–66492 (2 files) | `ROM/273/49.DAT` to `ROM/273/50.DAT` | 27696 to 31376 |
| 66494 | `ROM/273/51.DAT` | 23952 |
| 66498 | `ROM/273/52.DAT` | 23760 |
| 66500 | `ROM/273/53.DAT` | 28080 |
| 66503 | `ROM/273/54.DAT` | 27936 |
| 66505–66507 (3 files) | `ROM/273/55.DAT` to `ROM/273/57.DAT` | 28096 to 33280 |
| 66509–66510 (2 files) | `ROM/273/58.DAT` to `ROM/273/59.DAT` | 28352 to 31200 |
| 66512 | `ROM/273/60.DAT` | 25280 |
| 66515–66516 (2 files) | `ROM/273/61.DAT` to `ROM/273/62.DAT` | 29712 to 32416 |
| 66518–66519 (2 files) | `ROM/273/63.DAT` to `ROM/273/64.DAT` | 32480 to 34016 |
| 66521 | `ROM/273/65.DAT` | 31776 |
| 66525 | `ROM/273/66.DAT` | 26384 |
| 66527 | `ROM/273/67.DAT` | 30032 |
| 66536 | `ROM/279/76.DAT` | 26224 |
| 66539–66541 (3 files) | `ROM/286/58.DAT` to `ROM/280/23.DAT` | 25440 to 36656 |
| 66603 | `ROM/263/106.DAT` | 17424 |
| 66611 | `ROM/266/82.DAT` | 39680 |
| 66613 | `ROM/266/105.DAT` | 24416 |
| 66616 | `ROM/269/51.DAT` | 33296 |
| 66619–66620 (2 files) | `ROM/276/16.DAT` to `ROM/276/17.DAT` | 27696 to 31376 |
| 66622 | `ROM/276/18.DAT` | 23952 |
| 66626 | `ROM/276/19.DAT` | 23760 |
| 66628 | `ROM/276/20.DAT` | 28080 |
| 66631 | `ROM/276/21.DAT` | 27936 |
| 66633–66635 (3 files) | `ROM/276/22.DAT` to `ROM/276/24.DAT` | 28096 to 33280 |
| 66637–66638 (2 files) | `ROM/276/25.DAT` to `ROM/276/26.DAT` | 28352 to 31200 |
| 66640 | `ROM/276/27.DAT` | 25280 |
| 66643–66644 (2 files) | `ROM/276/28.DAT` to `ROM/276/29.DAT` | 29712 to 32416 |
| 66646–66647 (2 files) | `ROM/276/30.DAT` to `ROM/276/31.DAT` | 32480 to 34016 |
| 66649 | `ROM/276/32.DAT` | 31776 |
| 66653 | `ROM/276/33.DAT` | 26384 |
| 66655 | `ROM/276/34.DAT` | 30032 |
| 66664 | `ROM/279/81.DAT` | 26224 |
| 66667–66669 (3 files) | `ROM/286/60.DAT` to `ROM/280/24.DAT` | 25440 to 36656 |
| 66731 | `ROM/263/107.DAT` | 17424 |
| 66739 | `ROM/266/83.DAT` | 39680 |
| 66741 | `ROM/266/106.DAT` | 24416 |
| 66744 | `ROM/269/52.DAT` | 33296 |
| 66747–66748 (2 files) | `ROM/276/35.DAT` to `ROM/276/36.DAT` | 27696 to 31376 |
| 66750 | `ROM/276/37.DAT` | 23952 |
| 66754 | `ROM/276/38.DAT` | 23760 |
| 66756 | `ROM/276/39.DAT` | 28080 |
| 66759 | `ROM/276/40.DAT` | 27936 |
| 66761–66763 (3 files) | `ROM/276/41.DAT` to `ROM/276/43.DAT` | 28096 to 33280 |
| 66765–66766 (2 files) | `ROM/276/44.DAT` to `ROM/276/45.DAT` | 28352 to 31200 |
| 66768 | `ROM/276/46.DAT` | 25280 |
| 66771–66772 (2 files) | `ROM/276/47.DAT` to `ROM/276/48.DAT` | 29712 to 32416 |
| 66774–66775 (2 files) | `ROM/276/49.DAT` to `ROM/276/50.DAT` | 32480 to 34016 |
| 66777 | `ROM/276/51.DAT` | 31776 |
| 66781 | `ROM/276/52.DAT` | 26384 |
| 66783 | `ROM/276/53.DAT` | 30032 |
| 66792 | `ROM/279/86.DAT` | 26224 |
| 66795–66797 (3 files) | `ROM/286/62.DAT` to `ROM/280/25.DAT` | 25440 to 36656 |
| 66859 | `ROM/263/108.DAT` | 17424 |
| 66867 | `ROM/266/84.DAT` | 39680 |
| 66869 | `ROM/266/107.DAT` | 24416 |
| 66872 | `ROM/269/53.DAT` | 33296 |
| 66875–66876 (2 files) | `ROM/276/54.DAT` to `ROM/276/55.DAT` | 27696 to 31376 |
| 66878 | `ROM/276/56.DAT` | 23952 |
| 66882 | `ROM/276/57.DAT` | 23760 |
| 66884 | `ROM/276/58.DAT` | 28080 |
| 66887 | `ROM/276/59.DAT` | 27936 |
| 66889–66891 (3 files) | `ROM/276/60.DAT` to `ROM/276/62.DAT` | 28096 to 33280 |
| 66893–66894 (2 files) | `ROM/276/63.DAT` to `ROM/276/64.DAT` | 28352 to 31200 |
| 66896 | `ROM/276/65.DAT` | 25280 |
| 66899–66900 (2 files) | `ROM/276/66.DAT` to `ROM/276/67.DAT` | 29712 to 32416 |
| 66902–66903 (2 files) | `ROM/276/68.DAT` to `ROM/276/69.DAT` | 32480 to 34016 |
| 66905 | `ROM/276/70.DAT` | 31776 |
| 66909 | `ROM/276/71.DAT` | 26384 |
| 66911 | `ROM/276/72.DAT` | 30032 |
| 66920 | `ROM/279/91.DAT` | 26224 |
| 66923–66925 (3 files) | `ROM/286/64.DAT` to `ROM/280/26.DAT` | 25440 to 36656 |
| 66987 | `ROM/263/109.DAT` | 17424 |
| 66995 | `ROM/266/85.DAT` | 39680 |
| 66997 | `ROM/266/108.DAT` | 24416 |
| 67000 | `ROM/269/54.DAT` | 33296 |
| 67003–67004 (2 files) | `ROM/276/73.DAT` to `ROM/276/74.DAT` | 27696 to 31376 |
| 67006 | `ROM/276/75.DAT` | 23952 |
| 67010 | `ROM/276/76.DAT` | 23760 |
| 67012 | `ROM/276/77.DAT` | 28080 |
| 67015 | `ROM/276/78.DAT` | 27936 |
| 67017–67019 (3 files) | `ROM/276/79.DAT` to `ROM/276/81.DAT` | 28096 to 33280 |
| 67021–67022 (2 files) | `ROM/276/82.DAT` to `ROM/276/83.DAT` | 28352 to 31200 |
| 67024 | `ROM/276/84.DAT` | 25280 |
| 67027–67028 (2 files) | `ROM/276/85.DAT` to `ROM/276/86.DAT` | 29712 to 32416 |
| 67030–67031 (2 files) | `ROM/276/87.DAT` to `ROM/276/88.DAT` | 32480 to 34016 |
| 67033 | `ROM/276/89.DAT` | 31776 |
| 67037 | `ROM/276/90.DAT` | 26384 |
| 67039 | `ROM/276/91.DAT` | 30032 |
| 67048 | `ROM/279/96.DAT` | 26224 |
| 67051–67053 (3 files) | `ROM/286/66.DAT` to `ROM/280/27.DAT` | 25440 to 36656 |
| 67115 | `ROM/263/110.DAT` | 17424 |
| 67123 | `ROM/266/86.DAT` | 39680 |
| 67125 | `ROM/266/109.DAT` | 24416 |
| 67128 | `ROM/269/55.DAT` | 33296 |
| 67131–67132 (2 files) | `ROM/276/92.DAT` to `ROM/276/93.DAT` | 27696 to 31376 |
| 67134 | `ROM/276/94.DAT` | 23952 |
| 67138 | `ROM/276/95.DAT` | 23760 |
| 67140 | `ROM/276/96.DAT` | 28080 |
| 67143 | `ROM/276/97.DAT` | 27936 |
| 67145–67147 (3 files) | `ROM/276/98.DAT` to `ROM/276/100.DAT` | 28096 to 33280 |
| 67149–67150 (2 files) | `ROM/276/101.DAT` to `ROM/276/102.DAT` | 28352 to 31200 |
| 67152 | `ROM/276/103.DAT` | 25280 |
| 67155–67156 (2 files) | `ROM/276/104.DAT` to `ROM/276/105.DAT` | 29712 to 32416 |
| 67158–67159 (2 files) | `ROM/276/106.DAT` to `ROM/276/107.DAT` | 32480 to 34016 |
| 67161 | `ROM/276/108.DAT` | 31776 |
| 67165 | `ROM/276/109.DAT` | 26384 |
| 67167 | `ROM/276/110.DAT` | 30032 |
| 67176 | `ROM/279/101.DAT` | 26224 |
| 67179–67181 (3 files) | `ROM/286/68.DAT` to `ROM/280/28.DAT` | 25440 to 36656 |
| 67243 | `ROM/263/111.DAT` | 17424 |
| 67251 | `ROM/266/87.DAT` | 39680 |
| 67253 | `ROM/266/110.DAT` | 24416 |
| 67256 | `ROM/269/56.DAT` | 33296 |
| 67259–67260 (2 files) | `ROM/276/111.DAT` to `ROM/276/112.DAT` | 27696 to 31376 |
| 67262 | `ROM/276/113.DAT` | 23952 |
| 67266 | `ROM/276/114.DAT` | 23760 |
| 67268 | `ROM/276/115.DAT` | 28080 |
| 67271 | `ROM/276/116.DAT` | 27936 |
| 67273–67275 (3 files) | `ROM/276/117.DAT` to `ROM/276/119.DAT` | 28096 to 33280 |
| 67277–67278 (2 files) | `ROM/276/120.DAT` to `ROM/276/121.DAT` | 28352 to 31200 |
| 67280 | `ROM/276/122.DAT` | 25280 |
| 67283–67284 (2 files) | `ROM/276/123.DAT` to `ROM/276/124.DAT` | 29712 to 32416 |
| 67286–67287 (2 files) | `ROM/276/125.DAT` to `ROM/276/126.DAT` | 32480 to 34016 |
| 67289 | `ROM/276/127.DAT` | 31776 |
| 67293 | `ROM/277/0.DAT` | 26384 |
| 67295 | `ROM/277/1.DAT` | 30032 |
| 67304 | `ROM/279/106.DAT` | 26224 |
| 67307–67309 (3 files) | `ROM/286/70.DAT` to `ROM/280/29.DAT` | 25440 to 36656 |
| 67355–67378 (24 files) | `ROM/10/9.DAT` to `ROM/216/4.DAT` | 7504 to 803456 |
| 67380–67403 (24 files) | `ROM/217/19.DAT` to `ROM/218/109.DAT` | 17216 to 581968 |
| 67406–67408 (3 files) | `ROM/218/121.DAT` to `ROM/218/123.DAT` | 89296 to 177440 |
| 67410–67497 (88 files) | `ROM/219/10.DAT` to `ROM7/0/60.DAT` | 2544 to 750480 |
| 67499–67505 (7 files) | `ROM/223/73.DAT` to `ROM/224/32.DAT` | 22704 to 1175568 |
| 67507–67545 (39 files) | `ROM/224/34.DAT` to `ROM8/0/34.DAT` | 21008 to 520032 |
| 67547–67573 (27 files) | `ROM8/0/36.DAT` to `ROM/230/94.DAT` | 5952 to 519584 |
| 67576–67578 (3 files) | `ROM/231/48.DAT` to `ROM/231/50.DAT` | 6352 to 139200 |
| 67581–67610 (30 files) | `ROM/231/53.DAT` to `ROM/239/63.DAT` | 22304 to 1118496 |
| 70435–70450 (16 files) | `ROM/10/9.DAT` to `ROM/239/103.DAT` | 8624 to 450864 |
| 70452–70453 (2 files) | `ROM/239/105.DAT` to `ROM/239/106.DAT` | 223648 to 223904 |
| 70455–70468 (14 files) | `ROM/239/108.DAT` to `ROM/239/121.DAT` | 27408 to 396400 |
| 70470–70474 (5 files) | `ROM/239/123.DAT` to `ROM/246/122.DAT` | 80768 to 364416 |
| 70476–70481 (6 files) | `ROM/250/3.DAT` to `ROM/250/18.DAT` | 19552 to 345376 |
| 70483–70497 (15 files) | `ROM/250/20.DAT` to `ROM/250/34.DAT` | 24256 to 398576 |
| 70499–70561 (63 files) | `ROM/250/36.DAT` to `ROM/268/51.DAT` | 9680 to 773952 |
| 70563–70579 (17 files) | `ROM/280/4.DAT` to `ROM/301/118.DAT` | 45072 to 444000 |
| 70581–70583 (3 files) | `ROM/302/12.DAT` to `ROM/302/24.DAT` | 46304 to 205920 |
| 70585–70590 (6 files) | `ROM/302/82.DAT` to `ROM/302/119.DAT` | 28720 to 156272 |
| 70592 | `ROM/303/14.DAT` | 29776 |
| 70594 | `ROM/304/95.DAT` | 132160 |
| 70597–70601 (5 files) | `ROM/304/108.DAT` to `ROM/307/89.DAT` | 48496 to 259328 |
| 70603–70630 (28 files) | `ROM/307/92.DAT` to `ROM/312/9.DAT` | 10592 to 367680 |
| 70632–70647 (16 files) | `ROM/311/106.DAT` to `ROM/316/85.DAT` | 8944 to 704304 |
| 70649–70669 (21 files) | `ROM/316/87.DAT` to `ROM/317/120.DAT` | 7520 to 272720 |
| 70674–70677 (4 files) | `ROM/320/62.DAT` to `ROM/320/65.DAT` | 6544 to 66880 |
| 70679–70687 (9 files) | `ROM/320/67.DAT` to `ROM/320/75.DAT` | 18848 to 208432 |
| 70689–70708 (20 files) | `ROM/320/77.DAT` to `ROM/322/109.DAT` | 16592 to 609712 |
| 70710–70731 (22 files) | `ROM/322/111.DAT` to `ROM/323/6.DAT` | 13824 to 306032 |
| 70733–70857 (125 files) | `ROM/323/9.DAT` to `ROM/338/96.DAT` | 8832 to 680304 |
| 70859–70860 (2 files) | `ROM/343/31.DAT` to `ROM/343/32.DAT` | 53200 to 53584 |
| 70862–70864 (3 files) | `ROM/348/121.DAT` to `ROM/348/123.DAT` | 21984 to 220240 |
| 70866–70885 (20 files) | `ROM/348/125.DAT` to `ROM/349/83.DAT` | 42224 to 736432 |
| 70888–70933 (46 files) | `ROM/349/86.DAT` to `ROM/350/42.DAT` | 9552 to 433968 |
| 70935–70945 (11 files) | `ROM/350/44.DAT` to `ROM/350/55.DAT` | 37776 to 325040 |
| 71567 | `ROM/326/122.DAT` | 112480 |
| 71593 | `ROM/338/123.DAT` | 122464 |
| 72643 | `ROM/351/125.DAT` | 42256 |
| 72661–72664 (4 files) | `ROM/381/7.DAT` to `ROM/381/14.DAT` | 54624 to 74000 |
| 72709 | `ROM/380/5.DAT` | 25440 |
| 72720–72721 (2 files) | `ROM/357/125.DAT` to `ROM/357/126.DAT` | 30368 to 37872 |
| 72734–72736 (3 files) | `ROM/360/34.DAT` to `ROM/360/36.DAT` | 24400 to 39680 |
| 72738–72739 (2 files) | `ROM/360/38.DAT` to `ROM/360/39.DAT` | 38944 to 39872 |
| 72741 | `ROM/360/41.DAT` | 26224 |
| 73103 | `ROM/327/6.DAT` | 110000 |
| 73129 | `ROM/338/127.DAT` | 123280 |
| 74179 | `ROM/351/126.DAT` | 42256 |
| 74197–74200 (4 files) | `ROM/381/8.DAT` to `ROM/381/15.DAT` | 54624 to 74000 |
| 74245 | `ROM/380/7.DAT` | 25440 |
| 74256–74257 (2 files) | `ROM/357/127.DAT` to `ROM/358/0.DAT` | 30368 to 37872 |
| 74270–74272 (3 files) | `ROM/360/45.DAT` to `ROM/360/47.DAT` | 24400 to 39680 |
| 74274–74275 (2 files) | `ROM/360/49.DAT` to `ROM/360/50.DAT` | 38944 to 39872 |
| 74277 | `ROM/360/52.DAT` | 26224 |
| 74639 | `ROM/327/18.DAT` | 115552 |
| 74665 | `ROM/339/3.DAT` | 124592 |
| 75715 | `ROM/351/127.DAT` | 42256 |
| 75733–75736 (4 files) | `ROM/381/9.DAT` to `ROM/381/16.DAT` | 54624 to 74000 |
| 75781 | `ROM/380/9.DAT` | 25440 |
| 75792–75793 (2 files) | `ROM/358/1.DAT` to `ROM/358/2.DAT` | 30368 to 37872 |
| 75806–75808 (3 files) | `ROM/360/56.DAT` to `ROM/360/58.DAT` | 24400 to 39680 |
| 75810–75811 (2 files) | `ROM/360/60.DAT` to `ROM/360/61.DAT` | 38944 to 39872 |
| 75813 | `ROM/360/63.DAT` | 26224 |
| 76175 | `ROM/327/30.DAT` | 112256 |
| 76201 | `ROM/339/7.DAT` | 121680 |
| 77251 | `ROM/352/0.DAT` | 42256 |
| 77269–77272 (4 files) | `ROM/381/10.DAT` to `ROM/381/17.DAT` | 41616 to 74000 |
| 77317 | `ROM/380/11.DAT` | 25440 |
| 77328–77329 (2 files) | `ROM/358/3.DAT` to `ROM/358/4.DAT` | 30368 to 37872 |
| 77342–77344 (3 files) | `ROM/360/67.DAT` to `ROM/360/69.DAT` | 24400 to 39680 |
| 77346–77347 (2 files) | `ROM/360/71.DAT` to `ROM/360/72.DAT` | 38944 to 39872 |
| 77349 | `ROM/360/74.DAT` | 26224 |
| 77711 | `ROM/327/42.DAT` | 94480 |
| 77737 | `ROM/339/11.DAT` | 107536 |
| 78787 | `ROM/352/1.DAT` | 42256 |
| 78805–78808 (4 files) | `ROM/381/11.DAT` to `ROM/381/18.DAT` | 54624 to 74000 |
| 78853 | `ROM/380/14.DAT` | 25440 |
| 78864–78865 (2 files) | `ROM/358/5.DAT` to `ROM/358/6.DAT` | 30368 to 37872 |
| 78878–78880 (3 files) | `ROM/360/78.DAT` to `ROM/360/80.DAT` | 24400 to 39680 |
| 78882–78883 (2 files) | `ROM/360/82.DAT` to `ROM/360/83.DAT` | 38944 to 39872 |
| 78885 | `ROM/360/85.DAT` | 26224 |
| 79247 | `ROM/327/54.DAT` | 115776 |
| 79273 | `ROM/339/15.DAT` | 125760 |
| 80323 | `ROM/352/2.DAT` | 42256 |
| 80341–80344 (4 files) | `ROM/381/12.DAT` to `ROM/381/19.DAT` | 54624 to 74000 |
| 80389 | `ROM/380/16.DAT` | 25440 |
| 80400–80401 (2 files) | `ROM/358/7.DAT` to `ROM/358/8.DAT` | 30368 to 37872 |
| 80414–80416 (3 files) | `ROM/360/89.DAT` to `ROM/360/91.DAT` | 24400 to 39680 |
| 80418–80419 (2 files) | `ROM/360/93.DAT` to `ROM/360/94.DAT` | 38944 to 39872 |
| 80421 | `ROM/360/96.DAT` | 26224 |
| 80783 | `ROM/327/66.DAT` | 117504 |
| 80809 | `ROM/339/19.DAT` | 128912 |
| 81859 | `ROM/352/3.DAT` | 42256 |
| 81877–81880 (4 files) | `ROM/381/13.DAT` to `ROM/381/20.DAT` | 54624 to 74000 |
| 81925 | `ROM/380/18.DAT` | 25440 |
| 81936–81937 (2 files) | `ROM/358/9.DAT` to `ROM/358/10.DAT` | 30368 to 37872 |
| 81950–81952 (3 files) | `ROM/360/100.DAT` to `ROM/360/102.DAT` | 24400 to 39680 |
| 81954–81955 (2 files) | `ROM/360/104.DAT` to `ROM/360/105.DAT` | 38944 to 39872 |
| 81957 | `ROM/360/107.DAT` | 26224 |
| 82035 | `ROM/376/73.DAT` | 40864 |
| 82115 | `ROM/352/4.DAT` | 42256 |
| 82134 | `ROM/380/35.DAT` | 41616 |
| 82181 | `ROM/380/19.DAT` | 25440 |
| 82193 | `ROM/358/11.DAT` | 30608 |
| 82206–82207 (2 files) | `ROM/360/111.DAT` to `ROM/360/112.DAT` | 24400 to 39680 |
| 82213 | `ROM/360/114.DAT` | 26224 |
| 82291 | `ROM/376/75.DAT` | 40864 |
| 82371 | `ROM/352/5.DAT` | 42256 |
| 82390 | `ROM/380/36.DAT` | 54624 |
| 82437 | `ROM/380/20.DAT` | 25440 |
| 82449 | `ROM/358/12.DAT` | 30608 |
| 82462–82463 (2 files) | `ROM/360/116.DAT` to `ROM/360/117.DAT` | 24400 to 39680 |
| 82469 | `ROM/360/119.DAT` | 26224 |
| 82547 | `ROM/376/77.DAT` | 40864 |
| 82627 | `ROM/352/6.DAT` | 42256 |
| 82646 | `ROM/380/37.DAT` | 54624 |
| 82693 | `ROM/380/21.DAT` | 25440 |
| 82705 | `ROM/358/13.DAT` | 30608 |
| 82718–82719 (2 files) | `ROM/360/121.DAT` to `ROM/360/122.DAT` | 24400 to 39680 |
| 82725 | `ROM/360/124.DAT` | 26224 |
| 82803 | `ROM/376/79.DAT` | 40864 |
| 82883 | `ROM/352/7.DAT` | 42256 |
| 82902 | `ROM/380/38.DAT` | 54624 |
| 82949 | `ROM/380/22.DAT` | 25440 |
| 82961 | `ROM/358/14.DAT` | 30608 |
| 82974–82975 (2 files) | `ROM/360/126.DAT` to `ROM/360/127.DAT` | 24400 to 39680 |
| 82981 | `ROM/361/1.DAT` | 26224 |
| 83059 | `ROM/376/81.DAT` | 40864 |
| 83139 | `ROM/352/8.DAT` | 42256 |
| 83158 | `ROM/380/39.DAT` | 54624 |
| 83205 | `ROM/380/23.DAT` | 25440 |
| 83217 | `ROM/358/15.DAT` | 30608 |
| 83230–83231 (2 files) | `ROM/361/3.DAT` to `ROM/361/4.DAT` | 24400 to 39680 |
| 83237 | `ROM/361/6.DAT` | 26224 |
| 83315 | `ROM/376/83.DAT` | 40864 |
| 83395 | `ROM/352/9.DAT` | 42256 |
| 83414 | `ROM/380/40.DAT` | 54624 |
| 83461 | `ROM/380/24.DAT` | 25440 |
| 83473 | `ROM/358/16.DAT` | 30608 |
| 83486–83487 (2 files) | `ROM/361/8.DAT` to `ROM/361/9.DAT` | 24400 to 39680 |
| 83493 | `ROM/361/11.DAT` | 26224 |
| 83571 | `ROM/376/85.DAT` | 40864 |
| 83651 | `ROM/352/10.DAT` | 42256 |
| 83670 | `ROM/380/41.DAT` | 54624 |
| 83717 | `ROM/380/25.DAT` | 25440 |
| 83729 | `ROM/358/17.DAT` | 30608 |
| 83742–83743 (2 files) | `ROM/361/13.DAT` to `ROM/361/14.DAT` | 24400 to 39680 |
| 83749 | `ROM/361/16.DAT` | 26224 |
| 83791 | `ROM/309/10.DAT` | 7957280 |
| 83809 | `ROM/351/57.DAT` | 1208992 |
| 83892–83894 (3 files) | `ROM9/0/4.DAT` to `ROM9/0/6.DAT` | 9786784 to 10483984 |
| 83897–83906 (10 files) | `ROM9/0/9.DAT` to `ROM9/0/18.DAT` | 6977344 to 13424032 |
| 83908–83915 (8 files) | `ROM9/0/20.DAT` to `ROM/309/10.DAT` | 5276912 to 12175968 |
| 83917–83920 (4 files) | `ROM/315/102.DAT` to `ROM/306/54.DAT` | 1676656 to 7420560 |
| 83925–83929 (5 files) | `ROM/342/72.DAT` to `ROM/354/109.DAT` | 3138192 to 12242944 |
| 83933–83934 (2 files) | `ROM/361/85.DAT` to `ROM/378/99.DAT` | 12175968 to 12458640 |
| 83936 | `ROM5/0/30.DAT` | 1695792 |
| 86792–86896 (105 files) | `ROM/278/89.DAT` to `ROM9/3/96.DAT` | 25856 to 544768 |
| 86898–86980 (83 files) | `ROM9/7/82.DAT` to `ROM/302/122.DAT` | 38720 to 474944 |
| 86982–87011 (30 files) | `ROM/303/2.DAT` to `ROM/306/120.DAT` | 39584 to 471264 |
| 87013–87057 (45 files) | `ROM/309/12.DAT` to `ROM/318/55.DAT` | 56768 to 540672 |
| 87059–87373 (315 files) | `ROM/318/57.DAT` to `ROM/387/5.DAT` | 16576 to 718864 |
| 88035–88069 (35 files) | `ROM/295/53.DAT` to `ROM/295/80.DAT` | 233504 to 450704 |
| 89571–89605 (35 files) | `ROM/296/21.DAT` to `ROM/296/48.DAT` | 233088 to 453744 |
| 91107–91141 (35 files) | `ROM/296/117.DAT` to `ROM/297/16.DAT` | 231968 to 455072 |
| 92643–92677 (35 files) | `ROM/297/85.DAT` to `ROM/297/112.DAT` | 234192 to 453088 |
| 94179–94213 (35 files) | `ROM/298/53.DAT` to `ROM/298/80.DAT` | 209680 to 448640 |
| 95715–95749 (35 files) | `ROM/299/21.DAT` to `ROM/299/55.DAT` | 215072 to 459024 |
| 97251–97285 (35 files) | `ROM/299/126.DAT` to `ROM/300/25.DAT` | 233200 to 456848 |
| 99936–99937 (2 files) | `ROM/309/49.DAT` to `ROM/309/50.DAT` | 549552 to 602832 |
| 99981 | `ROM/309/94.DAT` | 1495248 |
| 99987 | `ROM/309/100.DAT` | 759408 |
| 99992 | `ROM/309/105.DAT` | 2131392 |
| 100001 | `ROM/309/114.DAT` | 612128 |
| 100007 | `ROM/309/120.DAT` | 1362576 |
| 100010–100011 (2 files) | `ROM/309/123.DAT` to `ROM/309/124.DAT` | 981104 to 1086784 |
| 100015 | `ROM/310/0.DAT` | 1310240 |
| 100018–100019 (2 files) | `ROM/310/3.DAT` to `ROM/310/4.DAT` | 1794624 to 1795408 |
| 100061 | `ROM/369/23.DAT` | 29312 |
| 100066 | `ROM/364/98.DAT` | 1177296 |
| 100073 | `ROM/369/24.DAT` | 520048 |
| 100078 | `ROM/369/27.DAT` | 224288 |
| 100082–100083 (2 files) | `ROM/370/88.DAT` to `ROM/370/89.DAT` | 47520 to 1185232 |
| 100094 | `ROM/371/116.DAT` | 1177296 |
| 100099 | `ROM/380/3.DAT` | 1187536 |
| 101739–101821 (83 files) | `ROM/345/47.DAT` to `ROM/357/18.DAT` | 40208 to 1766560 |
| 101825 | `ROM/364/100.DAT` | 1648624 |
| 101827 | `ROM/369/28.DAT` | 594528 |
| 101830–101832 (3 files) | `ROM/369/61.DAT` to `ROM/370/36.DAT` | 500064 to 1211376 |
| 101849 | `ROM/370/92.DAT` | 1185232 |
| 101853–101867 (15 files) | `ROM/371/41.DAT` to `ROM/371/55.DAT` | 278400 to 696608 |
| 101869 | `ROM/371/57.DAT` | 520128 |
| 101872 | `ROM/371/119.DAT` | 1648624 |
| 101877 | `ROM/372/59.DAT` | 771632 |
| 101884–101890 (7 files) | `ROM/377/107.DAT` to `ROM/377/113.DAT` | 625408 to 1384000 |
| 101898 | `ROM/377/114.DAT` | 2489872 |
| 101902–101903 (2 files) | `ROM/384/105.DAT` to `ROM/384/106.DAT` | 46784 to 2060272 |
| 102449–102456 (8 files) | `ROM/10/9.DAT` to `ROM/350/74.DAT` | 16592 to 295472 |
| 102458–102465 (8 files) | `ROM/350/76.DAT` to `ROM/350/84.DAT` | 53552 to 517008 |
| 102467–102487 (21 files) | `ROM/350/86.DAT` to `ROM/378/108.DAT` | 5232 to 758400 |
| 102718 | `ROM/353/64.DAT` | 400176 |
| 102736 | `ROM/371/58.DAT` | 548352 |
| 102743 | `ROM/384/109.DAT` | 206624 |
| 105223–105224 (2 files) | `ROM/376/87.DAT` to `ROM/376/88.DAT` | 27632 to 31328 |
| 105226 | `ROM/376/89.DAT` | 23904 |
| 105230 | `ROM/376/90.DAT` | 23712 |
| 105232 | `ROM/376/91.DAT` | 28032 |
| 105523–105524 (2 files) | `ROM/376/92.DAT` to `ROM/376/93.DAT` | 27632 to 31328 |
| 105526 | `ROM/376/94.DAT` | 23904 |
| 105530 | `ROM/376/95.DAT` | 23712 |
| 105532 | `ROM/376/96.DAT` | 28032 |
| 105823–105824 (2 files) | `ROM/376/97.DAT` to `ROM/376/98.DAT` | 27632 to 31328 |
| 105826 | `ROM/376/99.DAT` | 23904 |
| 105830 | `ROM/376/100.DAT` | 23712 |
| 105832 | `ROM/376/101.DAT` | 28032 |
| 106123–106124 (2 files) | `ROM/376/102.DAT` to `ROM/376/103.DAT` | 27632 to 31328 |
| 106126 | `ROM/376/104.DAT` | 23904 |
| 106130 | `ROM/376/105.DAT` | 23712 |
| 106132 | `ROM/376/106.DAT` | 28032 |
| 106423–106424 (2 files) | `ROM/376/107.DAT` to `ROM/376/108.DAT` | 27632 to 31328 |
| 106426 | `ROM/376/109.DAT` | 23904 |
| 106430 | `ROM/376/110.DAT` | 23712 |
| 106432 | `ROM/376/111.DAT` | 28032 |
| 106723–106724 (2 files) | `ROM/376/112.DAT` to `ROM/376/113.DAT` | 27632 to 31328 |
| 106726 | `ROM/376/114.DAT` | 23904 |
| 106730 | `ROM/376/115.DAT` | 23712 |
| 106732 | `ROM/376/116.DAT` | 28032 |
| 107023–107024 (2 files) | `ROM/376/117.DAT` to `ROM/376/118.DAT` | 27632 to 31328 |
| 107026 | `ROM/376/119.DAT` | 23904 |
| 107030 | `ROM/376/120.DAT` | 23712 |
| 107032 | `ROM/376/121.DAT` | 28032 |
| 107323–107333 (11 files) | `ROM/376/122.DAT` to `ROM/377/4.DAT` | 23712 to 31328 |
| 107623–107633 (11 files) | `ROM/377/5.DAT` to `ROM/377/15.DAT` | 23712 to 31328 |
| 107923–107933 (11 files) | `ROM/377/16.DAT` to `ROM/377/26.DAT` | 23712 to 31328 |
| 108223–108233 (11 files) | `ROM/377/27.DAT` to `ROM/377/37.DAT` | 23712 to 31328 |
| 108523–108533 (11 files) | `ROM/377/38.DAT` to `ROM/377/48.DAT` | 23712 to 31328 |
| 108823–108833 (11 files) | `ROM/377/49.DAT` to `ROM/377/59.DAT` | 23712 to 31328 |
| 109103 | `ROM/371/12.DAT` | 43552 |
| 109123–109133 (11 files) | `ROM/377/60.DAT` to `ROM/377/70.DAT` | 23712 to 31328 |

</details>
<!-- xidats:generated:end files -->
